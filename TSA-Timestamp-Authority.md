# TSA — Time Stamp Authority (RFC 3161)

UCM includes a built-in Time Stamp Authority (TSA) implementing [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161). TSA provides trusted timestamps that cryptographically prove a document, hash, or digital signature existed at a specific point in time.

## Use Cases

- **Code Signing** — Ensure signed software remains trusted after the signing certificate expires
- **Legal Compliance** — Prove documents existed before a deadline (e-invoicing, contracts)
- **Long-Term Archival** — Timestamp records for regulatory retention requirements
- **Audit Trails** — Prove log entries or evidence were not backdated

## Configuration

Navigate to **Protocols → TSA** in the UCM web interface. The page requires `read:settings`; changing the configuration requires `write:settings`, and the one-click signer issuance below requires both `write:settings` and `write:certificates`.

### Settings

| Setting | Description |
|---------|-------------|
| **Enable TSA** | Toggle the TSA endpoint on/off |
| **Signing CA** | The CA whose private key signs timestamp tokens |
| **Signing certificate** (since v2.217) | What signs the tokens: the CA certificate (historical default) or a **dedicated end-entity certificate** picked from issued certificates. Only certificates whose private key UCM holds and that carry the `timeStamping` EKU are offered |
| **Policy OID** | Object Identifier included in every timestamp response. The default `1.2.3.4.1` is a placeholder: replace it with an OID under your organization's own arc. A request that names a policy gets that policy in its token |
| **Require dedicated timestamping certificate** | Opt-in (since v2.204, off by default): refuse to sign timestamps with a CA certificate — a dedicated end-entity signer with a critical, exclusive `timeStamping` EKU (RFC 3161 §2.3) is then mandatory |

### Dedicated signing certificate (since v2.217)

Pointing the signer at a dedicated end-entity certificate is the RFC 3161 §2.3 recommendation and keeps the CA private key out of the public `/tsa` endpoint entirely:

- the signer is resolved by refid at signing time, so an in-place renewal is followed automatically;
- an expired, revoked or undecryptable signer fails requests with 503 and an explicit log line, and never falls back to the CA certificate: the signer is an ordinary UCM certificate covered by the standard expiry alerts and auto-renewal;
- when the client asks for certificates (`certReq`), the token embeds the signer's issuer chain so strict verifiers can build a path;
- the **Require dedicated timestamping certificate** toggle is only operable once a usable dedicated signer is saved.

Note: for a *strict* verifier (`openssl ts -verify`) the signer must carry a **critical, exclusive** `timeStamping` EKU and a key usage limited to digitalSignature. Certificates issued through the regular UCM form do not set the EKU critical; use the one-click issuance below for the strict shape. The candidates picker reports whether a certificate meets it.

### One-click signer issuance (since v2.218)

The TSA page (Signing certificate section) has a **Generate a signing certificate** action that issues an end-entity certificate purpose-built for RFC 3161 timestamping: `BasicConstraints` CA:FALSE, `KeyUsage` digitalSignature only (critical), and a **critical, exclusive** `timeStamping` EKU. This is the shape strict verifiers require and the one the regular issue form cannot produce.

