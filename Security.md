# Security

This page describes the security controls UCM provides and how to harden an installation.

UCM signs users in with a password, an mTLS client certificate, WebAuthn/FIDO2, LDAP, OAuth2/OIDC or SAML. TOTP, or since 2.243 a registered security key, is the second factor after a password, and API keys (`X-API-Key` header, or `Authorization: Bearer` since 2.243) serve automation. Browser authentication is session-based: UCM does not use JWT tokens.

## First Administrator (3.0)

UCM 3.0 Phare has no default password: the `admin` / `changeme123` account of earlier installations is gone from new ones, in the packages, the image and the Helm chart. When the database holds no user, the first start creates the administrator with a password from one source:

- **Provided:** `INITIAL_ADMIN_PASSWORD_FILE` (a file, such as a Docker or Kubernetes secret) or `INITIAL_ADMIN_PASSWORD`. Setting both refuses the start. With `INITIAL_ADMIN_PASSWORD_FORCE_CHANGE=1` (set by the Helm chart for the value it generates) it must be changed at first login.
- **Generated:** neither is set. A random password is written to `DATA_DIR/initial-admin-password` (mode 0600, never logged): read it with `sudo cat /opt/ucm/data/initial-admin-password` or `docker exec <container> cat /opt/ucm/data/initial-admin-password`. It opens a session that can only change its password; the change deletes the file.

