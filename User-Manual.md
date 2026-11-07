# UCM User Manual

Complete guide for using Ultimate Certificate Manager.

---

## Table of Contents

1. [Login and Interface](#login-and-interface)
2. [Dashboard](#dashboard)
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

2. **Default credentials**
   - **Username**: `admin`
   - **Password**: `changeme123` (or the value of the `INITIAL_ADMIN_PASSWORD` environment variable)
   
   ⚠️ **Important**: UCM forces a password change at first login. Until then the server refuses every other request of that session, API included.

3. **Accept self-signed certificate**
   - Your browser will display a warning
   - Click on "Advanced settings" → "Continue to site"
   - This is normal for the first login

### User Interface

The UCM interface consists of:

- **Sidebar menu** (left) - Main navigation, with the user menu (account, language, theme) at its bottom
- **Content area** (center) - Main workspace
- **Footer** (bottom, desktop pages other than the dashboard) - System information

On a phone, a header bar replaces the sidebar.

### Themes

UCM ships 3 color themes (Gray, Purple Night, Orange Sunset), each with a light and a dark variant — 6 combinations in total. Switch from the user menu at the bottom of the sidebar (the palette icon of the header on a phone) or in Settings → Appearance. See [Themes](Themes).

---

## Dashboard

The dashboard displays an overview of your PKI.

### Displayed Statistics

1. **Statistics**
   - Total number of CAs
   - Total certificates (expired and revoked included)
   - Pending CSRs and ACME accounts

2. **Recent CAs**
   - The latest CAs, each marked Root or Sub

3. **Next Expirations**
   - The six valid certificates that expire soonest
   - Trusted certificates expiring within 90 days (Trust Store Expiry)

4. **System Health**
   - Health indicators for protocol services (including SCEP)

### Charts

- **Certificate activity** - Certificates issued, revoked and expired per day
- **Status distribution** - Valid, Expiring (30 days), Expired, Revoked

---

## CA Management

### Create a Root CA

1. **Navigation**: Menu → Certificate Authorities → **Create CA**

2. **Basic settings**
   ```
   CA Type: Root CA
   Key Type: RSA 4096 bits (recommended for Root CA)
   Hash Algorithm: SHA-384 or SHA-512
   Validity: 20 years (7300 days)
   ```

3. **Distinguished Name (DN)**
   ```
   Common Name (CN): My Company Root CA
   Organization (O): My Company Inc.
   Organizational Unit (OU): IT Security
   Country (C): FR
   State (ST): Ile-de-France
   Locality (L): Paris
   ```

4. **Advanced options**
   - ✅ **CA Certificate** - Required
   - ✅ **Certificate Sign** - Required
   - ✅ **CRL Sign** - Required
   - ⬜ **Digital Signature** - Optional

5. **Click "Create CA"**

### Create an Intermediate CA

1. **Prerequisite**: A Root CA must exist

2. **Configuration**
   ```
   CA Type: Intermediate CA
   Parent CA: Select your Root CA
   Key Type: RSA 4096 bits
   Hash Algorithm: SHA-384
   Validity: 10 years (3650 days)
   ```

3. **Distinguished Name**
   ```
   CN: My Company Issuing CA 1
   O: My Company Inc.
   OU: PKI Services
   C: FR
   ```

4. **Path Length Constraint**
   - `0` = This Intermediate CA cannot create other Intermediate CAs
   - `1` = Can create 1 additional level of Intermediate CAs
   - Empty = No limit

### Import an Existing CA

1. **Menu → Import CA**

2. **Supported formats**
   - **PEM** - .pem, .crt, .key files
   - **PKCS#12** - .pfx, .p12 files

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

1. **CA list → Actions → Export**

2. **Choose format**
   - **Certificate only (PEM)** - For public distribution
   - **Full chain (PEM)** - Certificate + complete chain
   - **PKCS#12** - Certificate + private key (⚠️ secure)

3. **For PKCS#12**
   ```
   Export Password: ********
   Confirm Password: ********
   ```

### Take a CA Offline, Revoke or Delete It

The available lifecycle operations are:

1. **Take Offline** - Protects the CA private key with a password (kept in UCM or exported to a file) and blocks all signing operations until restored. See [CA Offline Mode](CA-Offline-Mode).

2. **Restore** - Brings an offline CA back online with the offline password (and key file if it was exported).

3. **Revoke** - Revokes an intermediate CA: its parent's CRL and OCSP then report it as revoked. See [CA Management](CA-Management).

4. **Delete** - Permanently removes the CA and its private key.

---

## Certificate Management

### Issue a New Certificate

1. **Menu → Certificates → Issue Certificate**

2. **Select issuing CA**
   ```
   Issuing CA: My Company Issuing CA 1
   ```

3. **Certificate type**
   - **Server Certificate** - Web servers, VPN, etc.
   - **Client Certificate** - User authentication
   - **Code Signing** - Code signing
   - **Email Certificate** - S/MIME

4. **Subject information**
   
   For a server certificate:
   ```
   Common Name (CN): www.example.com
   Organization (O): Example Inc.
   OU: Web Services
   Country (C): FR
   ```
   
   For a client certificate:
   ```
   CN: John Doe
   Email: john.doe@example.com
   O: Example Inc.
   ```

5. **Key configuration**
   ```
   Key Type: RSA 2048 bits (standard)
            or ECDSA P-256 (modern, faster)
   Hash Algorithm: SHA-256 (standard)
   Validity: 365 days or less (a private CA is not bound by the
             200-day CA/Browser Forum limit for public TLS certificates)
   ```

6. **Subject Alternative Names (SANs)**
   
   For server certificates (important!):
   ```
   DNS Names:
   - www.example.com
   - example.com
   - mail.example.com
   
   IP Addresses (if needed):
   - 192.168.1.100
   ```

7. **Key Usage**
   
   Server certificate:
   - ✅ Digital Signature
   - ✅ Key Encipherment
   - Extended: Server Authentication
   
   Client certificate:
   - ✅ Digital Signature
   - ✅ Key Agreement
   - Extended: Client Authentication
   
   Code Signing:
   - ✅ Digital Signature
   - Extended: Code Signing

8. **Click "Issue Certificate"**

### Import and Sign a CSR

1. **Menu → CSRs → Sign CSR** (on the CSRs page)

2. **Upload CSR file**
   ```
   Drag & Drop or Browse: request.csr
   ```

3. **UCM automatically displays**
   - CSR Subject DN
   - Public key and type
   - Requested extensions

4. **Select CA** and **configure**
   ```
   Issuing CA: My Company Issuing CA 1
   Validity: 365 days
   ```

5. **Verify/Add SANs if needed**

6. **Sign the CSR**

### Renew a Certificate

1. **Certificate list → Select → Renew**

2. **Key handling**
   - Renewal always generates a **new key pair** (same type and size as the original)

3. **The new certificate**
   - Keeps the same Subject DN
   - Keeps the same SANs
   - New serial number
   - New validity period

### Revoke a Certificate

1. **List → Select certificate → Revoke**

2. **Revocation reason** (chosen in the revoke dialog, or the API `reason` field)
   ```
   - unspecified (default)
   - keyCompromise ⚠️
   - CACompromise ⚠️⚠️
   - affiliationChanged
   - superseded
   - cessationOfOperation
   - certificateHold (temporary suspension, can be lifted with Unhold)
   - privilegeWithdrawn
   - aACompromise
   ```
   Note: `removeFromCRL` is an internal state set when a held certificate is un-held (delta CRL), not a reason you select.

3. **Immediate effect**
   - Certificate added to CRL
   - OCSP returns "revoked"
   - Invalid for any use

### Export a Certificate

1. **List → Select → Export**

2. **Available formats**

   **PEM (Base64 ASCII)**
   ```
   - Certificate only (.pem)
   - Certificate + Chain (.pem)
   - Full chain (.pem)
   ```
   
   **DER (Binary)**
   ```
   - Certificate only (.der, .cer)
   ```
   
   **PKCS#12**
   ```
   - Certificate + Private Key + Chain (.pfx, .p12)
   - Password protected ⚠️
   ```

3. **PKCS#12 export** (includes private key)
   ```
   Export Password: ********
   Include Chain: ✅ Recommended
   ```

### Search Certificates

**Search bar**
```
Search by (substring):
- Subject DN (CN, and an e-mail address when it is in the DN)
- Issuer DN
- Display name
- Serial Number
```

**Advanced filters**
```
Status: Valid / Expiring / Expired / Revoked
CA: Select a CA
Source: ACME, SCEP, EST, AD CS, import...
Template: Select a template
```

---

## Reports

UCM provides comprehensive reporting and analytics for your PKI infrastructure. For full details, see the dedicated **[Reports & Analytics](Reports)** page.

### Overview

- **6 Report Types** — Expiring certificates, revoked certificates, CA hierarchy, audit summary, compliance status, certificate inventory
- **Executive PDF** — Downloadable multi-section PDF with cover page, risk assessment, charts, and recommendations
- **Report Scheduler** — Automate report generation with daily/weekly/monthly email delivery (up to 50 recipients)
- **On-Demand Download** — Generate any report instantly in CSV or JSON format

### Quick Start

1. Navigate to **Reports** in the sidebar
2. Browse available report types with descriptions and schedule status
3. Click **Generate** to download a report immediately
4. Click **Executive Report** (Download PDF) for the comprehensive PDF report
5. Click the **Schedule** icon to set up automated email delivery

### Permissions

- **View reports**: `read:audit`
- **Generate/download**: `read:audit` + `export:audit`
- **Configure schedules**: `write:settings`

→ **[Full Reports Documentation](Reports)**

---

## SCEP Server

SCEP (Simple Certificate Enrollment Protocol, RFC 8894) enables automatic certificate enrollment for devices (MDM, network equipment, VPN clients).

### How SCEP Works in UCM

- **Global configuration** - The global endpoint is configured on the SCEP page (sidebar **Protocols → SCEP**, Config tab), and all its clients enroll against:
  ```
  https://<server>:8443/scep/pkiclient.exe
  ```
- **Profiles** - Additional named endpoints, each with its own CA, optional template, challenge and approval policy, are created on the Profiles tab and served at `https://<server>:8443/scep/<profile>/pkiclient.exe`.
- **Challenge password** - Each CA has its own challenge for the global endpoint (Challenges tab), each profile its own; challenges expire after the configured validity.
- **Approval workflow** - Enrollment requests can be auto-approved or held for manual approval; pending requests are approved or rejected on the Requests tab.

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

### Create a User

1. **Menu → Administration → Users → Create User**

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

   The username cannot be changed. **Reset password** is a separate action in the user's row.

### Change Your Password

1. **User menu (bottom of the sidebar) → Account**

2. **Security → Change Password**
   ```
   Current Password: ****
   New Password: ********
   Confirm New Password: ********
   ```

---

## System Settings

### General Configuration

**Menu → Settings → General**

```
System name: UCM
Base URL: https://pki.example.com:8443
Protocol Base URL: http://pki.example.com:8080
```

### CRL (Certificate Revocation List)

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

**Menu → Settings → General** and **Settings → Security** (defaults shown)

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
```

Certificates are not deleted automatically, except expired revoked ones when **Auto-delete expired revoked certificates** is turned on in Settings → Security (off by default). See [Backup & Restore](Backup-Restore).

---

## Common Operations

### Use Case 1: Web Server Certificate

**Scenario**: Secure www.example.com

```
1. Certificates → Issue New Certificate
2. Issuing CA: Intermediate CA
3. Certificate Type: Server Certificate
4. Subject DN:
   CN: www.example.com
   O: Example Inc.
5. SANs:
   - www.example.com
   - example.com
6. Key: RSA 2048, SHA-256
7. Validity: 365 days
8. Issue → Export PKCS#12
9. Install on web server
```

### Use Case 2: VPN Client Certificates

**Scenario**: VPN authentication by certificate

```
1. Certificates → Issue New Certificate
2. Type: Client Certificate
3. Subject:
   CN: john.doe
   Email: john.doe@example.com
4. Key Usage:
   - Digital Signature
   - Key Agreement
   - Client Authentication
5. Export PKCS#12 with password
6. Send securely to user
7. Configure VPN to accept this CA
```

### Use Case 3: Code Signing

**Scenario**: Sign applications

```
1. Certificates → Issue New Certificate
2. Type: Code Signing
3. Subject:
   CN: Example Inc. Code Signing
   O: Example Inc.
4. Key: RSA 4096 (recommended for code signing)
5. Validity: 3 years maximum
6. Extended Key Usage: Code Signing
7. Export PKCS#12
8. Use with signtool, jarsigner, etc.
```

### Use Case 4: S/MIME Email

**Scenario**: Sign and encrypt emails

```
1. Certificates → Issue New Certificate
2. Type: Email Certificate
3. Subject:
   CN: John Doe
   Email: john.doe@example.com
4. SANs:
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
1. Enable SCEP in the SCEP configuration page
2. Select the issuing CA and get its challenge password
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
- [ ] Admin password changed
- [ ] Users created with appropriate roles
- [ ] HTTPS configured with valid certificate
- [ ] CRL and OCSP configured and accessible
- [ ] Automatic backup configured
- [ ] Firewall configured (port 8443 HTTPS, 8080 HTTP for CRL/OCSP)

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
