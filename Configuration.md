# Configuration

**Version:** 3.0

Quick guide to UCM configuration options.

## Configuration File

DEB/RPM installations store configuration in `/etc/ucm/ucm.env` (the directory is `UCM_CONFIG_DIR`, `/etc/ucm` by default). Docker takes the `UCM_*` variables (`UCM_HTTPS_PORT`, `UCM_LOG_LEVEL`, `UCM_DEBUG`, `UCM_FQDN`, `UCM_SECRET_KEY`...): the entrypoint rewrites `HTTPS_PORT`, `LOG_LEVEL`, `DEBUG`, `SECRET_KEY`, `DATABASE_PATH` and `FQDN` from them, so setting those directly has no effect.

```
# /etc/ucm/ucm.env (written by the DEB or RPM package on a new install)
SECRET_KEY=<random-hex>          # auto-generated, keep secret
DATABASE_PATH=/opt/ucm/data/ucm.db
DATA_DIR=/opt/ucm/data
HTTPS_PORT=8443
HTTP_PROTOCOL_PORT=8080
LOG_LEVEL=INFO

# INITIAL ADMIN (first start only). Unset: the first start writes a generated
# password to /opt/ucm/data/initial-admin-password, to change at first login.
# INITIAL_ADMIN_PASSWORD_FILE=/etc/ucm/admin-password
# INITIAL_ADMIN_PASSWORD=
```

