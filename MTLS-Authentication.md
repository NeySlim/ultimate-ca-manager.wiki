# mTLS Authentication

**Version:** 3.9

---

## Overview

**Mutual TLS (mTLS)** enables certificate-based authentication in UCM. When a user presents a client certificate during the TLS handshake, UCM can automatically log them in: zero interaction required.

mTLS is **off by default**. Once enabled, it supports three certificate sources:
- **Native mode**: Gunicorn handles mTLS directly
- **Nginx reverse proxy**: Certificate passed via `X-SSL-Client-*` headers
- **Apache reverse proxy**: Certificate passed via `X-SSL-Client-*` headers

### How It Works (High Level)

1. Browser presents client certificate during TLS handshake
2. UCM extracts the certificate and looks it up in the `auth_certificates` table
3. If the certificate is enrolled, valid, and enabled → session created automatically
4. Frontend detects the active session → the console opens on the page that was asked for (the Overview by default)

No login form, no password, no interaction. The sign-in page also offers **Client certificate (mTLS)** among its other ways in, and the lock screen offers the client certificate to unlock a locked session.

---

## Architecture

### Request Flow

```
Browser (TLS handshake with client cert)
  │
  ▼
Gunicorn: MTLSGeventWebSocketWorker
  │  sock.getpeercert(binary_form=True) → DER bytes
  │  environ['peercert'] = DER bytes
  │
  ▼
Flask: mTLS Middleware (before_request)
  │  _extract_certificate() → CertificateParser → cert_info dict
  │  MTLSAuthService.authenticate_certificate(cert_info)
  │  Query auth_certificates by issuer and serial (hex + decimal), fingerprint first
  │  If matched → create Flask session (auth_method='mtls')
  │  Set g.mtls_cert_info, g.user, g.auth_cert
  │
  ▼
Frontend: AuthContext.checkSession()
  │  GET /api/v2/auth/verify → authenticated=true
  │  Open the requested page
  │
  ▼
Console (auto-logged in)
```

### Key Components

| Component | File | Role |
|-----------|------|------|
| Gunicorn Worker | `backend/workers.py` | Extracts DER peer certificate from TLS handshake |
| SSL Context | `backend/gunicorn_config.py` | ctypes hack for OpenSSL 3.x CA name list |
| mTLS Config Loader | `backend/gunicorn_config.py` | Reads DB config at startup, writes CA to disk |
| mTLS Middleware | `backend/middleware/mtls_middleware.py` | Authenticates cert on every request |
| Auth Service | `backend/services/mtls_auth_service.py` | Certificate → user resolution logic |
| Certificate Parser | `backend/services/certificate_parser.py` | Multi-source cert extraction (native/nginx/apache) |
| mTLS API | `backend/api/v2/mtls.py` | Config, enrollment, certificate management |
| User Certificates API | `backend/api/v2/user_certificates.py` | List, export, revoke user certs |
| Auth Methods API | `backend/api/v2/auth_methods.py` | Login page detection + manual mTLS login |
| DB Model | `backend/models/auth_certificate.py` | `auth_certificates` table |

### Gunicorn Worker: Certificate Extraction

`MTLSGeventWebSocketWorker` (in `workers.py`) uses a custom `MTLSWebSocketHandler` that overrides `get_environ()`:

```python
peercert_der = sock.getpeercert(binary_form=True)  # DER-encoded bytes
env['peercert'] = peercert_der
```

The DER bytes are injected into the WSGI environ so Flask middleware can access them via `request.environ['peercert']`.

### OpenSSL ctypes Hack

Python's `ssl.SSLContext.load_verify_locations()` populates the trust store but on **OpenSSL 3.x** it does **not** set the client CA list sent in the TLS `CertificateRequest` message. Without that list, browsers cannot determine which client certificate to offer and will not show the certificate selection dialog.

`gunicorn_config.py` fixes this at startup via ctypes:

```python
import ctypes
libssl = ctypes.CDLL('libssl.so.3')

# Load CA names from file
SSL_load_client_CA_file = libssl.SSL_load_client_CA_file
ca_stack = SSL_load_client_CA_file(ca_path.encode())

# Inject into SSL context
SSL_CTX_set_client_CA_list = libssl.SSL_CTX_set_client_CA_list
ssl_ctx_ptr = ctypes.c_void_p.from_address(id(ctx) + 16).value  # CPython internals
SSL_CTX_set_client_CA_list(ssl_ctx_ptr, ca_stack)
```

