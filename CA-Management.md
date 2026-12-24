# CA Management Guide
Complete guide to managing Certificate Authorities in UCM.

![Certificate Authorities](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/cas.png)

---

### CA Operations Summary

UCM supports the following CA operations:
- **Create** Root CA, Intermediate CA, or a CA signed by an external CA (CSR)
- **Import** existing CA certificates and keys
- **Export** CA certificates in PEM, DER, PKCS#7, PKCS#12 and JKS formats
- **Revoke** an intermediate CA, **take a CA offline**, **cross-sign** it
- **Delete** CAs, alone once nothing depends on them, or with the sub-CAs and certificates they issued (since 3.8)
- **View hierarchy**: the trust hierarchy as a tree
- **Sign CSRs**: sign external Certificate Signing Requests

---

## The Certificate Authorities page

Open **Authorities** in the top bar. The page opens on the **Trust hierarchy**: a tree, folded beyond the first level, that shows each CA with its state, its number of certificates and of sub-authorities. A dotted line joins two authorities that a cross-certificate links. The tree is driven from the keyboard (arrow keys to move, Enter to select, right and left to expand or collapse), and **Expand all** / **Collapse all** act on every branch. A CA created under a collapsed root is unfolded so that it shows at once.

- **Tabs** filter the authorities: **All**, **Roots**, **Intermediates**, **Expired**, and **Offline**, **Revoked** or **Awaiting certificate** when there are some. The search field matches the name, the common name and the subject.
- **Hierarchy** / **List** switches between the tree and a flat list.
- The header offers **Chain Repair**, **Read the hierarchy** (a short explanation of the tree), **Set up a PKI** (see [below](#set-up-a-pki-311)), **Import** (Smart Import) and **Create CA**. The chain repair strip shows by itself when there is something to repair.
- Selecting a CA opens its panel beside the tree (see [Viewing CA Details](#viewing-ca-details)).

### CA selectors (since 3.8)

Since 3.8 ([#492](https://github.com/NeySlim/ultimate-ca-manager/issues/492)) a CA selector names each CA with its place in the hierarchy: `Name (Root)`, `Name (Intermediate, level 2)` for a CA directly under a root (level 1 is the root), or `Name (Intermediate)` when its chain does not reach a root held in UCM. When two listed CAs share a name, the label adds the parent (`parent: <name>`); labels still alike add `valid until <date>`, then the CA's number (`#12`).

This applies to the parent CA of **Create CA**, the signing CA of **Cross-sign**, **Issue Certificate**, **Sign CSR**, the bulk CSR signing of the Operations page, the ACME, EST (labels included), SCEP (profiles included) and TSA settings, the ACME domain mappings (client and server), the TSA signer generation, Windows enrollment profiles, the target CA of issuance policies, the trusted CA of mTLS client certificates, the user mTLS certificates (**My Account** and **Users**), and the CA filters of the certificate list, the Operations page and the Windows enrollment profile list.

### CA tags (3.12)

Each CA takes a free **Tag** ([#499](https://github.com/NeySlim/ultimate-ca-manager/issues/499)): a client, a site, an environment. It sorts CAs and certificates in lists and does nothing else: it grants no access and never enters a certificate, a CRL or an issuance decision.

- Set it in **Create CA**, with **Edit** beside **Display name** in the CA details (`write:cas`), or in Smart Import, where one tag goes to every CA the import creates. 64 characters at most.
- A CA without a tag takes that of its nearest tagged parent, shown as **Inherited from a parent CA**, and follows it when it changes: tagging a root sorts its whole branch.
- Case does not make another tag: `prod` takes the spelling another CA already gives, `Prod`.
- Once a CA carries a tag, the tree and the list show it, and **Filter by tag** appears here and on the [Certificates page](Certificate-Operations), with **No tag** for the rest.
- A change is audited (`ca_updated`) with the old and the new value.
- API: `tag` on `POST` and `PATCH /api/v2/cas`, and the `ca_tag` filter of `GET /api/v2/cas` and `GET /api/v2/certificates`. See [API Reference](API-Reference#list-cas).

---

## Set up a PKI (3.11)

**Set up a PKI** creates a root and an issuing CA in one four-step dialog, and turns on CRL, OCSP and AIA on the root before the issuing CA is signed, so that the issuing CA's certificate carries them. It is in the header of the Authorities page and in its empty state, and the command palette (`Ctrl K`) lists it before **Create New CA**. It needs `write:cas` and `read:settings`; without `read:settings` those entries open the full **Create CA** form instead. Each **Next** saves its step: what a step saved stays saved if you close the dialog, and reopening it resumes where it stood.

1. **Address**: the protocol address that starts the CRL, OCSP and AIA pointers written into certificates (`/cdp/<CA>.crl`, `/ocsp`, `/ca/<CA>.cer`). Clients must reach it over plain HTTP. An administrator can set it here (**Protocol address (http://)**, a global setting for every CA) and **Check the address** from the server (DNS and HTTP).
2. **Root**: use an existing root that can sign, or create one (**Common name (CN)**, **Organization (O)**, **Country (C)**, **Key Algorithm**, RSA 3072 by default when the policies allow it, and **Validity Period**, 10 years by default). Under **Pointers of the root**, **Revocation list (CRL)**, **OCSP** and **AIA (CA issuer)** are ticked; **Next** creates the root if needed and turns on the pointers it does not publish yet. The dialog never turns a pointer off. A root in CA/Browser Forum mode, a CA on an HSM, a CA signed by an external CA or advanced settings go through the full form (**Open the full form**).
3. **Issuing CA**: use an existing issuing CA under that root, or create one (same fields, the root's organization, country and key algorithm proposed, 5 years by default and never beyond the root's end), with the **Pointers in the certificates it will issue**. **Next** first checks that the root still publishes the pointers asked for, then creates the issuing CA, turns its pointers on and, with `write:crl`, produces the first CRL of both CAs.
4. **Check**: what the issuing CA's certificate actually carries, read from its extensions, each pointer marked **Present**, **HTTPS** (an `https://` address, which clients would need TLS to check), **Missing** (an issuing CA signed before the root published the pointer: only a new issuing CA will carry it) or **Not requested**; the pointers of the certificates it will issue; the CRL state of both CAs; and links to **Issue a certificate**, **Turn on a protocol** and **Take the root offline**, with what to do first (a long CRL validity and a delegated OCSP responder for the root, see [CA Offline Mode](CA-Offline-Mode)).

**Finish** closes the dialog and selects the issuing CA. A root or issuing CA created by the dialog stays created if a later step fails; a retry reuses it instead of creating a second one.

---

## Creating a New CA

### Step 1: Open the creation form

1. Login to UCM web interface
2. Open **Authorities** in the top bar
3. Click **Create CA** (or search `Ctrl K` and run **Create New CA**). For a root and an issuing CA with their pointers in one go, use [Set up a PKI](#set-up-a-pki-311)

### Step 2: Configure CA Details

#### Type
- **Root CA (Self-signed)**: top of the trust chain
- **Intermediate CA (Signed by parent)**: signed by another CA held in UCM (select the parent CA). Only CAs able to sign now are offered, named as in [CA selectors](#ca-selectors-since-38); a note says how many are left out (no private key, offline, revoked or pending)
- **Signed by external CA (CSR)** (since v2.214): UCM generates the key pair and a CA-type CSR; an external CA (typically an offline root) signs it. See [Externally-signed CAs](#externally-signed-cas-csr-mode) below.

#### Distinguished Name (DN)
- **Common Name (CN)**: Required, CA identifier (e.g., "Root CA", "Intermediate CA")
- **Organization (O)**: Your organization name
- **Organizational Unit (OU)**: Department or division
- **Country (C)**: 2-letter country code (e.g., "US", "FR", "DE")
- **State/Province (ST)**: State or province name
- **City/Locality (L)**: City name

#### Tag (3.12)
- **Tag**: optional, sorts the CA in lists (see [CA tags](#ca-tags-312))

#### Cryptographic Settings
- **Key Algorithm** and **Key Size** (the form starts on RSA 3072):
  - `RSA 2048`: Standard, widely compatible
  - `RSA 3072`
  - `RSA 4096`: Higher security, slower
  - `ECDSA P-256`: Modern, efficient
  - `ECDSA P-384`: Higher security
  - `ECDSA P-521`: Maximum security
  - `Brainpool P256r1`, `P384r1`, `P512r1`: outside FIPS mode, limited client support (see [Brainpool curves](#brainpool-curves))
  - `Ed25519`, `Ed448` (since v2.251): software keys only; see [EdDSA CAs](#eddsa-cas-since-v2251) before choosing one
  - `ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87` (FIPS 204, post-quantum): the CA carries a **Post-quantum** mark. Most clients do not verify ML-DSA yet
  
- **Signature Algorithm** (hash):
  - `Auto (match key size)`: the form says which digest it will use for the selected key
  - `SHA-256`: Standard (recommended)
  - `SHA-384`: Higher security
  - `SHA-512`: Maximum security

  An EdDSA or ML-DSA key signs without a separate digest. A new intermediate CA never takes a hash below its parent's key or its own.

- **RSA signature scheme** (RSA keys): PKCS#1 v1.5 or RSA-PSS. It can be changed later in the CA details (**Sign with RSA-PSS** / **Sign with PKCS#1 v1.5**) and applies to the certificates, CRLs, OCSP responses and SCEP replies the CA signs from then on; timestamps stay PKCS#1 v1.5.

Since v2.240 the form offers only the key types and hashes the active [issuance policies](Approval-Workflows) and the [compliance profile](Compliance-Profiles) allow, and the API refuses the others. In [FIPS mode](FIPS-Mode), Ed25519, Ed448 and ML-DSA are offered only when the loaded FIPS module approves them. Over the API, `keyAlgo` accepts `RSA`, `EC`/`ECDSA`, `EdDSA` (`keySize` `Ed25519` or `Ed448`, Ed25519 by default) and `ML-DSA` (`keySize` `44`, `65` or `87`) in any case, or a full label such as `Ed25519`; an unsupported algorithm is refused instead of silently producing an RSA-2048 key, and the CA detail view shows the real key algorithm and size.

#### Validity Period
- **Validity**: 1, 2, 3, 5, 10, 15 or 20 years, or **Custom (days)** (short presets and days since v2.236). An intermediate CA never outlives its parent. API: `validityYears` or `validityDays`, which wins when both are sent. Since 3.9 there is no ceiling of fifty years: a validity lasts at least one day and ends before 9999-12-31T23:59:59Z, and a value out of range answers `400`; an [issuance policy](Approval-Workflows) whose maximum validity covers the CA still caps it
- **Without expiry** (since 3.9, [#497](https://github.com/NeySlim/ultimate-ca-manager/issues/497)): offered for a root, and for an intermediate under a parent CA without expiry. The CA gets notAfter 99991231235959Z, the value RFC 5280 §4.1.2.5 reserves for no expiry: only its revocation ends it, and it can then issue certificates without expiry. Refused in CA/Browser Forum mode, under a parent that has an end, and under a policy that caps the validity. API: `no_expiry: true` (or `noExpiry`), without `validityYears` or `validityDays`. An existing CA keeps its end: create a new root without expiry to use them
- Recommendation:
  - Root CA: 10-20 years (3650-7300 days)
  - Intermediate CA: 5-10 years (1825-3650 days)
- The form warns when an RSA-2048 CA would outlive the dates ANSSI and ETSI TS 119 312 accept that key, or the horizon of the chosen compliance profile.

#### Key Storage
- **Local** (default): Private key generated and stored in the UCM database, encrypted under the data key, itself wrapped by the key-encryption key (`master.key`, which UCM creates at its first start unless `UCM_AUTO_MASTER_KEY=false` or in a container whose configuration directory is not a named volume or a host directory, or `KEY_ENCRYPTION_KEY`)
- **HSM**: Private key generated and stored in an HSM provider (OpenBao/Vault, AWS CloudHSM, Azure Key Vault, GCP KMS, PKCS#11). See [HSM-backed CAs](#hsm-backed-cas) below.

#### Compliance profile
- **Compliance profile**: none, `anssi`, `bsi` or `eu-acm`. For an intermediate CA the form proposes the parent's profile, otherwise the instance default. The rules bind what the CA issues from then on. See [Compliance Profiles](Compliance-Profiles).

#### Named protocol URLs (Advanced, since v2.195)
- **Use CA name in protocol URLs** (opt-in): the CA gets an immutable unique slug derived from its name, used instead of the random refid in CDP/AIA URL paths (`/cdp/my-issuing-ca.crl`). Easier to configure manually in relying products; both slug and refid forms always resolve. The slug cannot be changed after creation and reveals the CA name in URLs. API: `namedUrls: true` on `POST /api/v2/cas`.

#### Advanced Constraints
Under **Advanced Constraints (RFC 5280)**:
- **Path Length Constraint** and, under **Certificate Profile (RFC 5280)**, the **serverAuth** Extended Key Usage box, which starts unticked since v2.232 (a CA restricted to serverAuth makes every client certificate beneath it invalid)
- **Name constraints** (since v2.220): permitted and excluded subtrees of type DNS, IP range or email, emitted as a critical NameConstraints extension. API: `nameConstraintsPermitted` / `nameConstraintsExcluded` as lists of `{type, value}`. A malformed entry (unknown type, IP network with host bits set, URL or wildcard as DNS value, invalid mailbox...) is refused with 400. Email constraints follow RFC 5280 (`example.com` that host only, `.example.com` its subdomains, `user@example.com` that mailbox) and also apply to the subject `emailAddress`. Constraints cannot be changed after creation, and are refused for an externally signed CA, where the signing CA applies them

Since v2.228 name constraints are checked against every Common Name of a subject, URI names (by host), directory names and UPN names (by domain), on every issuance path.

Since v2.252 the dotted CN of an S/MIME certificate (`john.doe`) is checked as a DNS name only when the certificate also carries serverAuth, anyExtendedKeyUsage or no EKU. This applies on the issue form, Sign CSR, WSTEP, SCEP (on the EKUs it issues) and approvals. A client certificate's dotted CN is still checked.

### Step 3: Create CA

1. Review all settings
2. Click **Create CA**
3. The CA is generated: the private key is stored in the UCM database, encrypted when private key encryption is enabled (or in the HSM if HSM storage was selected)

---

## HSM-backed CAs

UCM can keep a CA's private key inside an HSM provider so it never touches the UCM filesystem. The HSM signs every certificate, CRL and OCSP response on demand.

### When to use
- Compliance requires keys to be generated and used inside FIPS 140-2 / 140-3 hardware
- You want isolation between the PKI signing material and the UCM application server
- You already operate OpenBao / HashiCorp Vault Transit, AWS CloudHSM, Azure Key Vault or GCP KMS

### Prerequisites
1. Configure at least one HSM provider in **Modules** > **Administration** > **HSM** and confirm the connection test succeeds. See [HSM Support](HSM-Support).
2. The provider must be active (`is_active=true`) and reachable.
3. Creating a CA on an HSM key requires `read:hsm` besides `write:cas` (since 3.0); add it to custom roles and API keys that do this.

### Create an HSM-backed CA
1. Open **Authorities** and click **Create CA**
2. Fill in the DN, validity, type as usual
3. Under **Key Storage**, select **HSM**
4. Pick the **HSM Provider** from the dropdown. Since 3.11 every provider is listed with its state: one never tested since its creation or last change, or whose last test failed, is marked **not tested** or **last test failed** and says why; with `write:hsm`, **Test Connection** tests it from the form. Before, such a provider was left out and the form said no provider was connected. **Use a key from the HSM** and the SSH CA creation form list them the same way
5. Choose the **HSM Key**:
   - **Generate new key**: UCM creates a fresh key in the HSM. Provide a **Key label** (letters, digits, underscore and dash, e.g. `ucm-root-2026`) and pick the **HSM Key Algorithm** (RSA 2048/3072/4096 or EC P-256/P-384/P-521; Brainpool on PKCS#11 only; ML-DSA on PKCS#11, OpenBao and Google Cloud KMS, the last not yet run against the real service). Since v2.249 a label OpenBao or Azure Key Vault already holds is refused with 409 instead of being adopted, and a key generated for a CA whose creation then fails is removed again where the provider allows it.
   - **Use existing key**: pick an unused signing key already present in the HSM.
6. Submit. The CA certificate is built locally, signed by the HSM, and stored. The private key never leaves the HSM.

The CA carries an **HSM** mark, and its **Key** section shows **Location: HSM** with the provider and key label.

### One key, one authority (since 3.0)
An HSM key backs one authority only, X.509 or SSH: the screens offer only unused keys, and the server refuses a key already bound. A restore that would leave one HSM key backing two authorities is refused with both names and changes nothing. A 2.254 database where two X.509 CAs share an HSM key is refused at the upgrade; keep one CA per key in 2.254 first (see [UPGRADE.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/UPGRADE.md)).

### Sub-CAs
A sub-CA can itself be HSM-backed (independent key) or local. The parent CA's signing key is loaded from wherever it lives: local sub-CAs can be signed by HSM-backed roots and vice versa.

### Limitations
- **No key export.** Exports requesting the private key (PKCS#12, JKS, raw key, `?include_key=true`) return HTTP 409. The certificate-only exports (PEM, DER, PKCS#7) work normally.
- **No offline mode.** An HSM-backed CA cannot be taken offline: the key is not in UCM's own store.
- **No in-place migration.** Existing local CAs cannot currently be moved to an HSM (the key would have to be re-imported, which defeats the isolation guarantee). Create a new HSM-backed CA and rotate downstream certs to it.
- **Provider must stay reachable.** Issuance, CRL generation and OCSP responses fail if the HSM is unreachable. Plan HA / failover at the HSM level.
- **[High availability](High-Availability).** In HA mode a CA cannot be created on a SoftHSM key or on a local smart card reader (OpenSC, YubiKey PIV): the token is attached to one host (`409`, code `ha_mode`). Use a network HSM.
- **AWS / Azure / GCP** providers use the same code path as OpenBao but only OpenBao is exercised by UCM's automated tests. Validate end-to-end before going to production.

---

## Externally-signed CAs (CSR mode)

Since v2.214, UCM supports the canonical **offline-root / online-issuing-CA** pattern: the issuing CA's key pair lives in UCM (local or HSM), but its certificate is signed by an external CA, typically an offline root kept off the network. The private key never leaves UCM.

### Create the pending CA
1. Click **Create CA** and select the type **Signed by external CA (CSR)**
2. Fill in the DN, key algorithm/size (or HSM storage) and optionally a path length constraint. Validity is decided by the external signer, so there is no validity field
3. Submit. UCM generates the key pair and a CA-type CSR (`basicConstraints CA:TRUE` and `keyCertSign`/`cRLSign`, both critical) and downloads the CSR automatically

The CA appears with an **Awaiting certificate** state. Until its certificate is installed it is excluded from every signing, CRL, OCSP and protocol path, cannot be selected as a parent CA, cannot be exported and cannot be taken offline. The CSR remains downloadable from the CA's panel (**Other actions** > **Download CSR**).

### Install the signed certificate
1. Take the CSR to your external CA and sign it there (e.g. with the offline root's own tooling)
2. Optionally import the external root into UCM first (**certificate only**, no key) so the chain resolves
3. In the CA's panel, click **Other actions** > **Upload certificate** and paste or upload the signed certificate (PEM or DER)

UCM validates before activating:
- the certificate's **public key must match the stored private key** (works for HSM-backed keys too)
- CA constraints are enforced: `basicConstraints CA:TRUE` required, a KeyUsage without `keyCertSign` is rejected
- an expired certificate is refused; the effective path length is taken from the signed certificate
- the chain is linked automatically when the issuer is known to UCM (AKI→SKI match with issuer-DN fallback, signature verified); an unknown issuer is a warning, not an error: import the root later and run **Chain Repair**

The subject of the signed certificate is authoritative: if the external CA rewrote the DN, UCM adopts it (with a warning).

The certificate can also arrive through an import. Since 3.10 ([#504](https://github.com/NeySlim/ultimate-ca-manager/issues/504)) the Smart Import, the CA import, the certificate import and the [OPNsense import](Import-OPNsense) complete the CA waiting here, found by its key even when the signer changed the subject, instead of creating a second CA holding the certificate without its key or re-keying an active CA of the same name. Completing a CA names, in a warning, a keyless copy an earlier version left: nothing is deleted for you. To find one left before 3.10, look in the CA list for two CAs with the same subject and serial number: the one without a private key is the copy and can be deleted.

#### What an install refuses (3.10)

Every install of a CA certificate (the upload on the CA, the CA and certificate imports, Smart Import) decides on the locked CA:

- **The same certificate again** answers `200` **CA certificate already installed** on the upload and the two import routes, and changes nothing but a `name` or `description` sent with it (none on an offline CA); Smart Import skips it as a duplicate by default ("Skipped duplicate CA"). An outstanding renewal request stays, and the CA's key, an HSM key included, is never replaced by a key carried in the file. This holds on an offline CA too, except an import whose file carries a key for a CA whose own key was exported to a file: `409` `ca_offline`.
- **An older certificate of the CA's key** (or one of the same date under another serial number) is refused with `409` `later_certificate_held`, instead of rolling the CA back and using up its renewal request. A certificate of another issuer installed with **Replace** (`cross_mode` `replace`) passes whatever its date.
- **An offline CA** takes no certificate and no key: `409` `ca_offline` on the imports; the upload on the CA answers `409`; Smart Import fails the import with the reason. Restore the CA first.
- **A CA changed meanwhile** by another request: `409` `ca_key_changed` when its key changed, and on the imports also `ca_changed` when its pending state or renewal request changed; nothing is written.

Taking a CA offline (`409` `ca_key_changed`) or back online (`ca_changed`), **Renew via CSR** (`ca_changed`) and **Convert to cross-certificate** (`changed`) also decide on the locked CA and answer `409` when it changed meanwhile, so a certificate installed during a conversion is no longer lost. A database deadlock answers `409` (try again) instead of `500`.

### Renewal (same key)
Use **Other actions** > **Renew via CSR** on the active CA: UCM re-issues a CSR **from the same key** (the SKI stays stable, so issued certificates keep chaining correctly), you have it signed externally again, then upload the new certificate through the same **Upload certificate** action. Validity extends in place.

> Revocation of the CA's previous certificate is the external root's responsibility: the superseded serial belongs on the *parent's* CRL, not UCM's. To help with that, UCM shows the superseded certificate's serial and expiry right after the renewal upload (and records it in the audit log): revoke that serial at the external root if the old certificate should no longer be trusted. Since v2.215, if the external root is imported into UCM (certificate only), the root CRL generated next to the offline key can be [uploaded and served from UCM's CDP](CRL-CDP#externally-signed-crls-for-offline--key-less-cas-since-v2215): relying parties get that revocation without the root key ever going online.

Since 3.0, replacing or renewing a CA certificate links the CA to the stored CA whose name and key both match the issuer of the new certificate; the old parent is kept only while neither the issuer name nor the key the certificate names disproves it (a dropped link is audited as `ca_parent_unlinked`).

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

![CA details](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/cas-detail.png)

### Access CA Details
1. Open **Authorities** in the top bar
2. Select a CA in the hierarchy or the list (or press Enter on it in the tree)

The panel opens beside the tree. Its **Detach into a window** button opens the authority in a window over the page, which moves, resizes and stays across pages.

### Information Available
- **Header**: name, organization, the state (Active, Expiring soon, Expired, Revoked, Awaiting certificate) and the marks: **Offline**, **HSM**, **Certificate only** or **No private key**, **Revoked upstream**, **Cross-signed**, **Post-quantum**, **No known parent**

- **Identity**:
  - Display name, description and tag (3.12), with **Edit**
  - Type and level (Root or Intermediate, level in the hierarchy)
  - Issuer (a link to the parent CA, or Self-signed)
  - Expiry, pathLen, Subject, Serial number, Valid from

- **Key**:
  - Algorithm (RSA 4096, ECDSA P-256, ML-DSA-65, etc.)
  - Location: Software, HSM (with provider and key label), Offline or No key
  - Signature (named by its hash, e.g. SHA-256) and the RSA signature scheme
  
- **Issuance**:
  - Certificates issued, of which revoked
  - Sub-authorities and cross-certificates issued, each a link
  - **Issuance pickers**, **Unique subject** and **Compliance profile**, each with its action
  
- **Revocation** (with `read:crl`):
  - CRL published, next update, CRL number, number of revoked entries (marked **External CRL** when uploaded)
  - OCSP responder (Active or Inactive), CRL distribution point and OCSP URL
  - A warning when the next update is due within 24 hours, or when the served CRL is past its next update
  - **Upload CRL** (for a CA whose key is not in UCM, or that is offline)

- **Actions**: **View certificates** (the certificate list filtered on this CA), **Issue with this CA** (greyed with the reason when the CA cannot issue), **Download the chain** (PEM), and **Other actions**: Export, Download CSR, Upload certificate, Renew via CSR, Manage CA Pins, Revoke CA, Take Offline, Restore CA and Delete, as far as the CA and your permissions allow

- Then the **Cross certificates** and **Still chaining to this CA** sections, and folded sections: **RFC 5280 Constraints**, **X.509 extensions** (each with its OID and critical flag, extensions UCM has no section for included with their raw value), **Fingerprints** (SHA-256, SHA-1), **PEM Certificate** and **Metadata** (created, created by, imported from)

Serials, fingerprints and URLs sit in chips that copy them whole.

### Hiding a CA from issuance (since v2.248)

**Hide from issuance**, beside **Issuance pickers** in the CA's **Issuance** section, keeps it out of the CA lists of **Issue Certificate**, **Sign CSR**, the bulk signing of CSRs on the Operations page, the user mTLS certificates (**My Account** and **Users**), and the TSA signing certificate generated on the TSA page. It suits a root that should only sign intermediates.

- A link under those lists, **Show N hidden CAs**, lists it again when needed, and a CA already chosen stays listed.
- Nothing else changes: the server still lets the CA sign, and the protocol settings (ACME, EST, SCEP, XCEP/WSTEP), the parent of a new CA and cross-signing still list it.
- **List for issuance** reverses it. Both need `write:cas` and are audited.
- API: `PATCH /api/v2/cas/<id>` with `{"issuanceHidden": true}`; the CA reads back `issuance_hidden`.

### Unique subject per CA (since 3.0)

RFC 5280 §4.1.2.6 requires a CA to give each distinct entity it certifies a distinct subject name. **Enforce**, beside **Unique subject** in the CA's **Issuance** section (`write:cas`), makes the CA refuse a certificate whose subject a certificate of another entity already carries under that CA, expired, revoked or superseded included, on every issuance path. It is off by default, on CAs carried over from 2.254 too. **Stop enforcing** turns it off. API: `PATCH /api/v2/cas/<id>` with `{"enforceUniqueSubject": true}`.

- The same key, a renewal, the same ACME account, the same Windows SID or the same UCM user make the same entity.
- A refused manual issuance or CSR signing names the certificate that carries the subject and offers **Issue to the same entity**: confirming it is the operator's attestation, audited as `certificate.subject_override`. Protocols have no override (ACME `badCSR`, SCEP `badRequest`, EST `400`, WSTEP a fault); every refusal is audited as `certificate.subject_taken`.
- Not checked: an empty subject, CA certificates, the CT pre-certificate, the two certificates of a hybrid pair, and the certificates UCM issues to its own services.
- Turning it on is allowed when subjects are already shared: UCM answers how many and names the first 20 with their serial numbers.

The full rules are in the [User Guide](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/USER_GUIDE.md#unique-subject).

### A parent that cannot be verified (since 3.0)

A CA whose parent signature UCM cannot verify (an SLH-DSA or GOST parent key, for example) is left without a parent. Its panel and every import response name its **probable parent**; **Link to this parent** links it after checking everything again, once you tick that you checked the parent by other means. The link is audited with who and when, shown in the panel, and **Withdraw the link** removes it. API: `POST /api/v2/cas/<id>/parent-confirmation` with `{"confirm": true}` (`write:cas`), `DELETE` on the same route.

Since 3.10 the CA details (`parent_candidate`) name that parent only to a reader whose `read:cas` covers it. Imports need `write:cas`, which reads every CA, so their warnings still name it.

---

## CRL Distribution Points (CDP)

### Enable CDP for a CA

1. Open **Modules** > **Protocols** > **CRL / OCSP** and select the CA
2. In its **Publication** section, turn on **Auto-Regen** (requires `write:crl` and a CA whose private key is in UCM)
3. If the CA has no CDP URL yet, UCM builds one from the FQDN or the **Protocol Base URL** (Settings > General), for example `http://your-server:8080/cdp/{ca_refid}.crl`
4. Review the URLs under **CDP (CRL Distribution Point)**, or **Add URL** for another location

The URLs are embedded in certificates issued afterwards. See [CRL & CDP](CRL-CDP).

### CDP Features
- **Public Access**: CRL accessible without authentication
- **Available URLs**:
  - `/cdp/{ca_refid}.crl`: Full CRL (DER)
  - `/cdp/{ca_refid}-delta.crl`: Delta CRL (DER)
  
- **Auto-Generation**: CRL regenerates automatically when certificates are revoked
- **RFC 5280 profile**: CRLs follow the RFC 5280 CRL profile

### View CRL Information
- The CA panel shows the **Revocation** section: CRL published, next update, CRL number, revoked entries
- **CRL / OCSP** lists every CA with its CRL state (Up to date, Under 24 h, Expired or No CRL) and offers **Regenerate CRL**

---

## Exporting a CA

### Export CA Certificate

1. Select the CA on the Authorities page
2. Click **Other actions** > **Export** (or **Download the chain** for the PEM chain at once)
3. Choose format:
   - **PEM**: Text format, Base64 encoded
   - **DER**: Binary format
   - **PKCS#7**: Certificate bundle
   - **PKCS#12** and **JKS**: Password-protected bundle (certificate + private key). Since 2.243, exporting a CA private key requires `read:private_keys` on top of `write:cas`: administrators hold it, and a custom role can grant it. Before 2.243 `write:cas` alone was enough, Operator included. Each key export is recorded in the audit log (`private_key_exported`)
   - **Private key**: the key alone, under the same permission
4. **Chain to present** picks the chain variant when the CA has cross-certificates (see [Which chain is presented](#which-chain-is-presented))

Since 3.0 a PEM export with the private key and a password writes the key as PKCS#8 encrypted with that password, and `include_key` and `include_chain` are read strictly: a string such as `"false"`, or `include_key` with `der`, `p7b` or `pkcs7`, answers `400`.

### Export Use Cases
- **PEM**: Import into browsers, operating systems, applications
- **DER**: Some Windows applications
- **PKCS#12**: Backup with private key (⚠️ Keep secure!)

---

## Cross-signed CA certificates (since v2.247)

A cross-certificate carries a CA's subject and public key under **another issuer**. It lets clients that trust another root build a path to the CA: during a root rollover, the new root is cross-signed by the old one so that devices that only know the old root keep validating; a private hierarchy can be cross-signed by a partner's root the same way.

UCM stores cross-certificates **beside** the CA's own certificate, which is never replaced. Earlier versions overwrote the CA's certificate when one was imported (a self-signed root became an intermediate), and the hourly chain repair could delete the root ([#400](https://github.com/NeySlim/ultimate-ca-manager/issues/400)).

### In the CA details

The **Cross certificates** section lists the CA's cross-certificates with their issuer, validity and state (Revoked, Expired, Not yet valid), a **Cross-signed** mark labels the CA, and the hierarchy joins it to its cross issuer with a dotted line. From there:

- **Attach**: paste or pick a certificate with this CA's subject and key, issued by another CA. UCM checks the subject, the key, that it is a CA certificate and, when the issuer is held, its signature. NameConstraints or PolicyConstraints the certificate carries are reported as warnings.
- **Cross-sign**: sign this CA's key with another CA held in UCM (offline guard, signing policies, issuing window and RSA-PSS settings of the signing CA apply). The result keeps the subject's key identifier and constraints, takes the signing CA's AIA, CDP and OCSP URLs, a path length no longer than the subject's and an expiry no later than the signing CA's. Its validity (`validity_days`) lasts at least one day and ends before 9999-12-31T23:59:59Z; it was capped at 3650 days before 3.9.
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

**Smart Import** attaches a cross-certificate found next to a held root and lists it in the result (`cross_certificate_attached`); one it cannot attach is left out and reported as skipped. The self-signed root is kept whatever the file order. Since 3.10 a cross-certificate carrying the root's key in another encoding (compressed EC point, RSA parameters left out) is attached too, in the Smart Import and the OPNsense import. API details: [Import/Export](Import-Export).

### What still chains to a CA

Before stopping to serve a cross-certificate, or retiring the old root of a rollover, the **Still chaining to this CA** section of the CA details lists what still depends on it in UCM:

- certificates issued by the CA or a CA below it (unrevoked, unexpired, not archived);
- certificates whose default chain goes through a servable cross-certificate issued by the CA or its subtree;
- deploy bindings that push such a chain, and CRL deploy bindings on the CA or below it (needs `read:deploy` to see them);
- active CAs below it;
- the cross-certificates it issued, served or not, which can still be served, pinned or offered to ACME clients.

The section only sees what UCM issues and delivers: a client that cached a chain or got it elsewhere is not counted, and settings that name the CA (ACME, SCEP or EST issuing CA, policies) are not checked there. API: `GET /api/v2/cas/{id}/chain-usage`, see [API Reference](API-Reference#cross-certificates-since-v2247).

### Repairing records damaged before v2.247

The **Chain Repair** strip lists records that earlier versions damaged, and changes nothing until you click:

- **Convert to cross-certificate**: a record holding the cross-certificate of a held self-signed root becomes a cross-certificate of that root; its child CAs, issued certificates and settings move to the root, and the duplicate record is deleted.
- **Restore as primary**: when no self-signed record remains, give the root's self-signed certificate back; the replaced certificate is kept as a cross-certificate.

A self-signed root that was overwritten or deleted only comes back from a backup or through **Restore as primary** with its certificate.

---

## Retiring a CA

The **Still chaining to this CA** section of the CA details shows what still depends on it (see [What still chains to a CA](#what-still-chains-to-a-ca)).

### Revoke it (intermediate CAs, since v2.226)
An intermediate CA whose key is compromised or that is decommissioned is revoked from its parent, like a certificate:

1. Select the intermediate CA on the Authorities page
2. Click **Other actions** > **Revoke CA**, choose the RFC 5280 reason (key compromise, CA compromise, cessation of operation, ...) and confirm

**Revoke CA** is offered for an intermediate whose parent is held in UCM.

What happens next:
- The CA's serial is published on the **parent CA's CRL** (regenerated immediately) and the parent's **OCSP responder** answers `revoked` with the reason
- The revoked CA **can no longer sign** anything (certificates, CSRs, renewals, sub-CAs, ACME/EST/SCEP/WSTEP enrollment, TSA), and neither can the CAs below it
- Certificates it issued are no longer trusted by clients that validate the chain; its own CRL and OCSP keep being served until the CA is deleted
- Deleting the revoked CA keeps its entry on the parent's CRL until the certificate's original expiry
- The audit log records `ca_revoked`; the CA shows a **Revoked** state and the **Revoked** tab lists it

Revocation is permanent, as for certificates. API: `POST /api/v2/cas/<id>/revoke` with `{"reason": "keyCompromise", "invalidity_date": "2026-09-01T00:00:00Z"}` (`invalidity_date` optional, `write:cas`).

Since 2.243, a policy that governs revocation and requires approval, on the parent CA or on the CA itself, queues the revocation of a non-admin instead (*CA revocation submitted for approval*); the approval revokes with the chosen reason. See [Approval Workflows](Approval-Workflows#revocation).

The revocation record belongs to the parent CA and outlives the sub-CA's row: a revoked CA that is deleted and imported again (certificate and key) comes back revoked, and the parent's OCSP responder and every signing path trust that record. If the parent cannot regenerate its CRL when you revoke (parent taken offline, key-less parent) or has CDP disabled, the revocation is still recorded and the response says so: the CRL currently served does not list the serial until the parent can sign again, so regenerate it then. A dedicated [TSA signer](TSA-Timestamp-Authority) issued under a revoked CA is refused too.

> ⚠️ A **root CA cannot be revoked** from UCM (self-signed: relying parties remove it from their trust stores). An intermediate **signed by an external root** is revoked at that root; the root's CRL can then be [served from UCM](CRL-CDP#externally-signed-crls-for-offline--key-less-cas-since-v2215).

### Take it Offline
1. Select the CA on the Authorities page
2. Click **Other actions** > **Take Offline**
3. The private key is password-protected (kept in UCM or exported to a file) and all signing operations are blocked until restored. Exporting the key to a file requires `read:private_keys` since 2.243

See [CA Offline Mode](CA-Offline-Mode) for details.

### Delete it
1. Select the CA on the Authorities page
2. Click **Other actions** > **Delete** and confirm

⚠️ **Warning**: Deletion permanently removes the CA and its private key.

Alone, a CA is refused with 409 while it still has sub-CAs or certificates (revoked ones included), or is still named by a SCEP profile, a Windows enrollment profile, an ACME domain, an issuance policy (since v2.232) or a CRL deployment target. Since 3.0 it is also refused while a setting names it: the default SCEP CA, the default ACME issuing CA, the default EST CA, the TSA CA, the trusted CA of mTLS client certificates, an EST label or, since 3.12, the issuing CA of ACME device certificates; the message names the screen where to choose another one. Since 3.8 a CA that issued certificates or holds revocation records is also refused while another record of the same subject and key stays and publishes its revocations; the message names the way out. Its SCEP enrollment history goes with it, and its files are removed only once the deletion is committed.

Since 3.8 deleting a CA also withdraws the mTLS enrollments of the certificates it signed (their accounts can no longer sign in with them) and ends the sessions they opened. A sub-CA created, imported, signed from a request or completed under a CA deleted at the same moment is refused with 409 instead of being left without a parent.

#### With what it issued (since 3.8)

Since 3.8 ([#490](https://github.com/NeySlim/ultimate-ca-manager/issues/490)), **Delete** on a CA that issued sub-CAs or certificates opens a dialog that offers **Also delete what it issued**, with the number of sub-CAs and certificates. It is offered to a user holding `delete:cas` and `delete:certificates`; the latter must cover every CA of the tree. Tick it, type the name of the CA, then click **Delete all**: the CA, every sub-CA below it and every certificate these CAs issued are deleted in one transaction, or nothing is.

- **Refusals**: anything that refuses a CA alone (above), sub-CAs and certificates aside, refuses the whole when it names any CA of the tree; the dialog lists each refusal with its CA. A tree holding more than 2,000 certificates is refused too: delete its sub-CAs one by one first, each with what it issued.
- **Revocation**: the CRL and the OCSP responder of the deleted CAs stop, and certificates still valid are deleted without being revoked. When relying parties must stop trusting them, revoke the top CA at its parent before deleting: it cannot be revoked afterwards.
- **CA/Browser Forum mode**: the certificates still valid of a CA of the tree in CA/Browser Forum mode, suspended ones included, are revoked for good before the deletion. The dialog says how many and offers a **Revocation reason** (Key compromise, Affiliation changed, Superseded, Cessation of operation or Privilege withdrawn; Cessation of operation by default). These revocations are made in your name: `write:certificates` must cover each such CA, and for anyone but an administrator a revocation policy that requires approval refuses the deletion (request their revocation through the approval workflow, then delete). They are committed before the deletion and stay if it then fails; the answer says how many.
- **Pending requests**: a pending revocation request of a deleted certificate is closed as rejected.
- **mTLS**: the dialog says how many mTLS sign-in certificates are withdrawn (with the accounts, for a user holding `read:users`), and warns when yours is one of them.
- **Audit**: each CA and certificate deleted has its own entry (`ca_deleted`, `cert_deleted`), and the whole one more (`ca_tree_deleted`).

API: `GET /api/v2/cas/<id>/delete-tree` previews what would go and what refuses it, without changing anything; `POST` on the same route with `{"confirm": "<CA name>", "revocation_reason": "cessationOfOperation"}` deletes (`revocation_reason` optional). See [API Reference](API-Reference#delete-a-ca-with-what-it-issued-since-38).

---

## CA Management Best Practices

### Root CA Security
1. ✅ Store Root CA offline when possible: see [CA Offline Mode](CA-Offline-Mode)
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
- **ECDSA P-256**: Modern standard, fast, smaller certificates (recommended)
- **ECDSA P-384**: Enhanced security
- **ECDSA P-521**: Maximum security

#### EdDSA CAs (since v2.251)
A root, intermediate or externally signed CA can hold an Ed25519 or Ed448 key, generated by UCM or imported with or after its certificate (`POST /api/v2/cas/import`, certificate import with its key, `POST /api/v2/cas/<id>/key`). Such a CA signs certificates, full and delta CRLs and its own OCSP answers without a separate digest: a digest sent for it is ignored (with a notice at CA creation), and a delegated RSA or ECDSA responder can answer for it. It cross-signs and is cross-signed like any other CA.

- **Clients.** Web browsers, Windows (CryptoAPI/CNG) and SCEP clients do not verify an EdDSA signature on a certificate, so they reject whatever such a CA issues, whatever the leaf key. Keep it for clients that do, such as OpenSSL, Go or Java 15 and later.
- **Refused.** On an HSM (the key is a software key), in [FIPS mode](FIPS-Mode) unless the loaded FIPS module approves EdDSA (since 3.0), under the `bsi` and `eu-acm` [compliance profiles](Compliance-Profiles), as the SCEP or XCEP CA, and as the timestamp signer: it can issue a dedicated [TSA signer](TSA-Timestamp-Authority) but not sign timestamps itself.

#### Brainpool curves
Brainpool P256r1, P384r1 and P512r1 (RFC 5639, labels `EC-BP256`, `EC-BP384`, `EC-BP512`) can be used for CA and certificate keys outside FIPS mode, and on an HSM through PKCS#11 only. Their default digests are SHA-256, SHA-384 and SHA-512. They suit chains and signatures checked by OpenSSL or Windows. For TLS they are a poor choice today: Chrome and Chromium, Firefox, Go, rustls, GnuTLS and Java without Bouncy Castle refuse them, and Windows Schannel does not enable them by default. The `bsi` [compliance profile](Compliance-Profiles) prefers them, but none requires them. A template with a Brainpool key is not offered to Windows autoenrollment (XCEP), since no Windows client was checked enrolling one.

### Hash Algorithm Selection
- **SHA-256**: Standard, recommended for most use cases
- **SHA-384**: Enhanced security
- **SHA-512**: Maximum security (larger signatures)

Since v2.251 the paths where nobody picks a digest (EST, SCEP, WSTEP, Sign CSR, the TSA signer certificate, ACME orders without a configured digest, CRLs) sign with the digest of the template bound to the path, when there is one, raised to the one matching the CA key: SHA-384 under P-384, SHA-512 under P-521. That choice is a preference: when an [issuance policy](Approval-Workflows) forbids it, the closest stronger digest it allows is used, else the strongest allowed; CRLs follow the CA key and are not bound by the policies. A renewal, OCSP responder certificates included, keeps the original's digest while it is at least the CA key's and the policies allow it, else follows the same rule and logs the change. CRLs already issued are unchanged; the next one follows the rule.

Since 3.0 a request that names no key or hash gets the same default on every issuance path: RSA-2048 with SHA-256, or the first type the policies and the CA's compliance profile accept. Since 3.9 ([#500](https://github.com/NeySlim/ultimate-ca-manager/issues/500)) the search goes on past RSA-3072, EC-P256 and EC-P384 to RSA-4096, EC-P521, then the other keys UCM issues (Brainpool curves outside FIPS mode, ML-DSA where available, never EdDSA); `400` only when none is allowed, the refusal naming the policies in conflict (up to four), each once. The hash follows the signing key.

---

## Certificate-only CAs (since v2.227)

Signing an external CA request (for example a Windows sub-CA request signed by a UCM root, with the type **Intermediate CA** in the **Sign** dialog of the CSR) creates a CA record that holds only its certificate: the private key stayed where the request was made. Such a CA carries the **Certificate only** mark. It cannot sign certificates or CRLs, nor be taken offline, until its private key is imported with **Import private key**, offered in the notice of its panel (`POST /api/v2/cas/<id>/key`; the key must match the certificate, and since v2.251 an Ed25519 or Ed448 key is accepted). It can still be revoked by its parent and appears in the chain like any other CA.

A CA imported with its certificate only carries the **No private key** mark and is not offered when issuing or signing. Since 3.0 a CA whose RSA key is under 2048 bits is refused when it arrives with its private key (upload, PKCS#12, the key of a pending request, **Import private key**, Smart Import, OPNsense import); the same CA without its key is still imported.

## Revocation of a CA, seen from below

A CA under a revoked ancestor carries the **Revoked upstream** mark: it can no longer sign, and neither can the CAs below it, whatever their own state. Pickers that name a signing CA (issue form, CSR signing, parent of a new sub-CA, ACME, SCEP, EST, XCEP/WSTEP, TSA) offer only CAs able to sign now, and the matching settings refuse any other. A CA revocation is permanent: `certificateHold` is refused. A revoked CA cannot be taken offline, so its state stays visible.

## Name constraints and the subject

UCM writes certificate subjects with the Common Name as the first RDN, followed by the other attributes given in the request. Per RFC 5280 §4.2.1.10 a `directoryName` name constraint matches when the constraint is a leading sequence of the subject's RDNs, so a subtree such as `O=Example` does not match a subject UCM issues (`CN=host, O=Example`). Prefer DNS, e-mail, URI or IP address constraints, which do not depend on RDN order.

---

## Troubleshooting

### CA Creation Fails
- Check disk space in `/opt/ucm/data/`
- Verify all required DN fields (CN is mandatory)
- An HSM key: check `read:hsm`, that the key is not already bound to another authority, and in HA mode that it is not a SoftHSM or local reader key
- Check logs: `journalctl -u ucm -n 100`

### CDP URLs Not Working
- Verify **Auto-Regen** is on for the CA in **CRL / OCSP**
- Check the CDP URL in the CA's panel there
- CRLs are served over plain HTTP on the protocol port (default 8080) and over HTTPS on 8443: open the port your URL uses
- Test the public endpoint: `curl -o ca.crl http://your-server:8080/cdp/{ca_refid}.crl`

### CRL Shown as Past Its Next Update
- Click **Regenerate CRL** in **CRL / OCSP** to force regeneration
- Check last update time
- Verify auto-generation is working (revoke a test certificate)

---

## Related Pages

- [Certificate Operations](Certificate-Operations)
- [CRL & CDP Distribution](CRL-CDP)
- [CA Offline Mode](CA-Offline-Mode)
- [Compliance Profiles](Compliance-Profiles)
- [Security Best Practices](Security)
- [API Reference - CA Endpoints](API-Reference#ca-endpoints)

---

**Last Updated**: 2026-12-19
