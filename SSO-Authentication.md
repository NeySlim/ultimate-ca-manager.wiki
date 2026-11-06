# SSO Authentication

**Version:** 2.251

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
- **SAML** → the persistent `NameID` (a transient NameID is never used to recognise the account; see the [NameID format](#saml-20) setting)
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
- A list of **role mappings**: `IdP group / claim value → UCM role`. Since 2.244 an entry can also grant a **custom role**, alone or next to a base role.

### Resolution order

1. Look up the user's groups/claims against the provider's role mapping rules. When several match, the most privileged base role wins, and the custom role comes from the first matching entry that names one.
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

### Custom roles in the mapping (since 2.244)

Each role mapping row has a **Base role** and a **Custom role** column; either can be left empty. The custom role adds its permissions on top of the base role, as when it is assigned from the Users page (administrator-only permissions are never granted by a custom role).

- A mapping naming an unknown base role or custom role is refused when the provider is saved. System roles (Administrator, Operator, Auditor, Viewer) cannot be used as the custom role.
- At creation, the custom role of the matching entry is assigned. With **Sync role on every login**, it follows the groups on each login and is removed when no entry gives one, but only if the mapping gave it: a custom role assigned by hand in UCM is never replaced nor removed.
- A custom role that a mapping names cannot be renamed or deleted until the mapping changes.
- Custom role changes are recorded in the audit log as `role_change`.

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

Since 2.243 the saved bind password stays with its server: changing the server, port, TLS settings, bind DN or CA bundle requires typing the password again. The same applies to an OAuth2 client secret when the client ID, an endpoint, the issuer, the JWKS URI or the TLS settings change.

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
- **Attribute mapping**: each row maps an attribute sent by the IdP (left) to a UCM field (right): `username`, `email`, `fullname` or `groups`, for example `user.userprincipalname → username`. Before 2.244 the rows were read the other way round; mappings saved that way, such as `username → email`, keep working.
- **Groups for role mapping** (since 2.244): read from the attributes mapped to `groups`, else from `groups` and the Microsoft Entra ID / AD FS group and role claims. When Entra ID sends `groups.link` instead of the groups (users in more than 150 groups), UCM logs a warning and the default role applies: emit only the groups assigned to the application, or app roles.
- **SP values** to register at the IdP: entity ID `https://<ucm-host>:8443/api/v2/sso`, ACS (and SLO) URL `https://<ucm-host>:8443/api/v2/sso/callback/saml`, as published in the SP metadata at `/api/v2/sso/saml/metadata`
- **SP certificate (metadata)**: the certificate published in the SP metadata, by default the HTTPS certificate, or a certificate held by UCM
- **Algorithms**: since v2.241, responses and assertions signed or digested with SHA-1 are refused. An identity provider still using SHA-1 (an older ADFS relying party trust, for instance) must switch to SHA-256

### Strict validation (since 2.243)

Before 2.243 a response was accepted on its signature alone, and could be replayed. Since 2.243 UCM checks the signature (on the response or the assertion), the issuer, the audience (the SP entity ID), the Destination and Recipient (the ACS URL), the validity window with five minutes of clock skew, and the InResponseTo of the login started in the same browser. Each assertion is accepted once. A refused POST does not cancel the login in progress, which must complete within ten minutes; a login that expired or was started in another tab or browser asks to start again from the login page.

Before upgrading, check that the IdP clock is within five minutes, and that the SP entity ID, ACS URL and issuer the IdP holds match the SP metadata.

**Where the SP URLs come from.** The entity ID and ACS URL are built from the admin **Base URL** (Settings → General), else from the `FQDN` setting, and only when neither is set from the address the request arrived with; the provider form warns when neither is set. Set the Base URL, especially behind a reverse proxy, and compare the URLs with `/api/v2/sso/saml/metadata`. Serve UCM on a host name of its own: the login is tied to the browser by a cookie, which a sibling site under the same parent domain could set.

### Provider settings (since 2.243)

- **Allow IdP-initiated login**: accepts responses UCM did not request, such as a login started from the IdP portal. Such a response is checked like any other but cannot be tied to a login started in this browser. Providers that existed before 2.243 keep it on; new providers have it off: turn it on only if users start from the IdP portal
- **Sign authentication requests**: signs each AuthnRequest with the key of the SP certificate, which must be RSA, and the SP metadata then announces signed requests. Register that certificate at the IdP, from the SP metadata, before turning it on. Before 2.243 the option was saved but never applied, so it has been turned off on existing providers, matching what UCM actually sent
- **NameID format**: unspecified (the IdP default), persistent, email address or transient, asked of the IdP in each request and published in the SP metadata. Persistent gives UCM a stable identifier; a transient NameID is never used to recognise the account. Before 2.243 UCM always asked for unspecified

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
