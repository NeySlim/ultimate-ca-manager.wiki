# Audit Logs

**Version:** 2.242

UCM records an audit trail in its database, with a hash chain that makes tampering evident (not impossible).

## Overview

All significant actions in UCM are logged with:
- **Timestamp** - When the action occurred
- **User** - Who performed the action
- **Action Type** - What was done (create, update, delete, login, etc.)
- **Resource** - What was affected
- **Details** - Additional context
- **IP Address** - Source of the request (since v2.142, resolved via `client_ip()` — honours `X-Forwarded-For` **only** when the request comes from an IP listed in the `UCM_TRUSTED_PROXIES` environment variable (IPs or CIDR networks since v2.224; default: loopback only), otherwise falls back to the direct `remote_addr`. Spoofed `X-Forwarded-For` headers from untrusted networks are ignored.)
- **Hash Chain** - Integrity verification

## Accessing Audit Logs

Navigate to **Administration → Audit Logs**. The page and the export need `read:audit`, which the built-in Operator and Auditor roles hold: both can read and export the whole log.

### Filtering

- **Date Range** - Filter by time period
- **User** - Filter by specific user
- **Action Type** - Filter by action category
- **Search** - Full-text search in details

### Export

Click **Export** to download logs in CSV or JSON format.

## Integrity Verification

UCM chains audit entries with SHA-256 so that edits to stored entries can be detected:

1. Each log entry stores a hash of its own fields and of the previous entry's hash
2. Editing or deleting an entry in the middle of the chain breaks it
3. Click **Verify Integrity** to check the chain

```
Entry N: hash = SHA256(id|timestamp|username|action|resource_type|resource_id|details|success|hash of entry N-1)
```

The hash is not keyed. Anyone with write access to the database can rewrite entries and recompute the chain, or remove the most recent entries, without the check noticing. The chain is **tamper-evident** against accidental or partial edits, not tamper-proof. For an audit trail that an administrator of the UCM host cannot rewrite, forward events to a remote syslog collector that you operate separately and that stores them write-once (see [Remote Syslog Forwarding](#remote-syslog-forwarding)).

If verification fails, the affected entries are highlighted. Since v2.230 every writer seals its entry, and the check reports the entries it cannot attest instead of restarting the chain after an unsealed one.

## Log Retention

Configure retention in **Settings → Audit → Log Retention (days)**:
- **0** (default) keeps every entry; the daily task purges nothing until an administrator sets a value
- **7 to 1825 days**: older entries are deleted by a daily task

Before v2.238 the field was disabled and the daily purge failed whenever it had something to delete. API: `GET`/`PUT /api/v2/system/audit/retention` (`retention_days`), and `POST /api/v2/system/audit/cleanup` for a manual run (all three need `admin:system`, except the GET, which needs `read:settings`); `archive_before_delete`, never implemented, is refused.

A second purge route exists: `POST /api/v2/audit/cleanup` (`delete:audit`, admin only) takes `retention_days` (clamped to 30 to 3650) and **defaults to 90 days**. A bare call deletes every entry older than 90 days, even when retention is set to 0 (keep forever). Each purge is itself logged as `audit_cleanup`.

## Action Types

Common action types (non-exhaustive):

| Type | Description |
|------|-------------|
| `login_success` | Successful login |
| `login_failure` | Failed login attempt |
| `logout` | User logout |
| `password_change` | Password changed |
| `mfa_enable` / `mfa_disable` | TOTP 2FA enabled/disabled |
| `webauthn_register` / `webauthn_delete` | WebAuthn credential added/removed |
| `apikey_create` / `apikey_delete` | API key created/deleted |
| `ca_created` | CA created |
| `ca_updated` | CA modified |
| `ca_deleted` | CA deleted |
| `certificate_created` / `cert_created` | Certificate issued (API route / service) |
| `cert_revoked` | Certificate revoked |
| `certificate_renewed` | Certificate renewed |
| `cert_deleted` | Certificate deleted |
| `user_create` | User created |
| `user_update` | User modified |
| `user_delete` | User deleted |
| `role_change` | User role changed |
| `settings_update` | Settings changed |
| `system_backup` | Backup created |
| `system_restore` | Backup restored |

Bulk operations use dedicated actions (e.g. `certificates_bulk_revoked`, `certificates_bulk_deleted`, `users_bulk_deleted`). Naming is not uniform across features: protocol and webhook-driven events use dotted names (`certificate.issued`, `certificate.renewed`, `key_recovery.requested`, `acme.order.create`), others use underscores (`ca_offline`, `ca_restored`, `audit_cleanup`). When building SIEM filters, take the names from `GET /api/v2/audit/actions` and from your instance's exported logs.

Certificate and CA exports, including private key exports, are not recorded in the audit log in this version. Key recovery downloads are (`key_recovery.recovered`).

## Remote Syslog Forwarding

UCM can forward audit events in real-time to a remote syslog server for SIEM integration, centralized logging, or compliance requirements.

### Configuration

Navigate to **Settings → Audit → Remote Syslog**.

| Setting | Description | Default |
|---------|-------------|---------|
| **Enable** | Toggle syslog forwarding on/off | Off |
| **Host** | Syslog server hostname or IP | — |
| **Port** | Syslog server port | 514 |
| **Protocol** | UDP or TCP | UDP |
| **TLS** | Encrypt TCP connections with TLS, with optional certificate verification | Off |
| **Framing** | TCP only: line (newline-delimited, most collectors) or octet counting (RFC 6587) | Line, octet with TLS |
| **Categories** | Event types to forward (certificates, CAs, CSRs, users, system...) | All |

Messages use the `local0` facility. The protocol and framing selectors work since v2.237; before, they failed on every choice, so TCP, TLS and octet framing could not be selected from the interface.

### Message Format

Messages follow RFC 5424 with structured data:

```
<PRI>1 2025-01-15T10:30:00Z ucm-hostname UCM - - [ucm@0 action="certificate_created" user="admin" ip="10.0.0.1"] Certificate issued: myserver.example.com
```

### Test Connection

Use the **Test Connection** button to send a test syslog message and verify your configuration before relying on it.

### Protocol Notes

- **UDP** — Fire-and-forget, no connection overhead. Use for high-throughput, non-critical logging.
- **TCP** — Persistent connection; the transport retransmits lost packets, but syslog has no application-level acknowledgment, so messages sent while the collector is down can still be lost.
- **TCP+TLS** — Encrypted TCP connection. Use when logs transit untrusted networks.

> ⚠️ Syslog forwarding errors are logged locally but never prevent audit events from being recorded in the database.

## API Access

```bash
# Get audit logs
curl -X GET "https://ucm:8443/api/v2/audit/logs" \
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
