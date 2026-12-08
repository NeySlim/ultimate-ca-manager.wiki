# Microsoft AD CS Integration

UCM integrates with **Microsoft Active Directory Certificate Services (AD CS)** to sign CSRs using your existing Windows PKI infrastructure. This bridges your internal CA with UCM's certificate lifecycle management.

> **Status:** Experimental. **Settings → Microsoft CA** carries an Experimental badge in the UI.

> **Looking for the other direction?** This page covers UCM acting as a **client** of an existing, remote AD CS (submitting CSRs to it via certsrv/WinRM). If instead you want **UCM itself to be the CA that Windows clients autoenroll against** (MS-XCEP/MS-WSTEP, GPO machine/user autoenrollment, no AD CS required), see [Windows Autoenrollment](Windows-Autoenrollment). The Kerberos/keytab settings mentioned on this page authenticate UCM's *outbound* connection to AD CS and are unrelated to the autoenrollment endpoints' own Kerberos binding.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Connection Setup](#connection-setup)
- [Authentication Methods](#authentication-methods)
- [Signing CSRs](#signing-csrs)
- [Enroll on Behalf Of (EOBO)](#enroll-on-behalf-of-eobo)
- [Certificate Lifecycle (Renew & Revoke)](#certificate-lifecycle-renew--revoke)
- [WinRM Admin Channel](#winrm-admin-channel)
- [CRL Revocation Sync](#crl-revocation-sync)
- [CA Inventory Sync](#ca-inventory-sync)
- [CA Control Panel (Pending Approvals & Health)](#ca-control-panel-pending-approvals--health)
- [API Reference](#api-reference)
- [Troubleshooting](#troubleshooting)

---

## Overview

UCM connects to the Microsoft CA web enrollment service (certsrv) to:

- **Sign CSRs** using AD CS certificate templates
- **Track pending requests** for templates requiring manager approval
- **Enroll on behalf of other users** using enrollment agent certificates (EOBO)
- **Discover available templates** from the connected CA
- **Renew and revoke** AD CS-issued certificates through the connector

An optional **WinRM admin channel** extends this to full CA management: operations that AD CS Web Enrollment cannot perform on its own:

- **Propagate revocation** to the Windows CA (and unrevoke a certificateHold)
- **Publish the CRL** on demand
- **Sync revocations** from the CA's CRL into UCM
- **Import the CA inventory** (certificates issued outside UCM) with reconciliation
- **Approve/deny pending requests** and view **CA health** from a control panel

Multiple MS CA connections can be configured simultaneously, each with different authentication methods and default templates.

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Windows Server** | AD CS role installed with Web Enrollment (certsrv) |
| **Network Access** | UCM must reach the CA server on port 443 (HTTPS) |
| **certsrv** | IIS web enrollment must be enabled |
| **Templates** | At least one certificate template published on the CA |
| **Service Account** | Account with enrollment permissions on the target templates |

### For EOBO (optional)
- An **enrollment agent certificate** issued to the UCM service account
- Templates configured to allow enrollment on behalf of other users

---

## Connection Setup

1. Navigate to **Settings → Microsoft CA**
2. Click **Add Connection**
3. Fill in the connection details:

| Field | Description | Required |
|-------|-------------|----------|
| **Connection Name** | Friendly name for this CA | Yes |
| **CA Server Hostname** | FQDN or IP of the CA server | Yes |
| **CA Common Name** | CN of the CA; when empty, the server hostname stands for it | No |
| **Authentication Method** | Client Certificate (mTLS), Kerberos or Basic Auth (HTTPS); API values `certificate`, `kerberos`, `basic` | Yes |
| **Default Certificate Template** | Template to use when none specified | No |

4. Enter credentials for the chosen authentication method (**Verify SSL Certificate** and **Custom CA Bundle (PEM)** for the CA web server certificate)
5. Click **Test Connection** to verify connectivity and discover templates
6. Click **Save**

**Test Connection** tests the values typed in the form, saves nothing, and keeps the secrets you did not retype from the saved connection. A saved password or client key goes only to the server it was saved for: changing the hostname, TLS settings, CA bundle, account or authentication method, or the WinRM host, port, transport, TLS settings or username, requires typing it again, both to save and to test. Enrollment always uses HTTPS. The **Custom CA Bundle (PEM)** is offered while **Verify SSL Certificate** is on, where it is used.

Connections are saved with `write:settings`. Creating a Kerberos connection, switching one to Kerberos or turning on a Kerberos WinRM channel, moving it (server, TLS settings, an enabled WinRM channel), changing its keytab path or principal, and testing it against another target need **`admin:system`**: Kerberos signs in as the server, toward the host the connection names.

---

## Authentication Methods

### Client Certificate (mTLS, recommended)

Most secure method. Does not require domain join. This procedure uses **Active Directory client certificate mapping**: IIS maps the client certificate to the AD account through the UPN in the certificate's Subject Alternative Name: no manual one-to-one mapping to maintain.

**Step 1: issue a client certificate to the UCM service account:**

The certificate must be issued by your enterprise AD CS (so it chains to a CA present in the NTAuth store) and must carry the service account's UPN as a SAN. The stock **User** template does both automatically (subject is built from AD).

Either use the Certificates MMC as the service account, or submit a CSR through certsrv while authenticated as the service account:

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout client-key.pem \
  -out client.csr -subj "/CN=svc_ucm"
# Submit client.csr via https://ca.example.com/certsrv (template: User),
# authenticated as svc_ucm: the issued cert gets svc_ucm's UPN as SAN.
```

If you enrolled via MMC instead, export as PFX and convert to PEM:
```bash
openssl pkcs12 -in client.pfx -out client-cert.pem -clcerts -nokeys
openssl pkcs12 -in client.pfx -out client-key.pem -nocerts -nodes
```

Paste the certificate and key PEM content into the UCM connection form.

**Step 2: IIS configuration (on the CA host, elevated PowerShell):**

Enable **Active Directory Client Certificate Authentication** at the server level *and* on the certsrv vdir:

```powershell
Import-Module WebAdministration
Set-WebConfigurationProperty -PSPath 'MACHINE/WEBROOT/APPHOST' `
  -Filter 'system.webServer/security/authentication/clientCertificateMappingAuthentication' `
  -Name enabled -Value True
Set-WebConfigurationProperty -PSPath 'MACHINE/WEBROOT/APPHOST' -Location 'Default Web Site/certsrv' `
  -Filter 'system.webServer/security/authentication/clientCertificateMappingAuthentication' `
  -Name enabled -Value True
```

**Step 3: enable the DS Mapper on the HTTPS binding.** This is the step most guides miss: without it, the client certificate is negotiated but never mapped to an AD account, and you get 401/403 even with a valid certificate. `netsh` cannot update a binding in place, so delete and re-add it:

```powershell
# Read the current values first: netsh http show sslcert
netsh http delete sslcert ipport=0.0.0.0:443
netsh http add sslcert ipport=0.0.0.0:443 certhash=<thumbprint> `
  appid='{4dc3e181-e14b-4a21-b022-59fc669b0914}' certstorename=MY dsmapperusage=enable
iisreset
```

**Step 4: SSL settings on certsrv:** set **Client certificates** = **Accept** or **Require**:

```powershell
Set-WebConfigurationProperty -PSPath 'MACHINE/WEBROOT/APPHOST' -Location 'Default Web Site/certsrv' `
  -Filter 'system.webServer/security/access' -Name sslFlags -Value 'Ssl,SslNegotiateCert'
# Use 'Ssl,SslNegotiateCert,SslRequireCert' to enforce mTLS only
```

With **Accept**, Basic/Windows authentication keeps working on the same vdir, so a basic-auth UCM connection and an mTLS one can coexist: convenient for migrating. With **Require**, requests without a client certificate get a clean HTTP 403 (surfaced as-is by UCM's Test Connection).

> ⚠️ **`PR_CONNECT_RESET_ERROR` / connection reset during handshake**: this happens when client certificate negotiation is misconfigured at the SChannel level, typically the `SslNegotiateCert` flag missing while something else requests a cert, or a stale SSL binding. Re-check steps 3–4 (`netsh http show sslcert` should show *DS Mapper Usage: Enabled*). On current Windows Server, the trusted issuers list is not sent by default (`SendTrustedIssuerList = 0`) and that is fine: you normally do **not** need to configure one.

> 💡 If UCM returns **502**: UCM is configured for `basic` auth while IIS **requires** a client cert, so the TLS handshake itself fails. Switch the UCM connection to **Authentication Method = certificate** and paste the PEMs, or set IIS Client certificates to Accept/Ignore.

### Basic Authentication

Username and password over HTTPS. Recommended for initial setup.

**IIS configuration (certsrv virtual directory):**

On the Windows CA host, open **IIS Manager** → **Default Web Site** → **certsrv** → **Authentication** and set:

| Authentication type | Status |
|---|---|
| Anonymous Authentication | **Disabled** |
| Basic Authentication | **Enabled** |
| Windows Authentication | Disabled |
| Client Certificate Mapping Authentication | Disabled |

Then **certsrv** → **SSL Settings**: set **Client certificates** = **Ignore** (not Accept / Require). Basic auth over HTTPS is sufficient; requesting a client cert here breaks non-certificate UCM auth.

Grant the service account read access on the certsrv vdir (`svc_ucm` → Read).

**In UCM:** create an AD CS connection with `Authentication Method = basic`, `username = DOMAIN\svc_ucm`, `password = <password>`. Keep **Verify SSL Certificate** on and paste the CA that issued the AD CS web server certificate in **Custom CA Bundle (PEM)**: with verification off, the Basic credentials go to whatever host answers.

> ⚠️ Basic auth sends credentials in base64: always use HTTPS.

> 💡 If UCM returns **401** while the browser works: Basic auth is not enabled in IIS on the certsrv vdir, or an url-authorization rule rejects the service account. Re-check the table above.

> 💡 If UCM returns **502** (or the browser shows `PR_CONNECT_RESET_ERROR`): the certsrv vdir is set to **Accept** or **Require** client certificates while UCM is configured for basic auth. Set **Client certificates = Ignore**.

### Kerberos

Authenticates against certsrv with a Kerberos ticket (SPNEGO/Negotiate), through python-gssapi from the `pyspnego[kerberos]` extra. No password is stored in UCM: credentials come from a **keytab** on the UCM host. Works without domain-joining the UCM server, and in the Docker images.

**Requirements on the UCM host:**

- Kerberos client libraries and a working realm configuration:
  ```bash
  apt install krb5-user          # Debian/Ubuntu
  dnf install krb5-workstation   # RHEL/Fedora
  ```
  `/etc/krb5.conf`:
  ```ini
  [libdefaults]
      default_realm = CORP.EXAMPLE.COM
      dns_lookup_kdc = true
      rdns = false

  [realms]
      CORP.EXAMPLE.COM = {
          kdc = dc.corp.example.com
      }

  [domain_realm]
      .corp.example.com = CORP.EXAMPLE.COM
  ```
- The `pyspnego[kerberos]` extra in UCM's virtualenv. The Docker images ship it, and a DEB or RPM upgrade installs it where `requests-kerberos` or `pykerberos` was; on a source install:
  ```bash
  /opt/ucm/venv/bin/pip install "pyspnego[kerberos]"
  ```
  (it needs `libkrb5-dev` or `krb5-devel` and a compiler). `requests-kerberos` and `pykerberos` are no longer used.
- Time in sync with the DC (Kerberos tolerates ~5 min of skew).
- **The keytab must live outside the UCM data folder** (`DATA_DIR`, `/opt/ucm/data` for the packages and the image), where the keytab of the Windows Autoenrollment endpoints lives: a path inside it is refused with 400 on save and on test. In Docker, mount it from another path, for example under `/etc/ucm`.

**Create the keytab for the service account:**

```bash
# Sanity check first: realm + credentials work
kinit svc_ucm@CORP.EXAMPLE.COM

# Get the account's key version number (on the DC):
#   (Get-ADUser svc_ucm -Properties msDS-KeyVersionNumber).'msDS-KeyVersionNumber'

ktutil
ktutil:  addent -password -p svc_ucm@CORP.EXAMPLE.COM -k <kvno> -f
ktutil:  wkt /etc/ucm/adcs.keytab
ktutil:  q

chown ucm:ucm /etc/ucm/adcs.keytab && chmod 600 /etc/ucm/adcs.keytab

# Validate: this must succeed without a password prompt
kinit -kt /etc/ucm/adcs.keytab svc_ucm@CORP.EXAMPLE.COM
```

> ⚠️ Use `-f` in `addent` so ktutil fetches the **salt** from the KDC. AD's salt is not always derivable from the principal name (e.g. it can reference the server's pre-promotion machine name); a keytab built without `-f` then fails with `Preauthentication failed`.

**IIS configuration (certsrv virtual directory):** **Windows Authentication** = Enabled (the default), with the `Negotiate` provider listed. Client certificates = Ignore or Accept.

**In UCM:** create an AD CS connection with **Authentication Method** = **Kerberos**, **Kerberos Principal** = `svc_ucm@CORP.EXAMPLE.COM`, **Keytab File Path** = `/etc/ucm/adcs.keytab`.

- **Its own credential.** With a keytab, each connection takes its tickets from that keytab alone, into an in-memory ticket cache of its own: two connections of two principals or two forests never share a ticket, and tickets obtained by `kinit` no longer stand in for a keytab that is wrong or missing. A keytab replaced or removed takes effect at the next request. Without a keytab, the connection uses the tickets the service account holds (`kinit`, the default cache).
- **Failures say why.** A failed Kerberos sign-in (wrong key in the keytab, principal missing from it, no KDC reachable) answers 400 with the cause, for example `Kerberos sign-in failed: Preauthentication failed`, on signing, renewal, the poll of a pending request, the template list and both tests. When the CA's answer to a signing fails mutual authentication, the error adds `the CA may hold the request`: check the CA before submitting again.
- **FIPS mode.** A Kerberos sign-in (certsrv and the WinRM channel) is allowed only when the Kerberos library UCM loads (`libk5crypto`) hands its cryptography to the system OpenSSL, as on RHEL; elsewhere, the `-fips` Docker image included, it is refused with 400 and the FIPS readiness check lists the connection under `msca.kerberos_outside_fips`. Use certificate or Basic authentication there, and turn off the Kerberos WinRM channel. See [FIPS Mode](FIPS-Mode).

> 💡 To debug ticket acquisition, run `KRB5_TRACE=/dev/stderr kinit -kt /etc/ucm/adcs.keytab svc_ucm@CORP.EXAMPLE.COM` on the UCM host: it shows the KDC contacted, the salt, and the enctypes negotiated.

---

## Signing CSRs

### From the CSRs Page

1. Open **CSRs**, tab **Pending**, and open the request in the inspector
2. Click **Sign CSR**
3. Set **Sign with** to **Microsoft CA**
4. **Select Microsoft CA**: the connection
5. **Select Certificate Template** (templates are loaded from the CA)
6. Click **Sign**

### Outcome

- **Auto-approved template**: The signed certificate is returned immediately and imported into UCM
- **Manager approval required**: The request is saved as Pending in UCM with the MS CA request ID; its message is `Pending approval on the CA`

### Via API

```bash
curl -X POST https://ucm:8443/api/v2/microsoft-cas/<msca_id>/sign/<csr_id> \
  -H "Content-Type: application/json" \
  -d '{"template": "WebServer"}'
```

---

## Enroll on Behalf Of (EOBO)

EOBO allows an enrollment agent to request certificates on behalf of other users. This is standard practice in enterprise environments where a PKI administrator manages certificates centrally.

### How It Works

UCM sends ADCS request attributes with the CSR:
- `EnrolleeObjectName:<DN>`: identifies the target user in Active Directory
- `EnrolleePrincipalName:<UPN>`: the user's principal name (login)

### Using EOBO in the UI

1. In the sign modal, select the Microsoft CA connection and template
2. Check **Enroll on Behalf Of (EOBO)**
3. Fields auto-populate from the CSR data:
   - **Enrollee DN**: from the CSR subject (e.g., `CN=John Doe,OU=Users,DC=corp,DC=local`)
   - **Enrollee UPN**: from the CSR SAN email (e.g., `john.doe@corp.local`)
4. Adjust values if needed
5. Click **Sign**

### Using EOBO via API

```bash
curl -X POST https://ucm:8443/api/v2/microsoft-cas/<msca_id>/sign/<csr_id> \
  -H "Content-Type: application/json" \
  -d '{
    "template": "User",
    "enrollee_name": "CN=John Doe,OU=Users,DC=corp,DC=local",
    "enrollee_upn": "john.doe@corp.local"
  }'
```

EOBO needs the `admin:system` permission on top of `write:certificates`; without it the sign request answers 403.

### EOBO vs Direct Enrollment

| Feature | Direct Enrollment | EOBO |
|---------|-------------------|------|
| Who signs | User themselves | Enrollment agent on behalf |
| Private key | User's machine | Can be on UCM (CSR model) |
| Template permission | Standard enroll | Requires enrollment agent rights |
| Use case | Self-service | Centralized PKI management |

### AD CS Prerequisites for EOBO

1. **Enrollment Agent Certificate**: The UCM service account must have a valid enrollment agent certificate
2. **Template Configuration**: The target template must:
   - Allow "Enroll on behalf of other users"
   - Grant the enrollment agent account enroll permissions in the Security tab
3. **CA Policy**: The CA must not have restricted enrollment agents (or must include the UCM account)

---

## Pending Approvals

When a template requires CA manager approval:

1. UCM submits the CSR and receives a "pending" status with a request ID
2. The CSR stays in **CSRs → Pending**, marked as pending manager approval on the Microsoft CA
3. A CA manager approves or denies the request on the Windows CA console, or from UCM's [CA Control Panel](#ca-control-panel-pending-approvals--health)
4. UCM completes the request, either by **Check Status** in the request actions of the CSR (⋯ in the inspector), or at the next [inventory sync](#ca-inventory-sync):
   - **Issued**: the certificate is downloaded and imported
   - **Denied**: the request is marked as denied
   - **Still pending**: no change, check again later
   - **Superseded**: the CSR received a certificate from another source (a local CA, an import) meanwhile, and its Microsoft CA request is closed. Signing a CSR that already holds a certificate answers 400 (CSR already signed); if another source signs it while the Microsoft CA issues, the answer is 409 and the CA request is closed as superseded

### API Status Check

```bash
curl https://ucm:8443/api/v2/microsoft-cas/<msca_id>/requests/<request_id>
```

It requires `write:certificates`, since it can import a certificate. Pending and denied responses of non-English AD CS servers (e.g. a French-language CA) are recognized.

---

## Certificate Lifecycle (Renew & Revoke)

### Renew
Renewing an AD CS-issued certificate does **not** re-sign it locally: the issuing key lives on the Windows CA. UCM resubmits the certificate's **original CSR** (same key, subject and SANs) to the connection and template that issued it, and updates the certificate in place. If the CA holds the renewal for manager approval, UCM tracks it as a pending request.

### Revoke
AD CS Web Enrollment has **no revocation endpoint**, so revocation behaviour depends on whether the WinRM admin channel is configured:

| Admin channel | Revoke behaviour |
|---------------|------------------|
| Not configured | Marked revoked **in UCM only**: the Windows CA is not notified. Revoke it on the CA as well (`certutil -revoke <serial>`). |
| Configured | UCM propagates the revocation to the CA (`certutil -revoke` + CRL publish). Lifting a certificateHold (unhold) propagates the unrevoke. |

---

## WinRM Admin Channel

The admin channel runs management operations on the Windows CA via **PowerShell remoting + `certutil`**. It is **opt-in per connection** and disabled by default.

### Requirements

- **WinRM enabled** on the CA:
  ```powershell
  Enable-PSRemoting -Force
  # HTTPS listener (recommended) on 5986:
  New-Item WSMan:\localhost\Listener -Transport HTTPS -Address * -CertificateThumbprint <thumbprint>
  ```
- The **`pywinrm`** package (plus `requests_ntlm` for NTLM), bundled on Docker, DEB and RPM. The Kerberos transport uses the same `pyspnego[kerberos]` extra as the connection.
- A CA account with **"Issue and Manage Certificates"** rights (a least-privilege officer account: not a full CA admin).
- **WinRM connect rights for that account.** By default only members of the local *Administrators* group may connect over WinRM. For a least-privilege officer account, grant remote access explicitly:
  ```powershell
  # 1. Allow the account to connect over WinRM
  Add-LocalGroupMember -Group "Remote Management Users" -Member DOMAIN\svc-ucm-officer

  # 2. Grant Read + Execute on the WinRM service endpoint (opens a permissions dialog)
  winrm configSDDL default
  ```
  In the dialog opened by `winrm configSDDL default`, add the account (or the *Remote Management Users* group) with **Read** and **Execute** allowed. Without both steps, the admin-channel test fails with an *Access is denied* WinRM error even though the CA-side certificate rights are correct.

### Configuration

1. Edit the connection → enable **WinRM admin channel**
2. **Host** (defaults to the connection server), **port** (5986 HTTPS / 5985 HTTP)
3. **Transport**: `kerberos` (recommended) or `ntlm`, over HTTP or HTTPS. In FIPS mode NTLM is refused; where Kerberos is refused too (the `-fips` Docker image), turn off the WinRM channel of the connection
4. **Credentials**: leave empty to reuse the connection's own; set an override for a dedicated officer account
5. **Test admin channel**: the test uses the form's current values, so you can adjust settings and re-test without saving first. A test with the password left blank uses the saved password against the saved host only

The channel asks PowerShell for UTF-8, so template names and `certutil` output of a localized CA keep their accents, and a PowerShell error comes back with the text of its error record.

### Credential reuse by enroll auth mode

| Enroll auth mode | Reusable for WinRM? |
|------------------|---------------------|
| **Kerberos** (keytab) | ✅ same principal/keytab |
| **Basic** (user/pass) | ✅ password → NTLM/Kerberos, only when the WinRM host is the CA server itself; another host needs its own password |
| **Certificate (mTLS)** | ❌ no reusable credential: set a dedicated WinRM account |

> **Recommended:** Kerberos + HTTPS. NTLM and HTTP work but are less secure; document which your environment allows.

Management operations (publish CRL, inventory, approve/deny) require the UCM **`admin:system`** permission; a revocation or unhold propagates from the certificate's own revoke and unhold actions, under `write:certificates`.

---

## CRL Revocation Sync

Enable **Sync revocations from the CA's CRL** on the connection so UCM periodically pulls the CA's CRL and marks certificates revoked on the CA as revoked in UCM.

- **One-way** (CA → UCM). A certificate revoked locally in UCM is never un-revoked, and nothing is pushed to the CA.
- **CRL source**: an explicit **CRL URL** on the connection, or auto-detected from the CRL Distribution Point of certificates that CA issued.
- **Verified**: the CRL signature is checked against the CA certificate before any change is applied: a forged CRL cannot mass-revoke.
- Runs **hourly** for opted-in connections, plus a **Sync CRL now** action. The revocation date and reason are taken from the CRL entry.

This sync does **not** require the WinRM admin channel (it only reads the CRL over HTTP), but it pairs naturally with it.

---

## CA Inventory Sync

Enable **Import certificates issued directly on the CA** to bring certificates issued outside UCM (native tools, autoenrollment, or before UCM was deployed) into UCM's store, so UCM tracks the whole lifecycle. Requires the WinRM admin channel.

- Reads the CA database with `certutil -view`, imports certificates UCM doesn't already have (**deduplicated by serial**)
- **Incremental** by request id (high-water mark), with a **full rescan** option in the API (`full: true`; the interface runs the incremental sync)
- A **reconciliation** report (API only) lists certificates present on the CA but not in UCM, and UCM certificates for that connection absent from the CA
- Runs every **6 hours** plus an **Import from CA now** action
- Completes the **pending requests** the CA approved meanwhile (`completed` and `denied` in its answer). A certificate the CA still issues for a request whose CSR was signed elsewhere enters as a separate certificate only through a CA Control Panel approval or a full rescan

Inventory imports are deliberately **silent** (no per-certificate webhook/email): a first full sync can import thousands of pre-existing certificates.

---

## CA Control Panel (Pending Approvals & Health)

Opened from a connection with the admin channel enabled, the control panel manages requests awaiting CA manager approval and shows CA health.

### Pending requests
- **List** requests awaiting approval (disposition 9)
- **Approve** → `certutil -resubmit <RequestId>`; the issued certificate is fetched and imported into UCM automatically
- **Deny** → `certutil -deny <RequestId>`

### CA health
- **CA service** status (`certsvc`)
- **CA certificate** expiry (days remaining)
- **CRL** next-update time
- **Pending** request count

Health is assembled from locale-independent sources, so it works regardless of the CA's display language.

Permissions: listing pending and health need **`read:certificates`**; approve/deny need **`admin:system`**.

---

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v2/microsoft-cas` | List all MS CA connections |
| POST | `/api/v2/microsoft-cas` | Create a new connection |
| GET | `/api/v2/microsoft-cas/<id>` | Get connection details |
| PUT | `/api/v2/microsoft-cas/<id>` | Update connection |
| DELETE | `/api/v2/microsoft-cas/<id>` | Delete connection |
| POST | `/api/v2/microsoft-cas/test` | Test a connection config (before saving) |
| POST | `/api/v2/microsoft-cas/<id>/test` | Test a saved connection |
| GET | `/api/v2/microsoft-cas/<id>/templates` | List available templates |
| POST | `/api/v2/microsoft-cas/<id>/sign/<csr_id>` | Sign a CSR |
| GET | `/api/v2/microsoft-cas/<id>/requests/<req_id>` | Check pending request status |
| GET | `/api/v2/microsoft-cas/requests/pending` | List pending sign requests |
| POST | `/api/v2/microsoft-cas/<id>/sync-crl` | Sync revocations from the CA's CRL |
| POST | `/api/v2/microsoft-cas/<id>/admin-channel/test` | Test the WinRM admin channel |
| POST | `/api/v2/microsoft-cas/<id>/publish-crl` | Publish a fresh CRL on the CA (admin channel) |
| POST | `/api/v2/microsoft-cas/<id>/inventory-sync` | Import certificates issued directly on the CA |
| GET | `/api/v2/microsoft-cas/<id>/reconciliation` | Compare CA-issued certs with UCM's known set |
| GET | `/api/v2/microsoft-cas/<id>/ca/health` | CA health snapshot (admin channel) |
| GET | `/api/v2/microsoft-cas/<id>/ca/pending` | List requests awaiting CA manager approval |
| POST | `/api/v2/microsoft-cas/<id>/ca/pending/<req_id>/approve` | Approve (resubmit) a pending request |
| POST | `/api/v2/microsoft-cas/<id>/ca/pending/<req_id>/deny` | Deny a pending request |

Revoking or renewing an AD CS-issued certificate uses the standard certificate endpoints (`POST /api/v2/certificates/<id>/revoke`, `/renew`), which route to the connector automatically for `source=msca` certificates.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| **Connection test fails** | Verify hostname resolution, port 443 open, and certsrv accessible via browser |
| **Authentication error** | Check credentials; for mTLS verify cert/key PEM format |
| **401/403 with a valid client cert** | DS Mapper not enabled on the HTTPS binding (`netsh http show sslcert`): see mTLS Step 3 |
| **Connection reset / `PR_CONNECT_RESET_ERROR`** | Client cert negotiation misconfigured: re-check mTLS Steps 3–4, or set Client certificates = Ignore for basic auth |
| **No templates found** | Ensure the service account has enrollment permissions on at least one template |
| **"Access denied" on sign** | Check template security permissions for the UCM account |
| **EOBO denied** | Verify enrollment agent certificate is valid and template allows EOBO |
| **Request stuck pending** | Approve/deny from UCM's **CA Control Panel** (admin channel), or on the Windows CA console (`certsrv.msc`), then **Check Status** on the CSR |
| **Kerberos fails** | Read the cause in the 400 answer (`Kerberos sign-in failed: ...`). Validate the keytab with `kinit -kt` as the UCM service user; check that `pyspnego[kerberos]` is installed (DEB/RPM/source), time is in sync, and the keytab was built with `ktutil addent -f` (KDC salt) |
| **Keytab path refused with 400** | The keytab lies inside the UCM data folder: move it elsewhere (for example under `/etc/ucm`) and save its new path |
| **Kerberos refused in FIPS mode** | The Kerberos library does its own cryptography outside the FIPS module (the Docker images): use certificate or Basic authentication |
| **403 when saving a Kerberos connection** | Creating, moving or retargeting a Kerberos connection needs `admin:system` |
| **SSL certificate error** | The CA's web server cert may not be trusted: check the "Verify SSL" option and provide a CA bundle if needed |
| **Revocation not reflected on the CA** | Enable the **WinRM admin channel**: without it, revoking an AD CS certificate is local to UCM only |
| **Admin channel test fails** | Verify WinRM is enabled on the CA (`Enable-PSRemoting`), the port/transport (5986 HTTPS / 5985 HTTP), that `pywinrm` is installed in UCM (bundled since v2.193), and that the account can manage certificates |
| **Admin channel: "Access is denied"** | The account lacks WinRM connect rights: add it to *Remote Management Users* and grant Read/Execute via `winrm configSDDL default` (see [Requirements](#requirements)) |
| **Approve issues nothing** | The CA re-pends resubmitted requests only if a policy forces it; ensure the template's approval requirement (not a global pend-all) is what's holding the request |
| **Inventory imports nothing** | Certificates may already be known (deduplicated by serial); use **full rescan**, or check the reconciliation view |

> 💡 Set `LOG_LEVEL=DEBUG` (Docker: `UCM_LOG_LEVEL=DEBUG`) and restart to see detailed certsrv communication logs.
