# Audit Logs

**Version:** 2.243

UCM provides comprehensive audit logging with tamper-proof integrity verification.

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

Navigate to **Audit Logs** in the sidebar.

### Filtering

- **Date Range** - Filter by time period
- **User** - Filter by specific user
- **Action Type** - Filter by action category
- **Search** - Full-text search in details

### Export

Click **Export** to download logs in CSV or JSON format.

## Integrity Verification

UCM uses a hash chain to ensure log integrity:

1. Each log entry includes a hash of the previous entry
2. Any tampering breaks the chain
3. Click **Verify Integrity** to check the chain

```
Entry N: hash = SHA256(Entry N data + Entry N-1 hash)
```

If verification fails, the affected entries are highlighted. Since v2.230 every writer seals its entry, and the check reports the entries it cannot attest instead of restarting the chain after an unsealed one.

## Log Retention

Configure retention in **Settings → Audit → Log Retention (days)**:
- **0** (default) keeps every entry; nothing is purged until an administrator sets a value
- **7 to 1825 days**: older entries are deleted by a daily task

Before v2.238 the field was disabled and the daily purge failed whenever it had something to delete. API: `GET`/`PUT /api/v2/system/audit/retention` (`retention_days`), and `POST /api/v2/system/audit/cleanup` for a manual run; `archive_before_delete`, never implemented, is refused.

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
| `certificate_created` | Certificate issued |
| `cert_revoked` | Certificate revoked |
| `certificate_renewed` | Certificate renewed |
| `certificate_deleted` | Certificate deleted |
| `user_create` | User created |
| `user_update` | User modified |
| `user_delete` | User deleted |
| `role_change` | User role changed |
| `settings_update` | Settings changed |
| `system_backup` | Backup created |
| `system_restore` | Backup restored |

Bulk operations use dedicated actions (e.g. `certificates_bulk_revoked`, `certificates_bulk_deleted`, `users_bulk_deleted`). When building SIEM filters, verify action names against your instance's exported logs.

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
- **TCP** — Persistent connection with delivery acknowledgment. Use when log delivery must be reliable.
- **TCP+TLS** — Encrypted TCP connection. Use when logs transit untrusted networks.

> ⚠️ Syslog forwarding errors are logged locally but never prevent audit events from being recorded in the database.

## API Access

```bash
# Get audit logs
curl -X GET "https://ucm:8443/api/v2/audit/logs" \
  -H "Cookie: session=..."

# Verify integrity
curl -X GET "https://ucm:8443/api/v2/audit/verify" \
  -H "Cookie: session=..."

# Get syslog config
curl -X GET "https://ucm:8443/api/v2/system/audit/syslog" \
  -H "Cookie: session=..."

# Update syslog config
curl -X PUT "https://ucm:8443/api/v2/system/audit/syslog" \
  -H "Content-Type: application/json" \
  -H "Cookie: session=..." \
  -d '{"enabled":true,"host":"syslog.example.com","port":6514,"protocol":"tcp","tls":true,"tls_verify":true,"framing":"octet"}'

# Test syslog connection
curl -X POST "https://ucm:8443/api/v2/system/audit/syslog/test" \
  -H "Cookie: session=..."
```

---

[← Back to Home](Home)
