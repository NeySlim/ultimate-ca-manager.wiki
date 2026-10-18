# Security

Ultimate Certificate Manager implements comprehensive security features to protect your Certificate Authority infrastructure.

UCM supports **8 authentication methods**: Password, mTLS auto-login, WebAuthn/FIDO2, TOTP 2FA, LDAP, OAuth2/OIDC, SAML, and API Keys. All authentication is **session-based** — UCM does not use JWT tokens.

## Authentication Methods

### Password Authentication

**Requirements:**
- Minimum 8 characters
- All passwords hashed with **PBKDF2-HMAC-SHA256** (600,000 iterations, since v2.240; scrypt before). Passwords, 2FA backup codes and the EST, WSTEP and XCEP secrets use the same scheme, which a FIPS-mode host accepts. Outside FIPS mode, existing scrypt hashes keep working and are replaced at the next login; on a FIPS host they cannot be verified and must be reset
- Session management with secure cookies

**Best Practices:**
```python
# Strong password requirements (recommended)
- Minimum 12+ characters
- Mix of uppercase, lowercase, numbers, symbols
- No dictionary words
- Unique per user
```

### WebAuthn/FIDO2 (Passwordless)

**Supported Authenticators:**
- YubiKey (all models)
- Touch ID (macOS/iOS)
- Windows Hello
- Google Titan
- Any FIDO2-certified device

**Setup:**
1. Navigate to User Settings → Security
2. Click "Register Security Key"
3. Follow browser prompts
4. Name your key for identification

**Features:**
- Phishing-resistant authentication
- Hardware-backed credentials
- Biometric support
- Multiple keys per user

See: [WebAuthn Support](WebAuthn-Support.md)

### mTLS Client Certificates

mTLS auto-login happens at the TLS handshake level — no passwords transmitted. See [mTLS Authentication](MTLS-Authentication).

**Configuration:**
- Native Gunicorn mTLS support
- Reverse proxy delegation (nginx/Apache)
- Automatic user mapping via certificate CN/SAN

**Setup (Native):**
```bash
# Generate a client certificate from the UI (Account → Security → mTLS Certificates)
# or via the API: POST /api/v2/mtls/certificates

# Configure Gunicorn
GUNICORN_CERTFILE=/path/to/server.crt
GUNICORN_KEYFILE=/path/to/server.key
GUNICORN_CA_CERTS=/path/to/ca.crt
GUNICORN_VERIFY_MODE=CERT_REQUIRED
```

**Setup (Nginx Proxy):**
```nginx
server {
    ssl_client_certificate /path/to/ca.crt;
    ssl_verify_client on;
    
    location / {
        proxy_set_header X-Client-Cert $ssl_client_cert;
        proxy_pass http://ucm-backend;
    }
}
```

See: [mTLS Authentication](MTLS-Authentication.md)

### TOTP Two-Factor Authentication

**Features:**
- Time-based one-time passwords (RFC 6238)
- Compatible with Google Authenticator, Authy, 1Password, etc.
- Enforced as second factor after primary authentication
- Recovery codes for emergency access

**Setup:**
1. Navigate to User Settings → Security
2. Click "Enable 2FA"
3. Scan QR code with authenticator app
4. Enter verification code to confirm

### LDAP Authentication

**Features:**
- Bind-based authentication against external LDAP/AD directories
- Automatic user provisioning on first login
- Group-to-role mapping
- TLS/STARTTLS support
- **Password encryption at rest**: LDAP bind passwords are encrypted using the master key before storage — never stored in plaintext
- **Audit logging**: All LDAP authentication attempts (success and failure) are recorded in the audit log

### OAuth2/OIDC Authentication

**Features:**
- Authorization Code flow with PKCE
- Compatible with Keycloak, Azure AD, Google, Okta, etc.
- Automatic user provisioning and role mapping
- Configurable scopes and claims
- **Audit logging**: All OAuth2 authentication events (success and failure) are recorded in the audit log

### SAML Authentication

**Features:**
- SP-initiated SSO
- Compatible with ADFS, Okta, OneLogin, Shibboleth, etc.
- Attribute-to-role mapping
- Signed assertions and encrypted responses
- **Audit logging**: All SAML authentication events (success and failure) are recorded in the audit log

### API Keys

**Features:**
- Secure random generation with `ucm_ak_` prefix
- Scoped to specific permissions
- Configurable expiration
- Sent via `X-API-Key` header

