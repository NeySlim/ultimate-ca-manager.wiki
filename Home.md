# Ultimate Certificate Manager - Wiki

![Version](https://img.shields.io/badge/version-3.12-brightgreen.svg)
![License](https://img.shields.io/badge/license-AGPL--3.0--only-blue.svg)
![Docker](https://img.shields.io/badge/docker-multi--arch-blue.svg)
![CI/CD](https://img.shields.io/badge/CI%2FCD-automated-success.svg)

Welcome to the **Ultimate Certificate Manager (UCM)** documentation! This wiki provides comprehensive guides for all features.

> **UCM 3.12**, a build of **UCM 3.0 Phare**, is the current release. UCM 3.0 Phare brought a console rebuilt from the ground up, high availability, approvals on every enrollment protocol and Windows enrollment profiles per realm; 3.7 added a CA/Browser Forum mode, certificates as short as one minute and five new theme families; 3.8 deletes a CA with what it issued, reads certificates behind STARTTLS and puts limits on EAB credentials; 3.9 lifts the ten-year ceiling on validity, issues certificates and CAs without expiry, saves the certificates the SSL Checker finds and makes mTLS sign-in stable; 3.10 gives each certificate its own history again, completes a CA waiting here when its certificate signed elsewhere is imported, and makes write access to CAs include reading every CA; 3.11 adds six [setup assistants](Setup-Assistants) for the ACME proxy, a first PKI, SCEP and Intune, deployment to a server, SSO and a Windows forest, keeps the last administrator from being demoted or removed, and refuses at save time the settings that could only fail later; 3.12 issues certificates to Apple devices that prove their identity by a hardware attestation, lets ACME clients renew without approval under a policy that requires one, tags CAs, imports ZIP and TAR archives, lets a custom role inherit from a built-in one, accepts 2FA backup codes at sign-in and gives key recovery approvals an end. See [What's New](#whats-new) below, and read [Upgrading from 2.x](#upgrading-from-2x) before you upgrade.

📋 See the [Roadmap](Roadmap) for planned and proposed features.

---

## Screenshots

### Overview
![Overview](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/dashboard-dark.png)

### Certificates with the Inspector
![Certificates](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/certificates-detail.png)

### Certificate Comparison
![Compare](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/compare.png)

### Search and Navigate (Ctrl K)
![Search](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/search.png)

### Certificate Tools
![Certificate Tools](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/certificate-tools.png)

### Certificate Discovery
![Discovery](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/discovery.png)

### Mobile & Tablet Support
| Mobile | Tablet |
|--------|--------|
| ![Mobile](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/mobile-dashboard.png) | ![Tablet](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/tablet-certificates.png) |

---

## Key Features

### Complete PKI Infrastructure
- **Full CA Management** - Create, import, manage Certificate Authorities with hierarchy support
- **Certificate Lifecycle** - Generate, sign, revoke, renew, export certificates
- **Any Validity** - Certificates from 60 seconds, certificates and CAs up to an end before 9999-12-31, with no ceiling but the issuing CA's end and the administrator's policies; roots, sub-CAs under them, certificates, signed CSRs and templates without expiry (notAfter 99991231235959Z, RFC 5280) ([#497](https://github.com/NeySlim/ultimate-ca-manager/issues/497), 3.9)
- **CA Tree Deletion** - A CA deleted together with the sub-CAs and certificates it issued, in one transaction, once its name is typed ([#490](https://github.com/NeySlim/ultimate-ca-manager/issues/490), 3.8)
- **CSR Management** - Create, import, sign Certificate Signing Requests
- **Externally Signed CAs** - A CA waiting for its certificate is completed by importing it, found by its key, from a file, Smart Import or OPNsense, never stored again as a keyless copy ([#504](https://github.com/NeySlim/ultimate-ca-manager/issues/504), 3.10)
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
- **CA Tags** - A free tag per CA, inherited by its sub-CAs, that filters the CA and certificate lists ([#499](https://github.com/NeySlim/ultimate-ca-manager/issues/499), 3.12)
- **Archive Import** - Smart Import reads the certificates, keys and CSRs of a ZIP, TAR or TAR.GZ ([#502](https://github.com/NeySlim/ultimate-ca-manager/issues/502), 3.12)
- **Approval Workflows** - Policy-based certificate issuance with approval enforcement (v2.77)
- **Conformance Linting** - per-certificate checks against RFC 5280 and CA/Browser Forum Baseline Requirements via pkilint/zlint, informative-only (v2.170)

### SSH Certificate Authority (v2.127)
- **SSH CA Management** - Create and manage SSH Certificate Authorities (Ed25519, RSA, ECDSA)
- **Certificate Signing** - Sign user and host SSH certificates with principals, validity, extensions
- **Import Support** - Import existing SSH CAs and certificates
- **Setup Scripts** - curl-friendly one-command server trust setup
- **HSM Keys** - SSH CAs on an RSA or NIST ECDSA key of an HSM provider, the private key never leaving the token (3.0)
- **Max TTL as Policy** - A duration beyond the CA's maximum TTL is refused instead of cut; under a CA without maximum, certificates without expiry, withdrawn by the KRL ([#497](https://github.com/NeySlim/ultimate-ca-manager/issues/497), 3.9)

### Certificate Discovery
- **Network Scanning** - Find TLS certificates on hosts, IPs, and CIDR subnets
- **Quick Scan** - Instant scan without saving a profile
- **Scan Profiles** - Reusable scan configurations with scheduling
- **SNI Probing** - Multi-hostname TLS handshake for maximum coverage
- **STARTTLS** - Certificates behind SMTP, IMAP, POP3, LDAP and FTP, chosen by port or per scan ([#496](https://github.com/NeySlim/ultimate-ca-manager/issues/496), 3.8)
- **Certificate Inventory** - Track managed/unmanaged/expired/expiring certificates
- **Export** - CSV and JSON export of discovered certificates
- **SSRF Protection** - Outgoing connections to user-supplied URLs (webhooks, SSO, ACME, imports) refuse cloud metadata endpoints and loopback; private networks stay reachable, and discovery scans of private and loopback addresses are allowed by design

### Certificate Toolbox
- **SSL Checker** - Verify the certificates of any number of hosts (TLS version, cipher suite, expiry), STARTTLS included (3.8); download them as one ZIP or import them at once, with the CAs bound for the trust store shown with their fingerprints first ([#480](https://github.com/NeySlim/ultimate-ca-manager/issues/480), 3.9)
- **CSR Decoder** - Parse and display CSR contents
- **Certificate Decoder** - Analyze certificate details including PKCS7 bundles and PKCS12 files (v2.111)
- **Key Matcher** - Verify certificate and private key match
- **SSL Converter** - Convert between PEM, DER, PKCS#12, PKCS#7 formats

### Reports & Analytics
- **Executive PDF Report** - Multi-section PDF with cover page, risk assessment, compliance, charts (fpdf2/matplotlib)
- **Report Scheduler** - 6 report types with daily/weekly/monthly scheduling and email delivery
- **On-Demand Reports** - Generate and download CSV/JSON reports for certificates, CAs, compliance, audit
- **Report Queue** - Scheduled reports grouped by their next run, each with its schedule, current figure and preview (3.0)
- **Prometheus Metrics** - opt-in, bearer-gated `/metrics` endpoint (certificates, CAs, scheduler, webhooks, ACME) (v2.170)
- **Scheduler View** - admin view of background tasks with status and run-now (v2.170)
- **Webhook Delivery History** - per-endpoint delivery log with retry and a durable async queue (v2.170)

### Industry Standard Protocols
- **SCEP Server** - RFC 8894 compliant auto-enrollment for network devices
- **Microsoft Intune SCEP** - Per-device challenge validation for Intune-managed devices, Windows included (v2.209, Windows v2.232)
- **ACME Support** - Let's Encrypt compatible (certbot, acme.sh) with account management, ECDSA keys, EAB, auto-supersede on renewal (v2.92, v2.110), Renewal Information (ARI, RFC 9773) (v2.170), EAB credentials limited to validation types and profiles with issuance limits ([#491](https://github.com/NeySlim/ultimate-ca-manager/issues/491), 3.8), and a client order's DNS provider changed in place ([#495](https://github.com/NeySlim/ultimate-ca-manager/issues/495), 3.8)
- **ACME Device Attestation** - Certificates for listed Apple devices, on a key their hardware protects and Apple attests (`device-attest-01`, an IETF draft); see [ACME Support](ACME-Support#apple-device-attestation-312) ([#515](https://github.com/NeySlim/ultimate-ca-manager/issues/515), 3.12)
- **EST Protocol** - RFC 7030 Enrollment over Secure Transport with full chain responses (v2.95)
- **Approvals on Every Protocol** - A policy that requires approval holds ACME, EST, SCEP and WSTEP requests in the approval queue, each client told so in its own protocol's terms (3.0); a policy can let ACME renewals near expiry through ([#514](https://github.com/NeySlim/ultimate-ca-manager/issues/514), 3.12)
- **TSA** - RFC 3161 Time Stamp Authority for trusted timestamps (v2.109)
- **Microsoft AD CS Integration** - CSR submission, status polling, Enroll on Behalf Of (v2.70, EOBO v2.93)
- **Windows Autoenrollment** - Native MS-XCEP/MS-WSTEP server: GPO machine & user autoenrollment, MMC/certreq enrollment against UCM without AD CS (v2.207), configured in enrollment profiles per realm with several Active Directory connectors (3.0)
- **OCSP** - Online Certificate Status Protocol responder
- **CRL/CDP** - Certificate Revocation List distribution points

### Advanced Security
- **SSO** - LDAP, OAuth2 (Azure/Google/GitHub), SAML single sign-on with role mapping; Microsoft Entra multi-tenant sign-in, a test sign-in before enabling a provider, and one account opened by several providers (3.0)
- **WebAuthn/FIDO2** - Hardware security key support (YubiKey, Passkeys)
- **mTLS Authentication** - Mutual TLS certificate-based authentication, stable since 3.9; revoking a client certificate or its CA closes the sessions it opened (3.8, 3.9)
- **Two-Factor** - TOTP codes, or a security key as second factor since 2.243; backup codes accepted at sign-in, at unlock and to disable 2FA ([#518](https://github.com/NeySlim/ultimate-ca-manager/issues/518), 3.12)
- **Password Strength** - Visual strength indicator with policy enforcement
- **Session Management** - Timeout warning, force password change, session lock on demand (Alt+Shift+L) that the server keeps until the account unlocks it (3.0)
- **No Default Password** - The first administrator's password is provided at installation or generated into a file readable only on the host, and must then be changed at first login (3.0)
- **Audit Logs** - Full action logging, chained and sealed with a key derived from the master key since 2.243, with integrity verification; the entries of one object by `resource_id`, and certificate, CA, template and SSH ids never reused, so each object keeps its own history ([#503](https://github.com/NeySlim/ultimate-ca-manager/issues/503), 3.10)
- **FIPS Mode** - `UCM_FIPS=1` with the `-fips` image runs on the OpenSSL FIPS Provider 3.5.9 (CMVP #5586), which approves ML-DSA, Ed25519 and Ed448; the DEB and RPM packages can run on the FIPS module of RHEL 9 or Ubuntu 24.04 Pro; UCM itself is not a validated module (v2.241, 3.5.9 in 3.0)
- **Compliance Profiles** - Per-CA policies aligned with ANSSI PG-083, BSI TR-02102-1 and the ECCG agreed mechanisms, with a preflight before attaching one (v2.244)
- **Rate Limiting** - Brute force protection on all auth endpoints (v2.109)
- **CSP Headers** - Content Security Policy, X-Frame-Options (v2.109)
- **Account Lockout** - Configurable lockout on failed login attempts (v2.109)
- **SBOM** - A CycloneDX SBOM for every package and image of each release (3.0)

### User & Group Management
- **RBAC** - 5 built-in roles (Admin, Operator, Auditor, Viewer, No access) plus custom roles with granular permissions, which can be limited to chosen CAs, applied on top of the built-in role; `write:cas` reads every CA ([#504](https://github.com/NeySlim/ultimate-ca-manager/issues/504), 3.10); a custom role can inherit from Operator, Auditor or Viewer ([#516](https://github.com/NeySlim/ultimate-ca-manager/issues/516), 3.12)
- **User Groups** - Groups grant additional permissions on top of a user's role (effective permissions = role ∪ custom role ∪ groups)
- **API Keys** - Generate keys for automation and integrations
- **Session History** - Track all login sessions

### High Availability (3.0)
- **Two or More Nodes** - `UCM_HA=1` runs UCM on several nodes sharing one PostgreSQL database, with Docker, Docker Compose, the DEB and RPM packages or the Helm chart (`ha.enabled`); a single instance stays the default
- **One Elected Scheduler** - One node runs the scheduled tasks, so scheduled work runs once; sessions, locks and real-time events are shared
- **Changes on Every Node** - Settings, private-key encryption, the HTTPS certificate and Kerberos keytabs changed on one node reach every node
- **Backups From Any Node** - Backups and restores run from any node
- **Rolling Updates** - DEB and RPM nodes are updated one at a time, each from a verified download
- **Health Endpoints** - Readiness, liveness and leader for load balancers and Kubernetes

See [High Availability](High-Availability).

### Modern Interface (3.0)
- **Top Bar** - Overview, Certificates, Authorities and Activity, the **Modules** menu in four groups (PKI, Protocols, Governance, Administration), up to three pinned modules, search, notifications, help and the account menu
- **Status Bar** - Version, HA node, live connection, and what is pending or running
- **Overview** - Four headline figures and ten cards (work queue, automation health, issuances by source, expiry horizon, compliance, revocation coverage, hierarchy, latest operations, authorities and HSM, revocations per day), shown, hidden and reordered per user
- **Inspector** - Objects open in a tabbed dock beside or under every list, several at a time; the address keeps them, so a reload or a shared link reopens the same view
- **Detached Windows** - A certificate, an authority or a request opens in its own window over the page
- **Compare** - Two to four certificates side by side, the differences marked
- **Search** - Ctrl K lists pages, actions and objects
- **Certificate Comment** - A plain-text comment on each certificate, found by the list and the search
- **Seven Themes** - Atelier, Aurore, Sunset, Métal, Verre, Encre and Phosphore, each dark, light or following the system, with an instance default set by the administrator; see [Themes](Themes)
- **Real-time Updates** - WebSocket-based live refresh
- **Responsive Design** - Phone and tablet layouts, with a module picker on a phone
- **Setup Assistants** - Six dialogs for the ACME proxy, a first PKI, SCEP and Intune, deployment to a server, SSO and a Windows forest, each ending with the values and commands to copy; see [Setup Assistants](Setup-Assistants) (3.11)
- **Built-in Help** - Help of the current page in a dialog, and a full guide in its own tab, in English, French, Spanish, Russian and Chinese
- **10 Languages** - EN, FR, DE, ES, IT, PT, UK, RU, ZH, JA

---

## Table of Contents

### Getting Started
- [Installation Guide](Installation-Guide)
- [Quick Start](Quick-Start)
- [First Steps](First-Steps)
- [Setup Assistants](Setup-Assistants)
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
- [TSA (Timestamp Authority)](TSA-Timestamp-Authority)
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
- [Overview (Dashboard)](Dashboard)
- [Themes](Themes)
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
- [Compliance Profiles](Compliance-Profiles)

### Administration
- [User Management](User-Management)
- [User Groups](User-Groups)
- [System Configuration](System-Config)
- [Database Backend](Database-Backend)
- [High Availability](High-Availability)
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

## Quick Links

### Installation
- **Docker Hub**: `docker pull neyslim/ultimate-ca-manager:3.12` (or `:3` to follow the 3.x releases, `:3.12-fips` and `:3-fips` for the FIPS image)
- **GHCR**: `docker pull ghcr.io/neyslim/ultimate-ca-manager:3.12`
- **Helm**: `helm install ucm oci://ghcr.io/neyslim/charts/ucm --version 3.12.0`
- **DEB**: `wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v3.12/ucm_3.12_all.deb`
- **RPM** (Fedora): `wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v3.12/ucm-3.12-1.fc43.noarch.rpm`
- **RPM** (RHEL, AlmaLinux and Rocky Linux 9): `wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v3.12/ucm-el9-3.12-1.el9.noarch.rpm`
- **RPM** (RHEL, AlmaLinux and Rocky Linux 10): `wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v3.12/ucm-el10-3.12-1.el10.noarch.rpm`

Newer releases may exist: see the [latest release](https://github.com/NeySlim/ultimate-ca-manager/releases/latest).

### Access
- **Web UI**: `https://your-server:8443`
- **First login**: `admin`, with the password you provided at installation or the one UCM generated at its first start: `sudo cat /opt/ucm/data/initial-admin-password` (Docker: `docker exec ucm cat /opt/ucm/data/initial-admin-password`). A generated password must be changed at first login. There is no default password. See [Installation Guide](Installation-Guide#first-access).
- **GitHub**: [NeySlim/ultimate-ca-manager](https://github.com/NeySlim/ultimate-ca-manager)
- **Docker Hub**: [neyslim/ultimate-ca-manager](https://hub.docker.com/r/neyslim/ultimate-ca-manager)

---

## Upgrading from 2.x

- **Start from 2.254.** UCM 3.0 upgrades a database last started by UCM 2.254 (any 2.254.N), nothing older: from an earlier 2.x, install 2.254 and start it once first. The DEB and RPM packages refuse to install over a UCM older than 2.254.
- **Docker asks first.** The `latest` tag now points to 3.x. Started on a 2.254 database, the image stops without changing anything until `UCM_ACCEPT_MAJOR_UPGRADE=3` is set; to stay on 2.x, use the tag `2`.
- **Back up first.** A SQLite database is copied before the upgrade (`ucm.db.2.254-before-3.0`); a PostgreSQL database is not, so run `pg_dump` first. Keep a backup archive taken by 2.254 too: 2.254 cannot read the archives 3.0 writes.
- **Approval policies now hold protocol requests**, and some API answers change (decimal `serial_number`, Windows enrollment profiles, `202` jobs for long backups and restores).

Read [UPGRADE.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/UPGRADE.md#upgrading-to-v30) before you upgrade.

---

## Upgrading to 3.12

Migrations run at startup. Device attestation and ACME renewals without approval are off after the upgrade.

- **Key recovery approvals expire** ([#520](https://github.com/NeySlim/ultimate-ca-manager/issues/520)): an approval stands seven days. One given more than seven days before the upgrade and never used is expired as soon as 3.12 starts, and needs a new request. **Approval valid for (hours)** (**Settings → Security**, 1 to 720) applies to the approvals that follow. See [Key Recovery](Key-Recovery#an-approval-expires-312).
- **API: an unreadable body is refused** ([#520](https://github.com/NeySlim/ultimate-ca-manager/issues/520)): an action that works without a body, sent one that is not a JSON object, answers `400` and does nothing, where it went ahead on default values. If a script calls these actions with a body, check that it sends a JSON object with `Content-Type: application/json`. The actions are listed in the [API Reference](API-Reference#actions-that-refuse-an-unreadable-body-312).
- **Custom roles under a built-in role** ([#516](https://github.com/NeySlim/ultimate-ca-manager/issues/516)): a role already placed under a built-in one keeps exactly its rights, now as its own permissions, without a parent. Reload an Access Control page left open, and drop `inherits_from` from any script that sends a whole role back: the old value would place the role under the built-in one again, with all its rights. See [User Management](User-Management#inheriting-from-a-role-312).
- **CA tags** ([#499](https://github.com/NeySlim/ultimate-ca-manager/issues/499)): nothing changes until a CA is tagged. See [CA Management](CA-Management#ca-tags-312).
- **High availability**: update every node before turning device attestation on, relying on the end of a key recovery approval or on the `ca_tag` filter, and take a new backup once every node runs 3.12. See [High Availability](High-Availability#updating-a-cluster-to-312).

Read [UPGRADE.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/UPGRADE.md#upgrading-to-v312) for the details, and the [CHANGELOG](https://github.com/NeySlim/ultimate-ca-manager/blob/main/CHANGELOG.md) for every fix.

---

## Upgrading to 3.11

Several saves that used to pass now answer `400`, with the reason in `details.reason`. A configuration already stored that way is not changed: its page shows a notice until it is fixed.

- **Scheduled backups need a backup password** (`backup_password_required`); clearing the password while the schedule stays on is refused (`backup_schedule_active`). See [Backup and Restore](Backup-Restore#scheduled-backups-need-a-password-311).
- **Expiry alerts need a recipient** (`recipients_required`); **Check Now** says no e-mail is sent instead of 0 alerts sent. See [Notifications](Notifications).
- **EST: a username needs a password** (`est_password_required`), and a username with a colon is refused (`est_username_invalid`). See [EST Protocol](EST-Protocol).
- **SCEP: auto-approval needs a challenge** (`scep_challenge_required`) unless Intune validates the requests or `UCM_SCEP_ALLOW_NO_CHALLENGE` is set. See [SCEP Server](SCEP-Server).
- **Approval policies are checked when saved**: `min_approvers` from 1 to 10, an existing approval group, and no more approvals than the users who can give them. See [Approval Workflows](Approval-Workflows).
- **Values strict X.509 readers refuse are no longer issued** (non-ASCII e-mail address, domainComponent or subjectAltName entry, empty subjectAltName, off-alphabet serialNumber). Certificates already stored with them still work in 3.11; the **Automation health** card of the Overview counts them: renew or reissue them. See [Certificate Operations](Certificate-Operations#values-strict-x509-readers-refuse-311).
- **The SSO role sync no longer demotes the last active administrator**; the sign-in records `role_change_skipped`. See [SSO](SSO-Authentication).
- **Approved certificates can renew automatically** once **Approved requests** is added to the renewal sources ([#510](https://github.com/NeySlim/ultimate-ca-manager/issues/510)); it is not among the default sources.
- **Windows enrollment can be withdrawn** ([#511](https://github.com/NeySlim/ultimate-ca-manager/issues/511)): the last profile, the default one included, is deleted when no valid certificate depends on it, then **Withdraw Windows enrollment** turns the services off. See [Windows Autoenrollment](Windows-Autoenrollment#withdrawing-windows-enrollment-311).
- **Outbound URLs**: a URL whose host two URL parsers read differently is now refused wherever an outbound URL is set, and an ACME proxy upstream is matched on its full origin, port included.

Read [UPGRADE.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/UPGRADE.md#upgrading-to-v311) for every API change, and the [CHANGELOG](https://github.com/NeySlim/ultimate-ca-manager/blob/main/CHANGELOG.md) for every fix.

---

## What's New

- **[UCM 3.12 release notes](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/releases/3.12.md)**: what the current release brings
- **[Upgrading to 3.12](#upgrading-to-312)**: approvals that expire, bodies now refused, and what to know in HA
- **[Upgrading to 3.11](#upgrading-to-311)**: the saves refused since 3.11
- **[UCM 3.0 Phare release notes](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/releases/3.0.md)**: what the 3.0 release brings and how to upgrade from 2.x
- **[Latest release](https://github.com/NeySlim/ultimate-ca-manager/releases/latest)**: notes and packages of the current version
- **[CHANGELOG](https://github.com/NeySlim/ultimate-ca-manager/blob/main/CHANGELOG.md)**: every change, version by version
- **[Roadmap](Roadmap)**: what is planned next
- **[Release Notes Archive](Release-Notes-Archive)**: highlights and notes of older versions, one line per version from 2.233 to 2.254

---

## System Information

| Property | Value |
|----------|-------|
| Latest Stable | 3.12 |
| 2.x maintenance | 2.254.N, security fixes only |
| Python | 3.12+ (3.13 compatible) |
| Platform | Linux (DEB, RPM), Docker (amd64, arm64), Kubernetes (Helm chart) |
| License | AGPL-3.0-only (commercial licence available) |
| Repository | [GitHub](https://github.com/NeySlim/ultimate-ca-manager) |
| Docker Registry | [Docker Hub](https://hub.docker.com/r/neyslim/ultimate-ca-manager), [GHCR](https://github.com/NeySlim/ultimate-ca-manager/pkgs/container/ultimate-ca-manager) |

---

## Additional Resources

- **[Release Notes](https://github.com/NeySlim/ultimate-ca-manager/releases)** - Recent versions, with packages and images
- **[Release Notes Archive](Release-Notes-Archive)** - Older versions
- **[CI/CD Workflows](https://github.com/NeySlim/ultimate-ca-manager/actions)** - Build status

---

## Need Help?

- **Issues**: [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
- **Discussions**: [GitHub Discussions](https://github.com/NeySlim/ultimate-ca-manager/discussions)
- **Documentation**: This wiki

---

**Last Updated**: 2026-12-24  
**Maintained By**: NeySlim