UCM 3.0 has no default administrator password: `changeme123` no longer exists. The DEB and RPM upgrade from 2.254 removes the `INITIAL_ADMIN_PASSWORD=changeme123` line 2.x wrote, and an existing administrator is left as it is. See [Initial administrator password](#initial-administrator-password).

---

## Environment Variables

### Core Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `DATA_DIR` | `/opt/ucm/data` | Data storage directory |
| `UCM_CONFIG_DIR` | `/etc/ucm` | Directory from which `ucm.env` and `master.key` are read, and where the master key is created. Set it in the process environment (the service unit or the shell), not in `ucm.env`, which is read from it; the packages leave it unset |
| `APP_NAME` | `Ultimate Certificate Manager` | Application display name |
| `HOST` | `0.0.0.0` | Listen address for the HTTPS server and the HTTP protocol port. `::` listens on IPv6 and IPv4 at once (dual-stack) |
| `HTTPS_PORT` | `8443` | HTTPS port |
| `HTTP_PROTOCOL_PORT` | `8080` | HTTP port for CDP/OCSP protocol endpoints (0 = disabled). With 0 and a Protocol Base URL without a port, CRL, OCSP and AIA URLs use port 80. The DEB and RPM packages write it in `ucm.env`: the field of Settings → General is then read-only and shows the port really bound. A change made in the interface asks for the service restart it needs (a rolling restart in HA) |
| `HTTP_REDIRECT` | `true` | Redirect HTTP → HTTPS for requests that a TLS reverse proxy forwards as plain HTTP; the protocol port itself serves only CDP, OCSP, AIA and the protocol endpoints |
| `UCM_DISABLE_CANONICAL_REDIRECT` | unset | Set to `1` to disable the canonical admin-URL redirect entirely; the recovery switch when a wrong Base URL locked the UI out. Saving an unreachable Base URL is also refused unless forced |
| `UCM_WORKER_TIMEOUT` | `120` | Seconds a web request may run before gunicorn restarts the worker, from 30 to 3600. A value outside these bounds, or not a whole number, stops UCM at startup with a message naming it and exit code 78, which the systemd unit does not restart. Backups, restores and the audit chain verification run in the background and do not need it raised |
| `LOG_LEVEL` | `INFO` | Logging level (DEBUG, INFO, WARNING, ERROR) |
| `UCM_LOG_FILE` | `/var/log/ucm/ucm.log` | Application log file on a native install; falls back to `DATA_DIR/ucm.log` when it cannot be opened. Docker always writes `DATA_DIR/ucm.log` |
| `UCM_LOG_MAX_BYTES` | `10485760` | Size at which the application log rotates |
| `UCM_LOG_BACKUPS` | `5` | Rotated application log generations kept |
| `UCM_LOG_DIR` | `/var/log/ucm` | Directory the support bundle reads `error.log` and `access.log` from |
| `DEBUG` | `false` | Enable debug mode |
| `FLASK_ENV` | `production` | Selects UCM's configuration profile: `production`, or `development` (turns on `DEBUG`). Never set `testing`: it runs on an in-memory database |
| `UCM_HA` | (unset) | `1` enables high availability: several nodes share one PostgreSQL database, one node is elected to run the scheduled tasks, settings and restarts reach every node, and operations that only change the local host are refused. Requires `DATABASE_URL` (PostgreSQL), and `SECRET_KEY`, `KEY_ENCRYPTION_KEY` and `UCM_DB_ENCRYPTION_KEY` identical on every node; a node exits at startup when one is missing. See [High Availability](High-Availability) |
| `UCM_NODE_ID` | hostname | Node name reported as `node_id` by `/health` and `/health/ready`. In HA it must differ on every node: a node started with the identifier of a live node refuses to start (two cloned VMs keep the same host name) |
| `BACKUP_MAX_UPLOAD_MB` | `512` | Largest archive written before 3.0 (format v1 to v3) a restore accepts, in MB; its decompressed content may be four times that. Archives written by 3.0 (format v4) are read in chunks and not bound by it. Every other request keeps the 50 MB limit. A reverse proxy keeps its own body limit |
| `BACKUP_MAX_ARCHIVE_MB` | `0` | Largest v4 archive a restore accepts, in MB; `0` accepts any size. See [Backup & Restore](Backup-Restore) |

> **Upload spool:** uploaded files above 500 KiB are spooled under `DATA_DIR/tmp` (created with mode 0700) rather than the system temp directory, which is used only when `DATA_DIR/tmp` is not writable. A small or memory-backed `/tmp` (the Docker tmpfs) does not bound a restore.

### Initial administrator password

When the database holds no user, the first start creates the administrator `INITIAL_ADMIN_USERNAME` with a password from one source. None of these variables is read again once an account exists: remove them after the first start.

| Variable | Default | Description |
|----------|---------|-------------|
| `INITIAL_ADMIN_USERNAME` | `admin` | First administrator's username |
| `INITIAL_ADMIN_EMAIL` | `admin@localhost` | First administrator's email (Docker: `admin@<UCM_FQDN>`) |
| `INITIAL_ADMIN_PASSWORD_FILE` | *(not set)* | Path of a file holding the password (a Docker, Compose or Kubernetes secret), readable by the service user. An unreadable or empty file refuses the start |
| `INITIAL_ADMIN_PASSWORD` | *(not set)* | The password itself. Setting it together with `INITIAL_ADMIN_PASSWORD_FILE` refuses the start |
| `INITIAL_ADMIN_PASSWORD_FORCE_CHANGE` | *(not set)* | `1`: the provided password was drawn by a deployment tool (the Helm chart sets it for the value it generates) and must be changed at first login |

With neither password variable, the first start generates a 24-character password into `DATA_DIR/initial-admin-password` (mode 0600, never logged). That password must be changed at first login, and the change deletes the file. Read it with `sudo cat /opt/ucm/data/initial-admin-password` (DEB/RPM) or `docker exec <container> cat /opt/ucm/data/initial-admin-password`. The Docker image reads `UCM_INITIAL_ADMIN_PASSWORD` and `UCM_INITIAL_ADMIN_PASSWORD_FILE` as well as the unprefixed names; with the Helm chart, set `initialAdminPassword` or let the chart generate one.

### Security

| Variable | Default | Description |
|----------|---------|-------------|
| `SECRET_KEY` | *(auto-generated)* | **Required**. Signs the CSRF tokens of the web interface. Once rotated from Settings → Security with encryption enabled, the key stored in the database signs and this value is the fallback. In HA it must be identical on every node |
| `RATE_LIMIT_ENABLED` | `true` | Enable rate limiting. `true`, `1`, `yes` and `on` (any case) turn it on, and an empty value keeps the default, on |
| `RATE_LIMIT_AUTH_RPM` / `RATE_LIMIT_AUTH_BURST` | `30` / `10` | Per-IP limit on login endpoints (requests per minute / burst); password login is also capped at 5 per minute per IP |
| `RATE_LIMIT_STANDARD_RPM` / `RATE_LIMIT_STANDARD_BURST` | `600` / `100` | Per-IP limit on the API and the endpoints without a rule of their own; a client outside the LAN is also capped at 200 per minute and 2,000 per hour per route |
| `RATE_LIMIT_HEAVY_RPM` / `RATE_LIMIT_HEAVY_BURST` | `60` / `15` | Per-IP limit on costly routes (certificate issuance, CSR signing, the CA endpoints; Smart Import and SSH imports get a fraction of it) |
| `RATE_LIMIT_PROTOCOL_RPM` / `RATE_LIMIT_PROTOCOL_BURST` | `500` / `100` | Per-IP limit on OCSP and CDP; ACME, SCEP and EST get half; the per-route cap for clients outside the LAN applies too |
| `RATE_LIMIT_TRUST_LAN` | `true` | Private (RFC 1918), loopback and link-local client addresses bypass rate limiting. Set `false` to limit them too |
| `RATE_LIMIT_WHITELIST` | `127.0.0.1,::1` | Comma-separated client IPs exempt from these limits (the per-route cap exempts LAN clients instead) |
| `KEY_ENCRYPTION_KEY` | *(not set)* | Fernet key (the KEK) that wraps the data key under which CA and certificate private keys are encrypted, used only when `master.key` does not exist in `UCM_CONFIG_DIR`. It stays the only secret to back up: the data key lives in the database and can be rotated from Settings → Security without changing it. Losing it makes those keys unrecoverable. Required and identical on every node in HA |
| `UCM_DB_ENCRYPTION_KEY` | *(not set)* | Fernet key that encrypts integration secrets (DNS provider, LDAP, SMTP, SSO, webhook, ACME EAB and TSIG, Microsoft CA and HSM credentials, the scheduled backup password). Unset, the key is derived from the machine id (`/etc/machine-id`, or `/opt/ucm/data/.machine-key` when there is none), so the secrets cannot be read on another host. Required and identical on every node in HA. To set it on an instance that already holds secrets, re-encrypt them with `python -m scripts.rewrap_db_key` (see [High Availability](High-Availability)). Generate one with `python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"` and back it up with the KEK |
| `UCM_HSTS_ENABLED` | `true` | `0`/`false` stops sending the HSTS header. When set, it overrides the setting in the web interface, which then shows as locked |
| `UCM_HSTS_MAX_AGE` | `31536000` | HSTS `max-age` in seconds; overrides the web interface setting |
| `UCM_HSTS_INCLUDE_SUBDOMAINS` | `true` | Adds `includeSubDomains` to the HSTS header; overrides the web interface setting. A response served while the database cannot be read carries no HSTS header unless these variables set each setting |
| `UCM_SCEP_ALLOW_NO_CHALLENGE` | *(not set)* | `1` lets a SCEP profile with auto-approval and no challenge password issue certificates to any client. Disables a safety check; for isolated networks only |
| `UCM_ALLOW_RUNTIME_PIP` | *(not set)* | `1` allows the in-app installer of HSM dependencies to run `pip`. Otherwise install them with the system package manager or `/opt/ucm/venv/bin/pip` |
| `UCM_FIPS` | *(not set)* | `1` asks for FIPS mode; UCM refuses to start if the FIPS provider is not active. See [FIPS Mode](FIPS-Mode) |
| `UCM_REQUIRE_DB_ENCRYPTION_KEY` | *(not set)* | Opt-in: refuse to start unless `UCM_DB_ENCRYPTION_KEY` holds a valid explicit key; an invalid key is fatal. Accepts `1`, `true`, `yes`, `on` |
| `UCM_REQUIRE_KEY_ENCRYPTION` | *(not set)* | Opt-in: refuse to start unless private-key encryption is configured (`master.key` file or `KEY_ENCRYPTION_KEY`), so CA/certificate keys are never stored unencrypted; an invalid key is fatal. Same accepted values |
| `UCM_BEHIND_PROXY` | *(not set)* | Set to `1` when UCM runs behind a trusted reverse proxy: enables `X-Forwarded-*` handling (one trusted hop). The headers are honoured only from a peer listed in `UCM_TRUSTED_PROXIES` and dropped from any other peer |
| `UCM_TRUSTED_PROXY_HOPS` | `0` | Number of trusted reverse-proxy hops to honor (takes precedence over `UCM_BEHIND_PROXY`; `0` disables) |
| `UCM_TRUSTED_PROXIES` | loopback | Comma-separated proxy IP addresses or CIDR networks whose `X-Forwarded-*` and client-certificate headers are honoured. Unset: `127.0.0.1` and `::1` only. A proxy on another host must be listed here |
| `UCM_ADMIN_ALLOWED_NETWORKS` | *(not set)* | IP addresses and CIDR networks allowed to reach the web interface and the management API; sets and locks the list of **Settings → Security → Admin access allowlist**. PKI protocols and health checks are not filtered. In HA a change made in the interface reaches every node within seconds. See [Security](Security#admin-access-allowlist-since-2243) |
| `UCM_ADMIN_ALLOWLIST_DISABLE` | *(not set)* | `1` turns the admin allowlist off without deleting it, to recover from a lock-out; restart UCM after setting or removing it |

> **Note:** UCM uses session-based authentication with optional API keys. No package, image or chart generates a JWT secret (`JWT_SECRET_KEY`, `UCM_JWT_SECRET`, `secrets.jwtSecret`); an existing value is ignored and can be deleted.

> **Rate limits changed through the API** (`PUT /api/v2/system/security/rate-limit`) are stored in the database and read again at start, on a single node as in HA, where they reach every node within seconds.

### HTTPS / TLS

| Variable | Default | Description |
|----------|---------|-------------|
| `HTTPS_CERT_PATH` | `DATA_DIR/https_cert.pem` | Path to HTTPS certificate |
| `HTTPS_KEY_PATH` | `DATA_DIR/https_key.pem` | Path to HTTPS private key |
| `HTTPS_AUTO_GENERATE` | `true` | Auto-generate self-signed cert if missing |

A certificate applied or renewed from Settings → HTTPS is served without restarting the service or the container: the TLS listener reloads (in HA, a rolling restart).

### Database

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_PATH` | `DATA_DIR/ucm.db` | SQLite database path |
| `DATABASE_URL` | *(none)* | PostgreSQL URL, **takes precedence** over `DATABASE_PATH`. The database must use the UTF8 encoding: another one (`SQL_ASCII`) is refused at startup |
| `DB_POOL_SIZE` | `5` | Connection pool size (PostgreSQL only) |
| `DB_MAX_OVERFLOW` | `10` | Max overflow connections (PostgreSQL only) |
| `DB_POOL_TIMEOUT` | `30` | Pool timeout in seconds (PostgreSQL only) |
| `DB_POOL_RECYCLE` | `1800` | Recycle connections after 30 min (PostgreSQL only) |
| `UCM_PG_PREPARE_THRESHOLD` | *(psycopg default)* | Executions of a statement on a connection before psycopg 3 prepares it on the server (five by default). `0` (or `none`, `off`, `disable`) turns server-side prepared statements off, for a transaction-mode pooler without them such as older PgBouncer (PostgreSQL only) |

> UCM uses SQLite by default. Set `DATABASE_URL=postgresql://user:pass@host:5432/ucm` for PostgreSQL (13 or later).

> **SQLite runs in WAL mode.** `ucm.db-wal` and `ucm.db-shm` sit beside `ucm.db`, and the last writes may be only in `ucm.db-wal`: a copy by hand takes `ucm.db` and `ucm.db-wal` together, and neither is ever deleted. Keep the database on a local filesystem. A write that meets another one waits up to 5 seconds, then answers 503 with `Retry-After`.

> **Upgrading to 3.0** requires a database last started by 2.254: install 2.254, start it once, then install 3.0. The first 3.0 start copies a 2.254 SQLite database to `ucm.db.2.254-before-3.0` beside it; PostgreSQL gets no copy, take a `pg_dump` first. See [UPGRADE.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/UPGRADE.md).

### Session Storage

| Variable | Default | Description |
|----------|---------|-------------|
| `REDIS_URL` | *(none)* | Redis URL for sessions and WebSocket events (e.g., `redis://host:6379/0`, or `unix://` for a socket); `UCM_REDIS_URL` is read too |
| `SESSION_KEY_PREFIX` | `ucm:session:` | Redis session key prefix |

> Without Redis, sessions are stored on disk on SQLite, and in the database on PostgreSQL, where a session opened on one node is valid on the others; both survive restarts. Real-time events go through the database without Redis, on a single node as in a cluster. Redis is optional: on a single instance it brings nothing, and in an HA cluster it moves the sessions and the WebSocket event relay from PostgreSQL to Redis (see [REDIS.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/REDIS.md)). The DEB and RPM packages and the Docker image include the `redis` Python package it needs.

### SCEP Protocol

SCEP is configured on the SCEP page (**Modules → Protocols → SCEP**) and stored in the database. The `SCEP_*` variables found in older examples (`SCEP_ENABLED`, `SCEP_CA_ID`, `SCEP_CHALLENGE_PASSWORD`, `SCEP_AUTO_APPROVE`, `SCEP_CERT_LIFETIME`, `SCEP_KEY_SIZE`, `SCEP_RENEWAL_DAYS`) never had an effect, `SCEP_ENABLED=false` included; the DEB `ucm.env` does not offer them, and existing lines are ignored.

| Variable | Default | Description |
|----------|---------|-------------|
| `UCM_SCEP_ALLOW_NO_CHALLENGE` | *(unset)* | Set to `1` to allow auto-approval of initial enrollments when no challenge password is configured. Off by default because any anonymous client could then obtain a certificate. See [SCEP Server](SCEP-Server) |

### CORS / Reverse Proxy

| Variable | Default | Description |
|----------|---------|-------------|
| `CORS_EXTRA_ORIGINS` | *(none)* | Comma-separated list of extra allowed origins. An origin written as a wildcard or a pattern is ignored |
| `UCM_BEHIND_PROXY` | *(not set)* | Set to `1` behind a trusted reverse proxy (see Security table above) |
| `UCM_TRUSTED_PROXY_HOPS` | `0` | Number of trusted proxy hops (see Security table above) |

> The origin of the admin Base URL (**Settings → General → Public URL**) is allowed as soon as it is saved, without a restart and on every node, a default port making no difference (`https://host:443` is `https://host`). The WebSocket accepts that origin, the server's own host and `CORS_EXTRA_ORIGINS`, and refuses any other origin with 403 before the upgrade, with a warning in the log. List in `CORS_EXTRA_ORIGINS` only the other origins users reach UCM through. See [FAQ: UCM behind a reverse proxy](FAQ#ucm-behind-a-reverse-proxy) for a full nginx configuration.

> **SAML behind a proxy.** The SAML SP entity ID and ACS URL come from the admin Base URL (Settings → General), else from the `FQDN` setting, and only when neither is set from the address the request arrived with. Set the Base URL to the public URL so that the identity provider always sees the same URLs. See [SSO Authentication](SSO-Authentication#saml-20).

> With the Helm chart (`charts/ucm` in the repository, published as `oci://ghcr.io/neyslim/charts/ucm`), set `proxy.behindProxy` and `proxy.trustedProxies` instead of `extraEnv` entries.

> Without `UCM_BEHIND_PROXY=1` (or `UCM_TRUSTED_PROXY_HOPS` > 0), `X-Forwarded-*` headers are deliberately ignored: otherwise any direct client could spoof its apparent IP in audit logs and bypass rate limiting. Set one of them whenever UCM sits behind nginx, Traefik, or a Kubernetes ingress, and list the proxy in `UCM_TRUSTED_PROXIES` when it does not run on the same host: forwarded headers from a peer outside that list are dropped, so an unlisted proxy sees its own address in the audit log and rate limits.

### Docker-Specific

| Variable | Default | Description |
|----------|---------|-------------|
| `UCM_DOCKER` | `1` in the image | Set by the image; marks a Docker environment (the in-app updater is then disabled) |
| `UCM_FQDN` | `ucm.local` | FQDN used for the generated HTTPS certificate and the initial admin email. Set it to the name clients use |
| `UCM_HTTPS_PORT` | `8443` | Port UCM listens on inside the container; publish the same port on the host |
| `UCM_SECRET_KEY` | *(generated)* | Session signing key; required in HA, where the image refuses to generate it |
| `UCM_HTTPS_CERT` / `UCM_HTTPS_KEY` | *(auto)* | The server certificate and private key as PEM text (not file paths) |
| `UCM_ACCEPT_MAJOR_UPGRADE` | *(unset)* | `3` lets the 3.x image upgrade a database last started by 2.254; unset or any other value, the container stops on such a database before writing anything (exit code 78). The Helm chart sets it; the DEB and RPM packages ignore it. A new or 3.x database ignores it |
| `UCM_BACKUP_ENABLED` | `true` | Copy of the SQLite database taken by the entrypoint before each start; the image refuses to start when the disk lacks room for it. `false` skips the copy |

Image tags: `3` and `3-fips` follow every 3.x stable release and never a later major version; `latest` and `latest-fips` go to the highest stable version published.

### Optional Dependencies: Kerberos (Windows Autoenrollment, Microsoft CA)

The Kerberos/SPNEGO binding of the Windows autoenrollment endpoints (XCEP/WSTEP) and the Kerberos authentication of a Microsoft CA connection go through python-gssapi, from `pyspnego[kerberos]`. The standard and `-fips` Docker images ship it, so a container needs only a keytab per Windows enrollment profile. On a DEB or RPM install, install it in `/opt/ucm/venv` (`/opt/ucm/venv/bin/pip install pyspnego[kerberos]`, with the system Kerberos development libraries at build time); a package upgrade installs it in place of a `requests-kerberos` or `pykerberos` added by hand to a 2.x venv. Without it UCM does not advertise the Kerberos binding: the username/password and certificate-renewal bindings work with no extra dependency. In 3.0 each Windows enrollment profile holds its own keytab, uploaded in its editor (**Settings → Windows Autoenrollment**). See [Windows Autoenrollment](Windows-Autoenrollment) for setup details.

### Gunicorn (Advanced)

| Variable | Default | Description |
|----------|---------|-------------|
| `UCM_BASE_PATH` | `/opt/ucm` | Base installation path |
| `ACCESS_LOG` | `/var/log/ucm/access.log` | Access log file (stdout in Docker) |
| `ERROR_LOG` | `/var/log/ucm/error.log` | Error log file (stdout in Docker) |
| `UCM_WORKER_TIMEOUT` | `120` | Worker timeout, see [Core Settings](#core-settings) |

> **Note:** the Gunicorn worker count is fixed at `1` in `gunicorn_config.py`: a single gevent worker per node is required for WebSocket broadcast. It is not configurable via environment variable; to scale out, run several nodes in [High Availability](High-Availability). The master also runs the scheduled tasks in a separate process (see [Architecture](Architecture#scheduler-process)).

---

## Features (Toggle via Settings UI)

These features are enabled/disabled from their own pages in the web UI (ACME, SCEP, CRL / OCSP, Settings → SMTP), not via environment variables:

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

Configure email delivery under **Settings → SMTP** (group *Notifications and automation*):

| Setting | Description |
|---------|-------------|
| SMTP Server | Mail server hostname |
| Port | Mail server port (587 for STARTTLS, 465 for implicit TLS, 25) |
| Encryption | STARTTLS, Implicit TLS, or None (not advised) |
| Authentication method | Password, OAuth2 (XOAUTH2, with **Save & Authorize** to grant consent) or None (local relay) |
| SMTP Username / SMTP Password | SMTP authentication credentials |
| Sender | Sender email for all notifications |
| Email format | HTML, Plain text, or Both |
| Test recipient | Address of the test message |

**Test sending by SMTP** sends a message through the saved relay (save your changes first) and shows the result beside the button. Choosing *None* after OAuth2 erases the saved OAuth2 client secret, client ID and refresh token.

### Email Template Editor

Customize notification emails with the built-in editor:

1. Go to **Settings → SMTP → Email Template** and click **Edit Template**
2. A dialog opens with the **Template format** (HTML or Plain Text), the HTML source and its live preview
3. Template variables: `{{title}}`, `{{content}}`, `{{datetime}}`, `{{instance_url}}`, `{{logo}}`, `{{title_color}}`
4. **Save** to apply, **Reset to Default** to restore the UCM default

The editor needs a desktop screen.

### Expiry Alerts

Enable automatic certificate expiry notifications (**Settings → SMTP → Expiry Alerts**):

- **Enable certificate expiry email alerts**, then select the **Alert Days Before Expiry**: 90d, 60d, 30d, 14d, 7d, 3d, 1d
- **Alert Recipients**: one or more addresses separated by commas
- Each threshold fires once per validity period; revoked certificates are skipped unless **Include revoked certificates** is on
- **Skip certificates issued over ACME** leaves out what ACME clients renew themselves
- **Check Now** runs an immediate scan
- Requires SMTP to be configured and at least one alert recipient. In HA the alerts are sent once, by the elected node

---

See [System-Config](System-Config) for web UI configuration.
