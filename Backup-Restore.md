# Backup & Restore

**Version:** 1.8.2

## Backup

### Via Web UI

1. **System Settings → Backup**
2. **Click "Create Backup"**
3. **Select What to Backup:**
   - ☑ Database
   - ☑ Certificates
   - ☑ Private keys (encrypted)
   - ☑ Configuration
4. **Download Backup**
   - Encrypted tar.gz file
   - Name: `ucm-backup-YYYYMMDD-HHMMSS.tar.gz`

### Via CLI

```bash
# Manual backup
sudo /opt/ucm/scripts/backup.sh

# Backup stored in:
/opt/ucm/backups/ucm-backup-YYYYMMDD-HHMMSS.tar.gz
```

### Automated Backups

Configure schedule in System Settings:
- Daily at 02:00
- Weekly on Sunday
- Monthly on 1st

Retention: 30 days (configurable)

## Restore

### Via Web UI

1. **System Settings → Backup**
2. **Click "Restore"**
3. **Upload Backup File**
4. **Enter Backup Password**
5. **Select What to Restore:**
   - ☑ Database
   - ☑ Certificates  
   - ☑ Private keys
   - ☑ Configuration
6. **Confirm**
   - UCM restarts
   - Restore completes

### Via CLI

```bash
# Stop UCM
sudo systemctl stop ucm

# Restore
sudo /opt/ucm/scripts/restore.sh /path/to/backup.tar.gz

# Start UCM
sudo systemctl start ucm
```

## Backup Contents

- **Database**: All CAs, certificates, users, settings
- **Certificates**: PEM files in `data/certs/`
- **Private Keys**: Encrypted keys in `data/private/`
- **CRLs**: Generated CRL files
- **Config**: `.env` and system configuration

## Security

- Backups encrypted with AES-256
- Password required for restore
- Private keys double-encrypted
- Safe to store offsite

## Best Practices

- ✅ Automated daily backups
- ✅ Test restore quarterly
- ✅ Store offsite (different location)
- ✅ Encrypt backup storage
- ❌ Don't store passwords with backups
