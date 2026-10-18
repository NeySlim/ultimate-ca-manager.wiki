# User Management

**Version:** 2.242

## Overview

Manage UCM users, roles, and permissions.

## User Roles

### Administrator
- Full system access
- Create/delete users
- Manage all CAs and certificates
- System configuration

### Operator  
- Create certificates
- Revoke certificates
- View all resources
- Cannot modify system settings

### Auditor
- Read-only access with audit log visibility
- View certificates, CAs, CRLs
- Access audit logs and reports

### Viewer
- Read-only access
- View certificates, CAs, CRLs
- Cannot create or modify

### Custom
- Custom role with granular RBAC permissions
- Assigned specific `action:resource` permissions

## Creating Users

1. **Navigate to Users**
   - Admin → User Management

2. **Add User**
   - Click "Create User"
   - Enter:
     - Username
     - Email
     - Password
     - Role (admin / operator / auditor / viewer / custom)
   - ☑ Active status
   - ☑ Require password change on first login

3. **Save**
   - User receives email (if configured)
   - Can login immediately

## Multi-Factor Authentication

Users can enable:
- **TOTP / 2FA** - Time-based one-time passwords
- **WebAuthn / Passkeys** - Security keys and passkeys ([WebAuthn-Support](WebAuthn-Support))
- **mTLS** - Client certificates ([MTLS-Authentication](MTLS-Authentication))

Configure in User Settings → Security.

## User Properties

Each user record includes:
- **Username** and **Email**
- **Role** (admin / operator / auditor / viewer / custom)
- **Active status** — disabled users cannot log in
- **2FA enabled** — TOTP setup status
- **WebAuthn credentials** — registered passkeys/security keys
- **mTLS certificates** — mapped client certificates
- **API keys** — for programmatic access
- **Session history** — login timestamps and IP addresses
- **Source** *(since v2.133)* — `local`, `ldap`, `oauth2`, or `saml`. SSO-provisioned users also expose the originating provider name.

## Authentication Source (since v2.133)

The user list shows a **Source** badge next to each account so admins can tell at a glance whether a user is local or has been provisioned by an SSO provider:

- **Local** — created and managed in UCM (local password)
- **LDAP / OAuth2 / SAML** — auto-provisioned on first SSO login. The badge shows the originating provider (e.g. `LDAP · Corporate AD`).

Backed by two new columns on the `users` table:
- `auth_source` — `local` | `ldap` | `oauth2` | `saml`
- `sso_provider_id` — FK to the `pro_sso_providers` table (nullable)

Existing SSO users are backfilled automatically by migration `024_user_auth_source` (using `pro_sso_sessions` history) and by an in-place backfill on the next SSO login.

> ℹ️ Role preservation: since v2.133, a role changed manually in UCM on an SSO user is **kept** between logins, unless the provider has **"Sync role on every login"** enabled. See [SSO-Authentication](SSO-Authentication).


## API Keys

Generate API keys:
1. User → My Account → API Keys
2. Click "Generate Key"
3. Set expiration (90 days recommended)
4. Copy key (shown once!)

Use with API — API keys are sent via the `X-API-Key` header (not `Authorization: Bearer`):
```bash
curl -H "X-API-Key: $UCM_API_KEY" \
  https://ucm.example.com/api/v2/cas
```

## Admin API Endpoints

Admin endpoints for user management: `/api/v2/users/*`

```bash
# List users
curl -X GET "https://ucm:8443/api/v2/users" -H "Cookie: session=..."

# Create user
curl -X POST "https://ucm:8443/api/v2/users" -H "Cookie: session=..." \
  -H "Content-Type: application/json" \
  -d '{"username":"newuser","email":"user@example.com","role":"operator","password":"..."}'

# Get user
curl -X GET "https://ucm:8443/api/v2/users/{id}" -H "Cookie: session=..."

# Update user
curl -X PUT "https://ucm:8443/api/v2/users/{id}" -H "Cookie: session=..." \
  -H "Content-Type: application/json" -d '{"role":"viewer","active":false}'

# Delete user
curl -X DELETE "https://ucm:8443/api/v2/users/{id}" -H "Cookie: session=..."
```

See [API-Reference](API-Reference) for details.

## Bulk import (CSV)

`POST /api/v2/users/import` accepts a CSV body of users to create in one shot.

**Caps (since v2.142):**

| Limit | Value | Response on overflow |
|-------|-------|----------------------|
| Body size | **5 MB** | `413 Payload Too Large` |
| Row count | **10 000 rows** | `413 Payload Too Large` |

The error message names the cap that was hit. Split larger imports into multiple chunks (recommended: ≤ 5 000 rows per request to leave headroom for retries).

```bash
# Upload a CSV
curl -X POST "https://ucm:8443/api/v2/users/import" \
  -H "Cookie: session=..." \
  -H "Content-Type: text/csv" \
  --data-binary @users.csv
```

CSV format: `username,email,full_name,role,password` (header row required). A row with an unknown role is refused, as on the single-user route, instead of being created with the least privileged role (since v2.230).
