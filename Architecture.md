# Architecture

Ultimate Certificate Manager (UCM) is a self-hosted PKI platform with integrated ACME, SCEP, EST and OCSP servers, built on Flask and React.

---

## System Overview

UCM is a single-binary deployment (Python backend + compiled React SPA) served over HTTPS by Gunicorn with gevent workers. It supports mTLS, WebSocket real-time events, and multiple PKI protocols out of the box.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Browser / API Client                                │
│   React 18 SPA (Vite)          REST /api/v2/*          ACME / SCEP / EST   │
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
│  │                                                                      │   │
│  │  ┌─────────────────────────────────────────────────────────────┐    │   │
│  │  │                  Authentication Layer                       │    │   │
│  │  │  Password │ mTLS │ WebAuthn │ TOTP │ LDAP │ SSO/SAML/OAuth │    │   │
│  │  └─────────────────────────────────────────────────────────────┘    │   │
│  │                              │                                      │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────┐  │   │
│  │  │ REST API │ │ WebSocket│ │ Protocol │ │ Services │ │Scheduler│  │   │
│  │  │ 35 BPs   │ │SocketIO │ │ Handlers │ │ 30+ svcs │ │ process │  │   │
│  │  │/api/v2/* │ │ real-time│ │ACME/SCEP │ │ CA, cert │ │CRL,mail │  │   │
│  │  │          │ │  events  │ │EST/OCSP  │ │ audit... │ │ expiry  │  │   │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └─────────┘  │   │
│  │                              │                                      │   │
│  │  ┌──────────────────────────────────────────────────────────────┐  │   │
│  │  │              Data Layer  (SQLAlchemy models)                 │  │   │
│  │  │       SQLite (default) │ PostgreSQL (DATABASE_URL)           │  │   │
│  │  └──────────────────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                      Storage Layer                                   │   │
│  │  /opt/ucm/data/ucm.db    /opt/ucm/data/certs/    /opt/ucm/data/crl/ │   │
│  │  (metadata + keys)       (PEM/DER files)          (published CRLs)   │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
         │                                          │
┌────────▼─────────┐                     ┌──────────▼──────────┐
│   ucm-watcher    │                     │   Session Store     │
│  systemd path    │                     │  Filesystem (default)│
│  signal-file     │                     │                     │
│  restart/update  │                     └─────────────────────┘
└──────────────────┘
```

---

## Technology Stack

| Layer | Technology | Version / Notes |
|-------|-----------|-----------------|
| **Web server** | Gunicorn + gevent | Custom `MTLSGeventWebSocketWorker` for mTLS + WebSocket |
| **Backend** | Flask 3.x | Blueprint architecture, SQLAlchemy models |
| **Frontend** | React 18.3 + Vite 7.x | Tailwind CSS 3.4, Radix UI primitives |
| **Database** | SQLite (default) | PostgreSQL via `DATABASE_URL` |
| **Sessions** | Filesystem | Redis via `REDIS_URL`, reserved for a future HA mode |
| **WebSocket** | Flask-SocketIO | gevent async, Socket.IO 4.x client |
| **Crypto** | `cryptography` + `pyOpenSSL` | RSA, ECDSA, Ed25519, PKCS#12 |
| **i18n** | i18next | 9 languages |
| **Packaging** | DEB, RPM, Docker | Multi-arch (amd64/arm64) |
| **Icons** | Phosphor Icons | `@phosphor-icons/react` |
| **Charts** | Recharts 3.x | Lazy-loaded on Dashboard |
| **Notifications** | Sonner | Toast notifications |

---

## Backend

### Application Entry Point (`app.py`)

The `create_app()` factory:

1. Loads configuration from `config/settings.py` (env-var overrides)
2. Auto-generates a self-signed HTTPS certificate if none exists
3. Runs schema migrations from `backend/migrations/` (a baseline plus numbered migrations)
4. Initialises database tables with a file lock (multi-worker safe)
5. Registers the scheduled tasks (CRL regen, expiry alerts, audit cleanup). Under Gunicorn they run in the [scheduler process](#scheduler-process-v2251) since v2.251; under the development server, in a thread of the application
6. Initialises Flask-SocketIO (gevent async mode)

### Gunicorn Configuration (`gunicorn_config.py`)

| Setting | Value |
|---------|-------|
| Bind | `0.0.0.0:8443` (env `HTTPS_PORT`) |
| Workers | 1 (fixed; WebSocket broadcast needs a single worker) |
| Worker class | `workers.MTLSGeventWebSocketWorker` |
| Worker connections | 1 000 |
| Timeout | 120 s |
| Keep-alive | 5 s |
| SSL | Mandatory — cert/key from `DATA_DIR` |
| mTLS | Dynamic: reads `mtls_enabled`, `mtls_trusted_ca_id` from DB |
| Preload | `preload_app = True` (DB init once in master) |
| Scheduler | `scheduler_main` process, started by the master once it is ready (v2.251+) |

The custom worker class extends `GeventWebSocketWorker` with a `ssl_context()` that uses ctypes/OpenSSL to send the correct CA names in the TLS CertificateRequest message.

### Scheduler process (v2.251+)

Under Gunicorn the scheduled tasks run in a process of their own, `scheduler_main`, which the master starts once it is ready; the master and the web worker only register the tasks. A task that holds the CPU or a database connection for minutes delays no request and no worker heartbeat, and no worker is forked while a task holds a connection (before 2.251 the tasks ran in the master).

- **Supervision**: the master restarts the process when it exits, after 1 second, doubling up to 60 seconds while it keeps failing; a process that ran for 60 seconds resets the delay. A reload (`SIGHUP`) restarts it with the new code and configuration. On stop it gets `SIGTERM`, and the running task has Gunicorn's graceful timeout (30 seconds by default) before the process is killed. It also stops by itself when the master is gone.
- **One loop per host**: only the process holding `scheduler.lock` in `DATA_DIR` runs the loop. The lock is an `flock`, freed by the kernel when its holder dies; on a filesystem without `flock`, a pid file (`scheduler.pid`) stands in.
- **Published state**: after each pass (every 60 seconds) the process writes every task's status to `scheduler_state.json` in `DATA_DIR`. **Settings → Scheduler** and the Prometheus metrics read that file, and report it as stale once it is older than two passes (see [Monitoring](Monitoring#background-task-scheduler-v2170)).
- **Run now** asks the scheduler process to run the task and waits up to 30 seconds for the result; past that, the answer says the task has started and is still running (`queued`).
- **Restarts**: after a service restart or a reload, the tasks wait the usual 30-second grace before their first run.
- **Memory**: the process adds about 150 MB (proportional set size at rest).

### Middleware Pipeline

Request processing order:

```
→ ProxyFix (X-Forwarded-* headers)
  → CORS (HTTPS-only origins)
    → Rate Limiter (200/min, 2 000/hour default)
      → Session Middleware (filesystem or Redis)
        → mTLS Middleware (client-cert auto-login)
          → CSRF Guard (double-submit cookie)
            → Security Headers (HSTS, CSP, X-Frame-Options)
              → Route Handler
```

### API Routes — Blueprints

All API routes are under `/api/v2`. Authentication via `@require_auth(['action:resource'])`.

| Blueprint | Prefix | Purpose |
|-----------|--------|---------|
| `auth_bp` | `/auth/` | Login, logout, session check |
| `auth_methods_bp` | `/auth/` | Login methods: `/auth/methods`, `/auth/login/*` (password, mTLS, WebAuthn, 2FA) |
| `account_bp` | `/account/` | User profile, password change |
| `cas_bp` | `/cas/` | CA lifecycle management |
| `certificates_bp` | `/certificates/` | Certificate CRUD, export, revoke |
| `csrs_bp` | `/csrs/` | Certificate signing requests |
| `crl_bp` | `/crl/` | CRL generation & management |
| `acme_bp` | `/acme/` | ACME account & order management |
| `acme_client_bp` | `/acme/client/` | ACME client configuration |
| `acme_domains_bp` | `/acme/domains/` | ACME domain configuration |
| `acme_local_domains_bp` | `/acme/local-domains/` | Local ACME domain management |
| `scep_bp` | `/scep/` | SCEP profile settings |
| `xcep_bp` | `/xcep/` | MS-XCEP (Windows enrollment policy) settings |
| `wstep_bp` | `/wstep/` | MS-WSTEP (Windows enrollment) settings |
| `kerberos_bp` | `/kerberos/` | Kerberos/SPNEGO config & keytab upload |
| `ad_connector_bp` | `/ad-connector/` | Active Directory Connector settings |
| `templates_bp` | `/templates/` | Certificate templates |
| `truststore_bp` | `/truststore/` | Trusted CA store |
| `users_bp` | `/users/` | User management |
| `groups_bp` | `/groups/` | Group management |
| `rbac_bp` | `/rbac/` | Roles & permissions |
| `policies_bp` | `/policies/` | Certificate issuance policies |
| `reports_bp` | `/reports/` | Reporting & analytics |
| `settings_bp` | `/settings/` | System settings |
| `system_bp` | `/system/` | System info, updates |
| `dashboard_bp` | `/dashboard/` | Dashboard statistics |
| `audit_bp` | `/audit/` | Audit log queries |
| `webhooks_bp` | `/webhooks/` | Webhook management |
| `webauthn_bp` | `/account/2fa/webauthn`, `/users/<id>/webauthn` | WebAuthn credentials |
| `mtls_bp` | `/mtls/` | mTLS configuration |
| `sso_bp` | `/sso/` | SSO / SAML / OAuth2 config |
| `hsm_bp` | `/hsm/` | HSM integration |
| `tools_bp` | `/tools/` | Utility tools (decode, lint, convert) |
| `search_bp` | `/search/` | Global search |
| `dns_providers_bp` | `/dns-providers/` | DNS provider config (ACME DNS-01) |
| `user_certificates_bp` | `/user-certificates/` | Self-service cert requests |
| `smart_import_bp` | `/smart-import/` | Multi-format import |
| `import_opnsense_bp` | `/import/opnsense/` | OPNsense import |
| `websocket_bp` | `/websocket/` | WebSocket management |

### Services Layer (`services/`)

30+ service modules encapsulate business logic:

| Service | Responsibility |
|---------|---------------|
| `ca_service` | CA creation, signing, chain building |
| `cert_service` | Certificate issue, renew, revoke, export |
| `crl_service` | CRL generation & publishing |
| `ocsp_service` | OCSP response signing |
| `scep_service` | SCEP enrollment processing |
| `template_service` | Certificate template engine |
| `trust_store` | External CA trust management |
| `audit_service` | Audit log write & query |
| `email_service` | SMTP notifications |
| `expiry_alert_service` | Certificate expiry warnings |
| `backup_service` | Backup & restore |
| `report_service` | Report generation |
| `webhook_service` | Webhook delivery |
| `scheduler_service` | Task scheduler; under Gunicorn its loop runs in the scheduler process (v2.251+) |
| `webauthn_service` | WebAuthn/FIDO2 |
| `mtls_auth_service` | mTLS client-cert auth |
| `syslog_service` | Syslog forwarding |
| `retention_service` | Audit log retention & cleanup |
| `acme/` | Full ACME server implementation |
| `hsm/` | HSM key management (PKCS#11) |
| `smart_import/` | Multi-format certificate import |

### WebSocket (`websocket/`)

Flask-SocketIO with gevent async mode. Connection path: `/socket.io`.

**Event types** (`websocket/event_types.py`, 37 constants):

| Category | Events |
|----------|--------|
| Certificates | `certificate.issued`, `revoked`, `expiring`, `renewed`, `deleted` |
| CAs | `ca.created`, `updated`, `deleted`, `revoked` |
| CRL | `crl.regenerated`, `published` |
| Users and groups | `user.login`, `logout`, `created`, `updated`, `deleted`; `group.created`, `updated`, `deleted` |
| System | `system.alert`, `backup`, `restore`; `audit.critical` |
| Protocols | `scep.enrollment`, `ocsp.request` |
| Discovery | `discovery.scan_started`, `scan_progress`, `scan_complete`, `new_certificate`, `cert_changed` |
| SSH | `ssh_ca.created`, `updated`, `deleted`; `ssh_certificate.issued`, `revoked`, `deleted` |

Some constants are declared but not emitted (`certificate.expiring`, `ca.revoked`: a CA revocation emits `ca.updated`, `crl.published`, `user.login`, `user.updated`, `system.backup`, `system.restore`, `audit.critical`).

Each event is sent as a single `event` message `{type, data, timestamp}` to scope rooms (`scope:*`) that a connection joins according to its permissions (`emit_to_scope()`), or to one user (`emit_to_user()`).

---

## Frontend

### Build Toolchain

| Tool | Purpose |
|------|---------|
| **Vite 7.x** | Dev server (port 5173, proxy to :8443) + production build |
| **Tailwind CSS 3.4** | Utility-first styling with custom theme tokens |
| **Radix UI** | Accessible primitives (Dialog, Select, Tabs, Tooltip, Switch, etc.) |
| **React Router 7** | Client-side routing with lazy loading |

Code splitting: `vendor` (react core), `radix` (UI primitives), `charts` (recharts — lazy).
Build output: `frontend/dist/` — served as static files by Flask.

### Pages (main page components)

| Page | Route | Guard |
|------|-------|-------|
| Dashboard | `/` | *(any authenticated)* |
| Certificates | `/certificates` | *(any authenticated; the API checks `read:certificates`)* |
| Certificate Authorities | `/cas` | *(any authenticated; the API checks `read:cas`)* |
| CSRs | `/csrs` | *(any authenticated)* |
| Templates | `/templates` | *(any authenticated)* |
| User Certificates | `/user-certificates` | `read:user_certificates` |
| ACME | `/acme` | `read:acme` |
| SCEP | `/scep-config` | `read:scep` |
| EST | `/est-config` | `read:est` |
| TSA | `/tsa-config` | `read:settings` |
| CRL / OCSP | `/crl-ocsp` | `read:crl` |
| Trust Store | `/truststore` | `read:truststore` |
| Operations | `/operations` | admin (`AdminRoute`) |
| Certificate Tools | `/tools` | *(any authenticated)* |
| Policies | `/policies` | `read:policies` |
| Approvals | `/approvals` | `read:approvals` |
| Key Recovery | `/key-recovery` | `read:key_recovery` |
| Reports | `/reports` | `read:audit` |
| Discovery | `/discovery` | `read:certificates` |
| SSH CAs / SSH Certificates | `/ssh/cas`, `/ssh/certificates` | `read:ssh_cas`, `read:ssh` |
| Users & Groups | `/users` | admin (`AdminRoute`) |
| RBAC | `/rbac` | admin (`AdminRoute`) |
| HSM | `/hsm` | `read:hsm` |
| Audit Logs | `/audit` | `read:audit` |
| System Logs | `/logs` | admin (`AdminRoute`) |
| Settings | `/settings` | admin (`AdminRoute`) |
| Account | `/account` | *(any authenticated)* |
| Login | `/login` | *(public)* |
| Forgot Password | `/forgot-password` | *(public)* |
| Reset Password | `/reset-password` | *(public)* |

Route guards: `ProtectedRoute`, `AdminRoute`, `PermissionRoute`.
All pages lazy-loaded via `lazyWithRetry()` (handles chunk reload on version updates).

### State Management

Five React Context providers (no Redux):

| Context | Scope |
|---------|-------|
| `AuthContext` | User, role, permissions, session, CSRF token |
| `ThemeContext` | Dark / light / system theme |
| `NotificationContext` | Toast queue (via Sonner) |
| `MobileContext` | Responsive breakpoints, device detection |
| `WindowManagerContext` | Floating detail window state |

### Services Layer (`services/`)

44 service files — thin wrappers over `apiClient` (custom fetch-based, **not** Axios):

```
auth, account, certificates, cas, csrs, templates, dashboard,
users, groups, roles, acme, scep, crl, truststore, mtls, sso,
auth-methods, hsm, settings, system, operations, policies,
approvals, audit, reports, search, tools, user-certificates,
opnsense, webhooks, dns-providers
```

All exported from `services/index.js` barrel.

### Key Hooks

| Hook | Purpose |
|------|---------|
| `useWebSocket` | Socket.IO event subscription with auto-reconnect |
| `useServiceReconnect` | `waitForRestart()` after service restarts |
| `usePermission` | `hasPermission()`, `canWrite()`, `canDelete()`, `isAdmin()` |
| `useAutoPageSize` | Responsive table pagination |
| `useFloatingWindow` | Floating detail panel management |
| `useFavorites` | Bookmark resources |
| `useRecentHistory` | Recent navigation tracking |

### Internationalization

9 languages:

| Code | Language |
|------|----------|
| `en` | English |
| `fr` | French |
| `de` | German |
| `es` | Spanish |
| `it` | Italian |
| `pt` | Portuguese |
| `uk` | Ukrainian |
| `zh` | Chinese |
| `ja` | Japanese |

All strings use `t()` from `react-i18next`. Interpolation variables are always English (`{{count}}`, `{{name}}`). Browser language detection with localStorage persistence, English fallback.

---

## Database

### Engine

- **Default**: SQLite at `/opt/ucm/data/ucm.db`
- **Alternative**: PostgreSQL via `DATABASE_URL` environment variable
- **Access**: SQLAlchemy models (Flask-SQLAlchemy), on SQLite or PostgreSQL
- **Multi-worker safety**: File lock during initial table creation

### Migrations

`backend/migrations/` holds a baseline (`000_baseline_v252.py`) and numbered migrations (`001_` through `137_`).
`migration_runner.py` runs them at startup and records each applied one in the `_migrations` table. A fresh database is built by `db.create_all()` and every migration is marked applied; a database with business tables but no `_migrations` gets the table and its pending migrations.

Each migration exposes `upgrade(conn)`, and most a `downgrade(conn)`.

### Key Tables

| Table | Purpose |
|-------|---------|
| `users` | User accounts, password hashes, roles |
| `groups`, `group_members` | User groups |
| `pro_custom_roles`, `pro_role_permissions` | Custom RBAC roles |
| `certificates` | Certificates and pending CSRs: metadata, PEM, status, encrypted private key |
| `certificate_authorities` | CA hierarchy, config and encrypted private key |
| `certificate_templates` | Issuance templates |
| `acme_accounts`, `acme_orders`, `acme_authorizations` | ACME state |
| `acme_client_accounts`, `acme_client_orders`, `acme_domains` | ACME client management |
| `scep_profiles` | SCEP enrollment profiles |
| `trusted_certificates` | External trust store |
| `audit_logs` | Hash-chained audit trail |
| `api_keys` | Hashed API keys |
| `webauthn_credentials` | FIDO2 credentials |
| `webhook_endpoints`, `webhook_deliveries` | Webhook configuration & history |
| `system_config` | Key-value system settings |
| `certificate_policies`, `approval_requests` | Certificate policies & approvals |
| `hsm_keys` | HSM-managed key references |
| `pro_sso_providers` | SSO/SAML/OAuth2 provider config |

---

## Authentication & Authorization

### Authentication Methods

| Method | Mechanism | Notes |
|--------|-----------|-------|
| **Password** | PBKDF2-HMAC-SHA256 salted hash (600,000 iterations) | Account lockout after N failures; a locked account gets the same 401 "Invalid credentials" as a wrong password |
| **mTLS** | Client certificate auto-login | DN-to-user mapping, Gunicorn-level SSL |
| **WebAuthn / FIDO2** | Public-key challenge-response | Multiple authenticators per user |
| **TOTP 2FA** | Time-based one-time password | Optional second factor (a WebAuthn key can be the second factor since 2.243) |
| **LDAP** | Bind authentication | External directory |
| **SSO / OAuth2** | Authorization code flow | External IdP |
| **SAML** | SP-initiated SSO | Enterprise federation |
| **API Key** | `X-API-Key` header, or `Authorization: Bearer ucm_ak_...` since 2.243 | SHA-256 hash stored, scoped permissions |

**Priority**: API Key → Session Cookie → mTLS auto-login.

### Session Management

- **Transport**: HTTPS-only, HttpOnly, SameSite=Lax cookies
- **Storage**: Filesystem (Redis via `REDIS_URL` is reserved for a future HA mode)
- **Lifetime**: 8 hours of inactivity and 24 hours absolute by default (`session_timeout` in Settings → General, `session_max_lifetime` in Settings → Security). A login issues a new session identifier (v2.252)
- **CSRF**: token returned by every login response, sent back in the `X-CSRF-Token` header on state-changing requests (API-key requests are exempt)

### RBAC

**4 system roles + custom roles:**

| Role | Scope |
|------|-------|
| `admin` | `['*']` — full access |
| `operator` | 41 permissions: PKI read + write |
| `auditor` | 21 permissions: read + audit access |
| `viewer` | 8 permissions: read-only |
| *(custom)* | Added to the built-in role since 2.243; cannot grant the permissions kept for administrators |

**Effective permissions**: built-in role ∪ custom role (and the roles it inherits from) ∪ groups.

**Permission format**: `action:resource`

| Action | HTTP Methods |
|--------|-------------|
| `read` | GET |
| `write` | POST, PUT, PATCH |
| `delete` | DELETE |
| `admin` | Admin-only operations |

Enforced server-side by `@require_auth(['action:resource'])` decorator.
Enforced client-side by `usePermission()` hook and `PermissionRoute` guard.

---

## Service Management

### Process Model

```
systemd
  └─ ucm.service
       └─ Gunicorn master (preload_app)
            └─ Worker (gevent + WebSocket, one only)

  └─ ucm-watcher.path          ← watches DATA_DIR/.restart_requested
       └─ ucm-watcher.service  ← runs: systemctl restart ucm
```

### Restart Mechanism

Backend writes a signal file (`DATA_DIR/.restart_requested`) instead of calling `systemctl` directly (which would kill itself mid-request).

1. Backend: `restart_service()` → creates signal file
2. systemd: `ucm-watcher.path` detects file → triggers `ucm-watcher.service`
3. systemd: `ucm-watcher.service` → `systemctl restart ucm`
4. Frontend: `waitForRestart()` polls `/health` until service is back

In Docker: no ucm-watcher — Gunicorn handles signals directly.

### Health Check

```
GET /health  →  { "status": "ok", "version": "2.254.1" }
```

No authentication required. Used by load balancers, Docker health checks, and the frontend reconnect loop.

---

## Protocol Endpoints

All protocol endpoints are **public** (no session auth) — they implement their own authentication as defined by each RFC.

| Protocol | RFC | Endpoint | Handler |
|----------|-----|----------|---------|
| **ACME** | RFC 8555 | `/acme/*` | `api/acme/acme_api.py` |
| **SCEP** | RFC 8894 | `/scep/pkiclient.exe` | `api/scep_protocol.py` |
| **EST** | RFC 7030 | `/.well-known/est/*` | `api/est_protocol.py` |
| **XCEP** | MS-XCEP | `/ADPolicyProvider_CEP_*/service.svc` | `api/xcep_protocol.py` |
| **WSTEP** | MS-WSTEP | `/ADCertificateService_CES_*/service.svc` | `api/wstep_protocol.py` |
| **OCSP** | RFC 6960 | `/ocsp` | `api/ocsp_routes.py` |
| **CRL / CDP** | RFC 5280 | `/cdp/<ca_id>.crl` | `api/cdp_routes.py` |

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

Challenge types: **HTTP-01**, **DNS-01** (with pluggable DNS providers).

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
```