```bash
# Authenticate with API key
curl -H "X-API-Key: ucm_ak_abc123..." \
  https://ca.example.com/api/v2/certificates
```

## Authorization & Access Control

### Role-Based Access Control (RBAC)

UCM uses a permission-based RBAC model. Permissions follow the format **`action:resource`** where action is one of `read`, `write`, `delete`, or `admin`.

**System Roles (built-in):**
- **Admin**: Full system access (`['*']` — all permissions)
- **Operator**: Certificate management (PKI read + write, 38 permissions)
- **Auditor**: Read access plus audit log viewing
- **Viewer**: Read-only access (7 permissions)

**Custom Roles:**
Administrators can create custom roles with any combination of permissions from Administration → Access Control.

**Permission Matrix:**

| Action | Admin | Operator | Auditor | Viewer |
|--------|-------|----------|---------|--------|
| Create certificates | ✅ | ✅ | ❌ | ❌ |
| Revoke certificates | ✅ | ✅ | ❌ | ❌ |
| View certificates | ✅ | ✅ | ✅ | ✅ |
| Export certificate private keys (`read:private_keys`, since v2.204) | ✅ | ❌ (use [Key Recovery](Key-Recovery)) | ❌ | ❌ |
| View audit logs | ✅ | ✅ | ✅ | ❌ |
| Manage users | ✅ | ❌ | ❌ | ❌ |
| System config | ✅ | ❌ | ❌ | ❌ |
| Security-sensitive settings (`admin:settings`, since v2.207) | ✅ | ❌ | ❌ | ❌ |
| Export CA keys | ✅ | ❌ | ❌ | ❌ |

**Permission Examples:**
```
read:certificates    — view certificates, CAs, CRLs
write:certificates   — create/edit certificates
delete:certificates  — delete/revoke certificates
read:private_keys    — export certificate private keys directly (admin-only, since v2.204)
admin:settings       — modify system configuration
```

**Notes:**
- **Direct private-key export is admin-only (since v2.204).** Exporting a certificate's private key (`include_key`, or the `pkcs12`/`pfx`/`key`/`jks` formats) requires the `read:private_keys` scope, which only the admin wildcard — or an explicitly admin-scoped API key — carries. Roles without it (including the built-in operator) must go through the approval-gated [Key Recovery](Key-Recovery) flow; that is what makes the four-eyes separation effective.
- **Security-sensitive settings require `admin:settings` (since v2.207).** Session timeout/lifetime, login-attempt lockout, HSTS, public/base-URL, password-policy and related keys can no longer be changed with `write:settings` alone. The Settings UI locks those fields for operators instead of failing the whole card save.
- Since v2.201, [user groups](User-Groups) can also grant permissions: a user's effective permissions are their role's unioned with those of their groups (never `admin:*` or `*` — groups cannot grant administrator).

### API Authentication

**Session Cookie-Based:**
```bash
# Login (get session cookie + CSRF token)
curl -c cookies.txt -X POST https://ca.example.com/api/v2/auth/login/password \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"secret"}'

# Response includes: user, role, permissions, csrf_token

# Use cookie + CSRF token for state-changing requests
curl -b cookies.txt \
  -H "X-CSRF-Token: <csrf_token_from_login>" \
  -X POST https://ca.example.com/api/v2/certificates \
  -d '...'

# Read-only requests need only the session cookie
curl -b cookies.txt \
  https://ca.example.com/api/v2/certificates
```

**Session Security:**
- Sessions stored **server-side** (filesystem or Redis) — not in cookies
- Configurable session duration (default 24h)
- Secure cookie flags (HttpOnly, SameSite=Lax, Secure)
- CSRF protection via `csrf_token` returned in all auth responses
- Automatic session invalidation on logout

**Brute-Force Protection:**
- Configurable failed-attempt threshold with account lockout (applies to all clients regardless of source IP)
- Rate limiting with configurable limits per endpoint. **Important:** by default (`RATE_LIMIT_TRUST_LAN=1`, since v2.155), requests from private (RFC1918), loopback, and link-local addresses **bypass rate limiting entirely**. On a LAN-only deployment, rate limiting therefore does not protect against local brute-force attempts — set `RATE_LIMIT_TRUST_LAN=0` to enforce limits for LAN clients. Account lockout remains active in all cases.
- Generic error messages to prevent username enumeration
- All login attempts (success/failure) recorded in audit log
- **TOTP 2FA brute-force protection**: Maximum 5 verification attempts, then 15-minute lockout
- **WebAuthn brute-force protection**: Maximum 5 authentication attempts, then 15-minute lockout
- **User enumeration prevention**: All credential lookup failures return identical generic error messages regardless of whether the user exists

