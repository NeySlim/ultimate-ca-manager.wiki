# System Configuration

**Version:** 3.12

## Overview

System-wide configuration through the web interface: **Modules → Administration → Settings** (`/settings`, administrators only).

Since UCM 3.0 every section sits on one page. A table of contents on the left lists the 19 sections, and one save bar at the bottom (**Undo changes**, **Save**, and who saved last) stores every changed section through its usual route: it names the changed fields, checks every bound the page knows before sending, names a section whose save failed, and keeps the pending changes for the tab when you leave the page. `/settings?tab=<section>` opens a section directly (for example `/settings?tab=backup`). Long lists (backups, webhooks, scheduler tasks, connectors, profiles) are tables with a search, a sort and pages, a scheduler task opens in the inspector, and the SMTP, syslog and auto-renewal tests show their result beside their button. A **Change history** panel shows the latest saves of the settings, as the audit log records them.

![Settings](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/settings.png)

The table of contents follows this order, which this page also follows:

| Kind | Sections |
|------|----------|
| **Instance** | General, Appearance & Language, Updates, Scheduler, Database, HTTPS, Backup, About |
| **Security and audit** | Security, SSO, CT, Audit |
| **Notifications and automation** | SMTP, Webhooks, Auto-Renewal, Deployment |
| **Windows integrations** | Microsoft CA, Active Directory, Windows Autoenrollment |

## Instance

### General
- **Syslog hostname**: sent as HOSTNAME in forwarded syslog messages (the machine hostname when empty)
- **Public URL** (the admin Base URL) and **Protocol Base URL**
- **HTTP Protocol Port**: read-only when `HTTP_PROTOCOL_PORT` is set in the service environment, as the DEB and RPM packages do; a change asks for the service restart it needs
- **ACME public vhost**, **ACME public port** and **ACME public TLS certificate ID**
- **Session and Timezone**: **Sign-out after inactivity (minutes)** (at the end of the timeout the screen locks), **Max Login Attempts** (3 at least), **Lockout Duration (minutes)**, **Timezone**, **Date Format** (Short, Long, ISO 8601, European, US) and **Show time in dates**
- **Prometheus metrics**: opt-in `/metrics` endpoint with its bearer token (Generate, Rotate, Enable, Disable). See [Monitoring](Monitoring)

The HTTPS port is set by the `HTTPS_PORT` environment variable (see [Configuration](Configuration)).

### Appearance & Language
- **Theme**: one of seven families (Atelier, Aurore, Sunset, Métal, Verre, Encre, Phosphore), each in Light, Dark or Follow System mode. The same choice is in the theme menu of the top bar. Gray of 2.x is now Atelier, Purple Night is removed (an account or browser set to it opens in Atelier with its mode kept), and an Orange Sunset choice opens in Sunset. See [Themes](Themes)
- **Instance theme**: the family and mode used by every account that has not chosen its own and by the sign-in page (Atelier, System until changed)
- **Layout Mode**: **Force Desktop Layout** keeps the desktop layout on a narrow window (saved in the browser)
- **Interface language**: English, French, German, Spanish, Italian, Portuguese, Ukrainian, Russian, Chinese, Japanese. The built-in help exists in English, French, Spanish, Russian and Chinese; the other languages show the English help with a notice

See [Themes](Themes).

| Atelier | Aurore |
|---------|--------|
| ![Atelier, light](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/theme-atelier-light.png) | ![Aurore, dark](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/theme-aurore-dark.png) |

