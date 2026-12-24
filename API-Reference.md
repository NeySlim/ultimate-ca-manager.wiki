# REST API Reference

**Version:** 3.12

Guide to the most used routes of the Ultimate Certificate Manager REST API. It does not cover every route: [docs/API_REFERENCE.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/API_REFERENCE.md) in the repository describes them all. Each instance also serves `/api/docs` (Swagger UI) and `/api/docs/apispec.json`, which list every `/api/v2` route with its methods and path parameters; bodies and answers are described here and in docs/API_REFERENCE.md.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Authentication](#authentication)
3. [CA Endpoints](#ca-endpoints)
4. [Certificate Endpoints](#certificate-endpoints)
5. [Dashboard & Stats Endpoints](#dashboard--stats-endpoints)
6. [CRL & OCSP Endpoints](#crl--ocsp-endpoints)
7. [Deploy Hooks Endpoints](#deploy-hooks-endpoints-since-v2215)
8. [AIA CA Issuers Endpoints](#aia-ca-issuers-endpoints)
9. [Discovery Endpoints](#discovery-endpoints)
10. [Reports Endpoints](#reports-endpoints)
11. [SCEP Endpoints](#scep-endpoints)
12. [ACME Devices and Renewals](#acme-devices-and-renewals)
13. [Key Recovery Endpoints](#key-recovery-endpoints)
14. [SSH Endpoints](#ssh-endpoints)
15. [Group and Role Endpoints](#group-and-role-endpoints)
16. [Windows Enrollment Profiles and AD Connectors](#windows-enrollment-profiles-and-ad-connectors)
17. [Background Jobs, Maintenance and Health](#background-jobs-maintenance-and-health)
18. [Error Codes](#error-codes)
19. [Examples](#examples)

---

## Introduction

### Base URL

```
https://<your-server>:8443/api/v2
```

### Format

- **Request**: JSON
- **Response**: JSON
- **Request bodies**: except for file uploads, a JSON object sent with `Content-Type: application/json`. An action whose body is optional may be called without one; since 3.12 a body it cannot read answers `400` and nothing is done (see [below](#actions-that-refuse-an-unreadable-body-312))
- **Encoding**: UTF-8
- **Bulk routes** (`.../bulk/*`) take `{"ids": [...]}` and accept at most **100** identifiers per request (since v2.230); the interface splits a larger selection
- **Listing routes** clamp the page size at both ends. An unrecognised `status` filter is refused (400) on the certificate, SSH certificate, user certificate and SCEP request lists; the other lists (discovery, approvals, ACME orders, EAB credentials, key recovery) ignore it and return no item. ACME accounts, EAB credentials and key recovery requests are paged since 3.0 (`page`, `per_page`, `total` in `meta`)
- **Sorting** (since 3.0): the server-paged lists that sort take `sort_by` and `sort_order` (`asc` or `desc`), compare text alike on SQLite and PostgreSQL, put absent values last and settle ties by `id`. An unknown key answers `400` with the keys allowed in `details.allowed_sort_by`, instead of falling back in silence
- **Success responses** carry `data`, plus `meta` on paginated lists and `message` on some actions; there is no `success` key
- **Long operations** (backup, restore, audit chain verification) answer `202` with a job to follow when they last more than 25 seconds: see [Background Jobs](#background-jobs-maintenance-and-health)
- **Busy or in maintenance**: a write that meets a busy SQLite database, a restore in progress or an HA cluster maintenance answers `503` with `Retry-After`; send it again after that delay
- **Serial numbers**: `serial_number` of certificates and revocations is decimal on every path since 3.0; the interface shows it in colon hex, and the search finds a serial typed in hex

### Actions that refuse an unreadable body (3.12)

Since 3.12 ([#520](https://github.com/NeySlim/ultimate-ca-manager/issues/520)) these actions, which work without a body, refuse one that is not a JSON object: they answer `400` and do nothing. Before, they went ahead without the reason or the options, or answered `200` having changed nothing.

- `approve` of an approval, a SCEP request or a key recovery, and `reject` of a key recovery
- `POST /api/v2/certificates/{id}/renew`, `/api/v2/cas/{id}/reissue-same-key`, `/api/v2/cas/{id}/renew-csr`, `/api/v2/truststore/add-from-ca/{refid}`, `/api/v2/ssh/hosts/{id}/revoke` and `/api/v2/users/{id}/sso-identities/{id}/reset`
- `POST /api/v2/system/updates/install`, `/api/v2/system/maintenance` and `/api/v2/audit/verify`
- the inventory sync and both connection tests of a Microsoft CA, the DNS resolution of the discovery, the DNS UPDATE keys of the ACME proxy, and the custom reports
- the changes to the report schedules, the auto-renewal settings and the name of an API key

The `comment` of an approval, the `reason` of a SCEP rejection, and the `reason` and `note` of a key recovery must be strings (`400` otherwise). A SCEP request can be rejected without a body.

### Required Headers

```http
Content-Type: application/json
```

Authentication is handled via **session cookies** (set automatically on login) or **API keys** (`X-API-Key` header, or `Authorization: Bearer ucm_ak_...`). A key that fails is refused (`401`) even when a session cookie is present. A bearer token counts as an API key only when it starts with `ucm_ak_`; any other bearer token (an IdP token relayed by an authenticating proxy, for instance) is ignored and the session applies.

---

## Authentication

UCM uses session-based authentication. On successful login, the server sets an HTTP-only session cookie that authenticates subsequent requests. For automation, API keys are also supported.

### Password Login

**Endpoint**: `POST /api/v2/auth/login/password`

**Request**:
```json
{
  "username": "admin",
  "password": "your_password"
}
```

**Response**:
```json
{
  "data": {
    "user": {
      "id": 1,
      "username": "admin",
      "role": "admin"
    },
    "role": "admin",
    "permissions": ["*"],
    "csrf_token": "abc123...",
    "force_password_change": false
  }
}
```

**Forced password change.** While `force_password_change` is `true` (the first administrator signed in with the password UCM generated into `DATA_DIR/initial-admin-password`, for instance: UCM 3.0 has no default password), the session may only set a new password with `POST /api/v2/account/password` and `{"new_password": "..."}`, or log out. Every other call answers `403` with `"must_change_password": true`. API keys are not affected: creating one already needs a session past the change.

### mTLS Login

**Endpoint**: `POST /api/v2/auth/login/mtls`

Authenticate using a client certificate presented during the TLS handshake.

### 2FA Completion

**Endpoint**: `POST /api/v2/auth/login/2fa`

Complete two-factor authentication after the password login with a TOTP code or a recovery code, both in `code` (`{"code": "123456"}`). Since 3.12 a recovery code is matched whatever its case, spaces or dashes.

When the password login answers `"requires_2fa": true`, its `methods` list names the second factors the account has: `totp` and/or `webauthn` (a registered security key). A key answers with `POST /api/v2/auth/login/2fa/webauthn/options`, then `POST /api/v2/auth/login/2fa/webauthn/verify` with `{"response": {...}}` from `navigator.credentials.get()`, one attempt per challenge. Failures with either factor count toward the same 2FA lockout. See [WebAuthn Support](WebAuthn-Support#second-factor-after-a-password).

An administrator (`write:users`) manages another user's keys with `GET /api/v2/users/{id}/webauthn`, `PATCH /api/v2/users/{id}/webauthn/{key_id}` (`{"enabled": false}`) and `DELETE /api/v2/users/{id}/webauthn/{key_id}`. Removing or disabling the last second factor of an account whose 2FA is required answers `409` (`reason: last_second_factor`) until repeated with `?confirm=last_factor`; the user then enrols a factor again at the next login. Each change is audited.

### Two-Factor Settings of the Account

These routes need a signed-in session; an API key cannot use them.

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v2/account/2fa/enable` | Start TOTP: `qr_code` and the key it holds, `secret` |
| POST | `/api/v2/account/2fa/confirm` | Confirm with `{"code": "123456"}`; answers the eight `backup_codes`, once |
| POST | `/api/v2/account/2fa/disable` | `{"code": "123456"}`, or `{"backup_code": "1A2B-3C4D-5E6F-7A8B"}` |
| GET | `/api/v2/account/2fa/recovery-codes` | How many codes are left (`count`); the codes are never returned again |
| POST | `/api/v2/account/2fa/recovery-codes/regenerate` | `{"code": "123456"}`, an authenticator code only; answers the new `backup_codes`, once |

### Verify Session

**Endpoint**: `GET /api/v2/auth/verify`

Check if the current session is valid. Since 3.0 the answer also names the sign-in method and its provider (`auth_method`, `auth_provider`), the second factors (`mfa`), when the session ends (`session`) and `user.full_name`.

Permissions held on some CAs only are listed in `ca_scopes` (`{permission: [CA id, ...]}`), as in `meta.ca_scopes` of `GET /api/v2/rbac/effective-permissions/{id}`. Since 3.10 `write:cas` includes `read:cas` on every CA ([#504](https://github.com/NeySlim/ultimate-ca-manager/issues/504)): `read:cas` is then listed among the permissions held on every CA, no longer in `ca_scopes`, and an API key scoped to `write:cas` reads every CA. See [User Management](User-Management#permissions-limited-to-chosen-cas).

### Lock and Unlock a Session (since 3.0)

**Lock**: `POST /api/v2/auth/lock` locks the session at once, in every tab of the browser (audited `session_locked`). Until its own account unlocks it, every route answers `401` with the problem type `urn:ucm:problem:session-locked`, and its WebSocket connections are closed on every node. A lock the session store did not take answers `409` `urn:ucm:problem:session-lock-not-stored`: send it again.

**Unlock**, with the account's own credentials, audited and rate limited as the sign-in:

```http
POST /api/v2/auth/unlock/password                 # then /api/v2/auth/unlock/2fa (TOTP or recovery code) when a second factor is due
POST /api/v2/auth/unlock/2fa/webauthn/options
POST /api/v2/auth/unlock/2fa/webauthn/verify
POST /api/v2/auth/unlock/certificate              # the client certificate of the account
POST /api/v2/auth/unlock/webauthn/options         # a passkey
POST /api/v2/auth/unlock/webauthn/verify
```

### Available Auth Methods

**Endpoint**: `GET /api/v2/auth/methods`

Detect which authentication methods are enabled on the server.

### Password Reset

**Request reset**: `POST /api/v2/auth/forgot-password` with `{"email": "..."}` (3 requests per hour). The e-mailed link, valid one hour, is built from the Base URL, else the server FQDN, never from the request's Host. The answer is 503 when e-mail is not configured or when neither the Base URL nor the FQDN is set; otherwise it is the same whether or not the address exists.

**Complete reset**: `POST /api/v2/auth/reset-password`

### Logout

**Endpoint**: `POST /api/v2/auth/logout`

Ends the session and closes its WebSocket connections on every node.

### Using Session Cookies

```bash
# Login and save session cookie to file
curl -sk -X POST https://localhost:8443/api/v2/auth/login/password \
     -H "Content-Type: application/json" \
     -c cookies.txt \
     -d '{"username":"admin","password":"your_password"}'

# Use the session cookie for subsequent requests
curl -sk -b cookies.txt \
     https://localhost:8443/api/v2/cas
```

**CSRF token.** With a session cookie, every `POST`, `PUT`, `PATCH` and `DELETE` must also carry the `csrf_token` returned by the login response in an `X-CSRF-Token` header, or the server answers `403 CSRF validation failed`. The token is valid for 24 hours. Requests authenticated with an API key (`X-API-Key`, or `Authorization: Bearer`) are exempt, which is why API keys are the simpler choice for scripts.

```bash
# Login, keep the cookie and the CSRF token
CSRF=$(curl -sk -X POST https://localhost:8443/api/v2/auth/login/password \
     -H "Content-Type: application/json" \
     -c cookies.txt \
     -d '{"username":"admin","password":"your_password"}' | jq -r '.data.csrf_token')

# State-changing request with the session cookie
curl -sk -X POST https://localhost:8443/api/v2/crl/1/regenerate \
     -b cookies.txt \
     -H "X-CSRF-Token: $CSRF"
```

### Using API Keys

For automation, create an API key in **My Account → API Keys** (`/account?tab=api-keys`) and pass it as `X-API-Key: ucm_ak_...` header. No login or session management is required.

```bash
curl -sk https://localhost:8443/api/v2/cas \
     -H "X-API-Key: ucm_ak_your_api_key_here"
```

---

## CA Endpoints

### List CAs

**Endpoint**: `GET /api/v2/cas`

**Permission**: `read:cas`

**Query Parameters**:
```
?search=example          # Substring of the CA name
&ca_tag=Production       # Effective tag, any case, repeatable; empty for no tag (since 3.12)
?page=1
&per_page=20             # default: 20, max: 100
```

Without `page` or `per_page`, every CA is returned in one response.

Since 3.12 ([#499](https://github.com/NeySlim/ultimate-ca-manager/issues/499)) each CA carries `tag` (its own, or `null`), `effective_tag` (its own, else that of its nearest tagged parent) and `tag_inherited`. `ca_tag` leaves out the CAs the caller does not read through `read:cas`; a tag no CA carries gives an empty list. A tag only sorts: no permission or certificate depends on it.

**Response** (abridged; each item is the same CA object as `GET /api/v2/cas/{id}`):
```json
{
  "data": [
    {
      "id": 1,
      "refid": "...",
      "name": "My Root CA",
      "common_name": "My Root CA",
      "serial": "1A2B3C4D5E6F",
      "type": "root",
      "is_root": true,
      "parent_id": null,
      "status": "Active",
      "key_type": "RSA 4096",
      "hash_algorithm": "SHA-384WITHRSAENCRYPTION",
      "valid_from": "2026-01-01T00:00:00Z",
      "valid_to": "2046-01-01T00:00:00Z",
      "has_private_key": true,
      "certs": 45,
      "created_at": "2026-01-01T00:00:00Z"
    }
  ],
  "meta": {
    "total": 3,
    "page": 1,
    "per_page": 20,
    "total_pages": 1
  }
}
```

### Get a CA

**Endpoint**: `GET /api/v2/cas/{id}`

**Permission**: `read:cas`

**Response** (abridged):
```json
{
  "data": {
    "id": 1,
    "refid": "...",
    "name": "My Root CA",
    "common_name": "My Root CA",
    "organization": "Example Inc.",
    "country": "FR",
    "serial": "1A2B3C4D5E6F",
    "type": "root",
    "is_root": true,
    "parent_id": null,
    "status": "Active",
    "key_type": "RSA 4096",
    "hash_algorithm": "SHA-384WITHRSAENCRYPTION",
    "valid_from": "2026-01-01T00:00:00Z",
    "valid_to": "2046-01-01T00:00:00Z",
    "subject": "CN=My Root CA,O=Example Inc.,C=FR",
    "issuer": "CN=My Root CA,O=Example Inc.,C=FR",
    "pem": "-----BEGIN CERTIFICATE-----\n...",
    "cdp_enabled": true,
    "cdp_url": "http://pki.example.com:8080/cdp/...",
    "ocsp_enabled": true,
    "ocsp_url": "http://pki.example.com:8080/ocsp",
    "has_private_key": true,
    "offline": false,
    "uses_hsm": false,
    "created_at": "2026-01-01T00:00:00Z"
  }
}
```

### Create a CA

**Endpoint**: `POST /api/v2/cas`

**Permission**: `write:cas`

**Request**:
```json
{
  "type": "intermediate",
  "parentCAId": 1,
  "commonName": "My Issuing CA",
  "organization": "Example Inc.",
  "organizationalUnit": "PKI Services",
  "country": "FR",
  "state": "Ile-de-France",
  "locality": "Paris",
  "keyAlgo": "RSA",
  "keySize": "4096",
  "validityYears": 10
}
```

`keyAlgo` is `RSA`, `ECDSA` or `EC` (case-insensitive) with an optional `keySize`, or a full label such as `RSA-4096` or `EC-P384`. Anything else is refused with a 400. Without them the key follows the issuance default: RSA-2048 with SHA-256, or the first type a policy accepts; a new intermediate CA never takes a hash below its parent's key or its own.

`validityYears` (10 by default) or `validityDays`, which wins when both are sent, sets the validity: at least one day, ending before 9999-12-31T23:59:59Z (since 3.9 there is no ceiling of fifty years; a value out of range answers `400`). `no_expiry: true` (or `noExpiry`), without either, creates a root, or an intermediate under a parent without expiry, with notAfter 99991231235959Z; it is refused in CA/Browser Forum mode, under a parent that has an end and under a policy that caps the validity ([#497](https://github.com/NeySlim/ultimate-ca-manager/issues/497)).

`parentCAId` is required for `"type": "intermediate"`: without it the request answers `400` (2.x created a self-signed root). A CA on an HSM key (`hsm_key_id`, or `hsm_provider_id` for a new key) needs `read:hsm` besides `write:cas` since 3.0, and one HSM key backs one authority.

`tag` (since 3.12) is optional, under the rules of [Update a CA](#update-a-ca).

**Response**: `201` with the new CA object (same shape as `GET /api/v2/cas/{id}`) in `data`.

### Export a CA

**Endpoint**: `GET` or `POST /api/v2/cas/{id}/export`

**Permission**: `read:cas` for the certificate; exporting the CA **private key** (`include_key`, `pkcs12`, `pfx`, `key`, `jks`) also needs `write:cas` and `read:private_keys`, which only Admin holds among the built-in roles (a custom role can grant it). Each key export is recorded in the audit log (`private_key_exported`). A CA whose key is in an HSM cannot export it (409).

**Parameters** (query string for `GET`, JSON body for `POST`):
```
format=pem            # pem, der, pkcs7 (p7b), pkcs12, pfx, key
include_key=false     # true/false
include_chain=false   # true/false
password=...          # protects pkcs12/pfx, or encrypts the PEM key
chain_variant=auto    # auto, primary or cross:<id> (since v2.247)
```

A password, a key-bearing format or `include_key=true` is refused on `GET` (400): send those requests as `POST` with a JSON body. Since 3.0 the route reads only the options it lists, from the query string of a `GET` or the JSON object body of a `POST`, and answers `400` to anything else (a name given twice included). `include_key` and `include_chain` are strict booleans (`"false"` in JSON or `1` in a query string answer `400`), and `include_key` with `der`, `p7b` or `pkcs7` answers `400` instead of a file without the key. A PEM key exported with a password is PKCS#8 encrypted with it.

**Response**: the file itself (`Content-Disposition: attachment`), not JSON: `.crt` / `.pem` for PEM, `.der`, `.p7b`, `.p12`, `.key`.

```bash
# CA certificate with its chain
curl -sk -H "X-API-Key: $UCM_API_KEY" \
  "https://localhost:8443/api/v2/cas/2/export?format=pem&include_chain=true" -o ca-chain.pem

# CA as PKCS#12 with its key (POST, password in the body)
curl -sk -X POST -H "X-API-Key: $UCM_API_KEY" -H "Content-Type: application/json" \
  -d '{"format":"pkcs12","include_key":true,"password":"a-strong-password"}' \
  https://localhost:8443/api/v2/cas/2/export -o ca.p12
```

### Revoke a CA

**Endpoint**: `POST /api/v2/cas/{id}/revoke`

**Permission**: `write:cas`

**Request**:
```json
{
  "reason": "cACompromise",
  "invalidity_date": "2026-01-15T00:00:00Z"
}
```

**Reasons** (RFC 5280 names, matched case-insensitively): `unspecified`, `keyCompromise`, `cACompromise`, `affiliationChanged`, `superseded`, `cessationOfOperation`, `certificateHold`, `privilegeWithdrawn`, `aACompromise`. The snake_case spellings (`key_compromise`, `ca_compromise`...) are accepted as aliases. `invalidity_date` is optional. `GET /api/v2/revocation-reasons` returns the list.

**Response**: the revoked CA object in `data`, with `"message": "CA revoked"` and any `warnings`.

Since 2.243, when a revocation policy requires approval (policies of the parent CA and of the CA itself), the CA is not revoked yet: the answer carries `approval_required: true`, the `approval_id`, `request_type: "ca_revocation"`, `policy_name` and `status: "pending_approval"`. The approval revokes with the stored reason and invalidity date. See [Approval Workflows](Approval-Workflows#revocation-since-2243).

### Update a CA

**Endpoint**: `PATCH /api/v2/cas/{id}`

**Permission**: `write:cas`

**Request** (all fields optional):
```json
{
  "name": "Updated CA Name",
  "tag": "Production",
  "ocsp_enabled": true,
  "ocsp_url": "http://ocsp.example.com",
  "cdp_enabled": true,
  "cdp_url": "http://pki.example.com/crl/1.crl"
}
```

`tag` (since 3.12) is at most 64 characters, without control characters; `""` or `null` removes it, and the CA then shows the tag of its nearest tagged parent. A tag another CA already carries in another case is stored in that spelling.

### Delete a CA

**Endpoint**: `DELETE /api/v2/cas/{id}`

**Permission**: `delete:cas`

**Response**: `204 No Content`

> A CA cannot be deleted (409) while it has intermediate CAs, issued certificates (revoked ones included), a SCEP profile or another service bound to it, or while a setting names it (the default ACME issuing, SCEP, EST, TSA or mTLS CA, an EST label); the message names the blocker. Since 3.8 it is also refused while it holds certificates or revocation records and another record of its subject and key stays and publishes its revocations. Deleting it withdraws the mTLS enrollments of the certificates it signed and ends the sessions they opened. To delete it with its sub-CAs and certificates, see [Delete a CA with what it issued](#delete-a-ca-with-what-it-issued-since-38).

### Delete a CA with what it issued (since 3.8)

**Endpoints**: `GET /api/v2/cas/{id}/delete-tree` (preview, changes nothing), `POST /api/v2/cas/{id}/delete-tree` with `{"confirm": "<CA name>", "revocation_reason": "cessationOfOperation"}`

**Permission**: `delete:cas` and `delete:certificates`, the latter covering every CA of the tree

Deletes the CA, every sub-CA below it and every certificate they issued in one transaction, or nothing ([#490](https://github.com/NeySlim/ultimate-ca-manager/issues/490)). `confirm` must be the CA's name (`name` of the preview). Certificates still valid are deleted without being revoked, except those of a CA in CA/Browser Forum mode: these, suspended ones included, are revoked first for `revocation_reason` (`keyCompromise`, `affiliationChanged`, `superseded`, `cessationOfOperation` or `privilegeWithdrawn`; default `cessationOfOperation`), which needs `write:certificates` on their CA and, for anyone but an administrator, no revocation policy requiring approval. Those revocations stay if the deletion then fails (`details.revoked`).

The preview returns `id`, `name`, `cas`, `sub_cas`, `certificates`, `cabf_to_revoke`, `mtls_enrolments`, `includes_own_enrolment`, `mtls_accounts` (with `read:users`), `blockers` and `can_delete`. `POST` answers `200` with `data.deleted` (`cas`, `sub_cas`, `certificates`, `mtls_enrolments`, `revoked`), `400` when `confirm` or `revocation_reason` is wrong, `404` for an unknown CA, or `409` with `details.blockers`, each with `ca_id`, `ca_name`, `reason` (`binding`, `out_of_scope`, `revoke_out_of_scope`, `approval`, `too_large` above 2,000 certificates; the preview may also hold `policy_error` when a revocation policy cannot be evaluated) and `message`, or `500` when a revocation policy cannot be evaluated or the deletion fails (`details.revoked` when certificates were revoked first). A `409` without `details` means nothing was deleted: send the request again, unless its message asks to delete the sub-CAs one by one first. A `409` with `details.revoked` and no `blockers` (the revocations of CAs in CA/Browser Forum mode took too long) is sent again to go on. Audit: `ca_deleted` and `cert_deleted` per row, `ca_tree_deleted` for the whole.

### Confirm a Parent (since 3.0)

**Endpoint**: `POST /api/v2/cas/{id}/parent-confirmation` with `{"parent_id": 12, "confirm": true}`, `DELETE` on the same route to withdraw it

**Permission**: `write:cas`

A CA whose parent's signature UCM cannot verify (SLH-DSA, GOST) is left without a parent and names its probable parent in the import response and its details. The confirmation links it after checking everything again, audited with who and when.

### Import a CA

**Endpoint**: `POST /api/v2/cas/import`

**Permission**: `write:cas`

Supports PEM, DER, PKCS#12, and PKCS#7 formats via file upload or pasted PEM content.

`cross_mode` (since v2.247) decides what happens to a cross-certificate of a CA already in UCM: `auto` (default), `attach`, `replace` or `refuse`. See [Import/Export](Import-Export). `tag` (since 3.12) sorts the CA in lists; a re-import without it keeps the stored one.

Since 3.10 ([#504](https://github.com/NeySlim/ultimate-ca-manager/issues/504)) a certificate for a CA already held answers `409` with `details.code` `later_certificate_held` (the CA holds a certificate of this key issued no earlier; `cross_mode` `replace` still installs a certificate of another issuer), `ca_offline`, `ca_key_changed` or `ca_changed`, and changes nothing. The certificate the CA already holds answers `200` `CA certificate already installed` and changes nothing but a `name`, `description` or `tag` (3.12) sent with it (none on an offline CA); on an offline CA whose key was exported to a file, a file carrying a key answers `409` `ca_offline` instead. A replaced CA certificate announces `ca.updated`. See [CA Management](CA-Management#what-an-install-refuses-310).

### Cross-certificates (since v2.247)

**Permission**: `read:cas` to read, `write:cas` for the rest; `convert-to-cross` also needs `delete:cas`.

```http
GET    /api/v2/cas/{id}/cross-certificates
POST   /api/v2/cas/{id}/cross-certificates                 # {"certificate": "<PEM>", "served": false}
PATCH  /api/v2/cas/{id}/cross-certificates/{xid}           # {"served": true}
DELETE /api/v2/cas/{id}/cross-certificates/{xid}
POST   /api/v2/cas/{id}/cross-certificates/{xid}/revoke    # {"reason": "superseded"}
GET    /api/v2/cas/{id}/cross-certificates/{xid}/export?format=pem|der
GET    /api/v2/cas/{id}/chain-variants
GET    /api/v2/cas/{id}/chain-usage                        # read:cas and read:certificates
POST   /api/v2/cas/{issuer_id}/cross-sign                  # {"subject_ca_id": 5, "validity_days": 1825}
GET    /api/v2/cas/cross-findings
POST   /api/v2/cas/{id}/convert-to-cross
POST   /api/v2/cas/{id}/restore-primary                    # {"certificate": "<self-signed PEM>"}
```

At most one cross-certificate per CA is served. Revoking one publishes its serial on the issuer's CRL and OCSP, under the issuer's approval policies, and does not revoke the CA it certifies. See [CA Management](CA-Management#cross-signed-ca-certificates-since-v2247).

`chain-usage` tells what still chains to the CA, to know when it can be retired: a chain depends on it when one of its links is a CA of its subtree (records of the same key included) or a cross-certificate issued by one. Sections: `issued` (unrevoked, unexpired, unarchived certificates issued by the CA or below it), `via_cross` (other certificates whose default chain goes through a servable cross-certificate that depends on the CA; `via_cross.cross_certificates` always lists those cross-certificates with `served` and `servable`), `deployments` (enabled bindings whose pushed chain depends on the CA), `subordinate_cas` (active CAs below it) and `crl_deployments` (enabled CRL bindings on the CA or below it). Without `read:deploy`, the binding sections give `count` but no `items`. Each section has `count`, `items` (at most 100) and `truncated`; `note` says UCM only sees what it issues and delivers.

### External-CSR CAs (since v2.214)

CAs created with `"type": "external"` on `POST /api/v2/cas` hold their key pair in UCM but are signed by an external CA. See [CA Management](CA-Management#externally-signed-cas-csr-mode).

**Download the CSR**: `GET /api/v2/cas/{id}/csr`, permission `read:cas`, returns the PEM CSR (404 when no CSR is outstanding).

**Install the signed certificate**: `POST /api/v2/cas/{id}/certificate`, permission `write:cas`. Multipart `file` (PEM or DER) or JSON `{"pem_content": "..."}`. Activates a pending CA, or installs a renewal on an active one; the certificate's public key must match the CA's stored private key (400 otherwise). Response includes a `warnings` array (unknown issuer, subject rewritten by the signer, a keyless copy of the CA left by an earlier import, …). The certificate the CA already holds answers `200` `CA certificate already installed` and changes nothing, on an offline CA too; any other certificate answers `409` on an offline CA, `409` `later_certificate_held` when the CA holds a certificate of this key issued no earlier, and `409` `ca_key_changed` when another request changed the CA's key meanwhile (3.10).

**Re-issue a CSR from the same key**: `POST /api/v2/cas/{id}/renew-csr`, permission `write:cas`, optional body `{"digest": "sha256|sha384|sha512"}`. 409 when the CA is offline, or since 3.10 when it changed meanwhile (`ca_changed`).

### Externally-signed CRL upload (since v2.215)

**Endpoint**: `POST /api/v2/cas/{id}/crl`, permission `write:crl`. Multipart `file` (PEM or DER) or JSON `{"pem_content": "..."}`.

Accepted only for CAs UCM cannot sign for (key-less certificate-only import, or offline CA); CAs UCM holds a usable key for keep generating their own CRLs (409). The CRL must be a complete (non-delta) CRL whose signature verifies against the CA certificate and whose issuer matches the CA subject (400 otherwise), and it must be newer than the currently served one: CRL number and `thisUpdate` must not regress (409). The accepted CRL is served at the CA's existing CDP path and consulted by OCSP for that issuer. See [CRL & CDP](CRL-CDP#externally-signed-crls-for-offline--key-less-cas-since-v2215).

### Export All CAs

**Endpoint**: `GET /api/v2/cas/export`

**Permission**: `read:cas`

**Query Parameters**:
```
?format=pem            # pem, pkcs7, p7b
```

### List CA Certificates

**Endpoint**: `GET /api/v2/cas/{id}/certificates`

**Permission**: `read:certificates`

**Query Parameters**: `page`, `per_page`

### Bulk Delete CAs

**Endpoint**: `POST /api/v2/cas/bulk/delete`

**Permission**: `delete:cas`

**Request**:
```json
{
  "ids": [1, 2, 3]
}
```

### Bulk Export CAs

**Endpoint**: `POST /api/v2/cas/bulk/export`

**Permission**: `read:cas`

**Request**:
```json
{
  "ids": [1, 2, 3],
  "format": "pem"
}
```

`format` is `pem` or `pkcs7` (`p7b`). `X-Exported-Count` gives the number of CA certificates in the file; unreadable ones are named in `X-Skipped-CAs`.

---

## Certificate Endpoints

### List Certificates

**Endpoint**: `GET /api/v2/certificates`

**Permission**: `read:certificates`

**Query Parameters**:
```
?status=valid              # valid, expiring, expired, revoked, orphan, archived (repeatable)
?ca_id=1                   # Filter by CA ID (repeatable)
&ca_tag=Production         # Effective tag of the issuing CA, any case, repeatable; empty for no tag (since 3.12)
&source=acme               # Filter by source (repeatable)
&search=example.com        # CN, serial (decimal or hex), subject, description, comment
&template_modified=true    # Only certificates diverging from their template
&expires_from=2026-12-01   # Expiry interval, from (included) to (excluded), ISO 8601 (since 3.0)
&expires_to=2027-01-01
&created_from=...          # Creation interval, same forms (since 3.0)
&created_to=...
&page=1
&per_page=20               # default: 20, max: 100
&sort_by=subject           # subject, issuer, valid_to, valid_from, created_at, serial_number, descr, comment, key_algo, source, status, compliance_grade
&sort_order=desc           # asc, desc
```

**Response**:
```json
{
  "data": [
    {
      "id": 123,
      "refid": "a1b2c3d4-e5f6-...",
      "serial_number": "87412365430426",
      "common_name": "www.example.com",
      "descr": "Production web server",
      "comment": "",
      "cert_type": "server",
      "status": "valid",
      "caref": "f7e8d9c0-b1a2-...",
      "issuer": "CN=My Issuing CA,O=Example Inc.,C=FR",
      "key_algo": "RSA",
      "valid_from": "2026-01-01T00:00:00Z",
      "valid_to": "2027-01-01T00:00:00Z",
      "days_remaining": 365,
      "san_dns": ["www.example.com", "example.com"],
      "san_ip": [],
      "san_email": [],
      "san_uri": [],
      "created_at": "2026-01-01T00:00:00Z"
    }
  ],
  "meta": {
    "total": 150,
    "page": 1,
    "per_page": 20
  }
}
```

### Get a Certificate

**Endpoint**: `GET /api/v2/certificates/{id}`

**Permission**: `read:certificates`

**Response**:
```json
{
  "data": {
    "id": 123,
    "refid": "a1b2c3d4-e5f6-...",
    "serial_number": "87412365430426",
    "common_name": "www.example.com",
    "descr": "Production web server",
    "comment": "Owner: PKI team",
    "organization": "Example Inc.",
    "cert_type": "server",
    "status": "valid",
    "caref": "f7e8d9c0-b1a2-...",
    "key_algo": "RSA",
    "key_type": "RSA",
    "key_size": 2048,
    "has_private_key": true,
    "signature_algorithm": "SHA256withRSA",
    "valid_from": "2026-01-01T00:00:00Z",
    "valid_to": "2027-01-01T00:00:00Z",
    "days_remaining": 365,
    "subject": "CN=www.example.com,O=Example Inc.,C=FR",
    "issuer": "CN=My Issuing CA,O=Example Inc.,C=FR",
    "san_dns": ["www.example.com", "example.com"],
    "san_ip": [],
    "san_email": [],
    "san_uri": [],
    "template_id": 3,
    "template_name": "Web Server (TLS/SSL)",
    "template_overrides": ["validity_days"],
    "pem": "-----BEGIN CERTIFICATE-----\n...",
    "revoked_at": null,
    "revoke_reason": null,
    "windows_profile_id": null,
    "windows_profile_name": null,
    "created_at": "2026-01-01T00:00:00Z"
  }
}
```

> `template_overrides` lists the template default fields (`key_type`, `validity_days`, `digest`) the issuance request explicitly overrode, frozen at issuance and kept on at-par renewal. Filter diverged certificates with `?template_modified=true` on the list endpoint.

### Issue a Certificate

**Endpoint**: `POST /api/v2/certificates`

**Permission**: `write:certificates`

**Request**:
```json
{
  "ca_id": 2,
  "cert_type": "server",
  "cn": "www.example.com",
  "organization": "Example Inc.",
  "organizational_unit": "IT",
  "country": "FR",
  "state": "Ile-de-France",
  "locality": "Paris",
  "san_dns": ["www.example.com", "example.com"],
  "san_ip": ["192.168.1.100"],
  "key_type": "RSA",
  "key_size": "2048",
  "validity_days": 365
}
```

Without `key_type`, the key follows the issuance default for the CA and template (`default_key_type` in `GET /api/v2/policies/effective`): RSA-2048 with SHA-256, or the first type a profile or policy accepts (RSA-3072, EC-P256, EC-P384, then since 3.9 RSA-4096, EC-P521 and the other keys UCM issues, [#500](https://github.com/NeySlim/ultimate-ca-manager/issues/500)); `400` when none is accepted, naming the policies in conflict (up to four), each once.

`validity_days` (at least 1) or `validity_seconds` (at least 60) sets the validity, which must end before 9999-12-31T23:59:59Z; since 3.9 there is no ceiling of ten years, and a value out of range answers `400`. A policy's maximum validity still caps it. `no_expiry: true`, without `validity_days` or `validity_seconds`, issues without expiry (notAfter 99991231235959Z) under a CA without expiry; it is refused under a CA that has an end, under a policy that caps the validity and in CA/Browser Forum mode. A template with `no_expiry` issues without expiry when the request names no duration. A certificate without expiry answers `no_expiry: true` and `days_remaining: null`; a CA without expiry answers `no_expiry: true`. Under a CA whose *unique subject* option is on, a subject another entity already carries answers `409`; `"override_unique_subject": true` attests that it is the same entity (audited).

**Response**: `201` with the new certificate object (same shape as `GET /api/v2/certificates/{id}`) in `data`. The private key is **not** returned: it stays in UCM, and is retrieved through the export endpoint (which needs `read:private_keys`).

When an approval policy applies (requesters other than Admin), nothing is issued yet and the answer is `200` with:
```json
{
  "message": "Certificate request submitted for approval",
  "data": {
    "approval_required": true,
    "approval_id": 17,
    "policy_name": "Production servers",
    "status": "pending_approval"
  }
}
```

### Sign a CSR

**Endpoint**: `POST /api/v2/csrs/{id}/sign`

**Permission**: `write:csrs` + `write:certificates`; signing as `intermediate_ca` additionally requires `write:cas`

**Request**:
```json
{
  "ca_id": 2,
  "cert_type": "server",
  "validity_days": 365
}
```

`no_expiry: true`, instead of `validity_days`, signs without expiry under a CA without expiry, with the same refusals as for issuance (since 3.9).

**Response**: the signed certificate object in `data` (message `CSR signed successfully`), or an approval-pending answer as for issuance.

> **Sub-CA constraints:** when `cert_type` is `intermediate_ca`, the resulting sub-CA's `pathLenConstraint` is clamped below the parent CA's, per RFC 5280 §4.2.1.9: a parent with `pathLen` 0 refuses to issue a sub-CA outright. The same clamp applies to sub-CAs created via `POST /api/v2/cas`.

### Export a Certificate

**Endpoint**: `GET` or `POST /api/v2/certificates/{id}/export`

**Permission**: `read:certificates`; exporting the **private key** (`include_key=true`, or a `pkcs12`/`pfx`/`key`/`jks` format) additionally requires the `read:private_keys` scope, held by the admin role or granted by a custom role; roles without it must use the approval-gated [Key Recovery](Key-Recovery) flow. Each key export is recorded in the audit log (`private_key_exported`)

**Parameters** (query string for `GET`, JSON body for `POST`):
```
format=pem             # pem, der, pkcs7 (p7b), pkcs12, pfx, jks
include_key=false      # true/false
include_chain=false    # true/false
include_root=false     # true/false
password=...           # required for pkcs12, pfx and jks (8 to 256 characters)
```

A `password`, a request for the key, or a `pkcs12` / `pfx` / `jks` format, is refused on `GET` (400): send those as `POST` with a JSON body. Since 3.0 the route reads only the options it lists, from the query string of a `GET` or the JSON object body of a `POST`, and answers `400` to anything else; an option the format cannot carry (the key with DER or P7B, the chain with DER) answers `400` naming it. A PEM key exported with a password is PKCS#8 encrypted with it. The response is the file itself, named with an ASCII `filename` and an RFC 6266 `filename*` that keeps non-ASCII characters.

### Delete a Certificate

**Endpoint**: `DELETE /api/v2/certificates/{id}`

**Permission**: `delete:certificates`

**Response**: `204 No Content`

> A **valid, non-revoked** certificate returns `409 Conflict`: revoke it first so the revocation reaches CRL/OCSP. Expired or revoked certificates, and CSR-only records, delete normally. Since 3.0, a valid certificate of a CA held without its key (UCM signs no CRL or OCSP answer for it) is deleted without revocation; `revocation_published` in `GET /api/v2/certificates/{id}` says which case applies.

### Renew a Certificate

**Endpoint**: `POST /api/v2/certificates/{id}/renew`

**Permission**: `write:certificates`

Renewal is **in-place**: the response carries the **same `id` and `refid`**, `created_at` is preserved, `renewed_at`/`renewed_times` track the history, and the superseded serial stays on the CRL (reason `superseded`) until the old expiry. UCM-held keys are re-keyed; protocol-enrolled certificates (SCEP/EST/ACME) are re-signed with their existing public key. A revoked certificate returns `409 Conflict`, and so does a certificate whose stored copy cannot be decoded; a renewal overtaken by another one is refused as renewed by another request.

### Revoke a Certificate

**Endpoint**: `POST /api/v2/certificates/{id}/revoke`

**Permission**: `write:certificates`

**Request**:
```json
{
  "reason": "keyCompromise",
  "invalidity_date": "2026-01-15T00:00:00Z"
}
```

`reason` takes the same RFC 5280 names as [CA revocation](#revoke-a-ca); `invalidity_date` is optional.

When a revocation policy requires approval for the caller, the certificate is not revoked yet: the answer carries `approval_required: true`, the `approval_id`, `request_type: "revocation"`, `policy_name` and `status: "pending_approval"`. The same applies to `POST /api/v2/user-certificates/{id}/revoke`. Administrators bypass the queue.

A certificate obtained from an ACME CA is also revoked at that CA (RFC 8555 §7.6); the answer carries `acme_local_only` when the revocation stayed local.

### Remove Certificate Hold

**Endpoint**: `POST /api/v2/certificates/{id}/unhold`

**Permission**: `write:certificates`

Lifting the hold on a member of a related pair also lifts the other member's hold unless `unhold_related` is `false` (reported as `related_unheld`), and emits `certificate.unheld`. A body that is not a JSON object answers `400` (or `415`).

### Update a Certificate (display name, comment)

**Endpoint**: `PATCH /api/v2/certificates/{id}` with `{"descr": "Web server", "comment": "Owner: PKI team"}`

**Permission**: `write:certificates`

Since 3.0 each certificate carries a plain-text `comment` of up to 4,000 characters, line breaks kept; `""`, `null` or blanks only removes it, and a text direction control answers `400`. The certificate list and the global search find it, and webhook events carry it. A changed comment is audited by its length only.

### Lift a Local Revocation (since 3.0)

**Endpoint**: `POST /api/v2/certificates/{id}/lift-local-revocation` with `{"confirm": true}`

**Permission**: `admin:system`

Lifts a revocation no relying party ever saw: one made under a CA held in UCM without its key, which never signed a CRL or OCSP answer carrying it. A revocation that was published, or that has no record, answers `409`; a `certificateHold` still lifts through unhold. Audited `certificate_local_revocation_lifted`; a key revoked as compromised stays refused.

### Import Certificate

**Endpoint**: `POST /api/v2/certificates/import`

**Permission**: `write:certificates`

Upload a certificate (PEM, DER, PKCS#7 or PKCS#12) as multipart form data, with its private key if any.

| Field | Description |
|-------|-------------|
| `file` | Certificate file (or `pem_content` with pasted PEM text) |
| `password` | PKCS#12 or encrypted key password |
| `name` | Display name (default: CN, then first DNS SAN) |
| `ca_id` | Issuing CA (default: found from the certificate's AKI, then issuer DN) |
| `import_key` | Store the private key (default `true`) |
| `update_existing` | Replace a certificate already held (default `true`; `false` answers `409`) |
| `description`, `tag` | For a CA certificate, as in [Import a CA](#import-a-ca) (`tag` since 3.12) |

To import a key in PEM, put it in the same file as the certificate. Only the first certificate of a PEM file is read: import the intermediates separately (a CA certificate is detected and stored as a key-less CA, which needs `write:cas`). A key that does not match the certificate is refused (`400`).

**Replacing a certificate.** When a certificate with the same subject and issuer exists, it is updated in place and keeps its ID (`200`); otherwise a new one is created (`201`). A stored key that no longer matches is unbound unless the new key is sent. Several homonyms that the key cannot tell apart answer `409`. A certificate issued for a CSR pending in UCM completes that request instead. A CA certificate completes the CA waiting here for it, found by its key. Since 3.10 a CA certificate installed on a held CA answers `409` `later_certificate_held`, `ca_offline`, `ca_key_changed` or `ca_changed` where it used to be installed, and the certificate the CA already holds answers `200` `CA certificate already installed` and changes nothing (see [Import a CA](#import-a-ca)).

Renewing an externally issued certificate from a script:

```bash
cat cert.pem key.pem > bundle.pem
curl -sS -H "X-API-Key: $UCM_API_KEY" \
  -F file=@bundle.pem -F name=www.example.com \
  https://ucm.example.com:8443/api/v2/certificates/import
```

An import that replaces a certificate under a new serial number counts as a renewal: it fires the renewal event, so its deploy bindings (see [Deploy Hooks Endpoints](#deploy-hooks-endpoints-since-v2215)), webhooks and HTTPS binding follow; re-importing the same serial stays silent. A certificate whose extensions cannot be read (a repeated or malformed extension) is refused with `400` naming the extension.

### Smart Import

**Endpoints**: `POST /api/v2/import/analyze` (nothing is imported), then `POST /api/v2/import/execute`

**Permission**: `write:certificates`, plus `write:cas` when a CA certificate is imported

The body holds `content` (PEM text, or DER in base64), or `parts`, one entry per file, 1000 at most. Since 3.12 ([#502](https://github.com/NeySlim/ultimate-ca-manager/issues/502)) a part may carry a ZIP, TAR or TAR.GZ in base64, `archive`, instead of a `content`:

```json
{
  "parts": [
    {"name": "backup.zip", "archive": "UEsDBBQAAAAI..."},
    {"name": "root.pem", "content": "-----BEGIN CERTIFICATE-----\n..."}
  ],
  "options": {"skip_duplicates": true, "ca_tag": "Production"}
}
```

Each file of an archive becomes a part named `backup.zip/folder/file.pem`. The files left out are in `validation.warnings`, the unreadable ones in `validation.errors`. An archive that is damaged, encrypted, of another format, that holds another archive or nothing to import is refused with `400`, one over the [limits](Import-Export#importing-an-archive-312) with `413`; nothing is then imported. `ca_tag` (since 3.12) is the tag of the CAs the import creates; a CA already held keeps its own.

### Upload Private Key

**Endpoint**: `POST /api/v2/certificates/{id}/key`

**Permission**: `write:certificates`

Upload a private key file for an existing certificate.

### Certificate Statistics

**Endpoint**: `GET /api/v2/certificates/stats`

**Permission**: `read:certificates`

**Response**:
```json
{
  "data": {
    "total": 150,
    "valid": 120,
    "expiring": 10,
    "expired": 15,
    "revoked": 5
  }
}
```

### Compliance Statistics

**Endpoint**: `GET /api/v2/certificates/compliance`

**Permission**: `read:certificates`

Scores, in SQL, the active certificates (issued, not revoked, not archived, not expired, named in `population`): `average_score`, the grade `distribution` (`A+` to `F`) and `total`, the same figures as `/dashboard/compliance`.

### Bulk Export Certificates

**Endpoint**: `GET` or `POST /api/v2/certificates/export`

**Permission**: `read:certificates`

**Parameters**: `format=pem` (`pem` or `pkcs7` / `p7b`), `include_chain=true`. Certificates only, no private keys. An unreadable certificate is skipped and named in `X-Skipped-Certificates` (first 100 ids, total in `X-Skipped-Certificates-Count`); `404` when none is readable.

### Bulk Revoke Certificates

**Endpoint**: `POST /api/v2/certificates/bulk/revoke`

**Permission**: `write:certificates`

**Request**:
```json
{
  "ids": [1, 2, 3],
  "reason": "superseded"
}
```

Certificates whose revocation a policy holds for approval are listed under `pending_approval` (`id`, `approval_id`, `policy_name`) instead of being revoked.

### Bulk Renew Certificates

**Endpoint**: `POST /api/v2/certificates/bulk/renew`

**Permission**: `write:certificates`

**Request**:
```json
{
  "ids": [1, 2, 3]
}
```

### Bulk Delete Certificates

**Endpoint**: `POST /api/v2/certificates/bulk/delete`

**Permission**: `delete:certificates`

**Request**:
```json
{
  "ids": [1, 2, 3]
}
```

### Bulk Export Selected Certificates

**Endpoint**: `POST /api/v2/certificates/bulk/export`

**Permission**: `read:certificates`

**Request**:
```json
{
  "ids": [1, 2, 3],
  "format": "pem"
}
```

`format` is `pem` or `pkcs7` (`p7b`). `X-Exported-Count` gives the number of certificates in the file; unreadable ones are named in `X-Skipped-Certificates`.

---

## Dashboard & Stats Endpoints

### Dashboard Statistics

**Endpoint**: `GET /api/v2/dashboard/stats`

**Permission**: any session; an API key needs the `read:dashboard` scope (403 otherwise)

**Response**:
```json
{
  "data": {
    "total_cas": 3,
    "total_certificates": 150,
    "valid": 120,
    "expiring_soon": 10,
    "expired": 15,
    "revoked": 5,
    "pending_csrs": 2,
    "acme_renewals": 4,
    "ssh_cas": 1,
    "ssh_certificates": 12,
    "ssh_user_certs": 8,
    "ssh_host_certs": 4
  }
}
```

### Overview Statistics

**Endpoint**: `GET /api/v2/stats/overview`

**Permission**: any session; an API key needs the `read:dashboard` scope (403 otherwise)

**Response**:
```json
{
  "data": {
    "total_cas": 3,
    "total_certs": 150,
    "acme_accounts": 2,
    "active_users": 4
  }
}
```

The counts cover the CAs and certificates the caller may read; `acme_accounts` is 0 without `read:acme` and `active_users` is 0 without `read:users`.

### Recent CAs

**Endpoint**: `GET /api/v2/dashboard/recent-cas`

**Permission**: `read:cas`

**Query Parameters**: `?limit=5`

### Expiring Certificates

**Endpoint**: `GET /api/v2/dashboard/expiring-certs`

**Permission**: `read:certificates`

**Query Parameters**: `?limit=10`

### Recent Activity

**Endpoint**: `GET /api/v2/dashboard/activity`

**Permission**: any session; an API key needs `read:audit`. Without `read:audit` the list holds only the caller's own events

**Query Parameters**: `?limit=20`

A database failure answers `500`, never an empty list.

### Certificate Trend

**Endpoint**: `GET /api/v2/dashboard/certificate-trend`

**Permission**: any session; an API key needs the `read:dashboard` scope (403 otherwise)

**Query Parameters**: `?days=7` (1–90)

### System Status

**Endpoint**: `GET /api/v2/dashboard/system-status`

**Permission**: any session; an API key needs the `read:dashboard` scope (403 otherwise)

Each service is a `{status, message}` pair. Since 3.0, `smtp`, `webhooks` and `auto_renewal` are returned only to a caller holding `read:settings`, and `key_encryption` only to `admin:system`: add `read:settings` to API keys that read them.

### Overview Aggregates (since 3.0)

**Permission**: `read:dashboard`, held by every built-in role except No access and grantable to groups

```http
GET /api/v2/dashboard/queue?limit=100           # the work queue: what needs action, by kind
GET /api/v2/dashboard/health?days=7             # per-protocol health per UTC day (1 to 30)
GET /api/v2/dashboard/compliance                # compliance counters, average score, grades
GET /api/v2/dashboard/issuance?days=7           # issuances and in-place renewals per CA, day and source (1 to 90)
GET /api/v2/dashboard/expirations?days=90       # certificates expiring per UTC day (1 to 365)
GET /api/v2/dashboard/revocation?limit=10       # CRL state of the active CAs
```

Computed in SQL. Each counter carries a `filter_hint`: query parameters of `GET /api/v2/certificates` that reproduce it exactly. A `days` outside its range answers `400`.

Since 3.11 `GET /api/v2/dashboard/health` carries, for a caller holding `read:settings`, the `strict_readers` witness: the stored certificates and CAs that strict X.509 readers refuse (non-ASCII e-mail address or domainComponent, empty or non-ASCII subjectAltName), listed with their defects. See [Certificate Operations](Certificate-Operations#values-strict-x509-readers-refuse-311).

---

## CRL & OCSP Endpoints

### List CRLs

**Endpoint**: `GET /api/v2/crl`

**Permission**: `read:crl`

Returns the latest base CRL per CA with delta CRL info.

**Response**:
```json
{
  "data": [
    {
      "ca_id": 1,
      "caref": "...",
      "this_update": "2026-01-15T00:00:00Z",
      "next_update": "2026-01-16T00:00:00Z",
      "revoked_count": 3,
      "delta_crl": { "...": "present when delta CRLs are enabled" }
    }
  ]
}
```

### Get CRL for CA

**Endpoint**: `GET /api/v2/crl/{ca_id}`

**Permission**: `read:crl`

### Regenerate CRL

**Endpoint**: `POST /api/v2/crl/{ca_id}/regenerate`

**Permission**: `write:crl`

### Auto-Regeneration

**Endpoint**: `POST /api/v2/crl/{ca_id}/auto-regen`

**Permission**: `write:crl`

**Request**:
```json
{
  "enabled": true
}
```

### Get Delta CRL

**Endpoint**: `GET /api/v2/crl/{ca_id}/delta`

**Permission**: `read:crl`

### Regenerate Delta CRL

**Endpoint**: `POST /api/v2/crl/{ca_id}/delta/regenerate`

**Permission**: `write:crl`

### Configure Delta CRL

**Endpoint**: `POST /api/v2/crl/{ca_id}/delta-config`

**Permission**: `write:crl`

**Request**:
```json
{
  "enabled": true,
  "interval": 6
}
```

`interval` is in hours (1–168).

### OCSP Service Status

**Endpoint**: `GET /api/v2/ocsp/status`

**Permission**: `read:certificates`

### OCSP Statistics

**Endpoint**: `GET /api/v2/ocsp/stats`

**Permission**: `read:certificates`

---

## Deploy Hooks Endpoints (since v2.215)

Push certificates and CRLs to remote hosts over SSH/SFTP, with a fixed reload command per binding, or to an HTTP API (`kind: "http"`: URL, method, encrypted headers and a body template): see [Deploy Hooks](Deploy-Hooks). All endpoints require the **admin-only** `deploy` resource: `read:deploy` for reads, `write:deploy` for create/update/test/deploy/retry, `delete:deploy` for the DELETE routes; API keys can be scoped to them.

### Targets

**List / create**: `GET | POST /api/v2/deploy/targets`

Create body: `{"name", "host", "port"?, "username", "private_key"?}` (since v2.233 the reload command belongs to each binding). Without `private_key`, UCM generates an ed25519 keypair and returns the `public_key` to install on the target. The private key is stored encrypted and never returned.

**Get / update / delete**: `GET | PATCH | DELETE /api/v2/deploy/targets/{id}`: PATCH accepts the same fields plus `enabled` and `reset_host_key: true` (changing `host`/`port` also resets the pinned host key). DELETE removes the target's bindings and delivery history.

**Test connection**: `POST /api/v2/deploy/targets/{id}/test`: SSH + SFTP handshake without writing anything; pins the host key on a first successful connect and returns its SHA256 fingerprint. `409` on a host-key mismatch, `502` on connection/auth failure.

### Bindings

**List / create**: `GET | POST /api/v2/deploy/bindings`. List filters: `?certificate_id=` or `?target_id=` (each row includes the latest delivery). Create body: `{"target_id", "certificate_id", "cert_path"?, "key_path"?, "fullchain_path"?, "include_root"?, "reload_command"?, "enabled"?}`: absolute, mutually distinct file paths on the target, at least one required; `key_path` is refused when UCM does not hold the certificate's private key. One binding per (target, certificate) pair (`409` on duplicate). Creating a binding **queues the initial deployment** right away.

**Update / delete**: `PATCH | DELETE /api/v2/deploy/bindings/{id}`

**Deploy now**: `POST /api/v2/deploy/bindings/{id}/deploy`: synchronous manual push; returns the delivery record (`502` with the error when the push fails; manual runs don't background-retry).

### CRL bindings (since v2.233)

**List / create**: `GET | POST /api/v2/deploy/crl-bindings`: create body: `{"target_id", "ca_id", "crl_path", "format"? ("pem" or "der"), "include_parent_crls"? (PEM only), "reload_command"?, "enabled"?}`. Creating one queues the initial push; every new complete CRL of the CA is pushed again.

**Update / delete / deploy now**: `PATCH | DELETE /api/v2/deploy/crl-bindings/{id}`, `POST /api/v2/deploy/crl-bindings/{id}/deploy`

### Deliveries

**List**: `GET /api/v2/deploy/deliveries`: filters `?binding_id=` or `?certificate_id=`, `?limit=` (max 200). Each delivery carries `status` (`pending`/`delivered`/`failed`), `attempts`, `last_error` and a `detail` object (pushed paths, reload exit code/stderr).

**Retry**: `POST /api/v2/deploy/deliveries/{id}/retry`: requeues a `failed` delivery.

Automatic deliveries are queued on `certificate.issued` / `certificate.renewed` and drained by a scheduler task every 30 s with exponential backoff (5 attempts).

---

## AIA CA Issuers Endpoints

Public endpoints for downloading CA certificates (RFC 5280 §4.2.2.1). No authentication required.

### Download CA Certificate (DER)

**Endpoint**: `GET /ca/{ca_refid}.cer`

**Response**: `application/pkix-cert`, DER-encoded X.509 certificate

Also accepts legacy numeric ID: `GET /ca/{ca_id}.cer`

### Download CA Certificate (PEM)

**Endpoint**: `GET /ca/{ca_refid}.pem`

**Response**: `application/x-pem-file`, PEM-encoded X.509 certificate

### Notes

- No authentication: public access for certificate chain building
- Available on both HTTPS (8443) and HTTP protocol server (8080)
- Cache-Control: `public, max-age=86400`
- Returns `404` if CA not found or has no certificate

---

## Discovery Endpoints

### List Discovered Certificates

**Endpoint**: `GET /api/v2/discovery`

**Permission**: `read:certificates`

**Query Parameters**: `?page=1&per_page=50` (or `limit` and `offset`), `profile_id=1`, `status=managed` (`managed`, `unmanaged`, `error`, repeatable; another value returns no item), `search`, `sort_by` (`last_seen` by default, `first_seen`, `not_after`, `target`, `issuer`, `subject`, `status`) and `sort_order`. The answer is `{"items": [...], "total": N}` in `data`.

### Discovery Statistics

**Endpoint**: `GET /api/v2/discovery/stats`

**Permission**: `read:certificates`

**Query Parameters**: `?profile_id=1` (optional)

### Get Discovered Certificate

**Endpoint**: `GET /api/v2/discovery/{id}`

**Permission**: `read:certificates`

Each discovered certificate carries `protocol` (since 3.8): `tls` for direct TLS, or `smtp`, `imap`, `pop3`, `ldap`, `ftp` when it was read after STARTTLS.

### Delete Discovered Certificate

**Endpoint**: `DELETE /api/v2/discovery/{id}`

**Permission**: `delete:certificates`

### Delete All Discovered Certificates

**Endpoint**: `DELETE /api/v2/discovery`

**Permission**: `admin:system`

**Query Parameters**: `?profile_id=1` (optional, filter by profile)

### Export Discovered Certificates

**Endpoint**: `GET /api/v2/discovery/export`

**Permission**: `read:certificates`

**Query Parameters**: `?format=csv` (csv, json), `&profile_id=1`, `&status=managed`, `&search=...`: the file holds what the list filters to. A cell starting with `=`, `+`, `-` or `@` is written with a leading `'`. The CSV ends with a `protocol` column (since 3.8).

### Bulk Resolve DNS

**Endpoint**: `POST /api/v2/discovery/bulk-resolve-dns`

**Permission**: `admin:system`

### Scan Profiles

**List profiles**: `GET /api/v2/discovery/profiles`, permission `read:certificates`

**Create profile**: `POST /api/v2/discovery/profiles`, permission `admin:system`

**Request**:
```json
{
  "name": "Production Servers",
  "targets": ["10.0.1.0/24", "web.example.com"],
  "ports": [443, 8443],
  "timeout": 10,
  "max_workers": 50,
  "resolve_dns": true,
  "protocol": "auto"
}
```

`protocol` (since 3.8, [#496](https://github.com/NeySlim/ultimate-ca-manager/issues/496)): `auto` (default: STARTTLS on ports 25 and 587 (SMTP), 143 (IMAP), 110 (POP3), 389 (LDAP) and 21 (FTP), direct TLS elsewhere), `tls`, `smtp`, `imap`, `pop3`, `ldap` or `ftp`, for every port of the profile; another value answers `400`. `PUT` takes it too, and a profile reads back `auto` when none was chosen.

**Get profile**: `GET /api/v2/discovery/profiles/{id}`, permission `read:certificates`

**Update profile**: `PUT /api/v2/discovery/profiles/{id}`, permission `admin:system`

**Delete profile**: `DELETE /api/v2/discovery/profiles/{id}`, permission `admin:system`

### Trigger Scans

**Profile scan**: `POST /api/v2/discovery/profiles/{id}/scan`, permission `admin:system`

**Ad-hoc scan**: `POST /api/v2/discovery/scan`, permission `admin:system`

**Request**:
```json
{
  "targets": ["192.168.1.0/24"],
  "ports": [443],
  "timeout": 10,
  "max_workers": 50,
  "resolve_dns": true,
  "protocol": "auto"
}
```

`protocol` takes the same values (`auto` when absent); a profile scan uses the profile's.

### Scan History

**List runs**: `GET /api/v2/discovery/runs`, permission `read:certificates`

**Query Parameters**: `?limit=20&offset=0&profile_id=1`

**Get run details**: `GET /api/v2/discovery/runs/{id}`, permission `read:certificates`

---

## Reports Endpoints

### List Report Types

**Endpoint**: `GET /api/v2/reports/types`

Returns all available report types.

**Permission**: `read:audit`

**Response**:
```json
{
  "data": {
    "certificate_inventory": {"name": "Certificate Inventory", "description": "Complete list of all certificates with status"},
    "expiring_certificates": {"name": "Expiring Certificates", "description": "Certificates expiring within specified days"},
    "ca_hierarchy": {"name": "CA Hierarchy", "description": "Certificate Authority structure and statistics"},
    "audit_summary": {"name": "Audit Summary", "description": "Security events and user activity summary"},
    "compliance_status": {"name": "Compliance Status", "description": "Policy compliance and violation summary"},
    "revoked_certificates": {"name": "Revoked Certificates", "description": "Certificates revoked within the period, with date and reason"}
  }
}
```

The schedule also accepts `pdf_<template>` keys (`pdf_executive`, `pdf_certificate_inventory`, `pdf_compliance`, `pdf_ca_overview`, `pdf_security_audit`) and the older `executive_pdf`. Generating and downloading reports needs `export:audit` in addition to `read:audit`; among the built-in roles only Admin holds `export:audit`, and a custom role can grant it. See [Reports](Reports).

### Generate Report

**Endpoint**: `POST /api/v2/reports/generate`

**Permission**: `read:audit`, `export:audit`

**Request**:
```json
{
  "report_type": "revoked_certificates",
  "params": {"format": "csv", "days": 30, "reason": "keyCompromise"}
}
```

`params.days` is the look-ahead of `expiring_certificates` (default 30) and the look-back of `revoked_certificates` (default 30) and `audit_summary` (default 7); `params.reason` keeps one revocation reason (`revoked_certificates` only). Without `params.format` the content is JSON.

### Download Report

**Endpoint**: `GET /api/v2/reports/download/{report_type}`

**Query Parameters**:
```
?format=csv            # csv, json
```

**Permission**: `read:audit`, `export:audit`

**Example**:
```bash
curl -sk -b cookies.txt \
  "https://localhost:8443/api/v2/reports/download/expiring_certificates?format=csv" \
  -o expiring-certs.csv
```

### Download Executive PDF

**Endpoint**: `GET /api/v2/reports/executive-pdf`

Returns a multi-section PDF report with cover page, executive summary, risk assessment, certificate inventory, compliance status, lifecycle analysis, CA infrastructure, and recommendations.

**Permission**: `read:audit`, `export:audit`

**Response**: Binary PDF (`Content-Type: application/pdf`, filename: `ucm-executive-report.pdf`)

**Example**:
```bash
curl -sk -b cookies.txt \
  https://localhost:8443/api/v2/reports/executive-pdf \
  -o ucm-executive-report.pdf
```

### Get Schedule Configuration

**Endpoint**: `GET /api/v2/reports/schedule`

**Permission**: `read:audit`

**Response**:
```json
{
  "data": {
    "expiring_certificates": {
      "enabled": true,
      "frequency": "daily",
      "time": "07:00",
      "day_of_week": 1,
      "day_of_month": 1,
      "recipients": ["admin@example.com"],
      "format": "csv"
    },
    "audit_summary": {
      "enabled": false,
      "frequency": "weekly",
      "time": "08:00",
      "day_of_week": 1,
      "day_of_month": 1,
      "recipients": [],
      "format": "csv"
    }
  }
}
```

### Update Schedule Configuration

**Endpoint**: `PUT /api/v2/reports/schedule`

**Permission**: `write:settings`

**Request**:
```json
{
  "expiring_certificates": {
    "enabled": true,
    "frequency": "daily",
    "time": "07:00",
    "recipients": ["pki-team@example.com"],
    "format": "csv"
  },
  "compliance_status": {
    "enabled": true,
    "frequency": "weekly",
    "time": "09:00",
    "day_of_week": 1,
    "recipients": ["security@example.com"],
    "format": "json"
  }
}
```

**Validation**:
- `frequency`: `daily`, `weekly`, or `monthly`
- `time`: `HH:MM` format (00:00–23:59)
- `day_of_week`: 0–6 (0=Monday, 6=Sunday, required for weekly)
- `day_of_month`: 1–28 (required for monthly)
- `recipients`: valid emails, max 50 per report type
- `format`: `csv` or `json` (`pdf` forced for executive_pdf)

### Send Test Report

**Endpoint**: `POST /api/v2/reports/send-test`

**Permission**: `write:settings`

**Request**:
```json
{
  "report_type": "expiring_certificates",
  "recipients": ["admin@example.com"],
  "format": "csv"
}
```

---

## SCEP Endpoints

### Get SCEP Configuration

**Endpoint**: `GET /api/v2/scep/config`

**Permission**: `read:scep`

**Response**:
```json
{
  "data": {
    "enabled": true,
    "ca_id": 1,
    "auto_approve": false,
    "challenge_validity": 24,
    "challenge_validity_range": [1, 720],
    "enforce_signing_time": false,
    "time_skew_minutes": 10,
    "getcacert_chain": false
  }
}
```

`challenge_validity` is in **hours** (1 to 720, default 24); `time_skew_minutes` is 1 to 1440. Per-profile SCEP URLs are `/scep/<profile>/pkiclient.exe` (see [SCEP Server](SCEP-Server)). Since 3.11 the answer gives `auto_approve_blocked` when auto-approval is on toward a CA without a challenge.

### Update SCEP Configuration

**Endpoint**: `PATCH /api/v2/scep/config`

**Permission**: `write:scep`

**Request** (all fields optional):
```json
{
  "enabled": true,
  "ca_id": 1,
  "auto_approve": false,
  "challenge_validity": 24
}
```

Since 3.11, turning `auto_approve` on, or changing `ca_id` while it is on, toward a CA without a challenge answers `400` with `details.reason` `scep_challenge_required`, unless `UCM_SCEP_ALLOW_NO_CHALLENGE` is set. The same reason refuses a profile created or changed into auto-approval with no challenge and no Intune validation; such a profile saved before carries `enrollment_blocked` `no_challenge`.

### List SCEP Requests

**Endpoint**: `GET /api/v2/scep/requests`

**Permission**: `read:scep`

**Query Parameters**: `?status=pending` (optional: `pending`, `approved` or `rejected`, repeatable; another value answers `400`), `search`, `page`, `per_page` (50 by default), `sort_by`, `sort_order`

When a policy requires approval, SCEP requests wait in the approval queue as well, even on an auto-approving profile, and the client is answered `PENDING`.

### Approve SCEP Request

**Endpoint**: `POST /api/v2/scep/{request_id}/approve`

**Permission**: `write:scep`

An optional body gives a `comment` for a request held by a policy. Since 3.12 a body that is not a JSON object answers `400` and approves nothing.

### Reject SCEP Request

**Endpoint**: `POST /api/v2/scep/{request_id}/reject`

**Permission**: `write:scep`

**Request**:
```json
{
  "reason": "Unauthorized device"
}
```

The body is optional since 3.12.

### SCEP Statistics

**Endpoint**: `GET /api/v2/scep/stats`

**Permission**: `read:scep`

**Response**:
```json
{
  "data": {
    "total": 42,
    "pending": 2,
    "approved": 38,
    "rejected": 2
  }
}
```

### List SCEP Challenges (since 3.0)

**Endpoint**: `GET /api/v2/scep/challenges`

**Permission**: `read:scep`

Lists each CA challenge's state and age, without its secret.

### Get SCEP Challenge

**Endpoint**: `GET /api/v2/scep/challenge/{ca_id}`

**Permission**: `write:scep`: possessing the challenge password grants the ability to enroll certificates, which is operationally equivalent to write access. Each read is audited; the interface reads a secret only on **Show** or **Copy**.

### Regenerate SCEP Challenge

**Endpoint**: `POST /api/v2/scep/challenge/{ca_id}/regenerate`

**Permission**: `write:scep`

### List / Create SCEP Profiles

**Endpoints**: `GET | POST /api/v2/scep/profiles`

**Permission**: `read:scep` / `write:scep`

SCEP profiles are named enrollment endpoints served at `/scep/<url_slug>/pkiclient.exe`, each bound to its own CA, optional certificate template, challenge password and approval policy: see [SCEP Server](SCEP-Server#scep-profiles-multiple-endpoints). Challenge secrets are stored encrypted and **never returned** by read endpoints.

**Create request**:
```json
{
  "name": "Devices",
  "url_slug": "devices",
  "description": "MDM device enrollment",
  "ca_id": 1,
  "template_id": 3,
  "challenge_password": "secret",
  "auto_approve": true,
  "enabled": true
}
```

### Update / Delete SCEP Profile

**Endpoints**: `PUT | PATCH /api/v2/scep/profiles/{id}` and `DELETE /api/v2/scep/profiles/{id}`

**Permission**: `write:scep`

Sending an empty `challenge_password` clears the profile's challenge.

### Regenerate Profile Challenge

**Endpoint**: `POST /api/v2/scep/profiles/{id}/challenge/regenerate`

**Permission**: `write:scep`

Generates a fresh challenge and returns it **once** in the response (`data.challenge`); it is never returned again by any read endpoint.

---

## ACME Devices and Renewals

The other ACME routes are listed in [ACME Support](ACME-Support#management-api-v2).

### Attested Devices (since 3.12)

**Permission**: `read:acme` to read, `write:acme` to change and import, `delete:acme` to remove

```http
GET    /api/v2/acme/devices?search=C02&enabled=true&page=1&per_page=50
POST   /api/v2/acme/devices
GET    /api/v2/acme/devices/{id}
PATCH  /api/v2/acme/devices/{id}
DELETE /api/v2/acme/devices/{id}
POST   /api/v2/acme/devices/import     # multipart field file, a CSV
GET    /api/v2/acme/devices/settings
PATCH  /api/v2/acme/devices/settings
```

**Create request**:
```json
{
  "identifier": "C02EXAMPLE01",
  "name": "jane-macbook",
  "san_dns": [],
  "san_email": ["jane@example.com"],
  "enabled": true
}
```

- `identifier` (serial number or UDID, its case kept) and `name` (the CN of the certificates, 64 bytes at most in UTF-8) are required. `409` when the identifier is already listed; `400` with `details.field` for a refused value. `PATCH` takes the same fields except `identifier`, which never changes.
- The list sorts by `created_at` (default, newest first), `name`, `identifier`, `enabled` or `last_issued_at`. Each item carries `last_certificate_id`.
- Reading one device adds `valid_certificates`. `DELETE` answers the same list: those certificates stay valid, and `POST /api/v2/certificates/bulk/revoke` revokes them.
- `import` answers `imported`, `skipped` and `errors` (`line`, `error`, the first 100). A device already listed is skipped, never changed.

**Settings**:
```json
{
  "enabled": true,
  "issuing_ca_id": 3,
  "profile": "",
  "identifier_in_san": false
}
```

`profile` is the name of an ACME profile, empty for 90 days of client authentication. The answer adds `directory_url`, `problem` (why nothing can be issued now, or `null`) and `warnings`. Turning the service on answers `400` with a CA or a profile that cannot issue these certificates, and `409` (`details.nodes`) while a running node of the cluster is older than 3.12.

The devices themselves use `GET /acme/device/directory` and `POST /acme/device/new-account`. See [Apple device attestation](ACME-Support#apple-device-attestation-312).

### Renewals Without Approval (since 3.12)

`acme_renewal_without_approval` (boolean, `false` by default) on `POST /api/v2/policies` and `PUT /api/v2/policies/{id}` lets ACME renewals near expiry pass a policy that holds issuance. It has no effect without `requires_approval`, without `issuance` among the `operations`, or with `renewal` among them. See [Approval Workflows](Approval-Workflows#acme-renewals-without-approval-312).

---

## Key Recovery Endpoints

```http
POST /api/v2/certificates/{id}/key-recovery        # write:key_recovery
GET  /api/v2/key-recovery?status=approved          # read:key_recovery
GET  /api/v2/key-recovery/{id}
POST /api/v2/key-recovery/{id}/approve             # admin:key_recovery
POST /api/v2/key-recovery/{id}/reject              # admin:key_recovery
POST /api/v2/key-recovery/{id}/recover             # write:key_recovery
```

- A request takes a `reason` (required, 2000 characters at most), a decision an optional `note`, and `recover` a `password` (required) and `legacy`; it answers the PKCS#12 file, once.
- `status` is `pending`, `approved`, `recovered`, `expired` (since 3.12), `rejected` or `cancelled`. `expires_at` (since 3.12) is the end of the approval, `null` on a request never approved.
- Deciding a request that is no longer pending answers `409`, and so does `recover` on a request that is not approved or whose approval expired, administrators included.
- The duration of the approvals is `key_recovery_approval_hours` of `PATCH /api/v2/settings/general` (1 to 720, default 168, `admin:settings`).

See [Key Recovery](Key-Recovery).

---

## SSH Endpoints

SSH CAs and certificates are managed separately from X.509. SSH CA routes use the `ssh_cas` resource (`read:ssh_cas`, `write:ssh_cas`, `delete:ssh_cas`), SSH certificate routes the `ssh` resource (`read:ssh`, `write:ssh`, `delete:ssh`).

### List SSH CAs

**Endpoint**: `GET /api/v2/ssh/cas`

**Permission**: `read:ssh_cas`

Returns every SSH CA, unless `page` or `per_page` asks for a page (20 by default). Filters: `search` (in the name), `type` (`user`, `host`, repeatable).

### Create SSH CA

**Endpoint**: `POST /api/v2/ssh/cas`

**Permission**: `write:ssh_cas`

**Request**:
```json
{
  "descr": "Production Host CA",
  "ca_type": "host",
  "key_type": "ed25519",
  "default_ttl": 31536000,
  "max_ttl": 63072000,
  "allowed_principals": ["*.example.com"],
  "allow_any_principal": false,
  "allow_custom_key_id": false,
  "comment": "optional"
}
```

`ca_type` is `user` or `host` (a CA only signs certificates of its own type). `key_type`: `ed25519` (recommended, the default unless FIPS mode refuses it, then `ecdsa-p256`), `rsa`, `ecdsa-p256`, `ecdsa-p384`, `ecdsa-p521`. Since 3.0, `hsm_key_id` creates the CA on an RSA or NIST ECDSA key of an HSM provider instead (needs `read:hsm`; the key type follows the HSM key). `default_ttl`/`max_ttl` accept plain numbers (seconds) or duration strings with `s`/`m`/`h`/`d`/`w`/`y` suffixes (`"24h"`, `"7d"`, `"365d"`); the same formats apply on update and import (`max_ttl: 0` = no maximum, and `null` on update clears either field). Since 3.9 `max_ttl` is the policy: saving a CA (create, import or update) with `default_ttl` above a non-zero `max_ttl` answers `400`, and a CA created with `max_ttl` and no `default_ttl` takes the default of its type brought down to `max_ttl`. `allowed_principals` is an optional list of fnmatch patterns enforced at signing time. A CA without a list signs nothing unless `allow_any_principal` (a boolean, also accepted on update and import) is `true`. `allow_custom_key_id` (a boolean, same places, `false` by default) lets requesters choose the certificates' key ID.

### Get / Update / Delete SSH CA

**Endpoints**: `GET | PUT | DELETE /api/v2/ssh/cas/{id}`

**Permission**: `read:ssh_cas` / `write:ssh_cas` / `delete:ssh_cas`

### Import SSH CA

**Endpoint**: `POST /api/v2/ssh/cas/import`

**Permission**: `write:ssh_cas`

**Request**: `{"descr": "...", "ca_type": "user|host", "private_key": "<PEM or OpenSSH private key>"}`

### Download CA Public Key

**Endpoint**: `GET /api/v2/ssh/cas/{id}/public-key`

**Permission**: `read:ssh_cas`

Returns the CA public key in OpenSSH format (plain text attachment): the value for `TrustedUserCAKeys` (user CAs) or the `@cert-authority` line in `ssh_known_hosts` (host CAs).

### Get Trust Setup Script

**Endpoint**: `GET /api/v2/ssh/cas/{id}/setup-script`

**Permission**: `read:ssh_cas`

**Query Parameters**: `?type=user|host` (defaults to the CA's type), `?hostname=...` (host scripts), `?platform=windows` for a PowerShell variant.

Returns a shell script that installs the CA trust on a server. The same script is also served without authentication at `GET /ssh/setup/{ca_refid}` (same `type`, `hostname` and `platform` parameters), which is the command the SSH CA panel copies.

The script runs as root and edits the SSH configuration, so download it over a verified TLS connection, read it, then run it:

```bash
# --cacert: the UCM CA that issued the server certificate (never -k for a root script)
curl -sSf --cacert ucm-ca.pem -o ucm-ssh-setup.sh \
  "https://pki.example.com:8443/ssh/setup/<ca_refid>"
less ucm-ssh-setup.sh
sudo bash ucm-ssh-setup.sh
```

### Download KRL

**Endpoint**: `GET /api/v2/ssh/cas/{id}/krl`

**Permission**: `read:ssh_cas`

Returns the CA's Key Revocation List in OpenSSH KRL binary format, for `RevokedKeys` in `sshd_config`.

### List SSH Certificates

**Endpoint**: `GET /api/v2/ssh/certificates`

**Permission**: `read:ssh`

Sorted on the server with `sort_by` and `sort_order`, by every column but the principals. An unknown `status` answers `400`. Each certificate carries `serial_shared_with`: the other certificates of its CA holding the same serial, which a KRL entry revokes with it.

### Sign an SSH Certificate

**Endpoint**: `POST /api/v2/ssh/certificates`

**Permission**: `write:ssh`

**Request**:
```json
{
  "ca_id": 1,
  "cert_type": "user",
  "public_key": "ssh-ed25519 AAAA... alice",
  "principals": ["deploy"],
  "validity_seconds": 86400,
  "extensions": ["permit-pty"],
  "critical_options": {"source-address": "10.0.0.0/8"}
}
```

**Response**:
```json
{
  "data": {
    "id": 12,
    "key_id": "deploy@Deploy User CA",
    "serial": 4,
    "cert_type": "user",
    "principals": ["deploy"],
    "valid_from": "2026-07-21T11:55:00",
    "valid_to": "2026-07-22T12:00:00",
    "certificate": "ssh-ed25519-cert-v01@openssh.com AAAA..."
  },
  "message": "SSH certificate issued successfully"
}
```

Notes:

- `cert_type` (`user` or `host`) must match the CA's type.
- `principals` accepts a list or a comma-separated string; at least one is required, and none may contain a comma. The CA's allowed-principals patterns are enforced.
- `validity_seconds` is optional (at least 60 seconds, ending before 9999-12-31T23:59:59Z): defaults to the CA's default TTL (24 hours for a user CA, 365 days for a host CA when it has none), brought down to the CA's max TTL. Since 3.9 a `validity_seconds` beyond a non-zero max TTL answers `400` instead of being capped, and the former ceiling of ten years is gone.
- `valid_from` and `valid_to` (ISO 8601, UTC without an offset) set an explicit range instead, since 3.0: `valid_to` is required with `valid_from` and cannot be combined with `validity_seconds`; a range longer than the CA's max TTL answers `400`.
- `no_expiry: true` signs without expiry (`valid_before` all ones), only under a CA whose `max_ttl` is `0`, and cannot be combined with `validity_seconds`, `valid_from` or `valid_to` (since 3.9, [#497](https://github.com/NeySlim/ultimate-ca-manager/issues/497)). The certificate then answers `no_expiry: true`.
- `key_id`: the CA sets it to `<principals>@<CA name>`. Another value is refused with 400 unless the CA has `allow_custom_key_id`. `extensions` (list or map) and `critical_options` (map) are optional; when omitted, the CA's default extensions apply.
- `critical_options` is accepted on **user** certificates only, and only `force-command`, `source-address` (addresses or CIDR networks, checked), `verify-required` and `name@domain` options; any other option, or any option on a host certificate, is refused with 400.
- Save the `certificate` field next to the key, e.g. `/etc/ssh/ssh_host_ed25519_key-cert.pub` plus a `HostCertificate` directive for hosts, or `~/.ssh/id_ed25519-cert.pub` for users.

### Generate Key Pair + Certificate

**Endpoint**: `POST /api/v2/ssh/certificates/generate`

**Permission**: `write:ssh`

Same body as **Sign** but without `public_key`, plus an optional `key_type` (`ed25519` default). The response additionally contains `private_key`, returned **once**, never stored.

### Get SSH Certificate

**Endpoint**: `GET /api/v2/ssh/certificates/{id}`

**Permission**: `read:ssh`

### Export SSH Certificate

**Endpoint**: `GET /api/v2/ssh/certificates/{id}/export`

**Permission**: `read:ssh`

Returns the certificate in OpenSSH format (`certificate` field), ready to write to a `-cert.pub` file.

### Revoke SSH Certificate

**Endpoint**: `POST /api/v2/ssh/certificates/{id}/revoke`

**Permission**: `write:ssh`

Revoked certificates appear in the CA's KRL: re-download it on servers that enforce `RevokedKeys`. The KRL revokes by serial, so every certificate of the CA sharing that serial is revoked with it (`revoked_with` in the answer). A second revocation of the same certificate is refused.

### Delete SSH Certificate

**Endpoint**: `DELETE /api/v2/ssh/certificates/{id}`

**Permission**: `delete:ssh`

### Import SSH Certificate

**Endpoint**: `POST /api/v2/ssh/certificates/import`

**Permission**: `write:ssh`

**Request**: `{"certificate": "ssh-ed25519-cert-v01@openssh.com AAAA...", "descr": "optional"}`

### Verify / Decode SSH Certificate

**Endpoint**: `POST /api/v2/ssh/certificates/verify`

**Permission**: `read:ssh`

**Request**: `{"certificate": "ssh-ed25519-cert-v01@openssh.com AAAA..."}`: returns the decoded fields (type, key id, principals, validity, signing CA match).

### SSH Statistics

**Endpoint**: `GET /api/v2/ssh/stats`

**Permission**: `read:ssh`

---

## Group and Role Endpoints

User groups can carry **permissions**: a member's effective permissions are their role's unioned with those of their groups.

### List / Create Groups

**Endpoints**: `GET | POST /api/v2/groups`

**Permission**: `read:groups` / `write:groups`

**Create request**:
```json
{
  "name": "Cert Operators",
  "description": "Certificate management team",
  "permissions": ["read:certificates", "write:certificates"]
}
```

### Update / Delete Group

**Endpoints**: `PUT /api/v2/groups/{id}` and `DELETE /api/v2/groups/{id}`

**Permission**: `write:groups` / `delete:groups`

The `permissions` field is validated against the grantable set on create and update.

### Available Group Permissions

**Endpoint**: `GET /api/v2/groups/available-permissions`

**Permission**: `read:groups`

Returns the sorted list of permissions a group may grant, derived from the scopes the API actually enforces, minus `admin:*` / `*`: group membership is never a path to administrator.

### Custom Roles

**Endpoints**: `GET | POST /api/v2/rbac/roles`, `PUT | DELETE /api/v2/rbac/roles/{id}`

**Permission**: `read:users` to read, `admin:users` to change

```json
{
  "name": "Certificate Operator Plus",
  "description": "Operator, with private key export",
  "permissions": ["read:private_keys"],
  "inherits_from": 2
}
```

`inherits_from` is the id of the parent role in `GET /api/v2/rbac/roles`: a custom role or, since 3.12 ([#516](https://github.com/NeySlim/ultimate-ca-manager/issues/516)), the built-in Operator, Auditor or Viewer; any other built-in role answers `400`. The answer gives what the parents grant in `inherited_permissions` and `inherited_scopes`, read only. `GET /api/v2/rbac/effective-permissions/{user_id}` returns what authorization applies to a user. See [User Management](User-Management#inheriting-from-a-role-312).

---

## Windows Enrollment Profiles and AD Connectors

UCM 3.0 replaces the single-row routes of 2.x (`/api/v2/xcep/config`, `/api/v2/wstep/config`, `/api/v2/kerberos/config`, `/api/v2/kerberos/keytab` and `/api/v2/ad-connector`, with `/test` and `/test-saved`): Windows enrollment has one profile per Active Directory realm, and each forest or domain its own connector. An upgrade from 2.254 turns the 2.x settings into the profile `default`, with the same policy ID and template OIDs. See [Windows Autoenrollment](Windows-Autoenrollment).

### Windows Enrollment Profiles

**Permission**: `read:xcep` to read, `write:xcep` to change (plus `write:kerberos` for a keytab)

```http
GET    /api/v2/windows-profiles?q=corp&state=keytab_missing&page=1&per_page=25
GET    /api/v2/windows-profiles/{id}
POST   /api/v2/windows-profiles
PUT    /api/v2/windows-profiles/{id}          # PUT and PATCH: partial update
PATCH  /api/v2/windows-profiles/{id}
DELETE /api/v2/windows-profiles/{id}
POST   /api/v2/windows-profiles/{id}/keytab   # multipart file; dry_run=1 lists its entries
GET    /api/v2/windows-profiles/settings      # switches and SPN shared by every profile
PATCH  /api/v2/windows-profiles/settings
```

- A profile holds its `realm`, issuing and policy CAs (`issuing_ca_refid`, `policy_ca_refid`), templates (`template_ids`), AD connector (`connector_id`), `allowed_ad_group`, keytab and `validity_days`; `policy_id` and `policy_oid_root` are read-only and never change with the CA.
- `state` filters on `complete`, `keytab_missing`, `connector_failing` or `disabled`; `sort_by` takes `name`, `realm`, `created_at`, `status`.
- One profile is the default (`is_default`), which alone serves the UsernamePassword binding and takes `xcep_username`, `xcep_password`, `wstep_username` and `wstep_password`. It cannot be deleted while another profile remains, and a profile through which valid certificates were issued cannot be deleted at all (409): disable it instead. Since 3.11 the default profile is deleted when it is the last one and no valid certificate was issued through it ([#511](https://github.com/NeySlim/ultimate-ca-manager/issues/511)).
- `GET /api/v2/windows-profiles/withdrawal` (`read:xcep`, 3.11) gives the number of profiles, whether a switch or the SPN is left (`settings_left`), and the templates still flagged for Windows enrollment (`templates_flagged`, and `templates` with `read:templates`). `POST /api/v2/windows-profiles/withdrawal` with `{"template_ids": [...]}` (`write:xcep`, `write:wstep` and `write:kerberos`, plus `write:templates` for templates) turns off XCEP, WSTEP and Kerberos, clears the SPN and the Windows flags of the templates named, once no profile remains (`409` otherwise).
- Each keytab entry must be `HTTP/<SPN host>@<realm of the profile>`; a keytab merged for several realms is refused. UCM composes the file the Kerberos acceptor reads from every profile's keytab.
- Passwords and keytabs are never returned, only `*_password_set` and `keytab_set`.

### AD Connectors

**Permission**: `read:ad_connector` to read, `write:ad_connector` to change and test

```http
GET    /api/v2/ad-connectors
GET    /api/v2/ad-connectors/{id}
POST   /api/v2/ad-connectors
PUT    /api/v2/ad-connectors/{id}
DELETE /api/v2/ad-connectors/{id}
POST   /api/v2/ad-connectors/{id}/test       # the saved connector
POST   /api/v2/ad-connectors/test            # submitted values, nothing saved
```

Fields: `name`, `servers`, `port` (389 by default; the Global Catalog ports 3268 and 3269 are refused), `use_ssl`, `verify_ssl`, `ca_bundle`, `base_dn` (with `DC=` components; its domain is the connector's realm), `bind_dn`, `bind_password`, `enabled`, `health_probe_interval`. Read-only: `domain_sid`, `realm`, `health`, `last_test_at`, `last_test_result`. The bind password is write-only: it reads back as `***`, and sending `***` keeps the saved one. A connector used by a profile cannot be deleted (409, `details.profiles`), and a change of its domain moves the realm of the keytab-less profiles that held the old one, or answers 409 naming the others.

---

## Background Jobs, Maintenance and Health

### Background Jobs (since 3.0)

A manual backup, a restore and the audit chain verification (`POST /api/v2/audit/verify`) run in the scheduler process. Their route waits at most 25 seconds: finished by then, it answers as before; otherwise `202 Accepted` with a `Location: /api/v2/system/jobs/<id>` header and the job in `data.job`. `Prefer: respond-async` answers `202` at once. A second start while the job's slot is taken answers `409` naming the active job.

```http
GET  /api/v2/system/jobs                  # ?kind=backup|audit_verify&state=active|final&limit=20
GET  /api/v2/system/jobs/<id>             # state, phase, progress, result
POST /api/v2/system/jobs/<id>/cancel
```

Each job is read and cancelled with its own permission (`admin:system` for backups and restores, `read:audit` for the verification).

### Cluster Maintenance and Service Status

```http
GET    /api/v2/system/maintenance         # the HA cluster maintenance, if any
POST   /api/v2/system/maintenance         # set it by hand, around a restore with PostgreSQL's own tools
DELETE /api/v2/system/maintenance         # lift it
GET    /api/v2/system/service/status      # every node, with its heartbeat and version
```

During a maintenance (and on a single node during a restore) every write answers `503` with `Retry-After`; reads, OCSP, CRLs and health checks are served. See [High Availability](High-Availability).

### Health

No authentication. `GET /health` (also `/api/health`, `/api/v2/health`) answers `status`, `version`, `started_at`, `websocket`, `fips_active`, `ha`, `node_id` and `leader`, plus `cluster` and `maintenance` in HA. `GET /health/ready` answers `503` while the node cannot serve (database down, maintenance, safe mode in HA, node not registered yet). `GET /health/live` reads nothing from the database.

---

## Error Codes

| Code | Message | Description |
|------|---------|-------------|
| 200 | OK | Success |
| 201 | Created | Resource created |
| 202 | Accepted | A background job was started: follow it at the `Location` given |
| 400 | Bad Request | Invalid parameters (an unknown option, sort key or status included) |
| 401 | Unauthorized | Missing/invalid session or API key, or a locked session (`urn:ucm:problem:session-locked`) |
| 403 | Forbidden | Permission denied, or an address outside the admin access allowlist |
| 404 | Not Found | Resource not found |
| 409 | Conflict | Conflict (e.g., serial exists, FK dependency, a job already running); `code: ha_mode` for an operation HA mode refuses |
| 422 | Unprocessable Entity | Validation failed |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server error |
| 503 | Service Unavailable | Busy SQLite database (`urn:ucm:problem:database-busy`), restore or HA cluster maintenance in progress: retry after `Retry-After` |

**Error Format**: errors are [RFC 7807](https://datatracker.ietf.org/doc/html/rfc7807) problem details, served as `Content-Type: application/problem+json`:

```json
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "detail": "Certificate not found",
  "instance": "/api/v2/certificates/42",

  "error": true,
  "message": "Certificate not found",
  "code": 404
}
```

| Member | Meaning |
|--------|---------|
| `type` | Problem type URI. `about:blank` means the status code carries the whole meaning (RFC 7807 §4.2); a `urn:ucm:problem:*` URN names a case the client must tell apart |
| `title` | Short summary: the HTTP status phrase when `type` is `about:blank` |
| `status` | HTTP status code |
| `detail` | Human-readable explanation of *this* occurrence |
| `instance` | Path of the request that failed |
| `details` | Optional structured context (e.g. the offending field), when available |

> **Compatibility:** the historical `error`, `message` and `code` keys are still sent alongside the RFC 7807 members, and `message` always carries the same text as `detail`. Existing integrations keep working unchanged; new clients should read `detail`/`status`.

Authentication (401) and unrouted-path (404, 405) errors use this same shape. A permission refusal (403) and a rate limit (429) answer `application/json` with `error` and `message` only.

**Protocol endpoints are different.** ACME (`/acme/*`) and EST (`/.well-known/est/*`) return their own problem documents defined by their RFCs: ACME uses registered `urn:ietf:params:acme:error:*` type URNs and does not carry the UCM legacy keys.

---

## Examples

### Python

```python
import requests

# Create a session (handles cookies automatically)
session = requests.Session()
session.verify = False  # Only for dev/test

# Login, then send the CSRF token on every state-changing request
login = session.post(
    'https://localhost:8443/api/v2/auth/login/password',
    json={'username': 'admin', 'password': 'your_password'}
).json()
session.headers['X-CSRF-Token'] = login['data']['csrf_token']

# List CAs (session cookie sent automatically)
cas = session.get(
    'https://localhost:8443/api/v2/cas'
).json()

# Issue certificate
cert = session.post(
    'https://localhost:8443/api/v2/certificates',
    json={
        'ca_id': 2,
        'cert_type': 'server',
        'cn': 'api.example.com',
        'key_type': 'RSA',
        'key_size': '2048',
        'validity_days': 365
    }
).json()

print(f"Certificate serial: {cert['data']['serial_number']}")

# Alternative: Using API key (no login required)
api_response = requests.get(
    'https://localhost:8443/api/v2/cas',
    headers={'X-API-Key': 'ucm_ak_your_api_key_here'},
    verify=False
)
```

### Bash/cURL

```bash
#!/bin/bash

BASE_URL="https://localhost:8443/api/v2"

# Login, save the session cookie and keep the CSRF token
CSRF=$(curl -sk -X POST "$BASE_URL/auth/login/password" \
  -H "Content-Type: application/json" \
  -c cookies.txt \
  -d '{"username":"admin","password":"your_password"}' | jq -r '.data.csrf_token')

# List certificates with expiring status
curl -sk -b cookies.txt "$BASE_URL/certificates?status=expiring" \
  | jq '.data[] | {cn: .common_name, expiry: .valid_to}'

# Revoke certificate
curl -sk -X POST "$BASE_URL/certificates/123/revoke" \
  -b cookies.txt \
  -H "X-CSRF-Token: $CSRF" \
  -H "Content-Type: application/json" \
  -d '{"reason":"keyCompromise"}' \
  | jq '.'

# Alternative: Using API key (no login/cookies needed)
curl -sk "$BASE_URL/certificates" \
  -H "X-API-Key: ucm_ak_your_api_key_here" \
  | jq '.'
```

### JavaScript/Node.js

```javascript
// Using fetch with credentials (browser) or a cookie-aware client (Node.js)

// For Node.js, use a library that handles cookies (e.g., node-fetch + tough-cookie)
// Browser example with fetch:

async function main() {
  // Login (session cookie set automatically in browser)
  const login = await fetch('https://localhost:8443/api/v2/auth/login/password', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    credentials: 'include',
    body: JSON.stringify({username: 'admin', password: 'your_password'})
  });
  const csrfToken = (await login.json()).data.csrf_token;

  // Create certificate (session cookie sent automatically, CSRF token required)
  const response = await fetch('https://localhost:8443/api/v2/certificates', {
    method: 'POST',
    headers: {'Content-Type': 'application/json', 'X-CSRF-Token': csrfToken},
    credentials: 'include',
    body: JSON.stringify({
      ca_id: 2,
      cert_type: 'server',
      cn: 'app.example.com',
      key_type: 'ECDSA',
      key_size: 'secp256r1',
      validity_days: 90
    })
  });
  const cert = await response.json();
  console.log('Certificate created:', cert.data.serial_number);

  // Alternative: Using API key (no login required)
  const apiResponse = await fetch('https://localhost:8443/api/v2/certificates', {
    headers: {'X-API-Key': 'ucm_ak_your_api_key_here'}
  });
}

main();
```

### Ansible

UCM does not ship an official Ansible collection, but the REST API is easy to
call from a playbook with the built-in [`ansible.builtin.uri`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/uri_module.html)
module and an API key (`My Account → API Keys`, header `X-API-Key`).

This pattern is all most teams need to deploy certificates from UCM to their
targets, with no extra collection or Galaxy dependency.

```yaml
# vars.yml
ucm_url: https://ca.example.com:8443
ucm_api_key: ucm_ak_your_api_key_here   # read:private_keys scope if you need the private key
```

```yaml
# playbook.yml: fetch a certificate (with private key) and write it to disk
- name: Deploy web server certificate from UCM
  hosts: webservers
  vars_files: [vars.yml]
  tasks:
    - name: Export certificate as PEM (cert + private key) via API
      ansible.builtin.uri:
        url: "{{ ucm_url }}/api/v2/certificates/42/export"
        method: POST
        headers:
          X-API-Key: "{{ ucm_api_key }}"
          Content-Type: application/json
        body_format: json
        body:
          format: pem
          include_key: true
          include_chain: true
        return_content: true
        validate_certs: false   # set to true with a trusted CA in production
      register: ucm_export
      delegate_to: localhost

    - name: Write bundle to target
      ansible.builtin.copy:
        dest: /etc/ssl/private/web.crt
        content: "{{ ucm_export.content }}"
        mode: "0600"
```

```yaml
# Lookup a certificate by common name (returns the first match)
- name: Find certificate ID by CN
  ansible.builtin.uri:
    url: "{{ ucm_url }}/api/v2/certificates?search=app.example.com&per_page=10"
    method: GET
    headers:
      X-API-Key: "{{ ucm_api_key }}"
    return_content: true
    validate_certs: false
  register: ucm_search
  delegate_to: localhost

- name: Show first matching cert ID
  ansible.builtin.debug:
    msg: "ID = {{ (ucm_search.json.data | first).id }}"
```

Notes:

- **PKCS#12 export requires a password.** Always send it as a JSON body in a
  `POST` request, never in the query string: the API rejects it there, and
  since 3.0 also refuses a `GET` that asks for the key.
- **Private-key exports require the `read:private_keys` permission**
  on the API key's user (`write:certificates` is not sufficient). Among the
  built-in roles only Admin holds it; a custom role can grant it. Roles without
  it must use the approval-gated Key Recovery flow.
  Cert/chain-only exports work with `read:certificates`.
- Wrap the `uri` calls in a `delegate_to: localhost` block so the UCM host is
  contacted from the controller, not from every managed node.

---

## Resources

- **OpenAPI Spec**: each instance serves `/api/docs` (Swagger UI) and `/api/docs/apispec.json`, versioned with the release and generated from the route table: every `/api/v2` route with its methods and path parameters. Request bodies and answers are described on this page
- **Rate Limiting**: standard tier 600 req/min per IP, auth endpoints 30 req/min; private/LAN addresses are exempt by default (all configurable via `RATE_LIMIT_*` environment variables)

---

**More info**: [User Manual](User-Manual) | [Troubleshooting](Troubleshooting)
