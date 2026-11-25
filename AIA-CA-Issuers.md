# AIA CA Issuers (RFC 5280 §4.2.2.1)

The Authority Information Access (AIA) CA Issuers extension allows clients to download intermediate CA certificates for chain building during TLS verification.

---

## Overview

When clients validate a TLS server certificate, they need the complete certificate chain from the end-entity certificate up to a trusted root. The AIA CA Issuers extension provides a URL where the issuing CA's certificate can be downloaded automatically.

### How It Works

1. Client receives a server certificate during TLS handshake
2. Client reads the AIA CA Issuers URL from the certificate
3. Client downloads the intermediate CA certificate from that URL
4. Client builds the full chain and validates trust

### Certificate Extension

```
Authority Information Access:
    OCSP - URI:http://your-server:8080/ocsp
    CA Issuers - URI:http://your-server:8080/ca/{ca_refid}.cer
```

Both OCSP and CA Issuers are part of the same AIA extension (OID 1.3.6.1.5.5.7.1.1).

---

## Enabling AIA CA Issuers

### Via UI

1. Navigate to **Modules → Protocols → CRL / OCSP** in the top bar
2. Click the CA's row: it opens in the inspector
3. In its **Distribution Points** section, part **AIA CA Issuers**, tick **CA Issuers** (unavailable for CAs without a private key)
4. The same part lists the **CA Issuers URL** entries, generated from the FQDN or the **Protocol Base URL** (**Settings → General**), and lets you add or remove one
5. All **new** certificates issued by this CA will include the AIA CA Issuers extension

### Via API

```bash
# Check current status
curl -s -H "X-API-Key: $UCM_API_KEY" \
  https://your-server:8443/api/v2/cas/{ca_id} | jq '.data.aia_ca_issuers_enabled'

# Enable (requires write:cas)
curl -X PATCH https://your-server:8443/api/v2/cas/{ca_id} \
  -H "X-API-Key: $UCM_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"aia_ca_issuers_enabled": true}'
```

> ⚠️ **Note**: Enabling AIA CA Issuers only affects **newly issued** certificates. Existing certificates must be reissued to include the extension.

---

## Public Download Endpoints

UCM serves CA certificates via public endpoints (no authentication required):

### DER Format (.cer)

```http
GET /ca/{ca_refid}.cer
```

- **Content-Type**: `application/pkix-cert`
- **Cache-Control**: `public, max-age=86400, must-revalidate`
- Preferred format for AIA extension

```bash
curl http://your-server:8080/ca/550e8400-e29b-41d4-a716-446655440000.cer -o ca.cer
openssl x509 -in ca.cer -inform DER -text -noout
```

### PEM Format (.pem)

```http
GET /ca/{ca_refid}.pem
```

- **Content-Type**: `application/x-pem-file`
- **Cache-Control**: `public, max-age=86400, must-revalidate`

```bash
curl http://your-server:8080/ca/550e8400-e29b-41d4-a716-446655440000.pem -o ca.pem
```

### Cross-certificates (since v2.247)

