# SSO Authentication

**Version:** 2.242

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

The login page retries the provider list when it fails to load (for instance after a laptop wakes with the network briefly down) and reselects the LDAP provider last used (since v2.237). A login for a disabled account is refused without writing to it (since v2.230).

On subsequent logins:

- User attributes (email, display name) are refreshed from the IdP.
- The role is **only** updated if **Sync role on every login** is enabled on the provider (since v2.133). Otherwise the current UCM role is preserved.

---

## Identity matching & shared emails (since v2.173)

SSO accounts are identified by the IdP's **stable, immutable identifier**, never by email or username:

- **OIDC** → the `sub` claim
- **SAML** → the persistent `NameID` (transient NameIDs are ignored)
- **LDAP** → `entryUUID` / `objectGUID` (configurable per provider via *Stable ID attribute*; auto-detected, falling back to the DN)

This identifier is bound to the account on first login, so a user is recognised across **username and email changes** in the directory, and the email is never an authentication key (which removes the "account pre-hijacking" risk).

**Shared emails are fine.** An SSO login whose email also belongs to a *local* account simply provisions a **separate SSO account** — no error, no duplicate-email failure. Email uniqueness is enforced only among **local** accounts.

### Merging into an existing account (optional)

If you'd rather have a single account for a person who already has a local account, an administrator can link them:

1. **Users** → open the local account → **Link to SSO** (also in the row actions).
2. Pick the SSO **provider**.

The local **username is kept** (linking never renames it). On the next matching SSO login the account is **adopted** by email, the stable identifier is bound, and role / mTLS certificates / group memberships / history are preserved. **Unlink SSO** converts it back to local (a password change is forced if it never had one).

> Linking is a `write:users` (admin) action and is fully audited (`user_link_sso` / `user_unlink_sso`).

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

The user list (**Administration → Users**) shows a **Source** badge with both the auth method and the originating provider name (e.g. `LDAP · Corporate AD`, `OAuth2 · Keycloak`).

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

LDAP is configured and tested on the SSO provider itself: the former `/api/v2/settings/ldap` routes, which nothing read, were removed in v2.236.

---

## OAuth2 / OIDC

- **Discovery**: paste the OIDC discovery URL, UCM auto-fills endpoints
- **Scopes**: typically `openid email profile groups`
- **Group claim**: configurable (default `groups`)
- **Redirect (callback) URL** to register at the provider: `https://<ucm-host>:8443/api/v2/sso/callback/oauth2`
- **PKCE** (S256): always used, no setting
- **ID token verification**: enabled by default (`id_token_verify`)

### ID token verification (enabled by default)

UCM validates the `id_token` returned by the provider: signature (via the issuer's JWKS), issuer, audience (client ID), expiry, and nonce binding to the login session. Verification is **fail-closed** — the login is **rejected** if the `id_token` or session nonce is missing, or if any check fails.

**Prerequisite:** the provider's **issuer** must be configured, otherwise OIDC logins fail with `OIDC issuer is not configured`. Using the discovery URL fills it automatically; check it when configuring endpoints manually.

Verification can be disabled per provider (compatibility setting) — the nonce is still checked, but the token contents are then not cryptographically verified. Leave it enabled.

Common providers:

| Provider | Discovery URL |
|---|---|
| Azure AD | `https://login.microsoftonline.com/{tenant}/v2.0/.well-known/openid-configuration` |
| Google | `https://accounts.google.com/.well-known/openid-configuration` |
| Keycloak | `https://kc.example.com/realms/{realm}/.well-known/openid-configuration` |
| Authentik | `https://auth.example.com/application/o/{slug}/.well-known/openid-configuration` |

**GitHub** is plain OAuth2, not OpenID Connect: it returns no `id_token`, so the GitHub preset only logs users in when ID token verification is turned off for that provider.

---

## SAML 2.0

- **Metadata**: paste IdP metadata URL or upload XML
- **NameID format**: typically `emailAddress` or `persistent`
- **Attribute mapping**: configurable claims for username / email / groups
- **SP values** to register at the IdP: entity ID `https://<ucm-host>:8443/api/v2/sso`, ACS (and SLO) URL `https://<ucm-host>:8443/api/v2/sso/callback/saml`
- **Signing**: SP-side signing certificate auto-generated; SP metadata exposed via `/api/v2/sso/saml/metadata`
- **Algorithms**: since v2.241, responses and assertions signed or digested with SHA-1 are refused. An identity provider still using SHA-1 (an older ADFS relying party trust, for instance) must switch to SHA-256

---

## Audit

All SSO events are logged to the audit log:

- `login_success` — user logged in (details record the SSO provider)
- `login_failure` — login refused (bad credentials, no role mapped, account disabled, verification failure, etc.)
- `role_change` — role updated (e.g. by **Sync role on every login**)
- `sso_provider_created` / `sso_provider_updated` / `sso_provider_deleted` — provider configuration changes

---

## See Also

- [User-Management](User-Management) — local users, roles, properties, Source column
- [User-Groups](User-Groups) — organizing users into groups
- [WebAuthn-Support](WebAuthn-Support) — passkeys / security keys
- [MTLS-Authentication](MTLS-Authentication) — client certificate auth