If `libssl.so.3` is unavailable, this fails gracefully: mTLS still works but browsers may not auto-prompt for certificates.

### mTLS Config Bootstrap

At Gunicorn startup and at each listener reload (before workers fork), `_load_mtls_config()` reads the stored settings directly from the database:

1. Queries `system_config` for `mtls_enabled`, `mtls_required`, `mtls_trusted_ca_id`
2. Fetches the trusted CA certificate from `certificate_authorities` table
3. Decodes base64, validates PEM format
4. Writes the trusted CA certificate alone, without its ancestors (plus the former CAs of Windows enrollment profiles, trusted for WSTEP renewal only), atomically to `/data/mtls_ca.pem` (temp file + rename, perms `0640`)
5. Sets Gunicorn's `cert_reqs` (1 = OPTIONAL, 2 = REQUIRED) and `ca_certs` path, with partial chain verification so that CA is the only trust anchor

When the settings cannot be read at a start, the listener keeps the mode of the previous start rather than silently turning mTLS off.

### mTLS Middleware

`middleware/mtls_middleware.py` registers a `@app.before_request` handler (`process_client_certificate()`) that runs on **every request**:

1. **Skip conditions:**
   - The protocol and probe paths (ACME, SCEP, EST, OCSP, CRL, XCEP/WSTEP, health), which read client certificates themselves
   - A locked session: a client certificate never reopens it; only its own account unlocks it, from the lock screen (password, client certificate or passkey)
   - A valid session of any method already exists (certificate, password, LDAP, WebAuthn): the client certificate is not checked, and a non-certificate session is never overridden
   - mTLS is disabled globally
   - Static file requests: a path outside `/api/` whose last segment holds a dot (favicon, bundle, font). Browsers fetch them without the session cookie, so they never open a session, and a page load logs in once (v2.252)
2. **Extract certificate** via `_extract_certificate()`:
   - Tries `environ['peercert']` (native Gunicorn) first
   - Falls back to `X-SSL-Client-Verify` (Nginx) or `X-SSL-Client-S-DN` (Apache) headers, read only from trusted proxies
3. **Parse** with `CertificateParser` → serial, fingerprint, subject, expiry
4. **Authenticate** via `MTLSAuthService.authenticate_certificate(cert_info)`
5. **If matched:** Create session (`user_id`, `username`, `role`, `auth_method='mtls'`, `cert_id`, `cert_serial`) and set `g.user`, `g.auth_cert`, `g.auth_method`. Every session a client certificate opens records `auth_method='mtls'`: the automatic sign-in, **Client certificate (mTLS)** on the sign-in page (`POST /api/v2/auth/login/mtls`) and a certificate unlock
6. **If not matched:** Store error in `g.cert_error` (non-blocking: other auth methods still work)

**Expired session (v2.252).** When a session expires, opened by password or by certificate, the parallel calls still carrying its cookie share one new certificate session. The first call opens it; the others, presenting the same certificate within 60 seconds, join it. One `login_success` event is written instead of one per call. The web interface redirects to the login page once for a burst of 401 answers.

### Serial Number Matching

Certificate serial numbers can be stored as either hex or decimal in the database. The `MTLSAuthService` handles both:

```
DB stores decimal:  112234500848847116953245132130949628484470588717
Parser returns hex: 13A8C4E249B6EE28C683F335F6D3E8B6CDBE452D
```

The service performs three lookups:
1. Match serial as-is
2. Convert hex → decimal, try again
3. Convert decimal → hex, try again
4. Fallback: match by SHA-256 fingerprint

### Enrollment rules (since v2.228)

- Only a certificate issued by a CA of this server can be enrolled, so a serial number cannot be squatted; the login refuses a certificate whose fingerprint differs from the enrolled one, and a revoked certificate, whatever the proxy checked
- Non-administrators can enroll, import or assign only certificates of records they created; the list of certificates available for assignment is limited the same way
- The routes joining an enrolment to a certificate (account export, user certificate detail, export, revoke, delete) resolve the certificate that was enrolled (identical bytes, else SHA-1 or SHA-256 fingerprint, else serial and issuer together)
- Exporting another user's certificate with its private key requires `read:private_keys` (since v2.230)
- Removing an enrolled certificate revokes it (`cessationOfOperation`) before deleting it, so it does not stay valid for other services trusting the same CA (since v2.230)
- Client certificate authentication is read on either database backend; before v2.230 a PostgreSQL installation never asked for a client certificate
- An enrolment is identified by its issuer and serial number, at login, enrolment, import, assignment and restore (since v2.251): a certificate of another CA with the same serial, legitimate in X.509, can be enrolled too. Before v2.251 it was refused. Migration 130 makes enrolments unique per issuer and serial, first filling a missing issuer from the stored certificate