## Cryptographic Security

### Private Key Protection

**Storage Security:**
- Encryption at rest using Fernet (AES-128-CBC + HMAC-SHA256)
- Managed from Settings → Security in the web UI
- Master key stored at `/etc/ucm/master.key`
- Restricted file permissions (600, owned by ucm user)

**Master Key Management:**
```bash
# Location
/etc/ucm/master.key

# Permissions (set automatically)
chmod 600 /etc/ucm/master.key
chown ucm:ucm /etc/ucm/master.key
```

**Docker Note:** The `/etc/ucm/` directory is created automatically by the Docker entrypoint with correct ownership (UID 1000). If you override the entrypoint or use a custom image, ensure the directory exists and is writable by the UCM process. The error message provides Docker-specific hints if permissions are wrong.

**Enable/Disable from UI:**
1. Navigate to Settings → Security → Private Key Encryption
2. Click "Enable Encryption" — generates a master key and encrypts all private keys
3. Back up `/etc/ucm/master.key` immediately
4. If the key file is lost, UCM enters safe mode until it is restored

While encryption is enabled, the section shows how many keys are still stored unencrypted and offers **Encrypt remaining keys** (since v2.234), which also covers the secrets under the master key: SSH CA keys, deploy target keys, ACME account and EAB keys, SCEP challenges and LDAP bind passwords. Disabling encryption decrypts every one of them first and changes nothing if one fails. It is refused, and not offered, when the key comes from the `KEY_ENCRYPTION_KEY` environment variable.

**Key files on disk:**

When private-key encryption is disabled, UCM mirrors managed private keys as plaintext files under `data/private/` for backward compatibility. Enabling encryption removes those mirrors immediately, and every startup with encryption enabled purges any that reappear. Public certificate files under `data/certs/` are not affected. Disabling encryption recreates the plaintext mirrors.

Consumers must not read `data/private/` when encryption is enabled. Use [Deploy Hooks](Deploy-Hooks) to place certificate and key files at their consumer paths; a service on the UCM host can use the same-host SFTP target at `127.0.0.1`. Private-key export through the API remains permission-gated by `read:private_keys`.

**Safe Mode:**
If encrypted keys are found but the master key file is missing, UCM enters safe mode:
- All API routes return 503 (except health and auth)
- A full-screen overlay explains the situation
- Restore the key file and restart UCM to recover

**Requiring Encryption at Boot (since v2.204):**

By default UCM stays permissive for backward compatibility: without a configured database encryption key, integration secrets are protected only by a key derived from the machine id (world-readable, routinely captured in backups and VM images), and without private-key encryption enabled, CA and certificate keys are stored unencrypted. Both conditions are logged loudly at startup, and two **opt-in** environment variables turn them into hard failures:

```bash
# Refuse to start unless UCM_DB_ENCRYPTION_KEY is set
# (protects integration secrets: DNS/LDAP/SMTP/SSO credentials, webhook secrets, EAB keys…)
UCM_REQUIRE_DB_ENCRYPTION_KEY=1

# Refuse to start unless private-key encryption is configured
# (master.key file or KEY_ENCRYPTION_KEY — protects CA and certificate private keys)
UCM_REQUIRE_KEY_ENCRYPTION=1
```

Behaviour when a require flag is set:
- UCM **refuses at startup** (not on first secret use) when the corresponding key is missing
- An **invalid key is fatal** — it never falls back silently to plaintext storage
- The Settings "disable encryption" path is refused up front while `UCM_REQUIRE_KEY_ENCRYPTION` is set
- Both flags accept the usual truthy spellings: `1`, `true`, `yes`, `on`

Startup behaviour is unchanged for deployments that do not set the flags, and existing data stays readable. Enable private-key encryption under **Settings → Security**, then set the flags to lock the posture in.

### Key Generation

**RSA Keys:**
- Minimum 2048 bits (default 4096)
- Secure random number generation
- OpenSSL-based

**ECDSA Keys:**
- P-256, P-384, P-521 curves
- Preferred for performance
- Recommended: P-384

**Generation Example:**
```python
# Strong RSA key
openssl genrsa -out ca.key 4096

# ECDSA key (faster, smaller)
openssl ecparam -name secp384r1 -genkey -out ca.key
```

### Key Strength Floor (since v2.204)