### Updates
- Manual check and one-click install from GitHub Releases (DEB/RPM installs)
- **Automatic updates**:
  - a daily background check on the chosen **Update channel**: **Stable releases** (final releases only) or **Release candidates (rcN only)** (final releases plus rcN prereleases; alpha, beta and dev tags never qualify) fires the `system.update_available` webhook/email event once per new version
  - **Install updates automatically**, off by default: UCM downloads the package, verifies it against the release's published SHA256 checksum, installs it in the **Install window** and restarts, with a full audit trail. A release without a usable checksum is not installed; one whose package is published before its `.sha256` file waits, audited once per version, and the next check after the file appears installs it
  - `system.update_initiated` fires when the install trigger is written, and `system.update_installed` / `system.update_failed` only after the restart, from the update watcher's durable result: success requires the installed package version to match the target
  - **Show release notes after an update** (off by default): each user gets a one-time window with the installed version, install date and release notes the next time a new version is running
  - DEB and RPM upgrades build the new Python environment while the service keeps running, and stop it only to switch over; a failed build leaves the previous environment in place
- The check and the automatic install stay within the installed major version. The highest final release of the next major version is shown apart, with its own **Upgrade** button and a confirmation: read its release notes and take a backup first
- **In HA**, an update installed from this section or by the automatic install updates the nodes one at a time, each from a verified download of its own package family, and stops at a node that is not back on the new version until an administrator resumes it. A release that requires every node stopped is refused before anything is installed. See [High Availability](High-Availability)
- Docker and Kubernetes cannot self-update (*Not available in a container*): the check and notification still work, deploy the new image instead (`docker compose pull`, the Helm chart, or a tool like Watchtower)

