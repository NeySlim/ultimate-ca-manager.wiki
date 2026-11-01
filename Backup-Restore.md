# Backup & Restore

**Version:** 2.248  
**Status:** ✅ Production Ready

## Current Status

✅ **Backup:** Available via web UI and API  
✅ **Restore:** Available via web UI and API

---

## Backup Format

UCM backups are **not** raw database copies. A backup is a single **encrypted archive** (`.ucmbkp`) containing a JSON export of the system:

- Certificate Authorities (including encrypted private keys, and their revocation state since v2.227)
- Certificates and CSRs
- The persistent revocation records, which keep a revoked certificate or CA on the CRL and answered `revoked` over OCSP after the object itself is deleted (since v2.227)
- Users with their authentication state (MFA secret, backup codes, SSO identity), roles with their permissions, and groups with their members
- System configuration
- ACME accounts and EAB credentials, ACME client accounts with their upstream account key
- Integrations: SSO providers, SMTP (including OAuth2 credentials), webhook endpoints, deployment targets and bindings (a binding pinned to a cross-certificate follows it by fingerprint, or is reset to the default chain with a warning when the archive has no such cross-certificate, since v2.247), SCEP profiles and their Intune settings, the Active Directory connector, Microsoft CA connections, HSM providers and keys, DNS providers

What a backup carries is declared in a single manifest, and every column of every model is exported unless that manifest records why it is not, so a field added to UCM is in the next archive without anyone having to remember it. Sections that are history rather than configuration (audit log, scan runs, discovered certificates, SCEP and ACME order history, approval and key-recovery requests) are carried only when asked for.

Every section the manifest declares is now restored, not only carried. If a future archive holds a section this version does not know, the restore names it in its answer and in the server log rather than reporting a complete success.

**Encryption:**
- **AES-256-GCM** authenticated encryption — tampered archives are rejected
- The archive's entire header is covered by that authentication: its format version, backup type, UCM version, creation date and key-derivation profile cannot be edited without the archive being refused. Archives written before this change are still restored, and are recognised by their format version
- Key derived from your password with **Argon2id** (or PBKDF2-SHA256 with 600,000 iterations when Argon2 is unavailable, or when asked for with `"kdf": "pbkdf2"` at creation since v2.241: such an archive can be restored on a [FIPS-mode](FIPS-Mode) instance, which refuses Argon2id). Only the profiles UCM emits are accepted on restore, within fixed ranges, so an archive cannot ask the server for an unreasonable amount of memory or work before its password has been verified
- Payload is gzip-compressed JSON, expanded under a size ceiling, with limits on how deeply it may nest and how many objects it may hold
- The archive records the schema it was written with, the database dialect the source was running, the sections it carries with their row counts, and the sections excluded on purpose. A restore refuses an archive written by a newer version of UCM, or one whose sections are short of the counts it announces, before changing anything
- A **password of at least 12 characters is required**, using at least 8 distinct characters (6 once the password reaches 16 characters), so a repeated pattern cannot stand in for a passphrase; without it the backup cannot be decrypted, and **there is no recovery if the password is lost**
- A refused password is answered with the rule it failed, and the dialog applies the same rule before submitting (since v2.227)

Because the export is read through the ORM, the same backup works regardless of the active database backend (SQLite or PostgreSQL).

---

## Backup

### Via Web UI

1. Go to **Settings → Backup**
2. Enter an encryption password and click **Create Backup**
3. Backup is created in: `/opt/ucm/data/backups/`
4. Filename: `ucm_backup_YYYYMMDD_HHMMSS.ucmbkp`

Existing backups are listed on the same page with **Download** and **Delete** actions.

### Via API

```bash
# Create an encrypted backup (password: min 12 characters)
curl -X POST https://your-ucm-server:8443/api/v2/system/backup \
  -H "Cookie: session=YOUR_SESSION_COOKIE" \
  -H "Content-Type: application/json" \
  -d '{"password": "a-strong-backup-password"}'
# Add "kdf": "pbkdf2" for an archive a FIPS-mode instance can restore

# Download it
curl -O https://your-ucm-server:8443/api/v2/system/backup/ucm_backup_20260722_020000.ucmbkp/download \
  -H "Cookie: session=YOUR_SESSION_COOKIE"
```

