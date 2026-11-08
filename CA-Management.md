# CA Management Guide
Complete guide to managing Certificate Authorities in UCM.

---

### CA Operations Summary

UCM supports the following CA operations:
- **Create** Root CA or Intermediate CA
- **Import** existing CA certificates and keys
- **Export** CA certificates in PEM, DER, PKCS#12 formats
- **Delete** CAs (once no certificate it issued remains, revoked ones included)
- **View hierarchy** — visual CA chain tree
- **Sign CSRs** — sign external Certificate Signing Requests

---

## Creating a New CA

### Step 1: Navigate to CA Management

1. Login to UCM web interface
2. Click **"CAs"** in the sidebar
3. Click **"+ Create CA"** button

### Step 2: Configure CA Details

#### Distinguished Name (DN)
- **Common Name (CN)** - Required, CA identifier (e.g., "Root CA", "Intermediate CA")
- **Organization (O)** - Your organization name
- **Organizational Unit (OU)** - Department or division
- **Country (C)** - 2-letter country code (e.g., "US", "FR", "DE")
- **State/Province (ST)** - State or province name
- **Locality (L)** - City name

#### Cryptographic Settings
- **Key Type**:
  - `RSA 2048` - Standard, widely compatible
  - `RSA 3072`
  - `RSA 4096` - Higher security, slower
  - `ECDSA P-256` - Modern, efficient (recommended)
  - `ECDSA P-384` - Higher security
  - `ECDSA P-521` - Maximum security
  - `Brainpool P256r1`, `P384r1`, `P512r1` - outside FIPS mode, limited client support (see [Brainpool curves](#brainpool-curves))
  - `Ed25519`, `Ed448` (since v2.251) - software keys only, refused in FIPS mode; see [EdDSA CAs](#eddsa-cas-since-v2251) before choosing one
  
- **Hash Algorithm**:
  - `Auto` - Matches the key size
  - `SHA-256` - Standard (recommended)
  - `SHA-384` - Higher security
  - `SHA-512` - Maximum security

Since v2.240 the form offers only the key types and hashes the active [issuance policies](Approval-Workflows) allow, and the API refuses the others. Over the API, `keyAlgo` accepts `RSA`, `EC`/`ECDSA` and, since v2.251, `EdDSA` (`keySize` `Ed25519` or `Ed448`, Ed25519 by default) in any case, or a full label such as `Ed25519`; an unsupported algorithm is refused instead of silently producing an RSA-2048 key, and the CA detail view shows the real key algorithm and size.

#### Validity Period
- **Validity** - 1, 2, 3, 5, 10, 15 or 20 years, or **Custom (days)** for any duration up to 50 years (short presets and days since v2.236). An intermediate CA never outlives its parent. API: `validityYears` (1-50) or `validityDays` (1-18250), which wins when both are sent
- Recommendation:
  - Root CA: 10-20 years (3650-7300 days)
  - Intermediate CA: 5-10 years (1825-3650 days)

#### CA Type
- **Root CA** - Self-signed, top of the trust chain
- **Intermediate CA** - Signed by another CA (select parent CA)
- **Signed by external CA (CSR)** (since v2.214) - UCM generates the key pair and a CA-type CSR; an external CA (typically an offline root) signs it. See [Externally-signed CAs](#externally-signed-cas-csr-mode) below.

#### Key Storage
- **Local** (default) - Private key generated and stored in the UCM database, encrypted under the master key that UCM creates at its first start (unless `UCM_AUTO_MASTER_KEY=false`, or in a container whose `/etc/ucm` is not a named volume or a host directory)
- **HSM** - Private key generated and stored in an HSM provider (OpenBao/Vault, AWS CloudHSM, Azure Key Vault, GCP KMS, PKCS#11). See [HSM-backed CAs](#hsm-backed-cas) below.

#### Named protocol URLs (Advanced, since v2.195)
- **Use CA name in protocol URLs** (opt-in) - the CA gets an immutable unique slug derived from its name, used instead of the random refid in CDP/AIA URL paths (`/cdp/my-issuing-ca.crl`). Easier to configure manually in relying products; both slug and refid forms always resolve. The slug cannot be changed after creation and reveals the CA name in URLs. API: `namedUrls: true` on `POST /api/v2/cas`.

#### Advanced Constraints
- **Path length** and the **serverAuth** Extended Key Usage box, which starts unticked since v2.232 (a CA restricted to serverAuth makes every client certificate beneath it invalid)
- **Name constraints** (since v2.220): permitted and excluded subtrees of type DNS, IP range or email, emitted as a critical NameConstraints extension. API: `nameConstraintsPermitted` / `nameConstraintsExcluded` as lists of `{type, value}`. A malformed entry (unknown type, IP network with host bits set, URL or wildcard as DNS value, invalid mailbox...) is refused with 400. Email constraints follow RFC 5280 (`example.com` that host only, `.example.com` its subdomains, `user@example.com` that mailbox) and also apply to the subject `emailAddress`. Constraints cannot be changed after creation, and are refused for an externally signed CA, where the signing CA applies them

Since v2.228 name constraints are checked against every Common Name of a subject, URI names (by host), directory names and UPN names (by domain), on every issuance path.

Since v2.252 the dotted CN of an S/MIME certificate (`john.doe`) is checked as a DNS name only when the certificate also carries serverAuth, anyExtendedKeyUsage or no EKU. This applies on the issue form, Sign CSR, WSTEP, SCEP (on the EKUs it issues) and approvals. A client certificate's dotted CN is still checked.

### Step 3: Create CA

1. Review all settings
2. Click **"Create CA"**
3. CA is generated — the private key is stored in the UCM database, encrypted under the master key when one is loaded (or in the HSM if HSM storage was selected)

---

## HSM-backed CAs

UCM can keep a CA's private key inside an HSM provider so it never touches the UCM filesystem. The HSM signs every certificate, CRL and OCSP response on demand.

### When to use
- Compliance requires keys to be generated and used inside FIPS 140-2 / 140-3 hardware
- You want isolation between the PKI signing material and the UCM application server
- You already operate OpenBao / HashiCorp Vault Transit, AWS CloudHSM, Azure Key Vault or GCP KMS

### Prerequisites
1. Configure at least one HSM provider on the **HSM** page and confirm the connection test succeeds. See [HSM Support](HSM-Support).
2. The provider must be active (`is_active=true`) and reachable.

### Create an HSM-backed CA
1. Open **CAs → Create CA**
2. Fill in the DN, validity, type as usual
3. Under **Key Storage**, select **HSM**
4. Pick the **HSM Provider** from the dropdown
5. Choose the key source:
   - **Generate new key**: UCM creates a fresh key in the HSM. Provide a label (e.g. `ucm-root-2026`) and pick the algorithm (RSA 2048/3072/4096 or EC P-256/P-384/P-521). Since v2.249 a label OpenBao or Azure Key Vault already holds is refused with 409 instead of being adopted, and a key generated for a CA whose creation then fails is removed again where the provider allows it.
   - **Use existing key** — pick an unused signing key already present in the HSM.
6. Submit. The CA certificate is built locally, signed by the HSM, and stored. The private key never leaves the HSM.

The CA detail panel will show an **HSM-backed** badge along with the provider and key label.

### Sub-CAs
A sub-CA can itself be HSM-backed (independent key) or local. The parent CA's signing key is loaded from wherever it lives — local sub-CAs can be signed by HSM-backed roots and vice versa.

### Limitations
- **No key export.** Exports requesting the private key (PKCS#12, JKS, raw key, `?include_key=true`) return HTTP 409. The certificate-only exports (PEM, DER, PKCS#7) work normally.
- **No in-place migration.** Existing local CAs cannot currently be moved to an HSM (the key would have to be re-imported, which defeats the isolation guarantee). Create a new HSM-backed CA and rotate downstream certs to it.
- **Provider must stay reachable.** Issuance, CRL generation and OCSP responses fail if the HSM is unreachable. Plan HA / failover at the HSM level.
- **AWS / Azure / GCP** providers use the same code path as OpenBao but only OpenBao is exercised by UCM's automated tests. Validate end-to-end before going to production.

---

## Externally-signed CAs (CSR mode)

Since v2.214, UCM supports the canonical **offline-root / online-issuing-CA** pattern: the issuing CA's key pair lives in UCM (local or HSM), but its certificate is signed by an external CA — typically an offline root kept off the network. The private key never leaves UCM.

### Create the pending CA
1. Open **CAs → Create CA** and select the type **Signed by external CA (CSR)**
2. Fill in the DN, key algorithm/size (or HSM storage) and optionally a path length constraint — validity is decided by the external signer, so there is no validity field
3. Submit. UCM generates the key pair and a CA-type CSR (`basicConstraints CA:TRUE` and `keyCertSign`/`cRLSign`, both critical) and downloads the CSR automatically

The CA appears with an **Awaiting certificate** badge. Until its certificate is installed it is excluded from every signing, CRL, OCSP and protocol path, cannot be selected as a parent CA, cannot be exported and cannot be taken offline. The CSR remains downloadable from the CA's detail view.

### Install the signed certificate
1. Take the CSR to your external CA and sign it there (e.g. with the offline root's own tooling)
2. Optionally import the external root into UCM first (**certificate only**, no key) so the chain resolves
3. In the CA's detail view, click **Upload certificate** and paste or upload the signed certificate (PEM or DER)

UCM validates before activating:
- the certificate's **public key must match the stored private key** (works for HSM-backed keys too)
- CA constraints are enforced: `basicConstraints CA:TRUE` required, a KeyUsage without `keyCertSign` is rejected
- an expired certificate is refused; the effective path length is taken from the signed certificate
- the chain is linked automatically when the issuer is known to UCM (AKI→SKI match with issuer-DN fallback, signature verified); an unknown issuer is a warning, not an error — import the root later and run **Chain Repair**

The subject of the signed certificate is authoritative: if the external CA rewrote the DN, UCM adopts it (with a warning).

### Renewal (same key)
Use **Renew via CSR** on the active CA: UCM re-issues a CSR **from the same key** (the SKI stays stable, so issued certificates keep chaining correctly), you have it signed externally again, then upload the new certificate through the same **Upload certificate** action. Validity extends in place.

> Revocation of the CA's previous certificate is the external root's responsibility — the superseded serial belongs on the *parent's* CRL, not UCM's. To help with that, UCM shows the superseded certificate's serial and expiry right after the renewal upload (and records it in the audit log): revoke that serial at the external root if the old certificate should no longer be trusted. Since v2.215, if the external root is imported into UCM (certificate only), the root CRL generated next to the offline key can be [uploaded and served from UCM's CDP](CRL-CDP#externally-signed-crls-for-offline--key-less-cas-since-v2215) — relying parties get that revocation without the root key ever going online.

### API
```
POST /api/v2/cas                      { "type": "external", ... }   # create pending CA
GET  /api/v2/cas/<id>/csr                                           # download the CSR (PEM)
POST /api/v2/cas/<id>/certificate     file= | pem_content=          # install the signed certificate
POST /api/v2/cas/<id>/renew-csr       { "digest": "sha256"? }       # re-issue a CSR from the same key
POST /api/v2/cas/<id>/crl             file= | pem_content=          # upload an externally-signed CRL (key-less/offline CAs, v2.215)
```

---

## Viewing CA Details

### Access CA Details
1. Go to **CAs** page
2. Click on any CA row or **"View"** button

### Information Available
- **Basic Information**:
  - Common Name, Organization, Country, etc.
  - Status (Active/Expired/Offline)
  - Validity dates (Not Before / Not After)
  
- **Technical Specifications**:
  - Key Type (RSA 2048, ECDSA P-256, etc.)
  - Hash Algorithm (SHA-256, SHA-384, etc.)
  - Serial Number
  - Subject Key Identifier
  
- **Statistics**:
  - Issued Certificates count
  - Revoked Certificates count
  - Active Certificates count
  
- **Revocation list (CRL)**:
  - CRL number and revoked entries
  - Last update and next update
  - A warning when the served CRL is past its next update
  - **Upload CRL** (for a CA whose key is not in UCM)

- **Other extensions** (since v2.251): extensions UCM has no section for, with their OID, critical flag and raw value

### Hiding a CA from issuance (since v2.248)

**Hide from issuance**, in the Technical Details of a CA, keeps it out of the CA lists of **Issue Certificate**, **Sign CSR**, the bulk signing of CSRs on the Operations page, the user mTLS certificates (**My Account** and **Users & Groups**), and the TSA signing certificate generated on the TSA page. It suits a root that should only sign intermediates.

- A link under those lists, **Show N hidden CAs**, lists it again when needed, and a CA already chosen stays listed.
- Nothing else changes: the server still lets the CA sign, and the protocol settings (ACME, EST, SCEP, XCEP/WSTEP), the parent of a new CA and cross-signing still list it.
- **List for issuance** reverses it. Both need `write:cas` and are audited.
- API: `PATCH /api/v2/cas/<id>` with `{"issuanceHidden": true}`; the CA reads back `issuance_hidden`.

---

## CRL Distribution Points (CDP)

### Enable CDP for a CA

1. Open **Protocols → CRL & OCSP**
2. Turn on **Auto-Regen** for the CA (requires `write:crl` and a CA whose private key is in UCM)
3. If the CA has no CDP URL yet, UCM builds one from the FQDN or the **Protocol Base URL** (Settings → General), for example `http://your-server:8080/cdp/{ca_refid}.crl`
4. Select the CA to review the URLs under **CDP (CRL Distribution Point)**, or **Add URL** for another location

The URLs are embedded in certificates issued afterwards. See [CRL & CDP](CRL-CDP).

### CDP Features
- **Public Access** - CRL accessible without authentication
- **Available URLs**:
  - `/cdp/{ca_refid}.crl` - Full CRL (DER)
  - `/cdp/{ca_refid}-delta.crl` - Delta CRL (DER)
  
- **Auto-Generation** - CRL regenerates automatically when certificates are revoked
- **RFC 5280 profile** - CRLs follow the RFC 5280 CRL profile

### View CRL Information
- CA Details shows the **Revocation list (CRL)** section: CRL number, revoked entries, last and next update
- **Protocols → CRL & OCSP** lists every CA with its CRL state and offers **Regenerate CRL**

---

## Exporting a CA

### Export CA Certificate

1. Go to CA Details page
2. Click **"Export"** button
3. Choose format:
   - **PEM** - Text format, Base64 encoded
   - **DER** - Binary format
   - **PKCS#12** - Password-protected bundle (certificate + private key). Since 2.243, exporting a CA private key requires `read:private_keys` on top of `write:cas`: administrators hold it, and a custom role can grant it. Before 2.243 `write:cas` alone was enough, Operator included. Each key export is recorded in the audit log (`private_key_exported`)

### Export Use Cases
- **PEM**: Import into browsers, operating systems, applications
- **DER**: Some Windows applications
- **PKCS#12**: Backup with private key (⚠️ Keep secure!)

---

## Cross-signed CA certificates (since v2.247)

A cross-certificate carries a CA's subject and public key under **another issuer**. It lets clients that trust another root build a path to the CA: during a root rollover, the new root is cross-signed by the old one so that devices that only know the old root keep validating; a private hierarchy can be cross-signed by a partner's root the same way.

UCM stores cross-certificates **beside** the CA's own certificate, which is never replaced. Earlier versions overwrote the CA's certificate when one was imported (a self-signed root became an intermediate), and the hourly chain repair could delete the root ([#400](https://github.com/NeySlim/ultimate-ca-manager/issues/400)).

### In the CA details

The **Cross certificates** section lists the CA's cross-certificates with their issuer, validity and state (Revoked, Expired, Not yet valid), and a **Cross-signed** badge marks the CA in the list. From there:

- **Attach**: paste or pick a certificate with this CA's subject and key, issued by another CA. UCM checks the subject, the key, that it is a CA certificate and, when the issuer is held, its signature. NameConstraints or PolicyConstraints the certificate carries are reported as warnings.
- **Cross-sign**: sign this CA's key with another CA held in UCM (offline guard, signing policies, issuing window and RSA-PSS settings of the signing CA apply). The result keeps the subject's key identifier and constraints, takes the signing CA's AIA, CDP and OCSP URLs, a path length no longer than the subject's and an expiry no later than the signing CA's. Validity is capped at 3650 days.
- **Serve** / **Stop serving**: at most one cross-certificate per CA is *served*, that is placed in the default chain. A new one is not served until you choose to.
- **Export** (PEM or DER) and **Detach**.

A revoked, expired or not yet valid cross-certificate stays in the list and can be exported, but it is never served, offered to ACME clients, published in AIA or pushed by a deployment.

Revoking a cross-certificate is done at its issuer through the API (`POST /api/v2/cas/{ca_id}/cross-certificates/{xid}/revoke`): its serial is published on the issuer's CRL and OCSP, approval policies of the issuer apply, and the CA it certifies is **not** revoked. Its expiry raises the usual expiry alerts.

### Which chain is presented

Every chain UCM builds (exports, deployments, HTTPS, PKCS#12, ACME, EST, WSTEP, TSA) goes through one chain builder:

- **Default (`auto`)**: the served cross-certificate closest to the leaf replaces the self-signed root at that point of the chain; without a served one, the primary chain.
- **Self-signed root (`primary`)**: the chain up to the CA's own root.
- **One cross-certificate (`cross:<id>`)**: that one, even if it is not served.

A chain takes at most one cross-certificate. The **Chain to present** selector picks a variant when exporting a CA or a certificate, and on a deployment target (see [Deploy Hooks](Deploy-Hooks)). See [Certificate Export](Certificate-Export) and [ACME Support](ACME-Support) for the protocol side, and [AIA CA Issuers](AIA-CA-Issuers) for the published files.

| Protocol | Behaviour |
|---|---|
| ACME | Default chain, other servable chains offered as RFC 8555 alternates |
| EST `/cacerts` | Adds the served cross-certificates to the CA certificates |
| SCEP `GetCACert` | Unchanged |
| AIA | `.cer` and `.pem` follow the served cross-certificate; `.p7c` and one URL per cross-certificate |
| OCSP and CRL | A cross-certificate's status is answered by its issuer |
| mTLS trust at startup | Unchanged |

### Importing a cross-certificate

A certificate that carries the subject and key of a CA already in UCM, under another issuer, is recognised as a cross-certificate:

- on a **self-signed root**, it is attached as a cross-certificate and the root stays a root;
- on an **intermediate**, the import (and installing it after **Renew via CSR**) answers 409 and offers **Attach as cross certificate** or **Replace**. Replace installs it in place of the current certificate.

A **root rollover** is not a cross-certificate: an intermediate re-signed under the same issuer name and a new key replaces its certificate as a renewal does, unless UCM holds CAs of that name and none of them signed it (a homonym from another hierarchy, refused with the same 409). A real revocation in the CA's chain lets the new certificate replace the old one.

**Smart Import** attaches a cross-certificate found next to a held root and lists it in the result (`cross_certificate_attached`); one it cannot attach is left out and reported as skipped. The self-signed root is kept whatever the file order. API details: [Import/Export](Import-Export).

### What still chains to a CA

Before stopping to serve a cross-certificate, or retiring the old root of a rollover, the **Still chaining to this CA** section of the CA details lists what still depends on it in UCM:

- certificates issued by the CA or a CA below it (unrevoked, unexpired, not archived);
- certificates whose default chain goes through a servable cross-certificate issued by the CA or its subtree;
- deploy bindings that push such a chain, and CRL deploy bindings on the CA or below it (needs `read:deploy` to see them);
- active CAs below it;
- the cross-certificates it issued, served or not, which can still be served, pinned or offered to ACME clients.

The section only sees what UCM issues and delivers: a client that cached a chain or got it elsewhere is not counted, and settings that name the CA (ACME, SCEP or EST issuing CA, policies) are not checked there. API: `GET /api/v2/cas/{id}/chain-usage`, see [API Reference](API-Reference#cross-certificates-since-v2247).

### Repairing records damaged before v2.247

The **Chain Repair** bar lists records that earlier versions damaged, and changes nothing until you click:

- **Convert to cross-certificate**: a record holding the cross-certificate of a held self-signed root becomes a cross-certificate of that root; its child CAs, issued certificates and settings move to the root, and the duplicate record is deleted.
- **Restore as primary**: when no self-signed record remains, give the root's self-signed certificate back; the replaced certificate is kept as a cross-certificate.

A self-signed root that was overwritten or deleted only comes back from a backup or through **Restore as primary** with its certificate.

---

## Retiring a CA

The **Still chaining to this CA** section of the CA details shows what still depends on it (see [What still chains to a CA](#what-still-chains-to-a-ca)).

### Revoke it (intermediate CAs, since v2.226)
An intermediate CA whose key is compromised or that is decommissioned is revoked from its parent, like a certificate:

1. Go to the CA Details page of the intermediate CA
2. Click **"Revoke CA"**, choose the RFC 5280 reason (key compromise, CA compromise, cessation of operation, ...) and confirm

What happens next:
- The CA's serial is published on the **parent CA's CRL** (regenerated immediately) and the parent's **OCSP responder** answers `revoked` with the reason
- The revoked CA **can no longer sign** anything (certificates, CSRs, renewals, sub-CAs, ACME/EST/SCEP/WSTEP enrollment, TSA), and neither can the CAs below it
- Certificates it issued are no longer trusted by clients that validate the chain; its own CRL and OCSP keep being served until the CA is deleted
- Deleting the revoked CA keeps its entry on the parent's CRL until the certificate's original expiry
- The audit log records `ca_revoked`; the CA list shows a **Revoked** status and filter

Revocation is permanent, as for certificates. API: `POST /api/v2/cas/<id>/revoke` with `{"reason": "keyCompromise", "invalidity_date": "2026-09-01T00:00:00Z"}` (`invalidity_date` optional, `write:cas`).

Since 2.243, a policy that governs revocation and requires approval, on the parent CA or on the CA itself, queues the revocation of a non-admin instead (*CA revocation submitted for approval*); the approval revokes with the chosen reason. See [Approval Workflows](Approval-Workflows#revocation-since-2243).

The revocation record belongs to the parent CA and outlives the sub-CA's row: a revoked CA that is deleted and imported again (certificate and key) comes back revoked, and the parent's OCSP responder and every signing path trust that record. If the parent cannot regenerate its CRL when you revoke (parent taken offline, key-less parent) or has CDP disabled, the revocation is still recorded and the response says so: the CRL currently served does not list the serial until the parent can sign again, so regenerate it then. A dedicated [TSA signer](TSA-Timestamp-Authority) issued under a revoked CA is refused too.

> ⚠️ A **root CA cannot be revoked** from UCM (self-signed: relying parties remove it from their trust stores). An intermediate **signed by an external root** is revoked at that root; the root's CRL can then be [served from UCM](CRL-CDP#externally-signed-crls-for-offline--key-less-cas-since-v2215).

### Take it Offline
1. Go to CA Details page
2. Click **"Take Offline"**
3. The private key is password-protected (kept in UCM or exported to a file) and all signing operations are blocked until restored. Exporting the key to a file requires `read:private_keys` since 2.243

See [CA Offline Mode](CA-Offline-Mode) for details.

### Delete it
1. Go to CA Details page
2. Click **"Delete"** and confirm

⚠️ **Warning**: Deletion permanently removes the CA and its private key. It is refused while certificates it issued remain, so delete them first (revoke them before if relying parties must learn it).

A CA is refused with 409 while it still has certificates or is still named by a SCEP profile, an ACME domain or an issuance policy (since v2.232); its SCEP enrollment history goes with it, and its files are removed only once the deletion is committed.

---

## CA Management Best Practices

### Root CA Security
1. ✅ Store Root CA offline when possible — see [CA Offline Mode](CA-Offline-Mode)
2. ✅ Use maximum key size (RSA 4096 or ECDSA P-521)
3. ✅ Long validity period (10-20 years)
4. ✅ Only use for signing Intermediate CAs, and [hide it from issuance](#hiding-a-ca-from-issuance-since-v2248)
5. ✅ Backup private key securely (encrypted PKCS#12)

### Intermediate CA Usage
1. ✅ Use for daily certificate issuance
2. ✅ Shorter validity (5-10 years)
3. ✅ Enable CDP for revocation checking
4. ✅ Monitor certificate count and expiration

### Key Type Selection
- **RSA 2048**: Maximum compatibility, good security
- **RSA 4096**: Higher security, slightly slower
- **ECDSA P-256**: Modern standard, fast, smaller certificates Recommended
- **ECDSA P-384**: Enhanced security
- **ECDSA P-521**: Maximum security

#### EdDSA CAs (since v2.251)
A root, intermediate or externally signed CA can hold an Ed25519 or Ed448 key, generated by UCM or imported with or after its certificate (`POST /api/v2/cas/import`, certificate import with its key, `POST /api/v2/cas/<id>/key`). Such a CA signs certificates, full and delta CRLs and its own OCSP answers without a separate digest: a digest sent for it is ignored (with a notice at CA creation), and a delegated RSA or ECDSA responder can answer for it. It cross-signs and is cross-signed like any other CA.

- **Clients.** Web browsers, Windows (CryptoAPI/CNG) and SCEP clients do not verify an EdDSA signature on a certificate, so they reject whatever such a CA issues, whatever the leaf key. Keep it for clients that do, such as OpenSSL, Go or Java 15 and later.
- **Refused.** On an HSM (the key is a software key), in [FIPS mode](FIPS-Mode), under the `bsi` and `eu-acm` [compliance profiles](Compliance-Profiles), as the SCEP or XCEP CA, and as the timestamp signer: it can issue a dedicated [TSA signer](TSA-Timestamp-Authority) but not sign timestamps itself.

#### Brainpool curves
Brainpool P256r1, P384r1 and P512r1 (RFC 5639, labels `EC-BP256`, `EC-BP384`, `EC-BP512`) can be used for CA and certificate keys outside FIPS mode, and on an HSM through PKCS#11 only. Their default digests are SHA-256, SHA-384 and SHA-512. They suit chains and signatures checked by OpenSSL or Windows. For TLS they are a poor choice today: Chrome and Chromium, Firefox, Go, rustls, GnuTLS and Java without Bouncy Castle refuse them, and Windows Schannel does not enable them by default. The `bsi` [compliance profile](Compliance-Profiles) prefers them, but none requires them. A template with a Brainpool key is not offered to Windows autoenrollment (XCEP), since no Windows client was checked enrolling one.

### Hash Algorithm Selection
- **SHA-256**: Standard, recommended for most use cases
- **SHA-384**: Enhanced security
- **SHA-512**: Maximum security (larger signatures)

Since v2.251 the paths where nobody picks a digest (EST, SCEP, WSTEP, Sign CSR, the TSA signer certificate, ACME orders without a configured digest, CRLs) sign with the digest of the template bound to the path, when there is one, raised to the one matching the CA key: SHA-384 under P-384, SHA-512 under P-521. That choice is a preference: when an [issuance policy](Approval-Workflows) forbids it, the closest stronger digest it allows is used, else the strongest allowed; CRLs follow the CA key and are not bound by the policies. A renewal, OCSP responder certificates included, keeps the original's digest while it is at least the CA key's and the policies allow it, else follows the same rule and logs the change. CRLs already issued are unchanged; the next one follows the rule.

---

## Troubleshooting

### CA Creation Fails
- Check disk space in `/opt/ucm/data/`
- Verify all required DN fields (CN is mandatory)
- Check logs: `journalctl -u ucm -n 100`

### CDP URLs Not Working
- Verify **Auto-Regen** is on for the CA in Protocols → CRL & OCSP
- Check the CDP URL in the CA's detail panel there
- CRLs are served over plain HTTP on the protocol port (default 8080) and over HTTPS on 8443: open the port your URL uses
- Test the public endpoint: `curl -o ca.crl http://your-server:8080/cdp/{ca_refid}.crl`

### CRL Shown as Past Its Next Update
- Click **"Regenerate CRL"** in Protocols → CRL & OCSP to force regeneration
- Check last update time
- Verify auto-generation is working (revoke a test certificate)

---

## Related Pages

- [Certificate Operations](Certificate-Operations)
- [CRL & CDP Distribution](CRL-CDP)
- [Security Best Practices](Security)
- [API Reference - CA Endpoints](API-Reference#ca-endpoints)

---

**Last Updated**: 2026-10-19

### Certificate-only CAs (since v2.227)

Signing an external CA request (for example a Windows sub-CA request signed by a UCM root, **Sign as Intermediate CA**) creates a CA record that holds only its certificate: the private key stayed where the request was made. Such a CA is marked **Certificate only** in the list and its details. It cannot sign certificates or CRLs, nor be taken offline, until its private key is imported with **Import private key** (`POST /api/v2/cas/<id>/key`; the key must match the certificate, and since v2.251 an Ed25519 or Ed448 key is accepted). It can still be revoked by its parent and appears in the chain like any other CA.

### Revocation of a CA, seen from below

A CA under a revoked ancestor is shown as **Revoked upstream**: it can no longer sign, and neither can the CAs below it, whatever their own state. Pickers that name a signing CA (issue form, CSR signing, parent of a new sub-CA, ACME, SCEP, EST, XCEP/WSTEP, TSA) offer only CAs able to sign now, and the matching settings refuse any other. A CA revocation is permanent: `certificateHold` is refused. A revoked CA cannot be taken offline, so its state stays visible.

## Name constraints and the subject

UCM writes certificate subjects with the Common Name as the first RDN, followed by the other attributes given in the request. Per RFC 5280 §4.2.1.10 a `directoryName` name constraint matches when the constraint is a leading sequence of the subject's RDNs, so a subtree such as `O=Example` does not match a subject UCM issues (`CN=host, O=Example`). Prefer DNS, e-mail, URI or IP address constraints, which do not depend on RDN order.