A minimum key strength of **RSA ≥ 2048 bits / NIST P-256, P-384 or P-521 for EC** (Ed25519/Ed448 accepted) is enforced on **every issuance path** — UI/API issuance, the admin Sign-CSR endpoint, ACME finalize, EST, SCEP, WSTEP and renewals. The check lives in the signing service itself, so no path can bypass it. Before v2.204 only SCEP and EST applied the floor; a weak CSR (e.g. RSA-1024) could still be signed through Sign-CSR or ACME.

There is **no opt-out**: a weak-key CSR fails with an explicit error on every path — re-key the requesting system. Legacy and exotic curves are refused as well, since a key the CA cannot assess should never receive a signature.

### CSR-Supplied EKUs Are Capped (since v2.204)

Extended Key Usages carried in an enrollment CSR are honoured only up to the resolved certificate type's profile — a protocol enrollee can no longer mint itself e.g. a code-signing certificate through ACME. `anyExtendedKeyUsage` and Microsoft Smartcard Logon are **never** honoured from a CSR. A CSR whose EKUs are all disallowed still gets the profile's EKU extension (never a certificate with the EKU extension omitted, which would be unrestricted), and renewals preserve the certificate's existing EKUs at par. Operators keep full control through the explicit extra-EKUs option when signing.

### Certificate Validation

**Signature Verification:**
- All certificates validated against CA chain
- CRL/OCSP checking for revocation
- Extension validation (key usage, EKU)

**ACME Security:**
- Challenge validation (HTTP-01, DNS-01)
- Account key verification
- Rate limiting per account

## SSO Security

All SSO authentication methods (LDAP, OAuth2/OIDC, SAML) share common security hardening:

- **Comprehensive audit logging**: Every authentication attempt (success and failure) across all SSO providers is recorded in the audit log with provider type, username, and IP address
- **LDAP password encryption at rest**: LDAP bind credentials are encrypted with the master key (Fernet: AES-128-CBC + HMAC-SHA256) — never stored as plaintext in the database
- **Rate limiting on SSO endpoints**: Callback and login endpoints for OAuth2 and SAML are rate-limited to prevent abuse and denial-of-service attacks (note: private/loopback/link-local source IPs bypass rate limiting by default — see Brute-Force Protection above)
- **Generic error messages**: All SSO authentication failures return identical generic messages to prevent information leakage about provider configuration

## Network Security

### Network Scanning Security

UCM's certificate discovery scanner includes multiple layers of protection against SSRF and network abuse:

**SSRF Protection:**
Scan targets are validated against a comprehensive blocklist of dangerous IP ranges:
- Loopback: `127.0.0.0/8`, `::1`
- Link-local: `169.254.0.0/16`, `fe80::/10`
- Multicast: `224.0.0.0/4`, `ff00::/8`
- Reserved: `240.0.0.0/4`
- Private ranges when configured (optional)

**DNS Rebinding Protection:**
- Resolved IP addresses undergo PTR (reverse DNS) lookup
- The PTR hostname is forward-resolved back to verify the IP matches the original resolution
- Prevents attackers from using DNS rebinding to redirect scans to internal hosts

**Target Validation:**
- Hostnames and IPs validated via strict regex allowing only safe characters (`a-z`, `0-9`, `.`, `-`, `:`)
- Port numbers validated to the range 1–65535
- Malformed or suspicious targets are rejected before any network connection is attempted

**Field Length Limits:**
- Profile name: maximum 200 characters
- Profile description: maximum 1000 characters
- Prevents resource exhaustion from oversized input

### HTTPS Configuration

**HSTS (Strict-Transport-Security) — configurable since v2.183:**

By default UCM sends `Strict-Transport-Security: max-age=31536000; includeSubDomains` on every HTTPS response. Instances serving self-signed certificates during initial setup can opt out or tune the policy:

- **Settings → Security**: enable/disable HSTS, toggle `includeSubDomains`, adjust `max-age`
- **Environment overrides** (take precedence over the database; the UI toggle is then locked):

```bash
# /etc/ucm/ucm.env
UCM_HSTS_ENABLED=0            # disable HSTS entirely
UCM_HSTS_INCLUDE_SUBDOMAINS=0 # drop the includeSubDomains directive
UCM_HSTS_MAX_AGE=86400        # shorten max-age (seconds)
```

**Cipher Suites:**
```nginx
# Recommended (nginx)
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
ssl_prefer_server_ciphers on;
```

### Firewall Rules