### Scheduler
- **Background tasks** with their state, schedule, last and next run, duration, runs and last result; a task opens in the inspector with **Run now**
- The tasks run in a dedicated scheduler process: the section shows what it last published and warns when it has not reported for a while. **Run now** waits up to 30 seconds, then reports the task as still running
- In HA one node, elected, runs the tasks; **Run now** works from any node and asks the leader. See [Monitoring](Monitoring#background-task-scheduler-v2170) and [High Availability](High-Availability)

### Database
- **Database Statistics**: total certificates, database size, last optimization
- **Maintenance**: **Optimize Database** (on SQLite `VACUUM` then a bounded `ANALYZE`; on PostgreSQL `VACUUM ANALYZE`), **Integrity Check**, **Export Database**
- **Current database** (type, version, tables, size, connection URI, health) and **Switch / migrate database**: test a target `DATABASE_URL`, then **Migrate data and switch** or **Switch (no migration)**. A target holding accounts from a release older than 2.254 is refused before `ucm.env` is written, and a switch cut short resumes when retried on the same target. See [Database Backend](Database-Backend)
- **Danger Zone**: **Reset Database**, which recreates the first administrator by the rules of the [initial administrator password](Configuration#initial-administrator-password)

### HTTPS
- **Current Certificate** with its full SHA-256 fingerprint, and the **Served certificate (SHA-256)**
- **Use UCM Certificate**: choose a managed certificate and **Apply Selected Certificate**; **Apply Custom Certificate** uploads a certificate and its private key (PEM); **Regenerate Self-Signed Certificate**
- The applied certificate is followed: when it is renewed (auto-renewal included) the HTTPS files are rewritten and the TLS listener reloads, without restarting the service or the container (a rolling restart in HA). **Renewed, not served yet** shows while the listener still presents another certificate than the one on disk
- **Bound certificate** names the certificate followed, with **Stop following renewals**. When the bound certificate was renewed without its key (by EST, SCEP or WSTEP), the section says so and offers to open or select the renewed certificate once UCM holds its key
- The picker lists short-lived certificates too; a revoked or expired certificate is refused
- **Name check** (3.11): choosing a certificate checks its names against the address this interface is reached by, the Base URL, `UCM_FQDN` and `FQDN`. A name not covered is named under the selector (**This certificate does not cover** *names*), and applying asks a second confirmation, **Certificate does not match this server's name**, with **Apply anyway**; it warns that browsers will refuse the connection with no option to continue when HSTS is on. The apply itself refuses nothing for a name. API: `GET /api/v2/system/https/name-check?cert_id=N` (`admin:system`) gives the same answer, and `POST /api/v2/system/https/apply` returns it as `data.name_check`
- In HA the certificate is stored in the database and every node serves it

### Backup
- Shown only to `admin:system`: an archive holds every key and secret
- **Schedule**: **Frequency** (Daily, Weekly, Monthly, or *Off, not recommended*), **Retention (days)** with **Clean up now**, and **Size ceiling for all backups (MB)**: retention removes the oldest archives over it, audits each removal, and reports a total it cannot bring under it without removing a protected archive. The section shows the space the stored archives take and the free disk
- **Key derivation**: Automatic (Argon2id when available, PBKDF2 in FIPS mode), PBKDF2 or Argon2id; Argon2id archives cannot be restored on an instance in [FIPS mode](FIPS-Mode)
- **Automatic Backup Password** (12 characters at least): shows whether one is set; leaving it blank keeps the stored one, **Clear password** removes it
- **Create Backup** runs in the background: the section shows its progress, can cancel it and offers the archive once ready
- **Available Backups**: search, sort, download, copy the full SHA-256, delete (one or a selection)
- **Restore from Backup**: upload a `.ucmbkp` file up to the server's ceilings, with its upload progress; the restore runs in the background, every write is refused with 503 while it runs, and a report with a To do list per element stays open after a restore with warnings. See [Backup & Restore](Backup-Restore)
- In HA the archives are stored in PostgreSQL, listed with the node that wrote them and downloadable from any node; they are lost with the database, so download them out of the cluster

### About
- **System Information** (version and system details), **Diagnostic** (download a **Log bundle**), and **Links and resources** (source code and releases, issues, wiki and user guides, license, support)

## Security and audit

### Security
- **Private Key Encryption**: key source, KEK fingerprint, data key version, counts of encrypted and unencrypted keys and of key files still on disk; **Enable Encryption**, **Disable Encryption**, **Encrypt remaining keys**, **Rotate Data Key** and **Back Up Master Key**. Private keys are encrypted under a data key stored in the database and wrapped by `master.key` or `KEY_ENCRYPTION_KEY`, which stays the only secret to back up. In HA these actions work from any node and reach the others within seconds
- **Session key**: **Rotate Session Key** replaces `SECRET_KEY`. With encryption enabled the new key is stored in the database, every node loads it without a restart and the previous key stays accepted for 24 hours, so nobody is logged out; without encryption it is written to `ucm.env` and the service restarts (refused in HA)
- **Two-factor authentication**: **Enforce Two-Factor Authentication**
- **Admin access allowlist**: IP addresses and networks allowed to reach the web interface and the API, locked when `UCM_ADMIN_ALLOWED_NETWORKS` sets it. See [Security](Security#admin-access-allowlist-since-2243)
- **HSTS (Strict Transport Security)**: enable, `includeSubDomains`, max-age; locked when the `UCM_HSTS_*` variables set them
- **OCSP and revocation**: OCSP response validity, OCSP responder certificate auto-renewal and its window, auto-delete expired revoked certificates, auto-purge stale revoked serials
- **Key Recovery**: dual control, and **Approval valid for (hours)** (3.12, [#520](https://github.com/NeySlim/ultimate-ca-manager/issues/520)), from 1 to 720 hours, 168 by default. See [Key Recovery](Key-Recovery#an-approval-expires-312)
- **Password Policy**: minimum length, uppercase, numbers, special characters
- **Anomaly Detection**: the anomalies found in the audit log, with **Refresh**
- **Session and Rate Limits**: **Session Duration (hours)**, the absolute lifetime of a session whatever its activity; the inactivity timeout, login attempts and lockout are under **General**. API rate limits are set with the `RATE_LIMIT_*` environment variables (see [Security](Security#application-hardening)) or `PUT /api/v2/system/security/rate-limit`
- **mTLS Authentication**: client certificate authentication, trusted CA and *required* mode. See [MTLS Authentication](MTLS-Authentication)

### SSO
LDAP, OAuth2/OIDC and SAML providers, one per type, with role mapping, **Test sign-in** and the LDAP mapping test. See [SSO Authentication](SSO-Authentication).

![SSO settings](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/settings-sso.png)

### CT
**Enable Certificate Transparency**, **CT Log URLs**, **Auto-submit new certificates to CT logs**, **Embed SCTs at issuance (pre-certificate flow)** and **Require SCTs**. See [Certificate Transparency](Certificate-Transparency).

### Audit
- The audit log always records every event; forward a subset with the remote syslog categories
- **Log Retention (days)**: 0 keeps every log; with a value (7 to 1825), older entries are deleted every day
- **Log export**: **Send the log to a syslog server** (server, port, transport UDP, TCP or TLS (RFC 5425), TCP framing line or octet counting (RFC 6587), **Verify TLS certificate**), **Event types to forward** (Certificates, Certificate Authorities, Signing Requests, Users and authentication, System and configuration) and **Test syslog sending**. In HA a change reaches every node within seconds. See [Audit Logs](Audit-Logs)

## Notifications and automation

### SMTP
- **Mail relay**: SMTP Server, Port, Encryption (STARTTLS, Implicit TLS or None), Sender, Authentication method (Password, OAuth2 or None), Email format, Test recipient, and **Test sending by SMTP**
- **Email Template** with **Edit Template**
- **Expiry Alerts**: enable, thresholds, recipients, include revoked, **Skip certificates issued over ACME**, **Check Now** (see [Notifications](Notifications#expiry-alerts))

See [Configuration](Configuration#email--notifications).

### Webhooks
HTTP notifications on certificate events: **Add Webhook** (URL, events, secret), **Send a test event**, and the deliveries of each webhook, paged. See [Notifications](Notifications).

### Auto-Renewal
- **Enable automatic renewal**, **Renew when expiring within (days)** and **Eligible sources**; renewal never starts before the last third of a certificate's lifetime
- **Notifications**: email on successful and on failed renewals, and their recipients
- **Run now** runs a renewal pass with the saved settings and lists the expiring certificates it left alone and why. See [Certificate Operations](Certificate-Operations)

### Deployment
- Shown with `read:deploy` (administrators): **Deploy targets**, reusable SSH/SFTP connections to remote hosts or HTTP API targets (URL, method, encrypted request headers, body template, optional TLS trust anchor). Destination paths, file options and the reload command belong to each certificate or CRL binding, so one target can serve several services; **This host** is a preset for local services
- Key-based SSH auth (ed25519 key generated by UCM or imported, encrypted at rest; ECDSA P-256 in [FIPS mode](FIPS-Mode)), host key pinned on first connection (**Reset pinned host key** to re-pin), **Test connection**
- Certificates are attached to targets from the certificate's inspector, and CRLs can be deployed whenever they change. See [Deploy Hooks](Deploy-Hooks)

## Windows integrations

### Microsoft CA
Connections to Microsoft AD CS, with certificate, Basic or Kerberos authentication and an optional WinRM channel. Creating a Kerberos connection, or changing its target, keytab or principal, needs `admin:system`. See [Microsoft CA Integration](Microsoft-CA-Integration).

### Active Directory
UCM's own connections to Active Directory, independent of SSO sign-in: since 3.0 one connector per forest or domain, listed with its health and domain SID. See [Windows Autoenrollment](Windows-Autoenrollment).

### Windows Autoenrollment
MS-XCEP policy discovery and MS-WSTEP issuance for native Windows enrollment (MMC, certreq, GPO autoenrollment). Since 3.0 the section lists the **Windows enrollment profiles**, one per Active Directory realm, each with its issuing CA, templates, connector and keytab, an editor and a checklist; the switches (XCEP, WSTEP, Kerberos) and the SPN are shared by every profile. See [Windows Autoenrollment](Windows-Autoenrollment).

---

See [Backup & Restore](Backup-Restore) for the backup format and API.

See [Configuration](Configuration) for environment variables.
