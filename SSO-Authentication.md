# SSO Authentication

**Version:** 2.133

UCM supports three Single Sign-On protocols, all configured from **Settings → SSO**:

- **LDAP / Active Directory** — direct bind, search-then-bind, with optional StartTLS / LDAPS
- **OAuth2 / OpenID Connect** — Azure AD, Google, GitHub, Keycloak, Authentik, generic OIDC
- **SAML 2.0** — ADFS, Okta, OneLogin, Keycloak, generic IdP

Each protocol shares the same provisioning, role mapping, and audit logic.

---

## Overview

When a user logs in for the first time through an SSO provider:

1. The provider authenticates the user.
2. UCM resolves the role using the provider's **role mapping** (see below).
3. A local UCM account is auto-provisioned with:
   - `auth_source` set to the provider type (`ldap` / `oauth2` / `saml`)
   - `sso_provider_id` set to the provider's ID
   - A sentinel password (`!SSO_NO_PASSWORD!`) so password login is disabled
4. The user is signed in with the resolved role.

On subsequent logins:

- User attributes (email, display name) are refreshed from the IdP.
- The role is **only** updated if **Sync role on every login** is enabled on the provider (since v2.133). Otherwise the current UCM role is preserved.

---

## Email already in use — account linking (since v2.172)

Each account has a unique email. If an SSO login resolves to an email that **already belongs to another account** (typically a local account created during initial setup), UCM does **not** auto-provision a duplicate and does **not** silently merge the two — silently merging on email is an account-takeover risk ("account pre-hijacking"). The login is refused with a clear message and the conflict is written to the audit log.

To resolve it, an administrator **deliberately links** the accounts:

1. Go to **Users**, open the local account, and choose **Link to SSO** (also available from the row actions).
2. Pick the SSO **provider**.
3. Optionally set the **SSO username** — the username the identity provider sends. It defaults to the current username; change it if the SSO login differs (the account is renamed to match so subsequent SSO logins find it).

After linking, the next matching SSO login **adopts** the existing account (role, mTLS certificates, group memberships and history are preserved) instead of creating a new one. **Unlink SSO** converts the account back to a local one; if it never had a password, a password change is forced before it can log in again.

> Linking is an `write:users` (admin) action and is fully audited (`user_link_sso` / `user_unlink_sso`).

---

## Role Mapping

Each SSO provider has:

- A **default role** — used when no mapping rule matches and `default_role` is set.
- A list of **role mappings** — `IdP group / claim value → UCM role`.

### Resolution order

1. Look up the user's groups/claims against the provider's role mapping rules (first match wins).
2. If no rule matches **and** `default_role` is set, the user gets the default role.
3. If no rule matches **and** `default_role` is empty, the user is **denied** (no implicit role).

This makes it explicit when group membership is missing from the IdP — admins must opt in to a default role to allow unmapped users.

### Sync role on every login (since v2.133, issue #81)

By default, after the first login UCM **does not** overwrite the role on subsequent logins. Admins can promote/demote SSO users in UCM and the change sticks.

Enable **Sync role on every login** on the provider to make UCM re-evaluate the role mapping on every authentication and overwrite the local role with the resolved one.

| Setting | Behavior |
|---|---|
| Off (default) | Role is set on creation, then preserved across logins. Manual UCM changes are kept. |
| On | Role is recomputed from IdP groups/claims on every login. Manual UCM changes are overwritten. |

This is configured from **Settings → SSO → [provider] → Role Mapping** with a toggle.

---

## Authentication Source Tracking (since v2.133)

UCM now records where each user comes from, so admins can audit account origins:

- `auth_source` (column on `users`) — `local` | `ldap` | `oauth2` | `saml`
- `sso_provider_id` (column on `users`) — FK to the SSO provider, nullable

The user list (**Settings → Users & Groups**) shows a **Source** badge with both the auth method and the originating provider name (e.g. `LDAP · Corporate AD`, `OAuth2 · Keycloak`).

Existing SSO users are backfilled by migration `024_user_auth_source`, which uses `pro_sso_sessions` history to attribute users to their provider. Any users still showing `local` after the migration are resolved on their next SSO login (in-place backfill).

---

## LDAP / Active Directory

- **Bind modes**: simple bind (DN template) or search-then-bind (service account)
- **TLS**: plain LDAP, StartTLS, or LDAPS (port 636)
- **Group lookup**: configurable `member` / `memberOf` attribute
- **Group filter**: optional LDAP filter to scope group search

LDAP is the only SSO protocol that supports **direct API login** — useful for headless tools:

```bash
curl -k -X POST https://ucm:8443/api/v2/sso/ldap/login \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"...","provider_id":3}'
```

OAuth2 and SAML require a browser flow.

---

## OAuth2 / OIDC

- **Discovery**: paste the OIDC discovery URL, UCM auto-fills endpoints
- **Scopes**: typically `openid email profile groups`
- **Group claim**: configurable (default `groups`)
- **PKCE**: enabled by default

Common providers:

| Provider | Discovery URL |
|---|---|
| Azure AD | `https://login.microsoftonline.com/{tenant}/v2.0/.well-known/openid-configuration` |
| Google | `https://accounts.google.com/.well-known/openid-configuration` |
| Keycloak | `https://kc.example.com/realms/{realm}/.well-known/openid-configuration` |
| Authentik | `https://auth.example.com/application/o/{slug}/.well-known/openid-configuration` |

---

## SAML 2.0

- **Metadata**: paste IdP metadata URL or upload XML
- **NameID format**: typically `emailAddress` or `persistent`
- **Attribute mapping**: configurable claims for username / email / groups
- **Signing**: SP-side signing certificate auto-generated; expose via `/api/v2/sso/saml/{id}/metadata`

---

## Audit

All SSO events are logged to the audit log:

- `sso_login_success` — user logged in (records provider + resolved role)
- `sso_login_denied` — login refused (no role mapped, account disabled, etc.)
- `sso_role_assigned` — role set on first login
- `sso_role_synced` — role updated by **Sync role on every login**
- `sso_role_preserved` *(since v2.133)* — role kept (sync disabled, manual override in UCM)

---

## See Also

- [User-Management](User-Management) — local users, roles, properties, Source column
- [User-Groups](User-Groups) — group-based role inheritance
- [WebAuthn-Support](WebAuthn-Support) — passkeys / security keys
- [MTLS-Authentication](MTLS-Authentication) — client certificate auth