### Frontend Auto-Login

`AuthContext` calls `checkSession()` on mount (including on the `/login` page). If the middleware already created a session, `checkSession()` returns `authenticated=true` and the app opens the console: the login form never renders.

The login page also calls `GET /api/v2/auth/methods` to detect certificate presence:

| `mtls_status` | Meaning |
|---------------|---------|
| `auto_logged_in` | Certificate matched, session created: the console opens |
| `present_not_enrolled` | Certificate presented but not enrolled to any user, or enrolled and then revoked |
| `enrolled` | Certificate matched but manual login needed (middleware skipped) |
| `not_present` | No client certificate in request |
| `error` | Exception during certificate extraction |

---

## Configuration

### Behind a reverse proxy

If you terminate TLS on a reverse proxy (Nginx, Traefik, HAProxy, NPM) and forward the client certificate to UCM through `X-SSL-Client-*` (or equivalent) headers, two environment settings work together:

**1. Declare the proxy IP(s)** via `UCM_TRUSTED_PROXIES`:

```bash
# Comma-separated list of proxy IPs, or CIDR networks since v2.224
UCM_TRUSTED_PROXIES=10.0.0.5,192.168.10.7
UCM_TRUSTED_PROXIES=10.42.0.0/16        # ingress controller pod range

# Default (unset): loopback only (127.0.0.1, ::1)
```

Never set `UCM_TRUSTED_PROXIES=*`: it trusts every peer, so any client can send forged `X-SSL-Client-*` headers that UCM then treats as verified by a proxy.

**2. Enable `X-Forwarded-*` handling** so UCM sees the original client IP/protocol behind the proxy:

```bash
# Opt in to Werkzeug ProxyFix (off by default: a spoofable X-Forwarded-For
# would otherwise let any client rotate its apparent IP)
UCM_BEHIND_PROXY=1

# Equivalent, for chains of more than one trusted proxy:
# number of trusted X-Forwarded-* hops (UCM_BEHIND_PROXY=1 ≡ 1 hop)
UCM_TRUSTED_PROXY_HOPS=1
```

Any mTLS login request whose **real TCP peer** is not in the `UCM_TRUSTED_PROXIES` list has its proxy-injected client cert headers **ignored** and is rejected. This prevents an attacker on the LAN from forging an mTLS identity by setting the `X-SSL-Client-*` headers themselves.

> **The trust decision is made on the real TCP peer**: the address that actually opened the connection, preserved even after ProxyFix rewrites `REMOTE_ADDR` from `X-Forwarded-For`. A direct client cannot pass the gate by sending `X-Forwarded-For: 127.0.0.1`.

Direct deployments (UCM terminates TLS itself with `cert_reqs=OPTIONAL` or `REQUIRED`) need no change: the certificate comes from the TLS handshake, not from headers, and both variables can stay unset.

The same gate applies to EST (`/.well-known/est/*`) and SCEP (`/scep/*`) when used with mTLS.

### Via Web UI

Requires `admin:system`.

1. Navigate to **Settings → Security → mTLS Authentication**
2. Turn on **Enable client certificate authentication**
3. **Trusted Certificate Authority**: select a CA managed by UCM. It is the trust anchor of client certificates at login, and the default issuer when a user generates one. Since v2.248 any CA whose certificate is not revoked can be chosen, keyless or offline included; such a CA issues nothing, so its users upload certificates issued elsewhere (**Import** below). It is the only trust anchor of the HTTPS port: a client certificate issued by its parent or by a sibling CA is refused at the TLS handshake, so choose the root to accept its whole hierarchy (v2.252)
4. Optionally turn on **Require client certificate (no password fallback)**. UCM accepts it only while your own account holds a client certificate that the TLS listener would take: enrolled, enabled, not expired, not revoked, and issued by the trusted CA or by a CA under it, with no CA of that chain revoked or expired. Otherwise the save answers `400`, so that you cannot lock yourself out. The check applies to the state the request leaves, whichever field it changes.
5. Save with the page's save bar. UCM reloads the TLS listener to apply the change (the gunicorn master replaces its workers, without stopping the service or the container); in [High Availability](High-Availability) the nodes restart in turn. The API answer carries `listener_reload` (`reloading`, `restarting`, `rolling`, or `failed` with the reason).

