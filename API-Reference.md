# REST API Reference

Guide to the most used routes of the Ultimate Certificate Manager REST API. It does not cover every route. Each instance also serves `/api/docs` (Swagger UI) and `/api/docs/apispec.json`, whose specification describes only the WebSocket events route, not the REST routes.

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
12. [SSH Endpoints](#ssh-endpoints)
13. [Group Endpoints](#group-endpoints)
14. [AD Connector Endpoints](#ad-connector-endpoints)
15. [Error Codes](#error-codes)
16. [Examples](#examples)

---

## Introduction

### Base URL

```
https://<your-server>:8443/api/v2
```

### Format

- **Request**: JSON
- **Response**: JSON
- **Encoding**: UTF-8
- **Bulk routes** (`.../bulk/*`) take `{"ids": [...]}` and accept at most **100** identifiers per request (since v2.230); the interface splits a larger selection
- **Listing routes** clamp the page size at both ends (since v2.230). An unrecognised `status` filter is refused (400) on the certificate, SSH certificate and user certificate lists; the other lists (discovery, SCEP requests, approvals, ACME orders, EAB credentials, key recovery) ignore it and return no item
- **Success responses** carry `data`, plus `meta` on paginated lists and `message` on some actions; there is no `success` key

### Required Headers

```http
Content-Type: application/json
```

Authentication is handled via **session cookies** (set automatically on login) or **API keys** (`X-API-Key` header, or `Authorization: Bearer ucm_ak_...` since 2.243). Since 2.243 a key that fails is refused (`401`) even when a session cookie is present. A bearer token counts as an API key only when it starts with `ucm_ak_`; any other bearer token (an IdP token relayed by an authenticating proxy, for instance) is ignored and the session applies.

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

**Forced password change.** While `force_password_change` is `true` (the first-boot `admin` account, for instance), the session may only set a new password with `POST /api/v2/account/password` and `{"new_password": "..."}`, or log out. Every other call answers `403` with `"must_change_password": true`. API keys are not affected: creating one already needs a session past the change.

### mTLS Login

**Endpoint**: `POST /api/v2/auth/login/mtls`

Authenticate using a client certificate presented during the TLS handshake.

### 2FA Completion

**Endpoint**: `POST /api/v2/auth/login/2fa`

Complete two-factor authentication after the password login with a TOTP code or a recovery code (`{"code": "123456"}`).

When the password login answers `"requires_2fa": true`, its `methods` list names the second factors the account has: `totp` and/or, since 2.243, `webauthn` (a registered security key). A key answers with `POST /api/v2/auth/login/2fa/webauthn/options`, then `POST /api/v2/auth/login/2fa/webauthn/verify` with `{"response": {...}}` from `navigator.credentials.get()`, one attempt per challenge. Failures with either factor count toward the same 2FA lockout. See [WebAuthn Support](WebAuthn-Support#second-factor-after-a-password).

Since 2.243 an administrator (`write:users`) manages another user's keys with `GET /api/v2/users/{id}/webauthn`, `PATCH /api/v2/users/{id}/webauthn/{key_id}` (`{"enabled": false}`) and `DELETE /api/v2/users/{id}/webauthn/{key_id}`. Removing or disabling the last second factor of an account whose 2FA is required answers `409` (`reason: last_second_factor`) until repeated with `?confirm=last_factor`; the user then enrols a factor again at the next login. Each change is audited.

### Verify Session

**Endpoint**: `GET /api/v2/auth/verify`

Check if the current session is valid.

### Available Auth Methods

**Endpoint**: `GET /api/v2/auth/methods`

Detect which authentication methods are enabled on the server.

### Password Reset

**Request reset**: `POST /api/v2/auth/forgot-password` with `{"email": "..."}` (3 requests per hour). The e-mailed link, valid one hour, is built from the Base URL, else the server FQDN, never from the request's Host. The answer is 503 when e-mail is not configured or when neither the Base URL nor the FQDN is set; otherwise it is the same whether or not the address exists.

**Complete reset**: `POST /api/v2/auth/reset-password`

### Logout

**Endpoint**: `POST /api/v2/auth/logout`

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

**CSRF token.** With a session cookie, every `POST`, `PUT`, `PATCH` and `DELETE` must also carry the `csrf_token` returned by the login response in an `X-CSRF-Token` header, or the server answers `403 CSRF validation failed`. The token is valid for 24 hours. Requests authenticated with an API key (`X-API-Key`, or `Authorization: Bearer` since 2.243) are exempt, which is why API keys are the simpler choice for scripts.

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

For automation, create an API key in Account → API Keys and pass it as `X-API-Key: ucm_ak_...` header. No login or session management is required.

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
?page=1
&per_page=20             # default: 20, max: 100
```

Without `page` or `per_page`, every CA is returned in one response.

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

`keyAlgo` is `RSA`, `ECDSA` or `EC` (case-insensitive) with an optional `keySize`, or a full label such as `RSA-4096` or `EC-P384`. Anything else is refused with a 400 (v2.240; earlier versions silently fell back to RSA-2048).

**Response**: `201` with the new CA object (same shape as `GET /api/v2/cas/{id}`) in `data`.

### Export a CA

**Endpoint**: `GET` or `POST /api/v2/cas/{id}/export`

**Permission**: `read:cas` for the certificate; exporting the CA **private key** (`include_key`, `pkcs12`, `pfx`, `key`, `jks`) also needs `write:cas` and, since 2.243, `read:private_keys`, which only Admin holds among the built-in roles (a custom role can grant it). Before 2.243 `write:cas` was enough. Each key export is recorded in the audit log (`private_key_exported`, since 2.243). A CA whose key is in an HSM cannot export it (409).

**Parameters** (query string for `GET`, JSON body for `POST`):
```
format=pem            # pem, der, pkcs7 (p7b), pkcs12, pfx, key
include_key=false     # true/false
include_chain=false   # true/false
password=...          # protects pkcs12/pfx, or encrypts the PEM key
chain_variant=auto    # auto, primary or cross:<id> (since v2.247)
```

A password, a key-bearing format or `include_key=true` is refused on `GET` (400): send those requests as `POST` with a JSON body.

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
  "ocsp_enabled": true,
  "ocsp_url": "http://ocsp.example.com",
  "cdp_enabled": true,
  "cdp_url": "http://pki.example.com/crl/1.crl"
}
```

### Delete a CA

**Endpoint**: `DELETE /api/v2/cas/{id}`

**Permission**: `delete:cas`

**Response**: `204 No Content`

> A CA cannot be deleted (409) while it has intermediate CAs, issued certificates (revoked ones included: delete them), a SCEP profile or another service bound to it; the message names the blocker.

### Import a CA

**Endpoint**: `POST /api/v2/cas/import`

**Permission**: `write:cas`

Supports PEM, DER, PKCS#12, and PKCS#7 formats via file upload or pasted PEM content.

`cross_mode` (since v2.247) decides what happens to a cross-certificate of a CA already in UCM: `auto` (default), `attach`, `replace` or `refuse`. See [Import/Export](Import-Export).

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

**Download the CSR**: `GET /api/v2/cas/{id}/csr` — permission `read:cas`, returns the PEM CSR (404 when no CSR is outstanding).

**Install the signed certificate**: `POST /api/v2/cas/{id}/certificate` — permission `write:cas`. Multipart `file` (PEM or DER) or JSON `{"pem_content": "..."}`. Activates a pending CA, or installs a renewal on an active one; the certificate's public key must match the CA's stored private key (400 otherwise). Response includes a `warnings` array (unknown issuer, subject rewritten by the signer, …).

**Re-issue a CSR from the same key**: `POST /api/v2/cas/{id}/renew-csr` — permission `write:cas`, optional body `{"digest": "sha256|sha384|sha512"}`. 409 when the CA is offline.

### Externally-signed CRL upload (since v2.215)

**Endpoint**: `POST /api/v2/cas/{id}/crl` — permission `write:crl`. Multipart `file` (PEM or DER) or JSON `{"pem_content": "..."}`.

Accepted only for CAs UCM cannot sign for (key-less certificate-only import, or offline CA); CAs UCM holds a usable key for keep generating their own CRLs (409). The CRL must be a complete (non-delta) CRL whose signature verifies against the CA certificate and whose issuer matches the CA subject (400 otherwise), and it must be newer than the currently served one — CRL number and `thisUpdate` must not regress (409). The accepted CRL is served at the CA's existing CDP path and consulted by OCSP for that issuer. See [CRL & CDP](CRL-CDP#externally-signed-crls-for-offline--key-less-cas-since-v2215).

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

`format` is `pem` or `pkcs7` (`p7b`).

---

## Certificate Endpoints

### List Certificates

**Endpoint**: `GET /api/v2/certificates`

**Permission**: `read:certificates`

**Query Parameters**:
```
?status=valid              # valid, revoked, expired, expiring
?ca_id=1                   # Filter by CA ID
&search=example.com        # CN, serial, subject, description
&template_modified=true    # Only certificates diverging from their template (since v2.205)
&page=1
&per_page=20               # default: 20, max: 100
&sort_by=subject           # subject, issuer, valid_to, valid_from, created_at, serial_number, key_algo, status
&sort_order=desc           # asc, desc
```

**Response**:
```json
{
  "data": [
    {
      "id": 123,
      "refid": "a1b2c3d4-e5f6-...",
      "serial_number": "4F5E6D7C8B9A",
      "common_name": "www.example.com",
      "descr": "Production web server",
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
    "serial_number": "4F5E6D7C8B9A",
    "common_name": "www.example.com",
    "descr": "Production web server",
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
    "created_at": "2026-01-01T00:00:00Z"
  }
}
```

> `template_overrides` (since v2.205) lists the template default fields (`key_type`, `validity_days`, `digest`) the issuance request explicitly overrode — frozen at issuance and kept on at-par renewal. Filter diverged certificates with `?template_modified=true` on the list endpoint.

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

**Permission**: `write:csrs` + `write:certificates` — signing as `intermediate_ca` additionally requires `write:cas` (since v2.204)

**Request**:
```json
{
  "ca_id": 2,
  "cert_type": "server",
  "validity_days": 365
}
```

**Response**: the signed certificate object in `data` (message `CSR signed successfully`), or an approval-pending answer as for issuance.

> **Sub-CA constraints (since v2.204):** when `cert_type` is `intermediate_ca`, the resulting sub-CA's `pathLenConstraint` is clamped below the parent CA's, per RFC 5280 §4.2.1.9 — a parent with `pathLen` 0 refuses to issue a sub-CA outright. The same clamp applies to sub-CAs created via `POST /api/v2/cas`.

### Export a Certificate

**Endpoint**: `GET` or `POST /api/v2/certificates/{id}/export`

**Permission**: `read:certificates`; exporting the **private key** (`include_key=true`, or a `pkcs12`/`pfx`/`key`/`jks` format) additionally requires the `read:private_keys` scope (since v2.204), held by the admin role or, since 2.243, granted by a custom role; roles without it must use the approval-gated [Key Recovery](Key-Recovery) flow. Since 2.243 each key export is recorded in the audit log (`private_key_exported`)

**Parameters** (query string for `GET`, JSON body for `POST`):
```
format=pem             # pem, der, pkcs7 (p7b), pkcs12, pfx, jks
include_key=false      # true/false
include_chain=false    # true/false
include_root=false     # true/false
password=...           # required for pkcs12, pfx and jks (8 to 256 characters)
```

A `password`, or a `pkcs12` / `pfx` / `jks` format, is refused on `GET` (400): send those as `POST` with a JSON body. The response is the file itself.

### Delete a Certificate

**Endpoint**: `DELETE /api/v2/certificates/{id}`

**Permission**: `delete:certificates`

**Response**: `204 No Content`

> Since v2.214, a **valid, non-revoked** certificate returns `409 Conflict` — revoke it first so the revocation reaches CRL/OCSP. Expired or revoked certificates, and CSR-only records, delete normally.

### Renew a Certificate

**Endpoint**: `POST /api/v2/certificates/{id}/renew`

**Permission**: `write:certificates`

Since v2.214 renewal is **in-place**: the response carries the **same `id` and `refid`**, `created_at` is preserved, `renewed_at`/`renewed_times` track the history, and the superseded serial stays on the CRL (reason `superseded`) until the old expiry. UCM-held keys are re-keyed; protocol-enrolled certificates (SCEP/EST/ACME) are re-signed with their existing public key. A revoked certificate returns `409 Conflict`.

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

Since 2.243, when a revocation policy requires approval for the caller, the certificate is not revoked yet: the answer carries `approval_required: true`, the `approval_id`, `request_type: "revocation"`, `policy_name` and `status: "pending_approval"`. The same applies to `POST /api/v2/user-certificates/{id}/revoke`. Administrators bypass the queue.

### Remove Certificate Hold

**Endpoint**: `POST /api/v2/certificates/{id}/unhold`

**Permission**: `write:certificates`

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

To import a key in PEM, put it in the same file as the certificate. Only the first certificate of a PEM file is read: import the intermediates separately (a CA certificate is detected and stored as a key-less CA, which needs `write:cas`). A key that does not match the certificate is refused (`400`).

**Replacing a certificate.** When a certificate with the same subject and issuer exists, it is updated in place and keeps its ID (`200`); otherwise a new one is created (`201`). A stored key that no longer matches is unbound unless the new key is sent. Several homonyms that the key cannot tell apart answer `409`. A certificate issued for a CSR pending in UCM completes that request instead.

Renewing an externally issued certificate from a script:

```bash
cat cert.pem key.pem > bundle.pem
curl -sS -H "X-API-Key: $UCM_API_KEY" \
  -F file=@bundle.pem -F name=www.example.com \
  https://ucm.example.com:8443/api/v2/certificates/import
```

Since v2.253, an import that replaces a certificate under a new serial number counts as a renewal and queues its deploy bindings (see [Deploy Hooks Endpoints](#deploy-hooks-endpoints-since-v2215)); re-importing the same serial queues nothing. Up to v2.252 the import does not trigger them: push with `POST /api/v2/deploy/bindings/{id}/deploy`.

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

### Bulk Export Certificates

**Endpoint**: `GET` or `POST /api/v2/certificates/export`

**Permission**: `read:certificates`

**Parameters**: `format=pem` (`pem` or `pkcs7` / `p7b`), `include_chain=true`. Certificates only, no private keys.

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

Since 2.243, certificates whose revocation a policy holds for approval are listed under `pending_approval` (`id`, `approval_id`, `policy_name`) instead of being revoked.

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

`format` is `pem` or `pkcs7` (`p7b`).

---

## Dashboard & Stats Endpoints

### Dashboard Statistics

**Endpoint**: `GET /api/v2/dashboard/stats`

**Permission**: Authenticated (any role)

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

**Permission**: any authenticated user (session or API key); no specific permission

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

**Permission**: Authenticated (any role)

**Query Parameters**: `?limit=20`

### Certificate Trend

**Endpoint**: `GET /api/v2/dashboard/certificate-trend`

**Permission**: Authenticated (any role)

**Query Parameters**: `?days=7` (1–90)

### System Status

**Endpoint**: `GET /api/v2/dashboard/system-status`

**Permission**: any authenticated user (session or API key); no specific permission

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

Push certificates and CRLs to remote hosts over SSH/SFTP, with a fixed reload command per binding, or to an HTTP API (`kind: "http"`: URL, method, encrypted headers and a body template) — see [Deploy Hooks](Deploy-Hooks). All endpoints require the **admin-only** `deploy` resource — `read:deploy` for reads, `write:deploy` for create/update/test/deploy/retry, `delete:deploy` for the DELETE routes; API keys can be scoped to them.

### Targets

**List / create**: `GET | POST /api/v2/deploy/targets`

Create body: `{"name", "host", "port"?, "username", "private_key"?}` (since v2.233 the reload command belongs to each binding) — without `private_key`, UCM generates an ed25519 keypair and returns the `public_key` to install on the target. The private key is stored encrypted and never returned.

**Get / update / delete**: `GET | PATCH | DELETE /api/v2/deploy/targets/{id}` — PATCH accepts the same fields plus `enabled` and `reset_host_key: true` (changing `host`/`port` also resets the pinned host key). DELETE removes the target's bindings and delivery history.

**Test connection**: `POST /api/v2/deploy/targets/{id}/test` — SSH + SFTP handshake without writing anything; pins the host key on a first successful connect and returns its SHA256 fingerprint. `409` on a host-key mismatch, `502` on connection/auth failure.

### Bindings

**List / create**: `GET | POST /api/v2/deploy/bindings` — list filters: `?certificate_id=` or `?target_id=` (each row includes the latest delivery). Create body: `{"target_id", "certificate_id", "cert_path"?, "key_path"?, "fullchain_path"?, "include_root"?, "reload_command"?, "enabled"?}` — absolute, mutually distinct file paths on the target, at least one required; `key_path` is refused when UCM does not hold the certificate's private key. One binding per (target, certificate) pair (`409` on duplicate). Creating a binding **queues the initial deployment** right away.

**Update / delete**: `PATCH | DELETE /api/v2/deploy/bindings/{id}`

**Deploy now**: `POST /api/v2/deploy/bindings/{id}/deploy` — synchronous manual push; returns the delivery record (`502` with the error when the push fails; manual runs don't background-retry).

### CRL bindings (since v2.233)

**List / create**: `GET | POST /api/v2/deploy/crl-bindings` — create body: `{"target_id", "ca_id", "crl_path", "format"? ("pem" or "der"), "include_parent_crls"? (PEM only), "reload_command"?, "enabled"?}`. Creating one queues the initial push; every new complete CRL of the CA is pushed again.

**Update / delete / deploy now**: `PATCH | DELETE /api/v2/deploy/crl-bindings/{id}`, `POST /api/v2/deploy/crl-bindings/{id}/deploy`

### Deliveries

**List**: `GET /api/v2/deploy/deliveries` — filters `?binding_id=` or `?certificate_id=`, `?limit=` (max 200). Each delivery carries `status` (`pending`/`delivered`/`failed`), `attempts`, `last_error` and a `detail` object (pushed paths, reload exit code/stderr).

**Retry**: `POST /api/v2/deploy/deliveries/{id}/retry` — requeues a `failed` delivery.

Automatic deliveries are queued on `certificate.issued` / `certificate.renewed` and drained by a scheduler task every 30 s with exponential backoff (5 attempts).

---

## AIA CA Issuers Endpoints

Public endpoints for downloading CA certificates (RFC 5280 §4.2.2.1). No authentication required.

### Download CA Certificate (DER)

**Endpoint**: `GET /ca/{ca_refid}.cer`

**Response**: `application/pkix-cert` — DER-encoded X.509 certificate

Also accepts legacy numeric ID: `GET /ca/{ca_id}.cer`

### Download CA Certificate (PEM)

**Endpoint**: `GET /ca/{ca_refid}.pem`

**Response**: `application/x-pem-file` — PEM-encoded X.509 certificate

### Notes

- No authentication — public access for certificate chain building
- Available on both HTTPS (8443) and HTTP protocol server (8080)
- Cache-Control: `public, max-age=86400`
- Returns `404` if CA not found or has no certificate

---

## Discovery Endpoints

### List Discovered Certificates

**Endpoint**: `GET /api/v2/discovery`

**Permission**: `read:certificates`

**Query Parameters**: `?limit=50&offset=0&profile_id=1&status=managed` (`managed`, `unmanaged`, `error`; another value returns no item)

### Discovery Statistics

**Endpoint**: `GET /api/v2/discovery/stats`

**Permission**: `read:certificates`

**Query Parameters**: `?profile_id=1` (optional)

### Get Discovered Certificate

**Endpoint**: `GET /api/v2/discovery/{id}`

**Permission**: `read:certificates`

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

**Query Parameters**: `?format=csv` (csv, json), `&profile_id=1`, `&status=managed`

### Bulk Resolve DNS

**Endpoint**: `POST /api/v2/discovery/bulk-resolve-dns`

**Permission**: `admin:system`

### Scan Profiles

**List profiles**: `GET /api/v2/discovery/profiles` — Permission: `read:certificates`

**Create profile**: `POST /api/v2/discovery/profiles` — Permission: `admin:system`

**Request**:
```json
{
  "name": "Production Servers",
  "targets": ["10.0.1.0/24", "web.example.com"],
  "ports": [443, 8443],
  "timeout": 10,
  "max_workers": 50,
  "resolve_dns": true
}
```

**Get profile**: `GET /api/v2/discovery/profiles/{id}` — Permission: `read:certificates`

**Update profile**: `PUT /api/v2/discovery/profiles/{id}` — Permission: `admin:system`

**Delete profile**: `DELETE /api/v2/discovery/profiles/{id}` — Permission: `admin:system`

### Trigger Scans

**Profile scan**: `POST /api/v2/discovery/profiles/{id}/scan` — Permission: `admin:system`

**Ad-hoc scan**: `POST /api/v2/discovery/scan` — Permission: `admin:system`

**Request**:
```json
{
  "targets": ["192.168.1.0/24"],
  "ports": [443],
  "timeout": 10,
  "max_workers": 50,
  "resolve_dns": true
}
```

### Scan History

**List runs**: `GET /api/v2/discovery/runs` — Permission: `read:certificates`

**Query Parameters**: `?limit=20&offset=0&profile_id=1`

**Get run details**: `GET /api/v2/discovery/runs/{id}` — Permission: `read:certificates`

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

`revoked_certificates` is new in 2.243. The schedule also accepts `pdf_<template>` keys (`pdf_executive`, `pdf_certificate_inventory`, `pdf_compliance`, `pdf_ca_overview`, `pdf_security_audit`) and the older `executive_pdf`. Generating and downloading reports needs `export:audit` in addition to `read:audit`; among the built-in roles only Admin holds `export:audit`, and since 2.243 a custom role can grant it. See [Reports](Reports).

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

`challenge_validity` is in **hours** (1 to 720, default 24); `time_skew_minutes` is 1 to 1440. Per-profile SCEP URLs are `/scep/<profile>/pkiclient.exe` (see [SCEP Server](SCEP-Server)).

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

### List SCEP Requests

**Endpoint**: `GET /api/v2/scep/requests`

**Permission**: `read:scep`

**Query Parameters**: `?status=pending` (optional)

### Approve SCEP Request

**Endpoint**: `POST /api/v2/scep/{request_id}/approve`

**Permission**: `write:scep`

### Reject SCEP Request

**Endpoint**: `POST /api/v2/scep/{request_id}/reject`

**Permission**: `write:scep`

**Request**:
```json
{
  "reason": "Unauthorized device"
}
```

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

### Get SCEP Challenge

**Endpoint**: `GET /api/v2/scep/challenge/{ca_id}`

**Permission**: `write:scep` — possessing the challenge password grants the ability to enroll certificates, which is operationally equivalent to write access

### Regenerate SCEP Challenge

**Endpoint**: `POST /api/v2/scep/challenge/{ca_id}/regenerate`

**Permission**: `write:scep`

### List / Create SCEP Profiles

**Endpoints**: `GET | POST /api/v2/scep/profiles`

**Permission**: `read:scep` / `write:scep`

SCEP profiles (since v2.204) are named enrollment endpoints served at `/scep/<url_slug>/pkiclient.exe`, each bound to its own CA, optional certificate template, challenge password and approval policy — see [SCEP Server](SCEP-Server#scep-profiles-multiple-endpoints). Challenge secrets are stored encrypted and **never returned** by read endpoints.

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

## SSH Endpoints

SSH CAs and certificates are managed separately from X.509. SSH CA routes use the `ssh_cas` resource (`read:ssh_cas`, `write:ssh_cas`, `delete:ssh_cas`), SSH certificate routes the `ssh` resource (`read:ssh`, `write:ssh`, `delete:ssh`).

### List SSH CAs

**Endpoint**: `GET /api/v2/ssh/cas`

**Permission**: `read:ssh_cas`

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

`ca_type` is `user` or `host` (a CA only signs certificates of its own type). `key_type`: `ed25519` (recommended), `rsa`, `ecdsa-p256`, `ecdsa-p384`, `ecdsa-p521`. `default_ttl`/`max_ttl` accept plain numbers (seconds) or, since v2.205, duration strings with `s`/`m`/`h`/`d`/`w`/`y` suffixes (`"24h"`, `"7d"`, `"365d"`); the same formats apply on update and import (`max_ttl: 0` = no cap). `allowed_principals` is an optional list of fnmatch patterns enforced at signing time. Since 2.245, a CA without a list signs nothing unless `allow_any_principal` (a boolean, also accepted on update and import) is `true`. Since 2.249, `allow_custom_key_id` (a boolean, same places, `false` by default) lets requesters choose the certificates' key ID.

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

Returns the CA public key in OpenSSH format (plain text attachment) — the value for `TrustedUserCAKeys` (user CAs) or the `@cert-authority` line in `ssh_known_hosts` (host CAs).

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
- `principals` accepts a list or a comma-separated string; at least one is required, and since 2.249 none may contain a comma. The CA's allowed-principals patterns are enforced.
- `validity_seconds` is optional (60s to 10 years): defaults to the CA's default TTL (86400 if unset), capped by the CA's max TTL.
- `key_id`: the CA sets it to `<principals>@<CA name>`. Since 2.249 another value is refused with 400 unless the CA has `allow_custom_key_id`. `extensions` (list or map) and `critical_options` (map) are optional; when omitted, the CA's default extensions apply.
- `critical_options` is accepted on **user** certificates only, and only `force-command`, `source-address` (addresses or CIDR networks, checked), `verify-required` and `name@domain` options; any other option, or any option on a host certificate, is refused with 400 (v2.252).
- Save the `certificate` field next to the key, e.g. `/etc/ssh/ssh_host_ed25519_key-cert.pub` plus a `HostCertificate` directive for hosts, or `~/.ssh/id_ed25519-cert.pub` for users.

### Generate Key Pair + Certificate

**Endpoint**: `POST /api/v2/ssh/certificates/generate`

**Permission**: `write:ssh`

Same body as **Sign** but without `public_key`, plus an optional `key_type` (`ed25519` default). The response additionally contains `private_key` — returned **once**, never stored.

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

Revoked certificates appear in the CA's KRL — re-download it on servers that enforce `RevokedKeys`.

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

**Request**: `{"certificate": "ssh-ed25519-cert-v01@openssh.com AAAA..."}` — returns the decoded fields (type, key id, principals, validity, signing CA match).

### SSH Statistics

**Endpoint**: `GET /api/v2/ssh/stats`

**Permission**: `read:ssh`

---

## Group Endpoints

User groups can carry **permissions**: a member's effective permissions are their role's unioned with those of their groups (enforced since v2.201; UI permission picker since v2.204).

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

Returns the sorted list of permissions a group may grant (since v2.204) — derived from the scopes the API actually enforces, minus `admin:*` / `*`: group membership is never a path to administrator.

---

## AD Connector Endpoints

The AD Connector (since v2.207) stores the single LDAP(S) connection UCM uses to query Active Directory for Windows autoenrollment — subject derivation for empty CSRs and per-template AD group ACLs. It is deliberately separate from SSO's own LDAP providers. See [Windows Autoenrollment](Windows-Autoenrollment).

### Get / Update Configuration

**Endpoints**: `GET | PUT /api/v2/ad-connector`

**Permission**: `read:ad_connector` / `write:ad_connector`

The bind password is stored encrypted and is write-only: reads return `"***"` when one is set, never the value.

Since v2.252 a server written with a port or a scheme, the Global Catalog ports 3268 and 3269, or a base DN without `DC=` components is refused with 400. The test with request-supplied settings applies the same server and port checks.

### Test Connection

**Endpoints**: `POST /api/v2/ad-connector/test` (with request-supplied settings) and `POST /api/v2/ad-connector/test-saved` (with the stored configuration)

**Permission**: `write:ad_connector`

---

## Error Codes

| Code | Message | Description |
|------|---------|-------------|
| 200 | OK | Success |
| 201 | Created | Resource created |
| 400 | Bad Request | Invalid parameters |
| 401 | Unauthorized | Missing/invalid session or API key |
| 403 | Forbidden | Permission denied |
| 404 | Not Found | Resource not found |
| 409 | Conflict | Conflict (e.g., serial exists, FK dependency) |
| 422 | Unprocessable Entity | Validation failed |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server error |

**Error Format** — errors are [RFC 7807](https://datatracker.ietf.org/doc/html/rfc7807) problem details, served as `Content-Type: application/problem+json`:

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
| `type` | Problem type URI. `about:blank` means the status code carries the whole meaning (RFC 7807 §4.2) |
| `title` | Short summary — the HTTP status phrase when `type` is `about:blank` |
| `status` | HTTP status code |
| `detail` | Human-readable explanation of *this* occurrence |
| `instance` | Path of the request that failed |
| `details` | Optional structured context (e.g. the offending field), when available |

> **Compatibility:** the historical `error`, `message` and `code` keys are still sent alongside the RFC 7807 members, and `message` always carries the same text as `detail`. Existing integrations keep working unchanged; new clients should read `detail`/`status`.

Authentication (401) and unrouted-path (404, 405) errors use this same shape. A permission refusal (403) and a rate limit (429) answer `application/json` with `error` and `message` only.

**Protocol endpoints are different.** ACME (`/acme/*`) and EST (`/.well-known/est/*`) return their own problem documents defined by their RFCs — ACME uses registered `urn:ietf:params:acme:error:*` type URNs and does not carry the UCM legacy keys.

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
  | jq '.data[] | {cn: .cn, expiry: .valid_to}'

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
module and an API key (`Account → API Keys`, header `X-API-Key`).

This pattern is all most teams need to deploy certificates from UCM to their
targets — no extra collection or Galaxy dependency required.

```yaml
# vars.yml
ucm_url: https://ca.example.com:8443
ucm_api_key: ucm_ak_your_api_key_here   # read:private_keys scope if you need the private key
```

```yaml
# playbook.yml — fetch a certificate (with private key) and write it to disk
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
  `POST` request — never in the query string (the API rejects it for security,
  see the API docs for endpoint `POST /certificates/<id>/export`).
- **Private-key exports require the `read:private_keys` permission**
  on the API key's user (since v2.204, `write:certificates` is no longer
  sufficient). Among the built-in roles only Admin holds it; since 2.243 a
  custom role can grant it. Roles without it must use the approval-gated Key
  Recovery flow.
  Cert/chain-only exports work with `read:certificates`.
- Wrap the `uri` calls in a `delegate_to: localhost` block so the UCM host is
  contacted from the controller, not from every managed node.

---

## Resources

- **OpenAPI Spec**: each instance serves `/api/docs` (Swagger UI) and `/api/docs/apispec.json`, versioned with the release; the specification describes only the WebSocket events route, so this page is the reference for the REST routes
- **Rate Limiting**: standard tier 600 req/min per IP, auth endpoints 30 req/min; private/LAN addresses are exempt by default (all configurable via `RATE_LIMIT_*` environment variables)

---

**More info**: [User Manual](User-Manual) | [Troubleshooting](Troubleshooting)
