# Roadmap

Planned features for Ultimate Certificate Manager. Items here are **not
commitments and carry no dates**: they show the direction of the project and
may change. Shipped features are listed in the
[CHANGELOG](https://github.com/NeySlim/ultimate-ca-manager/blob/main/CHANGELOG.md)
and the [GitHub Releases](https://github.com/NeySlim/ultimate-ca-manager/releases).

## Planned

- **High Availability / Clustering**: an active-passive or active-active
  deployment. UCM runs as a single instance today (see the
  [FAQ](FAQ#can-ucm-be-deployed-in-high-availability-ha)).
- **Post-Quantum Cryptography**: ML-KEM and SLH-DSA key types (ML-DSA ships since v2.248)
  (NIST FIPS 203, 204 and 205), requested in
  [#396](https://github.com/NeySlim/ultimate-ca-manager/issues/396).
- **CMP Protocol (RFC 4210)**: Certificate Management Protocol support.
- **Central management console**: a separate console, outside UCM itself,
  that registers, monitors and administers several UCM instances (Docker or
  DEB/RPM): status, version, database settings, start and stop, while each
  instance keeps its own keys and database, requested in
  [#403](https://github.com/NeySlim/ultimate-ca-manager/issues/403).

## Recently shipped

- **v2.251**: the scheduled tasks run in a process of their own, so a long
  backup or renewal no longer stalls requests; signature digests follow the
  template, the CA key and the policies on every issuance protocol, and
  server-generated keys follow the CA ([#397](https://github.com/NeySlim/ultimate-ca-manager/issues/397));
  thirteen DNS providers follow their documented APIs again; ECDSA templates
  enrol from Windows over XCEP/WSTEP; the ACME client renews in place, keeps
  its finalization key, resumes interrupted orders and refuses a key revoked as
  compromised whatever the issuer; backups carry ACME orders, approval and key
  recovery requests, and a restore matches rows by name and cleans what a
  replacement removes; Ed25519 and Ed448 CA keys
  ([#436](https://github.com/NeySlim/ultimate-ca-manager/issues/436)) and
  custom X.509 extensions on templates
  ([#437](https://github.com/NeySlim/ultimate-ca-manager/issues/437))
- **v2.249**: each SSH CA names its certificates `principals@CA name` unless
  it lets requesters choose ([#432](https://github.com/NeySlim/ultimate-ca-manager/issues/432));
  the ACME client no longer doubles its orders at each renewal and follows
  RFC 9773 for ARI identifiers; backups carry HSM PINs and tokens across
  installations; with the HTTP protocol port set to 0, CRL, OCSP and AIA URLs
  use port 80 instead of `:0` ([#434](https://github.com/NeySlim/ultimate-ca-manager/pull/434))
- **v2.248**: post-quantum ML-DSA (FIPS 204) keys for CAs, certificates, CSRs
  and templates, in software or on PKCS#11 3.2, OpenBao and Google Cloud KMS,
  with ACME, EST, SCEP, WSTEP/XCEP and the TSA; RFC 9763 hybrid pairs; Windows
  renewal over WSTEP; a CA can be hidden from the manual issuance pickers and
  a template, a system one included, can be deactivated
- **v2.247**: cross-signed CA certificates with a chain chosen per export,
  deployment, ACME order and EST; a root imported without its key is shown
  and every CA picker says what it leaves out; PKCS#11 module details, SoftHSM
  refused in FIPS mode; ACME DNS-01 for a domain and its wildcard, with Hetzner
  and six other DNS providers keeping several TXT values per name
- **v2.246**: an optional DNS UPDATE (RFC 2136) listener lets standard
  rfc2136 solvers answer DNS-01 through the ACME proxy with per-account TSIG
  keys; authorization deactivation (RFC 8555 §7.5.2); a known account key
  gets its account back before any EAB check; each PostgreSQL worker opens
  its own database connections
- **v2.244**: per-CA compliance profiles aligned with ANSSI, BSI and the ECCG
  agreed mechanisms, with a preflight; RSA-PSS signatures per CA; RSA-3072 by
  default for new CAs; Brainpool curves; qcStatements and policy OIDs in
  templates, ETSI linting and a declared HSM certification; SAML role mapping
  reads the assertion groups and can grant custom roles
  ([#408](https://github.com/NeySlim/ultimate-ca-manager/issues/408)); EST
  fixes for FortiGate ([#405](https://github.com/NeySlim/ultimate-ca-manager/issues/405)).
- **v2.243**: UCM is now licensed under AGPL-3.0-only, with a commercial
  licence; policies can put revocations and renewals under approval; a
  security key can be the second factor; the web interface and management API
  can be restricted to listed networks ([#402](https://github.com/NeySlim/ultimate-ca-manager/issues/402));
  custom roles and default groups grant their permissions; WSTEP enrollment
  works in FIPS mode ([#404](https://github.com/NeySlim/ultimate-ca-manager/issues/404));
  Plesk DNS provider ([#401](https://github.com/NeySlim/ultimate-ca-manager/pull/401)).
- **v2.242**: FIPS mode hardening: the module is installed with `-pedantic`
  (Extended Master Secret, DRBG digest restriction), TLS no longer offers
  X25519 or X448, SSH deployments and PostgreSQL connections stay inside the
  module (no Ed25519 host keys, no GSSAPI encryption); a dismissible Ko-fi card
  for administrators; DEB and RPM upgrades stop the service while the Python
  environment is rebuilt. See [FIPS Mode](FIPS-Mode).
- **v2.241**: FIPS mode (preview) with `UCM_FIPS=1` on the OpenSSL 3.1.2 FIPS
  provider (UCM itself is not FIPS validated), a `-fips` Docker build, DEB and
  RPM packages built against the system OpenSSL on RHEL 9 and Ubuntu 24.04, a
  readiness check, and an RPM for RHEL, AlmaLinux and Rocky Linux 9; feedback
  on [#399](https://github.com/NeySlim/ultimate-ca-manager/issues/399). See
  [FIPS Mode](FIPS-Mode) and the [Installation Guide](Installation-Guide).
- **v2.240**: policies restrict signature hashes as well as key types on every
  issuance path, passwords and enrollment secrets are hashed with PBKDF2, the
  Docker image moves to Debian 13, DNS-01 waits for every authoritative
  nameserver, and no path silently falls back to RSA-2048. See
  [Approval Workflows](Approval-Workflows#policies).
- **v2.239**: UCM serves the HTTP-01 file of its pending Let's Encrypt orders
  and renews HTTP-01 orders automatically; DNS-01 checks can be limited to the
  system resolver or to listed resolvers. See
  [ACME Support](ACME-Support#http-01-challenge).
- **v2.238**: names can be added when signing a CSR, the trust store removes a
  filtered selection at once, expiry e-mails can leave out ACME certificates,
  and audit log retention purges only once an administrator sets it. See
  [Certificate Operations](Certificate-Operations) and
  [Audit Logs](Audit-Logs#log-retention).
- **v2.237**: remote syslog can be switched to TCP and its framing changed, and
  the login page keeps its SSO buttons when the provider list fails to load. See
  [Audit Logs](Audit-Logs#remote-syslog-forwarding).
- **v2.236**: short-lived certificates end to end: an ACME default profile, a
  validity chosen at renewal, auto-renewal in the last third of a certificate's
  lifetime, CAs of any number of days, and SMTP over implicit TLS (port 465).
  See [ACME Support](ACME-Support#certificate-profiles) and
  [CA Management](CA-Management).
- **v2.235**: a SCEP profile with a static challenge and Intune validation off
  saves again. See [SCEP Server](SCEP-Server).
- **v2.234**: every secret under the master key, with **Encrypt remaining
  keys** for those stored before encryption was enabled; templates keep all
  their fields across export and import; a PostgreSQL installation keeps
  starting when pip brings SQLAlchemy 2.1. See [Security](Security) and
  [Certificate Templates](Certificate-Templates).
- **v2.233**: CRLs deployed over SSH/SFTP, Intune app registrations shared
  between SCEP profiles, an Active Directory Connector with several domain
  controllers, and DER signatures from EC keys in PKCS#11 and Azure Key Vault
  HSMs. See [Deploy Hooks](Deploy-Hooks) and
  [SCEP Server](SCEP-Server#mdm-systems).

Microsoft Intune SCEP challenge validation shipped in v2.209, and Windows
devices enroll through Intune since v2.232. Native Windows autoenrollment
(MS-XCEP and MS-WSTEP) shipped in v2.207: see
[Windows Autoenrollment](Windows-Autoenrollment). Older versions are in the
[Release Notes Archive](Release-Notes-Archive).

---

*Want to influence the roadmap? Open an [enhancement issue](https://github.com/NeySlim/ultimate-ca-manager/issues/new).*
