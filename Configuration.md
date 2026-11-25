# Configuration

**Version:** 2.254.1

Quick guide to UCM configuration options.

## Configuration File

DEB/RPM installations store configuration in `/etc/ucm/ucm.env`. Docker takes the `UCM_*` variables (`UCM_HTTPS_PORT`, `UCM_LOG_LEVEL`, `UCM_DEBUG`, `UCM_FQDN`...): the entrypoint rewrites `HTTPS_PORT`, `LOG_LEVEL`, `DEBUG`, `SECRET_KEY`, `DATABASE_PATH` and `FQDN` from them, so setting those directly has no effect.

```
# /etc/ucm/ucm.env (auto-generated on install)
DATABASE_PATH=/opt/ucm/data/ucm.db
DATA_DIR=/opt/ucm/data
HTTPS_PORT=8443
LOG_LEVEL=INFO

# Security (auto-generated — keep secret!)
SECRET_KEY=<random-hex>
INITIAL_ADMIN_PASSWORD=changeme123
```

---

## Environment Variables

### Core Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `DATA_DIR` | `/opt/ucm/data` | Data storage directory |
| `APP_NAME` | `Ultimate Certificate Manager` | Application display name |
| `HOST` | `0.0.0.0` | Listen address for the HTTPS server and the HTTP protocol port. `::` listens on IPv6 and IPv4 at once (dual-stack); honored by the packaged service since v2.217 (earlier versions only used it for the development server) |
| `HTTPS_PORT` | `8443` | HTTPS port |
| `HTTP_PROTOCOL_PORT` | `8080` | HTTP port for CDP/OCSP protocol endpoints (0 = disabled). With 0 and a Protocol Base URL without a port, CRL, OCSP and AIA URLs use port 80 since v2.249 instead of `:0`; certificates issued before keep `:0` and must be reissued |
| `HTTP_REDIRECT` | `true` | Redirect HTTP → HTTPS for requests that a TLS reverse proxy forwards as plain HTTP; the protocol port itself serves only CDP, OCSP, AIA and the protocol endpoints |
| `UCM_DISABLE_CANONICAL_REDIRECT` | unset | Since v2.217: set to `1` to disable the canonical admin-URL redirect entirely; the recovery switch when a wrong Base URL locked the UI out. Saving an unreachable Base URL is also refused unless forced |
| `LOG_LEVEL` | `INFO` | Logging level (DEBUG, INFO, WARNING, ERROR) |
| `UCM_LOG_FILE` | `/var/log/ucm/ucm.log` | Application log file on a native install; falls back to `DATA_DIR/ucm.log` when it cannot be opened. Docker always writes `DATA_DIR/ucm.log` |
| `UCM_LOG_MAX_BYTES` | `10485760` | Size at which the application log rotates (v2.232+) |
| `UCM_LOG_BACKUPS` | `5` | Rotated application log generations kept (v2.232+) |
| `UCM_LOG_DIR` | `/var/log/ucm` | Directory the support bundle reads `error.log` and `access.log` from |
| `DEBUG` | `false` | Enable debug mode |
| `FLASK_ENV` | `production` | Selects UCM's configuration profile: `production`, or `development` (turns on `DEBUG`). Never set `testing`: it runs on an in-memory database |
| `UCM_HA` | (unset) | `1` enables HA mode in preview: refuses host-local operations, elects one node to run the scheduled tasks and serialises startup migrations, see [High Availability](High-Availability). Requires `DATABASE_URL` (PostgreSQL), `SECRET_KEY` and `KEY_ENCRYPTION_KEY` |
| `UCM_NODE_ID` | hostname | Node name reported as `node_id` by `/health` |
| `BACKUP_MAX_UPLOAD_MB` | `512` | Largest backup archive a restore accepts, in MB (v2.251+; 50 MB before). The decompressed content may reach four times that, and the archive one JSON object per 100 bytes of it. A reverse proxy keeps its own body limit. See [Backup & Restore](Backup-Restore#restore-size-limits-v2251) |

> **Upload spool (since v2.252):** uploaded files above 500 KiB are spooled under `DATA_DIR/tmp` (created with mode 0700) rather than the system temp directory, which falls back only when `DATA_DIR/tmp` is not writable. A small or memory-backed `/tmp` (the Docker tmpfs) no longer bounds a restore.

### Security

| Variable | Default | Description |
|----------|---------|-------------|
| `SECRET_KEY` | *(auto-generated)* | **Required** — Flask session encryption key |
| `INITIAL_ADMIN_USERNAME` | `admin` | First-run admin username |
| `INITIAL_ADMIN_PASSWORD` | `changeme123` | First-run admin password. The default must be changed at first login before anything else, API included; a password you set here does not |
| `INITIAL_ADMIN_EMAIL` | `admin@localhost` | First-run admin email |

The Docker image reads `UCM_INITIAL_ADMIN_PASSWORD`, and since 2.243 `INITIAL_ADMIN_PASSWORD` too. With the Helm chart, set `initialAdminPassword`: before 2.243 it had no effect and every install started with `changeme123`.
| `RATE_LIMIT_ENABLED` | `true` | Enable rate limiting. Write `true` or `false` exactly: `1`, `yes` and `on` are not read as `true` by every limiter and leave the route limits off |
| `RATE_LIMIT_AUTH_RPM` / `RATE_LIMIT_AUTH_BURST` | `30` / `10` | Per-IP limit on login endpoints (requests per minute / burst); password login is also capped at 5 per minute per IP |
| `RATE_LIMIT_STANDARD_RPM` / `RATE_LIMIT_STANDARD_BURST` | `600` / `100` | Per-IP limit on the API and the endpoints without a rule of their own; a client outside the LAN is also capped at 200 per minute and 2,000 per hour per route |
| `RATE_LIMIT_HEAVY_RPM` / `RATE_LIMIT_HEAVY_BURST` | `60` / `15` | Per-IP limit on costly routes (certificate issuance, CSR signing, the CA endpoints; Smart Import and SSH imports get a fraction of it) |
| `RATE_LIMIT_PROTOCOL_RPM` / `RATE_LIMIT_PROTOCOL_BURST` | `500` / `100` | Per-IP limit on OCSP and CDP; ACME, SCEP and EST get half; the per-route cap for clients outside the LAN applies too |
| `RATE_LIMIT_TRUST_LAN` | `true` | Private (RFC 1918), loopback and link-local client addresses bypass rate limiting. Set `false` to limit them too |
| `RATE_LIMIT_WHITELIST` | `127.0.0.1,::1` | Comma-separated client IPs exempt from these limits (the per-route cap exempts LAN clients instead) |
| `KEY_ENCRYPTION_KEY` | *(not set)* | Fernet key that encrypts CA and certificate private keys, used only when `/etc/ucm/master.key` does not exist. Losing it makes those keys unrecoverable |
| `UCM_DB_ENCRYPTION_KEY` | *(not set)* | Fernet key that encrypts integration secrets (DNS provider, LDAP, SMTP, SSO, webhook, EAB and HSM credentials). Unset, the key is derived from the machine id (`/etc/machine-id`, or `/opt/ucm/data/.machine-key` when there is none; an empty machine-id file is skipped since 2.243), so the secrets cannot be read on another host. Set it before the first start: changing it later makes the stored secrets unreadable. Generate one with `python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"` |
| `UCM_HSTS_ENABLED` | `true` | `0`/`false` stops sending the HSTS header. When set, it overrides the setting in the web interface, which then shows as locked |
| `UCM_HSTS_MAX_AGE` | `31536000` | HSTS `max-age` in seconds; overrides the web interface setting |
| `UCM_HSTS_INCLUDE_SUBDOMAINS` | `true` | Adds `includeSubDomains` to the HSTS header; overrides the web interface setting |
| `UCM_SCEP_ALLOW_NO_CHALLENGE` | *(not set)* | `1` lets a SCEP profile with auto-approval and no challenge password issue certificates to any client. Disables a safety check; for isolated networks only |
| `UCM_ALLOW_RUNTIME_PIP` | *(not set)* | `1` allows the in-app installer of HSM dependencies to run `pip`. Otherwise install them with the system package manager or `/opt/ucm/venv/bin/pip` |
| `UCM_FIPS` | *(not set)* | `1` asks for FIPS mode; UCM refuses to start if the FIPS provider is not active. See [FIPS Mode](FIPS-Mode) |
| `UCM_REQUIRE_DB_ENCRYPTION_KEY` | *(not set)* | Opt-in (since v2.204) — refuse to start unless `UCM_DB_ENCRYPTION_KEY` holds a valid explicit key (otherwise integration secrets fall back to a key derived from the machine id); an invalid key is fatal. Accepts `1`, `true`, `yes`, `on` |
| `UCM_REQUIRE_KEY_ENCRYPTION` | *(not set)* | Opt-in (since v2.204) — refuse to start unless private-key encryption is configured (`master.key` file or `KEY_ENCRYPTION_KEY`), so CA/certificate keys are never stored unencrypted; an invalid key is fatal. Same accepted values |
| `UCM_BEHIND_PROXY` | *(not set)* | Set to `1` when UCM runs behind a trusted reverse proxy — enables `X-Forwarded-*` handling (one trusted hop). Since v2.224 the headers are honoured only from a peer listed in `UCM_TRUSTED_PROXIES` and dropped from any other peer |
| `UCM_TRUSTED_PROXY_HOPS` | `0` | Number of trusted reverse-proxy hops to honor (takes precedence over `UCM_BEHIND_PROXY`; `0` disables) |
| `UCM_ADMIN_ALLOWED_NETWORKS` | *(not set)* | Since 2.243: IP addresses and CIDR networks allowed to reach the web interface and the management API; sets and locks the list of **Settings → Security**. PKI protocols and health checks are not filtered. See [Security](Security#admin-access-allowlist-since-2243) |
| `UCM_ADMIN_ALLOWLIST_DISABLE` | *(not set)* | Since 2.243: `1` turns the admin allowlist off without deleting it, to recover from a lock-out; restart UCM after setting or removing it |
| `UCM_TRUSTED_PROXIES` | loopback | Comma-separated proxy IP addresses or CIDR networks (CIDR since v2.224) whose `X-Forwarded-*` and client-certificate headers are honoured. Unset: `127.0.0.1` and `::1` only. A proxy on another host must be listed here |

> **Note:** UCM uses session-based authentication with optional API keys. Since 2.243 no package, image or chart generates a JWT secret (`JWT_SECRET_KEY`, `UCM_JWT_SECRET`, `secrets.jwtSecret`); an existing value is ignored and can be deleted.

### HTTPS / TLS

| Variable | Default | Description |
|----------|---------|-------------|
| `HTTPS_CERT_PATH` | `DATA_DIR/https_cert.pem` | Path to HTTPS certificate |
| `HTTPS_KEY_PATH` | `DATA_DIR/https_key.pem` | Path to HTTPS private key |
| `HTTPS_AUTO_GENERATE` | `true` | Auto-generate self-signed cert if missing |

### Database

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_PATH` | `DATA_DIR/ucm.db` | SQLite database path |
| `DATABASE_URL` | *(none)* | PostgreSQL URL — **takes precedence** over `DATABASE_PATH` |
| `DB_POOL_SIZE` | `5` | Connection pool size (PostgreSQL only) |
| `DB_MAX_OVERFLOW` | `10` | Max overflow connections (PostgreSQL only) |
| `DB_POOL_TIMEOUT` | `30` | Pool timeout in seconds (PostgreSQL only) |
| `DB_POOL_RECYCLE` | `1800` | Recycle connections after 30 min (PostgreSQL only) |
| `UCM_PG_PREPARE_THRESHOLD` | *(psycopg default)* | Since v2.252: executions of a statement on a connection before psycopg 3 prepares it on the server (five by default). `0` (or `none`, `off`, `disable`) turns server-side prepared statements off, for a transaction-mode pooler without them such as older PgBouncer (PostgreSQL only) |

> UCM uses SQLite by default. Set `DATABASE_URL=postgresql://user:pass@host:5432/ucm` for PostgreSQL.

### Session Storage

| Variable | Default | Description |
|----------|---------|-------------|
| `REDIS_URL` | *(none)* | Redis URL for sessions and WebSocket events (e.g., `redis://host:6379/0`); `UCM_REDIS_URL` is read too |
| `SESSION_KEY_PREFIX` | `ucm:session:` | Redis session key prefix |

> Sessions are stored on the filesystem by default and survive restarts. Redis is reserved for a future high-availability mode and brings nothing to a single instance. Since v2.236 a Redis URL is really used once set (sessions move there and users sign in again), and the DEB and RPM packages and the Docker image include the `redis` Python package it needs.

### SCEP Protocol

SCEP is configured on the SCEP page (sidebar **Protocols → SCEP**) and stored in the database. The `SCEP_*` variables found in older examples (`SCEP_ENABLED`, `SCEP_CA_ID`, `SCEP_CHALLENGE_PASSWORD`, `SCEP_AUTO_APPROVE`, `SCEP_CERT_LIFETIME`, `SCEP_KEY_SIZE`, `SCEP_RENEWAL_DAYS`) never had an effect, `SCEP_ENABLED=false` included; since 2.243 the DEB `ucm.env` no longer offers them, and existing lines are ignored.

| Variable | Default | Description |
|----------|---------|-------------|
| `UCM_SCEP_ALLOW_NO_CHALLENGE` | *(unset)* | Set to `1` to allow auto-approval of initial enrollments when no challenge password is configured. Off by default because any anonymous client could then obtain a certificate. See [SCEP Server](SCEP-Server) |

### CORS / Reverse Proxy

| Variable | Default | Description |
|----------|---------|-------------|
| `CORS_EXTRA_ORIGINS` | *(none)* | Comma-separated list of allowed origins |
| `UCM_BEHIND_PROXY` | *(not set)* | Set to `1` behind a trusted reverse proxy (see Security table above) |
| `UCM_TRUSTED_PROXY_HOPS` | `0` | Number of trusted proxy hops (see Security table above) |

> If users access UCM via a reverse proxy URL (e.g., `https://pki.example.com`), that origin **must** be listed in `CORS_EXTRA_ORIGINS`. Otherwise, WebSocket connections will be blocked by CORS. See [FAQ — UCM behind a reverse proxy](FAQ#ucm-behind-a-reverse-proxy) for full nginx configuration.

> **SAML behind a proxy (since 2.243).** The SAML SP entity ID and ACS URL come from the admin Base URL (Settings → General), else from the `FQDN` setting, and only when neither is set from the address the request arrived with. Set the Base URL to the public URL so that the identity provider always sees the same URLs. See [SSO Authentication](SSO-Authentication#saml-20).

> With the Helm chart (`charts/ucm` in the repository), set `proxy.behindProxy` and `proxy.trustedProxies` (since v2.224) instead of `extraEnv` entries.

> Without `UCM_BEHIND_PROXY=1` (or `UCM_TRUSTED_PROXY_HOPS` > 0), `X-Forwarded-*` headers are deliberately ignored — otherwise any direct client could spoof its apparent IP in audit logs and bypass rate limiting. Set one of them whenever UCM sits behind nginx, Traefik, or a Kubernetes ingress, and list the proxy in `UCM_TRUSTED_PROXIES` when it does not run on the same host: since v2.224 forwarded headers from a peer outside that list are dropped, so an unlisted proxy sees its own address in the audit log and rate limits.

### Docker-Specific

| Variable | Default | Description |
|----------|---------|-------------|
| `UCM_DOCKER` | `1` in the image | Set by the image; marks a Docker environment (the in-app updater is then disabled) |
| `UCM_FQDN` | `ucm.local` | FQDN used for the generated HTTPS certificate and the initial admin email. Set it to the name clients use |
| `UCM_HTTPS_PORT` | `8443` | Port UCM listens on inside the container; publish the same port on the host |

### Optional Dependencies — Kerberos (Windows Autoenrollment)

The Kerberos/SPNEGO binding of the Windows autoenrollment endpoints (XCEP/WSTEP) requires optional dependencies that are not installed by default: `pip install pyspnego[kerberos]` (which pulls the `gssapi` backend and needs the system Kerberos development libraries at build time), plus a service **keytab**. Without them UCM simply does not advertise the Kerberos binding: the username/password and certificate-renewal bindings work with no extra dependency. Since v2.251 the standard and `-fips` Docker images ship pyspnego's Kerberos backend, so a container needs only the keytab. See [Windows Autoenrollment](Windows-Autoenrollment) for setup details.

### Gunicorn (Advanced)

| Variable | Default | Description |
|----------|---------|-------------|
| `UCM_BASE_PATH` | `/opt/ucm` | Base installation path |
| `ACCESS_LOG` | `/var/log/ucm/access.log` | Access log file (stdout in Docker) |
| `ERROR_LOG` | `/var/log/ucm/error.log` | Error log file (stdout in Docker) |

> **Note:** the Gunicorn worker count is fixed at `1` in `gunicorn_config.py`: a single gevent worker is required for WebSocket broadcast. It is not configurable via environment variable. Since v2.251 the master also runs the scheduled tasks in a separate process (see [Architecture](Architecture#scheduler-process-v2251)).

---

## Features (Toggle via Settings UI)

These features are enabled/disabled from their own pages in the web UI (ACME, SCEP, CRL & OCSP, Settings → Email), not via environment variables:

| Feature | Default | Description |
|---------|---------|-------------|
| ACME | Enabled | Let's Encrypt compatible auto-enrollment |
| SCEP | Enabled | Network device auto-enrollment |
| OCSP | Enabled | Online certificate status |
| CRL Auto-Regeneration | Enabled | Automatic CRL rebuild on revocation |
| Email Notifications | Disabled | Certificate expiry alerts |

---

## Email & Notifications

### SMTP Setup

Configure email delivery under **Settings → Email**:

| Setting | Description |
|---------|-------------|
| SMTP Host | Mail server hostname |
| SMTP Port | Mail server port (25, 465, 587) |
| Encryption | None, STARTTLS, or SSL/TLS |
| Username / Password | SMTP authentication credentials |
| From Address | Sender email for all notifications |
| Content Type | HTML, Plain Text, or Both |
| Alert Recipients | Email addresses for expiry alerts (tag input) |

Use the **Test** button to verify connectivity with a test email.

### Email Template Editor

Customize notification emails with the built-in split-pane editor:

1. Go to **Settings → Email → Email Template** and click **Edit Template**
2. A floating, resizable window opens with two tabs:
   - **HTML** — Full HTML source editor with live preview
   - **Plain Text** — Plain text version for non-HTML clients
3. Template variables: `{{title}}`, `{{content}}`, `{{datetime}}`, `{{instance_url}}`, `{{logo}}`, `{{title_color}}`
4. **Save** to apply, **Reset to Default** to restore the UCM default

### Expiry Alerts

Enable automatic certificate expiry notifications:

- Select warning thresholds: 90d, 60d, 30d, 14d, 7d, 3d, 1d
- Each threshold fires once per validity period; revoked certificates are skipped unless **Include revoked certificates** is on
- **Skip certificates issued over ACME** (v2.238+) leaves out what ACME clients renew themselves
- **Check Now** runs an immediate scan
- Requires SMTP to be configured and at least one alert recipient

---

See [System-Config](System-Config) for web UI configuration.