When the CA serves a [cross-certificate](CA-Management#cross-signed-ca-certificates-since-v2247), `.cer` and `.pem` return that cross-certificate instead of the CA's own certificate, so a client that only trusts the other root still builds a path. Two more endpoints are published:

```http
GET /ca/{ca_refid}.p7c
GET /ca/{ca_refid}/cross/{xid}.cer
```

- `.p7c` (`application/pkcs7-mime`): a certs-only bundle holding the CA certificate and its servable cross-certificates, the format RFC 5280 §4.2.2.1 allows for several certificates. Since 3.0 a stored certificate that cannot be read is left out of the bundle and logged, and the answer is 404 when none is readable (it was a 500)
- `/cross/{xid}.cer`: one cross-certificate; a revoked, expired or not yet valid one answers 404

Responses are cached for 24 hours, so serving another cross-certificate reaches clients after that delay.

### Named URLs and legacy numeric ID

A CA with [named URLs](CRL-CDP#manual-cdp-configuration) also answers under its slug (`/ca/my-issuing-ca.cer`). Both endpoints also accept the legacy numeric CA ID:

```bash
curl http://your-server:8080/ca/1.cer
curl http://your-server:8080/ca/1.pem
```

---

## HTTP Protocol Server

AIA CA Issuers URLs should use **HTTP** (not HTTPS) to avoid circular TLS dependencies. UCM serves these via the HTTP protocol server on port 8080 (same server used for CDP and OCSP). During a restore, and in [High Availability](High-Availability) mode while a node is in maintenance, AIA keeps answering from the state before the restore.

```
http://your-server:8080/ca/{ca_refid}.cer    ← Recommended
https://your-server:8443/ca/{ca_refid}.cer   ← Also works
```

See [CRL & CDP: HTTP Protocol Server](CRL-CDP#http-protocol-server) for configuration details.

---

## Verifying AIA in Certificates

### Check Certificate Extensions

```bash
openssl x509 -in cert.pem -text -noout | grep -A 5 "Authority Information Access"
```

Expected output:

```
Authority Information Access:
    OCSP - URI:http://your-server:8080/ocsp
    CA Issuers - URI:http://your-server:8080/ca/550e8400-e29b-41d4-a716-446655440000.cer
```

### Download and Verify CA Certificate

```bash
# Extract CA Issuers URL from certificate
AIA_URL=$(openssl x509 -in cert.pem -text -noout | grep "CA Issuers" | sed 's/.*URI://')

# Download CA certificate
curl -o issuer.cer "$AIA_URL"

# Verify chain
openssl verify -CAfile root-ca.pem -untrusted issuer.cer cert.pem
```

---

## Comparison: CDP vs OCSP vs AIA CA Issuers

| Feature | CDP (CRL) | OCSP | AIA CA Issuers |
|---------|-----------|------|----------------|
| **Purpose** | Revocation list | Real-time revocation | CA certificate download |
| **RFC** | RFC 5280 §4.2.1.13 | RFC 6960 | RFC 5280 §4.2.2.1 |
| **Endpoint** | `/cdp/{refid}.crl` | `/ocsp` | `/ca/{refid}.cer` |
| **Protocol** | HTTP recommended | HTTP recommended | HTTP recommended |
| **Authentication** | None (public) | None (public) | None (public) |
| **Content** | Revoked serial numbers | Single cert status | CA certificate (DER/PEM) |

> 💡 **Best practice**: Enable all three mechanisms on intermediate CAs for maximum client compatibility.

---

## Troubleshooting

### AIA CA Issuers URL Not Accessible

- ✅ Verify firewall allows port 8080 (HTTP protocol server)
- ✅ Test locally: `curl http://localhost:8080/ca/{ca_refid}.cer`
- ✅ Check DNS resolution: `nslookup your-server`
- ✅ In Docker, ensure `-p 8080:8080` is set

### Certificate Doesn't Include AIA Extension

- ✅ AIA CA Issuers must be enabled **before** certificate issuance
- ✅ Existing certificates don't get AIA extension (reissue required)
- ✅ Verify on the **CRL / OCSP** page: the CA → **Distribution Points** → **AIA CA Issuers**, **CA Issuers** ticked and a URL listed

### Downloaded CA Certificate Is Invalid

- ✅ Verify the CA has a certificate: a CA still awaiting its certificate answers 404
- ✅ Check endpoint returns correct content type: `application/pkix-cert`
- ✅ Try PEM format if DER doesn't work: `/ca/{refid}.pem`

---

## Related Pages

- [CRL & CDP](CRL-CDP)
- [OCSP Responder](OCSP-Responder)
- [Certificate Operations](Certificate-Operations)
- [CA Management](CA-Management)
- [API Reference](API-Reference)

---

**Last Updated**: 2026-11-25
