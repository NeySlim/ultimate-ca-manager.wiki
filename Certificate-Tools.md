# Certificate Tools

**Version:** 3.7

Five tools for working with certificates and keys: SSL Checker, CSR Decoder, Certificate Decoder, Key Matcher and SSL Converter. The page is **Certificate Tools** (`/tools`), in the **PKI** group of the **Modules** menu or through the search (Ctrl K), and is available to every signed-in user; the SSL Checker is shown only to holders of `admin:system`.

![Certificate Tools, Certificate Decoder](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/certificate-tools.png)

## Page layout

The table of contents on the left lists the five tools; the chosen tool shows in its frame, one at a time. Its button runs it on the line under the fields, which then says the outcome, and the details follow below; nothing is saved. A PEM field also reads a file with **Choose a file...** under it. Choosing another tool clears the result of the previous one, and a link to `/tools?tab=<tool>` (`ssl-checker`, `csr-decoder`, `cert-decoder`, `key-matcher`, `converter`) opens that tool.

## SSL Checker

Fetch and inspect the certificate a remote TLS server presents.

### Usage
1. Open **Certificate Tools** and choose **SSL Checker**
2. Enter the **Hostname** (e.g., `example.com`)
3. Enter the port (default: 443)
4. Click **Check SSL**

### Results Include
- The server certificate (subject, issuer, SANs, validity dates and remaining days, key type and size, signature algorithm) and the chain the server presented, in issuance order, which can be saved or imported
- Negotiated TLS version and cipher
- Issues found: expired or not yet valid, hostname not in the DNS SANs (compared case-sensitively; an IP target is always reported as a mismatch), self-signed, expiring within 30 days

The checker connects without verifying the chain (it must be able to show invalid certificates), so it does **not** tell you whether the chain is trusted.

### Network reach
The request is made **from the UCM server**. Private (RFC 1918) targets are allowed; loopback, unspecified, cloud metadata, link-local and multicast addresses are refused. Host names listed in the `SSRF_ALLOWED_DOMAINS` environment variable (comma-separated) may also be loopback or link-local, never cloud metadata. Only holders of `admin:system` can run the checker, and it can make UCM open a TLS connection to an internal `host:port`.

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
1. Open **Certificate Tools** and choose **CSR Decoder**
2. Paste the CSR in the **CSR (PEM or DER)** field, or choose a `.pem`, `.csr` or `.der` file
3. Click **Decode CSR**

### Shows
- Subject DN components
- Public key algorithm and size (a post-quantum key is named with its NIST security level, e.g. ML-DSA-65 (level 3), without a size in bits)
- Requested SANs
- Signature algorithm
- Whether the request's signature is valid (a request whose signature does not verify is decoded with a warning)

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

Parse and display certificate contents. The screen takes a PEM or DER certificate; the API also reads PKCS#7 (.p7b/.p7c) and passwordless PKCS#12 (.p12/.pfx).

### Usage
1. Open **Certificate Tools** and choose **Certificate Decoder**
2. Paste the certificate in the **Certificate (PEM or DER)** field, or choose a `.pem`, `.crt`, `.cer` or `.der` file
3. Click **Decode Certificate**

### Supported Formats
- **PEM**: standard base64-encoded certificate
- **DER**: binary-encoded certificate (detected by content, not extension)
- **PKCS7/P7B** (API, or pasted PEM): certificate bundles; returns the first certificate and the chain
- **PKCS12/PFX** (API): containers without password; returns the certificate and the chain

### Shows
- Subject and Issuer DN
- Serial number
- Validity period
- Public key details
- Key usage and extended key usage
- SANs
- Basic constraints
- Authority/Subject Key Identifiers
- SHA-1 and SHA-256 fingerprints
- Chain certificates (when decoding PKCS7/PKCS12 bundles)

CRL Distribution Points, Authority Information Access and certificate policies are not shown: open the certificate in UCM, or use `openssl x509 -text`.

### API
```bash
curl -X POST "https://ucm:8443/api/v2/tools/decode-cert" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pem": "-----BEGIN CERTIFICATE-----\n..."}'
```

---

## Key Matcher

Verify that a certificate, a CSR and a private key belong together: give any two or all three. The private key is sent to the UCM server for the comparison.

### Usage
1. Open **Certificate Tools** and choose **Key Matcher**
2. Fill at least two of **Certificate (optional)**, **Private Key (optional)** and **CSR (optional)** (PEM, or a file)
3. Give **Key Password (if encrypted)** for an encrypted key
4. Click **Match Keys**

### Result
- **All Items Match!**: the items share one public key
- **Mismatch Detected**: the result counts the matches and mismatches

### How It Works
Compares the public key embedded in the certificate and the CSR with the public key derived from the private key. ML-DSA keys are compared too; an ML-DSA private key must carry its seed, a key file holding only the expanded form is refused.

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

JKS is an output format only; it is refused when UCM runs in FIPS mode. UCM cannot yet write an ML-DSA key into PKCS#12 or JKS: convert it to PEM.

### Usage
1. Open **Certificate Tools** and choose **SSL Converter**
2. Paste the input or choose a file in **Input (any format)**: it is detected (PEM, DER, CRT, CER, P12/PFX, P7B, KEY, CSR)
3. Give **Input Password** when it shows: for a PKCS#12 file, an encrypted PEM or an encrypted separate key
4. Select the **Output Format**
5. For PKCS#12 or JKS, enter the output password, and add the private key and the CA chain when the input does not carry them; for PKCS#7, add the chain if needed
6. Click **Convert**, then download the result

> **Note:** PKCS#12 and JKS outputs require a certificate, a private key and a password (8 to 256 characters), which protects the resulting file.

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

The input format is detected from the content; binary input is sent as `BASE64:` followed by the base64 of the file. `output_format` is one of `pem`, `der`, `pkcs12`, `pkcs7`, `jks`. Optional fields: `password` (to open an encrypted input), `output_password` (protects the output: a PKCS#12 or JKS file, or the private key of a PEM output, written as encrypted PKCS#8; `pkcs12_password` is still accepted under its older name), `private_key` and `chain` (PEM, added to the output). A DER output that would carry a key refuses `output_password` with `400`.

---

## Generating a CSR

There is no CSR generator among the Certificate Tools. To create a CSR (and its private key) inside UCM, use the **CSRs** page (Modules, PKI); see [Certificate Operations](Certificate-Operations).

---

[← Back to Home](Home)
