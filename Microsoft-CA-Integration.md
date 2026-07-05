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

Most secure method. Does not require domain join.

**Prerequisite — issue a client certificate to the UCM service account:**

1. On the Windows CA, issue a client certificate for the UCM service account (Authentication Certificate template).
2. Export as PFX.
3. Convert to PEM:
   ```bash
   openssl pkcs12 -in client.pfx -out client-cert.pem -clcerts -nokeys
   openssl pkcs12 -in client.pfx -out client-key.pem -nocerts -nodes
   ```
4. Paste the certificate and key PEM content into the UCM connection form.

**IIS configuration (certsrv virtual directory):**

In **IIS Manager** → **Default Web Site** → **certsrv** → **Authentication**:

| Authentication type | Status |
|---|---|
| Anonymous Authentication | Disabled |
| Basic Authentication | Disabled |
| Windows Authentication | Disabled |
| Client Certificate Mapping Authentication | **Enabled** |

Then **certsrv** → **SSL Settings**: set **Client certificates** = **Require** (or **Accept**).

> ⚠️ SChannel requires a **Trusted Issuers List** for client cert negotiation. Without it, the TLS handshake resets (`PR_CONNECT_RESET_ERROR` in Firefox). Add the root CA that issued `svc_ucm`'s client cert to the **Server Certificates → Trusted Root / Intermediate** store on the CA host, or set `SendTrustedIssuerList = 1` and bind a Trusted Issuer List.

> 💡 If UCM returns **502**: UCM is configured for `basic` auth while IIS expects a client cert. Switch the UCM connection to **Authentication Method = certificate** and paste the PEMs, or use Basic auth mode (Ignore client certificates in IIS).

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

Uses the machine's Kerberos ticket for authentication.

**Requirements:**
- UCM server must be domain-joined, or a keytab must be configured
- `requests-kerberos` Python package must be installed
- Not available in Docker deployments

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
curl -X POST https://ucm:8443/api/v2/msca/<msca_id>/sign/<csr_id> \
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
curl -X POST https://ucm:8443/api/v2/msca/<msca_id>/sign/<csr_id> \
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
curl -X POST https://ucm:8443/api/v2/msca/<msca_id>/check-status/<request_id>
```

---

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v2/msca` | List all MS CA connections |
| POST | `/api/v2/msca` | Create a new connection |
| GET | `/api/v2/msca/<id>` | Get connection details |
| PUT | `/api/v2/msca/<id>` | Update connection |
| DELETE | `/api/v2/msca/<id>` | Delete connection |
| POST | `/api/v2/msca/<id>/test` | Test connection |
| GET | `/api/v2/msca/<id>/templates` | List available templates |
| POST | `/api/v2/msca/<id>/sign/<csr_id>` | Sign a CSR |
| POST | `/api/v2/msca/<id>/check-status/<req_id>` | Check pending request status |
| GET | `/api/v2/msca/<id>/requests` | List all sign requests |

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| **Connection test fails** | Verify hostname resolution, port 443 open, and certsrv accessible via browser |
| **Authentication error** | Check credentials; for mTLS verify cert/key PEM format |
| **No templates found** | Ensure the service account has enrollment permissions on at least one template |
| **"Access denied" on sign** | Check template security permissions for the UCM account |
| **EOBO denied** | Verify enrollment agent certificate is valid and template allows EOBO |
| **Request stuck pending** | Approve/deny on the Windows CA console (`certsrv.msc`) |
| **Kerberos fails** | Check keytab, domain join, and `requests-kerberos` package |
| **SSL certificate error** | The CA's web server cert may not be trusted — check the "Verify SSL" option and provide a CA bundle if needed |

> 💡 Enable debug logging in UCM Settings to see detailed certsrv communication logs.