### Windows Autoenrollment (MS-XCEP / MS-WSTEP)

SOAP endpoints mirroring real AD CS CEP/CES naming, one per authentication binding — see [Windows Autoenrollment](Windows-Autoenrollment):

```
POST /ADPolicyProvider_CEP_UsernamePassword/service.svc    → GetPolicies (WS-Security UsernameToken)
POST /ADPolicyProvider_CEP_Kerberos/service.svc            → GetPolicies (HTTP Negotiate)
POST /ADCertificateService_CES_UsernamePassword/service.svc → Enrollment (WS-Security UsernameToken)
POST /ADCertificateService_CES_Certificate/service.svc      → Renewal (XML-DSig-signed RST)
POST /ADCertificateService_CES_Kerberos/service.svc         → Enrollment/renewal (HTTP Negotiate)
```

---

## Deployment Models

### Standalone (DEB / RPM)

```
┌──────────────────────────────────────┐
│        UCM  (single process)         │
│  Gunicorn + Flask + React SPA        │
│  Built-in HTTPS  :8443               │
│  SQLite  /opt/ucm/data/ucm.db       │
│  Filesystem sessions                 │
└──────────────────────────────────────┘
```

Installed from the downloaded package: `dpkg -i ucm_<version>_all.deb` or `dnf install ./ucm-<version>.noarch.rpm`.
Managed by systemd: `ucm.service` + `ucm-watcher.path`.