**Required Ports:**
```bash
# Web interface
ufw allow 443/tcp

# HTTP protocol endpoints (OCSP/CRL/ACME HTTP listener, if enabled — default port 8080)
ufw allow 8080/tcp

# ACME/SCEP (via HTTPS)
# No additional ports needed
```

**Recommended Restrictions:**
```bash
# Limit to specific networks
ufw allow from 10.0.0.0/8 to any port 443 proto tcp
ufw allow from 192.168.0.0/16 to any port 443 proto tcp
```

## Session Security

### Session Management

**Configuration:**
```python
SESSION_COOKIE_SECURE = True      # HTTPS only
SESSION_COOKIE_HTTPONLY = True    # No JavaScript access
SESSION_COOKIE_SAMESITE = 'Lax'   # CSRF protection
PERMANENT_SESSION_LIFETIME = timedelta(hours=24)  # 24 hours
```

**Session Features:**
- Automatic timeout after inactivity. When the timeout runs out while the server is unreachable, the tab asks again every 30 seconds and locks locally only after 5 minutes without an answer; **Stay logged in** no longer signs the user out (since v2.237)
- Secure cookie encryption
- CSRF token protection
- Session invalidation on logout

### CSRF Protection

**Automatic Protection:**
- All POST/PUT/DELETE requests protected
- `csrf_token` returned in every auth login response (password, mTLS, WebAuthn, LDAP, OAuth2, SAML)
- Client sends token as `X-CSRF-Token` header on state-changing requests

## Data Security

### Database Encryption

**Sensitive Data:**
- Private keys: encrypted with Fernet (AES-128-CBC + HMAC-SHA256)
- Passwords: **PBKDF2-HMAC-SHA256** hashed (600,000 iterations)
- API keys: Secure random generation with `ucm_ak_` prefix, hashed for storage

**Encryption at Rest:**
```bash
# Enable full disk encryption (recommended)
cryptsetup luksFormat /dev/sdb
cryptsetup open /dev/sdb ucm-data
mkfs.ext4 /dev/mapper/ucm-data
```

### Backup Security

**Backup Encryption:**

Backups are created and restored from the web UI (Settings → Backup) or via the API. An archive carries every private key and secret of the installation, so listing, downloading, creating and restoring archives require `admin:system` (since v2.230), and the whole archive header is authenticated. See [Backup & Restore](Backup-Restore.md) for the full procedure and encryption options.

**Backup Storage:**
- Store offsite in secure location
- Encrypt backups at rest
- Restrict access to backup files
- Test restoration regularly

See: [Backup & Restore](Backup-Restore.md)

## Audit Logging

### Security Events Logged

**Authentication:**
- Successful/failed logins (all 8 auth methods)
- WebAuthn registration/usage
- mTLS certificate authentication
- TOTP 2FA enrollment/verification
- LDAP/OAuth2/SAML authentication events
- API key creation/revocation
- Password changes
- Account lockouts and rate-limit triggers

**Certificate Operations:**
- Certificate issuance
- Certificate revocation
- CRL generation
- OCSP queries

**Administrative:**
- User creation/deletion
- Role changes
- System configuration changes
- Backup/restore operations

### Log Locations

```bash
# Application logs
/var/log/ucm/ucm.log

# System logs
journalctl -u ucm

# Nginx access logs (if using proxy)
/var/log/nginx/access.log
```

### Log Monitoring

```bash
# Monitor authentication failures
grep "Failed login" /var/log/ucm/ucm.log

# Recent certificate operations
grep "Certificate" /var/log/ucm/ucm.log | tail -20

# Administrative actions
grep "Admin" /var/log/ucm/ucm.log
```

### Anomaly Detection

UCM includes built-in anomaly detection in Settings → Security:

- **Credential Stuffing**: 5+ failed login attempts from same IP in 5 minutes
- **Unusual Hours**: Logins between 2-5 AM UTC
- **New Device**: Login from previously unseen User-Agent
- **Bulk Operations**: 50+ operations in 5 minutes

Anomalies are displayed in the Security settings tab and logged to the audit log.

### Audit Log Integrity

Audit logs use a cryptographic hash chain (SHA-256). Each entry's hash includes the previous entry's hash, making tampering detectable.

**Verify integrity** from the Audit Logs page toolbar using the "Verify Integrity" button.

## Security Hardening

### v2.142 hardening summary

A consolidated audit pass landed in v2.142. All changes are operator-transparent except where noted.

