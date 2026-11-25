# TSA: Time Stamp Authority (RFC 3161)

UCM includes a built-in Time Stamp Authority (TSA) implementing [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161). TSA provides trusted timestamps that cryptographically prove a document, hash, or digital signature existed at a specific point in time.

## Use Cases

- **Code Signing**: ensure signed software remains trusted after the signing certificate expires
- **Legal Compliance**: prove documents existed before a deadline (e-invoicing, contracts)
- **Long-Term Archival**: timestamp records for regulatory retention requirements
- **Audit Trails**: prove log entries or evidence were not backdated

## Configuration

Navigate to **Modules → Protocols → TSA** in the top bar. The page opens on **Services**, which lists the time-stamping service with its CA, digests, policy OID and state (a row opens its detail, signer included, in the inspector), and **Configuration** holds two sections: **Service** (**Enable TSA Server**, **Signing CA**, **Policy OID**) and **Token signing** (**Signing certificate**, **Require a dedicated TSA certificate**, **Generate a signing certificate**). The page requires `read:settings`; changing the configuration requires `write:settings`, and the one-click signer issuance below requires both `write:settings` and `write:certificates`.

![TSA services](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/tsa.png)

### Settings

| Setting | Description |
|---------|-------------|
| **Enable TSA** | Toggle the TSA endpoint on/off |
| **Signing CA** | The CA that issues the dedicated signer and, with strict mode off and no dedicated signer, signs timestamp tokens with its own key. A CA outside its validity period does not sign: `/tsa` answers 503 (since v2.252). In the default strict mode the signing CA only issues the signer, so a CA whose key cannot sign tokens (EdDSA, or ML-DSA in FIPS mode when the module does not approve it) can be chosen (3.0). Deleting the CA this setting names is refused (409) |
| **Signing certificate** (since v2.217) | What signs the tokens: a **dedicated end-entity certificate** picked from issued certificates, or the CA certificate (strict mode off only). Only certificates whose private key UCM holds and that carry the `timeStamping` EKU are offered |
| **Policy OID** | Object Identifier included in every timestamp response. The default `1.2.3.4.1` is a placeholder: replace it with an OID under your organization's own arc. A request that names a policy gets that policy in its token |
| **Require a dedicated TSA certificate** | **On by default since 3.0** (an opt-in from v2.204 to 2.254): refuse to sign timestamps with a CA certificate; a dedicated end-entity signer with a critical, exclusive `timeStamping` EKU (RFC 3161 §2.3) is mandatory. Without one, `/tsa` answers 503 |

### Dedicated signer by default (3.0)

A new installation requires a dedicated signing certificate (`require_dedicated_cert` absent reads as on, RFC 3161 §2.3), so `/tsa` answers 503 while only a CA is chosen: issue a signer with **Generate a signing certificate** (below). An upgraded installation, or a restored 2.x backup, whose TSA was enabled and signed with its CA certificate keeps signing that way: the upgrade writes the setting off explicitly, and the overview shows the TSA line as a warning until a dedicated signer is issued; then switch the setting back on.

### Dedicated signing certificate (since v2.217)

Pointing the signer at a dedicated end-entity certificate is the RFC 3161 §2.3 recommendation and keeps the CA private key out of the public `/tsa` endpoint entirely:

- the signer is resolved by refid at signing time, so an in-place renewal is followed automatically;
- an expired, revoked or undecryptable signer fails requests with 503 and an explicit log line, and never falls back to the CA certificate: the signer is an ordinary UCM certificate covered by the standard expiry alerts and auto-renewal;
- when the client asks for certificates (`certReq`), the token embeds the signer's issuer chain so strict verifiers can build a path;
- turning **Require a dedicated TSA certificate** back on is offered once a usable dedicated signer is saved; while it is on it can always be turned off.

Note: for a *strict* verifier (`openssl ts -verify`) the signer must carry a **critical, exclusive** `timeStamping` EKU and a key usage limited to digitalSignature. Certificates issued through the regular UCM form do not set the EKU critical; use the one-click issuance below for the strict shape. The candidates picker reports whether a certificate meets it.

### One-click signer issuance (since v2.218)

The TSA page (**Configuration → Token signing**) has a **Generate a signing certificate** action that issues an end-entity certificate purpose-built for RFC 3161 timestamping: `BasicConstraints` CA:FALSE, `KeyUsage` digitalSignature only (critical), and a **critical, exclusive** `timeStamping` EKU. This is the shape strict verifiers require and the one the regular issue form cannot produce.

