# Ultimate Certificate Manager - Wiki

![Version](https://img.shields.io/badge/version-2.230-brightgreen.svg)
![License](https://img.shields.io/badge/license-BSD--3--Clause-green.svg)
![Docker](https://img.shields.io/badge/docker-multi--arch-blue.svg)
![CI/CD](https://img.shields.io/badge/CI%2FCD-automated-success.svg)

Welcome to the **Ultimate Certificate Manager (UCM)** documentation! This wiki provides comprehensive guides for all features.

> **v2.214 Released!** Headlined by **externally-signed CAs** (generate the key pair and a CA-type CSR in UCM, have an offline/external root sign it — the private key never leaves UCM; see [CA Management](CA-Management#-externally-signed-cas-csr-mode)) and a **PKI-correctness overhaul of the certificate lifecycle**: in-place renewal (stable IDs, superseded serials stay on CRL/OCSP), revocations that survive deletion, and a deletion guard for valid certificates. Recent releases also brought an ACME-proxy security hardening pass, http-01 redirect support and mutable certificate display names. See [What's New](#-whats-new) below and the [CHANGELOG](https://github.com/NeySlim/ultimate-ca-manager/blob/main/CHANGELOG.md).

📋 See the [Roadmap](Roadmap) for planned and proposed features.

---

## 📸 Screenshots

### Dashboard
![Dashboard](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/dev/docs/screenshots/dashboard-dark.png)

### Certificate Management with Detail Panel
![Certificates](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/dev/docs/screenshots/certificates-detail.png)

### Certificate Toolbox
![Toolbox](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/dev/docs/screenshots/certificate-tools.png)

### Certificate Discovery
![Discovery](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/dev/docs/screenshots/discovery.png)

### Mobile & Tablet Support
| Mobile | Tablet |
|--------|--------|
| ![Mobile](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/dev/docs/screenshots/mobile-dashboard.png) | ![Tablet](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/dev/docs/screenshots/tablet-certificates.png) |

---

## ✨ Key Features

### 🔐 Complete PKI Infrastructure
- **Full CA Management** - Create, import, manage Certificate Authorities with hierarchy support
- **Certificate Lifecycle** - Generate, sign, revoke, renew, export certificates
- **CSR Management** - Create, import, sign Certificate Signing Requests
- **Certificate Templates** - Predefined configurations for server, client, code signing
- **X.509 Extension Viewer** - Full certificate extension display with RFC 5280 compliance (v2.76)
- **JKS Export** - Java KeyStore export format for Java applications (v2.99)
- **RFC 5280 SAN Compliance** - All 4 SAN types: DNS, IP, Email, URI (v2.91)
- **CRL & CDP** - Certificate Revocation Lists with HTTP/HTTPS distribution points
- **Delta CRL** - Incremental CRL updates per RFC 5280 §5.2.4 (v2.75)
- **OCSP Responder** - Real-time certificate status validation (RFC 6960)
- **OCSP Delegated Responder** - Per-CA delegated OCSP responders with EKU validation (v2.109)
- **AIA CA Issuers** - CA certificate download for chain building (RFC 5280 §4.2.2.1) (v2.101)
- **Certificate Transparency** - CT log submission, SCT parsing, auto-submit on issuance (RFC 6962) (v2.109)
- **Certificate Practice Statement** - Per-CA CPS URI and Policy OID in CertificatePolicies extension (v2.109)
- **Multiple CDP/OCSP/AIA URLs** - Multiple distribution points and access descriptions per CA (v2.109)
- **HTTP Protocol Server** - Dedicated HTTP server for CDP/OCSP/AIA on port 8080 (v2.80)
- **Trust Store** - Manage trusted root CA certificates
- **Approval Workflows** - Policy-based certificate issuance with approval enforcement (v2.77)
- **Conformance Linting** - per-certificate checks against RFC 5280 and CA/Browser Forum Baseline Requirements via pkilint/zlint, informative-only (v2.170)

### 🔑 SSH Certificate Authority (v2.127)
- **SSH CA Management** - Create and manage SSH Certificate Authorities (Ed25519, RSA, ECDSA)
- **Certificate Signing** - Sign user and host SSH certificates with principals, validity, extensions
- **Import Support** - Import existing SSH CAs and certificates
- **Setup Scripts** - curl-friendly one-command server trust setup
- **Dashboard Widget** - SSH certificate stats on dashboard

### 🔍 Certificate Discovery
- **Network Scanning** - Find TLS certificates on hosts, IPs, and CIDR subnets
- **Quick Scan** - Instant scan without saving a profile
- **Scan Profiles** - Reusable scan configurations with scheduling
- **SNI Probing** - Multi-hostname TLS handshake for maximum coverage
- **Certificate Inventory** - Track managed/unmanaged/expired/expiring certificates
- **Export** - CSV and JSON export of discovered certificates
- **SSRF Protection** - Blocks scanning of internal addresses

### 🧰 Certificate Toolbox
- **SSL Checker** - Verify SSL certificates on any hostname (TLS version, cipher suite, expiry)
- **CSR Decoder** - Parse and display CSR contents
- **Certificate Decoder** - Analyze certificate details including PKCS7 bundles and PKCS12 files (v2.111)
- **Key Matcher** - Verify certificate and private key match
- **SSL Converter** - Convert between PEM, DER, PKCS#12, PKCS#7 formats

### 📊 Reports & Analytics
- **Executive PDF Report** - Multi-section PDF with cover page, risk assessment, compliance, charts (fpdf2/matplotlib)
- **Report Scheduler** - 6 report types with daily/weekly/monthly scheduling and email delivery
- **On-Demand Reports** - Generate and download CSV/JSON reports for certificates, CAs, compliance, audit
- **Stat Cards** - At-a-glance report overview with schedule status
- **Prometheus Metrics** - opt-in, bearer-gated `/metrics` endpoint (certificates, CAs, scheduler, webhooks, ACME) (v2.170)
- **Scheduler View** - admin view of background tasks with status and run-now (v2.170)
- **Webhook Delivery History** - per-endpoint delivery log with retry and a durable async queue (v2.170)

### 📡 Industry Standard Protocols
- **SCEP Server** - RFC 8894 compliant auto-enrollment for network devices
- **ACME Support** - Let's Encrypt compatible (certbot, acme.sh) with account management, ECDSA keys, EAB, auto-supersede on renewal (v2.92, v2.110), Renewal Information (ARI, RFC 9773) (v2.170)
- **EST Protocol** - RFC 7030 Enrollment over Secure Transport with full chain responses (v2.95)
- **TSA** - RFC 3161 Time Stamp Authority for trusted timestamps (v2.109)
- **Microsoft AD CS Integration** - CSR submission, status polling, Enroll on Behalf Of (v2.70, EOBO v2.93)
- **Windows Autoenrollment** - Native MS-XCEP/MS-WSTEP server: GPO machine & user autoenrollment, MMC/certreq enrollment against UCM without AD CS (v2.207)
- **OCSP** - Online Certificate Status Protocol responder
- **CRL/CDP** - Certificate Revocation List distribution points

### 🔒 Advanced Security
- **SSO** - LDAP, OAuth2 (Azure/Google/GitHub), SAML single sign-on with role mapping
- **WebAuthn/FIDO2** - Hardware security key support (YubiKey, Passkeys)
- **mTLS Authentication** - Mutual TLS certificate-based authentication
- **TOTP Two-Factor** - Time-based one-time passwords
- **Password Strength** - Visual strength indicator with policy enforcement
- **Session Management** - Timeout warning, force password change
- **Audit Logs** - Full action logging with hash chain integrity verification
- **Rate Limiting** - Brute force protection on all auth endpoints (v2.109)
- **CSP Headers** - Content Security Policy, X-Frame-Options (v2.109)
- **Account Lockout** - Configurable lockout on failed login attempts (v2.109)

### 👥 User & Group Management
- **RBAC** - 4 system roles (Admin, Operator, Auditor, Viewer) plus custom roles with granular permissions
- **User Groups** - Groups grant additional permissions on top of a user's role (effective permissions = role ∪ groups)
- **API Keys** - Generate keys for automation and integrations
- **Session History** - Track all login sessions

### 🎨 Modern Interface
- **6 Theme Variants** - 3 color themes × Light/Dark modes
- **Auto Dark Mode** - Follow system preference
- **Command Palette** - Ctrl+K global search with quick actions
- **Floating Detail Windows** - Draggable, resizable entity detail panels
- **Dashboard Charts** - Certificate activity, status distribution, day selector
- **Real-time Updates** - WebSocket-based live refresh
- **Responsive Design** - Mobile-first with adaptive layouts
- **Contextual Help** - Help modals on every page
- **9 Languages** - EN, FR, DE, ES, IT, PT, UK, ZH, JA

---

## 📚 Table of Contents

### Getting Started
- [Installation Guide](Installation-Guide)
- [Quick Start](Quick-Start)
- [First Steps](First-Steps)
- [User Manual](User-Manual)
- [Configuration](Configuration)

### Core Features
- [Certificate Authority Management](CA-Management)
- [CA Offline Mode](CA-Offline-Mode)
- [Certificate Operations](Certificate-Operations)
- [Certificate Export](Certificate-Export)
- [Deploy Hooks](Deploy-Hooks)
- [Certificate Templates](Certificate-Templates)
- [Code Signing](Code-Signing)
- [Certificate Toolbox](Certificate-Tools)
- [CRL & CDP Distribution](CRL-CDP)
- [AIA CA Issuers](AIA-CA-Issuers)
- [SCEP Server](SCEP-Server)
- [OCSP Responder](OCSP-Responder)
- [ACME Protocol Support](ACME-Support)
- [EST Protocol](EST-Protocol)
- [TSA — Timestamp Authority](TSA-Timestamp-Authority)
- [Certificate Transparency](Certificate-Transparency)
- [Microsoft CA Integration](Microsoft-CA-Integration)
- [Windows Autoenrollment](Windows-Autoenrollment)
- [Kubernetes & cert-manager Integration](Kubernetes-cert-manager)
- [Certificate Discovery](Certificate-Discovery)
- [Reports & Analytics](Reports)
- [Approval Workflows](Approval-Workflows)
- [Key Recovery (Escrow)](Key-Recovery)
- [SSH Certificate Authority](SSH-Certificate-Authority)
- [HSM Support](HSM-Support)

### User Interface
- [Dashboard Overview](Dashboard)
- [Theme Customization](Themes)
- [User Settings](User-Settings)
- [Audit Logs](Audit-Logs)

### Advanced Topics
- [Import & Export](Import-Export)
- [Import from OPNsense](Import-OPNsense)
- [SSO Configuration](SSO-Authentication)
- [mTLS Authentication](MTLS-Authentication)
- [WebAuthn/FIDO2](WebAuthn-Support)
- [Trust Store](Trust-Store)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Security Best Practices](Security)

### Administration
- [User Management](User-Management)
- [User Groups](User-Groups)
- [System Configuration](System-Config)
- [Database Backend](Database-Backend)
- [Backup & Restore](Backup-Restore)
- [Monitoring](Monitoring)

### Development
- [Building from Source](Building)
- [Contributing](Contributing)
- [Developer Patterns](Developer-Patterns)
- [API Reference](API-Reference)
- [Architecture](Architecture)

---

## 🚀 Quick Links

### Installation
- **Docker Hub**: `docker pull neyslim/ultimate-ca-manager:2.230`
- **GHCR**: `docker pull ghcr.io/neyslim/ultimate-ca-manager:2.230`
- **DEB**: `wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v2.230/ucm_2.230_all.deb`
- **RPM**: `wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v2.230/ucm-2.230-1.fc43.noarch.rpm`

### Access
- **Web UI**: `https://your-server:8443`
- **Default Credentials**: `admin` / `changeme123` ⚠️ **You must change on first login!**
- **GitHub**: [NeySlim/ultimate-ca-manager](https://github.com/NeySlim/ultimate-ca-manager)
- **Docker Hub**: [neyslim/ultimate-ca-manager](https://hub.docker.com/r/neyslim/ultimate-ca-manager)

---

## 📖 What's New

### v2.214 (Latest) ✨
Cumulative highlights of the 2.209 → 2.214 releases:
- **Externally-signed CAs (v2.214)** — a new CA creation mode for the offline-root / online-issuing-CA pattern: UCM generates the key pair (local or HSM) and a CA-type CSR, the external root signs it, and uploading the certificate activates the CA after strict checks (public key must match the stored private key, CA constraints enforced, automatic chain linking). Renewal re-issues a CSR from the same key. See [CA Management](CA-Management#-externally-signed-cas-csr-mode).
- **Certificate lifecycle correctness (v2.214)** — renewal is now **in-place** (`id`/`refid`/`created_at` stable, `renewed_at`/`renewed_times` history, superseded serials published on CRL/OCSP until their original expiry); revocations are persisted independently of certificate records and **survive deletion**; a **valid, non-revoked certificate can no longer be deleted** — revoke first (409 otherwise). Contributed by @gb-123-git & PMGA Tech LLP.
- **ACME proxy hardening (v2.213)** — `new-order` requires a kid (RFC 8555 §6.2) with orders bound to RFC 7638 thumbprints, positive owner matching on every proxied resource, exact upstream authorization matching, fail-closed challenge resolution, and upstream directory/nonce caching. ⚠️ Pending pre-2.213 jwk-signed proxy orders must be re-created (see the upgrade note in the CHANGELOG).
- **Operations** — discovery scans are bounded and restart-safe (v2.213); certificate/CSR bulk-action lists paginate, search and filter server-side (v2.213); API keys gained a proper revoke/delete lifecycle with "Last used" (v2.212); certificates have a mutable **display name** independent from the CN (v2.211).
- **ACME** — http-01 validation follows redirects (RFC 8555 §8.3, v2.212); bare private TLDs (`local`, `internal`) can be registered as local domains (v2.212); multiple ACME accounts per upstream directory URL and a Tencent DNSPod DNS provider (v2.210).
- **Fixes** — SSH certificates got the same deletion guard (v2.213); Azure Key Vault HSM key generation works again (v2.213); DEB/RPM upgrades keep manually installed Kerberos extras (v2.211); deleting certificates/CAs removes their on-disk files (v2.212).

### v2.208 ✨
Cumulative highlights of the 2.204 → 2.208 releases:
- **Native Windows autoenrollment (MS-XCEP + MS-WSTEP, v2.207)** — UCM serves the AD CS enrollment protocols: XCEP policy discovery and WSTEP issuance/renewal with three authentication bindings (WS-Security UsernameToken, client-certificate renewal, Kerberos/SPNEGO), an AD Connector to derive subjects for GPO's empty CSRs, and per-template autoenrollment flags (`autoenroll_enabled`, AD-derived subjects, AD-group Enroll ACL). v2.208 adds per-template pinned subject fields (C/ST/L/O/OU) and the KB5014754 SID security extension for strong certificate mapping. See [Windows Autoenrollment](Windows-Autoenrollment).
- **Community security audit (v2.204)** — direct private-key export moved behind the admin-only `read:private_keys` scope; ACME finalize validates every SAN **and** the CSR subject against the order (no smuggled emails/UPNs/extra CNs); the RSA ≥ 2048 / P-256+ key floor and EKU capping enforced on every issuance path; sub-CA creation gated on `write:cas` with pathLen clamping; opt-in `UCM_REQUIRE_DB_ENCRYPTION_KEY` / `UCM_REQUIRE_KEY_ENCRYPTION`; API keys capped to their owner's current permissions.
- **SCEP profiles (v2.204)** — multiple named enrollment endpoints (`/scep/<profile>/pkiclient.exe`), each bound to its own CA, template, encrypted challenge and approval policy.
- **ACME improvements** — per-EAB domain restrictions (v2.204), Custom Command DNS provider for DNS-01 (v2.205), **dns-persist-01** persistent DNS validation (v2.205), proxy resource-ownership enforcement (v2.205), optional pruning of replaced proxy certificates (v2.206).
- **Ops & PKI** — delegated OCSP responder certificates renew automatically (v2.204), CRL validity up to 5 years for offline CAs (v2.206), certificates record how they diverged from their template with a Template filter (v2.205), reverse-proxy trust decisions keyed on the real TCP peer (v2.205).
- **WebSocket security overhaul (v2.207)** — authenticated handshakes (fail-closed), server-managed permission-scoped rooms, periodic re-authentication, rate-limited subscriptions.

### v2.200 ✨
- **ACME client protocol coverage** — upstream revocation through the proxy, ARI consumption (RFC 9773), TLS-ALPN-01 challenges (RFC 8737) and IP identifiers (RFC 8738).
- **ACME server conformance (RFC 8555)** — registered error types, full order/authorization state machine, subproblem documents, contact validation, EAB `protected.url` verification.
- **Protocol hardening per RFC** — SCEP GetCert/GetCRL + signed GetNextCACert (RFC 8894), OCSP multi-certificate requests and cache invalidation on revocation (RFC 6960), EST strict content types (RFC 7030), TSA `reqPolicy` validation (RFC 3161), CT pre-certificate submission with embedded SCTs (RFC 6962), CAA `accounturi`/`validationmethods` enforcement (RFC 8657).
- **Security** — OIDC id_token verification against provider JWKS (fail-closed; configure the issuer in Settings → SSO before upgrading OIDC providers), ACME POST-as-GET enforced, name constraints enforced on every issuance path, delegated-authority EKUs restricted for protocol enrollees.

### v2.186 ✨
- **ACME proxy fixed on fresh installs** — `/acme/proxy/directory` and `/new-nonce` no longer 500 before any external CA account exists (lazy upstream account resolution; key-bearing operations still surface the configuration error).
- **Saner ACME timings** — the manual DNS-01 verify is capped at 30s (the background auto-poll keeps the full `dns_propagation_timeout`), and per-domain authorization polling is throttled to respect CA rate limits.
- **Contact-less proxy registration** — upstream account registration works again without a public contact email (RFC 8555 makes `contact` optional); preflight cleanup and key-reuse renewal fallback fixes.

### v2.185 ✨
- **Multi-CA ACME proxy endpoints (#170)** — each external CA account can expose its own proxy path at `/acme/proxy/<slug>/directory` (Let's Encrypt staging, production, ZeroSSL, … in parallel), alongside the legacy default endpoint. See [ACME Support → Per-CA proxy endpoints](ACME-Support#per-ca-proxy-endpoints-v2185).
- **Typed SAN validation on certificate issuance (#169)** — SAN entries are validated per type (DNS/IP/Email/URI/UPN) with cross-type hints; RSA 3072 and NIST P-384/P-521 join the Issue Certificate selector.
- **DNS-01 propagation fixes (#171)** — multi-string TXT records (Quad9) are joined before matching, `dns_propagation_timeout=0` really skips the pre-check, and per-resolver diagnostics are clearly informational.

### v2.184 ✨
- **Configurable RFC 5280 CA profile (#160)** — Create CA exposes signature digest and Key Usage / EKU with Let's Encrypt-style defaults; intermediate `notAfter` is clamped to the parent CA expiry.
- **ACME key source & staging preflight (#161, #162)** — reuse the same private key across renewals (DANE/TLSA), finalize with an external CSR (key never enters UCM), and dry-run requests against staging before touching production rate limits. See [ACME Support](ACME-Support#key-source-v2184).
- **Security fixes (#163)** — API keys can no longer carry permissions their creator lacks; mTLS enrollment ignores client-cert headers from untrusted peers.

### v2.183 ✨
- **Configurable HSTS (#154)** — enable/disable, `includeSubDomains` and `max-age` from Settings → Security or `UCM_HSTS_*` env overrides. See [Security](Security).
- **mTLS PKCS#12 export (#156)** and **SSH setup script hostname validation (#157)**.

### v2.182 / v2.181 / v2.180 ✨
- **Multi-CA ACME client (#147, #149, #150)** — manage several external ACME CA accounts (per-account EAB, default selection, per-CA timing), pick the CA per request, orders pinned to their CA so renewals stay on the same authority; custom directory + EAB honored for issuance; robust DNS-01 TXT verification via authoritative nameservers; auto-renewal expiry fix. See [ACME Support → External CA Accounts](ACME-Support#external-ca-accounts-v2181).

### v2.179
- **Dashboard scroll fix (#144)** — on narrow desktop viewports (where the sidebar pushes the grid below the large breakpoint) the lower dashboard widgets were clipped and unreachable; the grid now scrolls vertically when it overflows.
- **Lint toast cascade fix (#145)** — a failed certificate lint no longer spawns an unbounded stack of error toasts; notification callbacks are now stable and concurrent lint calls are guarded.
- **Diagnostic log bundle** — admin-only one-click download (Settings → About → Diagnostic) of `ucm.log` + `error.log` + `access.log` + systemd journal + a secret-free system diagnostic as a ZIP, with Bearer tokens, passwords, API tokens, JWTs and PEM private keys redacted. See [Monitoring → Diagnostic Log Bundle](Monitoring#diagnostic-log-bundle-v2179).
- See [Release Notes v2.179](Release-Notes-v2.179).

### Older releases
The full history back to v1.x lives in the [CHANGELOG](https://github.com/NeySlim/ultimate-ca-manager/blob/main/CHANGELOG.md) and the per-version Release-Notes pages (e.g. [v2.179](Release-Notes-v2.179), [v2.174](Release-Notes-v2.174), [v2.173](Release-Notes-v2.173), [v2.170](Release-Notes-v2.170)).

[See Full Changelog](https://github.com/NeySlim/ultimate-ca-manager/blob/main/CHANGELOG.md)

---

## 📊 System Information

| Property | Value |
|----------|-------|
| Latest Stable | 2.230 |
| Previous Stable | 2.207 |
| Python | 3.12+ (3.13 compatible) |
| Platform | Linux, Docker (multi-arch) |
| License | BSD-3-Clause |
| Repository | [GitHub](https://github.com/NeySlim/ultimate-ca-manager) |
| Docker Registry | [GHCR](https://github.com/NeySlim/ultimate-ca-manager/pkgs/container/ultimate-ca-manager) |

---

## 🎯 Additional Resources

- **[Release Notes](https://github.com/NeySlim/ultimate-ca-manager/releases)** - All versions
- **[v2.152 Release](https://github.com/NeySlim/ultimate-ca-manager/releases/tag/v2.152)** - Security + RFC compliance hardening pass (OCSP/CRL/ACME/EST/SCEP/TSA), 6 ACME server bypasses closed, 20+ resource APIs hardened, import paths now encrypt at rest
- **[v2.144 Release](https://github.com/NeySlim/ultimate-ca-manager/releases/tag/v2.144)** - Backend hardening: `key_codec` 26-site refactor, `commit_or_rollback()` for auth/mTLS/WebAuthn, `encrypt_text`/`decrypt_text` helpers, `exc_info=True` across silent excepts, generic release tooling + PostgreSQL CI matrix
- **[v2.143 Release](https://github.com/NeySlim/ultimate-ca-manager/releases/tag/v2.143)** - PostgreSQL migration runner hotfix (#103, #104); ACME proxy account key encrypted at rest (#105); cross-target validation extended to PostgreSQL
- **[v2.142 Release](https://github.com/NeySlim/ultimate-ca-manager/releases/tag/v2.142)** - Major security hardening sweep (16 fixes) + large modular refactor; PKCS12 `include_chain` honoured; Dashboard chart fix
- **[v2.141 Release](https://github.com/NeySlim/ultimate-ca-manager/releases/tag/v2.141)** - Admin lockout prevented on DB backend switch; `pg_dump` in Docker image
- **[v2.140 Release](https://github.com/NeySlim/ultimate-ca-manager/releases/tag/v2.140)** - SAN DB columns from final SAN list, on-disk certificate files
- **[v2.139 Release](https://github.com/NeySlim/ultimate-ca-manager/releases/tag/v2.139)** - ACME EAB credentials, custom DNS resolvers, ACME on private IPs, Kubernetes/cert-manager integration
- **[v2.130 Release](https://github.com/NeySlim/ultimate-ca-manager/releases/tag/v2.130)** - HSM-backed CAs (signing key never leaves the HSM)
- **[v2.128 Release](https://github.com/NeySlim/ultimate-ca-manager/releases/tag/v2.128)** - Custom EKU OIDs, persisted filters, server-side preferences, Windows SSH .ps1
- **[v2.127 Release](https://github.com/NeySlim/ultimate-ca-manager/releases/tag/v2.127)** - Native PostgreSQL backend, bidirectional migration UI, safety checks
- **[v2.109 Release](https://github.com/NeySlim/ultimate-ca-manager/releases/tag/v2.109)** - CT logs, OCSP delegated, TSA, CPS, security audit
- **[v2.107 Release](https://github.com/NeySlim/ultimate-ca-manager/releases/tag/v2.107)** - SoftHSM auto-register, CDP auto-enable, ACME Proxy
- **[v2.75 Release](Release-Notes-v2.75)** - Delta CRL, security audit, PDF templates
- **[v2.69 Release](Release-Notes-v2.69)** - Executive PDF reports, report scheduler, accessibility
- **[v2.68 Release](Release-Notes-v2.68)** - ACME wildcard CSR fix, cert import metadata, Discord UI fixes
- **[v2.52 Release](Release-Notes-v2.52)** - Certificate discovery and security hardening
- **[v2.50 Release](Release-Notes-v2.50)** - Login architecture redesign, mTLS auto-login
- **[Screenshots Gallery](https://github.com/NeySlim/ultimate-ca-manager/wiki)** - See v2.0 in action
- **[CI/CD Workflows](https://github.com/NeySlim/ultimate-ca-manager/actions)** - Build status

---

## 💡 Need Help?

- **Issues**: [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
- **Discussions**: [GitHub Discussions](https://github.com/NeySlim/ultimate-ca-manager/discussions)
- **Documentation**: This wiki

---

**Last Updated**: 2026-08-13  
**Maintained By**: NeySlim
