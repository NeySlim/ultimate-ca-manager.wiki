# Trust Store
Manage trusted root and intermediate CA certificates.

## Overview

The Trust Store contains certificates that UCM trusts for:
- Validating certificate chains
- mTLS client authentication
- SSL Checker chain verification
- OCSP response signing validation

## Accessing Trust Store

Navigate to **Trust Store** in the sidebar.

## Adding Certificates

### Manual Import
1. Click **Import Certificate**
2. Paste certificate in PEM format
3. Add optional description
4. Click **Import**

### From File
1. Click **Import from File**
2. Select PEM or DER file
3. Click **Upload**

## Trust Store Contents

### System Roots
Imported from the operating system CA bundle with **Sync** (up to 1000 certificates; most systems hold about 150).

### Custom Roots
User-imported root CA certificates.

### Intermediate CAs
User-imported intermediate certificates.

### Internal CAs
CAs managed in UCM are added with **Add from managed CAs**.

## Certificate Details

Click any certificate to view:
- Subject and Issuer
- Validity period
- Fingerprints (SHA-1, SHA-256)
- Key information
- Extensions
- Chain path (if intermediate)

## Managing Trust

### Delete
Remove a certificate from the trust store.

### Bulk removal (v2.238+)
Select several rows and use **Delete selected**, for instance the system CAs filtered as expired. Only the rows the current filters show are removed. API: `POST /api/v2/truststore/bulk/delete` with `{"ids": [...]}` (100 per request, `delete:truststore`).

### Export
Download one certificate in PEM format, or the whole store with **Export bundle** (`GET /api/v2/truststore/export?format=pem|p7b&purpose=root_ca|intermediate_ca|system|all`).

## Chain Validation

When UCM validates a certificate chain:
1. Checks if leaf certificate is signed by a trusted CA
2. Follows issuer chain up to root
3. Verifies all certificates in chain are trusted
4. Checks validity dates
5. Checks revocation status (if CRL/OCSP configured)

## API Access

```bash
# List trusted certificates
curl -X GET "https://ucm:8443/api/v2/truststore" \
  -H "Authorization: Bearer $TOKEN"

# Add trusted certificate
curl -X POST "https://ucm:8443/api/v2/truststore" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "certificate": "-----BEGIN CERTIFICATE-----\n...",
    "description": "External Root CA"
  }'

# Delete trusted certificate
curl -X DELETE "https://ucm:8443/api/v2/truststore/{id}" \
  -H "Authorization: Bearer $TOKEN"
```

## Use Cases

### mTLS Authentication
Import client CA certificates that should be trusted for mutual TLS authentication.

### Cross-signing
Import external CA certificates to validate cross-signed certificate chains.

### External Services
Import CA certificates used by external services (LDAP, SMTP, etc.).

---

[← Back to Home](Home) | [Security →](Security)
