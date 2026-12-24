# Architecture

**Version:** 3.9

Ultimate Certificate Manager (UCM) is a self-hosted PKI platform with integrated ACME, SCEP, EST, OCSP, TSA and Windows enrollment (MS-XCEP/MS-WSTEP) servers, built on Flask and React. It runs as a single node or, since UCM 3.0, as several nodes sharing one PostgreSQL database.

---

## System Overview

A node is one deployment (Python backend + compiled React SPA) served over HTTPS by Gunicorn with one gevent worker, beside a scheduler process. It supports mTLS, WebSocket real-time events, and multiple PKI protocols out of the box.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Browser / API Client                                │
│   React 19 SPA (Vite)          REST /api/v2/*          ACME / SCEP / EST   │
└────────────────┬──────────────────────┬──────────────────────┬──────────────┘
                 │  HTTPS :8443         │                      │
┌────────────────▼──────────────────────▼──────────────────────▼──────────────┐
│                 Gunicorn + MTLSGeventWebSocketWorker                        │
│  ┌───────────┐  ┌───────────┐  ┌──────────┐  ┌──────────┐  ┌───────────┐  │
│  │  SSL/TLS  │  │   mTLS    │  │   CORS   │  │  Rate    │  │  CSRF     │  │
│  │  Context  │  │Middleware │  │  Policy  │  │ Limiter  │  │  Guard    │  │
│  └───────────┘  └───────────┘  └──────────┘  └──────────┘  └───────────┘  │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                    Flask Application (app.py)                        │   │
│  │  ┌─────────────────────────────────────────────────────────────┐    │   │
│  │  │                  Authentication Layer                       │    │   │
│  │  │  Password │ mTLS │ WebAuthn │ TOTP │ LDAP │ SSO/SAML/OAuth │    │   │
│  │  └─────────────────────────────────────────────────────────────┘    │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐               │   │
│  │  │ REST API │ │ WebSocket│ │ Protocol │ │ Services │               │   │
│  │  │ 49 BPs   │ │ SocketIO │ │ Handlers │ │ 100+ mod │               │   │
│  │  │/api/v2/* │ │ events   │ │ACME/SCEP │ │ CA, cert │               │   │
│  │  │          │ │          │ │EST/OCSP  │ │ audit... │               │   │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘               │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌──────────────────────────┐   ┌──────────────────────────────────────┐   │
│  │  Scheduler process       │   │  Data Layer (SQLAlchemy models)      │   │
│  │  scheduled tasks,        │   │  SQLite in WAL (default)             │   │
│  │  background jobs         │   │  PostgreSQL (DATABASE_URL, HA)       │   │
│  └──────────────────────────┘   └──────────────────────────────────────┘   │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │  Storage: DATA_DIR (/opt/ucm/data): ucm.db, certs/, crl/, backups/   │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
         │                                          │
┌────────▼─────────┐                     ┌──────────▼───────────────┐
│   ucm-watcher    │                     │   Session Store          │
│  systemd path    │                     │  files (SQLite),         │
│  signal-file     │                     │  database (PostgreSQL),  │
│  restart/update  │                     │  or Redis (REDIS_URL)    │
└──────────────────┘                     └──────────────────────────┘
```

---

## Technology Stack

| Layer | Technology | Version / Notes |
|-------|-----------|-----------------|
| **Web server** | Gunicorn + gevent | Custom `MTLSGeventWebSocketWorker` for mTLS + WebSocket |
| **Backend** | Flask 3.x | Blueprint architecture, SQLAlchemy models |
| **Frontend** | React 19 + Vite 8 | React Router 8, Tailwind CSS 4, Radix UI primitives, the Atelier design system (`src/components/atelier`) |
| **Database** | SQLite in WAL mode (default) | PostgreSQL 13+ via `DATABASE_URL`, required in HA |
| **Sessions** | Files on SQLite, the database on PostgreSQL | Redis via `REDIS_URL` |
| **WebSocket** | Flask-SocketIO | gevent async, Socket.IO 4.x client; relayed between processes and nodes through the database, or Redis |
| **Crypto** | `cryptography` + `pyOpenSSL` | RSA, ECDSA, EdDSA, ML-DSA, PKCS#12; FIPS image on the OpenSSL FIPS Provider 3.5.9 (CMVP #5586) |
| **i18n** | i18next | 10 interface languages; built-in help in 5 |
| **Packaging** | DEB, RPM, Docker, Helm | Multi-arch (amd64/arm64) images, standard and `-fips`; Helm chart at `oci://ghcr.io/neyslim/charts/ucm`; a CycloneDX SBOM per deliverable |
| **Icons** | Phosphor Icons | `@phosphor-icons/react` |
| **Fonts** | IBM Plex Sans | Shipped with their SIL Open Font License texts |
| **Notifications** | Sonner | Passing messages |

---

## Backend

### Application Entry Point (`app.py`)

The `create_app()` factory:

1. Loads configuration from `config/settings.py` (env-var overrides, `ucm.env` read from `UCM_CONFIG_DIR`)
2. Auto-generates a self-signed HTTPS certificate if none exists
3. Runs the schema migrations from `backend/migrations/` under a lock (in HA, a PostgreSQL advisory lock, so one node migrates at a time)
4. Creates the first administrator when the database holds no user (see [Configuration](Configuration#initial-administrator-password))
5. Registers the scheduled tasks (CRL regeneration, expiry alerts, audit cleanup...). Under Gunicorn they run in the [scheduler process](#scheduler-process); under the development server, in a thread of the application
6. Initialises Flask-SocketIO (gevent async mode)

### Gunicorn Configuration (`gunicorn_config.py`)

| Setting | Value |
|---------|-------|
| Bind | `0.0.0.0:8443` (env `HOST`, `HTTPS_PORT`) |
| Workers | 1 (fixed; WebSocket broadcast needs a single worker per node) |
| Worker class | `workers.MTLSGeventWebSocketWorker` |
| Worker connections | 1 000 |
| Timeout | 120 s (`UCM_WORKER_TIMEOUT`, 30 to 3600) |
| Keep-alive | 5 s |
| SSL | Mandatory: cert/key from `DATA_DIR`; in HA written from the database before the socket opens |
| mTLS | Dynamic: reads `mtls_enabled`, `mtls_trusted_ca_id` from DB |
| Preload | `preload_app = True` (DB init once in master) |
| Reload | `SIGHUP` to the master replaces the worker, which loads the new TLS files: a renewed HTTPS certificate is served without a restart |
| Scheduler | `scheduler_main` process, started by the master once it is ready |

The custom worker class extends `GeventWebSocketWorker` with a `ssl_context()` that uses ctypes/OpenSSL to send the correct CA names in the TLS CertificateRequest message.

### Scheduler process

Under Gunicorn the scheduled tasks run in a process of their own, `scheduler_main`, which the master starts once it is ready; the master and the web worker only register the tasks. A task that holds the CPU or a database connection for minutes delays no request and no worker heartbeat.

- **Supervision**: the master restarts the process when it exits, after 1 second, doubling up to 60 seconds while it keeps failing; a process that ran for 60 seconds resets the delay. A reload (`SIGHUP`) restarts it with the new code and configuration. On stop it gets `SIGTERM`, and the running task has Gunicorn's graceful timeout (30 seconds by default) before the process is killed.
- **One loop per host**: only the process holding `scheduler.lock` in `DATA_DIR` runs the loop (an `flock`, freed by the kernel when its holder dies).
- **One leader per cluster (HA)**: with `UCM_HA=1`, one node at a time runs the tasks, the one whose scheduler process holds a PostgreSQL advisory lock on a dedicated connection. Another node takes over within seconds when that connection drops, or about a minute after the leader's host vanishes. Each node heartbeats in `cluster_nodes`; a node whose `UCM_NODE_ID` a live node already uses refuses to start.
- **Published state**: after each pass (every 60 seconds) the scheduler publishes every task's status, to `scheduler_state.json` in `DATA_DIR` and, in HA, to the database (`scheduler.state`). **Settings → Scheduler** and the Prometheus metrics read it, and report it as stale once it is older than two passes (see [Monitoring](Monitoring)).
- **Run now** asks the scheduler (in HA, the leader) to run the task and waits up to 30 seconds for the result; past that, the answer says the task has started and is still running.
- **Background jobs**: backups, restores and the audit chain verification run in the scheduler process too. Their route waits at most 25 seconds, then answers `202` with a job to follow at `/api/v2/system/jobs/<id>`.
- **Memory**: the process adds about 150 MB (proportional set size at rest).

### Middleware Pipeline

Request processing order:

```
→ ProxyFix (X-Forwarded-* headers, from trusted proxies only)
  → Admin access allowlist (web interface and management API)
    → CORS (admin Base URL origin, CORS_EXTRA_ORIGINS)
      → Rate Limiter (200/min, 2 000/hour default per route outside the LAN)
        → Session Middleware (files, database or Redis)
          → mTLS Middleware (client-cert auto-login)
            → CSRF Guard (X-CSRF-Token header)
              → Security Headers (HSTS, CSP, X-Frame-Options)
                → Route Handler
```

A locked session answers `401` `urn:ucm:problem:session-locked` on every route until its own account unlocks it. During a restore, or an HA cluster maintenance, every write answers `503` with `Retry-After`, while reads, OCSP, CRLs and health checks are served.

### API Routes: Blueprints

All API routes are under `/api/v2`, in 49 blueprints. Authentication via `@require_auth(['action:resource'])`. The main ones:

| Blueprint | Prefix | Purpose |
|-----------|--------|---------|
| `auth_bp` | `/auth/` | Login, logout, session check (`/auth/verify`), session lock (`/auth/lock`) |
| `auth_methods_bp` | `/auth/` | Login methods: `/auth/methods`, `/auth/login/*` (password, mTLS, WebAuthn, 2FA), and unlock (`/auth/unlock/*`) |
| `account_bp` | `/account/` | User profile, password change, API keys |
| `cas_bp` | `/cas/` | CA lifecycle management, cross-certificates, parent confirmation |
| `certificates_bp` | `/certificates/` | Certificate CRUD, export, revoke, comment, lift of a local revocation |
| `csrs_bp` | `/csrs/` | Certificate signing requests |
| `crl_bp` | `/crl/` | CRL generation & management |
| `acme_bp` | `/acme/` | ACME server accounts & orders |
| `acme_client_bp` | `/acme/client/` | ACME client configuration |
| `acme_domains_bp`, `acme_local_domains_bp` | `/acme/domains/`, `/acme/local-domains/` | ACME domain configuration |
| `scep_bp` | `/scep/` | SCEP profiles, requests and challenges |
| `est_bp` | `/est/` | EST configuration |
| `tsa_bp` | `/tsa/` | Time stamping authority |
| `windows_profiles_bp` | `/windows-profiles/` | Windows enrollment profiles (one per realm), their keytabs and shared settings |
| `ad_connectors_bp` | `/ad-connectors/` | Active Directory connectors, one per forest or domain |
| `msca_bp` | `/microsoft-cas/` | Microsoft AD CS connections |
| `templates_bp` | `/templates/` | Certificate templates |
| `truststore_bp` | `/truststore/` | Trusted CA store |
| `users_bp`, `groups_bp`, `rbac_bp` | `/users/`, `/groups/`, `/rbac/` | Users, groups, roles & permissions |
| `policies_bp` | `/policies/` | Certificate policies and approvals |
| `key_recovery_bp` | `/key-recovery/` | Key recovery requests |
| `reports_bp` | `/reports/` | Reporting & analytics |
| `settings_bp` | `/settings/` | System settings, backup schedule |
| `system_bp` | `/system/` | System info, updates, backups, jobs, maintenance, service status |
| `dashboard_bp`, `dashboard_overview_bp` | `/dashboard/` | Statistics and the Overview aggregates (`queue`, `health`, `compliance`, `issuance`, `expirations`, `revocation`) |
| `audit_bp` | `/audit/` | Audit log queries, verification |
| `webhooks_bp` | `/webhooks/` | Webhook management |
| `deploy_bp` | `/deploy/` | Deploy targets, bindings and deliveries |
| `discovery_bp` | `/discovery/` | Certificate discovery |
| `ssh_cas_bp`, `ssh_certificates_bp` | `/ssh/` | SSH CAs and certificates |
| `sso_bp` | `/sso/` | SSO / SAML / OAuth2 config |
| `hsm_bp` | `/hsm/` | HSM integration |
| `webauthn_bp`, `mtls_bp` | `/webauthn/`, `/mtls/` | WebAuthn credentials, mTLS configuration |
| `tools_bp`, `search_bp` | `/tools/`, `/search/` | Utility tools (decode, lint, convert), global search |
| `dns_providers_bp` | `/dns-providers/` | DNS provider config (ACME DNS-01) |
| `user_certificates_bp` | `/user-certificates/` | Self-service certificates |
| `smart_import_bp`, `import_opnsense_bp` | `/smart-import/`, `/import/opnsense/` | Multi-format import, OPNsense import |
| `database_bp` | `/database/` | Database backend switch |
| `websocket_bp` | `/websocket/` | WebSocket management |

The single-row routes of 2.x `/xcep/config`, `/wstep/config`, `/kerberos/config`, `/kerberos/keytab` and `/ad-connector` are gone since 3.0.

### Services Layer (`services/`)

More than 100 service modules and packages encapsulate business logic, among them:

| Service | Responsibility |
|---------|---------------|
| `ca_service`, `ca/` | CA creation, signing, chain building |
| `cert_service`, `cert/` | Certificate issue, renew, revoke, export |
| `crl_service`, `ocsp_service` | CRL generation & publishing, OCSP response signing |
| `scep/`, `xcep/`, `wstep/`, `kerberos/`, `windows_profiles/` | Enrollment protocols and Windows enrollment profiles |
| `acme/` | Full ACME server implementation and ACME client |
| `audit_service`, `audit/` | Audit log write & query, hash chain |
| `backup/`, `jobs/` | Streamed backup & restore, background jobs |
| `scheduler_service`, `scheduler_leader` | Task scheduler and, in HA, leader election |
| `cluster_commands`, `cluster_maintenance` | Settings and restarts propagated to every node, cluster maintenance during a restore |
| `ws_relay` | WebSocket events relayed through the database without Redis |
| `dashboard_aggregates` | Overview figures computed in SQL |
| `hsm/` | HSM key management (PKCS#11, cloud KMS, OpenBao) |
| `ssh_ca_service`, `ssh_cert/`, `ssh_krl_service` | SSH CAs, certificates and KRL |
| `webhook_service`, `email_service`, `notification/` | Webhooks and e-mail notifications |
| `deploy/` | Deploy hooks (SSH/SFTP, HTTP API) |

### WebSocket (`websocket/`)

Flask-SocketIO with gevent async mode. Connection path: `/socket.io`. The handshake checks the `Origin` header: the admin Base URL, the server's own host and `CORS_EXTRA_ORIGINS` are accepted, any other origin gets 403 before the upgrade.

**Event types** (`websocket/event_types.py`, 39 constants):

| Category | Events |
|----------|--------|
| Certificates | `certificate.issued`, `revoked`, `unheld`, `expiring`, `renewed`, `deleted`, `binding_left_behind` |
| CAs | `ca.created`, `updated`, `deleted`, `revoked` |
| CRL | `crl.regenerated`, `published` |
| Users and groups | `user.login`, `logout`, `created`, `updated`, `deleted`; `group.created`, `updated`, `deleted` |
| System | `system.alert`, `backup`, `restore`; `audit.critical` |
| Protocols | `acme.order.completed`, `scep.enrollment`, `ocsp.request` |
| Discovery | `discovery.scan_started`, `scan_progress`, `scan_complete`, `new_certificate`, `cert_changed` |
| SSH | `ssh_ca.created`, `updated`, `deleted`; `ssh_certificate.issued`, `revoked`, `deleted` |

Some constants are declared but not emitted, for example `certificate.expiring`, `ca.revoked` (a CA revocation emits `ca.updated`), `crl.published`, `user.login`, `user.updated`, `system.backup`, `system.restore`, `acme.order.completed`, `scep.enrollment` and `ocsp.request`.

`discovery.scan_complete` is also sent when a scan fails or is lost to a restart (since 3.8, [#496](https://github.com/NeySlim/ultimate-ca-manager/issues/496)): its `summary.status` is `completed` or `failed`.

Each event is sent as a single `event` message `{type, data, timestamp}` to scope rooms (`scope:*`) that a connection joins according to its permissions, or to one user. Events born in the scheduler process (an automatic renewal, for instance), or on another HA node, reach the browsers through the `websocket_relay` table (woken by a PostgreSQL `NOTIFY` within a second), or through Redis when `REDIS_URL` is set. Each node checks every socket against its session about once a minute, and any end of a session (sign-out, lock, password change, restore) closes its sockets on every node at once.

---

## Frontend

### Build Toolchain

| Tool | Purpose |
|------|---------|
| **Vite 8** | Dev server (port 5173, proxy to :8443) + production build |
| **Tailwind CSS 4** | Utility-first styling, beside the CSS of the Atelier design system and its seven theme families |
| **Radix UI** | Accessible primitives (Dialog, Select, Tabs, Tooltip, Switch, etc.) |
| **React Router 8** | Client-side routing with lazy loading |

No manual chunk groups: Vite splits the bundle per lazily loaded page. The Overview charts are drawn in SVG by the console itself.
Build output: `frontend/dist/`, served as static files by Flask. The guide (`/guide/<chapter>`) is also rendered on the server, in the account's language, so it reads before the scripts load.

### Console

Since 3.0 the console has a **top bar** (Overview, Certificates, Authorities, Activity, up to three pinned modules, the **Modules** menu in four groups, search with Ctrl K, notification bell, help, theme and account menus) and a **status bar** fed by `/health` (version, HA node, live connection, what is pending or running). Every module is a list whose objects open in the **inspector**, a dock under or beside the list that keeps the open objects across pages and in the address (`?item=`, `?section=`). Detail windows can be detached, and two to four certificates compared side by side. The 2.x shell (sidebar, grid dashboard, floating detail windows) is removed.

### Pages

Modules are declared once in `src/navigation/registry.js` (path, menu group, guard), which builds the routes, the Modules menu and the search.

| Group | Page | Route | Guard |
|-------|------|-------|-------|
| (main bar) | Overview | `/` | *(any authenticated)* |
| PKI | Certificates | `/certificates` | *(any authenticated; the API checks `read:certificates`)* |
| PKI | Authorities | `/cas` | *(any authenticated; the API checks `read:cas`)* |
| PKI | CSRs | `/csrs` | *(any authenticated)* |
| PKI | Templates | `/templates` | *(any authenticated)* |
| PKI | Trust Store | `/truststore` | `read:truststore` |
| PKI | Certificate Tools | `/tools` | *(any authenticated)* |
| PKI | User Certificates | `/user-certificates` | `read:user_certificates` |
| Protocols | ACME | `/acme` | `read:acme` |
| Protocols | SCEP | `/scep-config` | `read:scep` |
| Protocols | EST | `/est-config` | `read:est` |
| Protocols | TSA | `/tsa-config` | `read:settings` |
| Protocols | CRL / OCSP | `/crl-ocsp` | `read:crl` |
| Governance | Policies | `/policies` | `read:policies` |
| Governance | Approvals | `/approvals` | `read:approvals` |
| Governance | Key Recovery | `/key-recovery` | `read:key_recovery` |
| Governance | Reports | `/reports` | `read:audit` |
| Governance | Discovery | `/discovery` | `read:certificates` |
| Administration | SSH CAs / SSH Certificates / SSH Hosts | `/ssh/cas`, `/ssh/certificates`, `/ssh/hosts` | `read:ssh_cas`, `read:ssh`, `read:ssh` |
| Administration | Operations | `/operations` | admin (`AdminRoute`) |
| Administration | Users & Groups | `/users` | admin (`AdminRoute`) |
| Administration | RBAC | `/rbac` | admin (`AdminRoute`) |
| Administration | HSM | `/hsm` | `read:hsm` |
| Administration | Activity (Audit Logs) | `/audit` | `read:audit` |
| Administration | System Logs | `/logs` | admin (`AdminRoute`) |
| Administration | Settings | `/settings` | admin (`AdminRoute`) |
| (account menu) | My Account | `/account` | *(any authenticated)* |
| | Guide | `/guide`, `/guide/<chapter>` | *(any authenticated)* |
| | Login, Forgot Password, Reset Password | `/login`, `/forgot-password`, `/reset-password` | *(public)* |

Route guards: `ProtectedRoute`, `AdminRoute`, `PermissionRoute`.
All pages lazy-loaded via `lazyWithRetry()` (handles chunk reload on version updates).

### State Management

Five React Context providers (no Redux):

| Context | Scope |
|---------|-------|
| `AuthContext` | User, role, permissions, session, CSRF token, session lock |
| `ThemeContext` | Theme family (Atelier, Aurore, Sunset, Métal, Verre, Encre, Phosphore) and mode (dark, light, system) |
| `NotificationContext` | Passing messages (via Sonner) |
| `MobileContext` | Responsive breakpoints, device detection |
| `InspectorContext` | Objects open in the inspector dock |

### Services Layer (`services/`)

43 service files: thin wrappers over `apiClient` (custom fetch-based, **not** Axios), from `account` and `acme` to `windowsProfiles`, all exported from the `services/index.js` barrel.

### Key Hooks

| Hook | Purpose |
|------|---------|
| `useWebSocket` | Socket.IO event subscription with auto-reconnect |
| `useServiceReconnect` | `waitForRestart()` after service restarts |
| `usePermission` | `hasPermission()`, `canWrite()`, `canDelete()`, `isAdmin()` |
| `useJob` | Follows a background job (backup, restore, audit verification) |
| `useFavorites` | Bookmark resources |
| `useRecentHistory` | Recent navigation tracking |

### Internationalization

10 languages:

| Code | Language | Built-in help |
|------|----------|---------------|
| `en` | English | yes |
| `fr` | French | yes |
| `de` | German | English |
| `es` | Spanish | yes |
| `it` | Italian | English |
| `pt` | Portuguese | English |
| `uk` | Ukrainian | English |
| `ru` | Russian | yes |
| `zh` | Chinese | yes |
| `ja` | Japanese | English |

All strings use `t()` from `react-i18next`, with real plural forms in every language. Interpolation variables are always English (`{{count}}`, `{{name}}`). Browser language detection with localStorage persistence, English fallback; the page's `lang` attribute follows the interface language.

---

## Database

### Engine

- **Default**: SQLite at `/opt/ucm/data/ucm.db`, in WAL mode (`ucm.db-wal` and `ucm.db-shm` beside it). A write that meets another one waits up to 5 seconds without holding the web worker, then answers 503 with `Retry-After`
- **Alternative**: PostgreSQL 13+ via `DATABASE_URL` (UTF8 encoding required); required in HA
- **Access**: SQLAlchemy models (Flask-SQLAlchemy), on SQLite or PostgreSQL
- **Multi-worker and multi-node safety**: a lock during migrations and the initial table creation (a file lock, or a PostgreSQL advisory lock)

### Migrations

UCM 3.0 starts from 2.254. Its whole upgrade is migration `300_upgrade_from_2_254` (with its steps in `migrations/_from_2_254/`), run in one transaction on PostgreSQL and step by step on SQLite; later migrations are numbered from 301. `migration_runner.py` runs them at startup and records each applied one in the `_migrations` table. A fresh database is built by `db.create_all()` and every migration is marked applied. A database that is not fresh starts only when its registry holds `300_upgrade_from_2_254` or every migration of 2.254: an older database, or one without registry, is refused before anything is written, with what to do.

Each migration sets `pg_compatible = True` and exposes `upgrade(conn)`. One that removes or narrows what the previous release uses declares `requires_full_stop`, and a rolling update refuses it (see [Contributing](Contributing#migrations)).

### Key Tables

| Table | Purpose |
|-------|---------|
| `users` | User accounts, password hashes, roles |
| `groups`, `group_members` | User groups |
| `pro_custom_roles`, `pro_role_permissions` | Custom RBAC roles |
| `certificates` | Certificates and pending CSRs: metadata, PEM, status, encrypted private key, comment, Windows profile |
| `certificate_authorities` | CA hierarchy, config and encrypted private key |
| `certificate_templates` | Issuance templates |
| `acme_accounts`, `acme_orders`, `acme_authorizations` | ACME state |
| `acme_client_accounts`, `acme_client_orders`, `acme_domains` | ACME client management |
| `scep_profiles` | SCEP enrollment profiles |
| `windows_enrollment_profiles`, `ad_connector_config` | Windows enrollment profiles and Active Directory connectors |
| `trusted_certificates` | External trust store |
| `audit_logs` | Hash-chained audit trail |
| `api_keys` | Hashed API keys |
| `webauthn_credentials` | FIDO2 credentials |
| `webhook_endpoints`, `webhook_deliveries` | Webhook configuration & history |
| `system_config` | Key-value system settings |
| `certificate_policies`, `approval_requests` | Certificate policies & approvals |
| `hsm_keys` | HSM-managed key references |
| `pro_sso_providers` | SSO/SAML/OAuth2 provider config (one per type) |
| `flask_sessions` | Server-side sessions on PostgreSQL without Redis |
| `cluster_nodes`, `cluster_commands` | HA node registry and heartbeats, commands every node applies |
| `websocket_relay` | WebSocket events relayed between processes and nodes |

---

## Authentication & Authorization

### Authentication Methods

| Method | Mechanism | Notes |
|--------|-----------|-------|
| **Password** | PBKDF2-HMAC-SHA256 salted hash (600,000 iterations) | Account lockout after N failures, each attempt counted in the database before its password is checked; a locked account gets the same 401 "Invalid credentials" as a wrong password |
| **mTLS** | Client certificate auto-login | DN-to-user mapping, Gunicorn-level SSL |
| **WebAuthn / FIDO2** | Public-key challenge-response | Multiple authenticators per user |
| **TOTP 2FA** | Time-based one-time password | Optional second factor (a WebAuthn key can be the second factor) |
| **LDAP** | Bind authentication | External directory, nested groups on Active Directory |
| **SSO / OAuth2** | Authorization code flow | External IdP, Microsoft Entra multi-tenant |
| **SAML** | SP-initiated SSO | Enterprise federation |
| **API Key** | `X-API-Key` header, or `Authorization: Bearer ucm_ak_...` | SHA-256 hash stored, scoped permissions |

**Priority**: API Key → Session Cookie → mTLS auto-login. An account may be opened by several SSO providers, which an administrator attaches one by one.

### Session Management

- **Transport**: HTTPS-only, HttpOnly, SameSite=Lax cookies
- **Storage**: files on SQLite, the `flask_sessions` table on PostgreSQL (shared by every node), Redis when `REDIS_URL` is set
- **Lifetime**: 8 hours of inactivity and 24 hours absolute by default (`session_timeout` in Settings → General, `session_max_lifetime` in Settings → Security). At the end of the inactivity timeout the screen locks. A login issues a new session identifier
- **Lock**: *Lock* in the account menu or Alt+Shift+L locks the session at once (`POST /api/v2/auth/lock`); a locked session stays locked on the server until its own account unlocks it
- **CSRF**: token returned by every login response, sent back in the `X-CSRF-Token` header on state-changing requests (API-key requests are exempt). `SECRET_KEY` signs it, and can be rotated from Settings → Security without logging anybody out
- **Restore**: a restore signs out every session begun before it, on every store and every node

### RBAC

**5 system roles + custom roles:**

| Role | Scope |
|------|-------|
| `admin` | `['*']`: full access |
| `operator` | 44 permissions: PKI read + write |
| `auditor` | 24 permissions: read + audit access |
| `viewer` | 11 permissions: read-only |
| `none` | No access: no permission of its own |
| *(custom)* | Added to the built-in role; can inherit from a custom role or, since 3.12, from `operator`, `auditor` or `viewer`; cannot grant the permissions kept for administrators |

Every built-in role except No access holds `read:dashboard`, the scope of the Overview aggregates, which can also be granted to groups.

**Effective permissions**: built-in role ∪ custom role (and the roles it inherits from) ∪ groups.

**Permission format**: `action:resource`

| Action | HTTP Methods |
|--------|-------------|
| `read` | GET |
| `write` | POST, PUT, PATCH |
| `delete` | DELETE |
| `admin` | Admin-only operations |
| `export` | Export operations (for example `export:audit` for report downloads) |

Enforced server-side by `@require_auth(['action:resource'])` decorator.
Enforced client-side by `usePermission()` hook and `PermissionRoute` guard; the console shows permissions as a named grid.

---

## Service Management

### Process Model

```
systemd
  └─ ucm.service
       └─ Gunicorn master (preload_app)
            ├─ Worker (gevent + WebSocket, one only)
            └─ Scheduler process (scheduled tasks, background jobs)

  └─ ucm-watcher.path          ← watches DATA_DIR/.restart_requested and .update_pending
       └─ ucm-watcher.service  ← runs: systemctl restart ucm, or the update
```

The DEB and RPM packages install the same unit. A database the release refuses, or a failed upgrade, stops the service with exit code 78, which the unit does not restart (`RestartPreventExitStatus=78`); a crash while it runs restarts it, at most 5 times in 5 minutes.

### Restart Mechanism

Backend writes a signal file (`DATA_DIR/.restart_requested`) instead of calling `systemctl` directly (which would kill itself mid-request).

1. Backend: `restart_service()` → creates signal file
2. systemd: `ucm-watcher.path` detects file → triggers `ucm-watcher.service`
3. systemd: `ucm-watcher.service` → `systemctl restart ucm`
4. Frontend: `waitForRestart()` polls `/health` until service is back

In HA a restart is a rolling restart: each node restarts in turn, in `UCM_NODE_ID` order, once the nodes before it are back. In Docker there is no ucm-watcher: the container stops cleanly and its orchestrator starts it again (restart policy `always` or `unless-stopped`).

### Health Check

```
GET /health        →  { "status": "ok", "version": "3.0", "ha": false, "node_id": "...", "leader": true, ... }
GET /health/ready  →  200 when the node can serve, 503 otherwise (safe mode in HA, maintenance, node not registered)
GET /health/live   →  200 while the process answers; reads nothing from the database
```

No authentication required. Used by load balancers, the Helm chart's probes (readiness on `/health/ready`, liveness and startup on `/health/live`), Docker health checks, the status bar and the frontend reconnect loop. In HA, `/health` adds `cluster` (leader, nodes, stale nodes) and `maintenance`.

---

## Protocol Endpoints

All protocol endpoints are **public** (no session auth): they implement their own authentication as defined by each RFC. A policy that requires approval holds ACME, EST, SCEP and WSTEP requests in the approval queue, each client being told so in its protocol's terms.

| Protocol | RFC | Endpoint | Handler |
|----------|-----|----------|---------|
| **ACME** | RFC 8555 | `/acme/*` | `api/acme/` |
| **SCEP** | RFC 8894 | `/scep/pkiclient.exe`, `/scep/<profile>/pkiclient.exe` | `api/scep_protocol.py` |
| **EST** | RFC 7030 | `/.well-known/est/*` | `api/est_protocol.py` |
| **XCEP** | MS-XCEP | `/ADPolicyProvider_CEP_*/service.svc` | `api/xcep_protocol.py` |
| **WSTEP** | MS-WSTEP | `/ADCertificateService_CES_*/service.svc` | `api/wstep_protocol.py` |
| **OCSP** | RFC 6960 | `/ocsp` | `api/ocsp_routes.py` |
| **CRL / CDP** | RFC 5280 | `/cdp/<ca_id>.crl` | `api/cdp_routes.py` |
| **AIA** | RFC 5280 | `/ca/<ca_refid>.cer` | `api/aia_routes.py` |
| **TSA** | RFC 3161 | `/tsa` | `api/tsa_protocol.py` |

### ACME Server

Full RFC 8555 implementation with proxy mode for external CAs:

```
/acme/directory           → Service discovery
/acme/new-nonce           → Nonce generation
/acme/new-account         → Account registration (JWK)
/acme/new-order           → Order creation
/acme/authz/{id}          → Authorization details
/acme/challenge/{id}      → Challenge validation
/acme/order/{id}/finalize → CSR submission
/acme/cert/{id}           → Certificate download
/acme/revoke-cert         → Certificate revocation
```

Challenge types: **HTTP-01**, **DNS-01**, **TLS-ALPN-01**, and **dns-persist-01** when enabled.

### SCEP Server

```
GET  /scep/pkiclient.exe?operation=GetCACert
GET  /scep/pkiclient.exe?operation=GetCACaps
POST /scep/pkiclient.exe?operation=PKIOperation
```

### EST Server (RFC 7030)

```
GET  /.well-known/est/cacerts          → CA certificates
POST /.well-known/est/simpleenroll     → Enrollment
POST /.well-known/est/simplereenroll   → Re-enrollment
GET  /.well-known/est/csrattrs         → CSR attributes
POST /.well-known/est/serverkeygen     → Server-side key generation (Full CMC is not offered)
```

### Windows Autoenrollment (MS-XCEP / MS-WSTEP)

SOAP endpoints mirroring real AD CS CEP/CES naming, one per authentication binding; since 3.0 a Kerberos request is served by the Windows enrollment profile of its principal's realm. See [Windows Autoenrollment](Windows-Autoenrollment):

```
POST /ADPolicyProvider_CEP_UsernamePassword/service.svc    → GetPolicies (WS-Security UsernameToken)
POST /ADPolicyProvider_CEP_Kerberos/service.svc            → GetPolicies (HTTP Negotiate)
POST /ADPolicyProvider_CEP_Certificate/service.svc         → GetPolicies (client certificate)
POST /ADCertificateService_CES_UsernamePassword/service.svc → Enrollment (WS-Security UsernameToken)
POST /ADCertificateService_CES_Certificate/service.svc      → Renewal (XML-DSig-signed RST)
POST /ADCertificateService_CES_Kerberos/service.svc         → Enrollment/renewal (HTTP Negotiate)
```

---

## Deployment Models

### Standalone (DEB / RPM)

```
┌──────────────────────────────────────┐
│        UCM  (one node)               │
│  Gunicorn + Flask + React SPA        │
│  Built-in HTTPS  :8443               │
│  SQLite  /opt/ucm/data/ucm.db (WAL)  │
│  Sessions on disk                    │
└──────────────────────────────────────┘
```

Installed from the downloaded package: `dpkg -i ucm_<version>_all.deb`, or `dnf install ./ucm-<version>-1.fc43.noarch.rpm` (Fedora), `./ucm-el9-<version>-1.el9.noarch.rpm` (RHEL, AlmaLinux and Rocky Linux 9) and `./ucm-el10-<version>-1.el10.noarch.rpm` (version 10). Managed by systemd: `ucm.service` + `ucm-watcher.path`. The packages install 3.0 only over 2.254 or a new system.

### Docker (Multi-arch)

```
┌──────────────────────────────────────┐
│  Docker Container  (amd64 / arm64)   │
│  Gunicorn + Flask + React SPA        │
│  HTTPS  :8443                        │
│                                      │
│  Volumes:                            │
│    /opt/ucm/data/  → persistent data │
│    /etc/ucm/       → config, key     │
└──────────────────────────────────────┘
```

Image tags: the version, `3` and `3-fips` (every 3.x stable), `latest` and `latest-fips`. No ucm-watcher in Docker: Gunicorn handles `SIGHUP` for reload, and the orchestrator updates the image. Logs to stdout and to `DATA_DIR/ucm.log`.

### High availability

Since 3.0, `UCM_HA=1` runs UCM on two or more nodes that share one PostgreSQL database, behind a load balancer that probes `/health/ready`:

```
                 ┌──────────────────┐
                 │  Load balancer   │
                 └───┬──────────┬───┘
        ┌────────────▼──┐    ┌──▼────────────┐
        │  UCM node A   │    │  UCM node B   │
        │  (leader)     │    │               │
        └───────┬───────┘    └───────┬───────┘
                └────────┬───────────┘
                ┌────────▼─────────┐
                │   PostgreSQL     │  sessions, events, cluster registry,
                │                  │  commands, backups (optional Redis)
                └──────────────────┘
