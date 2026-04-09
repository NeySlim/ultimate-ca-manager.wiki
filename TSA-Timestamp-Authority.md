# TSA — Time Stamp Authority (RFC 3161)

UCM includes a built-in Time Stamp Authority (TSA) implementing [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161). TSA provides trusted timestamps that cryptographically prove a document, hash, or digital signature existed at a specific point in time.

## Use Cases

- **Code Signing** — Ensure signed software remains trusted after the signing certificate expires
- **Legal Compliance** — Prove documents existed before a deadline (e-invoicing, contracts)
- **Long-Term Archival** — Timestamp records for regulatory retention requirements
- **Audit Trails** — Prove log entries or evidence were not backdated

## Configuration

Navigate to **Protocols → TSA** in the UCM web interface.

### Settings

| Setting | Description |
|---------|-------------|
| **Enable TSA** | Toggle the TSA endpoint on/off |
| **Signing CA** | The CA whose private key signs timestamp tokens |
| **Policy OID** | Object Identifier included in every timestamp response (e.g., `1.2.3.4.1`) |

### Signing CA Recommendations

- Use a **dedicated sub-CA** for timestamping rather than your root CA
- The CA certificate should include the **id-kp-timeStamping** Extended Key Usage (OID `1.3.6.1.5.5.7.3.8`)
- Ensure the CA has **long validity** — timestamps must remain verifiable for years or decades

## Endpoint

| Property | Value |
|----------|-------|
| **URL** | `https://<server>:<port>/tsa` |
| **Method** | POST |
| **Content-Type** | `application/timestamp-query` |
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

### PDF Timestamping

```bash
openssl ts -query -data document.pdf -sha256 -cert \
  -out document.tsq

curl -s -H "Content-Type: application/timestamp-query" \
  --data-binary @document.tsq \
  https://your-server:8443/tsa -o document.tsr
```

## Protocol Details

The TSA endpoint accepts an ASN.1 DER-encoded `TimeStampReq` (RFC 3161 §2.4.1) and returns a `TimeStampResp`:

- **Supported hash algorithms**: SHA-256, SHA-384, SHA-512, SHA-1 (legacy)
- **Nonce**: Optional — included in response if present in request
- **Certificate inclusion**: Signing certificate is included in the response when `certReq` is set
- **Serial numbers**: Monotonically increasing per-response
- **Accuracy**: System clock precision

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
    "policy_oid": "1.2.3.4.1"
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
  "policy_oid": "1.2.3.4.1"
}
```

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

- The `/tsa` endpoint is **public** — no authentication required (like CRL/OCSP)
- Timestamp responses are **signed** by the CA key — clients verify the signature
- The TSA only receives a **hash** — it never sees the original document
- Consider rate limiting if exposed to the internet
- Use SHA-256 or stronger; SHA-1 is supported for legacy compatibility

## See Also

- [CRL & CDP](CRL-CDP) — Certificate Revocation Lists
- [OCSP Responder](OCSP-Responder) — Online Certificate Status Protocol
- [CA Management](CA-Management) — Managing Certificate Authorities
- [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161) — Internet X.509 PKI Time-Stamp Protocol
