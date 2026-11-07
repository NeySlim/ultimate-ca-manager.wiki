# Import & Export
Comprehensive certificate and data import/export capabilities.

## Smart Import

UCM's intelligent import system automatically detects and processes various certificate formats.

### Accessing Import

Navigate to **Operations** > **Import** tab. The Operations page is shown to administrators only; the import API itself needs `write:certificates` (plus `write:cas` when the content holds CA certificates).

### Supported Formats

| Format | Extension | Description |
|--------|-----------|-------------|
| PEM | .pem, .crt, .cer | Base64 encoded, most common |
| DER | .der, .cer | Binary format |
| PKCS#12 | .pfx, .p12 | Certificate + private key |
| PKCS#7 | .p7b, .p7c | Certificate chain without private key |

### Import Process

1. Click **Import** or drag-and-drop files
2. UCM automatically detects format
3. Review detected certificates
4. Choose what to import (CAs, certificates, keys, CSRs) and whether to skip duplicates
5. Click **Import**

### Chain Detection

UCM automatically:
- Identifies certificate chains
- Orders certificates correctly
- Links to existing CAs if matching
- Completes a pending CSR whose public key is the certificate's (since v2.225): the CSR record receives the certificate and keeps its private key, instead of a separate keyless record being created. This is the return path of a CSR generated in UCM and signed by an external CA — see [Certificate Operations](Certificate-Operations#for-a-certificate-from-an-external-ca-since-v2225)

### What Gets Imported

- ✅ Certificates (to Certificates; the trust store is filled from its own page)
- ✅ Private keys (to Certificates), refused since v2.227 when the key in the file is not the certificate's own; RSA, EC, DSA, Ed25519 and Ed448 keys are accepted (Ed keys since v2.227)
- Re-importing a certificate or CA that already exists through the certificate import (`POST /api/v2/certificates/import`) updates it in place; Smart Import skips the duplicate (default) or adds a new row. The record is found by subject (CAs) or subject and issuer (certificates); when several records share them, the one holding the certificate's key is updated (for a cross-signed CA, the one whose certificate has the same issuer, told by the issuer's key identifier or signature rather than by its name alone), and a certificate whose key links it to none of them is refused rather than applied to the first record found (since v2.227). A CA still waiting for its certificate (external CSR), or holding a renewal request, is recognised by the key of its request and completed exactly as through its certificate upload (the request fulfilled, the replaced serial reported); a certificate for another CA that merely shares its subject creates a new CA. A renewed certificate imported onto a revoked record is not revoked: the revoked serial stays on the CRL, the record follows its new certificate. A CA certificate answering an intermediate request pending in the certificates list is created with that request's key. Ed25519 and Ed448 keys are accepted for certificates and, since v2.251, for CAs, through the CA import (`POST /api/v2/cas/import`), the certificate import with its key and **Import private key** on a certificate-only CA (see [EdDSA CAs](CA-Management#eddsa-cas-since-v2251)); before, they were refused for CAs. Since v2.227 the Smart Import encrypts private keys at rest like the other import paths. Re-importing when the new certificate comes without its key and the stored key is not that certificate's (a re-keyed certificate), the stored key is removed and the response says so (since v2.227). A CA whose key lives in an HSM is checked the same way against the HSM key's public key: a re-keyed certificate unbinds the HSM key, and the update is refused when the HSM cannot be reached. A stored key that cannot be read (corrupt, or encrypted with a key the instance no longer has) is not taken for another certificate's: the update is refused with that reason and the key is kept
- ✅ CA certificates (to CAs)
- Cross-certificates (since v2.247): a CA certificate with the subject and key of a CA already in UCM, under another issuer, never replaces that CA's certificate. On a self-signed root it is attached as a cross-certificate; on an intermediate the import answers 409 and offers **Attach as cross certificate** or **Replace** (API `cross_mode` = `auto`, `attach`, `replace` or `refuse`; the 409 carries `details.code = "cross_certificate_detected"`, `details.ca_id` and `details.options`). A root rollover (same issuer name, new key) replaces the certificate as a renewal does. Smart Import attaches one found next to a held root (`cross_certificate_attached`) or leaves it out (`cross_certificate_skipped`) and keeps the root whatever the file order. See [CA Management](CA-Management#cross-signed-ca-certificates-since-v2247)
- ✅ CSRs (stored as pending requests on the CSRs page, with their private key when the file contains it; API option `import_csrs`, on by default). Since 2.243 this includes Windows and Intune requests (Basic Constraints `CA:FALSE` with a path length)

---

## Bulk Export

Export multiple certificates at once.

### Accessing Export

Navigate to **Operations** > **Export** tab.

### Export Formats

| Format | Contents | Use Case |
|--------|----------|----------|
| PEM Bundle | All certs in one file | General purpose |
| PKCS#7 (P7B) | Certificate bundle | Chain validation |

Bulk export never includes private keys. For DER, PKCS#12, or JKS (with private key), export certificates individually — see [Certificate Export](Certificate-Export).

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

# Export certificate
curl -X GET "https://ucm:8443/api/v2/certificates/{id}/export?format=pem" \
  -H "X-API-Key: $UCM_API_KEY"

# Export with chain
curl -X GET "https://ucm:8443/api/v2/certificates/{id}/export?format=pem&include_chain=true" \
  -H "X-API-Key: $UCM_API_KEY"

# Bulk export (all certificates, PEM or P7B)
curl -X GET "https://ucm:8443/api/v2/certificates/export?format=pem" \
  -H "X-API-Key: $UCM_API_KEY"
```

---

## Tips

1. **Password protection** - Always use strong passwords for PKCS#12 exports
2. **Chain inclusion** - Include CA chain for easier deployment
3. **Regular exports** - Schedule periodic exports for backup
4. **Format selection** - Match format to destination system requirements

---

[← Back to Home](Home)
