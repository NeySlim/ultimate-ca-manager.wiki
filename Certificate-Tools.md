# Certificate Tools

Five tools for working with certificates and keys: SSL Checker, CSR Decoder, Certificate Decoder, Key Matcher and SSL Converter. They are under **Tools & Data → Certificate Tools** and are available to every signed-in user.

## SSL Checker

Fetch and inspect the certificate a remote TLS server presents.

### Usage
1. Navigate to **Tools & Data** > **Certificate Tools** > **SSL Checker**
2. Enter hostname (e.g., `example.com`)
3. Enter port (default: 443)
4. Click **Check SSL**

### Results Include
- The server (leaf) certificate only: subject, issuer, SANs, validity dates and remaining days, key type and size, signature algorithm
- Negotiated TLS version and cipher
- Issues found: expired or not yet valid, hostname not in the DNS SANs (compared case-sensitively; an IP target is always reported as a mismatch), self-signed, expiring within 30 days

The checker connects without verifying the chain (it must be able to show invalid certificates), so it does **not** tell you whether the chain is trusted.

### Network reach
The request is made **from the UCM server**. Private (RFC 1918) and loopback targets are allowed, because checking your own infrastructure is the main use; only link-local and multicast addresses are refused. Host names listed in the `SSRF_ALLOWED_DOMAINS` environment variable (comma-separated) skip the check. Any signed-in user can therefore make UCM open a TLS connection to an internal `host:port`: keep this in mind when granting accounts.

### API
```bash
curl -X POST "https://ucm:8443/api/v2/tools/check-ssl" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"hostname": "example.com", "port": 443}'
```

---

## CSR Decoder

Parse and display CSR (Certificate Signing Request) contents.

### Usage
1. Navigate to **Tools & Data** > **Certificate Tools** > **CSR Decoder**
2. Paste CSR in PEM format
3. Click **Decode**

### Shows
- Subject DN components
- Public key algorithm and size
- Requested SANs
- Signature algorithm

Other attributes and extensions of the request are not shown.

### API
```bash
curl -X POST "https://ucm:8443/api/v2/tools/decode-csr" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pem": "-----BEGIN CERTIFICATE REQUEST-----\n..."}'
```

---

## Certificate Decoder

Parse and display certificate contents. Supports PEM, DER, PKCS7 (.p7b/.p7c), and passwordless PKCS12 (.p12/.pfx) files. *(v2.111: added PKCS7/PKCS12 support)*

### Usage
1. Navigate to **Tools & Data** > **Certificate Tools** > **Certificate Decoder**
2. Paste certificate PEM or upload a file (PEM, DER, P7B, P12)
3. Click **Decode**

### Supported Formats
- **PEM** — Standard base64-encoded certificate
- **DER** — Binary-encoded certificate (auto-detected by content, not extension)
- **PKCS7/P7B** — Certificate bundles (DER or PEM); returns first cert + chain
- **PKCS12/PFX** — Certificate containers without password; returns cert + chain

### Shows
- Subject and Issuer DN
- Serial number
- Validity period
- Public key details
- Key usage and extended key usage
- SANs
- Basic constraints
- Authority/Subject Key Identifiers
- Chain certificates (when decoding PKCS7/PKCS12 bundles)

### API
```bash
curl -X POST "https://ucm:8443/api/v2/tools/decode-cert" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pem": "-----BEGIN CERTIFICATE-----\n..."}'
```

---

## Key Matcher

Verify that a certificate (or CSR) matches a private key. The private key is sent to the UCM server for the comparison.

### Usage
1. Navigate to **Tools & Data** > **Certificate Tools** > **Key Matcher**
2. Paste certificate in PEM format
3. Paste private key in PEM format
4. Click **Match Keys**

### Result
- ✅ **Match** - Certificate and key form a valid pair
- ❌ **No Match** - Certificate was not issued for this key

### How It Works
Compares the public key embedded in the certificate with the public key derived from the private key.

### API
```bash
curl -X POST "https://ucm:8443/api/v2/tools/match-keys" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "certificate": "-----BEGIN CERTIFICATE-----\n...",
    "private_key": "-----BEGIN PRIVATE KEY-----\n..."
  }'
```

The body also accepts `csr` (to match a CSR instead of a certificate) and `password` (for an encrypted private key).

---

## SSL Converter

Convert certificates and keys between formats.

### Supported Conversions

| Input (auto-detected) | Output |
|------|-----|
| PEM, DER, PKCS#12 (PFX), PKCS#7 | PEM, DER, PKCS#12 (PFX), PKCS#7, JKS |

JKS is an output format only; it is refused when UCM runs in FIPS mode.

### Usage
1. Navigate to **Tools & Data** > **Certificate Tools** > **SSL Converter**
2. Upload or paste the input (any format: it is detected)
3. Select target format
4. Enter password (for PKCS#12 or JKS)
6. Click **Convert**
7. Download result

> **Note:** JKS conversion requires a private key and a password. The password protects the resulting keystore.

### API
```bash
curl -X POST "https://ucm:8443/api/v2/tools/convert" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "pem": "-----BEGIN CERTIFICATE-----\n...",
    "output_format": "der"
  }'
```

The input format is detected from the content; binary input is sent as `BASE64:` followed by the base64 of the file. `output_format` is one of `pem`, `der`, `pkcs12`, `pkcs7`, `jks`. Optional fields: `password` (to open an encrypted input), `pkcs12_password` (protects a PKCS#12 or JKS output), `private_key` and `chain` (PEM, added to the output).

---

## Generating a CSR

There is no CSR generator among the Certificate Tools. To create a CSR (and its private key) inside UCM, use the **CSRs** page; see [Certificate Operations](Certificate-Operations).

---

[← Back to Home](Home)
