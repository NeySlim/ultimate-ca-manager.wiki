# SSO Authentication

**Version:** 3.11

UCM supports three Single Sign-On protocols, one provider of each, all configured from **Settings → SSO**:

- **LDAP / Active Directory**: direct bind, search-then-bind, over LDAPS or StartTLS (the **Use StartTLS** option)
- **OAuth2 / OpenID Connect**: Microsoft Entra ID (single or multi-tenant), Google, GitHub, Keycloak, Authentik, generic OIDC
- **SAML 2.0**: ADFS, Okta, OneLogin, Keycloak, Shibboleth, generic IdP

Each protocol shares the same provisioning, role mapping, and audit logic.

![Settings, SSO: one provider per type](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/settings-sso.png)

**Configured Providers** lists the three types, each with its state and its actions: test, enable or disable, edit (**Edit SSO Provider**) and delete. The database holds one provider per type: a second LDAP, OIDC or SAML provider is refused. Since 3.11 a type with no provider offers **Configure**, and a disabled provider **Resume setup**: see [Setup assistant](#setup-assistant-311).

![Edit SSO Provider: an OIDC provider with its preset and connection](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/sso.png)

---

## Overview

When a user logs in for the first time through an SSO provider:

1. The provider authenticates the user.
2. UCM resolves the role using the provider's **role mapping** (see below).
3. A local UCM account is auto-provisioned (**Auto-create users on first login**), with the provider attached to it and the identity bound; it has no password, so password login does not open it.
4. The user is signed in with the resolved role, and returns to the page that asked for the sign-in.

The sign-in page asks for the username and password at once and offers SSO, LDAP, client certificate and security key as other ways in. A login for a disabled account is refused without writing to it.

On subsequent logins:

- User attributes (email, display name) are refreshed from the IdP when **Update user info on each login** is on.
- The role is **only** updated if **Sync role from SSO on each login** is enabled on the provider. Otherwise the current UCM role is preserved.

---

<a id="identity-matching--shared-emails-since-v2173"></a>

## Identity matching & shared emails

SSO accounts are identified by the IdP's **stable, immutable identifier**, never by email or username:

- **OIDC** → the `sub` claim (for Microsoft Entra multi-tenant, `<tid>/<sub>`; for GitHub, the numeric `id`)
- **SAML** → the persistent `NameID` (a transient NameID is never used to recognise the account; see the [NameID format](#provider-settings) setting)
- **LDAP** → `entryUUID` / `objectGUID` (configurable per provider via *Stable ID attribute*; auto-detected, falling back to the DN)

This identifier is bound to the account on first login, so a user is recognised across **username and email changes** in the directory, and the email is never an authentication key (which removes the "account pre-hijacking" risk).

**Name and e-mail matching.** A login whose identifier is not bound yet may still match an account by username or e-mail, but only an account this provider is attached to and that is not bound to an identity yet, and never by an e-mail the OIDC IdP marks unverified (`email_verified: false`). A sign-in never attaches its provider to an existing account by itself. It is refused, with an audit entry naming the account, its state and the remedy, when:

- its username belongs to an account it may not open: local, attached to other providers only, bound to another identity, or left by another IdP (`sso_username_conflict`);
- no account matches but its email belongs to an account attached to other providers only, or left by another or an unknown IdP (`sso_email_conflict`).

If it is the same person, attach this provider to the existing account (below); otherwise create an account under the name the provider sends and attach the provider to it.

**Shared emails with local accounts are fine.** An SSO login whose email also belongs to a *local* account provisions a **separate SSO account**: no error, no duplicate-email failure. Email uniqueness is enforced only among **local** accounts.

### Attaching providers to an account

An account may be opened by **several providers**, each with its own stable identity: the same person can sign in through OIDC and SAML, or through two IdPs during a migration. In **Users**, the account panel lists its **Single sign-on providers**, each **Linked**, **Waiting for the first sign-in**, or **Provider deleted**:

- **Attach a provider** adds one to any account (local, of other providers, or left by a deleted provider). The providers it has keep opening it; the next sign-in through the new provider with the account's username or email binds its identity. Every session of the account is closed. Tick **Also remove its local password** to make the account sign in through its providers only. For a Microsoft Entra multi-tenant provider, choose the **Expected tenant**: only a sign-in from that tenant binds the attachment.
- **Reset identity** clears the identity of one attachment whose identity changed at the IdP; the next sign-in with the account's username or verified e-mail binds the new one.
- **Detach** removes one provider. When the last one goes the account becomes local, and an account without a password must set one before it can sign in.

To move an account to another provider, attach the new one, then detach the old one. The local **username is kept**, and role, mTLS certificates, group memberships and history are preserved. These actions need `write:users` and are audited (`user_sso_attach`, `user_sso_reset`, `user_sso_detach`); API: `/api/v2/users/{id}/sso-identities`.

When a provider is deleted, its attachments stay as orphans that keep their identity; a provider created again for the same IdP (same OIDC issuer, SAML entity ID, or LDAP server and base DN) takes them back at sign-in.

---

## Role Mapping

Each SSO provider has:

- A **Default Role**, used when the provider has no mapping rule. **None: refused, or Viewer for a new account under a rule without base role** refuses users no rule matches, and gives Viewer to a new account whose matching rule grants only a custom role. **No access** is different: it admits the user with no permission of its own.
- A list of **role mappings**: `IdP group / claim value → UCM role`. An entry can also grant a **custom role**, alone or next to a base role.

The provisioning section of the form says which case applies (rules set, no rule, nobody can sign in).

### Resolution order

1. Look up the user's groups/claims against the provider's role mapping rules. When several match, the most privileged base role wins (`admin` > `operator` > `auditor` > `viewer` > `none`), and the custom role comes from the first matching entry that names one.
2. If the provider has at least one rule and none matches, the user is **refused** at every SSO sign-in (OIDC, SAML, LDAP), new account or existing one, with an audit entry (`sso_unmapped`). Add a rule for a group every allowed user is in.
3. If the provider has no rule, the user gets the default role; with the default role **None**, the user is refused (`sso_no_default_role`).

An unknown default role is refused when the provider is saved. A passkey or certificate sign-in of an existing account does not go through the mapping. An account attached to several providers follows the rules of the provider of each sign-in.

**Matching.** LDAP group names compare with rule keys and required groups ignoring case, edge spaces and runs of inner spaces (as `cn` does): a rule `pki-admins` matches the AD group `PKI-Admins`. OIDC and SAML groups compare exactly.

### Diagnosing a refused sign-in

A sign-in refused for want of a role is recorded in the audit log as a `login_failure` (quick filter *Failed Logins*), with:

- the group values UCM read (at most 20), or "no group value was read";
- where they were read: the ID token and/or UserInfo (OIDC), the SAML attributes, or the LDAP group search base or `memberOf`;
- when nothing was read through OIDC or SAML, the names of the received claims or attributes that may carry groups: map one of them to `groups`;
- the remedy.

The person refused sees only the refusal message, never the group values. To try a sign-in before enabling a provider, use [Test sign-in](#test-sign-in-oidc-and-saml) (OIDC, SAML) or **Test Mapping** (LDAP).

### Sync role from SSO on each login

By default, after the first login UCM **does not** overwrite the role on subsequent logins. Admins can promote/demote SSO users in UCM and the change sticks.

Enable **Sync role from SSO on each login** on the provider to make UCM re-evaluate the role mapping on every authentication and overwrite the local role with the resolved one.

| Setting | Behavior |
|---|---|
| Off (default) | Role is set on creation, then preserved across logins. Manual UCM changes are kept. |
| On | Role is recomputed from IdP groups/claims on every login. Manual UCM changes are overwritten. With rules set, a user no rule matches is refused rather than kept with the stored role. |

**The last active administrator keeps the role** (3.11). Before, the role sync could demote the last active administrator and leave the installation without one. A sign-in whose rule would take the admin role from the only active administrator now succeeds and keeps that role, and records `role_change_skipped` in the audit log, with the provider, the mapped role and the reason `last_active_admin`. An administrator removed from the admin group at the IdP stays an administrator of UCM while they are the only one: create a second administrator, and the rule applies at their next sign-in. The sign-in test, in the setup assistant and on the provider page, reports the case as **(kept: last active administrator, the rule gives** *role***)**, and the setup assistant names the account.

### Custom roles in the mapping

Each role mapping row has a **Base role** and a **Custom role** column; either can be left empty. The custom role adds its permissions on top of the base role, as when it is assigned from the Users page (administrator-only permissions are never granted by a custom role).

- A mapping naming an unknown base role or custom role is refused when the provider is saved. System roles (Administrator, Operator, Auditor, Viewer, No access) cannot be used as the custom role.
- At creation, the custom role of the matching entry is assigned. With **Sync role from SSO on each login**, it follows the groups on each login and is removed when no entry gives one, but only if the mapping gave it: a custom role assigned by hand in UCM is never replaced nor removed.
- A custom role that a mapping names cannot be renamed or deleted until the mapping changes.
- Custom role changes are recorded in the audit log as `role_change`.

---

## Authentication Source

The user list (**Users**) shows a **Source** column: **Local**, or **SSO** with the names of the attached providers. The **SSO** tab of the list shows the SSO accounts only. In the API, `auth_source` is `local` or `sso`, and `sso_identities` lists the attached providers with their state.

---

## LDAP / Active Directory

- **Bind modes**: simple bind (DN template) or search-then-bind (service account)
- **TLS**: **Use SSL/TLS** (LDAPS, port 636), or **Use StartTLS** on port 389, which upgrades the connection to TLS before any bind with the same certificate verification as LDAPS. A new provider without SSL/TLS uses StartTLS by default. Without either, the bind and user passwords cross the network in clear, and the form warns
- **Enforce 2FA**: LDAP sign-ins ask for the user's enrolled TOTP code or security key, as local sign-ins do; for OIDC and SAML the option only requires the enrolment, and MFA is left to the identity provider
- **Group Membership Attribute**: `memberOf` (Active Directory), `member` (OpenLDAP / RFC 2307) or `uniqueMember`
- **Group Search Base** (optional): the only base of the `member` / `uniqueMember` group search when set. Empty: the parent of the base DN when the directory holds it, then the base DN if that search is refused
- **Group Filter**: optional LDAP filter to scope the group search (`(objectClass=*)` when empty; `memberOf` needs none)
- **Nested groups and primary group (Active Directory)**: off by default. Also reads the groups that contain the user's groups, at any depth, and the primary group (usually RID 513, Domain Users on an English-language domain), so parent groups give their roles. Check the role mapping rules and required groups before turning it on. When that read fails and rules or required groups exist, the login is refused
- **Required Groups (default-deny)**: users must belong to at least one of them to log in

When the groups cannot be read (service account rights, timeout, referral, missing base), the login is refused with "your groups could not be read from the directory", in the response, the log and the audit; it never locks the account by itself.

**Test Mapping** (in **Groups & Role Mapping** of a saved provider) finds a user, reads the groups and decides as the login does, without a password: it shows the access verdict with its reason (rule, required groups, unreadable groups, account disabled in the directory) and a role only for an admitted user. **Test Connection** runs on the saved settings: save the provider first.

LDAP is the only SSO protocol that supports **direct API login**, useful for headless tools:

```bash
curl -X POST https://ucm:8443/api/v2/sso/ldap/login \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"...","provider_id":3}'
```

OAuth2 and SAML require a browser flow.

The saved bind password stays with its server: changing the server, port, TLS settings, bind DN or CA bundle requires typing the password again. The same applies to an OAuth2 client secret when the client ID, an endpoint, the issuer, the JWKS URI or the TLS settings change.

---

## OAuth2 / OIDC

- **OIDC Issuer**: required while ID token verification is on; the signing keys are discovered from `<issuer>/.well-known/openid-configuration` unless a **JWKS URI** is set
- **Authorization URL**, **Token URL**, **Userinfo URL**, **Client ID**, **Client Secret**
- **Provider Preset**: Custom, Microsoft Entra, Google, GitHub (see below)
- **Scopes**: typically `openid email profile groups`
- **Redirect URI** to register at the provider: `https://<ucm-host>:8443/api/v2/sso/callback/oauth2`
- **PKCE** (S256): always used, no setting
- **ID token verification**: **Verify ID token signature (recommended)**, enabled by default

### ID token verification (enabled by default)

UCM validates the `id_token` returned by the provider: signature (via the issuer's JWKS), issuer, audience (client ID), expiry, and nonce binding to the login session. Verification is **fail-closed**: the login is **rejected** if the `id_token` or session nonce is missing, or if any check fails.

Accepted algorithms: RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384, ES512 and EdDSA (Ed25519, Ed448); never `none` nor HS256/384/512. In FIPS mode, EdDSA is accepted only when the FIPS module approves it.

**Prerequisite:** the provider's **OIDC Issuer** must be configured, otherwise OIDC logins fail with `OIDC issuer is not configured`; the form warns.

Verification can be disabled per provider (compatibility setting): the nonce is still checked, but the token contents are then not cryptographically verified. Leave it enabled.

### Presets

| Preset | What it fills |
|---|---|
| Microsoft Entra | Authorization, token and UserInfo URLs and the issuer `https://login.microsoftonline.com/{tenant}/v2.0`: replace `{tenant}` with the directory (tenant) ID everywhere, a provider saved with `{tenant}` left in is refused |
| Google | The URLs and the issuer `https://accounts.google.com` |
| GitHub | GitHub is plain OAuth2, not OpenID Connect, and issues no ID token: the preset turns **Verify ID token signature** off, maps `login` to the username, and the account is recognised by its numeric GitHub `id` |

Discovery URLs of other providers:

| Provider | Discovery URL |
|---|---|
| Keycloak | `https://kc.example.com/realms/{realm}/.well-known/openid-configuration` |
| Authentik | `https://auth.example.com/application/o/{slug}/.well-known/openid-configuration` |

### Groups for role mapping

Role mapping rules compare their keys with the `roles` and `groups` claims, read together from the ID token of the login and from the UserInfo response. Microsoft Entra ID sends them only in the ID token: add the groups claim under *Token configuration* of the app registration (the values are group object IDs, so the mapping keys are these IDs), or define app roles and map their values. Above about 200 groups Entra ID leaves the groups claim out: UCM logs a warning and only app roles can match.

An **Attribute Mapping** row `claim → groups` makes that claim the only source of groups, by exact name or as a dotted path such as `realm_access.roles` (Keycloak realm roles) or `resource_access.<client id>.roles`. A row of the new form (`attribute → groups`) replaces a legacy `groups → attribute` row, which the form then names as no longer read.

### Microsoft Entra multi-tenant

Set the issuer, authorization and token URLs on the `organizations` (or `common`) authority, and list the tenant IDs (GUIDs) under **Accepted tenants (Microsoft Entra multi-tenant)**, one per line. Each token is checked against the issuer of its own `tid`; there is no wildcard. Accepted tenants require ID token verification.

- An identity belongs to its tenant: the same `sub` in two tenants is two accounts, and an account bound from one tenant does not open from another.
- Accepting a tenant trusts its administrators with the names and e-mails of their users: an attachment not bound yet is bound by username or e-mail only from its **Expected tenant**.
- **Tenants whose roles are honoured**: the role mapping reads the app roles and groups of these tenants only. With role mapping rules, users of the other accepted tenants are refused at sign-in; with rules and no tenant listed here, every sign-in is refused (the form warns). Without rules, every accepted tenant gets the default role.

---

## SAML 2.0

- **Metadata**: enter the **IDP Metadata URL** and click **Fetch** to fill the Entity ID, SSO URL, SLO URL and IdP certificate (the fetch uses the TLS settings typed in the form), or fill them by hand
- **Attribute Mapping**: each row maps an attribute sent by the IdP (left) to a UCM field (right): `username`, `email`, `fullname` or `groups`, for example `user.userprincipalname → username`. An attribute takes one row: a second row with the same name is marked and the provider is not saved until one of them changes. An attribute is matched by its Name, never by its FriendlyName
- **Groups for role mapping**: read from the attributes mapped to `groups`, else from `groups` and the Microsoft Entra ID / AD FS group and role claims. Buttons under the mapping add a `→ groups` row for common attributes: Keycloak roles (`Role`) and groups (`member`), LDAP-backed IdPs (`memberOf`), Shibboleth isMemberOf (`urn:oid:1.3.6.1.4.1.5923.1.5.1.1`); nothing new is read until the row is saved. An attribute repeated in the assertion, as Keycloak sends one per role, gives all its values. When Entra ID sends `groups.link` instead of the groups (users in more than 150 groups), UCM logs a warning and no rule can match: emit only the groups assigned to the application, or app roles
- **Service Provider (SP) Endpoints** to register at the IdP: SP Entity ID `https://<ucm-host>:8443/api/v2/sso`, ACS URL `https://<ucm-host>:8443/api/v2/sso/callback/saml`, and the SP Single Logout URL, as published in the SP metadata at `/api/v2/sso/saml/metadata`
- **Single Logout**: a LogoutRequest signed by the IdP, naming its Destination, within the clock window and not seen before, closes the UCM session of its NameID in that browser (unless its SessionIndex names another session), with its WebSocket connections, and gets a LogoutResponse at the IdP SLO URL, signed with the SP key when it is RSA (unsigned otherwise, which a strict IdP refuses). Without an IdP SLO URL the browser returns to the login page
- **SP Certificate (Metadata)**: the certificate published in the SP metadata, by default the HTTPS certificate, or a certificate held by UCM
- **Algorithms**: responses and assertions signed or digested with SHA-1 are refused. An identity provider still using SHA-1 (an older ADFS relying party trust, for instance) must switch to SHA-256

### Strict validation

UCM checks the signature (on the response or the assertion), the issuer, the audience (the SP entity ID), the Destination and Recipient (the ACS URL), the validity window with five minutes of clock skew, and the InResponseTo of the login started in the same browser. Each assertion is accepted once. A refused POST does not cancel the login in progress, which must complete within ten minutes; a login that expired or was started in another tab or browser asks to start again from the login page.

Check that the IdP clock is within five minutes, and that the SP entity ID, ACS URL and issuer the IdP holds match the SP metadata.

**Where the SP URLs come from.** The entity ID and ACS URL are built from the admin **Base URL** (Settings → General), else from the `FQDN` setting, and only when neither is set from the address the request arrived with; the provider form warns when neither is set. Set the Base URL, especially behind a reverse proxy, and compare the URLs with `/api/v2/sso/saml/metadata`. Serve UCM on a host name of its own: the login is tied to the browser by a cookie, which a sibling site under the same parent domain could set.

### Provider settings

- **Allow IdP-initiated login**: accepts responses UCM did not request, such as a login started from the IdP portal. Such a response is checked like any other but cannot be tied to a login started in this browser. Off for new providers: turn it on only if users start from the IdP portal
- **Sign authentication requests**: signs each AuthnRequest with the key of the SP certificate, which must be RSA, and the SP metadata then announces signed requests. Register that certificate at the IdP, from the SP metadata, before turning it on
- **NameID format**: Unspecified (IdP default), Persistent, Email address or Transient, asked of the IdP in each request and published in the SP metadata. Persistent gives UCM a stable identifier; a transient NameID is never used to recognise the account

---

## Setup assistant (3.11)

**Configure**, on a type that has no provider yet (it needs `admin:system`), connects an OIDC, SAML or LDAP provider in one dialog, **Connect an identity provider**, in five steps. The provider stays disabled until the last one. **Resume setup**, on a disabled provider (`write:sso`), takes it back at the **Exchange** step, or where the dialog stood. Each **Next** saves its step: what a step saved stays saved if you close the dialog, which leaves the provider disabled.

1. **Type**: **OpenID Connect** (presets **Microsoft Entra ID**, **Google**, **GitHub**, or **Other (Keycloak, Authentik…)**), **SAML 2.0** (identity provider values **From the metadata URL** or **Typed by hand**) or **LDAP / Active Directory** (**Active Directory**, **OpenLDAP** or **Other**). A preset fills the addresses, scopes and attributes of that provider; a Google or GitHub provider starts with account creation off. **Use the full form** opens **Edit SSO Provider**, for request signing, several Entra tenants, enforced two-factor authentication and the default provider. Nothing is saved at this step.
2. **Exchange**: **To declare at the provider**, the values UCM gives (the **Redirect URI** for OIDC; the **SP Metadata XML URL**, **SP Entity ID**, **Assertion Consumer Service (ACS) URL** and **SP Single Logout URL** for SAML; nothing for LDAP, where a read-only service account is enough), then **To copy from the provider**, the values you enter (client ID and secret, and for Entra the **Directory (tenant) ID**, which composes its URLs; the IdP metadata URL with **Fetch**, or its entity ID, SSO URL and certificate; the LDAP server, bind account, base DN, user and group search). **Next** saves the provider, disabled, then tests it: the authorization address answers, the certificate reads, or the service account binds and the base reads. A failed test offers **Fix** or **Continue anyway**.
3. **Trial**: a real sign-in on the saved provider while it is still disabled. For OIDC and SAML, **Test sign-in** opens the provider in a new window, where you sign in with an account that should get into UCM; the report is the one of [Test sign-in](#test-sign-in-oidc-and-saml), and creates no account and opens no session. For LDAP, name a directory user under **User to try**: UCM binds with the service account and reads that user and their groups. **Continue without a successful trial** skips it.
4. **Roles**: the **Groups received** by the trial, each with **Add a rule**, which adds a role mapping rule for that group; the **Default Role** (or **None: refuse whoever no rule matches**), **Create accounts at the first sign-in** and **Sync the role at each sign-in**. **Next** saves them.
5. **Activation**: a summary (type, name, trial result, rules, default role, role sync), the trial again with these roles (recommended for OIDC and SAML, since it shows the role each account will get), and **Activate**, which enables the provider: it then appears on the sign-in page. A confirmation is asked first when the trial shows an administrator losing that role at their next sign-in, when no trial succeeded, when the trial cannot tell whether role sync changes an existing account's role, or when no role rule is set.

**Finish** is offered once the provider is enabled.

## Test sign-in (OIDC and SAML)

**Test sign-in**, beside **Test Connection** on a saved OIDC or SAML provider, enabled or not, opens the IdP in a new window where you sign in with the identity to try. The IdP returns to the login's own redirect URI or ACS URL, so nothing more is registered at the IdP, and UCM runs the login's checks unchanged. The provider screen then shows:

- the identity read and its stable identifier;
- the groups read and where they were read from;
- the verdict (Accepted or Refused) with its reason, and the role a sign-in would give;
- what would happen to the account: the existing account it opens, or the one it creates, and whether it binds the identity;
- for a refusal for want of a role, a button per received attribute name that adds a `→ groups` row to the attribute mapping, to save before testing again.

Nothing is changed: no session, account, identity or SSO session. The test uses the provider as saved (a form with unsaved changes says so), expires after 10 minutes, is used once, and is recorded in the audit log as `sso_sign_in_test`, never as a login. It needs `write:sso`.

---

## Audit

All SSO events are logged to the audit log:

- `login_success`: user logged in (details record the SSO provider)
- `login_failure`: login refused (bad credentials, no role mapped, account disabled, verification failure, a username or email conflict, groups that could not be read, etc.)
- `role_change`: role updated (e.g. by **Sync role from SSO on each login**)
- `role_change_skipped`: the role sync left the last active administrator's role in place (3.11)
- `sso_sign_in_test`: a Test sign-in, with its verdict
- `sso_provider_created` / `sso_provider_updated` / `sso_provider_deleted`: provider configuration changes
- `user_sso_attach` / `user_sso_reset` / `user_sso_detach`: providers attached to or detached from an account

---

## Upgrading from 2.254

- 3.0 holds one SSO provider per type. A 2.254 database holding two providers of one type stops the upgrade before anything is written: keep one provider of each type in 2.254 first.
- A sign-in whose email belongs to an account of another provider is refused instead of receiving a second account: attach the provider to the existing account.
- OIDC attribute mapping rows to `groups`, ignored by 2.x, are applied: the mapped claim becomes the only source of groups. Check each OIDC provider's attribute mapping before upgrading.
- **Link to SSO** and **Unlink SSO** become **Attach a provider** and **Detach**, and an account may have several providers.

See [UPGRADE.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/UPGRADE.md) for the full list.

---

## See Also

- [User Management](User-Management): local users, roles, properties, Source column
- [User Groups](User-Groups): organizing users into groups
- [WebAuthn Support](WebAuthn-Support): passkeys / security keys
- [mTLS Authentication](MTLS-Authentication): client certificate auth