- Issued from the configured TSA CA by default (RSA 3072, 397 days, clamped to the CA's own expiry); common name, validity and key type are configurable in the dialog.
- Since v2.251 it is signed with the CA certificate's own hash when that is SHA-384 or SHA-512, else the digest matching the CA key, instead of SHA-256 by default; a digest the [issuance policies](Approval-Workflows) forbid yields to the closest stronger one they allow.
- An Ed25519 or Ed448 CA (since v2.251) can issue this signer, but cannot sign timestamps itself: with strict mode off and no dedicated signer, choosing it as the TSA CA answers 400.
- The private key is stored encrypted in UCM.
- When no usable dedicated signer is configured yet, the new certificate is selected automatically; an already-healthy signer is never swapped without an explicit request.
- The certificate is an ordinary UCM certificate with source `manual`: in-place renewal keeps the critical exclusive EKU and expiry alerts apply, but the auto-renewal scheduler only covers it if `manual` is added to the renewal sources (Settings > Auto-Renewal). The dialog says so.

### Overview visibility

The automation health card of the overview has a **TSA** line while the TSA is enabled: **Dedicated signer**, a warning while the CA certificate signs, **Signer expires in N days** within 30 days of the signer's expiry, or the reason the signer is unusable (expired, revoked, key unavailable), when `/tsa` returns 503. The line opens the TSA page.

### Signing CA Recommendations

- Use a **dedicated sub-CA** for timestamping rather than your root CA
- Prefer a **dedicated signing certificate**: a token signed by the CA certificate is refused by `openssl ts -verify` ("unsuitable certificate purpose") and jarsigner ("Certificate is not valid for timestamping"), since RFC 3161 §2.3 wants a critical, exclusive `timeStamping` EKU that a CA certificate cannot carry. The TSA page warns while the CA certificate signs, and while the policy OID is still the `1.2.3.4.1` example (since v2.252)
- Ensure the CA has **long validity**: timestamps must remain verifiable for years or decades
- **Keep "Require a dedicated TSA certificate" on**: `/tsa` is a public endpoint (as RFC 3161 requires), so signing responses with a CA certificate turns the CA private key into an anonymous signing oracle over caller-supplied content. Turned off, signing with the CA certificate stays possible for compatibility (the TSA page warns, and the log notes it at each token)

## Endpoint

| Property | Value |
|----------|-------|
| **URL** | `https://<server>:8443/tsa` (HTTPS only: the plain HTTP protocol port 8080 does not serve `/tsa`) |
| **Method** | POST |
| **Content-Type** | `application/timestamp-query` or `application/octet-stream`, matched exactly and without case (since v2.252); request body up to 64 KiB |
| **Response Type** | `application/timestamp-reply` |
| **Authentication** | None (public endpoint) |

## Usage Examples

### OpenSSL: Timestamp a File

```bash
# 1. Create a timestamp request (-cert: ask for the signer certificate, which -verify needs)
openssl ts -query -data file.txt -sha256 -cert -out request.tsq

# 2. Send request to TSA
curl -s -H "Content-Type: application/timestamp-query" \
  --data-binary @request.tsq \
  https://your-server:8443/tsa -o response.tsr

# 3. Verify the timestamp (needs a dedicated RSA or ECDSA signer)
openssl ts -verify -data file.txt -in response.tsr \
  -CAfile ca-chain.pem
```

`openssl ts -verify` refuses a token signed by the CA certificate. An ML-DSA token verifies with `openssl cms -verify` (OpenSSL 3.5 or later); then compare its message imprint with the hash of the file.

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
- **Extensions**: a request carrying any extension, critical or not, is refused with `unacceptedExtension`; a malformed request, trailing bytes included, with `badDataFormat` (RFC 3161 §2.4.1, since v2.252)
- **Message imprint**: copied into the token exactly as the request sent it (RFC 3161 §2.4.2)
- **Nonce**: optional, included in response if present in request
- **Certificate inclusion**: Signing certificate is included in the response when `certReq` is set
- **Serial numbers**: Random and unique per response (not sequential)
- **Time**: `genTime` in whole seconds with a declared accuracy of one second (since v2.252); the token time is the server clock, so keep it synchronized (NTP)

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
    "require_dedicated_cert": true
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

`require_dedicated_cert` (boolean, since v2.204; default `true` since 3.0, `false` before): when `true`, timestamp signing is refused unless the configured signer is a dedicated end-entity certificate with the `timeStamping` EKU. Turning it off is refused (400) when the CA certificate that would then sign cannot. The `/tsa` endpoint itself remains public in all cases, as RFC 3161 requires.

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

Since v2.252 every rejected request is audited as `tsa.timestamp_rejected` with its failure code and counted in `failed`.

## Security Considerations

- The `/tsa` endpoint is **public**: no authentication required (like CRL/OCSP), as RFC 3161 requires
- Timestamp responses are **signed**: clients verify the signature
- Prefer a **dedicated timestamping certificate** over signing with the CA certificate itself, and keep it enforced with the `require_dedicated_cert` setting (on by default since 3.0): a public endpoint signing arbitrary caller-supplied hashes with a CA private key is an anonymous signing oracle
- The TSA only receives a **hash**: it never sees the original document
- `/tsa` falls under UCM's per-IP rate limiter (standard tier, 600 requests per minute by default, `RATE_LIMIT_STANDARD_RPM`; private and loopback addresses are exempt unless `RATE_LIMIT_TRUST_LAN=false`). If it is exposed to the internet, consider a stricter limit at the reverse proxy
- Use SHA-256 or stronger; SHA-1 requests are rejected

## See Also

- [CRL & CDP](CRL-CDP): Certificate Revocation Lists
- [OCSP Responder](OCSP-Responder): Online Certificate Status Protocol
- [CA Management](CA-Management): Managing Certificate Authorities
- [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161): Internet X.509 PKI Time-Stamp Protocol
