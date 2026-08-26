# System Configuration

**Version:** 2.215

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

### Updates
- Manual check and one-click install from GitHub Releases (DEB/RPM installs)
- **Automatic updates** (since v2.215):
  - a daily background check on the chosen channel — **Stable** (releases only) or **Release candidates** (includes prereleases) — fires the `system.update_available` webhook/email event once per new version
  - **unattended install**, off by default: when enabled, UCM downloads the package, verifies it against the release's published SHA256 checksum, installs it at the configured hour and restarts, with a full audit trail. A release without a usable checksum is refused (logged and audited), not installed unverified
  - manual installs also verify the SHA256 whenever the release publishes one
  - Docker deployments cannot self-update: the check and notification still work, update by pulling the new image (`docker compose pull` or a tool like Watchtower)

See [Backup & Restore](Backup-Restore) for the backup format and API.

See [Configuration](Configuration) for environment variables.
