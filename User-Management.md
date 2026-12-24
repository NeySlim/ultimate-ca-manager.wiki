# User Management

**Version:** 3.12

## Overview

Manage UCM users, roles, and permissions from the **Users** module (Modules menu, group **Administration**; the page is titled **Users and roles**). The list has the tabs **All**, **Active**, **Disabled** and **SSO**, a search on name, username and email, a role filter, **Export the list**, and the **Groups** button for [User Groups](User-Groups). A click on a row opens the user in the inspector.

![Users and roles, with a user open in the inspector](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/users-detail.png)

## First administrator

UCM has no default password: `changeme123` no longer exists. When the database holds no user, the first start creates the administrator `admin` (`INITIAL_ADMIN_USERNAME`) with a password from one source:

| Source | Forced change at first login |
|--------|------------------------------|
| `INITIAL_ADMIN_PASSWORD_FILE` (path of a file holding the password, for example a Docker or Kubernetes secret) | No |
| `INITIAL_ADMIN_PASSWORD` (the value itself) | No |
| Either one with `INITIAL_ADMIN_PASSWORD_FORCE_CHANGE=1` (the Helm chart, for the password it generates) | Yes |
| Neither: a generated password written to `DATA_DIR/initial-admin-password` (mode 0600, never logged) | Yes |

Read a generated password with `sudo cat /opt/ucm/data/initial-admin-password` (DEB/RPM) or `docker exec <container> cat /opt/ucm/data/initial-admin-password`. Its session can only change the password; that change deletes the file. Both variables set at once refuse the start, and they are read only while no account exists. Scripts that logged in as `admin` / `changeme123` after a fresh install must provide the password or read the generated file. See [Installation Guide](Installation-Guide) and [Security](Security).

## User Roles

The built-in roles are defined in the backend and cannot be edited. The lists below are what each role is actually granted (the effective permissions); the Access Control page lists the permissions stored for the role, which are fewer. Review them before handing out the Operator role.