| Area | Change | Action required |
|------|--------|-----------------|
| **HSM runtime installer** | `POST /api/v2/hsm/dependencies/install` is opt-in (`UCM_ALLOW_RUNTIME_PIP=1`), returns `403` by default | Set env var **or** install `python3-pkcs11` / `PyKCS11` via OS package manager |
| **Session directory** | Boot refuses to start if perms are not `0o700` | DEB/RPM/Docker handle this; manual installs must `chmod 0700 <session-dir>` |
| **Reverse-proxy mTLS** (mTLS / EST / SCEP) | Proxy-injected `X-SSL-Client-*` headers only honoured from IPs listed in the `UCM_TRUSTED_PROXIES` environment variable (IPs or CIDR networks since v2.224; default: loopback only) | Set `UCM_TRUSTED_PROXIES` if you terminate TLS on a reverse proxy |
| **CSV bulk import** (`/api/v2/users/import`) | Capped at 5 MB / 10 000 rows, returns `413` on overflow | Split larger imports |
| **CRL on-demand** (`/cdp/<ca>.crl`) | Per-CA serialisation lock, returns `503` + `Retry-After: 5` under contention | None — clients honour `Retry-After` |
| **Webhooks** | DNS revalidated at delivery time (closes DNS-rebinding window) | None |
| **2FA backup codes** | Hashed at rest (PBKDF2-HMAC-SHA256), atomic single-use consumption | None: re-generate codes if you want fresh ones |
| **Approval quorum** | Per-request DB lock, recount-in-transaction, idempotent re-submit | None |
| **ACME account keys** | Encrypted at rest with master key | None — migrated transparently |
| **Audit IP** | `client_ip()` honours `X-Forwarded-For` only behind a trusted proxy (`UCM_TRUSTED_PROXIES`) | None — same as mTLS row |
| **SCEP CSR copy** | KU/EKU stripped to whitelist (`digitalSignature`, `keyEncipherment`, `serverAuth`, `clientAuth`) | Use templates/policies for non-default usages |
| **EST endpoints** | Per-request `est_enabled` check returns `503` instead of HTML when disabled | None |
| **Database commits** | All `api/v2/*` go through `safe_commit()` (rollback + log on failure) | None |