- Issued from the configured TSA CA by default (RSA 3072, 397 days, clamped to the CA's own expiry); common name, validity and key type are configurable in the dialog.
- Since v2.251 it is signed with the CA certificate's own hash when that is SHA-384 or SHA-512, else the digest matching the CA key, instead of SHA-256 by default; a digest the [issuance policies](Approval-Workflows) forbid yields to the closest stronger one they allow.
- An Ed25519 or Ed448 CA (since v2.251) can issue this signer, but cannot sign timestamps itself: without a dedicated signer, choosing it as the TSA CA answers 400.
- The private key is stored encrypted in UCM.
- When no usable dedicated signer is configured yet, the new certificate is selected automatically; an already-healthy signer is never swapped without an explicit request.
- The certificate is an ordinary UCM certificate with source `manual`: in-place renewal keeps the critical exclusive EKU and expiry alerts apply, but the auto-renewal scheduler only covers it if `manual` is added to the renewal sources (Settings > Auto-Renewal). The dialog says so.

### Dashboard visibility (since v2.218)

The System Health widget has a **TSA** badge (disabled, signing with the CA certificate, or dedicated signer; amber within 30 days of the signer's expiry, grey when the signer is unusable and `/tsa` returns 503), and the Next Expirations widget tags the configured dedicated signer with a "TSA signer" chip.

### Signing CA Recommendations

- Use a **dedicated sub-CA** for timestamping rather than your root CA
- The CA certificate should include the **id-kp-timeStamping** Extended Key Usage (OID `1.3.6.1.5.5.7.3.8`)
- Ensure the CA has **long validity** — timestamps must remain verifiable for years or decades
- **Enable "require dedicated timestamping certificate"** where possible: `/tsa` is a public endpoint (as RFC 3161 requires), so signing responses with a CA certificate turns the CA private key into an anonymous signing oracle over caller-supplied content. Signing with a CA certificate remains the default for compatibility with pre-2.200 deployments (with a startup warning); the opt-in makes it a hard refusal

## Endpoint

| Property | Value |
|----------|-------|
| **URL** | `https://<server>:8443/tsa` (HTTPS only: the plain HTTP protocol port 8080 does not serve `/tsa`) |
| **Method** | POST |
| **Content-Type** | `application/timestamp-query` (`application/octet-stream` is also accepted); request body up to 64 KiB |
| **Response Type** | `application/timestamp-reply` |
| **Authentication** | None (public endpoint) |

## Usage Examples

### OpenSSL — Timestamp a File

```bash
# 1. Create a timestamp request
openssl ts -query -data file.txt -sha256 -no_nonce -out request.tsq

# 2. Send request to TSA
curl -s -H "Content-Type: application/timestamp-query" \
  --data-binary @request.tsq \
  https://your-server:8443/tsa -o response.tsr

# 3. Verify the timestamp
openssl ts -verify -data file.txt -in response.tsr \
  -CAfile ca-chain.pem
```

### Code Signing (osslsigncode)

```bash
osslsigncode sign -certs cert.pem -key key.pem \
  -ts https://your-server:8443/tsa \
  -in app.exe -out app-signed.exe
```

### Code Signing (Windows signtool)

```cmd
signtool sign /fd SHA256 /tr https://your-server:8443/tsa ^
  /td SHA256 /f cert.pfx app.exe
```

### Detached Timestamp of Any File (e.g. a PDF)

This produces a separate `.tsr` token over the file's hash; it does not embed a timestamp inside the PDF.

```bash
openssl ts -query -data document.pdf -sha256 -cert \
  -out document.tsq

curl -s -H "Content-Type: application/timestamp-query" \
  --data-binary @document.tsq \
  https://your-server:8443/tsa -o document.tsr
```

## Protocol Details

The TSA endpoint accepts an ASN.1 DER-encoded `TimeStampReq` (RFC 3161 §2.4.1) and returns a `TimeStampResp`:

- **Supported hash algorithms**: SHA-256, SHA-384, SHA-512 (SHA-1 requests are rejected)
- **Nonce**: Optional — included in response if present in request
- **Certificate inclusion**: Signing certificate is included in the response when `certReq` is set
- **Serial numbers**: Random and unique per response (not sequential)
- **Accuracy**: No accuracy field is included; the token time is the server clock, so keep it synchronized (NTP)

## API Endpoints

### GET /api/v2/tsa/config

Returns the current TSA configuration.

**Permission**: `read:settings`

```json
{
  "data": {
    "enabled": true,
    "ca_refid": "tsa-ca",
    "ca_id": 5,
    "ca_name": "TSA Signing CA",
    "policy_oid": "1.2.3.4.1",
    "require_dedicated_cert": false
  }
}
```

### PATCH /api/v2/tsa/config

Update TSA configuration.

**Permission**: `write:settings`

```json
{
  "enabled": true,
  "ca_refid": "tsa-ca",
  "policy_oid": "1.3.6.1.4.1.<your-PEN>.1",
  "require_dedicated_cert": true
}
```

`require_dedicated_cert` (boolean, since v2.204, default `false`): when `true`, timestamp signing is refused unless the configured signer is a dedicated end-entity certificate with the `timeStamping` EKU. The `/tsa` endpoint itself remains public in all cases, as RFC 3161 requires.

### GET /api/v2/tsa/stats

Returns timestamp request statistics.

**Permission**: `read:settings`

```json
{
  "data": {
    "total": 142,
    "successful": 140,
    "failed": 2
  }
}
```

## Security Considerations

- The `/tsa` endpoint is **public** — no authentication required (like CRL/OCSP), as RFC 3161 requires
- Timestamp responses are **signed** — clients verify the signature
- Prefer a **dedicated timestamping certificate** over signing with the CA certificate itself, and enforce it with the `require_dedicated_cert` setting (since v2.204): a public endpoint signing arbitrary caller-supplied hashes with a CA private key is an anonymous signing oracle
- The TSA only receives a **hash** — it never sees the original document
- `/tsa` falls under UCM's per-IP rate limiter (standard tier, 600 requests per minute by default, `RATE_LIMIT_STANDARD_RPM`; private and loopback addresses are exempt unless `RATE_LIMIT_TRUST_LAN=false`). If it is exposed to the internet, consider a stricter limit at the reverse proxy
- Use SHA-256 or stronger; SHA-1 requests are rejected

## See Also

- [CRL & CDP](CRL-CDP) — Certificate Revocation Lists
- [OCSP Responder](OCSP-Responder) — Online Certificate Status Protocol
- [CA Management](CA-Management) — Managing Certificate Authorities
- [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161) — Internet X.509 PKI Time-Stamp Protocol
