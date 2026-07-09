# Microsoft AD CS Integration

UCM integrates with **Microsoft Active Directory Certificate Services (AD CS)** to sign CSRs using your existing Windows PKI infrastructure. This bridges your internal CA with UCM's certificate lifecycle management.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Connection Setup](#connection-setup)
- [Authentication Methods](#authentication-methods)
- [Signing CSRs](#signing-csrs)
- [Enroll on Behalf Of (EOBO)](#enroll-on-behalf-of-eobo)
- [Pending Approvals](#pending-approvals)
- [API Reference](#api-reference)
- [Troubleshooting](#troubleshooting)

---

## Overview

UCM connects to the Microsoft CA web enrollment service (certsrv) to:

- **Sign CSRs** using AD CS certificate templates
- **Track pending requests** for templates requiring manager approval
- **Enroll on behalf of other users** using enrollment agent certificates (EOBO)
- **Discover available templates** from the connected CA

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
| **CA Common Name** | CN of the CA (auto-detected if empty) | No |
| **Authentication Method** | cert, basic, or kerberos | Yes |
| **Default Template** | Template to use when none specified | No |

4. Enter credentials for the chosen authentication method
5. Click **Test Connection** to verify connectivity and discover templates
6. Click **Save**

---

## Authentication Methods

### Client Certificate (mTLS) — Recommended

Most secure method. Does not require domain join. This procedure uses **Active Directory client certificate mapping**: IIS maps the client certificate to the AD account through the UPN in the certificate's Subject Alternative Name — no manual one-to-one mapping to maintain.

**Step 1 — issue a client certificate to the UCM service account:**

The certificate must be issued by your enterprise AD CS (so it chains to a CA present in the NTAuth store) and must carry the service account's UPN as a SAN. The stock **User** template does both automatically (subject is built from AD).

Either use the Certificates MMC as the service account, or submit a CSR through certsrv while authenticated as the service account:

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout client-key.pem \
  -out client.csr -subj "/CN=svc_ucm"
# Submit client.csr via https://ca.example.com/certsrv (template: User),
# authenticated as svc_ucm — the issued cert gets svc_ucm's UPN as SAN.
```

If you enrolled via MMC instead, export as PFX and convert to PEM:
```bash
openssl pkcs12 -in client.pfx -out client-cert.pem -clcerts -nokeys
openssl pkcs12 -in client.pfx -out client-key.pem -nocerts -nodes
```

Paste the certificate and key PEM content into the UCM connection form.

**Step 2 — IIS configuration (on the CA host, elevated PowerShell):**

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

**Step 3 — enable the DS Mapper on the HTTPS binding.** This is the step most guides miss: without it, the client certificate is negotiated but never mapped to an AD account, and you get 401/403 even with a valid certificate. `netsh` cannot update a binding in place — delete and re-add it:

```powershell
# Read the current values first: netsh http show sslcert
netsh http delete sslcert ipport=0.0.0.0:443
netsh http add sslcert ipport=0.0.0.0:443 certhash=<thumbprint> `
  appid='{4dc3e181-e14b-4a21-b022-59fc669b0914}' certstorename=MY dsmapperusage=enable
iisreset
```

**Step 4 — SSL settings on certsrv:** set **Client certificates** = **Accept** or **Require**:

```powershell
Set-WebConfigurationProperty -PSPath 'MACHINE/WEBROOT/APPHOST' -Location 'Default Web Site/certsrv' `
  -Filter 'system.webServer/security/access' -Name sslFlags -Value 'Ssl,SslNegotiateCert'
# Use 'Ssl,SslNegotiateCert,SslRequireCert' to enforce mTLS only
```

With **Accept**, Basic/Windows authentication keeps working on the same vdir, so a basic-auth UCM connection and an mTLS one can coexist — convenient for migrating. With **Require**, requests without a client certificate get a clean HTTP 403 (surfaced as-is by UCM's Test Connection).

> ⚠️ **`PR_CONNECT_RESET_ERROR` / connection reset during handshake**: this happens when client certificate negotiation is misconfigured at the SChannel level — typically the `SslNegotiateCert` flag missing while something else requests a cert, or a stale SSL binding. Re-check steps 3–4 (`netsh http show sslcert` should show *DS Mapper Usage: Enabled*). On current Windows Server, the trusted issuers list is not sent by default (`SendTrustedIssuerList = 0`) and that is fine — you normally do **not** need to configure one.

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

**In UCM:** create an AD CS connection with `Authentication Method = basic`, `username = DOMAIN\svc_ucm`, `password = <password>`, `Verify SSL` off unless you trust the CA's web server cert.

> ⚠️ Basic auth sends credentials in base64 — always use HTTPS.

> 💡 If UCM returns **401** while the browser works: Basic auth is not enabled in IIS on the certsrv vdir, or an url-authorization rule rejects the service account. Re-check the table above.

> 💡 If UCM returns **502** (or the browser shows `PR_CONNECT_RESET_ERROR`): the certsrv vdir is set to **Accept** or **Require** client certificates while UCM is configured for basic auth. Set **Client certificates = Ignore**.

### Kerberos

Authenticates against certsrv with a Kerberos ticket (SPNEGO/Negotiate). No password is stored in UCM — credentials come from a **keytab** on the UCM host. Works without domain-joining the UCM server.

> Requires a UCM build newer than 2.188 (earlier builds fail with `No module named 'requests_ntlm'` in kerberos mode).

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
- The `requests-kerberos` package in UCM's virtualenv:
  ```bash
  /opt/ucm/venv/bin/pip install requests-kerberos
  ```
- Time in sync with the DC (Kerberos tolerates ~5 min of skew).
- Not available in Docker deployments.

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

**In UCM:** create an AD CS connection with `Authentication Method = kerberos`, `Kerberos Principal = svc_ucm@CORP.EXAMPLE.COM`, `Keytab Path = /etc/ucm/adcs.keytab`.

> 💡 To debug ticket acquisition, run `KRB5_TRACE=/dev/stderr kinit -kt /etc/ucm/adcs.keytab svc_ucm@CORP.EXAMPLE.COM` on the UCM host — it shows the KDC contacted, the salt, and the enctypes negotiated.

---

## Signing CSRs

### From the CSRs Page

1. Navigate to **CSRs → Pending**
2. Select a CSR and click **Sign**
3. Switch to the **Microsoft CA** tab
4. Select the MS CA connection
5. Select the certificate template (templates are loaded from the CA)
6. Click **Sign**

### Outcome

- **Auto-approved template**: The signed certificate is returned immediately and imported into UCM
- **Manager approval required**: The request is saved as Pending in UCM with the MS CA request ID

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
- `EnrolleeObjectName:<DN>` — identifies the target user in Active Directory
- `EnrolleePrincipalName:<UPN>` — the user's principal name (login)

### Using EOBO in the UI

1. In the sign modal, select the Microsoft CA connection and template
2. Check **Enroll on Behalf Of (EOBO)**
3. Fields auto-populate from the CSR data:
   - **Enrollee DN** — from the CSR subject (e.g., `CN=John Doe,OU=Users,DC=corp,DC=local`)
   - **Enrollee UPN** — from the CSR SAN email (e.g., `john.doe@corp.local`)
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
2. The CSR is marked as **Pending MS CA Approval** in UCM
3. A CA manager approves or denies the request on the Windows CA console
4. In UCM, click **Check Status** on the pending CSR to poll the CA:
   - **Issued** → certificate is downloaded and imported
   - **Denied** → request is marked as denied with the reason
   - **Still Pending** → no change, check again later

### API Status Check

```bash
curl https://ucm:8443/api/v2/microsoft-cas/<msca_id>/requests/<request_id>
```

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

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| **Connection test fails** | Verify hostname resolution, port 443 open, and certsrv accessible via browser |
| **Authentication error** | Check credentials; for mTLS verify cert/key PEM format |
| **401/403 with a valid client cert** | DS Mapper not enabled on the HTTPS binding (`netsh http show sslcert`) — see mTLS Step 3 |
| **Connection reset / `PR_CONNECT_RESET_ERROR`** | Client cert negotiation misconfigured — re-check mTLS Steps 3–4, or set Client certificates = Ignore for basic auth |
| **No templates found** | Ensure the service account has enrollment permissions on at least one template |
| **"Access denied" on sign** | Check template security permissions for the UCM account |
| **EOBO denied** | Verify enrollment agent certificate is valid and template allows EOBO |
| **Request stuck pending** | Approve/deny on the Windows CA console (`certsrv.msc`) |
| **Kerberos fails** | Validate the keytab with `kinit -kt` as the UCM service user; check `requests-kerberos` is installed, time is in sync, and the keytab was built with `ktutil addent -f` (KDC salt) |
| **Kerberos: `No module named 'requests_ntlm'`** | Fixed in UCM builds newer than 2.188 — update UCM |
| **SSL certificate error** | The CA's web server cert may not be trusted — check the "Verify SSL" option and provide a CA bundle if needed |

> 💡 Enable debug logging in UCM Settings to see detailed certsrv communication logs.