A CA named as the mTLS trusted CA cannot be deleted (409).

**Turning mTLS off.** Saving with the option off signs out every session a client certificate opened or unlocked, yours included, and the audit log records `session_revoke`. While mTLS is off, `POST /api/v2/auth/login/mtls` and `POST /api/v2/auth/unlock/certificate` answer `400` "Client certificate authentication is disabled", and no client certificate signs anyone in, the headers of a trusted proxy included.

**Closing sessions when a certificate is withdrawn.** The sessions a client certificate opened (sign-in, automatic sign-in or unlock) end, on every node in High Availability, and the audit log records how many (`session_revoke`), when:
- the certificate is revoked, a hold included (from **My Account**, from **User Certificates**, or as a certificate in UCM), or its enrolment is disabled or removed;
- its issuing CA, or a CA above it, becomes revoked or is put on hold: revoked in UCM or through an approved request, revoked or held by the issuer's uploaded CRL, or brought into a revoked or held chain by an import, an installed renewal, a parent confirmed by hand or a chain repair.

**Former CAs of Windows enrollment profiles.** With mTLS on, the listener also trusts, for WSTEP renewal only, the former issuing CAs that [Windows enrollment profiles](Windows-Autoenrollment#renewal) list. A client certificate let through on such a CA alone serves WSTEP renewal: certificate login, EST and the other routes do not see it. While a former CA is trusted, the same holds for any client certificate whose issuer is not a CA of UCM under the mTLS CA. Behind a reverse proxy that terminates TLS, nothing is set aside: add such a CA to the proxy's trust only for the WSTEP renewal path.

### Verification Modes

| Mode | `cert_reqs` | Behavior |
|------|-------------|----------|
| **Disabled** | 0 (CERT_NONE) | mTLS off: the TLS listener requests no client certificate |
| **Optional** | 1 (CERT_OPTIONAL) | Request cert but allow connections without one. Valid cert = auto-login, no cert = show login page |
| **Required** | 2 (CERT_REQUIRED) | TLS handshake fails without a valid client cert. All users must have enrolled certificates |

> **Warning: Required mode applies to the whole HTTPS listener (8443), not only to logins.** ACME, SCEP, EST, OCSP and API-key clients that connect to 8443 without a client certificate from the trusted CA are refused at the TLS handshake. If you lock yourself out, set the flag back from a shell on the UCM host and restart UCM, for example on SQLite:
> ```bash
> sqlite3 /opt/ucm/data/ucm.db "UPDATE system_config SET value='false' WHERE key='mtls_required';"
> sudo systemctl restart ucm
> ```
> On PostgreSQL, run the same `UPDATE` with `psql`.

### Database Configuration Keys

| Key | Table | Values |
|-----|-------|--------|
| `mtls_enabled` | `system_config` | `true` / `false` |
| `mtls_required` | `system_config` | `true` / `false` |
| `mtls_trusted_ca_id` | `system_config` | CA `refid` from `certificate_authorities` |

---

## Certificate Enrollment

### User Self-Enrollment

1. Navigate to **My Account → Security → Client Certificates (mTLS)** and click **Add Certificate**
2. Choose the **Certificate source**:
   - **Import**: paste or upload a certificate (PEM, or a binary `.cer` / `.crt`)
   - **Assign Existing**: pick a certificate already in UCM that was issued to you
   - **Generate**: issue a new cert from a CA managed by UCM (the trusted CA by default; another CA needs `write:cas`). The dialog shows the certificate and key once, with a PKCS#12 download. Its key takes the CA's strength: RSA under an RSA CA (RSA-2048, or RSA-3072 under a CA of 3072 bits or more), a NIST curve otherwise (P-256, or P-384 under a stronger CA), moved to the closest type the [issuance policies](Approval-Workflows) allow
   - **Enroll presented certificate**: enroll the certificate currently presented in the TLS session. This is an API operation (`POST /api/v2/mtls/enroll`, see [API Endpoints](#api-endpoints)); the page has no button for it
3. Every source asks for your account password again (the authenticator code for an account without a password). **Generate** needs `write:user_certificates`: without it the dialog offers only **Import** and **Assign Existing**, which accept only a certificate UCM recorded for your account, so from the page, a Viewer is enrolled by an administrator (see [Admin Enrollment](#admin-enrollment))
4. Certificate is stored in the `auth_certificates` table. A certificate past its end shows **Expired**, in red, whatever its switch

### Admin Enrollment

1. Navigate to **Users**, open the user in the inspector, section **mTLS Certificates**
2. Same options: generate, import, or assign an existing certificate. A generated certificate carries the user's name as CN
3. Admin can manage certificates for any user

Deleting a user, alone or in bulk, revokes (`cessationOfOperation`) and deletes the certificates they enrolled; one that cannot be revoked does not block the deletion and is named in the answer and the audit log.

### What Gets Stored

The `auth_certificates` table stores:

| Column | Description |
|--------|-------------|
| `user_id` | FK to `users` table |
| `cert_serial` | Certificate serial number (indexed; unique together with `cert_issuer` since v2.251, alone before) |
| `cert_fingerprint` | SHA-256 fingerprint (indexed) |
| `cert_subject` | Full subject DN (e.g., `CN=user@mtls,O=UCM`) |
| `cert_issuer` | Issuer DN |
| `cert_pem` | Full PEM certificate (for re-download) |
| `name` | User-friendly display name |
| `enabled` | Boolean: `false` disables the enrollment |
| `valid_from` | Not-before date |
| `valid_until` | Not-after date |
| `last_used_at` | Updated on each successful authentication |

---

## API Endpoints

### mTLS Configuration

| Method | Endpoint | Permission | Description |
|--------|----------|------------|-------------|
| `GET` | `/api/v2/mtls/settings` | `read:settings` | Get mTLS configuration |
| `PUT` | `/api/v2/mtls/settings` | `admin:system` | Update mTLS settings (reloads the TLS listener, `listener_reload` in the answer) |

### User Certificate Management (self-service)

| Method | Endpoint | Permission | Description |
|--------|----------|------------|-------------|
| `GET` | `/api/v2/mtls/certificates` | interactive session | List own enrolled mTLS certificates |
| `POST` | `/api/v2/mtls/certificates` | `write:user_certificates`, interactive session (another CA than the trusted one also needs `write:cas`) | Generate new mTLS certificate + auto-enroll. Body `password` (or `code` for an account without password) |
| `DELETE` | `/api/v2/mtls/certificates/<id>` | interactive session | Revoke and delete enrolled certificate |
| `GET` | `/api/v2/mtls/certificates/<id>/download` | interactive session | Export as PEM or PKCS#12 |
| `POST` | `/api/v2/mtls/enroll` | interactive session | Enroll the certificate currently in the TLS session. Since v2.252 it answers 400 when the issuer is missing (no `X-SSL-Client-I-DN` or `X-SSL-Client-Cert`) or cannot be read, with a distinct message for each. Body `password` (or `code` for an account without password) |
| `POST` | `/api/v2/mtls/enroll-import` | interactive session | Import a PEM certificate + enroll. Body `password` (or `code` for an account without password) |
| `GET` | `/api/v2/mtls/available-certificates` | interactive session | List unassigned certificates available for enrollment |
| `POST` | `/api/v2/mtls/assign` | interactive session | Assign an existing certificate to user. Body `password` (or `code` for an account without password) |

### User Certificate Listing & Export

| Method | Endpoint | Permission | Description |
|--------|----------|------------|-------------|
| `GET` | `/api/v2/user-certificates` | `read:user_certificates` | List certs (pagination, search, `status` filter, `sort_by` / `sort_order`) |
| `GET` | `/api/v2/user-certificates/stats` | `read:user_certificates` | Certificate statistics |
| `GET` | `/api/v2/user-certificates/<id>` | `read:user_certificates` | Get single cert detail |
| `GET`/`POST` | `/api/v2/user-certificates/<id>/export` | `read:user_certificates` | Export PEM, DER, P7B, PKCS#12 or the key alone (not for auditors). A private key needs a POST with a JSON body; an unknown option answers 400 |
| `POST` | `/api/v2/user-certificates/<id>/revoke` | `write:user_certificates` | Revoke certificate |
| `DELETE` | `/api/v2/user-certificates/<id>` | `delete:user_certificates` | Revoke and delete certificate (refused if it cannot be revoked) |

### Admin Certificate Management

| Method | Endpoint | Permission | Description |
|--------|----------|------------|-------------|
| `GET` | `/api/v2/users/<id>/mtls/certificates` | `admin:users` | List user's mTLS certificates |
| `POST` | `/api/v2/users/<id>/mtls/certificates` | `admin:users` | Generate or import cert for user |
| `DELETE` | `/api/v2/users/<id>/mtls/certificates/<cert_id>` | `admin:users` | Delete user's mTLS certificate |

### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET/POST` | `/api/v2/auth/methods` | Returns `mtls_status` field for login page detection |
| `POST` | `/api/v2/auth/login/mtls` | Explicit mTLS login (legacy: auto-login preferred) |

---

## curl Testing Examples

### Check mTLS Configuration

```bash
# Get current mTLS settings (needs read:settings)
curl -s -H "X-API-Key: $UCM_API_KEY" \
  https://ucm.example.com:8443/api/v2/mtls/settings
```

The examples below use an API key where the route accepts one. Listing your enrolled certificates, listing the available certificates, enroll, import, download, assign and delete need an interactive session: an API key gets 403 "This operation requires an interactive session". With a session cookie, every POST, PUT and DELETE must also send `X-CSRF-Token` (the `csrf_token` returned at login).

### Test Certificate Presentation

```bash
# Present client cert and check auth methods response
curl -sk --cert client.pem --key client.key \
  https://ucm.example.com:8443/api/v2/auth/methods | jq '.data.mtls_status'

# Expected responses:
# "auto_logged_in"       : cert matched, session created
# "present_not_enrolled" : cert valid but not in auth_certificates
# "not_present"          : TLS handshake didn't include a client cert
```

### Auto-Login via mTLS

```bash
# Present cert + follow session cookie: should auto-login
curl -sk --cert client.pem --key client.key \
  -c cookies.txt \
  https://ucm.example.com:8443/api/v2/auth/verify

# Use the session for subsequent requests
curl -sk -b cookies.txt \
  https://ucm.example.com:8443/api/v2/certificates
```

### Explicit mTLS Login (Legacy)

```bash
# Manual login endpoint: cert must be presented in TLS handshake
curl -sk --cert client.pem --key client.key \
  -X POST \
  https://ucm.example.com:8443/api/v2/auth/login/mtls | jq .
```

### Enroll a Certificate

```bash
# Import a PEM certificate for the current user (session cookie and CSRF token)
curl -s -b cookies.txt -H "X-CSRF-Token: $CSRF" \
  -X POST -H "Content-Type: application/json" \
  -d '{
    "pem": "-----BEGIN CERTIFICATE-----\nMIID...base64...\n-----END CERTIFICATE-----",
    "name": "My Workstation Cert",
    "password": "<your account password>"
  }' \
  https://ucm.example.com:8443/api/v2/mtls/enroll-import
```

### List Enrolled Certificates

```bash
# Interactive session only: an API key gets 403
curl -s -b cookies.txt \
  https://ucm.example.com:8443/api/v2/mtls/certificates | jq '.data'
```

### Export Certificate as PKCS#12

```bash
# PKCS#12 export requires POST with a JSON body (8+ character password);
# a password in the query string is refused; session cookie and CSRF token
curl -s -b cookies.txt -H "X-CSRF-Token: $CSRF" \
  -X POST -H "Content-Type: application/json" \
  -d '{"format": "pkcs12", "password": "MySecurePass123"}' \
  https://ucm.example.com:8443/api/v2/mtls/certificates/5/download \
  -o client.p12
```

### Admin: Manage Another User's Certificates

```bash
# List user ID 3's mTLS certificates (needs admin:users)
curl -s -H "X-API-Key: $UCM_API_KEY" \
  https://ucm.example.com:8443/api/v2/users/3/mtls/certificates

# Generate a new mTLS certificate for user ID 3
curl -s -H "X-API-Key: $UCM_API_KEY" \
  -X POST -H "Content-Type: application/json" \
  -d '{"mode": "generate"}' \
  https://ucm.example.com:8443/api/v2/users/3/mtls/certificates
```

---

## Client Certificate Installation

### Obtaining a Client Certificate

1. **From UCM**: generate via My Account → Security → Client Certificates (mTLS), or have an admin generate one via the Users page
2. **External CA**: Issue a cert with **Extended Key Usage: Client Authentication** (`1.3.6.1.5.5.7.3.2`), then import the PEM into UCM

### Browser Installation

**Chrome / Edge:**
1. Settings → Privacy and Security → Security → Manage Certificates
2. Import → Select `.p12` file → Enter password
3. Place in **Personal** store (not Trusted Root)

**Firefox:**
1. Settings → Privacy & Security → View Certificates
2. Your Certificates tab → Import → Select `.p12` file

**Safari (macOS):**
1. Double-click `.p12` file → Keychain Access opens
2. Enter password → Certificate added to login keychain

### Linux / curl

```bash
# Extract cert and key from PKCS#12
openssl pkcs12 -in client.p12 -clcerts -nokeys -out client.pem
openssl pkcs12 -in client.p12 -nocerts -nodes -out client.key

# Test connection
curl -sk --cert client.pem --key client.key \
  https://ucm.example.com:8443/api/v2/auth/methods
```

---

## Reverse Proxy Configuration

UCM auto-detects the certificate source. When behind a reverse proxy, the proxy must forward certificate details via headers.

> Also set `UCM_TRUSTED_PROXIES` to the proxy IP and `UCM_BEHIND_PROXY=1` (or `UCM_TRUSTED_PROXY_HOPS`) as described in [Behind a reverse proxy](#behind-a-reverse-proxy).

### Nginx

```nginx
server {
    listen 443 ssl;
    server_name ucm.example.com;

    ssl_certificate     /path/to/server.crt;
    ssl_certificate_key /path/to/server.key;

    # Client certificate verification
    ssl_client_certificate /path/to/trusted-ca.pem;
    ssl_verify_client optional;  # or 'on' for required
    ssl_verify_depth 2;

    location / {
        proxy_pass https://localhost:8443;

        # Forward client cert info to UCM
        proxy_set_header X-SSL-Client-Cert      $ssl_client_escaped_cert;
        proxy_set_header X-SSL-Client-Verify     $ssl_client_verify;
        proxy_set_header X-SSL-Client-S-DN       $ssl_client_s_dn;
        proxy_set_header X-SSL-Client-I-DN       $ssl_client_i_dn;
        proxy_set_header X-SSL-Client-Serial     $ssl_client_serial;
        proxy_set_header X-SSL-Client-Fingerprint $ssl_client_fingerprint;
    }
}
```

### Apache

```apache
<VirtualHost *:443>
    SSLEngine on
    SSLCACertificateFile /path/to/trusted-ca.pem
    SSLVerifyClient optional
    SSLVerifyDepth 2

    RequestHeader set X-SSL-Client-Verify   "%{SSL_CLIENT_VERIFY}s"
    RequestHeader set X-SSL-Client-S-DN     "%{SSL_CLIENT_S_DN}s"
    RequestHeader set X-SSL-Client-I-DN     "%{SSL_CLIENT_I_DN}s"
    RequestHeader set X-SSL-Client-M-Serial "%{SSL_CLIENT_M_SERIAL}s"

    ProxyPass / https://localhost:8443/
</VirtualHost>
```

**Issuer header (since v2.251).** When the proxy forwards the serial and DNs without `X-SSL-Client-Cert`, also send `X-SSL-Client-I-DN`: two enrolled certificates of different CAs may share a serial, and UCM tells them apart by issuer. With `X-SSL-Client-Cert`, the issuer is read from the certificate. Since v2.252 a serial presented without `X-SSL-Client-I-DN` or `X-SSL-Client-Cert` opens no enrolment that recorded an issuer (as text or through its stored PEM), even when only one bears that serial: only an exact SHA-256 fingerprint match does (nginx `$ssl_client_fingerprint` is SHA-1). UCM logs a warning and the certificate login fails.

**Issuer formats (since v2.252).** `X-SSL-Client-I-DN` is read in RFC 4514, RFC 1779 (quoted values, spaces around separators), OpenSSL one-line and legacy `/C=../O=..` forms (nginx `$ssl_client_i_dn_legacy`, Apache `LegacyDNStringFormat`), including the `\+` and `\/` escapes of OpenSSL 3.

**Certificate header encodings.** `X-SSL-Client-Cert` is read as raw PEM, URL-encoded PEM (nginx `$ssl_client_escaped_cert`) or PEM folded on spaces (Apache `%{SSL_CLIENT_CERT}s`), still only from trusted proxies.

> **Note:** Behind a reverse proxy, keep **Enable client certificate authentication** on in UCM. The proxy performs the TLS verification; UCM trusts the headers only from addresses listed in `UCM_TRUSTED_PROXIES`.

---

## Troubleshooting

### Browser Doesn't Show Certificate Dialog

**Cause:** The server isn't sending CA names in the TLS `CertificateRequest` message, so the browser can't determine which certificate to offer.

**Check:**
```bash
# Verify the ctypes hack is active: look for this in startup logs:
journalctl -u ucm --no-pager | grep "mTLS:"
# Should see: "mTLS: client CA names will be sent in CertificateRequest"
# If not: "mTLS: could not set client CA list (non-fatal): ..."
```

**Fix:**
- Ensure `libssl.so.3` is installed (standard on modern distros)
- Verify the trusted CA is configured in Settings → Security → mTLS
- Save the mTLS settings again: the TLS listener reloads and reads the trusted CA

### Certificate Presented but Login Fails

**Cause:** Serial number format mismatch between what's stored in `auth_certificates` and what the certificate parser extracts.

**Debug:**
```bash
# Check the service log for mTLS messages
journalctl -u ucm -n 200 | grep -i "mtls"   # Docker: docker logs <container> 2>&1 | grep -i mtls

# Extract your cert's serial in hex
openssl x509 -in client.pem -noout -serial
# Output: serial=13A8C4E249B6EE28C683F335F6D3E8B6CDBE452D

# Check what's stored in the database
sqlite3 /opt/ucm/data/ucm.db \
  "SELECT cert_serial, cert_fingerprint FROM auth_certificates WHERE user_id = 1;"
# May show decimal: 112234500848847116953245132130949628484470588717
```

The middleware tries hex, decimal, and fingerprint fallback automatically. If it still fails, the certificate may not be enrolled: check `auth_certificates`.

### Certificate Enrolled but Shows "present_not_enrolled"

**Check:**
```bash
# Verify the cert serial matches what's enrolled
openssl x509 -in client.pem -noout -serial -fingerprint -sha256

# Compare with database
sqlite3 /opt/ucm/data/ucm.db \
  "SELECT id, cert_serial, cert_fingerprint, enabled FROM auth_certificates;"
```

**Common causes:**
- Certificate was revoked (`enabled = 0`)
- Certificate expired (`valid_until` in the past)
- Serial stored in different format: try re-enrolling

### mTLS Enabled but Not Working After Restart

**Check startup logs:**
```bash
journalctl -u ucm --no-pager -n 30 | grep "mTLS:"
```

**Expected messages:**
```
mTLS: OPTIONAL, trusted CA: My Root CA
mTLS: client CA names will be sent in CertificateRequest
```

**If missing:**
- Verify `mtls_enabled = true` in `system_config`
- Verify `mtls_trusted_ca_id` points to a valid CA with a certificate
- Check that the CA certificate is valid PEM format

### "Certificate not enrolled" in Logs

The user's certificate was presented and parsed successfully, but no matching record exists in `auth_certificates`. The user needs to enroll their certificate first:
- Self-service: My Account → Security → Client Certificates (mTLS) → Add Certificate → Import
- Admin: Users → [user] → mTLS Certificates → Import/Generate

### Testing with openssl s_client

```bash
# Verify server requests client certificates
openssl s_client -connect ucm.example.com:8443 \
  -cert client.pem -key client.key \
  -CAfile ca.pem 2>&1 | grep -A5 "Acceptable client certificate CA names"
```

If "Acceptable client certificate CA names" is empty, the ctypes CA list fix isn't working.

---

## Security Considerations

- **Audit logging**: All mTLS operations (enroll, revoke, delete, login) are logged via `AuditService`
- **Atomic CA file writes**: CA certificate written via temp file + rename with `0640` permissions
- **Session isolation**: mTLS middleware won't override existing password/LDAP/WebAuthn sessions, nor reopen a locked one
- **Failed attempts**: a certificate login does not reset the password's failed attempt count, which belongs to the password and the LDAP bind alone
- **Disabling an enrollment** sets `enabled=false`; removing it revokes the certificate (`cessationOfOperation`) and deletes it
- **PKCS#12 export**: Requires minimum 8-character password
- **Access control**: Regular users see only their own certificates; admin/operator see all; auditors cannot export

---

## Related Documentation

- [Certificate Operations](Certificate-Operations): Create and manage certificates
- [CA Management](CA-Management): Manage Certificate Authorities
- [User Management](User-Management): Manage users and authentication
- [Authentication](Security): All authentication methods
- [Security Settings](Security): System security configuration

---

**Need Help?** Check the service journal (the gunicorn output: `journalctl -u ucm`, or `docker logs` for a container) for `mTLS:` prefix messages, or see [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
