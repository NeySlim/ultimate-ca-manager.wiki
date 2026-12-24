# Import & Export

**Version:** 3.12

Certificate and data import and export. Imports and exports of the whole inventory are on the **Operations** page (`/operations`, in the **Administration** group of the **Modules** menu, or through the search), with its three sections **Import**, **Export** and **Bulk Actions** in a table of contents; `/operations?tab=export` or `?tab=bulk` opens a section, and the former `/import` address leads there.

![Operations, Import](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/operations.png)

## Smart Import

UCM's intelligent import system automatically detects and processes various certificate formats.

### Accessing Import

Open **Operations** › **Import** and click **Import files…**: Smart Import opens in its dialog. The Operations page is shown to administrators only; the import API itself needs `write:certificates` (plus `write:cas` when the content holds CA certificates). A certificate or a CA can also be imported from the Certificates and Authorities pages.

### Supported Formats

| Format | Extension | Description |
|--------|-----------|-------------|
| PEM | .pem, .crt, .cer | Base64 encoded, most common |
| DER | .der, .cer | Binary format |
| PKCS#12 | .pfx, .p12 | Certificate + private key |
| PKCS#7 | .p7b, .p7c | Certificate chain without private key |
| Private key | .key | Matched to its certificate |
| CSR | .csr | Stored as a pending request |
| Archive (3.12) | .zip, .tar, .tar.gz, .tgz | Its files of the formats above, folders included |

### Importing an Archive (3.12)

