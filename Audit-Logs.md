# Audit Logs

UCM provides comprehensive audit logging with tamper-proof integrity verification.

## Overview

All significant actions in UCM are logged with:
- **Timestamp** - When the action occurred
- **User** - Who performed the action
- **Action Type** - What was done (create, update, delete, login, etc.)
- **Resource** - What was affected
- **Details** - Additional context
- **IP Address** - Source of the request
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

If verification fails, the affected entries are highlighted.

## Log Retention

Configure retention in **Settings > System**:
- **Days to Keep** - Auto-delete old logs (0 = keep forever)
- **Manual Cleanup** - Delete logs older than specified date

## Action Types

| Type | Description |
|------|-------------|
| `auth.login` | User login |
| `auth.logout` | User logout |
| `auth.failed` | Failed login attempt |
| `ca.create` | CA created |
| `ca.update` | CA modified |
| `ca.delete` | CA deleted |
| `cert.issue` | Certificate issued |
| `cert.revoke` | Certificate revoked |
| `cert.renew` | Certificate renewed |
| `user.create` | User created |
| `user.update` | User modified |
| `settings.update` | Settings changed |
| `backup.create` | Backup created |
| `backup.restore` | Backup restored |

## API Access

```bash
# Get audit logs
curl -X GET "https://ucm:8443/api/v2/audit/logs" \
  -H "Authorization: Bearer $TOKEN"

# Verify integrity
curl -X GET "https://ucm:8443/api/v2/audit/verify" \
  -H "Authorization: Bearer $TOKEN"
```

---

[← Back to Home](Home)