```

- Every node holds the same `SECRET_KEY`, `KEY_ENCRYPTION_KEY` and `UCM_DB_ENCRYPTION_KEY`, and its own `UCM_NODE_ID`.
- One node, elected by an advisory lock, runs the scheduled tasks; settings, restarts, the HTTPS certificate, keytabs and encryption reach every node.
- Operations that only change the local host are refused (`409` `ha_mode`), and so is a SoftHSM token or a local smart card reader for a new CA.
- Deployments: the Helm chart (`ha.enabled`), `docker-compose.ha.yml`, or DEB/RPM on two hosts. Updates are rolling on DEB/RPM; Docker and Kubernetes update the image.

See [High Availability](High-Availability) and [docs/HA.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/HA.md).

The HA indicator of the status bar opens the **Cluster nodes** dialog, with each node's role, last heartbeat, state and version:

![Cluster nodes](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/ha-nodes.png)

---

## Directory Structure

### Installed Layout (`/opt/ucm/`)

```
/opt/ucm/
├── backend/                    # Python application
│   ├── app.py                 # Flask app factory
│   ├── gunicorn_config.py     # Gunicorn settings + SSL
│   ├── scheduler_main.py      # Scheduler process
│   ├── scheduler_supervisor.py # Starts and restarts it from the master
│   ├── migration_runner.py    # Migrations and the 2.254 pivot check
│   ├── workers.py             # MTLSGeventWebSocketWorker
│   ├── config/
│   │   └── settings.py        # Configuration (env-var overrides)
│   ├── auth/
│   │   ├── unified.py         # AuthManager (API key + session)
│   │   ├── permissions.py     # Built-in roles
│   │   └── session_lock.py    # Session lock
│   ├── api/                   # Protocol handlers and REST API
│   │   ├── v2/                # REST blueprints
│   │   ├── acme/
│   │   ├── scep_protocol.py
│   │   ├── est_protocol.py
│   │   ├── xcep_protocol.py
│   │   ├── wstep_protocol.py
│   │   ├── ocsp_routes.py
│   │   ├── cdp_routes.py
│   │   └── health_routes.py
│   ├── services/              # Business logic modules
│   ├── websocket/             # SocketIO events & emitters
│   ├── migrations/            # 300_upgrade_from_2_254 and later migrations
│   └── utils/                 # Shared utilities
│       ├── response.py        # success_response / error_response
│       ├── ha.py              # HA guards
│       ├── service_manager.py # Signal-file restart
│       └── dn_validation.py   # DN validation
├── frontend/
│   └── dist/                  # Compiled React SPA (Vite output)
├── data/                      # Persistent data
│   ├── ucm.db                # SQLite database (+ ucm.db-wal, ucm.db-shm)
│   ├── certs/                # CA & certificate PEM files
│   ├── private/              # Private key files (only while key encryption is disabled)
│   ├── crl/                  # Published CRLs
│   ├── backups/              # Backup archives (in the database in HA)
│   ├── scheduler_state.json  # Task status published by the scheduler process
│   └── sessions/             # Session files (SQLite without Redis)
└── venv/                      # Python virtual environment
```

### Source Layout (`ultimate-ca-manager/`)

```
ultimate-ca-manager/
├── VERSION                    # Version source of truth
├── CHANGELOG.md, UPGRADE.md
├── backend/                   # ← see installed layout above
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx            # Router + context providers
│       ├── navigation/        # Module registry, routes, guide chapters
│       ├── pages/             # Page components
│       ├── components/        # Shared UI components (atelier/: design system)
│       ├── styles/            # Themes and console styles
│       ├── services/          # API service files
│       ├── hooks/             # Custom React hooks
│       ├── contexts/          # Context providers
│       ├── data/help/         # Built-in help (en, fr, es, ru, zh)
│       └── i18n/
│           └── locales/       # 10 language JSON files
├── packaging/
│   ├── debian/                # Debian package config
│   ├── rpm/                   # RPM spec
│   ├── systemd/, logrotate/, firewall/
│   └── scripts/
├── docker/                    # Docker entrypoint and build helpers
├── Dockerfile, docker-compose*.yml   # docker-compose.ha.yml: two nodes behind a balancer
├── charts/ucm/                # Helm chart
├── docs/                      # Admin and user guides, API reference, HA, SBOM
└── scripts/                   # Release and maintenance scripts
```

---

## Security Architecture

### Defense in Depth

| Layer | Controls |
|-------|----------|
| **Transport** | HTTPS-only (TLS 1.2+), HSTS, strong cipher suites; hybrid post-quantum key exchange in the FIPS image |
| **Authentication** | Multi-factor (password + TOTP/WebAuthn), mTLS, SSO, session lock |
| **Authorization** | RBAC with `action:resource` permissions, API key scoping, admin access allowlist |
| **Application** | CSRF token header, per-IP rate limiting, input validation, CSV exports protected against formula injection |
| **Headers** | CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy |
| **Data** | Private keys encrypted under a data key wrapped by the master key (Fernet: AES-128-CBC + HMAC-SHA256), integration secrets under `UCM_DB_ENCRYPTION_KEY`, encrypted streamed backups |
| **Audit** | Hash-chained audit log, sealed with HMAC-SHA256 under a key derived from the master key, verified in the background, syslog forwarding, webhook alerts |
| **Secrets** | No secrets in logs, generic error messages to clients, no default administrator password |

### Key Management

```
Master key (KEK)
  └── UCM_CONFIG_DIR/master.key (mode 0600, ucm:ucm), or KEY_ENCRYPTION_KEY
  └── Wraps the data keys (DEKs) stored in the database
        └── The active DEK encrypts:
              ├── CA private keys
              ├── Certificate private keys
              └── ACME account keys and the other master-key secrets

