# Audit Logs

**Version:** 3.10

UCM records an audit trail in its database. Entries are chained, and since 2.243 sealed with a key derived from the master key, so that editing, inserting or removing entries is reported by the integrity check.

## Overview

Significant actions in UCM are logged (an approval request being queued or rejected is not, see [Approval Workflows](Approval-Workflows#audit-trail)) with:
- **Timestamp** - When the action occurred
- **User** - Who performed the action
- **Action Type** - What was done (create, update, delete, login, etc.)
- **Resource** - What was affected
- **Details** - Additional context
- **IP Address** - Source of the request (since v2.142, resolved via `client_ip()`: honours `X-Forwarded-For` **only** when the request comes from an IP listed in the `UCM_TRUSTED_PROXIES` environment variable (IPs or CIDR networks since v2.224; default: loopback only), otherwise falls back to the direct `remote_addr`. Spoofed `X-Forwarded-For` headers from untrusted networks are ignored.)
- **Hash Chain** - Integrity verification

## Accessing Audit Logs

Open **Activity** in the top bar (the Audit Logs module). The page and the export need `read:audit`, which the built-in Operator and Auditor roles hold. Since UCM 3.0 Phare the page is a journal: a toolbar, a summary of the period (events, successes, failures, users), the rows, and an entry's detail beside them.

![Activity page: the audit log as a journal](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/audit-logs.png)

A certificate's audit entries also appear in the **History** tab of its inspector, for accounts with `read:audit`. Since 3.10 ([#503](https://github.com/NeySlim/ultimate-ca-manager/issues/503)) the tab lists the latest 100 entries of that certificate, written since its creation; before, it showed the entries found among the latest 100 on all certificates, so a busy instance lost them.

In an entry's detail, **Inspect the certificate** (or **View the authority** for a CA) opens the object it names. Since 3.10, when that certificate was deleted and its number now belongs to a later certificate, the button warns instead of opening the later one.

### Filtering

- **Search** - Search in the username, action, details, resource type and IP address (`_` and `%` are taken literally)
- **Operation type** - The selector beside the search (**All operations** by default)
- **Filters** - Dates (the end date includes its whole UTC day), user, result, action codes; **Save these filters** keeps a set under a name, listed under **Saved filters**

### Export

**Export the log** downloads the rows the filters select, in CSV or JSON, up to 10,000 entries (`limit` up to 50,000 on `GET /api/v2/audit/export`): narrow the filters to export a larger log in parts. Before 3.0 the export applied only the date range. The CSV columns are `id`, `timestamp`, `username`, `action`, `resource_type`, `resource_id`, `details`, `ip_address`, `success` and, since 3.10, `foreign_resource`: a script that expects nine columns must accept ten.

### Entries of one object

Since 3.10 ([#503](https://github.com/NeySlim/ultimate-ca-manager/issues/503)) `GET /api/v2/audit/logs` and `GET /api/v2/audit/export` take `resource_id`, the exact id of one object, used with `resource_type` (for instance `resource_type=certificate&resource_id=42`); an index on these two columns, built at the first start of 3.10, serves it.

User, certificate, CA, template and SSH ids are never handed out again (see [Database Backend](Database-Backend#ids-are-never-reused)), so an entry's id keeps naming the object it was written for. A restore can still bring back entries whose id names another object here, or none: those entries carry `foreign_resource: true`, and the detail of such an entry says so instead of opening the object. Under `resource_id` they are left out, unless `include_foreign=true`.

## Integrity Verification

Each entry is chained to the previous one. With a master key (`/etc/ucm/master.key` or `KEY_ENCRYPTION_KEY`), entries are sealed with HMAC-SHA256 under a key derived from it (HKDF-SHA256), since 2.243. Without that key, an entry sealed under it cannot be edited, inserted, relabelled or removed from the middle or the start of the log without the check reporting it. Without a master key, entries are sealed with SHA-256, which anyone able to write the database can recompute, and the check reports the log as not protected. A retention purge removes the oldest entries only and records, sealed, where the log now starts. Entries sealed by earlier versions still verify.

Before 2.243 the chain was plain SHA-256: anyone with write access to the database could edit an entry and recompute the chain behind it.

**Verify integrity**, in the ⋯ menu of the Activity page, runs as a background job since 3.0: the page shows its progress and can cancel it, and the status bar shows it while it runs. `GET /api/v2/audit/verify` joins the verification already running on the same range or starts one, `POST` starts one (409 while another backup, restore or verification runs); either answers within 25 seconds, or `202` with a job to follow at `GET /api/v2/system/jobs/<id>`. It reports one of:

- **intact**: every entry from the first one sealed by the master key on is sealed or bound by it. When the key was changed, the entries sealed under a previous key are reported as no longer attested
- **broken** at entry N: the first entry that fails, and how (edited, not following the entry before it, written without the key after it took over, under a key this server has no record of rotating from, entries removed from the start outside a purge, or an entry added before where the log started). Once the key has sealed an entry, an entry written after it without the key is a break
- **not protected**: no master key, no entry sealed under it yet, or entries under another key that this server has no record of rotating from (after a restore on another host, for instance)

The response gives `status` (`intact`, `broken` or `unprotected`), `first_error_id` and `first_error_code` for a break, `unsealed` (entries written with no seal by older versions) and a `protection` summary (whether the key is available, where the sealed part starts, the key rotation entry and whether it is attested). The checks of where the log starts apply only without `start_id` and `end_id`.

### Master key changes and restores

Changing the master key re-anchors the chain. UCM keeps the ids of the keys it has sealed with in `audit-chain.keys`, beside `master.key` (in the same directory when the key comes from `KEY_ENCRYPTION_KEY`), outside the database. The first entry under a new key records the entries of the previous keys listed there: they are reported as no longer attested, not as verified, until retention removes them. Entries under a key that file does not list are a break. Every entry sealed under the key brings the file up to date, so a missing or older file is rewritten on the next entry.

- Without the file when the first entry under the key is written (a new host, for instance), that entry is the starting point, and entries under other keys leave the log reported as not protected
- A database restored on a host that has already sealed under another key, or a backup taken before a rotation, is reported as a break: the file there does not list the keys of those entries. To start again, change the master key, after removing `audit-chain.keys` in the first case
- Going back to an earlier master key is reported as a break: use a new key

Since 3.0 the master key (KEK) wraps a data key: rotating the data key from Settings → Security leaves every seal verifiable, while a change of the KEK itself is handled as above (see [Security](Security#private-key-protection)).

**Restores.** Since 3.0, an archive that carries the audit log also carries the number of each entry, which its seal covers: a replacing restore writes each archived entry back under its own number and numbers later entries after the highest one, so the restored history verifies. Entries sealed under a master key this server does not hold, and entries written by a merge or from an archive without the numbers (UCM 2.x), do not verify here: the restore report counts them. To recover after a disaster, put the original `master.key` back before restoring.

**Back up `audit-chain.keys` with `master.key`.**

Removing the most recent entries cannot be detected from the database alone. For an audit trail that an administrator of the UCM host cannot rewrite, forward events (every audit event since v2.252) to a remote syslog collector that you operate separately and that stores them write-once (see [Remote Syslog Forwarding](#remote-syslog-forwarding)).

## Log Retention

Configure retention in **Settings → Audit → Log Retention (days)**:
- **0** (default) keeps every entry; the daily task purges nothing until an administrator sets a value
- **7 to 1825 days**: older entries are deleted by a daily task

Before v2.238 the field was disabled and the daily purge failed whenever it had something to delete. API: `GET`/`PUT /api/v2/system/audit/retention` (`retention_days`), and `POST /api/v2/system/audit/cleanup` for a manual run (all three need `admin:system`, except the GET, which needs `read:settings`); `archive_before_delete`, never implemented, is refused.

A second purge route exists: `POST /api/v2/audit/cleanup` (`delete:audit`, admin only), behind **Clean up old logs…** in the ⋯ menu of the Activity page. It takes `retention_days` (raised to 30 when lower, refused above 3650 since 3.0, where it was lowered to it) and **defaults to 90 days**. A bare call purges entries older than 90 days, even when retention is set to 0 (keep forever). Since 2.243 it removes the oldest entries only, as the scheduled retention does: before, it also deleted an old entry behind a newer one, which broke the chain. Each purge is itself logged, sealed, as `audit_cleanup`.

## Action Types

Common action types (non-exhaustive):

| Type | Description |
|------|-------------|
| `login_success` | Successful login |
| `login_failure` | Failed login attempt |
| `logout` | User logout |
| `password_change` | Password changed |
| `mfa_enable` / `mfa_disable` | TOTP 2FA enabled/disabled |
| `mfa_webauthn_enable` / `mfa_webauthn_disable` | Security key turned on/off as second factor (since 2.243) |
| `webauthn_register` / `webauthn_delete` | WebAuthn credential added/removed |
| `webauthn_admin_delete` / `webauthn_admin_disable` / `webauthn_admin_enable` | Another user's security key removed, disabled or enabled by an administrator (since 2.243) |
| `apikey_create` / `apikey_delete` | API key created/deleted |
| `ca_created` | CA created |
| `ca_updated` | CA modified |
| `ca_deleted` | CA deleted |
| `certificate_created` / `cert_created` | Certificate issued (API route / service) |
| `cert_revoked` | Certificate revoked |
| `certificate_renewed` | Certificate renewed |
| `cert_deleted` | Certificate deleted |
| `private_key_exported` | Certificate or CA private key exported, with the format and whether it was password-protected (since 2.243) |
| `user_create` | User created |
| `user_update` | User modified |
| `user_delete` | User deleted |
| `role_change` | User role changed |
| `settings_update` | Settings changed |
| `system_backup` | Backup created (since 3.0 also a failed manual backup, with `success` false and a reason) |
| `system_restore` | Backup restored, one line per restore (also a failed one) |
| `session_locked` | Session locked on demand (3.0) |
| `sso_sign_in_test` | Test sign-in of an SSO provider (3.0), never counted as a login |
| `certificate_local_revocation_lifted` | A revocation UCM never published lifted by an administrator (3.0) |
| `encryption_kek_changed` | The key-encryption key was changed by hand (3.0) |
| `acme.order.approval_waived` | An ACME renewal issued without the approval its policy requires, with the policy and both certificates (3.12) |
| `acme.device.create` / `acme.device.update` / `acme.device.delete` / `acme.device.import` | Device added, changed, removed or imported for ACME attestation (3.12) |
| `acme.device.settings` | Settings of ACME device attestation changed (3.12) |
| `key_recovery.recover_denied` | Key download refused, the approval having expired (3.12) |

Bulk operations use dedicated actions (e.g. `certificates_bulk_revoked`, `certificates_bulk_deleted`, `users_bulk_deleted`). Naming is not uniform across features: protocol and webhook-driven events use dotted names (`certificate.issued`, `certificate.renewed`, `key_recovery.requested`, `acme.order.create`), others use underscores (`ca_offline`, `ca_restored`, `audit_cleanup`). When building SIEM filters, take the names from `GET /api/v2/audit/actions` and from your instance's exported logs.

Since 2.243 every certificate and CA private key export (PEM with key, PKCS#12, PFX, JKS or key file) is recorded as `private_key_exported` with the user, the format and whether the file was password-protected; before, exports left no entry. Key recovery downloads are recorded as `key_recovery.recovered`.

Since 3.12 the entry of a sign-in, of a session unlock or of a 2FA deactivation says when a backup code was used.

## Remote Syslog Forwarding

UCM can forward audit events in real-time to a remote syslog server for SIEM integration, centralized logging, or compliance requirements.

### Configuration

Navigate to **Settings → Audit → Log export**.

| Setting | Description | Default |
|---------|-------------|---------|
| **Send the log to a syslog server** | Toggle syslog forwarding on/off | Off |
| **Syslog server** | Syslog server hostname or IPv4 address (IPv6 is not supported) | — |
| **Port** | Syslog server port (6514 for syslog over TLS) | 514 |
| **Transport** | UDP, TCP, or TLS (RFC 5425) over TCP, with **Verify TLS certificate** | UDP |
| **TCP framing** | TCP only: line (newline-delimited, most collectors) or octet counting (RFC 6587) | Line, octet with TLS |
| **Event types to forward** | Unchecking a category (Certificates, CAs, CSRs, Users, ACME, SCEP, System) stops only its events; every other audit event is forwarded (since v2.252) | All |

Since v2.252 every audit event is forwarded unless its category is unchecked: audit purges, API keys, roles, settings, policies, SSO and the rest included, and ACME covers every ACME event. Users mutes only sign-ins and logouts; account changes and the System events that touch keys, encryption, restores, the database or update settings are always forwarded. A change of the forwarding itself reaches both the previous and the new collector. Entries written inside a transaction, the audit purge included, leave once committed. Leaving every box unchecked is saved as every box.

In [HA mode](High-Availability) a change of the forwarding made on one node reaches every node, its scheduled tasks included, within seconds. Messages use the `local0` facility. The protocol and framing selectors work since v2.237; before, they failed on every choice, so TCP, TLS and octet framing could not be selected from the interface.

### Message Format

Messages follow RFC 5424 with structured data, under the SD-ID `ucm@0` (enterprise number 0 is reserved, so a strict parser may refuse it):

```
<PRI>1 2025-01-15T10:30:00Z ucm-hostname UCM - - [ucm@0 action="certificate_created" user="admin" ip="10.0.0.1"] Certificate issued: myserver.example.com
```

### Test

Use **Test syslog sending** to send a test message to the saved syslog server (save your changes first); the result shows beside the button.

### Protocol Notes

- **UDP**: fire-and-forget, no connection overhead. Use for high-throughput, non-critical logging.
- **TCP**: persistent connection; the transport retransmits lost packets, but syslog has no application-level acknowledgment, so messages sent while the collector is down can still be lost.
- **TCP+TLS**: encrypted TCP connection. Use when logs transit untrusted networks.

> ⚠️ Syslog forwarding errors are logged locally but never prevent audit events from being recorded in the database.

## API Access

```bash
# Get audit logs
curl -X GET "https://ucm:8443/api/v2/audit/logs" \
  -H "X-API-Key: $UCM_API_KEY"

# Entries of one certificate (3.10)
curl -X GET "https://ucm:8443/api/v2/audit/logs?resource_type=certificate&resource_id=42" \
  -H "X-API-Key: $UCM_API_KEY"

# Verify integrity
curl -X GET "https://ucm:8443/api/v2/audit/verify" \
  -H "X-API-Key: $UCM_API_KEY"

# Get syslog config (read:settings)
curl -X GET "https://ucm:8443/api/v2/system/audit/syslog" \
  -H "X-API-Key: $UCM_API_KEY"

# Update syslog config (admin:system)
curl -X PUT "https://ucm:8443/api/v2/system/audit/syslog" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $UCM_API_KEY" \
  -d '{"enabled":true,"host":"syslog.example.com","port":6514,"protocol":"tcp","tls":true,"tls_verify":true,"framing":"octet"}'

# Test syslog connection (admin:system)
curl -X POST "https://ucm:8443/api/v2/system/audit/syslog/test" \
  -H "X-API-Key: $UCM_API_KEY"
```

---

[← Back to Home](Home)
