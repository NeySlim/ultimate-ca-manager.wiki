# Trust Store (UCM v2.50)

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

### From URL
1. Click **Import from URL**
2. Enter URL to certificate
3. Click **Fetch and Import**

## Trust Store Contents

### System Roots
Operating system CA bundle (read-only).

### Custom Roots
User-imported root CA certificates.

### Intermediate CAs
User-imported intermediate certificates.

### Internal CAs
CAs created in UCM are automatically trusted.

## Certificate Details

Click any certificate to view:
- Subject and Issuer
- Validity period
- Fingerprints (SHA-1, SHA-256)
- Key information
- Extensions
- Chain path (if intermediate)

## Managing Trust

### Disable Trust
Toggle the trust status to temporarily untrust a certificate without deleting it.

### Delete
Remove a certificate from the trust store.

### Export
Download certificate in PEM format.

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
curl -X GET "https://ucm:8443/api/v2/trust-store" \
  -H "Authorization: Bearer $TOKEN"

# Add trusted certificate
curl -X POST "https://ucm:8443/api/v2/trust-store" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "certificate": "-----BEGIN CERTIFICATE-----\n...",
    "description": "External Root CA"
  }'

# Delete trusted certificate
curl -X DELETE "https://ucm:8443/api/v2/trust-store/{id}" \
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
