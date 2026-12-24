# Backup & Restore

**Version:** 3.12

Backups and restores are made from **Settings → Backup** or the API. Since UCM 3.0 Phare both run in the background: the screen follows their progress, can cancel them and shows a report when a restore ends. In a [high-availability cluster](High-Availability) they work from any node and the archives are stored in the database.

---

## Backup Format

UCM backups are **not** raw database copies. A backup is a single **encrypted archive** (`.ucmbkp`) containing a JSON export of the system:

- Certificate Authorities (including encrypted private keys, and their revocation state since v2.227)
- Certificates and CSRs
- The persistent revocation records, which keep a revoked certificate or CA on the CRL and answered `revoked` over OCSP after the object itself is deleted (since v2.227)
- Users with their authentication state (MFA secret, backup codes, SSO identity), roles with their permissions, and groups with their members
- System configuration
- ACME accounts and EAB credentials (with their original dates since v2.251), ACME client accounts with their upstream account key
- ACME client orders, with their pending finalization key and renewal link, approval requests and key recovery requests (since v2.251: before, a restore lost the renewal schedule and every pending request). A recovery request follows its certificate's refid and is cancelled when that certificate is not there
- The devices allowed to enroll by [ACME attestation](ACME-Support#apple-device-attestation-312) and their settings (3.12)
- Integrations: SSO providers, SMTP (including OAuth2 credentials), webhook endpoints, deployment targets and bindings (a binding pinned to a cross-certificate follows it by fingerprint, or is reset to the default chain with a warning when the archive has no such cross-certificate, since v2.247), SCEP profiles and their Intune settings, the Active Directory connector, Microsoft CA connections, HSM providers and keys, DNS providers. An HSM provider's PIN or token travels in the clear inside the archive since v2.249, like the other secrets; before, it stayed under the source's database key and read back empty on another installation. A webhook's authentication token is carried once, in the clear, since v2.251

What a backup carries is declared in a single manifest, and every column of every model is exported unless that manifest records why it is not, so a field added to UCM is in the next archive without anyone having to remember it. Sections that are history rather than configuration (audit log, scan runs, discovered certificates, SCEP requests, Microsoft CA requests) are not carried: neither the interface, the API nor scheduled backups include them.

Every section the manifest declares is now restored, not only carried. If a future archive holds a section this version does not know, the restore names it in its answer and in the server log rather than reporting a complete success.

**Encryption:**
- **AES-256-GCM** authenticated encryption: tampered archives are rejected
- The archive's entire header is covered by that authentication: its format version, backup type, UCM version, creation date and key-derivation profile cannot be edited without the archive being refused. Archives written before this change are still restored, and are recognised by their format version
- Key derived from your password with **Argon2id** (or PBKDF2-SHA256 with 600,000 iterations when Argon2 is unavailable, or when asked for with `"kdf": "pbkdf2"` at creation since v2.241: such an archive can be restored on a [FIPS-mode](FIPS-Mode) instance, which refuses Argon2id). Only the profiles UCM emits are accepted on restore, within fixed ranges, so an archive cannot ask the server for an unreasonable amount of memory or work before its password has been verified
- Since 3.0 an archive is written as format v4: a sequence of chunks of at most 8 MB, each one gzip-compressed JSON (a whole section, or a run of a large section's rows) sealed with AES-256-GCM on its own. Each chunk's nonce carries its position, and its authentication covers the header, that position and whether it is the last one, so a chunk removed, repeated, reordered or cut off is refused. The last chunk lists every section with its SHA-256, part count and row count, checked before anything is written. A backup is created and restored section by section, never held whole in memory
- Archives written before 3.0 (v1 to v3) are a single gzip-compressed JSON payload, expanded under a size ceiling, with limits on how deeply it may nest and how many objects it may hold (see [Restore size limits](#restore-size-limits-v2251)); they are still restored
- The archive records the schema it was written with, the database dialect the source was running, the sections it carries with their row counts, and the sections excluded on purpose. A restore refuses an archive written by a newer version of UCM, or one whose sections are short of the counts it announces, before changing anything
- A **password of at least 12 characters is required**, using at least 8 distinct characters (6 once the password reaches 16 characters), so a repeated pattern cannot stand in for a passphrase; without it the backup cannot be decrypted, and **there is no recovery if the password is lost**
- A refused password is answered with the rule it failed, and the dialog applies the same rule before submitting (since v2.227)
- **2.254 cannot read the archives 3.0 writes** (`Unsupported backup format version: 4`), and 3.0 has no setting to write an older format. Before upgrading from 2.254, keep an archive taken by 2.254, with its password, out of the retention: going back needs it, or a copy of the database taken before the upgrade

Because the export is read through the ORM, the same backup works regardless of the active database backend (SQLite or PostgreSQL).

---

## Backup

### Via Web UI

1. Go to **Settings → Backup**
2. Click **Create Backup** and enter an encryption password
3. Download the `.ucmbkp` archive once it is ready

The backup runs in the background, in the scheduler process. A backup done within 25 seconds downloads at once; a longer one keeps its dialog open with the part of the database being exported, a **Cancel the backup** button (nothing is kept) and, once the archive is ready, a **Download** button. Closing the dialog or reloading the page does not stop it: **Create Backup** shows it again. One manual backup runs at a time; a second one answers 409 and names the one running. A backup whose process stops before the end (service restart) fails and is not started again on its own.

On a single node the archive is written to `/opt/ucm/data/backups/`, named `ucm_backup_YYYYMMDD_HHMMSS_<microseconds>_<12 hex>.ucmbkp`. In HA mode it is stored in PostgreSQL (see [In a cluster](#in-a-cluster)). Existing backups are listed on the same page with **Download** and **Delete** actions.

From v2.251 to 2.x, creating an archive that this server's restore would refuse as too large warned, naming `BACKUP_MAX_UPLOAD_MB`. Since 3.0 archives are v4, which that ceiling does not bound, and the warning is gone.

### Via API

The route waits up to 25 seconds: a backup finished by then answers as before, a longer one answers `202` with a job to follow at `GET /api/v2/system/jobs/<id>` (the `Location` header); `Prefer: respond-async` answers `202` at once.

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

Since 3.0 the SQLite database runs in WAL mode: the last writes can be in `ucm.db-wal` only, so a copy of `ucm.db` alone may lack them. The archive of the whole directory above holds both. To put a copy back, stop UCM, remove `ucm.db-wal` and `ucm.db-shm`, then copy the `.db` file and its `-wal`, if any; never delete these two files otherwise.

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
> A restore is decided before it writes. The archive is validated, each
> archived row is matched to the row here by a stable identity (a username, a
> reference, a fingerprint) rather than by the number it carried on the source,
> and only then is anything applied, in a single transaction: on any error
> nothing is changed. Since 3.0 the restore itself writes no file: the
> certificate, CSR and key files under the data directory are copies of the
> database for external tools, and each node rewrites them from the committed
> rows afterwards (missing or different files written, those of removed rows
> deleted). The HTTPS certificate and key of the archive are stored in the
> database and served from the next start.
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

> ⚠️ **Trust model: a backup is a root-level secret.** A restore *replaces*
> the entire instance: users, roles, password hashes, CA and certificate
> private keys, API keys, and stored SSO/SMTP secrets all come from the archive.
> Anyone who chooses a backup's password can craft an archive that implants a
> persistent admin account or a client certificate bound to `admin`. **Only
> restore a backup you produced yourself**, kept somewhere only you control.
> Treat backup files (and their passwords) with the same care as the CA private
> keys they contain. UCM restricts listing, downloading and restoring a
> backup to `admin:system`; creating one also accepts the administrator-only
> API key scope `write:backups`. UCM encrypts backups
> with AES-256-GCM and an Argon2id-derived key, and rejects tampered archives,
> but no encryption protects you from restoring an archive an attacker authored.

### While a restore runs (3.0)

The restore runs in the background, in the scheduler process. A restore done within 25 seconds answers at once; a longer one keeps its dialog open with its progress and a **Cancel the restore** button, which rolls it back until the restore commits. Closing the dialog does not stop it.

- Every write is refused with `503` and `Retry-After`, sign-ins included, on a single node as in HA. Scheduled tasks wait. Reads, OCSP, CRLs and health checks are served. On a single node with SQLite, the restore's transaction holds the database while it writes: during that part only the health checks and the restore job itself are served, and an OCSP request gets `tryLater`.
- The restore ends by signing every session out, the page's own included: the dialog then offers **Sign in again**, and the report shows once signed in. The sign-in page waits out a `503` by itself.
- When the server had something to warn about, a report stays on screen until closed: what was restored, then a **To do** list with one line per item (sections not restored, CAs whose CRL could not be signed, secrets to enter again, deploy bindings reset to the automatic chain...). Without warnings the page reloads by itself.
- One restore runs at a time, and no backup or audit chain verification runs beside it (409 naming the running job). A restore whose process stops before its commit restores nothing; one that stops after it is finished at the next start of the scheduler process.

### What a restore reports

The answer names what it did and what it could not do for you:

- the mode it ran in, and how many rows each section received
- sections the archive carries that this version does not apply
- records whose stored private key is not their certificate's. A backup
  records those rather than refusing to be taken, since the state an
  administrator needs to repair has to be saveable, and the restore repeats
  the list instead of reporting a clean success: such an authority signs
  certificates nobody can verify, and you need to know before you rely on it
- since v2.251, the rows restored under another name, the rows an older
  archive could not place, the secrets it had to leave out, and what a
  replacement removed or detached (below)

### Replace or merge (v2.251+)

A replacing restore (the default) removes what the archive does not carry
before writing the archive, so a SCEP slug or a name held by a removed row is
free for the row that replaces it. A homonym replacing the row here keeps its
name, unless a kept row still points at that row: it is then restored as
`name (2)`. What pointed at a removed row is settled the same way on SQLite
and PostgreSQL:

- **removed**: CRLs, cached OCSP responses, sessions, in-flight ACME server
  orders, approval requests (from an archive without them), Microsoft CA
  requests, SAML replay entries, webhook and deployment deliveries (history
  included), and the settings naming the removed row (SCEP challenge, OCSP
  responder)
- **detached**: ACME client orders, SCEP requests, discovery results and
  revocation records
- **cancelled**: key recovery requests still open on a removed certificate;
  approving or exporting a request whose certificate number now names
  another certificate answers 410
- rows sharing an identity the database does not keep unique (two revocation
  records of one serial) that the archive does not carry are removed and
  listed in the warnings

Any other link to a removed row refuses the restore with the row named, and
the restore message and its audit entry list what was removed. Keys known
here as compromised are never removed.

A merge (`mode=merge`) adds the archive's rows and removes nothing. An ACME client order renewed or
being finalized here since the archive was taken is kept by a merge, with its
certificate, pending key and owed revocations; a replacement puts the
archived order and certificate back, and its result names the serial of the
certificate given up, still valid at the CA.

Since 3.12 ([#520](https://github.com/NeySlim/ultimate-ca-manager/issues/520)) a merge never extends a key recovery approval: it keeps
the earlier of the two deadlines, and an approval expired here stays expired.
A restore puts the attested devices back as the archive holds them, one
disabled or removed since included: check the list. The orders of the ACME
server are not in a backup, so on a server rebuilt from one the first ACME
renewal of each certificate waits for approval under a policy that requires
it, even with **Don't require approval for ACME renewals**.

### How archived rows are found here (v2.251+)

- **Links** (a group membership, a deployment or CRL binding, a template pin,
  a role permission) are matched by what they name. The archive records the
  database it comes from, and its row numbers count only there and only while
  they still name the same rows.
- **Settings that name a row by its number** (the SCEP and ACME issuing CAs,
  the ACME public TLS certificate and proxy account, OCSP responders, SCEP
  challenges, SCTs, cross-certificate URLs) are carried with that row's
  identity and renumbered; one whose row is not there is emptied or left out
  with a warning.
- **DNS providers, ACME CA accounts and webhooks** are found by name, an
  account by its account URL and a webhook by its URL first. An archived row
  whose name is taken by another row is restored as `name (2)` and listed in
  the result, instead of being merged into it.
- **Rows sharing an identity** go to the rows here by rank, oldest first; a row
  without a complete identity is matched to none. Client certificates,
  discovered certificates and SCEP requests are identified by issuer and
  serial, endpoint, and transaction and CA; a client certificate enrolment is
  unique per issuer and serial since migration 130.
- A hybrid certificate's partner and a SCEP request's profile are found by
  name.

### Certificate and CA ids (3.10)

Audit entries name a certificate or a CA by its id. Since 3.10 ([#503](https://github.com/NeySlim/ultimate-ca-manager/issues/503)) an archive carries the id of each certificate and CA, and a replacing restore gives them back their archived ids when the audit log after the restore is the archive's, or when the archive was taken from this very database: their [history](Audit-Logs) stays theirs. An archived id already held here by another row, or one this database never handed out, is not taken back: the row gets a new id and the **To do** list says so.

- Restored audit entries whose id then names another object here, or none, are marked (`foreign_resource`): the history of the object holding that id leaves them out, and the Activity page does not open it from them.
- After a restore, a new user, certificate, CA, template, SSH CA, SSH certificate or SSH host never takes an id the restored audit entries name.
- Archives written before 3.10 are still restored, their certificates and CAs taking new ids as before. UCM 3.9 restores a 3.10 archive, ignoring those ids and the mark.

### Archives from older versions

- An archive written before 3.12 leaves the tags of the CAs already here as
  they are. Its custom roles placed under a built-in role come back without a
  parent, with the rights they had, and its key recovery approvals count seven
  days from the approval.
- An archive written before 2.251 carries no ACME client orders, approval or
  key recovery requests: the rows here are left as they are. The duplicate
  orders migration 121 removes are removed again from the orders a restore
  writes.
- What migrations 101 to 105 cleaned (legacy EAB keys, dead and `ldap_*`
  settings, SAML providers signing requests, group permissions stored as
  text) is cleaned again on the rows the restore writes (v2.251+).
- Settings carried as bare numbers are emptied or left out on another
  installation, and must be chosen again; on the installation that wrote the
  archive, a number is kept while it still names one of the archived rows.
- A row whose required link is a bare number (an API key or an ACME domain
  from before 2.230, nested group members) is left out and listed rather than
  refusing the archive, and nested WebAuthn keys come back (v2.251+).
- A secret or HSM field held under another installation's key is dropped and
  the result names the provider and the field: enter it again.
- Text in a boolean column, such as `"is_active": "false"`, refuses the
  archive (v2.249+) instead of turning the setting on.

### Restore locking (v2.251+)

Backups, retention and restores share one lock, so an archive never reads half
of a restore. A restore is refused with a 409 while a backup runs, as it is
while a backend migration or another restore runs. A manual backup started
meanwhile waits up to 15 seconds, then answers 409; the scheduled one runs at
the next minute.

### Via Web UI

1. Go to **Settings → Backup → Restore from Backup** and click **Restore Backup**
2. Choose the `.ucmbkp` backup file; the upload shows its progress
3. Enter the backup password in the confirmation dialog
4. Confirm. Follow the progress, then **Sign in again** once the restore has signed every session out, and read its report

The file picker accepts the sizes the server accepts (see [Restore size limits](#restore-size-limits-v2251)) and refuses a larger file naming the ceiling, where 2.x stopped at 10 MB.

### Via API

Restore is a **multipart upload** of the backup file plus its password (size limits below). Add `-F "mode=merge"` to merge instead of replacing:

```bash
curl -X POST https://your-ucm-server:8443/api/v2/system/restore \
  -H "Cookie: session=YOUR_SESSION_COOKIE" \
  -F "file=@ucm_backup_20260722_020000.ucmbkp" \
  -F "password=a-strong-backup-password"
```

Like a backup, the route answers `202` with a job to follow when the restore takes longer than 25 seconds; the job's result holds the report (`data.todo` lists what is left to do). The result reports `restart_requested`. When it is `false`, restart the service yourself:

```bash
sudo systemctl restart ucm    # DEB/RPM
docker restart ucm            # Docker
```

### Restore size limits (v2.251+)

`BACKUP_MAX_UPLOAD_MB` (default 512) is the restore upload's own ceiling;
before 2.251 an archive over 50 MB was refused with a 413. The decompressed
content may be four times that size, and the archive may hold one JSON object
per 100 bytes of it. A refusal names the setting. A reverse proxy in front of
UCM keeps its own body limit, and a restore holds the archive in memory, with
a peak of several times its size.

Since 3.0 these limits bound only archives written before it (v1 to v3). A v4
archive is read chunk by chunk from the spooled upload: each section is kept
on disk under `DATA_DIR/tmp` until the restore needs it, and the files are
removed when it ends. Decryption and the checks made before the first write
hold about one section at a time, so the memory peak follows the largest
section, not the archive. A v4 has no size limit unless `BACKUP_MAX_ARCHIVE_MB`
(default 0, no limit) sets one; a refusal names the setting that applies.

Since v2.252 the upload is spooled under `DATA_DIR/tmp` (mode 0700) rather than
the system temp directory, falling back to it only when `DATA_DIR/tmp` is not
writable. The size of the Docker `/tmp` tmpfs (100 MB in the production compose
file) no longer bounds a restore.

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

- **Frequency**: daily, weekly or monthly (or off, not recommended). This is an interval since the last run, not a time of day: "daily" means a backup is taken once twenty-four hours have passed since the previous one, so the hour drifts with restarts. There is no schedule by clock time
- **Key derivation**: Auto, PBKDF2-HMAC-SHA256 (since v2.241, for archives a FIPS-mode instance can restore) or Argon2id
- **Backup password**: required; scheduled backups are encrypted with it. The screen shows whether one is set; saving with the field blank keeps the stored password (before v2.234, saving any settings section erased it), and an API client clears it with `"clear_backup_password": true`. Since 3.11 the schedule cannot run without it, see [below](#scheduled-backups-need-a-password-311)
- **Retention**: backups older than the configured number of days are pruned automatically, with three limits on what pruning may take away. The most recent archive whose bytes still match what UCM recorded when it wrote them is always kept, whatever its age, so a run of failed backups cannot leave you without a restore point. A minimum number of archives is kept for the same reason (two by default, `backup_min_keep`), and archives created before UCM recorded these digests count towards it. An archive proven to differ from what was written is not protected by either rule
- **Size ceiling**: Settings → Backup shows the space the archives take and sets a ceiling for all of them, in MiB (0, the default, for none; `max_total_mb` on `PATCH /api/v2/settings/backup/schedule`, `backup_max_total_mb` in General settings). Above it, retention removes the oldest archives and audits each removal by name, but never an archive it protects, so the total can stay above the ceiling, which the screen, the log and the retention response report. A manual backup removes nothing: its response carries a `warning` when the total is then above the ceiling

Every archive is read back after it is written and recorded with its size and
its digest. That record is what retention trusts: an archive whose bytes no
longer match it is not a restore point and does not protect anything, and a
backup that does not read back as it was written is reported as a failed
backup instead of being listed as one more restore point.

Only one backup operation touches the archives at a time: creating,
validating, deleting and pruning take the same lock, so two runs cannot pick
the same filename or delete what the other is still reading back. Restores
take that lock too (see [Restore locking](#restore-locking-v2251)).

Retention can also be applied on demand via the API (`POST /api/v2/system/backups/run-retention`).

Each run reports what it did: an unattended backup that fails, or one that is skipped because automatic backups are off or none is due yet, is shown as such under **Settings → Scheduler** instead of counting as a successful run. A run fails when no valid backup password is configured, when the stored password can no longer be decrypted, and when the archive cannot be written.

The backup schedule (frequency, retention and the backup password) is an administrator setting, like the backup routes themselves.

### Scheduled backups need a password (3.11)

Before 3.11, scheduled backups could be turned on, or their password cleared, with no backup password, and every run then failed. Both are now refused:

- Turning the schedule on with no password stored or sent answers `400` with `details.reason` `backup_password_required` (`PATCH /api/v2/settings/general` with `auto_backup_enabled`, `PATCH /api/v2/settings/backup/schedule` with `enabled`); the screen says **Set a backup password to turn scheduled backups on.**
- Clearing the password while the schedule stays on answers `400` (`backup_schedule_active`): send `auto_backup_enabled: false` with `clear_backup_password`. **Clear password** asks first and turns the schedule off with the password.
- A schedule already on without a password is left as it is (its runs still fail); until a password is set, the Backup section says **Scheduled backups are on but no password is set: nothing is backed up until you set one.**

---

## In a cluster

In [HA mode](High-Availability), scheduled and manual archives are stored in PostgreSQL, with the node that wrote them, their size and SHA-256. Every node lists the same archives (the list shows the **Node** column) and downloads any of them, also once the node that wrote it is gone; retention runs once, on the leader, and keeps the `backup_min_keep` newest archives. A manual backup is made by the leader, whichever node receives the request.

An archive kept in the database does not survive the loss of that database: download the archives you keep to a place outside the cluster, and back PostgreSQL up with its own tools. Archives a node kept on its disk before HA are no longer listed.

A restore runs from any node. Every node first acknowledges a cluster maintenance (within 30 seconds, or the restore is refused naming the silent nodes), refuses writes and leaves `/health/ready` for its duration, then restarts in turn after the commit. Details: [docs/HA.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/HA.md#restoring-a-backup).

---

## API Endpoints

```
POST   /api/v2/system/backup                        # Create a new backup ({"password": "..."}, min 12 chars); 202 + job past 25 s
POST   /api/v2/system/backup/create                 # Alias of the above
GET    /api/v2/system/backups                       # List backups (paginated, searchable, sortable)
GET    /api/v2/system/backup/list                   # Alias of the above
GET    /api/v2/system/backup/<filename>/download    # Download a backup file
DELETE /api/v2/system/backup/<filename>             # Delete a backup file
POST   /api/v2/system/backups/bulk-delete           # Delete several backups ({"filenames": [...]})
POST   /api/v2/system/backups/run-retention         # Apply retention now
POST   /api/v2/system/restore                       # Restore (multipart: file + password)
POST   /api/v2/system/backup/restore                # Alias of the above
GET    /api/v2/system/jobs                          # Background jobs (backups, restores, audit verifications)
GET    /api/v2/system/jobs/<id>                     # Follow one job, its result once done
POST   /api/v2/system/jobs/<id>/cancel              # Cancel a job (a restore until it commits)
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
- Store the backup password in a password manager: it cannot be recovered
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
- An archive written before 3.0 larger than `BACKUP_MAX_UPLOAD_MB` (512 MB by default), or a v4 larger than `BACKUP_MAX_ARCHIVE_MB` when set, is refused with a 413 naming the setting; raise it on the server that restores.
- `409`: a backup, an audit chain verification, a backend migration or another restore is running; the answer names the running job. Retry once it has finished.
- `503` with `Retry-After` in HA: a cluster maintenance is in progress, no background job starts until it ends.
- `400` naming a table, a row and a column (PostgreSQL): a value is longer than its column (v2.251+; a bare 500 before).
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