### Docker (Multi-arch)

```
┌──────────────────────────────────────┐
│  Docker Container  (amd64 / arm64)   │
│  Gunicorn + Flask + React SPA        │
│  HTTPS  :8443                        │
│                                      │
│  Volumes:                            │
│    /opt/ucm/data/  → persistent DB   │
│    /var/log/ucm/   → logs (optional) │
└──────────────────────────────────────┘
```

No ucm-watcher in Docker — Gunicorn handles `SIGHUP` for reload.
Logs to stdout by default.

### High availability

UCM runs as a single instance: its built-in scheduler (CRL refresh, auto-renewal, webhook delivery, scheduled backups) would run every task twice on a second instance, since the scheduler lock lives in the data directory of each host. A high-availability mode is planned. PostgreSQL gives durable, replicable storage, but never point two instances at it. Redis support (`REDIS_URL`: sessions and WebSocket events) is in place for that mode and unused until then.

---

## Directory Structure

### Installed Layout (`/opt/ucm/`)

```
/opt/ucm/
├── backend/                    # Python application
│   ├── app.py                 # Flask app factory
│   ├── gunicorn_config.py     # Gunicorn settings + SSL
│   ├── scheduler_main.py      # Scheduler process (v2.251+)
│   ├── scheduler_supervisor.py # Starts and restarts it from the master
│   ├── workers.py             # MTLSGeventWebSocketWorker
│   ├── config/
│   │   └── settings.py        # Configuration (env-var overrides)
│   ├── auth/
│   │   ├── unified.py         # AuthManager (API key + session)
│   │   └── permissions.py     # Permission logic
│   ├── routes/                # API blueprint files
│   ├── api/                   # Protocol handlers
│   │   ├── acme/acme_api.py
│   │   ├── scep_protocol.py
│   │   ├── est_protocol.py
│   │   ├── xcep_protocol.py
│   │   ├── wstep_protocol.py
│   │   ├── ocsp_routes.py
│   │   └── cdp_routes.py
│   ├── services/              # 30+ business logic modules
│   ├── websocket/             # SocketIO events & emitters
│   ├── migrations/            # 37 numbered migration files
│   └── utils/                 # Shared utilities
│       ├── response.py        # success_response / error_response
│       ├── service_manager.py # Signal-file restart
│       └── dn_validation.py   # DN validation
├── frontend/
│   └── dist/                  # Compiled React SPA (Vite output)
├── data/                      # Persistent data
│   ├── ucm.db                # SQLite database
│   ├── certs/                # CA & certificate PEM files
│   ├── private/              # Private key files (only while key encryption is disabled)
│   ├── crl/                  # Published CRLs
│   ├── scep/                 # SCEP challenge data
│   ├── backups/              # Backup archives
│   ├── scheduler_state.json  # Task status published by the scheduler process
│   └── sessions/             # Filesystem session store
└── venv/                      # Python virtual environment
```

