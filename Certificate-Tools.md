# Certificate Toolbox (UCM v2.107)

A comprehensive suite of tools for working with certificates and keys.

## SSL Checker

Analyze certificates from any remote server.

### Usage
1. Navigate to **Toolbox** > **SSL Checker**
2. Enter hostname (e.g., `example.com`)
3. Enter port (default: 443)
4. Click **Check**

### Results Include
- Certificate chain visualization
- Validity dates and remaining days
- Subject and issuer information
- SANs (Subject Alternative Names)
- Key type and size
- Signature algorithm
- Chain trust validation
- Expiration warnings

### API
```bash
curl -X POST "https://ucm:8443/api/v2/tools/ssl-check" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"host": "example.com", "port": 443}'
```

---

## CSR Decoder

Parse and display CSR (Certificate Signing Request) contents.

### Usage
1. Navigate to **Toolbox** > **CSR Decoder**
2. Paste CSR in PEM format
3. Click **Decode**

### Shows
- Subject DN components
- Public key algorithm and size
- Requested SANs
- Signature algorithm
- Attributes and extensions

### API
```bash
curl -X POST "https://ucm:8443/api/v2/tools/decode-csr" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"csr": "-----BEGIN CERTIFICATE REQUEST-----\n..."}'
```

---

## Certificate Decoder

Parse and display certificate contents.

### Usage
1. Navigate to **Toolbox** > **Cert Decoder**
2. Paste certificate in PEM format
3. Click **Decode**

### Shows
- Subject and Issuer DN
- Serial number
- Validity period
- Public key details
- Key usage and extended key usage
- SANs
- Basic constraints
- CRL Distribution Points
- OCSP URLs
- Authority/Subject Key Identifiers

### API
```bash
curl -X POST "https://ucm:8443/api/v2/tools/decode-cert" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"certificate": "-----BEGIN CERTIFICATE-----\n..."}'
```

---

## Key Matcher

Verify that a certificate matches its private key.

### Usage
1. Navigate to **Toolbox** > **Key Matcher**
2. Paste certificate in PEM format
3. Paste private key in PEM format
4. Click **Verify**

### Result
- ✅ **Match** - Certificate and key form a valid pair
- ❌ **No Match** - Certificate was not issued for this key

### How It Works
Compares the public key embedded in the certificate with the public key derived from the private key.

### API
```bash
curl -X POST "https://ucm:8443/api/v2/tools/verify-key-pair" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "certificate": "-----BEGIN CERTIFICATE-----\n...",
    "private_key": "-----BEGIN PRIVATE KEY-----\n..."
  }'
```

---

## SSL Converter

Convert certificates and keys between formats.

### Supported Conversions

| From | To |
|------|-----|
| PEM | DER |
| DER | PEM |
| PEM | PKCS#12 (PFX) |
| PKCS#12 | PEM |
| PEM | PKCS#7 |
| PKCS#7 | PEM |
| PEM | JKS |
| JKS | PEM |
| PKCS#12 | JKS |
| JKS | PKCS#12 |

### Usage
1. Navigate to **Toolbox** > **SSL Converter**
2. Select source format
3. Upload or paste input
4. Select target format
5. Enter password (for PKCS#12 or JKS)
6. Click **Convert**
7. Download result

> **Note:** JKS conversion requires a private key and a password. The password protects the resulting keystore.

### API
```bash
curl -X POST "https://ucm:8443/api/v2/tools/convert" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "input": "-----BEGIN CERTIFICATE-----\n...",
    "from_format": "pem",
    "to_format": "der"
  }'
```

---

## CSR Generator

Generate new CSRs for external CA signing.

### Usage
1. Navigate to **Toolbox** > **CSR Generator**
2. Fill subject fields (CN, O, OU, etc.)
3. Add SANs if needed
4. Select key type and size
5. Click **Generate**
6. Download CSR and private key

### Tip
Keep the private key secure! It's only shown once.

---

[← Back to Home](Home)