Database encryption key
  └── UCM_DB_ENCRYPTION_KEY (required in HA), else derived from the machine id
  └── Encrypts the integration secrets (DNS, LDAP, SMTP, SSO, webhooks, Microsoft CA, HSM)

CA private keys (RSA, ECDSA, EdDSA, ML-DSA)
  └── Loaded to memory only for signing

HSM support (optional)
  └── PKCS#11 (SoftHSM, network HSMs, smart cards through OpenSC), AWS CloudHSM, Azure Key Vault, Google Cloud KMS, OpenBao Transit
  └── With a hardware HSM, the key never leaves the device; one HSM key backs one authority, X.509 or SSH
```

The DEK can be rotated from Settings → Security without changing the master key, which stays the only secret to back up with `UCM_DB_ENCRYPTION_KEY`.

---

## Configuration

Key settings from `config/settings.py` (all overridable via environment variables):

| Setting | Default | Env Var |
|---------|---------|---------|
| HTTPS port | `8443` | `HTTPS_PORT` |
| Database | SQLite | `DATABASE_URL` |
| Session store | Files (SQLite), database (PostgreSQL) | `REDIS_URL` |
| Session lifetime | 8 h idle, 24 h absolute | *(Settings → General and Security, not an env var)* |
| Gunicorn workers | 1 (fixed) | *(none)* |
| Worker timeout | 120 s | `UCM_WORKER_TIMEOUT` |
| High availability | off | `UCM_HA`, `UCM_NODE_ID` |
| Rate limiting | 200/min, 2000/hour per route outside the LAN, plus per-tier buckets | `RATE_LIMIT_ENABLED`, `RATE_LIMIT_*_RPM` (see [Security](Security)) |
| HTTP → HTTPS redirect | Enabled | `HTTP_REDIRECT` |
| Data directory | `/opt/ucm/data` | `DATA_DIR` |
| Configuration directory | `/etc/ucm` | `UCM_CONFIG_DIR` |
| Log directory | `/var/log/ucm` | `UCM_LOG_DIR` (application log file: `UCM_LOG_FILE`) |

See [Configuration](Configuration) for every variable.

---

## See Also

- [Installation Guide](Installation-Guide): DEB, RPM, Docker setup
- [Configuration](Configuration): all configuration options
- [High Availability](High-Availability): several nodes on one PostgreSQL database
- [API Reference](API-Reference): REST API documentation
- [Developer Patterns](Developer-Patterns): backend helpers and conventions
- [Security](Security): security architecture details
- [Building](Building): build from source
- [ACME Support](ACME-Support): ACME server details
- [SCEP Server](SCEP-Server): SCEP configuration
- [MTLS Authentication](MTLS-Authentication): mTLS setup
- [WebAuthn Support](WebAuthn-Support): FIDO2 authentication