### Full Filesystem Snapshot (optional)

The encrypted backup covers everything stored in the database. If you also want a raw snapshot of the data directory, stop the service first so the SQLite database is copied in a consistent state:

```bash
sudo systemctl stop ucm
sudo tar czf /var/backups/ucm-backup-$(date +%Y%m%d).tar.gz \
  /opt/ucm/data/ /etc/ucm/
sudo systemctl start ucm
```

A snapshot is only usable with the two keys that encrypt what it contains:

- **`/etc/ucm/master.key`** (or `KEY_ENCRYPTION_KEY`) encrypts the CA and certificate private keys. Without it they are unrecoverable.
- **The database encryption key** encrypts the integration secrets (DNS provider, LDAP, SMTP, SSO, webhook, EAB and HSM credentials). It is `UCM_DB_ENCRYPTION_KEY` when set; otherwise it is derived from the host's machine id (`/etc/machine-id`, or `/var/lib/dbus/machine-id`, or else `/opt/ucm/data/.machine-key`). Restored on a host with another machine id, those secrets read back empty and must be entered again. Since 2.243 an empty machine-id file (common in containers) is skipped and the persisted `.machine-key` is used; before, such a host derived a new key at every start and lost the stored secrets after a restart.

Since 2.243, also back up **`audit-chain.keys`**, next to `master.key` in `/etc/ucm`: it records the master keys that sealed the audit log. A database restored without it, on another host or from before a master key change, is reported by the audit integrity check as not protected or broken. See [Audit Logs](Audit-Logs#master-key-changes-and-restores).

A snapshot does not contain a PostgreSQL database; that is covered by the encrypted backup or by your own `pg_dump`. **To move UCM to another host, use the encrypted backup**: it carries the secrets inside the archive and re-encrypts them with the keys of the server that restores it.

### Docker Backup

```bash
# Stop the container, then back up both volumes (data + config with master.key)
docker stop ucm
docker run --rm \
  -v ucm-data:/data \
  -v ucm-config:/config \
  -v $(pwd):/backup \
  alpine tar czf /backup/ucm-backup-$(date +%Y%m%d).tar.gz -C / data config
docker start ucm
```

The same two keys apply: the `ucm-config` volume holds `master.key`, and if you set `UCM_DB_ENCRYPTION_KEY` the container must get the same value back.

---

## Restore

> Since v2.227 a restore keeps a CA's offline state, validity dates and publication settings (CRL, OCSP, AIA, CPS), restores a certificate's invalidity date, leaves a revoked CA revoked when the backup predates the revocation fields, and skips revocation records whose CA is unknown rather than failing. A wrong backup password is reported as such.

> **A restore replaces this instance with the archive.** Rows a section held
> when the backup was taken are what it holds afterwards: an account, an API
> key or a client certificate added after the snapshot is removed, which is
> what makes a restore useful after a compromise. Only the sections the
> archive describes are replaced, so an archive taken of part of the system
> leaves the rest alone, and an archive carrying no users is refused rather
> than leaving a server nobody can sign in to. Pass `mode=merge` to the
> restore endpoint to add an archive's rows to a live instance instead.
>
> Every session open before a restore is revoked, including your own, and the
> service is asked to restart: sign in again once it is back.
>
> A restore is decided before it writes. The archive is validated whole, each
> archived row is matched to the row here by a stable identity (a username, a
> reference, a fingerprint) rather than by the number it carried on the source,
> and only then is anything applied, in a single transaction. Files (the key
> mirrors, the server's HTTPS pair) are staged while that transaction runs and
> published once it has committed, putting back what they replaced if a
> publication fails partway: the database and the files on disk can never
> disagree about whether the restore happened.
>
> Links between rows travel as the identity of the row they name, not as the
> number it happened to hold on the source, so a certificate keeps its
> authority, an API key its owner and an ACME zone its signing CA on an
> installation that numbers its rows differently. Where such a link is
> required and the archive names a row this server does not have, the restore
> refuses the archive and says which section and which column, before writing
> anything, instead of failing partway through on a database constraint.
>
> Secrets travel in the clear inside the archive, which is what makes one
> restorable on a server whose encryption key is not the source's, and each
> one goes back under the key of the server restoring it. A restore never
> leaves a credential readable in the database that the instance kept
> encrypted before it.

> ⚠️ **Trust model — a backup is a root-level secret.** A restore *replaces*
> the entire instance: users, roles, password hashes, CA and certificate
> private keys, API keys, and stored SSO/SMTP secrets all come from the archive.
> Anyone who chooses a backup's password can craft an archive that implants a
> persistent admin account or a client certificate bound to `admin`. **Only
> restore a backup you produced yourself**, kept somewhere only you control.
> Treat backup files (and their passwords) with the same care as the CA private
> keys they contain. UCM restricts creating, listing, downloading and
> restoring a backup to `admin:system`, encrypts backups
> with AES-256-GCM and an Argon2id-derived key, and rejects tampered archives —
> but no encryption protects you from restoring an archive an attacker authored.

### What a restore reports

The answer names what it did and what it could not do for you:

- the mode it ran in, and how many rows each section received
- sections the archive carries that this version does not apply
- records whose stored private key is not their certificate's. A backup
  records those rather than refusing to be taken, since the state an
  administrator needs to repair has to be saveable, and the restore repeats
  the list instead of reporting a clean success: such an authority signs
  certificates nobody can verify, and you need to know before you rely on it

### Via Web UI

1. Go to **Settings → Backup → Restore from Backup**
2. Select (upload) the `.ucmbkp` backup file
3. Enter the backup password in the confirmation dialog
4. Confirm. UCM revokes every session and restarts itself; sign in again once it is back

### Via API

Restore is a **multipart upload** of the backup file plus its password (max 100 MB):

```bash
curl -X POST https://your-ucm-server:8443/api/v2/system/restore \
  -H "Cookie: session=YOUR_SESSION_COOKIE" \
  -F "file=@ucm_backup_20260722_020000.ucmbkp" \
  -F "password=a-strong-backup-password"
```

The response reports `restart_requested`. When it is `false`, restart the service yourself:

```bash
sudo systemctl restart ucm    # DEB/RPM
docker restart ucm            # Docker
```

### Docker Restore (filesystem snapshot)

```bash
# Stop container
docker stop ucm

# Restore volumes
docker run --rm \
  -v ucm-data:/data \
  -v ucm-config:/config \
  -v $(pwd):/backup \
  alpine sh -c "tar xzf /backup/ucm-backup-20260722.tar.gz -C /tmp && \
    cp -a /tmp/data/. /data/ && cp -a /tmp/config/. /config/"

# Start container
docker start ucm
```

---

## Automated Backups

UCM can run unattended encrypted backups with no external tooling. Configure them in **Settings → Backup**:

- **Frequency** — daily, weekly or monthly. This is an interval since the last run, not a time of day: "daily" means a backup is taken once twenty-four hours have passed since the previous one, so the hour drifts with restarts. There is no schedule by clock time
- **Key derivation**: Auto or PBKDF2-HMAC-SHA256 (since v2.241), for archives a FIPS-mode instance can restore
- **Backup password** — required; scheduled backups are encrypted with it. The screen shows whether one is set; saving with the field blank keeps the stored password (before v2.234, saving any settings section erased it), and an API client clears it with `"clear_backup_password": true`
- **Retention** — backups older than the configured number of days are pruned automatically, with three limits on what pruning may take away. The most recent archive whose bytes still match what UCM recorded when it wrote them is always kept, whatever its age, so a run of failed backups cannot leave you without a restore point. A minimum number of archives is kept for the same reason (two by default, `backup_min_keep`), and archives created before UCM recorded these digests count towards it. An archive proven to differ from what was written is not protected by either rule
- **Size ceiling** — `backup_max_total_mb` caps the room the archives may take (unset by default). Above it, the oldest go first, and the ceiling is never enforced to the point of removing the last restore point: daily backups of a growing instance used to fill the filesystem without ever tripping a retention date

Every archive is read back after it is written and recorded with its size and
its digest. That record is what retention trusts: an archive whose bytes no
longer match it is not a restore point and does not protect anything, and a
backup that does not read back as it was written is reported as a failed
backup instead of being listed as one more restore point.

Only one backup operation touches the archive directory at a time, across
every worker: creating, validating, deleting and pruning take the same lock,
so two runs cannot pick the same filename or delete what the other is still
reading back.

Retention can also be applied on demand via the API (`POST /api/v2/system/backups/run-retention`).

Each run reports what it did: an unattended backup that fails, or one that is skipped because automatic backups are off or none is due yet, is shown as such under **Settings → Scheduler** instead of counting as a successful run. A run fails when no valid backup password is configured, when the stored password can no longer be decrypted, and when the archive cannot be written.

The backup schedule (frequency, retention and the backup password) is an administrator setting, like the backup routes themselves.

---

## API Endpoints

```
POST   /api/v2/system/backup                        # Create a new backup ({"password": "..."}, min 12 chars)
POST   /api/v2/system/backup/create                 # Alias of the above
GET    /api/v2/system/backups                       # List backups (paginated, searchable, sortable)
GET    /api/v2/system/backup/list                   # Alias of the above
GET    /api/v2/system/backup/<filename>/download    # Download a backup file
DELETE /api/v2/system/backup/<filename>             # Delete a backup file
POST   /api/v2/system/backups/bulk-delete           # Delete several backups ({"filenames": [...]})
POST   /api/v2/system/backups/run-retention         # Apply retention now
POST   /api/v2/system/restore                       # Restore (multipart: file + password)
POST   /api/v2/system/backup/restore                # Alias of the above
```

Additional endpoints via Settings:
```
GET    /api/v2/settings/backup                      # Backup settings
POST   /api/v2/settings/backup/create               # Create backup (without a password, generates one and returns it once, in `password`)
POST   /api/v2/settings/backup/restore              # Restore (multipart: file + password)
GET    /api/v2/settings/backup/<filename>/download  # Download backup
DELETE /api/v2/settings/backup/<filename>           # Delete backup
GET    /api/v2/settings/backup/schedule             # Get backup schedule
PATCH  /api/v2/settings/backup/schedule             # Update backup schedule
GET    /api/v2/settings/backup/history              # Backup history
```

---

## Best Practices

✅ **Do:**
- Create backups before major changes and upgrades
- Store the backup password in a password manager — it cannot be recovered
- Test restore process quarterly
- Keep multiple backup versions
- Store backups offsite (they are encrypted)

❌ **Don't:**
- Modify backup files manually (GCM authentication will reject them)
- Lose the backup password
- Store only one backup
- Restore archives you did not create yourself

---

## Troubleshooting

### Backup Refused With a Password Message

The password rules are checked before anything is written: at least 12 characters, and at least 8 distinct characters, relaxed to 6 once the password is 16 characters or longer. A password such as a short pattern repeated twice fails the distinct-character rule even when it looks long. The dialog now shows the rule under the field and the API answers with it; before v2.227 the answer was a generic "Invalid backup parameters".

### Backup Button Not Working

Check logs:
```bash
sudo journalctl -u ucm -f
```

Check permissions:
```bash
ls -la /opt/ucm/data/backups/
sudo chown -R ucm:ucm /opt/ucm/data/
```

### Restore Fails

- Wrong password or corrupted/tampered archive → decryption is rejected. Verify the password and re-download the file.
- File larger than 100 MB is refused by the upload endpoint.
- Only `.ucmbkp` (and legacy `.enc`) files are accepted.

### Backup File Missing

Check if directory exists:
```bash
sudo mkdir -p /opt/ucm/data/backups
sudo chown ucm:ucm /opt/ucm/data/backups
sudo chmod 700 /opt/ucm/data/backups
```

---

**See also:**
- [System Configuration](System-Config)
- [Database Backend](Database-Backend)
- [Troubleshooting](Troubleshooting)
- [API Reference](API-Reference) - Backup API details