### Source Layout (`ultimate-ca-manager/`)

```
ultimate-ca-manager/
├── VERSION                    # Version source of truth
├── CHANGELOG.md
├── backend/                   # ← see installed layout above
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── src/
│       ├── App.jsx            # Router + context providers
│       ├── pages/             # Page components
│       ├── components/        # Shared UI components
│       ├── services/          # API service files
│       ├── hooks/             # Custom React hooks
│       ├── contexts/          # Context providers
│       └── i18n/
│           └── locales/       # 9 language JSON files
├── packaging/
│   ├── debian/                # Debian package config
│   ├── rpm/                   # RPM spec
│   ├── systemd/, logrotate/, firewall/, sudoers/
│   └── scripts/               # build-deb.sh, build-rpm.sh
├── docker/                    # Docker entrypoint and build helpers
├── Dockerfile, docker-compose*.yml
├── charts/ucm/                # Helm chart
└── scripts/                   # Release and maintenance scripts
```

---

## Security Architecture

### Defense in Depth

| Layer | Controls |
|-------|----------|
| **Transport** | HTTPS-only (TLS 1.2+), HSTS, strong cipher suites |
| **Authentication** | Multi-factor (password + TOTP/WebAuthn), mTLS, SSO |
| **Authorization** | RBAC with `action:resource` permissions, API key scoping |
| **Application** | CSRF token header, per-IP rate limiting, input validation |
| **Headers** | CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy |
| **Data** | Fernet (AES-128-CBC + HMAC-SHA256) key encryption at rest, encrypted backups |
| **Audit** | Hash-chained audit log, sealed with HMAC-SHA256 under a key derived from the master key since 2.243, syslog forwarding, webhook alerts |
| **Secrets** | No secrets in logs, generic error messages to clients |

