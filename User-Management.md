# User Management

**Version:** 2.254.1

## Overview

Manage UCM users, roles, and permissions.

## User Roles

The built-in roles are defined in the backend and cannot be edited. The lists below are what each role is actually granted (the effective permissions); the Access Control page lists the permissions stored for the role, which are fewer. Review them before handing out the Operator role.

### Administrator
- Every permission (`*`), including user management, `admin:system`, security-sensitive settings and private key export (`read:private_keys`)

### Operator
- Issue, renew and revoke certificates; manage CSRs and user client certificates
- Create and modify CAs (`write:cas`), CRLs (`write:crl`), the trust store, SSH CAs and certificates, ACME
- Read and change settings (`read:settings`, `write:settings`): general settings that are not security-sensitive, SMTP and e-mail templates, webhooks, notifications, report schedules, and the service restart
- Read and export the full audit log (`read:audit`)
- Approve requests from other users (`write:approvals`) and request key recovery (`write:key_recovery`)
- Read-only on templates, policies, SCEP, EST, HSM
- Cannot export private keys (certificate or CA keys need `read:private_keys`), manage users or templates, or use `admin:system` features (discovery scans, HSM key management, deploy hooks, system logs). Since 2.243 a custom role can add the private key and template permissions, never user management or `admin:*` (see below)

### Auditor
- Read-only on certificates, CAs, CSRs, templates, trust store, CRLs, ACME, SCEP, EST, HSM, SSH, policies, approvals and groups
- Reads and exports the audit log (`read:audit`)
- Sees the Reports page but cannot generate reports: that needs `export:audit`, which no built-in role except Admin holds; since 2.243 a custom role can grant it (see [Reports](Reports))

### Viewer
- Read-only on certificates, user certificates, CAs, CSRs, templates, trust store and SSH
- No access to CRLs, protocols, audit log or reports
- Cannot create or modify anything

### Custom roles
- Defined by an admin in **Administration → Access Control** with granular `action:resource` permissions, and attached to a user next to a built-in role (**Administration → Users**, edit the user)
- Since 2.243 an assigned custom role is applied: a user's effective permissions are the union of the built-in role, the custom role (with the roles it inherits from) and the user's [groups](User-Groups). Changes apply from the user's next request. In 2.242 and earlier the custom role was stored but never applied
- Inheritance follows the parent chain and stops at a missing parent, a loop or 64 levels; a role cannot inherit from itself or from one of its descendants
- A custom role can grant every permission UCM checks except those kept for administrators: `*` and any wildcard, every `admin:*` action, `write:users`, `delete:users`, `read:sso`, `write:sso`, `delete:sso`, `read:deploy`, `write:deploy`, `delete:deploy`, `read:system`, `delete:audit`, `write:ad_connector` and `write:hsm`. A role saved with one of them is refused (`400`); a reserved permission already stored in an older role stays stored but is ignored, and the role editor marks it
- A custom role can grant permissions that no group can, for example `read:private_keys` (private key export) or `export:audit` (reports): grant them to a role only for the users who need them
- `GET /api/v2/rbac/effective-permissions/{user_id}` returns exactly what authorization applies

> **Upgrade note (2.243):** roles assigned before 2.243 start granting their permissions on upgrade. Review existing custom roles and their assignments before upgrading.

## Creating Users

1. **Navigate to Users**
   - Administration → Users (admin only)

2. **Add User**
   - Click "Create User"
   - Enter:
     - Username
     - Email
     - Name (optional)
     - Password (must meet the password policy: 8 characters minimum, with an uppercase letter, a lowercase letter, a digit and a special character by default)
     - Role (admin / operator / auditor / viewer), and optionally a custom role

3. **Save**
   - The account is active and can log in immediately. No e-mail is sent.

## Multi-Factor Authentication

Users can enable:
- **TOTP / 2FA** - Time-based one-time passwords
- **WebAuthn / Passkeys** - Security keys and passkeys ([WebAuthn-Support](WebAuthn-Support)). Since 2.243 a registered key can also be the second factor after a password, next to TOTP
- **mTLS** - Client certificates ([MTLS-Authentication](MTLS-Authentication))

Configure in **My Account**.

## User Properties

Each user record includes:
- **Username** and **Email**
- **Role** (admin / operator / auditor / viewer / custom)
- **Active status** — disabled users cannot log in
- **2FA**: whether TOTP is confirmed, a security key is the second factor, and whether the user is exempt from 2FA. Before 2.243 the user detail showed 2FA as off for every user and never offered **Reset 2FA**
- **Security keys**: registered passkeys and security keys. Since 2.243 an administrator can disable, enable or remove another user's key here, a lost one for instance; removing the last factor of required 2FA asks for a second confirmation, and each change is audited (see [WebAuthn Support](WebAuthn-Support#lost-keys-since-2243))
- **mTLS certificates** — mapped client certificates
- **API keys** — for programmatic access
- **Created** and **Last login** dates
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
2. Click "Create Key"
3. Set expiration (90 days recommended)
4. Copy key (shown once!)

Use with API: send the key in the `X-API-Key` header or, since 2.243, as `Authorization: Bearer ucm_ak_...`. Both get the key's scopes and need no CSRF token, and a key that fails is refused (`401`) even when a session cookie is present. A bearer token counts as an API key only when it starts with `ucm_ak_`; any other bearer token (an IdP token relayed by an authenticating proxy, for instance) is ignored and the session applies.:
```bash
curl -H "X-API-Key: $UCM_API_KEY" \
  https://ucm.example.com/api/v2/cas
```

## Admin API Endpoints

Admin endpoints for user management: `/api/v2/users/*`

```bash
# List users
curl -X GET "https://ucm:8443/api/v2/users" -H "X-API-Key: $UCM_API_KEY"

# Create user
curl -X POST "https://ucm:8443/api/v2/users" -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username":"newuser","email":"user@example.com","role":"operator","password":"..."}'

# Get user
curl -X GET "https://ucm:8443/api/v2/users/{id}" -H "X-API-Key: $UCM_API_KEY"

# Update user
curl -X PUT "https://ucm:8443/api/v2/users/{id}" -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" -d '{"role":"viewer","active":false}'

# Delete user
curl -X DELETE "https://ucm:8443/api/v2/users/{id}" -H "X-API-Key: $UCM_API_KEY"
```

These routes require the admin role, not only the `write:users` permission: a key that belongs to a non-admin gets `403`. With a browser session cookie instead of an API key, every POST, PUT, PATCH and DELETE also needs the `X-CSRF-Token` header returned at login.

See [API-Reference](API-Reference) for details.

## Bulk import (CSV)

`POST /api/v2/users/import` takes a CSV file (multipart form field `file`, file name ending in `.csv`) of users to create in one shot. Admin role only.

**Caps (since v2.142):**

| Limit | Value | Response on overflow |
|-------|-------|----------------------|
| Body size | **5 MB** | `413 Payload Too Large` |
| Row count | **10 000 rows** | Import stops at row 10 000; the response lists the error |

Split larger imports into multiple files.

```bash
# Upload a CSV
curl -X POST "https://ucm:8443/api/v2/users/import" \
  -H "X-API-Key: $UCM_API_KEY" \
  -F "file=@users.csv"
```

CSV format: `username,email,full_name,role,password` (header row required). Each password must meet the password policy, except the rule that it must not contain the username; rows that fail are skipped and reported. A row with an unknown role is refused, as on the single-user route, instead of being created with the least privileged role (since v2.230).
