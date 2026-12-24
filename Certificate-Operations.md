# Certificate Operations Guide

**Version:** 3.12

Complete guide to certificate lifecycle management in UCM.

![Certificates](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/certificates.png)

---

## Creating Certificates

### Method 1: Manual Certificate Creation

#### Step 1: Open the form
1. Click **Certificates** in the top bar
2. Click **Issue** in the page header (also **Issue** on the Overview, or *Issue New Certificate* in the search)

The form has two steps, **Configure** then **Review**. The column beside it says what the template and the CA policies impose. A form closed without issuing keeps its draft for its next opening, in memory only, never with a key or a password.

#### Step 2: Configure

**Main fields**: **Template**, **Authority**, **Common name**, **Description**, **Key source** (*Generate the key in UCM*, or *Provide a CSR*, which joins the CSR list and is then signed), **Key algorithm**, the validity (a duration in seconds, minutes, hours, days or years, days by default, or an end date) and the alternative names. Since 3.9 a validity lasts at least 60 seconds and ends before 9999-12-31T23:59:59Z, without the former ceiling of ten years; an [issuance policy](Approval-Workflows)'s maximum validity still caps it. An authority or a template is chosen for you only when it is the only one. The preselected key is the server default for the chosen CA and template; a key you pick yourself is kept.