See the [v2.141 to v2.142 release notes](Release-Notes-Archive#v2141-v2142) for the full changelog.

### System Hardening

**User Isolation:**
```bash
# Run as dedicated user
sudo useradd -r -s /bin/false ucm
sudo chown -R ucm:ucm /opt/ucm

# Restrict permissions
chmod 700 /opt/ucm/instance
chmod 600 /opt/ucm/data/*.key
```

**SELinux/AppArmor:**
```bash
# Example AppArmor profile
/opt/ucm/bin/gunicorn {
  /opt/ucm/** r,
  /opt/ucm/data/** rw,
  /opt/ucm/logs/** w,
}
```

### Application Hardening

**Rate Limiting:**
```python
# Login brute-force protection (built-in)
MAX_LOGIN_ATTEMPTS = 5          # configurable per auth method
LOCKOUT_DURATION = 900          # 15 minutes (configurable)

# API rate limiting (configurable in Settings → Security)
RATELIMIT_ENABLED = True
RATELIMIT_DEFAULT = "100/hour"  # configurable per endpoint

# LAN bypass (default): private/loopback/link-local IPs are NOT rate-limited
RATE_LIMIT_TRUST_LAN = 1        # set to 0 to enforce limits for LAN clients
```

> ⚠️ **Rate limiting is bypassed by default for all private (RFC1918), loopback, and link-local source addresses** (`RATE_LIMIT_TRUST_LAN`, since v2.155). On LAN-only deployments it does not slow down local brute-force attempts unless you set `RATE_LIMIT_TRUST_LAN=0`. Account lockout (`MAX_LOGIN_ATTEMPTS` / `LOCKOUT_DURATION`) is independent of the source IP and remains active.

**Input Validation:**
- All user input sanitized
- SQL injection prevention (SQLAlchemy ORM)
- XSS protection (Jinja2 autoescaping)
- Path traversal prevention

**API Error Handling:**
- All error responses use generic messages — internal details are never leaked to clients
- Stack traces and detailed error information are logged server-side only (`/var/log/ucm/ucm.log`)
- Database errors, file system errors, and third-party service failures all return safe, generic messages
- Error responses follow a consistent format via centralized `error_response()` helper

**Security Headers:**

Set on every response by an application-level `after_request` hook (no external dependency):
```
Content-Security-Policy (default-src 'self', frame-ancestors 'none', ...)
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
Strict-Transport-Security (configurable — see HSTS above)
```

### Reverse Proxy Trust

When UCM runs behind a reverse proxy, two concerns must be configured separately: honouring `X-Forwarded-*` headers (client IP, protocol), and trusting proxy-injected client-certificate headers (mTLS/EST). UCM must verify that such headers come from a trusted proxy, not from an attacker injecting forged headers.

**Configuration:**
```bash
# Opt in to X-Forwarded-* handling (Werkzeug ProxyFix) — OFF by default,
# because a spoofable X-Forwarded-For would let any client rotate its
# apparent IP (rate-limiter bypass, polluted audit logs)
UCM_BEHIND_PROXY=1

# Equivalent, for chains of several trusted proxies:
# number of trusted X-Forwarded-* hops (UCM_BEHIND_PROXY=1 ≡ 1 hop)
UCM_TRUSTED_PROXY_HOPS=1

# Comma-separated list of trusted proxy IPs (exact match, no CIDR) —
# only these peers may inject SSL_CLIENT_* / X-SSL-Client-* headers
UCM_TRUSTED_PROXIES=127.0.0.1,::1

# Default: 127.0.0.1,::1 (localhost only)
```

**Behavior:**
- **The trust decision keys on the real TCP peer (since v2.205)** — the address that actually opened the connection, preserved even after ProxyFix rewrites `REMOTE_ADDR` from `X-Forwarded-For`. Before v2.205, a direct attacker could pass the gate by sending `X-Forwarded-For: 127.0.0.1`, while legitimate proxied requests were rejected.
- Requests from untrusted peers carrying `X-SSL-Client-*` (or equivalent) headers have those headers ignored, and the spoof attempt is logged with the real peer address
- Audit logging (`client_ip()`) honours the forwarded client IP only when ProxyFix actually applied a trusted hop
- If no trusted proxies are configured, only localhost is trusted by default
- Add your reverse proxy's IP to `UCM_TRUSTED_PROXIES` when running nginx/Apache on a separate host, and set `UCM_BEHIND_PROXY=1` so UCM resolves the real client IP

See [mTLS Authentication — Behind a reverse proxy](MTLS-Authentication) for the full proxy-header setup.

### Reverse Proxy Hardening

**Nginx Security:**
```nginx
# Hide version
server_tokens off;

# Rate limiting
limit_req_zone $binary_remote_addr zone=login:10m rate=5r/m;

location /login {
    limit_req zone=login burst=10;
}

# Additional headers
add_header X-Frame-Options "DENY" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

**WebSocket (Socket.IO) through proxy:**

UCM uses WebSocket for real-time notifications. Ensure your reverse proxy forwards the `/socket.io/` path with proper upgrade headers (see [FAQ — Reverse Proxy](FAQ#ucm-behind-a-reverse-proxy)).

The proxy origin must be added to `CORS_EXTRA_ORIGINS` in UCM configuration, otherwise WebSocket handshake will be rejected by CORS policy.

### WebSocket Security (since v2.207)

Real-time (Socket.IO) connections are fully authenticated and permission-scoped:

- **Authenticated handshake** — connections authenticate through the Flask session, or through an API key passed in the Socket.IO `auth` payload; unauthenticated or failed handshakes are refused (fail closed)
- **API keys in the URL query string are deliberately unsupported** — they would end up in proxy and access logs
- **Server-managed, permission-scoped rooms** — events are emitted only to rooms derived from the client's effective permissions; clients cannot join privileged rooms without the underlying permission, nor leave mandatory rooms
- **Periodic re-validation** — sessions are re-checked against the auth manager, and API-key connections must re-authenticate periodically or are disconnected
- **Rate-limited subscriptions** — room-subscription requests are bounded per connection

Before v2.207, socket handshakes skipped authentication entirely (any connection received every certificate/CA broadcast) and authenticated clients could subscribe to arbitrary rooms.

## Vulnerability Management

### Security Audit (v2.75)

A comprehensive security audit was performed in v2.75, identifying **76 total findings** across the codebase:

| Severity | Found | Fixed |
|----------|-------|-------|
| CRITICAL | 3 | 3 |
| HIGH | 6 | 6 |
| MEDIUM | 29 | 16 |
| LOW | 38 | 13 |
| **Total** | **76** | **38** |

**CRITICAL fixes:**
- **RSA-512/1024 key size removal** — Weak key sizes removed from all key generation paths. Minimum key size enforced at 2048 bits for RSA.
- **ACME JWS bypass prevention** — JWS signature validation hardened to prevent authentication bypass in ACME protocol endpoints.
- **XXE/SSRF protection on XML parsing** — XML parsing across SCEP, SAML, and other XML-handling code paths hardened with `defusedxml` to prevent XML External Entity and Server-Side Request Forgery attacks.

**HIGH fixes:**
- **EST timing-safe authentication** — HTTP Basic Auth credential comparison changed to constant-time comparison (`hmac.compare_digest`) to prevent timing side-channel attacks.
- **SCEP decrypt fix** — SCEP envelope decryption corrected to properly validate message integrity.
- **str(e) leak prevention** — All `except` blocks reviewed to ensure internal error details (stack traces, file paths, SQL errors) are never returned to clients. Generic error messages used via `error_response()` helper.

**MEDIUM fixes (selected):**
- **RBAC operator permission tightening** — Operator role permissions reduced to minimum required set; removed unnecessary admin-level capabilities.
- **CSR signature verification on upload** — Uploaded CSRs are now cryptographically verified to ensure the requester possesses the corresponding private key.
- **Certificate validity clamped to CA expiry** — Certificates can no longer be issued with a validity period extending beyond their issuing CA's expiration date.

### Security Updates

**Update Strategy:**
1. Monitor security advisories
2. Test updates in staging
3. Apply during maintenance window
4. Verify functionality post-update

**Update Commands:**
```bash
# Debian/Ubuntu
sudo apt update && sudo apt upgrade ucm

# RHEL/Rocky/Alma
sudo dnf upgrade ucm

# Docker
docker pull neyslim/ucm:latest
docker compose up -d
```

### Dependency Scanning

```bash
# Check for vulnerabilities
pip-audit

# Update dependencies
pip install --upgrade pip
pip install --upgrade -r requirements.txt
```

## Compliance & Standards

### Industry Standards

**Compliance:**
- RFC 5280 (X.509 certificates)
- RFC 6960 (OCSP)
- RFC 8555 (ACME)
- RFC 8894 (SCEP)
- FIPS mode (preview, from v2.241): cryptography in the validated OpenSSL FIPS Provider, see [FIPS Mode](FIPS-Mode); UCM itself is not validated

### Best Practices

1. **Key Management:**
   - Rotate CA certificates before expiration
   - Use hardware security modules (HSM) for production CAs
   - Implement key ceremony procedures

2. **Access Control:**
   - Enforce principle of least privilege
   - Regular access reviews
   - Multi-factor authentication for admins

3. **Monitoring:**
   - Real-time security event monitoring
   - Automated alerting for suspicious activity
   - Regular security audits

4. **Incident Response:**
   - Document incident response procedures
   - Test recovery procedures
   - Maintain offline backups

## Security Checklist

### Pre-Production

- [ ] Change default admin password
- [ ] Enable HTTPS with valid certificate
- [ ] Configure firewall rules
- [ ] Enable WebAuthn/FIDO2
- [ ] Set up mTLS (if required)
- [ ] Configure audit logging
- [ ] Encrypt backups
- [ ] Restrict file permissions
- [ ] Enable rate limiting
- [ ] Configure security headers

### Ongoing

- [ ] Monitor security logs daily
- [ ] Review user access monthly
- [ ] Update dependencies monthly
- [ ] Test backups monthly
- [ ] Audit certificate usage quarterly
- [ ] Review security policies annually
- [ ] Conduct penetration testing annually

## Incident Response

### Suspected Compromise

**Immediate Actions:**
1. Isolate system from network
2. Review audit logs
3. Identify compromised certificates
4. Revoke affected certificates
5. Update CRL/OCSP
6. Notify affected parties

**Investigation:**
```bash
# Check recent logins
grep "login" /var/log/ucm/ucm.log | tail -50

# Recent certificate operations
grep "issued\|revoked" /var/log/ucm/ucm.log

# System access
last -a | head -20
```

### Recovery

1. Restore from clean backup
2. Regenerate compromised keys
3. Issue new certificates
4. Update security controls
5. Document lessons learned

## See Also

- [WebAuthn Support](WebAuthn-Support.md) - Passwordless authentication
- [mTLS Authentication](MTLS-Authentication.md) - Client certificate auth
- [User Management](User-Management.md) - User administration
- [Backup & Restore](Backup-Restore.md) - Backup security
- [Monitoring](Monitoring.md) - Security monitoring