### Key Management

```
Master encryption key
  └── /etc/ucm/master.key  (mode 0600, ucm:ucm), or KEY_ENCRYPTION_KEY
  └── Encrypts:
        ├── CA private keys (stored in DB)
        ├── Certificate private keys
        └── ACME account keys

CA private keys (RSA 2048–4096 / ECDSA P-256/P-384 / Ed25519)
  └── Encrypted with master key (Fernet) → stored in the CA or certificate row
  └── Loaded to memory only for signing → cleared after use

HSM support (optional)
  └── PKCS#11, AWS CloudHSM, Azure Key Vault, Google Cloud KMS, OpenBao Transit
  └── With a hardware HSM, the key never leaves the device
```

---

## Configuration

Key settings from `config/settings.py` (all overridable via environment variables):

| Setting | Default | Env Var |
|---------|---------|---------|
| HTTPS port | `8443` | `HTTPS_PORT` |
| Database | SQLite | `DATABASE_URL` |
| Session store | Filesystem | `REDIS_URL` |
| Session lifetime | 8 h idle, 24 h absolute | *(Settings → Security, not an env var)* |
| Gunicorn workers | 1 (fixed) | *(none)* |
| Rate limiting | 200/min, 2000/hour per IP, plus per-path buckets | `RATE_LIMIT_ENABLED`, `RATE_LIMIT_*_RPM` (see [Security](Security)) |
| HTTP → HTTPS redirect | Enabled | `HTTP_REDIRECT` |
| Data directory | `/opt/ucm/data` | `DATA_DIR` |
| Log directory | `/var/log/ucm` | `UCM_LOG_DIR` (application log file: `UCM_LOG_FILE`) |

---

## See Also

- [Installation Guide](Installation-Guide.md) — DEB, RPM, Docker setup
- [Configuration](Configuration.md) — All configuration options
- [API Reference](API-Reference.md) — REST API documentation
- [Security](Security.md) — Security architecture details
- [Building](Building.md) — Build from source
- [ACME Support](ACME-Support.md) — ACME server details
- [SCEP Server](SCEP-Server.md) — SCEP configuration
- [MTLS Authentication](MTLS-Authentication.md) — mTLS setup
- [WebAuthn Support](WebAuthn-Support.md) — FIDO2 authentication
