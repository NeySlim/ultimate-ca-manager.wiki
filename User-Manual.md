# UCM User Manual

Complete guide for using Ultimate Certificate Manager.

---

## Table of Contents

1. [Login and Interface](#login-and-interface)
2. [Overview](#overview)
3. [CA Management](#ca-management)
4. [Certificate Management](#certificate-management)
5. [Reports](#reports)
6. [SCEP Server](#scep-server)
7. [User Management](#user-management)
8. [System Settings](#system-settings)
9. [Common Operations](#common-operations)

---

## Login and Interface

### First Login

1. **Access UCM**
   ```
   https://<your-server>:8443
   ```

2. **Initial credentials**
   - **Username**: `admin` (or the value of `INITIAL_ADMIN_USERNAME`)
   - **Password**: the one you provided at installation (`INITIAL_ADMIN_PASSWORD_FILE` or `INITIAL_ADMIN_PASSWORD`), or the one UCM generated at its first start, read on the host with `sudo cat /opt/ucm/data/initial-admin-password` (Docker: `docker exec ucm cat /opt/ucm/data/initial-admin-password`). UCM has no default password.

   ⚠️ **Important**: a generated password must be changed at first login. Until then the server refuses every other request of that session, API included. See [First Access](Installation-Guide#first-access).

3. **Accept self-signed certificate**
   - Your browser will display a warning
   - Click on "Advanced settings" → "Continue to site"
   - This is normal for the first login

The sign-in page asks for the username and password at once, and offers SSO, LDAP, client certificate and security key as other ways in when they are configured.

### User Interface

The UCM interface consists of:

- **Top bar** - **Overview**, **Certificates**, **Authorities** and **Activity** (the audit log), up to three pinned modules, the **Modules** menu, then search (Ctrl K), the language and theme menus, the notification bell, help and the account menu (your initials)
- **Modules menu** - Every module you may open, in four groups: **PKI** (Certificate Signing Requests, Templates, Trust Store, Certificate Tools, User Certificates), **Protocols** (ACME, SCEP, EST, TSA, CRL / OCSP), **Governance** (Policies, Approvals, Key Recovery, Reports, Discovery) and **Administration** (SSH CAs, SSH Certificates, SSH Hosts, Operations, Users, Access Control, HSM, System Logs, Settings). The pin next to a module keeps it in the top bar
- **Content area** - A list with its tabs, search and filters; the selected objects open in the **inspector**, a tabbed dock under the list or on its right, several at a time. The address keeps them, so a reload or a shared link reopens the same view
- **Status bar** (bottom) - Version, service state, the HA node and its role in a cluster, the live connection, and links to what is pending or running (approvals, a backup or restore, detached windows)

In this manual, **Modules** > **Protocols** > **SCEP** means: open the **Modules** menu, then the group, then the page.

A certificate, an authority or a request can also be detached into a window of its own over the page. On a phone, a module picker replaces the links and the menu, and the inspector opens over the page.

**Keyboard**: `Ctrl/Cmd + K` opens the search (pages, actions and objects), `?` the help of the current page (outside a text field), `Alt+Shift+L` locks the session, `Escape` closes the open menu, the search or the inspector.

### Account Menu and Session Lock

The account menu (your initials, right end of the top bar) shows your name, role, sign-in method, second factors and when the session ends, then **My Account**, **Lock** and **Sign out**. **Lock** (or `Alt+Shift+L`) locks every tab of the session at once; the screen also locks at the end of the inactivity timeout. The server keeps the session locked until the same account unlocks it with its password, its client certificate or its passkey.

### Themes

UCM ships seven theme families (Atelier, Aurore, Sunset, Métal, Verre, Encre, Phosphore), each **Dark**, **Light** or following the **System**. Switch from the theme menu of the top bar, or in **Settings** > **Appearance & Language**. The choice is saved with your account. See [Themes](Themes).

### Help

The help button of the top bar (or `?`) opens the help of the current page in a dialog; **Open in a new tab** opens the full guide (`/guide`). The help and the guide are written in English, French, Spanish, Russian and Chinese; the other interface languages show the English help.

---

## Overview

**Overview**, in the top bar, is the home page: what needs your action today, then the state of automation, of the hierarchy and of compliance. On a new instance, an administrator first sees three setup steps: a root CA, an issuing CA, then a protocol.

### Headline Figures

1. **Certificates** - Certificates issued over 30 days, and how many are active
2. **To handle** - Items to act on, critical first
3. **Expiring within 30 days** - With the peak day and those already expired
4. **Failures today** - ACME, SCEP and EST failures of the current UTC day

### Cards

- **To handle** - The work queue by urgency, with **Renew**, **Retry** or **Publish now** where UCM can act
- **Automation health** - Per protocol (ACME, SCEP, EST), then the TSA signer, the scheduler, e-mail, webhooks, auto-renewal and the stored certificates strict X.509 readers refuse (3.11)
- **Issuances by source** - Per UTC day over 7, 30 or 90 days (ACME, SCEP, EST, WSTEP, import, manual)
- **Expiry horizon** - Expirations of the next 30 days, 90 days or year
- **Compliance** - Live certificates by key algorithm and weakness
- **Revocation coverage** - Share of active authorities with a current CRL
- **Hierarchy** - The CA trees that issued most over 7 days
- **Latest operations** - The most recent operations, who did them and when
- **Authorities and HSM** - Authorities in alert, HSM modules with their keys
- **Revocations per day** - Revocations per UTC day

**Cards** shows, hides and reorders them, and the **Operator** and **Manager** presets choose a set; the layout follows your account. Counters and chart bars open the certificate list filtered to what they count. See [Overview (Dashboard)](Dashboard).

---

## CA Management

### Create a Root CA

1. **Navigation**: **Authorities** (top bar) → **Create CA**

2. **Basic settings**
   ```
   Type: Root CA (Self-signed)
   Key Algorithm: RSA, Key Size: 4096 (recommended for Root CA)
   Signature Algorithm: SHA-384 or SHA-512 (Auto matches the key size)
   Validity Period: 20 years
   ```

3. **Distinguished Name (DN)**
   ```
   Common Name: My Company Root CA
   Organization: My Company Inc.
   Org Unit: IT Security
   Country: FR
   State/Province: Ile-de-France
   City/Locality: Paris
   ```

4. **Advanced options**
   - **Certificate Profile (RFC 5280)** - Key usage (a root CA defaults to Certificate Sign and CRL Sign) and extended key usage
   - **Advanced Constraints (RFC 5280)** - Path length and name constraints
   - **Compliance profile** - ANSSI, BSI or EU rules for what the CA issues
   - **Key Storage** - Local, or an HSM provider

5. **Click "Create CA"**

### Create an Intermediate CA

1. **Prerequisite**: A Root CA must exist

2. **Configuration**
   ```
   Type: Intermediate CA (Signed by parent)
   Parent CA: Select your Root CA
   Key Algorithm: RSA, Key Size: 4096
   Signature Algorithm: SHA-384
   Validity Period: 10 years
   ```

3. **Distinguished Name**
   ```
   CN: My Company Issuing CA 1
   O: My Company Inc.
   OU: PKI Services
   C: FR
   ```

4. **Path Length Constraint** (under Advanced Constraints)
   - `0` = This Intermediate CA cannot create other Intermediate CAs
   - `1` = Can create 1 additional level of Intermediate CAs
   - Empty = No limit

A third type, **Signed by external CA (CSR)**, has UCM generate the key pair and a CA-type CSR for an offline or external root to sign; uploading the certificate activates the CA.

### Browse the Hierarchy

The **Authorities** page opens on the trust hierarchy as a tree, each root with its sub-authorities; tabs (All, Roots, Intermediates, Expired...) and the search filter it, and two buttons switch to columns or a flat list. Click a CA to open it in the inspector.

### Import an Existing CA

1. **Authorities → Import**

2. **Supported formats**
   - **PEM** - .pem, .crt, .key files
   - **PKCS#12** - .pfx, .p12 files
   - **Archive** - .zip, .tar, .tar.gz files holding them (3.12, see [Import & Export](Import-Export#importing-an-archive-312))

3. **PEM import**
   ```
   Certificate File: ca-cert.pem
   Private Key File: ca-key.pem
   Private Key Password: (if encrypted)
   ```

4. **PKCS#12 import**
   ```
   PKCS#12 File: ca.pfx
   Password: ****
   ```

### Export a CA

1. **Authorities → click the CA → Export**

2. **Choose format**
   - **PEM** - The certificate, optionally with the certification chain (public distribution)
   - **DER** - Binary certificate
   - **PKCS#12** - Certificate + private key (⚠️ secure)

3. **For PKCS#12**
   ```
   Password: ********
   ```

### Take a CA Offline, Revoke or Delete It

The available lifecycle operations are:

These actions sit in the CA's inspector.

1. **Take Offline** - Protects the CA private key with a password (kept in UCM or exported to a file) and blocks all signing operations until restored. See [CA Offline Mode](CA-Offline-Mode).

2. **Restore CA** - Brings an offline CA back online with the offline password (and key file if it was exported).

3. **Revoke** - Revokes an intermediate CA: its parent's CRL and OCSP then report it as revoked. See [CA Management](CA-Management).

4. **Delete** - Permanently removes the CA and its private key.

---

## Certificate Management

### Issue a New Certificate

1. **Certificates** (top bar) → **Issue**

2. **Template and authority**
   ```
   Template: Web Server (TLS/SSL), Client Authentication, Code Signing,
             Email Certificate (S/MIME)... or No template
   Authority: My Company Issuing CA 1
   ```
   The column beside the form says what the template and the CA policies impose (algorithms, validity, names).

3. **Common name and key**
   ```
   Common name: www.example.com (or John Doe for a client certificate)
   Key source: Generate the key in UCM, or Provide a CSR
   Key algorithm: RSA 2048 (standard) or ECDSA P-256 (modern, faster)
   Validity in days: 365 or less (a private CA is not bound by the
                     200-day CA/Browser Forum limit for public TLS certificates)
   ```

4. **Alternative names (SAN)**

   For server certificates (important!):
   ```
   DNS:
   - www.example.com
   - example.com
   - mail.example.com

   IP (if needed):
   - 192.0.2.10
   ```

5. **Advanced**

   - **Certificate type** sets the key usages and the base EKUs:
     - Server certificate: Digital Signature, Key Encipherment; Server Authentication
     - Client certificate: Digital Signature; Client Authentication
     - Code Signing: Digital Signature; Code Signing
   - **Hash algorithm** (SHA-256 by default for RSA-2048)
   - **Extended key usages (EKU)**, with other OIDs if needed
   - **Full subject**: Organization, Organizational unit (OU), Country, e-mail...
   - Custom extensions by OID

6. **Click "Review the request"**, check the exact request, then **"Issue the certificate"**

When a policy requires approval, the request is held in **Modules** > **Governance** > **Approvals** and the dialog says so. A form closed unsent keeps its draft.

### Import and Sign a CSR

1. **Modules → PKI → Certificate Signing Requests → Import**

2. **Upload CSR**
   ```
   PEM file, or paste the PEM text
   ```

3. **UCM automatically displays**
   - CSR Subject DN
   - Public key and type
   - Requested extensions

4. Click the request in the **Pending** list, then **Sign**: choose the issuing CA, the template and the validity
   ```
   Issuing CA: My Company Issuing CA 1
   Validity: 365 days
   ```

5. **Verify/Add SANs if needed**

6. **Sign CSR**, then download or copy the signed certificate

Signed requests move to the **Signed** list, where **Sign again** puts one back in Pending.

### Renew a Certificate

1. **Certificates → click the certificate → Renew** (in the inspector)

2. **Key handling**
   - Renewal always generates a **new key pair** (same type and size as the original)
   - A certificate whose key UCM does not hold (enrolled by a device, or imported without its key) is renewed through its enrollment protocol instead

3. **The renewed certificate**
   - Is renewed in place: same identifier in UCM
   - Keeps the same Subject DN
   - Keeps the same SANs
   - New serial number
   - New validity period (the only field to change in the renewal form)

### Revoke a Certificate

1. **Certificates → click the certificate → ⋯ → Revoke the certificate…**

2. **Revocation reason** (chosen in the revoke dialog, or the API `reason` field)
   ```
   - Unspecified (unspecified, default)
   - Key compromise (keyCompromise) ⚠️
   - CA compromise (cACompromise) ⚠️⚠️
   - Affiliation changed (affiliationChanged)
   - Superseded (superseded)
   - Cessation of operation (cessationOfOperation)
   - Certificate hold (certificateHold, temporary suspension, lifted with Remove Hold)
   - Privilege withdrawn (privilegeWithdrawn)
   - Attribute authority compromise (aACompromise)
   ```
   Note: `removeFromCRL` is an internal state set when a held certificate is un-held (delta CRL), not a reason you select.

3. **Immediate effect**
   - Certificate added to CRL
   - OCSP returns "revoked"
   - Invalid for any use

When a policy puts revocations under approval, the revocation waits for its approvers.

Under a CA that UCM holds without its key and does not sign for, a revocation is never published: an administrator can lift it with **Lift revocation**, and a valid certificate of such a CA can be deleted without being revoked first.

### Export a Certificate

1. **Certificates → click the certificate → Export** (in the inspector)

2. **Available formats**

   **PEM (Base64 text)**
   ```
   - Certificate only (.pem)
   - Include the certification chain (Include Root CA if the target needs it)
   - Include private key (with a password, the key is encrypted)
   ```
   
   **DER (Binary)**
   ```
   - Certificate only (.der, .cer)
   ```
   
   **PKCS#7**
   ```
   - Certificates only (.p7b)
   ```

   **PKCS#12 or JKS**
   ```
   - Certificate + Private Key + Chain (.p12, .jks)
   - Password protected ⚠️
   ```

3. **PKCS#12 export** (includes private key)
   ```
   Password: ********
   Include the certification chain: ✅ Recommended
   Compatibility mode (3DES/SHA-1): only for older clients
   (Android 15 and earlier, macOS 14 and earlier, older Windows and Java)
   ```

Ticked rows of the list can also be exported together in PEM, and the list itself in PEM, CSV or JSON.

### Compare Certificates

Tick two to four certificates in the list, then click **Compare**: their properties are shown side by side, identical lines merged and the differences marked.

### Comment a Certificate

**Add comment**, in the certificate's **Overview** section, stores a plain-text comment of up to 4,000 characters. The list and the global search find it, and the list can show it in an optional Comment column.

### Search Certificates

**Search field**
```
Search by (substring):
- Subject DN (CN, and an e-mail address when it is in the DN)
- Issuer DN
- Display name and description
- Serial Number
- Comment
```

**State tabs and filters**
```
Tabs: All / To renew / Valid / Expired / Revoked / Archived
CA: All CAs or one CA
CA tag: A tag or No tag, once a CA carries one (3.12)
Source: ACME, SCEP, EST, AD CS, import...
Template: Select a template (Filters button)
```

The search, sort, page and filters are kept in the address, so a link reopens the same list. **Columns** chooses the columns shown.

---

## Reports

UCM provides comprehensive reporting and analytics for your PKI infrastructure. For full details, see the dedicated **[Reports & Analytics](Reports)** page.

### Overview

- **6 Report Types**: Expiring certificates, revoked certificates, CA hierarchy, audit summary, compliance status, certificate inventory
- **Executive PDF**: Downloadable multi-section PDF with cover page, risk assessment, charts, and recommendations
- **Report Scheduler**: Automate report generation with daily/weekly/monthly email delivery (up to 50 recipients)
- **On-Demand Download**: Generate any report instantly in CSV or JSON format

### Quick Start

1. Open **Modules** > **Governance** > **Reports**
2. The scheduled reports are grouped by their next run, those without a schedule folded below; a report opens its schedule, current figure and preview in the inspector
3. Download a report at once (CSV or JSON for a data report, PDF for a PDF template such as the executive report)
4. **Build a PDF…** composes a PDF from chosen sections
5. **Schedule a report** sends any report by e-mail daily, weekly or monthly

### Permissions

- **View reports**: `read:audit`
- **Generate/download**: `read:audit` + `export:audit`
- **Configure schedules**: `write:settings`

→ **[Full Reports Documentation](Reports)**

---

## SCEP Server

SCEP (Simple Certificate Enrollment Protocol, RFC 8894) enables automatic certificate enrollment for devices (MDM, network equipment, VPN clients).

### How SCEP Works in UCM

The SCEP page (**Modules** > **Protocols** > **SCEP**) opens on the profiles; its other views are **Requests**, **Challenges of the authorities**, **Intune app registrations** and **Configuration**.

- **Global configuration** - The global endpoint is configured in the **Configuration** view (Enable SCEP Server, Issuing CA), and all its clients enroll against:
  ```
  https://<server>:8443/scep/pkiclient.exe
  ```
- **Profiles** - Additional named endpoints, each with its own CA, optional template, challenge and approval policy, are created in the **Profiles** view and served at `https://<server>:8443/scep/<profile>/pkiclient.exe`.
- **Challenge password** - Each CA has its own challenge for the global endpoint (**Challenges of the authorities** view), each profile its own; challenges expire after the configured validity. A regenerated challenge is shown once.
- **Approval workflow** - Enrollment requests can be auto-approved or held for manual approval; pending requests are approved or rejected in the **Requests** view. A policy that requires approval holds SCEP requests too, even on an auto-approving profile.

### API

```
GET/PATCH /api/v2/scep/config                    # Global SCEP configuration
GET       /api/v2/scep/requests                  # List enrollment requests
POST      /api/v2/scep/<id>/approve              # Approve a pending request
POST      /api/v2/scep/<id>/reject               # Reject a pending request
GET       /api/v2/scep/challenge/<ca_id>         # Get CA challenge
POST      /api/v2/scep/challenge/<ca_id>/regenerate
```

For the full protocol details, client examples and security hardening notes, see **[SCEP Server](SCEP-Server)**.

---

## User Management

UCM uses an RBAC (Role-Based Access Control) system.

### Available Roles

1. **Admin**
   - Full access
   - CA management
   - User management
   - System configuration (the security-sensitive settings are admin-only)

2. **Operator**
   - Issue certificates
   - Revoke certificates
   - Export certificates (since v2.204, **without private keys**: key export requires the `read:private_keys` permission, which only Admin holds among the built-in roles; operators go through the [Key Recovery](Key-Recovery) approval flow)
   - Manage CAs, CRLs and ACME; SCEP, EST, XCEP and WSTEP settings read-only
   - Change the settings an administrator does not reserve (SMTP, webhooks, general settings, reports, TSA)

3. **Auditor**
   - View CAs, certificates and protocol configuration (read-only)
   - View audit logs
   - No modifications

4. **Viewer**
   - View CAs
   - View certificates
   - Download public certificates
   - No modifications

5. **No access**
   - No permission of its own: the account holds only what its custom role and groups grant

### Create a User

1. **Modules → Administration → Users → Create User**

2. **User information**
   ```
   Username: john.doe
   Full Name: John Doe
   Email: john.doe@example.com
   Role: Operator
   ```

3. **Password**
   ```
   Password: ********** (min 8 characters)
   
   Requirements (defaults of Settings → Security):
   - 8+ characters
   - At least 1 uppercase letter
   - At least 1 lowercase letter
   - At least 1 digit
   - At least 1 special character
   ```

   A new account is active at once; the user is not asked to change this password at the first login. The status switch appears when editing the account.

### Modify a User

1. **User list → Edit**

2. **Possible modifications**
   - Full name
   - Email
   - Role
   - Account status

   The username cannot be changed. **Reset Password** is a separate action of the account.

The **Groups** tab of the same page defines groups, which grant permissions to every member on top of their own role, and **Modules** > **Administration** > **Access Control** builds custom roles.

### Change Your Password

1. **Account menu (your initials, right end of the top bar) → My Account**

2. **Security tab → Change your password**
   ```
   Current Password: ****
   New Password: ********
   Confirm New Password: ********
   ```

---

## System Settings

### General Configuration

**Modules → Administration → Settings → General**

The settings sit on one page, in sections listed by a table of contents (General, Appearance & Language, SMTP, Security, SSO, Backup, Audit, Database, HTTPS, Updates, Scheduler, Webhooks, CT, Auto-Renewal, Deployment, Microsoft CA, Active Directory, Windows Autoenrollment, About); one save bar stores the changed sections.

```
System name: UCM
Base URL: https://pki.example.com:8443
Protocol Base URL: http://pki.example.com:8080
```

### CRL (Certificate Revocation List)

Set per CA on **Modules** > **Protocols** > **CRL / OCSP**:

```
CRL Update Interval: 24 hours
CRL Distribution Point: https://pki.example.com:8443/cdp/<ca-refid>.crl
Next CRL Update: 7 days
```

### OCSP (Online Certificate Status Protocol)

```
OCSP Responder: ✅ Enabled
OCSP URL: http://pki.example.com:8080/ocsp
OCSP Signing Certificate: Auto-generated
Response Validity: 24 hours (Settings → Security, 1 to 168)
```

### Session and Security

**Settings → General** and **Settings → Security** (defaults shown)

```
General  › Session timeout (inactivity): 8 hours
Security › Session maximum lifetime: 24 hours
General  › Max Login Attempts: 5
General  › Lockout Duration: 15 minutes
Security › HSTS: Enabled
```

### Backup and Maintenance

**Automatic backup** (Settings → Backup, off by default)
```
Frequency: daily, weekly or monthly (an interval since the last run, not a clock time)
Backup password: required
Retention: 30 days by default
Ceiling: optional, in MiB, on the space the stored archives take
```

Backups and restores run in the background: the screen shows their progress, and a restore ends with a report of what is left to do. In HA mode the archives are stored in PostgreSQL and every node lists them.

Certificates are not deleted automatically, except expired revoked ones when **Auto-delete expired revoked certificates** is turned on in Settings → Security (off by default). See [Backup & Restore](Backup-Restore).

---

## Common Operations

### Use Case 1: Web Server Certificate

**Scenario**: Secure www.example.com

```
1. Certificates → Issue
2. Template: Web Server (TLS/SSL); Authority: Intermediate CA
3. Common name: www.example.com
   (Advanced → Full subject: O = Example Inc.)
4. Alternative names (SAN):
   - www.example.com
   - example.com
5. Key algorithm: RSA 2048 (hash SHA-256)
6. Validity in days: 365
7. Review the request → Issue the certificate
8. Inspector → Export → PKCS#12
9. Install on web server
```

### Use Case 2: VPN Client Certificates

**Scenario**: VPN authentication by certificate

```
1. Certificates → Issue
2. Template: Client Authentication (or VPN Client)
3. Common name: john.doe
   (Advanced → Full subject: e-mail john.doe@example.com)
4. Key usages (from the template):
   - Digital Signature, Key Encipherment (RSA keys)
   - Client Authentication (VPN Client adds IPsec User)
5. Inspector → Export → PKCS#12 with password
6. Send securely to user
7. Configure VPN to accept this CA
```

### Use Case 3: Code Signing

**Scenario**: Sign applications

```
1. Certificates → Issue
2. Template: Code Signing
3. Common name: Example Inc. Code Signing
   (Advanced → Full subject: O = Example Inc.)
4. Key algorithm: RSA 4096 (recommended for code signing)
5. Validity: 3 years maximum
6. Extended Key Usage: Code Signing
7. Export PKCS#12
8. Use with signtool, jarsigner, etc.
```

### Use Case 4: S/MIME Email

**Scenario**: Sign and encrypt emails

```
1. Certificates → Issue
2. Template: Email Certificate (S/MIME)
3. Common name: John Doe
4. Alternative names (SAN):
   Email: john.doe@example.com
5. Key Usage:
   - Digital Signature
   - Key Encipherment
   - Email Protection
6. Export PKCS#12
7. Import into email client (Outlook, Thunderbird)
```

### Use Case 5: SCEP Device Enrollment

**Scenario**: Deploy certificates on a device fleet via MDM

```
1. Modules → Protocols → SCEP, Configuration view: enable SCEP
2. Select the issuing CA, Regenerate its challenge (a CA has none until then), then copy it
   ("Challenges of the authorities" view)
3. Point your MDM's SCEP payload to:
   https://<server>:8443/scep/pkiclient.exe
4. Enter the challenge password in the MDM profile
5. Devices enroll automatically
6. Approve pending requests in UCM (if manual approval is enabled)
```

---

## Production Deployment Checklist

### Before Deployment

- [ ] Root CA created with 4096-bit key and 20-year validity
- [ ] Intermediate CA created for daily issuance
- [ ] Root CA backup performed and stored offline
- [ ] Root CA stored offline (cold storage)
- [ ] Admin password changed (and the initial password file gone)
- [ ] Users created with appropriate roles
- [ ] HTTPS configured with valid certificate
- [ ] CRL and OCSP configured and accessible
- [ ] Automatic backup configured
- [ ] Firewall configured (port 8443 HTTPS, 8080 HTTP for CRL/OCSP)
- [ ] For high availability: PostgreSQL, shared keys and a load balancer (see [High Availability](High-Availability))

### After Deployment

- [ ] Certificate issuance test
- [ ] Revocation test and CRL verification
- [ ] OCSP test
- [ ] SCEP enrollment test
- [ ] Renewal test
- [ ] Backup verification
- [ ] Procedure documentation
- [ ] Operator training

---

## Help and Support

- **Documentation**: [GitHub Wiki](https://github.com/NeySlim/ultimate-ca-manager/wiki)
- **Issues**: [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
- **Discussions**: [GitHub Discussions](https://github.com/NeySlim/ultimate-ca-manager/discussions)

---

**Next section**: [Troubleshooting](Troubleshooting) | [API Reference](API-Reference)
