# Ultimate Certificate Manager - Wiki

![Version](https://img.shields.io/badge/version-2.242-brightgreen.svg)
![License](https://img.shields.io/badge/license-BSD--3--Clause%20%2B%20Commons%20Clause-green.svg)
![Docker](https://img.shields.io/badge/docker-multi--arch-blue.svg)
![CI/CD](https://img.shields.io/badge/CI%2FCD-automated-success.svg)

Welcome to the **Ultimate Certificate Manager (UCM)** documentation! This wiki provides comprehensive guides for all features.

> What changed recently: see the [latest release](https://github.com/NeySlim/ultimate-ca-manager/releases/latest) and [What's New](#-whats-new) below.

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
- **Microsoft Intune SCEP** - Per-device challenge validation for Intune-managed devices, Windows included (v2.209, Windows v2.232)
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
- **FIPS Mode (preview)** - `UCM_FIPS=1` runs on the OpenSSL 3.1.2 FIPS provider and refuses non-approved algorithms; UCM itself is not FIPS validated (v2.241)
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
- [FIPS Mode](FIPS-Mode)

### Administration
- [User Management](User-Management)
- [User Groups](User-Groups)
- [System Configuration](System-Config)
- [Database Backend](Database-Backend)
- [Backup & Restore](Backup-Restore)
- [Monitoring](Monitoring)
- [Notifications](Notifications)

### Development
- [Building from Source](Building)
- [Contributing](Contributing)
- [Developer Patterns](Developer-Patterns)
- [API Reference](API-Reference)
- [API Documentation](API-Documentation)
- [Architecture](Architecture)

---

## 🚀 Quick Links

### Installation
- **Docker Hub**: `docker pull neyslim/ultimate-ca-manager:2.242`
- **GHCR**: `docker pull ghcr.io/neyslim/ultimate-ca-manager:2.242`
- **DEB**: `wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v2.242/ucm_2.242_all.deb`
- **RPM** (Fedora): `wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v2.242/ucm-2.242-1.fc43.noarch.rpm`
- **RPM** (RHEL, AlmaLinux and Rocky Linux 9): `wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v2.242/ucm-el9-2.242-1.el9.noarch.rpm`

### Access
- **Web UI**: `https://your-server:8443`
- **Default Credentials**: `admin` / `changeme123` ⚠️ **You must change on first login!**
- **GitHub**: [NeySlim/ultimate-ca-manager](https://github.com/NeySlim/ultimate-ca-manager)
- **Docker Hub**: [neyslim/ultimate-ca-manager](https://hub.docker.com/r/neyslim/ultimate-ca-manager)

---

## 📖 What's New

- **[Latest release](https://github.com/NeySlim/ultimate-ca-manager/releases/latest)**: notes and packages of the current version
- **[CHANGELOG](https://github.com/NeySlim/ultimate-ca-manager/blob/main/CHANGELOG.md)**: every change, version by version
- **[Recently shipped](Roadmap#recently-shipped)**: one line per recent version, from 2.233 to 2.242
- **[Release Notes Archive](Release-Notes-Archive)**: highlights and notes of older versions

---

## 📊 System Information

| Property | Value |
|----------|-------|
| Latest Stable | 2.242 |
| Previous Stable | 2.241 |
| Python | 3.12+ (3.13 compatible) |
| Platform | Linux, Docker (multi-arch) |
| License | BSD-3-Clause with Commons Clause |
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
- **[v2.75 Release](Release-Notes-Archive#v275)** - Delta CRL, security audit, PDF templates
- **[v2.69 Release](Release-Notes-Archive#v269)** - Executive PDF reports, report scheduler, accessibility
- **[v2.68 Release](Release-Notes-Archive#v268)** - ACME wildcard CSR fix, cert import metadata, Discord UI fixes
- **[v2.52 Release](Release-Notes-Archive#v252)** - Certificate discovery and security hardening
- **[v2.50 Release](Release-Notes-Archive#v250)** - Login architecture redesign, mTLS auto-login
- **[Screenshots Gallery](https://github.com/NeySlim/ultimate-ca-manager/wiki)** - See v2.0 in action
- **[CI/CD Workflows](https://github.com/NeySlim/ultimate-ca-manager/actions)** - Build status

---

## 💡 Need Help?

- **Issues**: [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
- **Discussions**: [GitHub Discussions](https://github.com/NeySlim/ultimate-ca-manager/discussions)
- **Documentation**: This wiki

---

**Last Updated**: 2026-10-19  
**Maintained By**: NeySlim
