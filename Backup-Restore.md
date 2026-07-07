# Backup & Restore

**Version:** 2.142  
**Status:** ✅ Production Ready

## Current Status

✅ **Backup:** Available via web UI and API  
✅ **Restore:** Available via web UI and API

---

## Backup

### Via Web UI

1. Go to **Settings → Backup**
2. Click **"Create Backup"** button
3. Backup is created in: `/opt/ucm/backend/data/backups/`
4. Filename: `ucm_backup_YYYYMMDD_HHMMSS.db`

**What's backed up:**
- SQLite database (all CAs, certificates, users, settings)

**NOT included:**
- Certificate files (`data/certs/`)
- Private keys (`data/private/`)
- CRL files (`data/crl/`)

### Via CLI

```bash
# Manual database backup (SQLite)
sudo -u ucm cp /opt/ucm/backend/data/ucm.db \
  /opt/ucm/backend/data/backups/ucm_backup_$(date +%Y%m%d_%H%M%S).db

# Manual database backup (PostgreSQL backend, since v2.141)
# UCM auto-detects the active backend and uses pg_dump when PostgreSQL is active.
# Manual equivalent:
PGPASSWORD=... pg_dump -h <host> -U <user> -d <db> -Fc \
  -f /opt/ucm/backend/data/backups/ucm_backup_$(date +%Y%m%d_%H%M%S).pgdump

# Full system backup (includes all files)
sudo tar czf /root/ucm-backup-$(date +%Y%m%d).tar.gz \
  /opt/ucm/backend/data/
```

> **Since v2.141**, the **Backup** action in the UI and `/api/v2/system/backup` automatically dispatch to `pg_dump` when the active backend is PostgreSQL (custom format, `-Fc`). SQLite backends continue to receive a file copy. Restore handles both formats transparently.

### Docker Backup

```bash
# Backup volume
docker run --rm \
  -v ucm-data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/ucm-backup-$(date +%Y%m%d).tar.gz -C /data .
```

---

## Restore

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

1. Go to **Settings → Backup**
2. Select a backup from the list
3. Click **"Restore"** and confirm
4. UCM restarts automatically after restore

### Via API

```bash
# Restore from an existing backup file
curl -X POST https://your-ucm:8443/api/v2/system/backup/restore \
  -H "Cookie: session=YOUR_SESSION_COOKIE" \
  -H "Content-Type: application/json" \
  -d '{"filename": "ucm_backup_20260110_020000.db"}'
```

### Manual Restore (CLI)

**⚠️ Warning:** This requires stopping the UCM service

```bash
# 1. Stop UCM
sudo systemctl stop ucm

# 2. Backup current database (safety)
sudo cp /opt/ucm/backend/data/ucm.db /opt/ucm/backend/data/ucm.db.old

# 3. Restore from backup
sudo cp /opt/ucm/backend/data/backups/ucm_backup_YYYYMMDD_HHMMSS.db \
  /opt/ucm/backend/data/ucm.db

# 4. Fix permissions
sudo chown ucm:ucm /opt/ucm/backend/data/ucm.db
sudo chmod 600 /opt/ucm/backend/data/ucm.db

# 5. Start UCM
sudo systemctl start ucm
```

### Docker Restore

```bash
# Stop container
docker stop ucm

# Restore volume
docker run --rm \
  -v ucm-data:/data \
  -v $(pwd):/backup \
  alpine tar xzf /backup/ucm-backup-20260110.tar.gz -C /data

# Start container
docker start ucm
```

---

## Automated Backups

### Built-in Scheduled Backups (recommended, v2.170+)

UCM can run encrypted database backups on a schedule with no external tooling. Configure them in **Settings → Backup**:

- **Frequency** — daily, weekly or monthly
- **Retention** — keep the N most recent backups; older ones are pruned automatically
- **Encryption** — backups are encrypted with the configured backup password

The job runs from UCM's [background scheduler](Monitoring#background-task-scheduler-v2170) (visible under Settings → System → Scheduler, where you can also trigger it on demand). This is the preferred method — it honours the active database backend (SQLite file copy or `pg_dump` for PostgreSQL) and applies retention consistently.

The cron/systemd recipes below remain available if you prefer to orchestrate backups externally.

### Systemd Timer (Linux)

Create cron job or systemd timer:

```bash
# Edit crontab
sudo crontab -e -u ucm

# Add daily backup at 2 AM
0 2 * * * cp /opt/ucm/backend/data/ucm.db /opt/ucm/backend/data/backups/ucm_backup_$(date +\%Y\%m\%d_\%H\%M\%S).db
```

### Docker Cron

Add to docker-compose.yml:

```yaml
services:
  ucm-backup:
    image: alpine:latest
    volumes:
      - ucm-data:/data
      - ./backups:/backups
    command: sh -c "tar czf /backups/ucm-backup-$$(date +%Y%m%d).tar.gz /data"
    # Run with: docker-compose run --rm ucm-backup
```

---

## Backup Retention

**Manual cleanup:**

```bash
# Keep only last 30 days
find /opt/ucm/backend/data/backups/ -name "ucm_backup_*.db" -mtime +30 -delete
```

---

## API Endpoints

```
POST   /api/v2/system/backup/create              # Create a new backup
GET    /api/v2/system/backup/list                 # List available backups
GET    /api/v2/system/backup/<filename>/download   # Download a backup file
DELETE /api/v2/system/backup/<filename>            # Delete a backup file
POST   /api/v2/system/backup/restore              # Restore from a backup
```

Additional endpoints via Settings:
```
GET    /api/v2/settings/backup                    # List backups (settings context)
POST   /api/v2/settings/backup/create             # Create backup (settings context)
POST   /api/v2/settings/backup/restore            # Restore backup (settings context)
GET    /api/v2/settings/backup/<filename>/download # Download backup
DELETE /api/v2/settings/backup/<filename>          # Delete backup
GET    /api/v2/settings/backup/schedule            # Get backup schedule
PATCH  /api/v2/settings/backup/schedule            # Update backup schedule
GET    /api/v2/settings/backup/history             # Backup history
```

---

## Best Practices

✅ **Do:**
- Create backups before major changes
- Test restore process quarterly
- Keep multiple backup versions
- Store backups offsite
- Backup before upgrades

❌ **Don't:**
- Modify backup files manually
- Store only one backup
- Forget to test restores
- Delete old backups immediately

---

## Troubleshooting

### Backup Button Not Working

Check logs:
```bash
sudo journalctl -u ucm -f
```

Check permissions:
```bash
ls -la /opt/ucm/backend/data/backups/
sudo chown -R ucm:ucm /opt/ucm/backend/data/
```

### Database Locked Error

Stop UCM before manual restore:
```bash
sudo systemctl stop ucm
# ... perform restore ...
sudo systemctl start ucm
```

### Backup File Missing

Check if directory exists:
```bash
sudo mkdir -p /opt/ucm/backend/data/backups
sudo chown ucm:ucm /opt/ucm/backend/data/backups
sudo chmod 700 /opt/ucm/backend/data/backups
```

---

**See also:**
- [System Configuration](System-Config)
- [Troubleshooting](Troubleshooting)
- [API Reference](API-Reference) - Backup API details
