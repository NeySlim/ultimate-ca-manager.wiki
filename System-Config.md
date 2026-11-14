# System Configuration

**Version:** 2.254.1

## Overview

System-wide configuration via Web UI (System Settings).

## Settings Tabs

### General
- System name
- Base URL and Protocol Base URL
- HTTP protocol port and the public ACME settings
- Session timeout (inactivity), max login attempts and lockout duration
- Timezone and date format

The UI language is chosen under **Appearance**. The HTTPS port is set by the `HTTPS_PORT` environment variable.

### Email
- SMTP server
- Port (25, 587, 465)
- Encryption: None, STARTTLS or SSL/TLS (implicit TLS, port 465)
- From address
- Test recipient (defaults to the signed-in user's email since v2.238)
- ☑ Enable expiration notifications: thresholds, include revoked, skip certificates issued over ACME (see [Notifications](Notifications#expiry-alerts))

### Security
- **Password policy** — minimum length, complexity requirements
- **Session duration** — absolute session lifetime; the idle timeout, login attempt limit and lockout duration are under **General**
- **Rate limiting**: API rate limits are set with the `RATE_LIMIT_*` environment variables (see [Security](Security#application-hardening)); the **API Rate Limit** field, never saved nor applied, was removed in 2.243
- **mTLS configuration** — client certificate authentication settings
- **Encryption at rest** — encrypt stored private keys and sensitive data. Shows the count of unencrypted keys and of key files still on disk; **Encrypt remaining keys** (v2.234) encrypts what is still stored in the clear. Disabling encryption is not offered when the key comes from `KEY_ENCRYPTION_KEY`
- **HSTS**, CRL clean-up of expired revoked serials, OCSP response validity, OCSP responder certificate auto-renewal and its window (since 2.243), key recovery dual control

### HTTPS
- TLS certificate and key management
- Certificate auto-follow (since v2.217): the certificate applied to the web UI is remembered, and when it is renewed (auto-renewal included) the HTTPS files are re-materialized and the service restarts by itself. Regenerating a self-signed certificate clears the binding; on Docker a log line asks for a container restart instead
- Bound certificate indicator (since v2.218): the HTTPS section shows which certificate is currently bound, with an unbind button to stop following renewals
- The section states when no certificate is bound (v2.219)
- The picker lists short-lived certificates too (the 30-day floor was removed in v2.236); a revoked or expired certificate is refused

### Database
- Database path and status
- Database size and statistics
- Maintenance operations (vacuum, integrity check). On PostgreSQL in a schema other than `public`, the integrity check counts the tables of the schema in use (v2.251+; it reported 0 before)
- Database reset (danger zone): on PostgreSQL it no longer waits forever on its own request's transaction (v2.251+)

### Backup
- ☑ Automatic backups (daily / weekly / monthly): an interval since the last run, not a time of day
- Key derivation (Auto, PBKDF2 or Argon2id, v2.241; PBKDF2 archives restore on a [FIPS-mode](FIPS-Mode) instance)
- Backup password (encrypts scheduled backups): shows whether one is set; leaving it blank keeps the stored one (v2.234)
- Retention period (days), with **Clean up now**; the most recent verified archive and a minimum count are always kept (see [Backup & Restore](Backup-Restore))
- Backup list (download / delete) and restore upload, up to `BACKUP_MAX_UPLOAD_MB` (512 MB by default, v2.251+)
- Administrators only (`admin:system`) since v2.230

### Audit
- The audit log always records every event. The "Enable audit logging" switch and the "Events to log" checkboxes, which changed nothing, were removed in 2.243; forward a subset with the remote syslog categories
- **Log retention**: nothing is purged until an administrator sets a retention (v2.238)
- **Remote syslog**: host, port, UDP / TCP / TLS, line or octet framing (selectable since v2.237), categories, test button. See [Audit Logs](Audit-Logs)

### Scheduler
- Background tasks with their status, last run, duration and failure count, and **Run now**
- Since v2.251 the tasks run in a dedicated scheduler process: the page shows what it last published and warns when that is more than two passes old; **Run now** waits up to 30 seconds, then reports the task as still running. See [Monitoring](Monitoring#background-task-scheduler-v2170)

### Auto-renewal
- Renewal window, sources and notifications; renewal never starts before the last third of a certificate's lifetime (v2.236)
- **Run now** also lists the expiring certificates it left alone and why (v2.238). See [Certificate Operations](Certificate-Operations)

### Updates
- Manual check and one-click install from GitHub Releases (DEB/RPM installs)
- **Automatic updates** (since v2.215):
  - a daily background check on the chosen channel — **Stable** (final releases only) or **Release candidates** (final releases plus rcN prereleases only; alpha/beta/dev tags never qualify) — fires the `system.update_available` webhook/email event once per new version
  - **unattended install**, off by default: when enabled, UCM downloads the package, verifies it against the release's published SHA256 checksum, installs it at the configured hour and restarts, with a full audit trail. A release without a usable checksum is refused (logged and audited), not installed unverified
  - the install outcome is truthful: `system.update_initiated` fires when the install trigger is written, and `system.update_installed` / `system.update_failed` only after the restart, from the update watcher's durable result — success requires the installed package version to match the target
  - manual installs also verify the SHA256 whenever the release publishes one
  - **post-update release notes** (since v2.217, off by default): each user gets a one-time window with the installed version, install date and release notes the next time a new version is running; dismissal follows the account across browsers
  - DEB and RPM upgrades build the new Python environment while the service keeps running, and stop it only to switch over (v2.247); a failed build leaves the previous environment in place. The update screen waits up to ten minutes
  - Docker deployments cannot self-update: the check and notification still work, update by pulling the new image (`docker compose pull` or a tool like Watchtower)

### Deployment (since v2.215)
- **Deploy targets** (admin-only): reusable SSH/SFTP connections to remote hosts, or HTTP API targets (URL, method, encrypted headers, body template). Since v2.233 destination paths, file options and the reload command belong to each certificate or CRL binding, so one target can serve several services; a **same host** preset exists for local services (v2.220)
- Key-based SSH auth (ed25519 key generated by UCM or imported, encrypted at rest; ECDSA P-256 in [FIPS mode](FIPS-Mode)), host key pinned on first connect
- Certificates are attached to targets from the certificate detail view, and CRLs can be deployed whenever they change (v2.233) — see [Deploy Hooks](Deploy-Hooks)

See [Backup & Restore](Backup-Restore) for the backup format and API.

See [Configuration](Configuration) for environment variables.