Since 3.12 ([#502](https://github.com/NeySlim/ultimate-ca-manager/issues/502)) Smart Import takes a ZIP, TAR or TAR.GZ. The server opens it in memory and reads each `.pem`, `.crt`, `.cer`, `.key`, `.csr`, `.p7b`, `.p7c`, `.der`, `.p12` or `.pfx` file inside, in any folder, as if you had added it alone. The preview names a file as `archive.zip/folder/file.pem`.

- The password field of the archive opens the encrypted keys and PKCS#12 files inside, not the archive itself.
- Other files and links are named in a warning and left out, a document that is a ZIP (`.docx`, `.jar`) included.

The whole archive is refused, with the reason, and nothing is imported when:

- it is damaged, or of another format (RAR, 7z, bzip2, xz);
- one of its files is encrypted, or uses a compression method other than deflate: extract it first;
- it holds another archive;
- it holds nothing to import.

**Limits of one import**, all its files and archives together:

| Limit | Value |
|-------|-------|
| Files read, once unpacked | 5 MB, 1000 files |
| Archives as sent | 5 MB |
| Unpacked TAR.GZ archives, files left out included | 20 MB |
| Entries, folders and ignored files included | 5000 |

A binary file (DER, PKCS#12) counts for its size in base64, a third more than on disk. The certificate and CA imports of the API (`POST /api/v2/certificates/import`, `POST /api/v2/cas/import`) take no archive.

### Import Process

1. Drop files on the dialog or choose them, or paste PEM content; give the password of an encrypted file (one per file, or **Use same password for all files**)
2. Click **Analyze**: UCM detects the format and lists the objects, the chains (Complete or Incomplete, linked to a managed CA or verified in the trust store) and the key pairs; nothing is imported at this step
3. Tick the objects to import
4. Under **Import Options**, choose what to import (CAs, certificates, keys, CSRs) and whether to skip duplicates. When a CA is among the objects, a **Tag** can be given to the CAs the import creates (3.12, see [CA tags](CA-Management#ca-tags-312)); a CA already here keeps its own
5. Click **Import**; the result lists what was imported and what was skipped

### Chain Detection

UCM automatically:
- Identifies certificate chains
- Orders certificates correctly
- Links to existing CAs if matching
- Chains a CA under the stored CA whose key signed it, whatever the order of the files, rather than one of the same name; an issuer stored both as a root and as a cross certificate of the same key is taken as the self-signed root
- Finds an issuer held in the trust store on every installation, PostgreSQL included
- Leaves without a parent a CA whose parent signature cannot be verified here (a parent key type the server does not handle, such as SLH-DSA or GOST), and names its probable parent: confirm it on the CA page (`POST /api/v2/cas/{id}/parent-confirmation`)
- Completes a pending CSR whose public key is the certificate's (since v2.225): the CSR record receives the certificate and keeps its private key, instead of a separate keyless record being created. This is the return path of a CSR generated in UCM and signed by an external CA, see [Certificate Operations](Certificate-Operations#for-a-certificate-from-an-external-ca-since-v2225)

### What Gets Imported

- ✅ Certificates (to Certificates; the trust store is filled from its own page)
- ✅ Private keys (to Certificates), refused since v2.227 when the key in the file is not the certificate's own; RSA, EC, DSA, Ed25519 and Ed448 keys are accepted (Ed keys since v2.227)
- Re-importing a certificate or CA that already exists through the certificate import (`POST /api/v2/certificates/import`) updates it in place; Smart Import skips the duplicate (default) or adds a new row. The record is found by subject (CAs) or subject and issuer (certificates); when several records share them, the one holding the certificate's key is updated (for a cross-signed CA, the one whose certificate has the same issuer, told by the issuer's key identifier or signature rather than by its name alone), and a certificate whose key links it to none of them is refused rather than applied to the first record found (since v2.227). A CA still waiting for its certificate (external CSR), or holding a renewal request, is recognised by the key of its request and completed exactly as through its certificate upload (the request fulfilled, the replaced serial reported); a certificate for another CA that merely shares its subject creates a new CA. A renewed certificate imported onto a revoked record is not revoked: the revoked serial stays on the CRL, the record follows its new certificate. A CA certificate answering an intermediate request pending in the certificates list is created with that request's key. Ed25519 and Ed448 keys are accepted for certificates and, since v2.251, for CAs, through the CA import (`POST /api/v2/cas/import`), the certificate import with its key and **Import private key** on a certificate-only CA (see [EdDSA CAs](CA-Management#eddsa-cas-since-v2251)); before, they were refused for CAs. Since v2.227 the Smart Import encrypts private keys at rest like the other import paths. Re-importing when the new certificate comes without its key and the stored key is not that certificate's (a re-keyed certificate), the stored key is removed and the response says so (since v2.227). A CA whose key lives in an HSM is checked the same way against the HSM key's public key: a re-keyed certificate unbinds the HSM key, and the update is refused when the HSM cannot be reached. A stored key that cannot be read (corrupt, or encrypted with a key the instance no longer has) is not taken for another certificate's: the update is refused with that reason and the key is kept
- ✅ CA certificates (to CAs)
- Cross-certificates (since v2.247): a CA certificate with the subject and key of a CA already in UCM, under another issuer, never replaces that CA's certificate. On a self-signed root it is attached as a cross-certificate; on an intermediate the import answers 409 and offers **Attach as cross certificate** or **Replace** (API `cross_mode` = `auto`, `attach`, `replace` or `refuse`; the 409 carries `details.code = "cross_certificate_detected"`, `details.ca_id` and `details.options`). A root rollover (same issuer name, new key) replaces the certificate as a renewal does. Smart Import attaches one found next to a held root (`cross_certificate_attached`) or leaves it out (`cross_certificate_skipped`) and keeps the root whatever the file order. See [CA Management](CA-Management#cross-signed-ca-certificates-since-v2247)
- A CA waiting here for its certificate (external CSR, its key stored or in an HSM) is completed by the certificate signed elsewhere, found by its key even when the signer changed the subject (Smart Import since 3.10, [#504](https://github.com/NeySlim/ultimate-ca-manager/issues/504)); before, Smart Import created a second CA holding the certificate without its key. A CA completed in the same bundle as its parent is linked under that parent, and a parent proposed by the bundle gives one notice instead of the "Issuing CA not found" warning. See [CA Management](CA-Management#install-the-signed-certificate)
- ✅ CSRs (stored as pending requests on the CSRs page, with their private key when the file contains it; API option `import_csrs`, on by default). Since 2.243 this includes Windows and Intune requests (Basic Constraints `CA:FALSE` with a path length)

### What Is Refused (3.0)

- A certificate whose extensions cannot be read (an extension repeated or malformed): refused with a per-item error naming the extension, on every import path
- A CA whose RSA key is under 2048 bits, when it arrives with its private key (the same CA without its key is still imported, for chains); in a batch only that CA is skipped and named
- A CSR signed with SHA-1 or MD5: "CSR signed with an unsupported hash algorithm"
- In FIPS mode, a CA or certificate with an ML-DSA key unless the loaded FIPS module approves ML-DSA
- UCM cannot read an ML-DSA key from a PKCS#12 file yet: import post-quantum keys as PEM or DER
- Since 3.10, for a CA already held: a certificate of its key older than the one it holds, or of the same date under another serial number (`409` `later_certificate_held`), a certificate or key for an offline CA (`409` `ca_offline`), and a CA changed by another request meanwhile (`409` `ca_key_changed` or `ca_changed`). These are the answers of `POST /api/v2/cas/import` and `POST /api/v2/certificates/import` (with `update_existing`); Smart Import cancels the whole import with the reason. The certificate the CA already holds answers `200` **CA certificate already installed** on the two routes and changes nothing: only a `name`, `description` or, since 3.12, `tag` sent with it is applied, and none on an offline CA. See [CA Management](CA-Management#what-an-install-refuses-310)

A new certificate imported, or one completing a pending CSR, fires `certificate.imported`; an imported CA announces `ca.created`, and `ca.updated` when it replaces a CA's certificate (`POST /api/v2/cas/import` since 3.10), and an imported CSR `csr.submitted`. Replacing a certificate through `POST /api/v2/certificates/import` with a new serial fires the renewal event, so its deploy bindings, webhooks and HTTPS binding follow as after a renewal.

---

## Bulk Export

Export multiple certificates at once.

### Accessing Export

Open **Operations** › **Export**: **Export All Certificates** and **Export All CAs**, each as a **PEM Bundle** or a **P7B Bundle**, one line each with its **Download** button.

![Operations, Export](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/import-export.png)

**Bulk Actions** exports a selection: tick certificates or CAs (filtered by status and issuing CA, with a search) and choose Export. The page announces the number of certificates actually exported (`X-Exported-Count`); an unreadable row is skipped and named (`X-Skipped-Certificates`, `X-Skipped-CAs`).

### Export Formats

| Format | Contents | Use Case |
|--------|----------|----------|
| PEM Bundle | All certs in one file | General purpose |
| PKCS#7 (P7B) | Certificate bundle | Chain validation |

Bulk export never includes private keys. For DER, PKCS#12, or JKS (with private key), export certificates individually: see [Certificate Export](Certificate-Export). The Certificates page also exports its list as PEM, CSV or JSON.

---

## OPNsense Import

Special integration for OPNsense firewalls.

See: [Import from OPNsense](Import-OPNsense)

---

## Backup & Restore

For full system backup (all data, not just certificates):

See: [Backup & Restore](Backup-Restore)

---

## API Access

```bash
# Step 1: Analyze content (nothing is imported yet)
curl -X POST "https://ucm:8443/api/v2/import/analyze" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"content": "-----BEGIN CERTIFICATE-----\n...", "password": "optional"}'

# Step 2: Execute the import
curl -X POST "https://ucm:8443/api/v2/import/execute" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"content": "-----BEGIN CERTIFICATE-----\n...", "options": {"skip_duplicates": true}}'

# A ZIP, TAR or TAR.GZ goes in a part of its own, in base64 (3.12); same body for both steps
printf '{"parts": [{"name": "backup.zip", "archive": "%s"}]}' "$(base64 -w0 backup.zip)" > import.json
curl -X POST "https://ucm:8443/api/v2/import/analyze" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d @import.json

# Export certificate
curl -X GET "https://ucm:8443/api/v2/certificates/{id}/export?format=pem" \
  -H "X-API-Key: $UCM_API_KEY"

# Export with chain
curl -X GET "https://ucm:8443/api/v2/certificates/{id}/export?format=pem&include_chain=true" \
  -H "X-API-Key: $UCM_API_KEY"

# Bulk export (all certificates, PEM or P7B)
curl -X GET "https://ucm:8443/api/v2/certificates/export?format=pem" \
  -H "X-API-Key: $UCM_API_KEY"

# Export of selected certificates
curl -X POST "https://ucm:8443/api/v2/certificates/bulk/export" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ids": [1, 2, 3], "format": "pem"}'
```

An export that carries a private key is a POST with a JSON body: a GET asking for a key answers `400` (see [Certificate Export](Certificate-Export)).

---

## Tips

1. **Password protection**: always use strong passwords for PKCS#12 exports
2. **Chain inclusion**: include the CA chain for easier deployment
3. **Backups**: for a full copy of the data, use [Backup & Restore](Backup-Restore), not exports
4. **Format selection**: match the format to the destination system

---

[← Back to Home](Home)
