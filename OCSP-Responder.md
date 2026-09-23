# OCSP Responder

**Version:** 2.233  
**Status:** ✅ Production Ready  
**RFC:** [RFC 6960](https://datatracker.ietf.org/doc/html/rfc6960)

---

## Overview

**Online Certificate Status Protocol (OCSP)** provides real-time certificate revocation status. UCM includes a built-in OCSP responder for instant certificate validation.

### What is OCSP?

OCSP is a faster alternative to CRL:
- **Real-time**: Check certificate status instantly
- **Lightweight**: Query single certificate, not entire list
- **Efficient**: Less bandwidth than downloading CRLs

---

## Features

### ✅ RFC 6960 Compliant
- OCSP request/response handling
- Certificate status: good, revoked, unknown
- Revocation reason codes
- Nonce support (replay protection)

### 🔐 Security
- OCSP responses signed by CA
- Nonce echo (client-side replay detection)
- SHA-256 signing (configurable)
- **POST Content-Type validation** — `application/ocsp-request` required per RFC 6960 §4.2.2; invalid content types receive a `malformedRequest` response

### 🔄 Delegated OCSP Responder (v2.109)
- Assign a dedicated OCSP signing certificate per CA instead of using the CA key directly
- Delegated responder must have the `id-kp-OCSPSigning` Extended Key Usage (EKU) **and the `id-pkix-ocsp-nocheck` extension** (RFC 6960 §4.2.2.2.1), so clients do not try to check the responder certificate's own revocation status
- Since v2.227 a certificate issued with the OCSP signing EKU carries `id-pkix-ocsp-nocheck` automatically, on every issuance path. A certificate issued earlier does not: renew it (the renewal adds the extension) or reissue it, otherwise the responder refuses it and the CA keeps signing the responses itself
- API to list eligible certificates, applying the same rules the responder applies (issued and signed by the CA, currently valid, not revoked, OCSPSigning EKU, `id-pkix-ocsp-nocheck`, a Key Usage that permits digitalSignature when the extension is present, and a stored private key that is the certificate's own); assigning a certificate that fails any of them is refused with that reason
- A responder may hold an RSA, ECDSA, DSA, Ed25519 or Ed448 key (Ed keys sign without a digest choice, and DSA signs the multi-certificate answers too, since v2.227)
- The responder configuration reports why a configured responder would be refused at answer time (expired, on hold, unreadable key), since the CA then signs itself; a delegated responder's answers never claim to be current beyond the responder's own expiry (since v2.227)
- A revoked responder is not used: the CA signs again with its own key. Assigning, removing, revoking a responder, or taking it off a certificate hold, drops the CA's cached responses, so the signing identity changes at once rather than when the cached answers expire (since v2.227)
- Configure via CRL/OCSP page in the Delegated Responder section
- **Automatic renewal (since v2.204)** — a daily task re-issues delegated responder certificates before they expire (same key pair and extensions, renewed at par) and rebinds the CA's responder configuration to the new certificate, so a short-lived OCSP signing certificate (e.g. the 90-day system template) rotates without manual action:
  - **Enabled by default**; disable via the SystemConfig key `ocsp_responder_auto_renew` (`false`)
  - Renewal window: SystemConfig key `ocsp_responder_renew_days` (default 30 days before expiry, bounded so a certificate never renews with more than a third of its lifetime remaining)

---

## HTTP Protocol Server

The OCSP responder is also available on the **HTTP protocol server** (port 8080) in addition to the main HTTPS server.

Using the HTTP endpoint avoids TLS verification loops — when a client needs to check the revocation status of a TLS certificate, it should not have to establish another TLS connection (which would itself require revocation checking) just to reach the OCSP responder.

```
# HTTP protocol server (recommended for OCSP)
POST http://your-server:8080/ocsp

# HTTPS main server (also available)
POST https://your-server:8443/ocsp
```

See [CRL & CDP — HTTP Protocol Server](CRL-CDP#-http-protocol-server) for configuration details (port, firewall, Docker).

---

## Configuration

### Enable OCSP

1. **Navigate to CA Settings**
   - Select your CA
   - Go to "OCSP Configuration" tab

2. **Enable OCSP Responder**
   ```
   ☑ Enable OCSP Responder
   OCSP URL: http://your-ucm-server:8080/ocsp
   ```

3. **Configure Options**
   - **Response Validity**: 24 hours by default, configurable via the SystemConfig key `ocsp_response_validity_hours` (capped at 168 hours)
   - **Signing Algorithm**: SHA256 (recommended)

### OCSP URL

```
http://your-ucm-server:8080/ocsp
```

The OCSP responder accepts both GET and POST requests at `/ocsp`.

**Important:** OCSP typically uses HTTP (not HTTPS) for performance and to avoid circular dependencies.

---

## Usage

### Test with OpenSSL

```bash
# Get certificate to check
CERT=server.pem

# Get issuer (CA) certificate  
ISSUER=ca.pem

# Check OCSP status
openssl ocsp \
  -issuer $ISSUER \
  -cert $CERT \
  -url http://your-ucm-server:8080/ocsp \
  -resp_text

# Output:
# Response verify OK
# server.pem: good
#   This Update: Jan 10 12:00:00 2026 GMT
#   Next Update: Jan 17 12:00:00 2026 GMT
```

### Test with curl

```bash
# Build OCSP request
openssl ocsp -issuer ca.pem -cert server.pem -reqout request.der

# Send to OCSP responder
curl -X POST \
  -H "Content-Type: application/ocsp-request" \
  --data-binary @request.der \
  http://your-ucm-server:8080/ocsp \
  -o response.der

# Parse response
openssl ocsp -respin response.der -resp_text
```

---

## Certificate Configuration

### Add OCSP URL to Certificates

When creating certificates, include OCSP URL:

**Via UI:**
1. Create/Edit Certificate
2. Extensions tab
3. Authority Information Access
   ```
   OCSP - URI: http://your-ucm-server:8080/ocsp
   ```

**Via Template:**
```json
{
  "extensions": {
    "authority_info_access": {
      "ocsp": ["http://your-ucm-server:8080/ocsp"]
    }
  }
}
```

### Verify OCSP URL in Certificate

```bash
openssl x509 -in cert.pem -text -noout | grep -A2 "Authority Information Access"

# Output:
# Authority Information Access:
#     OCSP - URI:http://your-ucm-server:8080/ocsp
```

---

## Response Statuses

### Good

Certificate is valid and not revoked:
```
Status: good
This Update: Jan 10 12:00:00 2026 GMT
Next Update: Jan 17 12:00:00 2026 GMT
```

### Revoked

Certificate has been revoked:
```
Status: revoked
Revocation Time: Jan 5 10:30:00 2026 GMT
Revocation Reason: keyCompromise
This Update: Jan 10 12:00:00 2026 GMT
```

### Unknown

OCSP responder doesn't know about certificate:
```
Status: unknown
This Update: Jan 10 12:00:00 2026 GMT
```

### Which identity signs the response

`responderID` is the SHA-1 of the signing certificate's own public key (RFC 6960 §4.2.1), so it equals that certificate's subject key identifier: the CA's when the CA signs, the delegated responder's when one is configured and usable. A response whose `responderID` is the responder certificate's *authority* key identifier means the responder was not used and the CA signed instead; before v2.227 that happened whenever the responder certificate lacked `id-pkix-ocsp-nocheck`.

### Intermediate CA certificates (since v2.226)

A request for the certificate of an intermediate CA, sent to its parent's responder, is answered like any other: `good` while the sub-CA is valid, `revoked` (with the reason) once it has been [revoked from its parent](CA-Management#revoke-it-intermediate-cas-since-v2226). Earlier versions answered `unknown` for sub-CA serials, since the lookup only covered end-entity certificates.

---

## Browser Integration

Modern browsers automatically check OCSP if URL is in certificate.

### Chrome

1. **Settings → Privacy and security → Security**
2. **Advanced → Manage certificates**
3. Chrome checks OCSP automatically
4. View in DevTools → Security tab

### Firefox

1. **Settings → Privacy & Security**
2. **Certificates → Query OCSP responder servers**
3. ☑ to confirm current certificate validity

### Safari

1. **Preferences → Privacy → Manage Website Data**
2. Safari checks OCSP by default
3. Uses soft-fail (if OCSP unreachable, allows connection)

---

## Monitoring

### OCSP Statistics

The `/api/v2/ocsp/stats` endpoint reports:
- Total OCSP requests (`total_requests`)
- Cache hits (`cache_hits`)

### Logs

View OCSP activity:
```bash
sudo journalctl -u ucm | grep OCSP
```

Shows:
- Incoming requests (certificate serial, IP)
- Response status sent
- Errors (invalid requests, signing failures)

---

## Performance

### Response Caching

### Response Caching

UCM caches OCSP responses:
- **Duration**: Configurable via `ocsp_response_validity_hours` (default 24 hours, max 168 hours)
- **Invalidation**: On certificate revocation or unhold
- **Auto-Cleanup**: Expired responses are purged daily by the scheduler
- **Benefits**: Faster responses, reduced load

### HSM Note

OCSP response signing is fully supported for CAs backed by an HSM provider — responses are signed through the HSM, the private key never leaves the device. Since v2.227 the response names the digest the provider actually signs with (SHA-256 unless the provider binds another one to the key), so responses from RSA-4096 or P-384 HSM keys verify.

### High Availability

For production:
1. **Multiple OCSP URLs**: List multiple in certificate
   ```
   OCSP - URI:http://ocsp1.example.com/ocsp
   OCSP - URI:http://ocsp2.example.com/ocsp
   ```

2. **Load Balancer**: Distribute OCSP traffic
3. **Geographic Distribution**: OCSP servers in different regions

---

## Troubleshooting

### OCSP Request Fails

**Check connectivity:**
```bash
curl -I http://your-ucm-server:8080/ocsp
# Should return: HTTP/1.1 200 OK
```

**Check certificate has OCSP URL:**
```bash
openssl x509 -in cert.pem -text -noout | grep OCSP
```

**Test with verbose OpenSSL:**
```bash
openssl ocsp -issuer ca.pem -cert cert.pem \
  -url http://your-ucm-server:8080/ocsp \
  -resp_text -VAfile ca.pem
```

### "Unauthorized" Response

```
OCSP response: unsuccessful (6)
Response status: unauthorized
```

**Causes:**
- OCSP responder not configured for this CA
- Invalid CA ID in URL
- OCSP disabled for CA

**Fix:**
- Enable OCSP in CA settings
- Verify correct CA ID in URL

### "Malformed Request"

```
OCSP response: unsuccessful (1)
Response status: malformedRequest
```

**Causes:**
- Invalid OCSP request format
- Corrupted certificate data
- Missing or wrong Content-Type header — **POST requests must include `Content-Type: application/ocsp-request`** (RFC 6960 §4.2.2)

**Fix:**
- Verify request generation
- Use OpenSSL to test
- Ensure the Content-Type header is set: `Content-Type: application/ocsp-request`

---

## Security Considerations

### HTTP vs HTTPS

**OCSP uses HTTP because:**
- Certificate validation can't depend on valid certificates (circular dependency)
- Responses are cryptographically signed (integrity protected)
- Performance (no TLS handshake)

### Nonce Protection

If the client includes a nonce extension in its request, UCM echoes it back in the response, allowing the client to detect replayed responses. Nonces are never required — requests without a nonce are answered normally.

### Privacy

OCSP reveals which certificates you're checking:
- **OCSP Stapling** (TLS extension) improves privacy
- Server fetches OCSP response, staples to TLS handshake
- Client doesn't contact OCSP directly

---

## Integration Examples

### Nginx with OCSP Stapling

```nginx
server {
    listen 443 ssl;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    ssl_trusted_certificate /path/to/ca.pem;
    
    # Enable OCSP stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_stapling_responder http://your-ucm-server:8080/ocsp;
}
```

### Apache with OCSP Stapling

```apache
SSLUseStapling on
SSLStaplingCache shmcb:/tmp/stapling_cache(128000)
SSLStaplingResponderTimeout 5
SSLStaplingReturnResponderErrors off
```

### Python Script

```python
from cryptography.x509 import ocsp
from cryptography import x509
from cryptography.hazmat.backends import default_backend
import requests

# Load certificates
cert = x509.load_pem_x509_certificate(cert_pem, default_backend())
issuer = x509.load_pem_x509_certificate(ca_pem, default_backend())

# Build OCSP request
builder = ocsp.OCSPRequestBuilder()
builder = builder.add_certificate(cert, issuer, hashes.SHA256())
req = builder.build()

# Send to OCSP responder
response = requests.post(
    'http://your-ucm-server:8080/ocsp',
    data=req.public_bytes(serialization.Encoding.DER),
    headers={'Content-Type': 'application/ocsp-request'}
)

# Parse response
ocsp_response = ocsp.load_der_ocsp_response(response.content)
print(f"Certificate status: {ocsp_response.certificate_status}")
```

---

## Related Documentation

- [CRL & CDP](CRL-CDP) - Alternative revocation method
- [AIA CA Issuers](AIA-CA-Issuers) - CA certificate download for chain building
- [Certificate Operations](Certificate-Operations) - Certificate management
- [CA Management](CA-Management) - Configure OCSP per CA

---

## Standards Compliance

- ✅ **RFC 6960** - OCSP
- ✅ **RFC 5019** - Lightweight OCSP Profile
- ✅ **RFC 6066** - TLS Extensions (OCSP Stapling)

---

**Need Help?** See [Troubleshooting](Troubleshooting) or [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
