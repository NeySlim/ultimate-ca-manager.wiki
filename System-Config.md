# System Configuration

**Version:** 2.200

## Overview

System-wide configuration via Web UI (System Settings).

## Settings Tabs

### General
- FQDN
- Ports (HTTPS/HTTP)
- UI language
- Default certificate validity

### Email
- SMTP server
- Port (25, 587, 465)
- TLS/SSL
- From address
- ☑ Enable expiration notifications

### Security
- **Password policy** — minimum length, complexity requirements
- **Session timeout** — idle and absolute session duration
- **Rate limiting** — login attempt limits and lockout duration
- **mTLS configuration** — client certificate authentication settings
- **Encryption at rest** — encrypt stored private keys and sensitive data

### HTTPS
- TLS certificate and key management
- Redirect HTTP → HTTPS
- HSTS settings

### Database
- Database path and status
- Database size and statistics
- Maintenance operations (vacuum, integrity check)

### Backup
- ☑ Automatic backups (daily / weekly / monthly)
- Backup password (encrypts scheduled backups)
- Retention period (days)
- Backup list (download / delete) and restore upload

See [Backup & Restore](Backup-Restore) for the backup format and API.

See [Configuration](Configuration) for environment variables.
