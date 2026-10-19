# Certificate Operations Guide

Complete guide to certificate lifecycle management in UCM.

---

## Creating Certificates

### Method 1: Manual Certificate Creation

#### Step 1: Navigate to Certificates
1. Click **"Certificates"** in sidebar
2. Click **"+ Create Certificate"** button

#### Step 2: Configure Certificate

**Distinguished Name (DN)**:
- **Common Name (CN)** - Required (e.g., "*.example.com", "vpn.company.com")
- **Organization (O)** - Company name
- **Organizational Unit (OU)** - Department
- **Country (C)** - 2-letter code
- **State/Province (ST)** - State name
- **Locality (L)** - City name

**Certificate Settings**:
- **Issuer CA** - Select which CA will sign this certificate
- **Validity Days** - Certificate lifetime (e.g., 365, 730)
- **Key Type** - RSA 2048, RSA 4096, ECDSA P-256, etc.
- **Hash Algorithm** - SHA-256 (recommended), SHA-384, SHA-512

**Extensions**:
- **Key Usage** - Digital Signature, Key Encipherment, etc.
- **Extended Key Usage**:
  - `Server Authentication` - Web servers (HTTPS)
  - `Client Authentication` - VPN clients, user auth
  - `Code Signing` - Software signing
  - `Email Protection` - S/MIME
- **Subject Alternative Names (SANs)**:
  - DNS names: `example.com`, `*.example.com`
  - IP addresses: `192.168.1.1`, `10.0.0.1`
  - Email addresses: `admin@example.com`

#### Step 3: Generate Certificate
1. Review all settings
2. Click **"Create Certificate"**
3. Certificate is generated with private key
4. Download or export as needed

---

### Method 2: Certificate Signing Request (CSR)

#### For External CSR
1. Generate CSR externally:
   ```bash
   openssl req -new -newkey rsa:2048 -nodes \
     -keyout private.key -out request.csr \
     -subj "/CN=example.com/O=Company/C=US"
   ```

2. In UCM:
   - Go to **CSRs** → **Upload CSR** (file or pasted PEM)
   - Select the pending request and click **Sign**
   - Select Issuer CA, validity and extensions
   - Optionally **Add names** (DNS, IP, email, URI) to those of the request, for instance the email address of an S/MIME certificate requested from a smart card (v2.238; API fields `san_dns`, `san_ip`, `san_email`, `san_uri`)
   - Sign, then download the certificate from **History**

On **CSRs › History**, **Download certificate** downloads the issued certificate and the request has its own button (before v2.238 the first one returned the request). **Sign again** (`POST /api/v2/csrs/<id>/resubmit`) puts a signed request back in the pending list, with its key when the server holds it, for a device that cannot produce the same request twice; the certificate already issued is left untouched.

Only Subject Alternative Name, Key Usage, Extended Key Usage, Basic Constraints, TLS Feature and OCSP No Check are taken from a leaf request (since v2.228): CRL Distribution Points, Authority Information Access, Certificate Policies and any other extension come from the CA, so a request cannot override them. Issuance policies and approval apply to Sign CSR and bulk signing as to the issue form (see [Approval Workflows](Approval-Workflows)).

> 💡 **Empty-subject CSRs**: when a CSR carries no subject (common with ACME-style clients), UCM populates the certificate's CN from the CSR's first SAN entry — a DNS name, or, since v2.207, an IP address (`certbot`-style CSRs whose only SAN is an IP previously produced certificates with a genuinely empty subject, which some clients such as Safari on iOS reject).

#### For a Certificate from an External CA (since v2.225)
When a public or third-party CA issues the certificate, keep the key in UCM and send only the request:

1. **CSRs** → **Generate CSR** (UCM creates and stores the key pair)
2. **Download CSR** and submit it to the external CA
3. Import the returned certificate: **Certificates** → **Import** (file or pasted PEM), or **Operations** → **Smart Import**
4. UCM recognises the certificate by its public key, completes the pending CSR and keeps its private key: the certificate exports with the key (PEM, PKCS#12, JKS) like any other

The CSR moves from **Pending** to **History**. The match is made on the key pair, so it holds when the CA rewrites the subject (many public CAs keep only the CN). A key that arrives alongside the certificate is attached when the CSR was uploaded without one.

To install the key elsewhere before the certificate comes back, **Download Private Key** on the pending CSR (or `GET /api/v2/csrs/<id>/export?format=key`; POST with a `password` for encrypted PKCS#8) provides it. Like every direct key export it requires the admin-only `read:private_keys` permission and is recorded in the audit log.

---

## Viewing Certificate Details

### Access Certificate Details
1. Go to **Certificates** page
2. Click on certificate row or **"View"** button

### Information Available

**Basic Information**:
- Subject DN (CN, O, OU, C, ST, L)
- Issuer CA name
- Serial Number
- Status (Active/Revoked)
- Validity period (Not Before / Not After)

**Technical Details**:
- Key Type and Size
- Hash Algorithm
- Public Key (PEM format)
- Fingerprints (SHA-256, SHA-1)
- Subject Key Identifier
- Authority Key Identifier

**Extensions**:
- Key Usage flags
- Extended Key Usage
- Subject Alternative Names
- CRL Distribution Points (if enabled on CA)
- Authority Information Access (OCSP + CA Issuers URLs)

**Files Available**:
- Certificate (PEM/DER)
- Private Key (PEM) ⚠️ Sensitive
- Certificate Chain
- PKCS#12 bundle

---

## Conformance Linting (v2.170+)

The **Lint** action on a certificate's detail panel runs it through standards linters and shows structured findings. It is **informative only** — it never blocks issuance.

**Profiles:**
- **RFC 5280** — the IETF X.509 profile; always relevant, even for a private/internal PKI.
- **CA/Browser Forum** — Baseline Requirements for public TLS server certificates. These rules target publicly-trusted certificates, so expect some non-applicable findings on an internal PKI (e.g. validity period, mandatory SAN/AIA/policy extensions).

**Findings** are graded by severity: `fatal`, `error`, `warning`, `notice`, `info`. A clean certificate shows *No issues found*.

**Engine:** linting is powered by [pkilint](https://github.com/digicert/pkilint) (a pure-Python linter) and, when its binary is present on the server, [zlint](https://github.com/zmap/zlint) as a second opinion. pkilint is an **optional** server dependency — when it is not installed, the feature degrades gracefully and reports the linter as unavailable.

> Typical use: validate that a template produces conformant certificates, diagnose why a strict client rejects a certificate, or audit imported certificates.

---

## Exporting Certificates

### Export Formats

#### 1. PEM Format (Recommended)
- **Certificate Only**:
  ```bash
  # Download from UI or via API
  curl -k https://your-server:8443/api/v2/certificates/{id}/export?format=pem
  ```
  
- **Certificate + Private Key**:
  - Click **"Export → PEM (with key)"**
  - ⚠️ Keep private key secure!

- **Full Chain**:
  - Certificate + Intermediate CA(s); since v2.230 the self-signed Root CA is added only when **Include Root CA** is ticked (PEM, PKCS#7, PKCS#12 and JKS alike)
  - Click **"Export → Chain (PEM)"**

#### 2. DER Format
- Binary format
- Use for: Windows Certificate Store, some Java applications
- Click **"Export → DER"**

#### 3. PKCS#12 (.p12/.pfx)
- Password-protected bundle
- Contains: Certificate + Private Key + Chain
- Use for: Windows, browsers, email clients
- Steps:
  1. Click **"Export → PKCS#12"**
  2. Enter password (8 to 256 characters; exporting a private key requires `read:private_keys`, held by administrators by default); tick **Compatibility mode** for older importers (see [Certificate Export](Certificate-Export))
  3. Re-enter password
  4. Download `.p12` file

#### 4. PKCS#7 (.p7b)
- Certificate chain bundle format
- Contains: Certificate + Chain (no private key)
- Use for: Windows IIS, Java applications

### Use Cases

**Web Server (Apache/Nginx)**:
```bash
# PEM format (certificate + key + chain)
# Apache:
SSLCertificateFile /path/to/certificate.pem
SSLCertificateKeyFile /path/to/private.key
SSLCertificateChainFile /path/to/chain.pem

# Nginx:
ssl_certificate /path/to/fullchain.pem;  # cert + chain
ssl_certificate_key /path/to/private.key;
```

**VPN Server (OpenVPN)**:
```bash
# PEM format
cert /path/to/server.crt
key /path/to/server.key
ca /path/to/ca.crt
```

**Email Client (Thunderbird/Outlook)**:
```bash
# PKCS#12 format
# Import .p12 file with password
# Settings → Security → Certificates → Import
```

**Browser (Chrome/Firefox)**:
```bash
# PKCS#12 format
# Settings → Privacy & Security → Certificates → Import
```

---

## Renewing Certificates

### In-place renewal (since v2.214)

Renewing a certificate (the **Renew** button, `POST /api/v2/certificates/<id>/renew`, bulk renew, or the auto-renewal scheduler) updates the **existing certificate record in place**:

- the certificate's `id` and `refid` **never change** — API consumers and integrations keep their stored references across renewals
- `created_at` keeps the original issuance date; `renewed_at` and `renewed_times` track the renewal history
- a new serial number and validity window are issued; the **superseded serial stays published on the CRL** (reason `superseded`) and answers `revoked` over OCSP until the old certificate's original expiry, so relying parties that cached the old certificate see it invalidated
- certificates whose private key UCM holds are **re-keyed** on renewal, with the same key family and curve (a DSA certificate cannot be renewed, v2.240). Since v2.228 a certificate whose private key the server does not hold (SCEP, EST, WSTEP and ACME enrolments, imports without a key) is **not renewed in place**: manual and bulk renewal refuse it with the reason, since the device renews through its own protocol
- extensions are rebuilt from the CA's current configuration and the issuance rules (CRL Distribution Points, AIA, policies, Key Usage constrained to the key type, Certificate Transparency), not copied from the old certificate (since v2.228)
- certificates bound to [deploy targets](Deploy-Hooks) are **automatically redeployed** after the renewal (files pushed again, reload command run)
- a **revoked** certificate cannot be renewed (HTTP 409) — issue a new certificate instead
- since v2.236 the **Renew** button asks for the validity of the new certificate, prefilled with the current duration; the API takes `validity_days` (1-3650). Issuance policies and the CA's expiry still cap it, and a shortened duration is reported. Bulk renewal keeps each certificate's duration, and a certificate issued by a Microsoft CA takes its duration from that CA

### Archived rows (protocol re-enrolments)

When a device re-enrols through SCEP, EST or ACME, the previous record is kept as **archived** for history. Archived rows show an "Archived" badge on the Certificates page and can be listed with the `archived` status filter (`GET /api/v2/certificates?status=archived`) (since v2.228).

### Auto-Renewal
- SCEP clients can auto-renew via SCEP protocol
- EST clients can auto-renew via `/simplereenroll` (requires mTLS)
- UCM includes a built-in auto-renewal scheduler that checks every 12 hours for certificates nearing expiration — it uses the same in-place renewal routine as manual and bulk renewal
- **Short-lived certificates (since v2.236)**: renewal never starts before the last third of a certificate's lifetime, whatever the configured window. A 27-day certificate is renewed with 9 days left instead of on every pass
- **Run now** (Settings › Auto-renewal) also reports the expiring certificates it left alone and why: not yet in the last third of their lifetime, private key not held by the server, or source not selected (since v2.238)
- **Sources** (Settings): the scheduler renews certificates whose private key the server holds. The default sources are `manual` (issued from the form or a signed request), `scep`, `acme` and `est` (enrolments with a server-generated key); devices holding their own key renew through their protocol (since v2.228)
- Under a policy that governs renewal and requires approval, the scheduler queues the renewal instead of performing it (since 2.243)
- A certificate whose renewal is **queued for approval** is left to that decision, as long as it can come before the certificate expires; a certificate an operator renewed during the batch is not renewed a second time, and one deleted during the batch is skipped (since v2.228)
- See [SCEP Server Guide](SCEP-Server), [EST Protocol](EST-Protocol)

---

## Revoking Certificates

### When to Revoke
- ✅ Private key compromised
- ✅ Certificate no longer needed
- ✅ Information in certificate incorrect
- ✅ Organizational change
- ✅ Security incident

### How to Revoke
1. Go to Certificate Details page
2. Click **"Revoke Certificate"** button
3. Select **Revocation Reason** (RFC 5280 reason code, recorded on the certificate and published on the CRL; the dialog explains the selected code):
   - `Unspecified` (default)
   - `Key Compromise` ⚠️ Most serious: relying parties should distrust every signature made with the key
   - `CA Compromise`
   - `Affiliation Changed`
   - `Superseded` - Certificate replaced
   - `Cessation of Operation`
   - `Certificate Hold` - Temporary, can be lifted with Remove Hold
   - `Privilege Withdrawn`
   - `AA Compromise`
4. Confirm revocation

The same reason selector appears in the row action of the Certificates page, in detail windows, in the user portal and in bulk revocation (Operations, one reason for the whole selection). Over the API, send `reason` with the revoke request; an unknown value is rejected with `400` (since v2.223).

Since 2.243, under a policy that governs revocation and requires approval, the revocation of a non-admin is queued instead (*Revocation submitted for approval*), and performed with the chosen reason once approved. See [Approval Workflows](Approval-Workflows#revocation-since-2243).

### After Revocation
- ✅ Certificate status → "Revoked"
- ✅ CRL automatically regenerated (if CDP enabled)
- ✅ OCSP status updated (if OCSP enabled)
- ✅ Certificate cannot be un-revoked (except "Certificate Hold")

### Remove Hold (Unhold)

If a certificate was revoked with the **Certificate Hold** reason, it can be restored to valid status:

1. Open the revoked certificate details
2. The **Remove Hold** button appears in the action bar
3. Click **Remove Hold** to restore the certificate

**What happens when you remove a hold:**
- ✅ Certificate status returns to **Valid**
- ✅ CRL is regenerated for the issuing CA (certificate removed from revocation list)
- ✅ OCSP cache is invalidated (next OCSP query returns "good")
- ✅ Audit log entry created (`certificate.unheld`)

> 💡 **Certificate Hold** is useful for temporary suspensions — lost device, pending investigation, or administrative review. Unlike other revocation reasons, holds are reversible.

### Deleting Certificates (since v2.214)

A **valid, non-revoked** certificate can no longer be deleted — deletion used to remove the record while the certificate stayed trusted until expiry, with no CRL/OCSP trace. **Revoke it first** so relying parties see the change; a delete attempt on a valid certificate returns HTTP 409 (bulk delete reports the item as failed). Since v2.231 the delete dialog explains this before anything is deleted and offers **Revoke, then delete** in one step. Deleting a user (mTLS) certificate revokes it on the way out (since v2.230). Expired or revoked certificates, and CSR-only records, delete normally. Revocations are persisted independently of the certificate record (`revoked_serials`), so a revoked-then-deleted serial keeps appearing on the CRL and answering `revoked` over OCSP until its original expiry. The same guard applies to SSH certificates (since v2.213).

### Display name (since v2.211)

Certificates have a mutable **display name** (description) independent from the CN — rename from the certificates list. It defaults to the CN, or to the first SAN DNS name for CN-less certificates (CA/B Forum profiles, Let's Encrypt `tlsserver`/`shortlived`). Since v2.233 the list, its CSV export and the certificate pickers show the Common Name first with the description alongside, and the picker counts the SANs of a certificate that has several.

The list also has a sortable **Created** column (the date the entry was added to UCM), and whatever is created from the interface (issued, signed or approved certificate, CA, CSR, trust store entry, SSH CA or certificate, single Smart Import object) opens straight away (since v2.234).

---

## Certificate Management Best Practices

### Certificate Lifetime
- **Web Servers**: 1 year or less (365 days), renewed automatically. Publicly trusted TLS certificates are capped at 200 days since 15 March 2026 (CA/Browser Forum ballot SC-081, 100 days from March 2027 and 47 days from March 2029); a private CA is not bound by that cap
- **VPN Servers**: 1-3 years
- **User Certificates**: 1 year
- **Code Signing**: 3 years
- **Internal Services**: 2-5 years

### Key Type Selection
- **RSA 2048**: Standard, widely compatible Recommended
- **RSA 4096**: Higher security, slightly larger
- **ECDSA P-256**: Modern, efficient, smaller certificates

> ⚠️ **Enforced minimum (since v2.204)**: RSA < 2048 bits, EC curves other than NIST P-256/P-384/P-521, and key types UCM cannot assess are **refused with an explicit error on every issuance path** — UI/API, Sign-CSR, ACME, EST, SCEP and renewals. This is a hard floor with no opt-out (not a recommendation): a weak-key CSR must be re-keyed on the requesting system. Ed25519/Ed448 are accepted.

### Subject Alternative Names (SANs)
Always include SANs for:
- ✅ DNS names (required for HTTPS)
- ✅ IP addresses (if accessing by IP)
- ✅ Wildcard domains (`*.example.com`)

Example:
```
CN=example.com
SANs:
  - DNS: example.com
  - DNS: www.example.com
  - DNS: *.example.com
  - IP: 192.168.1.100
```

### Security
1. ✅ **Never share private keys** - Keep them secure
2. ✅ **Use strong passwords** for PKCS#12 exports
3. ✅ **Revoke immediately** if key compromised
4. ✅ **Monitor expiration** - Set reminders 30 days before
5. ✅ **Regular audits** - Review active certificates monthly

---

## Troubleshooting

### Certificate Not Trusted
- ✅ Import Root CA into client trust store
- ✅ Verify certificate chain is complete
- ✅ Check CA is not revoked
- ✅ Verify certificate validity dates

### Private Key Mismatch
- ✅ Re-export certificate with matching key
- ✅ Verify certificate and key are from same generation
- ✅ Test: `openssl rsa -in key.pem -check`

### SAN Not Working
- ✅ Verify SAN extension is present: `openssl x509 -in cert.pem -text -noout`
- ✅ Check DNS name matches exactly (case-sensitive)
- ✅ Wildcard certificates: `*.example.com` matches `sub.example.com` but NOT `example.com`

### Export PKCS#12 Fails
- ✅ Use a password of 8 to 256 characters (length is the only rule; prefer a long passphrase)
- ✅ Check you hold `read:private_keys` (administrators by default)
- ✅ Check private key is available
- ✅ Verify certificate is not revoked

---

## Related Pages

- [CA Management](CA-Management)
- [Certificate Export](Certificate-Export)
- [SCEP Server](SCEP-Server)
- [API Reference - Certificate Endpoints](API-Reference#certificate-endpoints)

---

## Approval Workflows

Policies can require approval before certificate issuance and, since 2.243, before renewals and revocations (see [Approval Workflows](Approval-Workflows#operations-since-2243)). When a certificate request matches an active policy, the request is held in a pending state until the required number of approvals is met.

### How It Works

1. **Policy evaluation** — When a certificate is requested, `PolicyEvaluationService.check_approval_required()` evaluates all active policies ordered by priority (lower number = higher priority).
2. **Pattern matching** — Policies match against CN and SAN DNS names using prefix/suffix matching. A wildcard policy (`*.` pattern) specifically triggers for certificates with wildcard names (e.g., `*.example.com`).
3. **Approval request created** — If a policy matches, an `ApprovalRequest` is created with status `pending`. The full certificate request data is stored for later issuance.
4. **Admin review** — Users with `write:approvals` permission can approve or reject pending requests. A rejection reason is required for denials.
5. **Auto-issuance** — When the required number of approvals is met, the certificate is automatically generated and signed using the stored request parameters.

### Policy Matching Rules

| Pattern Type | Example Pattern | Matches |
|-------------|----------------|---------|
| Prefix match | `internal` | `internal.example.com`, `internal-api.dev` |
| Suffix match | `.example.com` | `www.example.com`, `api.example.com` |
| Wildcard policy | `*.` | Any certificate with `*.domain` CN or SAN |
| CA scope | (CA ID) | Only certificates issued by a specific CA |
| Template scope | (Template ID) | Only certificates using a specific template |

### Approval States

| State | Description |
|-------|-------------|
| `pending` | Awaiting required approvals |
| `approved` | Approval threshold met; certificate auto-issued |
| `rejected` | Any reviewer denied the request (rejection is final) |
| `expired` | Request expired without sufficient approvals (7-day window) |
| `cancelled` | Since 2.243: the requester performed the action directly, or approved a duplicate of the request |

### API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v2/approvals` | GET | List approval requests (filterable by status) |
| `/api/v2/approvals/<id>` | GET | Get approval request details |
| `/api/v2/approvals/<id>/approve` | POST | Approve a pending request |
| `/api/v2/approvals/<id>/reject` | POST | Reject a pending request (comment required) |
| `/api/v2/approvals/stats` | GET | Approval statistics (pending/approved/rejected counts) |

> 💡 A single rejection from any reviewer immediately denies the request, regardless of how many approvals have been collected.

---

**Last Updated**: 2026-10-19
