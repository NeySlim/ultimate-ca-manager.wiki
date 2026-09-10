# Backup & Restore

**Version:** 2.226  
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
- Users, roles and groups
- System configuration
- ACME accounts and EAB credentials

**Encryption:**
- **AES-256-GCM** authenticated encryption — tampered archives are rejected
- Key derived from your password with **Argon2id** (or PBKDF2-SHA256 with 600,000 iterations when Argon2 is unavailable)
- Payload is gzip-compressed JSON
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

# Download it
curl -O https://your-ucm-server:8443/api/v2/system/backup/ucm_backup_20260722_020000.ucmbkp/download \
  -H "Cookie: session=YOUR_SESSION_COOKIE"
```

### Full Filesystem Snapshot (optional)

The encrypted backup covers everything stored in the database. If you also want a raw snapshot of the data directory:

```bash
sudo tar czf /var/backups/ucm-backup-$(date +%Y%m%d).tar.gz \
  /opt/ucm/data/ /etc/ucm/
```

> `/etc/ucm` holds `master.key`, which encrypts the private keys at rest — a filesystem snapshot without it is useless.

### Docker Backup

```bash
# Backup both volumes (data + config with master.key)
docker run --rm \
  -v ucm-data:/data \
  -v ucm-config:/config \
  -v $(pwd):/backup \
  alpine tar czf /backup/ucm-backup-$(date +%Y%m%d).tar.gz -C / data config
```

---

## Restore

> Since v2.227 a restore keeps a CA's offline state, validity dates and publication settings (CRL, OCSP, AIA, CPS), restores a certificate's invalidity date, leaves a revoked CA revoked when the backup predates the revocation fields, and skips revocation records whose CA is unknown rather than failing. A wrong backup password is reported as such.

> ⚠️ **Trust model — a backup is a root-level secret.** A restore *replaces*
> the entire instance: users, roles, password hashes, CA and certificate
> private keys, API keys, and stored SSO/SMTP secrets all come from the archive.
> Anyone who chooses a backup's password can craft an archive that implants a
> persistent admin account or a client certificate bound to `admin`. **Only
> restore a backup you produced yourself**, kept somewhere only you control.
> Treat backup files (and their passwords) with the same care as the CA private
> keys they contain. UCM restricts restore to `admin:system`, encrypts backups
> with AES-256-GCM and an Argon2id-derived key, and rejects tampered archives —
> but no encryption protects you from restoring an archive an attacker authored.

### Via Web UI

1. Go to **Settings → Backup → Restore from Backup**
2. Select (upload) the `.ucmbkp` backup file
3. Enter the backup password in the confirmation dialog
4. Confirm — then restart the application when prompted

### Via API

Restore is a **multipart upload** of the backup file plus its password (max 100 MB):

```bash
curl -X POST https://your-ucm-server:8443/api/v2/system/restore \
  -H "Cookie: session=YOUR_SESSION_COOKIE" \
  -F "file=@ucm_backup_20260722_020000.ucmbkp" \
  -F "password=a-strong-backup-password"
```

Restart the service after a successful restore:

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

- **Frequency** — daily, weekly or monthly
- **Backup password** — required; scheduled backups are encrypted with it
- **Retention** — backups older than the configured number of days are pruned automatically

Retention can also be applied on demand via the API (`POST /api/v2/system/backups/run-retention`).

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
POST   /api/v2/settings/backup/create               # Create backup (auto-generates a password if omitted)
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