A fifth built-in role, **No access** (`none`), grants nothing, not even `read:dashboard`: the account holds only what its custom role and groups grant, which a custom role or group can limit to chosen CAs (**Scope: CA**). The other built-in roles read the Overview (`read:dashboard`).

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
- Defined by an admin in the **Access Control** module with granular `action:resource` permissions, and attached to a user next to a built-in role (**Users**, open the user, **Edit**)
- A user's effective permissions are the union of the built-in role, the custom role (with the roles it inherits from) and the user's [groups](User-Groups). Changes apply from the user's next request. The **Permissions** section of the user inspector shows them
- Since 3.12 a custom role can also inherit from the built-in Operator, Auditor or Viewer (see [below](#inheriting-from-a-role-312))
- Inheritance follows the parent chain and stops at a missing parent, a loop or 64 levels; a role cannot inherit from itself or from one of its descendants
- A custom role can grant every permission UCM checks except those kept for administrators: `*` and any wildcard, every `admin:*` action, `write:users`, `delete:users`, `read:sso`, `write:sso`, `delete:sso`, `read:deploy`, `write:deploy`, `delete:deploy`, `read:system`, `delete:audit`, `write:ad_connector`, `write:hsm`, `read:instance`, `write:backups` and `write:updates`. A role saved with one of them is refused (`400`); a reserved permission already stored in an older role stays stored but is ignored, and the role editor marks it
- A custom role can grant permissions that no group can, for example `read:private_keys` (private key export) or `export:audit` (reports): grant them to a role only for the users who need them
- `GET /api/v2/rbac/effective-permissions/{user_id}` returns exactly what authorization applies

Creating an X.509 CA on an HSM key needs `read:hsm` besides `write:cas`: add it to the custom roles and API keys that do this.

### Inheriting from a role (3.12)

**Inherits From**, chosen when the role is created, adds what another role gives. Until 3.12 the parent had to be a custom role; since 3.12 ([#516](https://github.com/NeySlim/ultimate-ca-manager/issues/516)) it can also be the built-in **Operator**, **Auditor** or **Viewer**. **Admin** and **No access** cannot be a parent.

- The permissions of a built-in parent are read from the running version of UCM: when an update changes what Operator grants, the roles under it follow.
- What a custom role cannot grant is never inherited.
- The audit log records the parent of a role at its creation and at each change.
- The roles that were already under a built-in one before 3.12 keep exactly their rights, now as their own permissions, and have no parent any more. To make one follow the built-in role, set `inherits_from` with `PUT /api/v2/rbac/roles/{id}`, or create a new role under it.

### Permissions limited to chosen CAs

In a custom role or a group, **Scope: CA** limits the permissions marked **CAs** to the CAs checked there; the others apply to all CAs. `write:cas` is never limited: it is held on every CA. Since 3.10 ([#504](https://github.com/NeySlim/ultimate-ca-manager/issues/504)) it also reads every CA, for roles, groups and API keys alike:

- A `read:cas` limited to some CAs beside `write:cas` no longer narrows what the account reads (CA list, searches, counts, CA pages, the CA names given in import warnings). The role and group editors show `read:cas` checked and locked, with the tooltip **Included in Certificate Authorities: Write, on all CAs**.
- Such a `read:cas` is stored as held on every CA: on upgrade (each role or group changed is logged once), when a role or group is saved, and when an archive is restored. A role whose `write:cas` comes from its parent keeps its stored scope.
- Taking `write:cas` away afterwards leaves `read:cas` on every CA: limit it again by hand. An account meant to read some CAs only must not hold `write:cas`.
- An API key scoped to `write:cas` reads every CA. The session, `/auth/verify` and `GET /api/v2/rbac/effective-permissions/{id}` list `read:cas` among the permissions held on every CA, no longer in `ca_scopes`.

A user whose read rights cover some CAs only opens, from the lists, the command palette and the approvals, the certificates and CAs of those CAs in the inspector (3.10).

## Creating Users

1. **Navigate to Users**
   - Modules → Users (admin only)

2. **Add User**
   - Click **Create User**
   - Enter:
     - Username
     - Email
     - Name (optional)
     - Password (must meet the password policy: 8 characters minimum, with an uppercase letter, a lowercase letter, a digit and a special character by default)
     - Role (admin / operator / auditor / viewer / none), and optionally a custom role

3. **Save**
   - The account is active and can log in immediately. No e-mail is sent.

## Multi-Factor Authentication

Users can enable:
- **TOTP / 2FA** - Time-based one-time passwords
- **WebAuthn / Passkeys** - Security keys and passkeys ([WebAuthn Support](WebAuthn-Support)). A registered key can also be the second factor after a password, next to TOTP
- **mTLS** - Client certificates ([mTLS Authentication](MTLS-Authentication))

Configure in **My Account → Security**. When enabling TOTP, the dialog shows the key under the QR code (3.12) and lists the recovery codes until they are marked as saved. Each code works once, at sign-in, at unlock or to disable 2FA; the row **Backup codes** shows how many are left and **Regenerate** replaces them (3.12, see [User Settings](User-Settings#two-factor-authentication)). Confirming or disabling TOTP, regenerating recovery codes and changing a security key close the account's other sessions.

## User Properties

The user inspector has the sections **Profile**, **Permissions** (effective permissions, for `admin:users`), **API keys**, **Security** and **mTLS Certificates**, and the actions **Edit**, **Reset Password…**, **Disable…** (or **Activate**) and **Delete**. Your own account cannot be disabled or deleted from this page, and editing your own password asks for the current one.

**The last active administrator.** Demoting, disabling or deleting the only active administrator is refused (`409`). Since 3.11 these changes run one at a time: two administrators demoting, deactivating or deleting each other at the same moment could leave no active administrator, and now one of the two is refused. The SSO role sync keeps that account's admin role too (see [SSO Authentication](SSO-Authentication#sync-role-from-sso-on-each-login)).

Each user record includes:
- **Username** and **Email**
- **Role** (admin / operator / auditor / viewer / none / custom)
- **State**: Active or Disabled; disabled users cannot log in
- **2FA** (section Security): whether TOTP is confirmed, a security key is the second factor, and whether the user is exempt from 2FA, with **Reset 2FA** and **Exempt from 2FA** / **Require 2FA**
- **Security keys** (section Security): registered passkeys and security keys. An administrator can disable, enable or remove another user's key here, a lost one for instance; removing the last factor of required 2FA asks for a second confirmation, and each change is audited (see [WebAuthn Support](WebAuthn-Support#lost-keys))
- **mTLS certificates**: mapped client certificates. Deleting a user revokes and deletes them
- **API keys**: an administrator (`write:users`) revokes another user's key that leaked or is no longer used; it stops working at once, and a revoked or expired key can then be deleted
- **Single sign-on providers** (section Profile): the SSO providers attached to the account, with **Attach a provider**, **Reset identity** and **Detach** (see [SSO Authentication](SSO-Authentication#attaching-providers-to-an-account))
- **Created** and **Last access** dates
- **Source**: **Local**, or **SSO** with the names of the attached providers

## Authentication Source

The user list shows a **Source** column so admins can tell at a glance whether a user is local or opened by SSO providers:

- **Local**: created and managed in UCM (local password), no provider attached
- **SSO, *provider names***: one or more SSO providers open the account. An account may have several (OIDC and SAML, or two IdPs during a migration)

In the API, `auth_source` is `local` or `sso`, and `sso_identities` lists the attached providers (`/api/v2/users/{id}/sso-identities` attaches, resets and detaches them).

> ℹ️ Role preservation: a role changed manually in UCM on an SSO user is **kept** between logins, unless the provider has **Sync role from SSO on each login** enabled. See [SSO Authentication](SSO-Authentication).


## API Keys

Generate API keys:
1. Account menu → My Account → API Keys
2. Click **Create Key**
3. Set expiration (90 days recommended)
4. Copy key (shown once!)

Use with API: send the key in the `X-API-Key` header or as `Authorization: Bearer ucm_ak_...`. Both get the key's scopes and need no CSRF token, and a key that fails is refused (`401`) even when a session cookie is present. A bearer token counts as an API key only when it starts with `ucm_ak_`; any other bearer token (an IdP token relayed by an authenticating proxy, for instance) is ignored and the session applies:
```bash
curl -H "X-API-Key: $UCM_API_KEY" \
  https://ucm.example.com:8443/api/v2/cas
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

**Caps:**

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

CSV format: `username,email,full_name,role,password` (header row required). Each password must meet the password policy, except the rule that it must not contain the username; rows that fail are skipped and reported. A row with an unknown role is refused, as on the single-user route. A local account may share its e-mail with an SSO account; an e-mail or username another request took first answers `409` naming it. User ids are never reused.