These variables are read at the first start only. Existing installations keep their administrator and password. See the [Admin Guide](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/ADMIN_GUIDE.md#initial-administrator-password).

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
1. Open **Account** from the account menu, then the **Security** tab
2. Click **Register Security Key**
3. Follow browser prompts
4. Name your key for identification

**Features:**
- Phishing-resistant authentication
- Hardware-backed credentials
- Biometric support
- Multiple keys per user
- Since 2.243, also a second factor after a password, in place of a TOTP code, and accepted for enforced 2FA

See: [WebAuthn Support](WebAuthn-Support)

### mTLS Client Certificates

mTLS auto-login happens at the TLS handshake level: no passwords transmitted. See [mTLS Authentication](MTLS-Authentication).

**Configuration:**
- Native Gunicorn mTLS support
- Reverse proxy delegation (nginx/Apache)
- Automatic user mapping via certificate CN/SAN

**Setup (Native):**
1. In **Settings → Security → mTLS Authentication**, turn on **Enable client certificate authentication** and pick the **Trusted Certificate Authority**. Leave **Require client certificate (no password fallback)** off until an administrator certificate works.
2. Issue a client certificate from **Account → Security → Client Certificates (mTLS)**, or with `POST /api/v2/mtls/certificates`.

There are no Gunicorn environment variables for mTLS. The server certificate itself comes from `HTTPS_CERT_PATH` and `HTTPS_KEY_PATH` (default: `https_cert.pem` and `https_key.pem` in the data directory).

**Setup (Nginx Proxy):**
```nginx
server {
    ssl_client_certificate /path/to/ca.crt;
    ssl_verify_client on;
    
    location / {
        proxy_set_header X-SSL-Client-Cert   $ssl_client_escaped_cert;
        proxy_set_header X-SSL-Client-Verify $ssl_client_verify;
        proxy_set_header X-SSL-Client-S-DN   $ssl_client_s_dn;
        proxy_pass https://127.0.0.1:8443;
    }
}
```

See: [mTLS Authentication](MTLS-Authentication)

### TOTP Two-Factor Authentication

**Features:**
- Time-based one-time passwords (RFC 6238)
- Compatible with Google Authenticator, Authy, 1Password, etc.
- Enforced as second factor after primary authentication
- Eight single-use recovery (backup) codes for emergency access, accepted at sign-in, at session unlock and to disable 2FA

**Setup:**
1. Open **Account** from the account menu, then the **Security** tab
2. Click **Enable 2FA**
3. Scan QR code with authenticator app, or copy the key shown under it (3.12)
4. Enter verification code to confirm
5. Save the backup codes: they are shown once

**Backup codes in the interface (3.12, [#518](https://github.com/NeySlim/ultimate-ca-manager/issues/518)).** The sign-in and unlock screens take one through **Use a backup code**, and **Disable 2FA** accepts one. Before 3.12 their field kept digits only, so only the API accepted them. **My Account** shows how many are left, and **Regenerate** replaces them all against a code from the authenticator app. The audit log says when one was used.

Since 3.0, confirming or disabling TOTP, regenerating recovery codes and adding, removing or changing a security key close the account's other sessions, as a password change does.

### LDAP Authentication

**Features:**
- Bind-based authentication against external LDAP/AD directories
- Automatic user provisioning on first login
- Group-to-role mapping
- TLS/STARTTLS support
- **Password encryption at rest**: LDAP bind passwords are encrypted with the master key once it is loaded (created at first start since v2.252); without a master key they are encrypted with the database encryption key
- **Audit logging**: All LDAP authentication attempts (success and failure) are recorded in the audit log

### OAuth2/OIDC Authentication

**Features:**
- Authorization Code flow with PKCE
- Compatible with Keycloak, Microsoft Entra ID (multi-tenant since 3.0), Google, Okta, etc.
- Automatic user provisioning and role mapping
- **Test sign-in** (3.0): signs in at the IdP in a new window and shows the identity, groups, role and account a sign-in would give, without signing anyone in; recorded as `sso_sign_in_test`
- Configurable scopes and claims
- **Audit logging**: All OAuth2 authentication events (success and failure) are recorded in the audit log

### SAML Authentication

**Features:**
- SP-initiated SSO; IdP-initiated logins only on providers where they are allowed (since 2.243, off by default on new providers)
- Compatible with ADFS, Okta, OneLogin, Shibboleth, etc.
- Attribute-to-role mapping
- A signed response or assertion is required (SHA-256 or stronger)
- Strict validation since 2.243: issuer, audience, Destination and Recipient, validity window (five minutes of clock skew), InResponseTo of the login started in the same browser, and each assertion accepted once (replays refused)
- Optional signing of authentication requests (since 2.243), see [SSO Authentication](SSO-Authentication#saml-20)
- **Audit logging**: All SAML authentication events (success and failure) are recorded in the audit log

### API Keys

**Features:**
- Secure random generation with `ucm_ak_` prefix
- Scoped to specific permissions
- Configurable expiration
- Sent in the `X-API-Key` header or, since 2.243, as `Authorization: Bearer ucm_ak_...`, with the same scopes and no CSRF token. A bearer token counts as an API key only when it starts with `ucm_ak_`; any other bearer token (an IdP token relayed by an authenticating proxy, for instance) is ignored and the session applies.
- Since 2.243 a key that fails, in `X-API-Key` or as a `ucm_ak_` bearer token, is refused (`401`), even when the request also carries a session cookie

```bash
# Authenticate with API key
curl -H "X-API-Key: ucm_ak_abc123..." \
  https://ca.example.com/api/v2/certificates

# Same key as a bearer token (since 2.243)
curl -H "Authorization: Bearer ucm_ak_abc123..." \
  https://ca.example.com/api/v2/certificates
```

## Authorization & Access Control

### Role-Based Access Control (RBAC)

UCM uses a permission-based RBAC model. Permissions follow the format **`action:resource`** where action is one of `read`, `write`, `delete`, `admin` or, for the audit log, `export`.

**System Roles (built-in):**
- **Admin**: Full system access (`['*']`, all permissions)
- **Operator**: Certificate and CA management, plus non-sensitive settings (`write:settings`: SMTP, webhooks) and the audit log (`read:audit`) (44 permissions)
- **Auditor**: Read-only access to the PKI objects, protocol configuration and the audit log
- **Viewer**: Read-only access to certificates, user certificates, CAs, CSRs, templates, the trust store and SSH, plus the Overview and its own API keys (11 permissions)
- **No access** (`none`): no permission; the account holds only what its custom role and groups grant

Since 3.0 every built-in role except No access holds `read:dashboard`, which the Overview page reads, and groups can grant it.

**Custom Roles:**
Administrators define custom roles in **Modules → Administration → Access Control** and assign one to a user next to the built-in role. Since 2.243 the role is applied: the user's effective permissions are the union of the built-in role, the custom role (inherited roles included, and since 3.12 the built-in Operator, Auditor or Viewer it may inherit from) and the user's groups. Permissions kept for administrators (`*` and wildcards, `admin:*`, account management, SSO, deployments, AD connector and HSM provider changes, system events, audit deletion) cannot be granted by a custom role. In 2.242 and earlier, assigned custom roles granted nothing. See [User-Management](User-Management#custom-roles).

**Permission Matrix:**

| Action | Admin | Operator | Auditor | Viewer | No access |
|--------|-------|----------|---------|--------|-----------|
| Create certificates | ✅ | ✅ | ❌ | ❌ | ❌ |
| Revoke certificates | ✅ | ✅ | ❌ | ❌ | ❌ |
| View certificates | ✅ | ✅ | ✅ | ✅ | ❌ |
| Export certificate private keys (`read:private_keys`, since v2.204) | ✅ | ❌ (use [Key Recovery](Key-Recovery)) | ❌ | ❌ | ❌ |
| View audit logs | ✅ | ✅ | ✅ | ❌ | ❌ |
| Manage users | ✅ | ❌ | ❌ | ❌ | ❌ |
| General settings, SMTP, webhooks (`write:settings`) | ✅ | ✅ | ❌ | ❌ | ❌ |
| System administration: backups, restore, syslog (`admin:system`) | ✅ | ❌ | ❌ | ❌ | ❌ |
| Security-sensitive settings (`admin:settings`, since v2.207) | ✅ | ❌ | ❌ | ❌ | ❌ |
| Export CA private keys or take a CA offline to a file (`write:cas` + `read:private_keys`, since 2.243) | ✅ | ❌ | ❌ | ❌ | ❌ |

**Permission Examples:**
```
read:certificates    : view certificates (CAs need read:cas, CRLs read:crl)
write:certificates   : create/edit/revoke certificates
delete:certificates  : delete certificates
read:private_keys    : export certificate and CA private keys directly (admin role, or a custom role)
admin:settings       : modify system configuration
```

**Notes:**
- **Direct private-key export requires `read:private_keys` (since v2.204).** Exporting a certificate's private key (`include_key`, or the `pkcs12`/`pfx`/`key`/`jks` formats) requires the `read:private_keys` scope. Among the built-in roles only Admin holds it; groups cannot grant it, and since 2.243 a custom role can. Roles without it (including the built-in operator) must go through the approval-gated [Key Recovery](Key-Recovery) flow; that is what makes the four-eyes separation effective.
- **CA private keys follow the same rule since 2.243.** Exporting a CA's key, or taking a CA offline with its key exported to a file, requires `read:private_keys` on top of `write:cas`. Before 2.243 `write:cas` alone was enough, so an Operator could export any CA key.
- **Security-sensitive settings require `admin:settings` (since v2.207).** Session timeout/lifetime, login-attempt lockout, HSTS, public/base-URL, password-policy and related keys can no longer be changed with `write:settings` alone. The Settings UI locks those fields for operators instead of failing the whole card save.
- Since v2.201, [user groups](User-Groups) can also grant permissions: a user's effective permissions are their role's unioned with those of their groups (never `admin:*` or `*`: groups cannot grant administrator).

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
- Sessions stored **server-side**, not in cookies: in files on SQLite, in the database on PostgreSQL without Redis (shared by every node in [HA mode](High-Availability)), or in Redis when `REDIS_URL` is set
- Inactivity timeout of 8 hours (`session_timeout`, 28,800 s) and an absolute lifetime of 24 hours (`session_max_lifetime`), set in **Settings → General** and **Settings → Security** respectively
- Secure cookie flags (HttpOnly, SameSite=Lax, Secure)
- CSRF protection via `csrf_token` returned in all auth responses
- Automatic session invalidation on logout

**Brute-Force Protection:**
- Configurable failed-attempt threshold with account lockout (applies to all clients regardless of source IP)
- Rate limiting with configurable limits per endpoint. **Important:** by default (`RATE_LIMIT_TRUST_LAN=1`, since v2.155), requests from private (RFC1918), loopback, and link-local addresses **bypass rate limiting entirely**. On a LAN-only deployment, rate limiting therefore does not protect against local brute-force attempts; set `RATE_LIMIT_TRUST_LAN=0` to enforce limits for LAN clients. Account lockout remains active in all cases.
- Generic error messages to prevent username enumeration
- All login attempts (success/failure) recorded in audit log
- **2FA brute-force protection**: after `max_login_attempts` failed verifications (5 by default) the target is locked for `lockout_duration` (15 minutes by default), the same settings as the account lockout. Since 2.243 failures with a TOTP code, a recovery code or a security key count toward the same lockout
- **WebAuthn brute-force protection**: the same `max_login_attempts` and `lockout_duration` settings (5 attempts and 15 minutes by default)
- **User enumeration prevention**: All credential lookup failures return identical generic error messages regardless of whether the user exists

## Cryptographic Security

### Private Key Protection

**Storage Security:**
- Encryption at rest using Fernet (AES-128-CBC + HMAC-SHA256)
- Managed from **Settings → Security → Private Key Encryption** in the web UI
- **Two keys since 3.0:** private keys and stored secrets are encrypted with a data-encryption key (DEK) stored in the database, wrapped with AES-256-GCM by the key-encryption key (KEK): `master.key` or `KEY_ENCRYPTION_KEY`, which stays the only secret to back up. The section shows the KEK fingerprint (a truncated hash, never the key) and the DEK version
- Master key stored at `/etc/ucm/master.key` (in `UCM_CONFIG_DIR`, `/etc/ucm` by default)
- Restricted file permissions (600, owned by ucm user)
- **Created at first start** (since v2.252): an installation without a master key creates it at startup and encrypts the keys and secrets already stored, then removes the plaintext key copies under `data/private`. It does not when `KEY_ENCRYPTION_KEY` is set, when the database already holds encrypted keys, after encryption was disabled in Settings → Security, or with `UCM_AUTO_MASTER_KEY=false`
- **Containers**: the key is created only when `/etc/ucm` is a named volume or a host directory. On an anonymous volume, tmpfs or emptyDir, no key is created, and enabling encryption is refused (409) rather than writing a key the next recreation would lose
- **Wrong key**: every start with a key encrypts the values still stored unencrypted; a key that does not decrypt the stored ones puts UCM in safe mode until the right one is restored
- Back up `master.key`: a copy of the database cannot be decrypted without it

**Master Key Management:**
```bash
# Location
/etc/ucm/master.key

# Permissions (set automatically)
chmod 600 /etc/ucm/master.key
chown ucm:ucm /etc/ucm/master.key
```

**Docker Note:** The `/etc/ucm/` directory is created automatically by the Docker entrypoint with correct ownership (UID 1000). If you override the entrypoint or use a custom image, ensure the directory exists and is writable by the UCM process. The error message provides Docker-specific hints if permissions are wrong.

![Settings, Security: private key encryption with the key fingerprint and data key version, and the session key](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/security.png)

**Enable/Disable from UI:**
1. Navigate to Settings → Security → Private Key Encryption
2. Click **Enable Encryption**: it generates a master key and encrypts all private keys
3. Back up `/etc/ucm/master.key` immediately
4. If the key file is lost, UCM enters safe mode until it is restored

While encryption is enabled, the section shows how many keys are still stored unencrypted and offers **Encrypt remaining keys** (since v2.234), which also covers the secrets under the master key: SSH CA keys, deploy target keys, ACME account and EAB keys, SCEP challenges and LDAP bind passwords. Disabling encryption decrypts every one of them first and changes nothing if one fails. Since 3.0 it also succeeds when the key comes from `KEY_ENCRYPTION_KEY`, which then stays configured but unused.

**Rotate Data Key** (3.0, `POST /api/v2/system/security/rotate-encryption-key`) creates a new DEK and re-encrypts every stored value under it, without changing the KEK. The old DEK stays readable for 7 days, so a value a long transaction encrypted under it stays readable; a daily task rewrites what is left under it. In HA mode it works from any node.

**Changing the KEK** never happens from the interface: stop UCM, move the current key to `master.key.previous` (or `KEY_ENCRYPTION_KEY_PREVIOUS`), install the new one, start UCM, which rewraps the DEKs and audits `encryption_kek_changed`, then remove the previous key and back up the new one. If the old KEK leaked, rotate the DEK afterwards. See [Private-Key Encryption](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/ADMIN_GUIDE.md#private-key-encryption-kek-and-dek).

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
# (master.key file or KEY_ENCRYPTION_KEY: protects CA and certificate private keys)
UCM_REQUIRE_KEY_ENCRYPTION=1
```

Behaviour when a require flag is set:
- UCM **refuses at startup** (not on first secret use) when the corresponding key is missing
- An **invalid key is fatal**: it never falls back silently to plaintext storage
- The Settings "disable encryption" path is refused up front while `UCM_REQUIRE_KEY_ENCRYPTION` is set
- Both flags accept the usual truthy spellings: `1`, `true`, `yes`, `on`

Startup behaviour is unchanged for deployments that do not set the flags, and existing data stays readable. Enable private-key encryption under **Settings → Security**, then set the flags to lock the posture in.

### Key Generation

**RSA Keys:**
- Minimum 2048 bits; new CAs default to RSA-3072 in the UI, issued certificates to RSA-2048 (the API's CA default is RSA-2048)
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

A minimum key strength of **RSA ≥ 2048 bits / NIST P-256, P-384 or P-521 for EC** (Ed25519/Ed448, Brainpool P-256r1/P-384r1/P-512r1 and ML-DSA accepted) is enforced on **every issuance path**: UI/API issuance, the admin Sign-CSR endpoint, ACME finalize, EST, SCEP, WSTEP and renewals. The check lives in the signing service itself, so no path can bypass it. Before v2.204 only SCEP and EST applied the floor; a weak CSR (e.g. RSA-1024) could still be signed through Sign-CSR or ACME.

There is **no opt-out**: a weak-key CSR fails with an explicit error on every path; re-key the requesting system. Legacy and exotic curves are refused as well, since a key the CA cannot assess should never receive a signature.

### CSR-Supplied EKUs Are Capped (since v2.204)

Extended Key Usages carried in an enrollment CSR are honoured only up to the resolved certificate type's profile: a protocol enrollee can no longer mint itself e.g. a code-signing certificate through ACME. `anyExtendedKeyUsage` and Microsoft Smartcard Logon are **never** honoured from a CSR. A CSR whose EKUs are all disallowed still gets the profile's EKU extension (never a certificate with the EKU extension omitted, which would be unrestricted), and renewals preserve the certificate's existing EKUs at par. Operators keep full control through the explicit extra-EKUs option when signing.

### Certificate Validation

**Signature Verification:**
- All certificates validated against CA chain
- CRL/OCSP checking for revocation
- Extension validation (key usage, EKU)

**ACME Security:**
- Challenge validation (HTTP-01, DNS-01)
- Account key verification
- Per-IP rate limiting (see Rate Limiting below)
- Keys revoked as compromised are never certified again by the ACME client, whatever CA issued the revoked certificate and even once it is deleted (since v2.251, see [Compromised keys](Certificate-Operations#compromised-keys-since-v2251))

## SSO Security

All SSO authentication methods (LDAP, OAuth2/OIDC, SAML) share common security hardening:

- **Comprehensive audit logging**: Every authentication attempt (success and failure) across all SSO providers is recorded in the audit log with provider type, username, and IP address
- **LDAP password encryption at rest**: LDAP bind credentials are encrypted with the master key once it is loaded (Fernet: AES-128-CBC + HMAC-SHA256), otherwise with the database encryption key
- **Rate limiting on SSO endpoints**: Callback and login endpoints for OAuth2 and SAML are rate-limited to prevent abuse and denial-of-service attacks (note: private/loopback/link-local source IPs bypass rate limiting by default, see Brute-Force Protection above)
- **Generic error messages**: All SSO authentication failures return identical generic messages to prevent information leakage about provider configuration

## Network Security

### Admin Access Allowlist (since 2.243)

**Settings → Security → Admin access allowlist** restricts the web interface and the management API (`/api/v2/*`, including WebSocket updates) to a list of IP addresses and CIDR networks, IPv4 or IPv6, one per line, up to 100. An empty list allows every address, which is the default.

- **Never filtered**: the PKI protocol endpoints (ACME, SCEP, EST, OCSP, CRL, AIA, TSA, WSTEP/XCEP) and the health and metrics probes, so clients and monitoring keep working from anywhere
- **Refused requests** get HTTP 403 (`Access to the administration interface is not allowed from this address`), and a warning naming the address is logged at most once every five minutes per address
- **No self lock-out**: a list that does not include the address of the admin saving it is refused. The screen shows that address as the server sees it
- **Behind a reverse proxy**: set `UCM_TRUSTED_PROXIES` (see [Configuration](Configuration)), otherwise every request appears to come from the proxy and the list either admits everyone behind it or no one
- **Audit**: each change is recorded as `admin_allowlist_update`, with the previous and new lists
- **Backup restore**: a restored list that would not admit the client running the restore is cleared, and the clearing is audited

**Environment variables:**

| Variable | Effect |
|----------|--------|
| `UCM_ADMIN_ALLOWED_NETWORKS` | Sets the list (comma, space or newline separated) and locks the setting: the screen shows it read-only |
| `UCM_ADMIN_ALLOWLIST_DISABLE=1` | Turns the check off while keeping the list; a warning is logged at startup |

**Locked out?** On the UCM host, add `UCM_ADMIN_ALLOWLIST_DISABLE=1` to `/etc/ucm/ucm.env` (or to the container environment) and restart UCM. Sign in, fix the list, then remove the variable and restart again. If the list comes from `UCM_ADMIN_ALLOWED_NETWORKS`, fix that variable instead.

### Network Scanning Security

The certificate discovery scanner exists to probe internal networks, so its target policy is deliberately permissive:

**Target ranges:**
- Allowed on purpose: private ranges (RFC 1918) and loopback (`127.0.0.0/8`, `::1`), so a discovery user can probe services on the UCM host and on the LAN
- Refused: link-local (`169.254.0.0/16`, `fe80::/10`, which includes cloud metadata), multicast (`224.0.0.0/4`, `ff00::/8`) and reserved (`240.0.0.0/4`) addresses
- Hostnames are resolved first and the first resolved address is checked against the same list; the connection resolves the name again
- Scans and scan profiles require `admin:system`; treat that permission as network access from the UCM host

**PTR fallback:**
- When an IP target rejects a connection without SNI, the scanner retries with the PTR hostname, and only if that name resolves back to the same IP. This keeps the fallback from redirecting a probe; it is not a general DNS-rebinding defence.

**Outbound requests (webhooks, SSO, ACME, CT, Microsoft CA, OPNsense import):**
- Checked before connecting and at each redirect: cloud-metadata addresses and loopback are refused; other link-local addresses are not. Private (RFC 1918) addresses are accepted where an on-premises target is a normal use.
- Since 3.11 the guard judges the host the request actually joins. Before, a URL whose host two URL parsers read differently passed the guard on one host and connected to another, so webhooks, SSO, ACME and the other configured URLs could reach cloud metadata or this machine. Such URLs are now refused wherever an outbound URL is set, and no connection goes to a host the guard did not check.

**Target Validation:**
- Hostnames, IPs and CIDR targets validated via a strict regex allowing only letters, digits, `.`, `_`, `-`, `:`, `[`, `]` and `/`
- Port numbers validated to the range 1–65535
- Malformed or suspicious targets are rejected before any network connection is attempted

**Field Length Limits:**
- Profile name: maximum 200 characters
- Profile description: maximum 1000 characters
- Prevents resource exhaustion from oversized input

### HTTPS Configuration

**HSTS (Strict-Transport-Security), configurable since v2.183:**

By default UCM sends `Strict-Transport-Security: max-age=31536000; includeSubDomains` on every HTTPS response. Instances serving self-signed certificates during initial setup can opt out or tune the policy:

- **Settings → Security**: enable/disable HSTS, toggle `includeSubDomains`, adjust `max-age`

Since 3.11 choosing an HTTPS certificate checks its names against the addresses of the interface, and its confirmation warns when HSTS is on: see [System Configuration](System-Config#https).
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
# Web interface, API and HTTPS protocols (ACME, SCEP, EST, TSA)
ufw allow 8443/tcp

# Plain-HTTP protocol listener (CRL, AIA, OCSP, ACME HTTP-01): default port 8080,
# open it only if clients fetch CDP/AIA/OCSP over HTTP
ufw allow 8080/tcp
```

**Recommended Restrictions:**
```bash
# Limit to specific networks
ufw allow from 10.0.0.0/8 to any port 8443 proto tcp
ufw allow from 192.168.0.0/16 to any port 8443 proto tcp
```

## Session Security

### Session Management

**Defaults:**
- Session cookie flags: `Secure`, `HttpOnly`, `SameSite=Lax`
- Inactivity timeout: 8 hours (`session_timeout`, 28,800 s)
- Absolute lifetime: 24 hours (`session_max_lifetime`, 86,400 s)
- The inactivity timeout is set in **Settings → General**, the absolute lifetime in **Settings → Security**; both are database settings, not environment variables

**Session Features:**
- Automatic lock after inactivity: five minutes before the timeout a banner shows the time left and **Extend** keeps the session; at the timeout the screen locks in every tab, and the page is kept
- **Lock on demand** (3.0): **Lock** in the account menu, or Alt+Shift+L outside a text field, locks the session at once on the server and in every tab (`POST /api/v2/auth/lock`, audited as `session_locked`). A locked session answers 401 on every route and reopens only for its own account, with its password (and second factor), its client certificate or a passkey, offered together on the lock screen
- Signing out, a lock or a SAML Single Logout closes the session's WebSocket connections at once, on every node
- Secure cookie encryption
- CSRF token protection
- Session invalidation on logout

### Session Key Rotation (3.0)

`SECRET_KEY` signs the CSRF tokens of the web interface. **Settings → Security → Session key → Rotate Session Key** replaces it. With private-key encryption enabled, the new key is stored encrypted in the database and every node loads it without a restart; the previous key stays accepted for 24 hours, so nobody is logged out. Without encryption, the new key is written to `ucm.env` and the service restarts (refused in HA mode: enable encryption first).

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

### Saved Integration Secrets

Since 2.243 a saved secret stays with the target it was saved for. Saving the SMTP, webhook, DNS provider, SSO (OAuth2 and LDAP), Microsoft CA, AD connector, HSM provider or Intune settings with a new server, URL, port, TLS setting, tenant or account while leaving the secret blank or masked is refused (`400`, "Re-enter the secret to change the target"): type the secret again, as the forms ask. Testing the AD connector, a Microsoft CA admin channel or an Intune app registration with the secret left blank uses the saved secret against the saved target only, and a Microsoft CA connection password is no longer reused for a WinRM host other than the CA's own. Moving the SMTP server, port, security or account also drops the saved secret the chosen authentication method does not use and the OAuth refresh token, so OAuth needs a new consent.

### Backup Security

**Backup Encryption:**

Backups are created and restored from the web UI (Settings → Backup) or via the API. An archive carries every private key and secret of the installation, so listing, downloading, creating and restoring archives require `admin:system` (since v2.230), and the whole archive header is authenticated. See [Backup & Restore](Backup-Restore) for the full procedure and encryption options.

**Backup Storage:**
- Store offsite in secure location
- Encrypt backups at rest
- Restrict access to backup files
- Test restoration regularly

See: [Backup & Restore](Backup-Restore)

## Audit Logging

### Security Events Logged

**Authentication:**
- Successful/failed logins (every sign-in method)
- WebAuthn registration/usage
- mTLS certificate authentication
- TOTP 2FA enrollment/verification
- LDAP/OAuth2/SAML authentication events
- API key creation/revocation
- Password changes
- Account lockouts (as the `login_failure` that triggers them) and rate-limit triggers (`rate_limited`)

**Certificate Operations:**
- Certificate issuance
- Certificate revocation
- Private key exports of certificates and CAs, with the format and whether the file was password-protected (`private_key_exported`, since 2.243)
- CRL generation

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

Security events live in the audit log, not in `ucm.log`. Filter the **Activity** page (or `GET /api/v2/audit/logs`) on actions such as `login_failure`, and forward the trail to a remote collector with syslog (see [Audit Logs](Audit-Logs)).

```bash
# Account lockouts are also written to the application log (local and LDAP)
grep -Ei "account .* locked after" /var/log/ucm/ucm.log
```

### Audit Log Integrity

Each audit entry is chained to the previous one. Since 2.243, with a master key (`/etc/ucm/master.key` or `KEY_ENCRYPTION_KEY`), entries are sealed with HMAC-SHA256 under a key derived from it (HKDF-SHA256): without that key, an entry sealed under it cannot be edited, inserted, relabelled or removed from the middle or the start of the log without the check reporting it. Without a master key, entries are sealed with SHA-256, which anyone able to write the database can recompute, and the check reports the log as not protected. Before 2.243 the chain was always plain SHA-256.

**Verify integrity**, in the ⋯ menu of the **Activity** page (`GET` or `POST /api/v2/audit/verify`, a background job since 3.0), reports the log as intact, broken at entry N, or not protected. Changing the master key, restoring a database and the `audit-chain.keys` file to back up with `master.key` are described in [Audit Logs](Audit-Logs#integrity-verification).

Removing the most recent entries cannot be detected from the database alone: forward the trail to a syslog collector that you operate separately.

## Security Hardening

### Hardening defaults

| Area | Behaviour | Action required |
|------|-----------|-----------------|
| **HSM runtime installer** | `POST /api/v2/hsm/dependencies/install` returns `403` unless `UCM_ALLOW_RUNTIME_PIP=1` | Set the variable; DEB, RPM and Docker already ship `python-pkcs11` in UCM's own virtual environment |
| **Session directory** | UCM refuses to start if the session directory is not mode `0700` | DEB/RPM/Docker handle this; manual installs must `chmod 0700 <session-dir>` |
| **Reverse-proxy mTLS** (mTLS / EST) | Proxy-injected `X-SSL-Client-*` headers are honoured only from peers listed in `UCM_TRUSTED_PROXIES` (IPs or CIDR networks; default: loopback only) | Set `UCM_TRUSTED_PROXIES` if you terminate TLS on a reverse proxy |
| **CSV bulk import** (`/api/v2/users/import`) | Capped at 5 MB / 10,000 rows, returns `413` on overflow | Split larger imports |
| **CRL on demand** (`/cdp/<ca>.crl`) | Per-CA serialisation lock, returns `503` + `Retry-After: 5` under contention | None |
| **Webhooks** | DNS revalidated at delivery time | None |
| **2FA backup codes** | Hashed at rest (PBKDF2-HMAC-SHA256), single use | None |
| **ACME account keys** | Encrypted at rest with the master key | None |
| **Audit IP** | `X-Forwarded-For` is honoured only behind a trusted proxy | See Reverse Proxy Trust below |
| **SCEP EKUs** | EKUs copied from a SCEP CSR are limited to serverAuth, clientAuth, emailProtection, codeSigning and ipsecIKE; OCSP signing and time stamping are never granted | Use templates for other usages |

### System Hardening

**User Isolation:**

The DEB and RPM packages create a dedicated `ucm` user and run the service under a hardened systemd unit (one unit for both packages since 3.0; a refused database or a failed upgrade stops it with exit code 78, which the unit leaves failed instead of restarting it): `User=ucm`, `NoNewPrivileges=true`, `ProtectSystem=strict`, with write access limited to the data directories, `/var/log/ucm` and `/etc/ucm`. The service runs `/opt/ucm/venv/bin/gunicorn` from `/opt/ucm/backend`. Keep `/etc/ucm` (which holds `master.key` and `ucm.env`) readable by `ucm` only:

```bash
sudo chmod 700 /etc/ucm
sudo chmod 600 /etc/ucm/master.key /etc/ucm/ucm.env
```

### Application Hardening

**Account lockout:** 5 failed attempts lock the account for 900 seconds by default (`max_login_attempts` and `lockout_duration` in Settings → General). The lockout is stored in the database and applies whatever the source IP. Since 2.243, locking an account after failed password or LDAP logins sends the `security_alert` e-mail to that notification's recipients (`GET`/`PATCH /api/v2/settings/notifications`), at most once per lockout and within the alert's cooldown for that account (1 hour by default).

**Rate limiting** is per client IP, in two layers, both tuned through environment variables in `/etc/ucm/ucm.env`:
- A global limit of 200 requests per minute and 2,000 per hour, with stricter limits on the login routes (for example 5 per minute for password login)
- Per-path token buckets, in requests per minute (rpm):

| Variable | Default | Applies to |
|----------|---------|------------|
| `RATE_LIMIT_AUTH_RPM` / `_BURST` | 30 / 10 | Authentication endpoints |
| `RATE_LIMIT_HEAVY_RPM` / `_BURST` | 60 / 15 | Issuance, CA creation, CSR signing (half), import, export and backup (fractions) |
| `RATE_LIMIT_STANDARD_RPM` / `_BURST` | 600 / 100 | Other API routes, `/ca/`, `/tsa` |
| `RATE_LIMIT_PROTOCOL_RPM` / `_BURST` | 500 / 100 | OCSP and CDP; ACME, SCEP and EST get half |
| `RATE_LIMIT_WHITELIST` | `127.0.0.1,::1` | Never limited |
| `RATE_LIMIT_ENABLED` | `true` | Set to `false` (or `0`, `no`, `off`) to disable rate limiting; `1`, `true`, `yes` and `on` keep it on, for both limiters |
| `RATE_LIMIT_TRUST_LAN` | `true` | Private, loopback and link-local clients bypass rate limiting |

> ⚠️ **Rate limiting is bypassed by default for all private (RFC1918), loopback, and link-local source addresses** (`RATE_LIMIT_TRUST_LAN`, since v2.155). On LAN-only deployments it does not slow down local brute-force attempts unless you set `RATE_LIMIT_TRUST_LAN=0`. Account lockout is independent of the source IP and remains active.

In [HA mode](High-Availability) the rate-limit counters are kept per node: a client spread over N nodes can make up to N times the limit. The account lockout is stored in the database and counts across nodes.

**Input Validation:**
- All user input sanitized
- SQL injection prevention (SQLAlchemy ORM)
- XSS protection: the web interface is a React single-page application, which escapes rendered values, plus a restrictive Content-Security-Policy
- Path traversal prevention

**API Error Handling:**
- All error responses use generic messages: internal details are never leaked to clients
- Stack traces and detailed error information are logged server-side only (`/var/log/ucm/ucm.log`)
- Database errors, file system errors, and third-party service failures all return safe, generic messages
- Database errors do not quote the values bound to their statement, private keys included, in logs or API messages (since v2.249). On PostgreSQL the server's own message is cleaned too since v2.251: the quoted statement, the refused row of a NOT NULL or CHECK violation and the input a data error quotes are removed, while its first line, the other DETAIL lines (such as the key of a duplicate), HINT and SQLSTATE are kept. Since v2.252 this no longer depends on the server's language, and a data error keeps only its SQLSTATE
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
Strict-Transport-Security (configurable, see HSTS above)
```

### Reverse Proxy Trust

When UCM runs behind a reverse proxy, two concerns must be configured separately: honouring `X-Forwarded-*` headers (client IP, protocol), and trusting proxy-injected client-certificate headers (mTLS/EST). UCM must verify that such headers come from a trusted proxy, not from an attacker injecting forged headers.

**Configuration:**
```bash
# Opt in to X-Forwarded-* handling (Werkzeug ProxyFix): OFF by default,
# because a spoofable X-Forwarded-For would let any client rotate its
# apparent IP (rate-limiter bypass, polluted audit logs)
UCM_BEHIND_PROXY=1

# Equivalent, for chains of several trusted proxies:
# number of trusted X-Forwarded-* hops (UCM_BEHIND_PROXY=1 ≡ 1 hop)
UCM_TRUSTED_PROXY_HOPS=1

# Comma-separated list of trusted proxy IPs or CIDR networks;
# only these peers may inject SSL_CLIENT_* / X-SSL-Client-* headers
UCM_TRUSTED_PROXIES=127.0.0.1,::1

# Default: 127.0.0.1,::1 (localhost only)
```

**Behavior:**
- **The trust decision keys on the real TCP peer (since v2.205)**: the address that actually opened the connection, preserved even after ProxyFix rewrites `REMOTE_ADDR` from `X-Forwarded-For`. Before v2.205, a direct attacker could pass the gate by sending `X-Forwarded-For: 127.0.0.1`, while legitimate proxied requests were rejected.
- Requests from untrusted peers carrying `X-SSL-Client-*` (or equivalent) headers have those headers ignored, and the spoof attempt is logged with the real peer address
- Audit logging (`client_ip()`) honours the forwarded client IP only when ProxyFix actually applied a trusted hop
- If no trusted proxies are configured, only localhost is trusted by default
- Add your reverse proxy's IP to `UCM_TRUSTED_PROXIES` when running nginx/Apache on a separate host, and set `UCM_BEHIND_PROXY=1` so UCM resolves the real client IP

See [mTLS Authentication, behind a reverse proxy](MTLS-Authentication) for the full proxy-header setup.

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

UCM uses WebSocket for real-time notifications. Ensure your reverse proxy forwards the `/socket.io/` path with proper upgrade headers (see [FAQ, Reverse Proxy](FAQ#ucm-behind-a-reverse-proxy)).

The proxy origin must be added to `CORS_EXTRA_ORIGINS` in UCM configuration, otherwise WebSocket handshake will be rejected by CORS policy.

### WebSocket Security (since v2.207)

Real-time (Socket.IO) connections are fully authenticated and permission-scoped:

- **Authenticated handshake**: connections authenticate through the Flask session cookie only (an `auth` payload is ignored, so an API key cannot open one); unauthenticated or failed handshakes are refused (fail closed)
- **API keys in the URL query string are deliberately unsupported**: they would end up in proxy and access logs
- **Server-managed, permission-scoped rooms**: events are emitted only to rooms derived from the client's effective permissions; clients cannot join privileged rooms without the underlying permission, nor leave mandatory rooms
- **Periodic re-validation**: every 60 seconds the session of each connection is re-checked, and a connection whose session ended is disconnected
- **Rate-limited subscriptions**: room-subscription requests are bounded per connection

Before v2.207, socket handshakes skipped authentication entirely (any connection received every certificate/CA broadcast) and authenticated clients could subscribe to arbitrary rooms.

## Vulnerability Management

### Security Updates

**Update Strategy:**
1. Monitor security advisories
2. Test updates in staging
3. Apply during maintenance window
4. Verify functionality post-update

**Update Commands:**

UCM has no APT or YUM repository: download the new package from [GitHub Releases](https://github.com/NeySlim/ultimate-ca-manager/releases) and install it over the old one (see [Installation Guide](Installation-Guide)).
```bash
# Debian/Ubuntu
sudo apt install ./ucm_<version>_all.deb

# Fedora
sudo dnf install ./ucm-<version>-1.fc43.noarch.rpm

# RHEL/Rocky/Alma 9
sudo dnf install ./ucm-el9-<version>-1.el9.noarch.rpm

# RHEL/Rocky/Alma 10
sudo dnf install ./ucm-el10-<version>-1.el10.noarch.rpm

# Docker
docker pull neyslim/ultimate-ca-manager:3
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

**Implements:**
- RFC 5280 (X.509 certificates)
- RFC 6960 (OCSP)
- RFC 8555 (ACME)
- RFC 8894 (SCEP)
- FIPS mode: cryptography in a CMVP-validated module (OpenSSL FIPS Provider 3.5.9, certificate #5586, in the `-fips` image), see [FIPS Mode](FIPS-Mode); UCM itself is not validated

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

- [ ] Change the generated first administrator password, or provide one with `INITIAL_ADMIN_PASSWORD_FILE`
- [ ] Enable HTTPS with valid certificate
- [ ] Configure firewall rules
- [ ] Enable WebAuthn/FIDO2
- [ ] Set up mTLS (if required)
- [ ] Set an audit retention and a remote syslog target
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
# Logins and certificate operations are in the audit log, not in ucm.log:
# filter the Activity page on login_failure, login_success, certificate.issued, cert_revoked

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

- [WebAuthn Support](WebAuthn-Support): passwordless authentication
- [mTLS Authentication](MTLS-Authentication): client certificate auth
- [User Management](User-Management): user administration
- [Backup & Restore](Backup-Restore): backup security
- [Audit Logs](Audit-Logs): audit trail and integrity
- [FIPS Mode](FIPS-Mode): validated cryptography
- [Monitoring](Monitoring): security monitoring
