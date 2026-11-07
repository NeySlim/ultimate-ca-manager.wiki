# Trust Store
Manage trusted root and intermediate CA certificates.

## Overview

The Trust Store is a catalogue of external CA certificates (roots and intermediates) kept next to the CAs UCM manages. UCM uses it to:
- Complete the issuer chain and trust anchor shown on a certificate's detail
- Add missing issuers when it builds the chain of an exported certificate

Smart Import also reads it to qualify the chain of what it analyses. Nothing else reads it. In particular it is **not** used for mTLS client authentication (that uses the **Trusted Certificate Authority** chosen in the mTLS settings, see [MTLS-Authentication](MTLS-Authentication)), nor by the SSL Checker, the OCSP responder, or LDAP, SMTP and other outgoing connections.

## Accessing Trust Store

Navigate to **Tools & Data → Trust Store**. Viewing needs `read:truststore` (every built-in role); adding, importing and syncing need `write:truststore` (Admin and Operator).

## Adding Certificates

### From managed CAs
1. Click **Add**
2. Pick CAs managed by UCM (**Add from Managed CAs**)

### From the system store
**Sync from System** adds the operating system's trusted roots.

### External certificates (API)
An external certificate is added with `POST /api/v2/truststore` (name, PEM, purpose, description) or a PEM or DER file with `POST /api/v2/truststore/import`. The page's **Import** button opens Smart Import, which creates CAs and certificates, not trust store entries.

## Trust Store Contents

### System Roots
Imported from the operating system CA bundle with **Sync** (up to 1000 certificates; most systems hold about 150). Sync reads `/etc/ssl/certs/ca-certificates.crt`; when that file does not exist on the host, Sync fails with a not-found error.

### Custom Roots
User-imported root CA certificates.

### Intermediate CAs
User-imported intermediate certificates.

### Internal CAs
CAs managed in UCM are added with **Add from Managed CAs**.

## Certificate Details

Click any certificate to view:
- Subject and Issuer
- Validity period
- Fingerprints (SHA-1, SHA-256)
- Key information

## Managing Trust

### Delete
Remove a certificate from the trust store.

### Bulk removal (v2.238+)
Select several rows and use **Delete selected**, for instance the system CAs filtered as expired. Only the rows the current filters show are removed. API: `POST /api/v2/truststore/bulk/delete` with `{"ids": [...]}` (100 per request, `delete:truststore`).

### Export
Download one certificate in PEM format, or the whole store with **Export bundle** (`GET /api/v2/truststore/export?format=pem|p7b&purpose=root_ca|intermediate_ca|system|all`).

## Chain Status

The trust status shown on a certificate is a lookup, not a validation: UCM looks for the issuer by subject name among its managed CAs and the trust store entries. It does not check signatures along the path, and it does not check revocation (CRL or OCSP) of trust store entries.

## API Access

```bash
# List trusted certificates
curl -X GET "https://ucm:8443/api/v2/truststore" \
  -H "X-API-Key: $UCM_API_KEY"

# Add trusted certificate (name and certificate_pem are required)
curl -X POST "https://ucm:8443/api/v2/truststore" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "External Root CA",
    "certificate_pem": "-----BEGIN CERTIFICATE-----\n...",
    "purpose": "root_ca",
    "description": "Partner root"
  }'

# Import a PEM or DER file
curl -X POST "https://ucm:8443/api/v2/truststore/import" \
  -H "X-API-Key: $UCM_API_KEY" \
  -F "file=@partner-root.der"

# Delete trusted certificate
curl -X DELETE "https://ucm:8443/api/v2/truststore/{id}" \
  -H "X-API-Key: $UCM_API_KEY"
```

## Use Cases

### Complete exported chains
Import the external root or intermediate that issued certificates you manage in UCM (for example a CA imported without its parent), so certificate details and exported chains include it.

### Inventory of trusted roots
Keep a reviewed list of the external CAs your organization relies on, and export it as a PEM or PKCS#7 bundle for distribution.

`purpose` is one of `root_ca`, `intermediate_ca`, `system`, `custom`, `code_signing`, `email`. It is a label for filtering and export; it does not change how UCM uses the certificate.

---

[← Back to Home](Home) | [Security →](Security)