**Without expiry (since 3.9, [#497](https://github.com/NeySlim/ultimate-ca-manager/issues/497)).** Under a CA without expiry (see [CA Management](CA-Management)), outside CA/Browser Forum mode, the form offers **Without expiry**, and so does **Sign CSR**; a template can carry it too ([Certificate Templates](Certificate-Templates)). The certificate gets notAfter 99991231235959Z, the value RFC 5280 §4.1.2.5 reserves for no expiry: only its revocation ends it. It is refused under an issuing CA that has an end, under a policy that caps the validity, and in CA/Browser Forum mode. Such a certificate reads **No expiry** in the interface and the CSV reports, and the API answers `no_expiry: true` and `days_remaining: null`. Over the API, send `no_expiry: true` without `validity_days` or `validity_seconds`.

**Advanced** (folded until you open it) holds the certificate type, the EKUs, the full subject, the hybrid pair (RFC 9763) and custom extensions.

**Distinguished Name (DN)**:
- **Common Name (CN)** - Required (e.g., "*.example.com", "vpn.company.com")
- **Organization (O)** - Company name
- **Organizational Unit (OU)** - Department
- **Country (C)** - 2-letter code
- **State/Province (ST)** - State name
- **Locality (L)** - City name

**Certificate Settings**:
- **Authority**: the CA that signs this certificate
- **Validity**: certificate lifetime (e.g., 365, 730 days)
- **Key algorithm**: RSA 2048, RSA 4096, ECDSA P-256, etc.
- **Certificate Type** (Advanced): it sets the Key Usage and Extended Key Usage, unless the template defines them

A request that names no key or hash follows one default on every issuance path: without a profile or policy it is RSA-2048 with SHA-256; a profile or policy that refuses it moves to the first accepted type, in this order: RSA-3072, EC-P256, EC-P384, then RSA-4096, EC-P521 and the other keys UCM issues (Brainpool curves outside FIPS mode, ML-DSA where available, never EdDSA) since 3.9 ([#500](https://github.com/NeySlim/ultimate-ca-manager/issues/500)). It answers 400 only when none is accepted, naming the policies in conflict (up to four), each once.

The signature digest is not chosen on the form: it comes from the template, else from the CA key, as the policies allow; a new intermediate CA never takes a hash below its parent's key or its own.

**Extensions** (from the certificate type or the template):
- **Extended Key Usage**:
  - `Server Authentication`: web servers (HTTPS)
  - `Client Authentication`: VPN clients, user auth
  - `Code Signing`: software signing
  - `Email Protection`: S/MIME
- **Subject Alternative Names (SANs)**:
  - DNS names: `example.com`, `*.example.com`
  - IP addresses: `192.168.1.1`, `10.0.0.1`
  - Email addresses: `admin@example.com`

#### Step 3: Review and issue
1. **Review** shows exactly the request about to be sent, and holds the only **Issue** button
2. The dialog ends on the certificate issued, with a link to view it, or on the request held for approval when a policy requires one
3. Export it from its inspector as needed

**Unique subject per CA.** A CA option, off by default, refuses a certificate whose subject a certificate of another entity already carries under that CA, expired or revoked included (RFC 5280 §4.1.2.6), on every issuance path. The same key, a renewal, the ACME account or the Windows SID make the same entity; manual issuance and CSR signing let an operator attest, audited, that the new certificate is for the entity already carrying the subject (*Issue to the same entity*).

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
   - Go to **CSRs** (Modules, PKI) → **Upload CSR** (file or pasted PEM); a CSR can also be pasted into the issue form (*Provide a CSR*). Since 2.243 a request generated by Windows or Intune (Basic Constraints `CA:FALSE` with a path length) uploads, signs and goes through approval like any other; before, its upload failed with an error 500
   - Select the pending request and click **Sign**
   - Select Issuer CA, validity and extensions
   - Optionally **Add names** (DNS, IP, email, URI) to those of the request, for instance the email address of an S/MIME certificate requested from a smart card (v2.238; API fields `san_dns`, `san_ip`, `san_email`, `san_uri`)
   - Sign, then download the certificate from the **Signed** tab

On **CSRs › Signed** (`?tab=history`), **Download certificate** downloads the issued certificate and the request has its own button, and *View certificate* opens the certificate in the inspector of the Certificates page. A CSR signed with SHA-1 or MD5 is refused at upload and import ("CSR signed with an unsupported hash algorithm"). **Sign again** (`POST /api/v2/csrs/<id>/resubmit`) puts a signed request back in the pending list, with its key when the server holds it, for a device that cannot produce the same request twice; the certificate already issued is left untouched.

Only Subject Alternative Name, Key Usage, Extended Key Usage, Basic Constraints, TLS Feature and OCSP No Check are taken from a leaf request (since v2.228): CRL Distribution Points, Authority Information Access, Certificate Policies and any other extension come from the CA, so a request cannot override them. Issuance policies and approval apply to Sign CSR and bulk signing as to the issue form (see [Approval Workflows](Approval-Workflows)).

> 💡 **Empty-subject CSRs**: when a CSR carries no subject (common with ACME-style clients), UCM populates the certificate's CN from the CSR's first SAN entry: a DNS name, or an IP address (some clients, such as Safari on iOS, reject a certificate with an empty subject).

#### For a Certificate from an External CA (since v2.225)
When a public or third-party CA issues the certificate, keep the key in UCM and send only the request:

1. **CSRs** → **Generate CSR** (UCM creates and stores the key pair; the subject takes C, ST, L, O, OU, CN and Email)
2. **Download CSR** and submit it to the external CA
3. Import the returned certificate: **Certificates** → **Import** (file or pasted PEM), or **Operations** → **Import** → **Import files…** (Smart Import)
4. UCM recognises the certificate by its public key, completes the pending CSR and keeps its private key: the certificate exports with the key (PEM, PKCS#12, JKS) like any other

The CSR moves from **Pending** to **Signed**. The match is made on the key pair, so it holds when the CA rewrites the subject (many public CAs keep only the CN). A key that arrives alongside the certificate is attached when the CSR was uploaded without one.

To install the key elsewhere before the certificate comes back, **Download Private Key** on the pending CSR (or `GET /api/v2/csrs/<id>/export?format=key`; POST with a `password` for encrypted PKCS#8) provides it. It requires the `read:private_keys` permission (Admin among the built-in roles) and is recorded in the audit log as `csr_key_exported`.

---

## Viewing Certificate Details

### Access Certificate Details
1. Go to the **Certificates** page (state tabs: All, To renew, Valid, Expired, Revoked, Archived, plus Orphans and Revoked chain (certificates under a revoked CA) when there are any; every tab but Archived shows its count)
2. Click anywhere on the certificate's row: it opens in the **inspector**, a tabbed dock under the list or on its right (full screen on a phone)

Several objects stay open as tabs across pages, and the open object and its section are in the address (`/certificates?item=<id>`; former `/certificates/<id>` links lead there), so a reload or a shared link reopens them. The heading holds the name, state, **Export** and **Renew**; the ⋯ menu holds the other actions (Revoke the certificate…, Lint, Rename, Upload private key, Remove Hold, Lift revocation, Recover key, Delete, View its activity, Add to favorites...), as your role and the certificate's state allow. *Detach into a window* moves it to a window over the page; several can stay open side by side.

### Inspector Sections

- **Overview**: validity, identity and key, the chain of trust as a tree with each node's role, the comment, and under *More details* the deployments; the last failure of UCM's ACME client for it when there is one
- **Chain**, **Extensions** (with their OIDs), **History** and **PEM**. **History** shows the dates of the certificate's record and, with `read:audit`, the latest 100 audit entries of this certificate since its creation. Before 3.10 ([#503](https://github.com/NeySlim/ultimate-ca-manager/issues/503)) it lost a certificate's entries once 100 operations on other certificates had followed, and under SQLite a new certificate could show the history of a deleted one with the same id: certificate ids are now never reused (see [Database Backend](Database-Backend#ids-are-never-reused))

### Information Available

**Basic Information**:
- Subject DN (CN, O, OU, C, ST, L)
- Issuer CA name
- Serial Number (shown as colon hex; the API returns `serial_number` in decimal for every certificate and revocation, and the search finds a serial typed in hex)
- Status (Valid, Revoked...)
- Validity period (Not Before / Not After)

**Technical Details**:
- Key Type and Size
- Hash Algorithm
- Fingerprints (SHA-256, SHA-1)
- Subject Key Identifier
- Authority Key Identifier

**Extensions**:
- Key Usage flags
- Extended Key Usage
- Subject Alternative Names
- CRL Distribution Points (if enabled on CA)
- Authority Information Access (OCSP + CA Issuers URLs)

Fingerprints, serials, key identifiers and URLs sit in chips that copy them whole, and signatures are named by their hash (*SHA-256*).

**Files Available** (through **Export**):
- Certificate (PEM/DER)
- Private Key (PEM) ⚠️ Sensitive
- Certificate Chain
- PKCS#12 bundle

### Comparing Certificates

Tick two to four certificates in the list, then **Compare** in the selection bar: a wide window opens (a dialog on a phone), one column per certificate (subject, issuer, validity, key algorithm and size, alternative names, key usages, fingerprints, serial and every other extension). Identical lines merge into one cell, differing ones are marked, and *Show only the differences* hides the rest.

![Comparison of certificates](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/compare.png)

### Comment (since 3.0)

A writer of certificates adds, edits or removes a plain-text comment of up to 4,000 characters, line breaks kept, with *Add comment* or *Edit comment* in the certificate's **Overview** (`comment` on `PATCH /api/v2/certificates/{id}`, audited by its length only). The list search and the global search find it, the **Columns** dialog adds a Comment column, and the CSV and JSON exports of the list carry it. A comment of blanks only is removed; webhook events carry it with their certificate.

---

## Values strict X.509 readers refuse (3.11)

Go and newer releases of the Python cryptography library refuse to read a certificate carrying some values that older UCM versions wrote. Since 3.11 UCM no longer issues them:

- A subject e-mail address or domainComponent that is not ASCII (IA5String), and a serialNumber off the PrintableString alphabet, are refused on every issuance path, a request already waiting for approval included: a `400` from the API (`POST /api/v2/certificates`, CSR generation), the protocol's own error from ACME (`badCSR`), EST (`400`), SCEP (`badRequest`) and WSTEP (SOAP fault). A protocol renewal of the same subject keeps a serialNumber stored as a readable UTF8String
- Sign CSR, ACME, EST, SCEP and WSTEP also refuse a CSR with an empty subjectAltName, a non-ASCII e-mail address, URI or DNS name in it, an extension that cannot be read or is requested twice, or an x400Address or ediPartyName name, with a readable reason
- Internationalized e-mail addresses (RFC 9598) are not supported: write the domain in its A-label form (`xn--`)

**Certificates already stored with such values.** UCM 3.11 still reads, serves and revokes them, but renew or reissue them before a future release of the cryptography library stops reading them. With `read:settings`, the **Automation health** card of the [Overview](Dashboard) counts them under **Strict X.509 readers** (*N* **stored certificates to renew or reissue**); `GET /api/v2/dashboard/health` lists them with their defects in its `strict_readers` witness, and the service logs their count and refids once at start. The count covers every stored row, revoked, expired and archived ones included: after a reissue the old certificate stays counted until it is deleted.

- A certificate whose only defect is an empty subjectAltName renews without that extension
- One with a non-ASCII value in its subject or subjectAltName cannot be renewed in place (`400` with the reason; auto-renewal reports the failure): issue a new certificate with an ASCII value
- A CA listed there is affected itself, since every certificate it issues names it as issuer: its CSR renewal, serial reissue and cross-signing are refused with the reason, as are its SCEP RA and EST key generator certificates. Plan a new CA and move its certificates to it
- The renewal of an OCSP responder certificate whose subject carries such a value is refused the same way

---

## Conformance Linting (v2.170+)

The **Lint** action in the ⋯ menu of a certificate runs it through standards linters and shows structured findings. The Lint action is **informative only**. A CA in CA/Browser Forum mode, however, lints every certificate with pkilint before signing and refuses one that fails.

**Profiles:**
- **RFC 5280**: the IETF X.509 profile; always relevant, even for a private/internal PKI.
- **CA/Browser Forum**: Baseline Requirements for public TLS server certificates. These rules target publicly-trusted certificates, so expect some non-applicable findings on an internal PKI (e.g. validity period, mandatory SAN/AIA/policy extensions).
- **ETSI** (`etsi`): ETSI EN 319 412 profiles for qualified and non-qualified certificates, useful to check a certificate carrying [qcStatements](Certificate-Templates#qcstatements-etsi-en-319-412-5). The certificate type is detected from the certificate itself.

**Findings** are graded by severity: `fatal`, `error`, `warning`, `notice`, `info`. A clean certificate shows *No issues found*.

**Engine:** linting is powered by [pkilint](https://github.com/digicert/pkilint) (a pure-Python linter) and, when its binary is present on the server, [zlint](https://github.com/zmap/zlint) as a second opinion. pkilint is installed with UCM; if it is missing, Lint reports the linter as unavailable and a CA in CA/Browser Forum mode signs nothing.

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
  - Click **Export**, choose **PEM** and tick **Include private key**; through the API it is a POST with a JSON body (`"include_key": true`, and a `password` to encrypt the key), a GET asking for a key answers `400`
  - ⚠️ Keep private key secure!

- **Full Chain**:
  - Certificate + Intermediate CA(s); since v2.230 the self-signed Root CA is added only when **Include Root CA** is ticked (PEM, PKCS#7, PKCS#12 and JKS alike)
  - Click **Export**, choose **PEM** and keep **Include the certification chain** ticked

#### 2. DER Format
- Binary format
- Use for: Windows Certificate Store, some Java applications
- Click **Export**, choose **DER**

#### 3. PKCS#12 (.p12/.pfx)
- Password-protected bundle
- Contains: Certificate + Private Key + Chain
- Use for: Windows, browsers, email clients
- Steps:
  1. Click **Export**, choose **PKCS#12**
  2. Enter password (8 to 256 characters; exporting a private key requires `read:private_keys`, held by administrators by default); tick **Compatibility mode** for older importers (see [Certificate Export](Certificate-Export))
  3. Download `.p12` file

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

Renewing a certificate (the **Renew** button of its inspector, `POST /api/v2/certificates/<id>/renew`, bulk renew, the **Renew** action of the Overview's To handle card, or the auto-renewal scheduler) updates the **existing certificate record in place**:

- the certificate's `id` and `refid` **never change**: API consumers and integrations keep their stored references across renewals
- `created_at` keeps the original issuance date; `renewed_at` and `renewed_times` track the renewal history
- a new serial number and validity window are issued; the **superseded serial stays published on the CRL** (reason `superseded`) and answers `revoked` over OCSP until the old certificate's original expiry, so relying parties that cached the old certificate see it invalidated
- certificates whose private key UCM holds are **re-keyed** on a manual or bulk renewal, with the same key family and curve; the auto-renewal scheduler keeps the key (a DSA certificate cannot be renewed, v2.240). Since v2.228 a certificate whose private key the server does not hold (SCEP, EST, WSTEP and ACME enrolments, imports without a key) is **not renewed in place**: manual and bulk renewal refuse it with the reason, since the device renews through its own protocol
- extensions are rebuilt from the CA's current configuration and the issuance rules (CRL Distribution Points, AIA, policies, Key Usage constrained to the key type, Certificate Transparency), not copied from the old certificate (since v2.228)
- certificates bound to [deploy targets](Deploy-Hooks) are **automatically redeployed** after the renewal (files pushed again, reload command run)
- a **revoked** certificate cannot be renewed (HTTP 409): issue a new certificate instead
- a renewal overtaken by another renewal of the same certificate is refused as renewed by another request; a certificate whose stored copy cannot be decoded answers `409` and nothing is written
- the **Renew** button opens the issue form in renewal mode: template, authority, names, key algorithm and the Advanced values are shown read-only, only the validity changes (seconds, minutes, hours, days or years, days by default), then the Review step. Left at its original duration, the renewal keeps it whatever its length, and a certificate without expiry renews without expiry; a typed one lasts at least 60 seconds and ends before 9999-12-31T23:59:59Z (3650 days at most before 3.9). The API takes `validity_days` (at least 1) or `validity_seconds` (at least 60), within the same end. Issuance policies and the CA's expiry still cap it, and a shortened duration is reported. Bulk renewal keeps each certificate's duration, and a certificate issued by a Microsoft CA only asks for a confirmation: that CA sets the duration
- when an EST, SCEP or WSTEP renewal issues a new row (no key in UCM), a deploy binding that pushes the key or the HTTPS binding stays on the previous certificate and is flagged (`needs_attention`, the bell, the Overview queue, `certificate.binding_left_behind`); it can be reattached once UCM holds the key

### Archived rows (protocol re-enrolments)

When a device re-enrols through SCEP, EST or ACME, the previous record is kept as **archived** for history. Archived rows show an "Archived" badge on the Certificates page and can be listed with the `archived` status filter (`GET /api/v2/certificates?status=archived`) (since v2.228).

### Auto-Renewal
- SCEP clients can auto-renew via SCEP protocol
- EST clients can auto-renew via `/simplereenroll` (requires mTLS)
- UCM includes a built-in auto-renewal scheduler that checks every 12 hours for certificates nearing expiration; it uses the same in-place renewal routine as manual and bulk renewal, without changing the key. In high availability it runs on the leader node only
- **Short-lived certificates (since v2.236)**: renewal never starts before the last third of a certificate's lifetime, whatever the configured window. A 27-day certificate is renewed with 9 days left instead of on every pass
- **Run now** (Settings › Auto-Renewal) also reports the expiring certificates it left alone and why: not yet in the last third of their lifetime, private key not held by the server, or source not selected (since v2.238), or too short
- The 12-hour pass does not renew a certificate whose lifetime is under 36 hours: it renews through its protocol
- **Sources** (Settings › Auto-Renewal): the scheduler renews certificates whose private key the server holds. The default sources are `manual` (issued from the form or a signed request), `scep`, `acme` and `est` (enrolments with a server-generated key); devices holding their own key renew through their protocol (since v2.228)
- A certificate without a stored source, shown as `manual`, renews as a manual one since 3.11 (before, it was never renewed automatically), and the Overview's manual-renewal queue lists it
- **Approved requests** (`approval` in `renewal_sources`, 3.11, [#510](https://github.com/NeySlim/ultimate-ca-manager/issues/510)): a certificate issued by an approved request renews automatically once this source is selected. It is not among the default sources. Its automatic renewal asks for approval only under a policy that governs renewals; an issuance-only policy does not hold it
- Under a policy that governs renewal and requires approval, the scheduler queues the renewal instead of performing it (since 2.243); a certificate revoked since the listing, or holding a key FIPS mode refuses, is recorded as failed instead of queued
- Certificates the ACME client obtained from an external CA renew through their order (see [ACME order renewal](ACME-Support#order-renewal-v2249)). Since v2.251 that renewal also writes into the existing record, which keeps its id and refid, and emits `certificate.renewed`; certificates earlier renewals imported as new rows stay in the inventory until archived or deleted by hand
- A certificate whose renewal is **queued for approval** is left to that decision, as long as it can come before the certificate expires; a certificate an operator renewed during the batch is not renewed a second time, and one deleted during the batch is skipped (since v2.228)
- SCEP: a PKCSReq signed by a valid certificate the endpoint issued is a renewal (3.0); a certificate of a Windows enrollment profile renews over WSTEP only
- See [SCEP Server Guide](SCEP-Server), [EST Protocol](EST-Protocol), [Windows Autoenrollment](Windows-Autoenrollment)

---

## Revoking Certificates

### When to Revoke
- ✅ Private key compromised
- ✅ Certificate no longer needed
- ✅ Information in certificate incorrect
- ✅ Organizational change
- ✅ Security incident

### How to Revoke
1. Open the certificate in the inspector
2. Choose **Revoke the certificate…** in its ⋯ menu
3. Select **Revocation Reason** (RFC 5280 reason code, recorded on the certificate and published on the CRL; the dialog explains the selected code):
   - `Unspecified` (default)
   - `Key Compromise` ⚠️ Most serious: relying parties should distrust every signature made with the key
   - `CA Compromise`
   - `Affiliation Changed`
   - `Superseded`: certificate replaced
   - `Cessation of Operation`
   - `Certificate Hold`: temporary, can be lifted with Remove Hold
   - `Privilege Withdrawn`
   - `AA Compromise`
4. Confirm revocation

The same reason selector appears in detached windows, on the User Certificates page and in bulk revocation (Operations › Bulk Actions, one reason for the whole selection). A certificate on hold can also be revoked for good with another reason, without passing through valid. Over the API, send `reason` with the revoke request; an unknown value is rejected with `400` (since v2.223).

Since 2.243, under a policy that governs revocation and requires approval, the revocation of a non-admin is queued instead (*Revocation submitted for approval*), and performed with the chosen reason once approved. See [Approval Workflows](Approval-Workflows#revocation-since-2243).

### After Revocation
- ✅ Certificate status → "Revoked"
- ✅ CRL automatically regenerated (if CDP enabled)
- ✅ OCSP status updated (if OCSP enabled)
- ✅ An end-entity certificate valid 7 days or less carries noRevAvail by default, unless it signs durably (time stamping, code signing, document signing, e-mail protection, content commitment, qcStatements) or its CA keeps revocation pointers for short-lived certificates: its revocation is never listed on a CRL or delta CRL, and only the OCSP responder answers revoked if asked. A CA created before 3.7 keeps revocation pointers for short-lived certificates, and a CA in CA/Browser Forum mode never sets noRevAvail
- ✅ Certificate cannot be un-revoked (except "Certificate Hold", and a local revocation UCM never published, see below)
- ✅ A certificate obtained from an ACME CA (Let's Encrypt, for instance) is also revoked at that CA (RFC 8555 §7.6), retried until it confirms; the answer says when the revocation stayed local (`acme_local_only`)
- ✅ With **Key Compromise**, the key is recorded as compromised for good and the ACME client never certifies it again (since v2.251, see [Compromised keys](#compromised-keys-since-v2251))

### Remove Hold (Unhold)

If a certificate was revoked with the **Certificate Hold** reason, it can be restored to valid status:

1. Open the revoked certificate in the inspector
2. Choose **Remove Hold** in its ⋯ menu

**What happens when you remove a hold:**
- ✅ Certificate status returns to **Valid**
- ✅ CRL is regenerated for the issuing CA (certificate removed from revocation list)
- ✅ OCSP cache is invalidated (next OCSP query returns "good")
- ✅ Audit log entry created (`certificate_unheld`) and `certificate.unheld` emitted (webhooks, WebSocket)
- ✅ The other member of a related pair is unheld too, unless `unhold_related` is `false`

> 💡 **Certificate Hold** is useful for temporary suspensions: lost device, pending investigation, or administrative review. Unlike other revocation reasons, holds are reversible.

### Lift a Local Revocation (since 3.0)

A revocation made under a CA held without its key was never published: UCM signs no CRL or OCSP answer for such a CA. An administrator lifts it with **Lift revocation** in the certificate's ⋯ menu (`POST /api/v2/certificates/{id}/lift-local-revocation`, `admin:system`, audited `certificate_local_revocation_lifted`): the certificate is valid again in UCM, its revocation record is deleted, and a new import or the hourly repair no longer revokes it again. A key revoked as compromised stays refused. A revocation that was published (a key held then or since, an offline CA, a delegated responder, a CRL UCM signed, an external CRL that lists it, a Microsoft or ACME CA told of it) or that has no record is refused with `409`; a hold still lifts through Remove Hold (#450).

### Deleting Certificates (since v2.214)

A **valid, non-revoked** certificate can no longer be deleted: deletion used to remove the record while the certificate stayed trusted until expiry, with no CRL/OCSP trace. **Revoke it first** so relying parties see the change; a delete attempt on a valid certificate returns HTTP 409 (bulk delete reports the item as failed). Since v2.231 the delete dialog explains this before anything is deleted and offers **Revoke, then delete** in one step. Deleting a user (mTLS) certificate revokes it on the way out (since v2.230). Expired or revoked certificates, and CSR-only records, delete normally. Revocations are persisted independently of the certificate record (`revoked_serials`), so a revoked-then-deleted serial keeps appearing on the CRL and answering `revoked` over OCSP until its original expiry. The same guard applies to SSH certificates (since v2.213).

Since 3.0, a valid certificate of a CA held without its key, or linked to no CA, is deleted without revocation, since UCM signs no CRL or OCSP answer for it; under a CA whose key UCM holds, offline, with a delegated OCSP responder or an external CRL, and for a certificate from a Microsoft or ACME CA, it still asks to revoke first (#450).

Since v2.251, deleting a revoked certificate that the ACME client obtained turns off the automatic renewal of its order, with a message saying so, instead of letting the next pass issue a new one.

### Compromised keys (since v2.251)

Revoking a certificate with **Key Compromise** records the SHA-256 of its public key (SubjectPublicKeyInfo) in the `compromised_keys` table, whatever CA issued it: a CA held here, a CA of the ACME client such as Let's Encrypt, a Microsoft CA (revocations its CRL sync finds) or an external one. The record keeps the certificate's refid and subject for reference, but no link to the certificate row or the CA, so deleting either never forgets the key. The ACME client refuses such a key for good: a CSR holding it is refused at the request (409), before a renewal opens any order, and at finalization, and a **Reuse key** renewal generates a new key instead.

- **Upgrade**: migration 129 fills the table from the certificates revoked as compromised and from the revocation records that know such a key's digest (migration 128 adds that digest to the records). Records written before migration 128 carry no digest: they learn it when their certificate is deleted, and until then the certificate row itself answers
- **Restore**: a replacing restore adds the archived keys and never removes one known here

### Display name (since v2.211)

Certificates have a mutable **display name** (description) independent from the CN: **Rename** in the certificate's ⋯ menu. It defaults to the CN, or to the first SAN DNS name for CN-less certificates (CA/B Forum profiles, Let's Encrypt `tlsserver`/`shortlived`). Since v2.233 the list, its CSV export and the certificate pickers show the Common Name first with the description alongside, and the picker counts the SANs of a certificate that has several.

The list also has a sortable **Created** column (the date the entry was added to UCM); the **Columns** dialog chooses the columns shown, and the list sorts from its headers. Its search, sort, page and filters are read from the address (`q`, `sort`, `order`, `page`, `ca`, `source`, `template`), and saved filters sit behind the **Filters** button. Since 3.12 ([#499](https://github.com/NeySlim/ultimate-ca-manager/issues/499)), once a CA carries a [tag](CA-Management#ca-tags-312), **Filter by CA tag** keeps the certificates whose issuing CA has it, its own or a parent's, or **No tag**. Whatever is created from the interface (issued, signed or approved certificate, CA, CSR, trust store entry, SSH CA or certificate, single Smart Import object) opens straight away.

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

> ⚠️ **Enforced minimum (since v2.204)**: RSA < 2048 bits, EC curves other than NIST P-256/P-384/P-521 and Brainpool P256r1/P384r1/P512r1 (Brainpool is refused in FIPS mode), RSA keys above UCM's maximum size, and key types UCM cannot assess are **refused with an explicit error on every issuance path**: UI/API, Sign-CSR, ACME, EST, SCEP and renewals. This is a hard floor with no opt-out (not a recommendation): a weak-key CSR must be re-keyed on the requesting system. Ed25519/Ed448, Brainpool P256r1/P384r1/P512r1 and ML-DSA are accepted.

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

---

## Related Pages

- [CA Management](CA-Management)
- [Certificate Export](Certificate-Export)
- [SCEP Server](SCEP-Server)
- [API Reference - Certificate Endpoints](API-Reference#certificate-endpoints)

---

## Approval Workflows

Policies can require approval before certificate issuance and, since 2.243, before renewals and revocations (see [Approval Workflows](Approval-Workflows#operations-since-2243)). Since 3.0 a policy that requires approval also holds ACME, EST, SCEP and WSTEP requests, even on an auto-approving SCEP profile, except an ACME renewal near expiry when the policy has **Don't require approval for ACME renewals** ([3.12](Approval-Workflows#acme-renewals-without-approval-312)); each client is told so in its protocol's terms (ACME `processing`, EST 202 with Retry-After, SCEP PENDING, WSTEP pending). When a certificate request matches an active policy, the request is held in a pending state until the required number of approvals is met.

### How It Works

1. **Policy evaluation**: when a certificate is requested, `PolicyEvaluationService.check_approval_required()` evaluates all active policies ordered by priority (lower number = higher priority).
2. **Pattern matching**: policies match the CN and SAN DNS names by DNS label suffix (no prefix matching). A wildcard policy (`*.` pattern) specifically triggers for certificates with wildcard names (e.g., `*.example.com`).
3. **Approval request created**: if a policy matches, an `ApprovalRequest` is created with status `pending`. The full certificate request data is stored for later issuance.
4. **Review**: users with `write:approvals` permission approve or reject pending requests on the **Approvals** page. A rejection reason of at least five characters is required. Approve is not offered on one's own request, nor after one's vote or outside the policy's approver group.
5. **Auto-issuance**: when the required number of approvals is met, the certificate is automatically generated and signed using the stored request parameters.

### Policy Matching Rules

| Pattern Type | Example Pattern | Matches |
|-------------|----------------|---------|
| Domain match | `example.com` | `example.com`, `www.example.com` (the name and every name under it) |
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
| `expired` | Request expired without sufficient approvals (7-day window); it can no longer be decided |
| `cancelled` | Since 2.243: the requester performed the action directly, or approved a duplicate of the request |

### API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v2/approvals` | GET | List approval requests (filterable by status) |
| `/api/v2/approvals/<id>` | GET | Get approval request details |
| `/api/v2/approvals/<id>/approve` | POST | Approve a pending request |
| `/api/v2/approvals/<id>/reject` | POST | Reject a pending request (comment required) |
| `/api/v2/approvals/stats` | GET | Approval statistics (pending, approved, rejected, expired, cancelled and total) |

> 💡 A single rejection from any reviewer immediately denies the request, regardless of how many approvals have been collected.

---

**Last Updated**: 2026-12-19
