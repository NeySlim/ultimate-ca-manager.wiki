# OCSP Responder

**Version:** 3.0  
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

### RFC 6960 Compliant
- OCSP request/response handling
- Certificate status: good, revoked, unknown
- Revocation reason codes
- Nonce support (replay protection)
- Cross-certificates (since v2.247): the status of a cross-certificate is answered by its issuer (good, then revoked once revoked there), never unknown; revoking it does not revoke the CA it certifies. Under a root that also exists as a cross-certificate record, the self-signed record answers

### Security
- OCSP responses signed by CA
- Nonce echo (client-side replay detection)
- Signatures hashed with the digest matching the responder key (SHA-256 for RSA, SHA-384 under P-384, SHA-512 under P-521; Ed25519/Ed448 keys sign without a digest, and an HSM provider may impose its own); there is no signing algorithm setting
- **POST Content-Type validation**: `application/ocsp-request` required per RFC 6960 Appendix A.1, compared without case (since v2.252); invalid content types receive a `malformedRequest` response

### Delegated OCSP Responder (v2.109)
- Assign a dedicated OCSP signing certificate per CA instead of using the CA key directly
- Delegated responder must have the `id-kp-OCSPSigning` Extended Key Usage (EKU) **and the `id-pkix-ocsp-nocheck` extension** (RFC 6960 §4.2.2.2.1), so clients do not try to check the responder certificate's own revocation status
- Since v2.227 a certificate issued with the OCSP signing EKU carries `id-pkix-ocsp-nocheck` automatically, on every issuance path. A certificate issued earlier does not: renew it (the renewal adds the extension) or reissue it, otherwise the responder refuses it and the CA keeps signing the responses itself
- API to list eligible certificates, applying the same rules the responder applies (issued and signed by the CA, currently valid, not revoked, OCSPSigning EKU, `id-pkix-ocsp-nocheck`, a Key Usage that permits digitalSignature when the extension is present, and a stored private key that is the certificate's own); assigning a certificate that fails any of them is refused with that reason
- A responder may hold an RSA, ECDSA, DSA, Ed25519 or Ed448 key (Ed keys sign without a digest choice, and DSA signs the multi-certificate answers too, since v2.227)
- The responder configuration reports why a configured responder would be refused at answer time (expired, on hold, unreadable key), since the CA then signs itself; a delegated responder's answers never claim to be current beyond the responder's own expiry (since v2.227)
- A revoked responder is not used: the CA signs again with its own key. Assigning, removing, revoking a responder, or taking it off a certificate hold, drops the CA's cached responses, so the signing identity changes at once rather than when the cached answers expire (since v2.227)
- Configure on the **CRL / OCSP** page (**Modules → Protocols**): open the CA, section **OCSP**, then **Delegated Responder** (**Select Responder Certificate**, **Remove Responder**)
- The renewal of a delegated responder certificate fires `certificate.renewed` (3.0), and a responder renewal behaves the same whichever worker or node runs it
- **Automatic renewal (since v2.204)**: a daily task re-issues delegated responder certificates before they expire (same key pair and extensions, renewed at par) and rebinds the CA's responder configuration to the new certificate, so a short-lived OCSP signing certificate (e.g. the 90-day system template) rotates without manual action:
  - **Enabled by default**; switch it off with **Auto-renew OCSP responder certificates** in **Settings → Security** (since 2.243; before, only the database setting `ocsp_responder_auto_renew` could)
  - Renewal window: **Renew OCSP responder certificates (days before expiry)** in **Settings → Security** (default 30 days before expiry, bounded so a certificate never renews with more than a third of its lifetime remaining; settable in the UI since 2.243)
  - Signature digest (since v2.251): the renewed certificate keeps the original's digest while it is at least the one matching the CA key and the policies allow it; otherwise it follows the issuance rule, and a change of digest is logged

---

## HTTP Protocol Server

The OCSP responder is also available on the **HTTP protocol server** (port 8080) in addition to the main HTTPS server.

Using the HTTP endpoint avoids TLS verification loops: when a client needs to check the revocation status of a TLS certificate, it should not have to establish another TLS connection (which would itself require revocation checking) just to reach the OCSP responder.

```
# HTTP protocol server (recommended for OCSP)
POST http://your-server:8080/ocsp

# HTTPS main server (also available)
POST https://your-server:8443/ocsp
```

See [CRL & CDP: HTTP Protocol Server](CRL-CDP#http-protocol-server) for configuration details (port, firewall, Docker).

---

## Configuration

### Enable OCSP

1. **Open the CRL / OCSP page**
   - **Modules → Protocols → CRL / OCSP** in the top bar
   - Each CA is a row of the list, with its CRL number, publication date, next update, OCSP state and CRL state; the head of the list shows whether the OCSP responder runs, its request count and cache hit rate

2. **Enable OCSP for the CA**
   - Click the CA's row: it opens in the inspector, on the sections **Overview**, **Publication**, **OCSP** and **Distribution Points**
   - In **OCSP**, tick **Answer OCSP for this authority** (unavailable for CAs without a private key). The section also shows the **OCSP Configuration** (state, OCSP URL, total requests and cache hits, counted over every authority) and the **Delegated Responder**

![CRL / OCSP page](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/crl-ocsp.png)

3. **Configure Options**
   - **Response Validity**: **Settings → Security**, **OCSP response validity (hours)**, 1 to 168, default 24
   - The OCSP URL embedded in certificates is built from the **Protocol Base URL** (**Settings → General**), or the FQDN when it is not set; the **Distribution Points** section of the CA lists the URLs and can take explicit ones

### OCSP URL

```
http://your-ucm-server:8080/ocsp
```

The OCSP responder accepts POST requests at `/ocsp` and GET requests at `/ocsp/<base64 request>` or `/ocsp?<base64 request>`. The plain HTTP port 8080 is the default of the HTTP protocol server and can be changed or disabled (see [CRL & CDP](CRL-CDP#http-protocol-server)).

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

The OCSP URL in an issued certificate's Authority Information Access comes from its issuing CA: it is added while OCSP is enabled for that CA (**CRL / OCSP** page, section **OCSP** of the CA), with the CA's OCSP URL. Neither the issue form nor a template sets it per certificate.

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

A certificate on hold answers `revoked` with reason `certificateHold` and the date of the hold, also while the hold is being lifted on a CA with delta CRLs; a final revocation recorded for the serial prevails (3.0).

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

Do not rely on browsers to check revocation of certificates issued by a private CA: Chrome does not query OCSP or CRLs for ordinary TLS certificates, other browsers vary by version and setting, and checks that do happen soft-fail when the responder is unreachable. For TLS servers, prefer short certificate lifetimes; OCSP stapling (see [Integration Examples](#integration-examples)) helps the clients that use it. OCSP and CRLs remain useful for clients that do check, such as VPN gateways, RADIUS/802.1X servers, mail clients and custom applications.

---

## Monitoring

### OCSP Statistics

The **OCSP** section of a CA on the **CRL / OCSP** page shows the total requests and cache hits, and the head of the list the responder's state and hit rate. The `/api/v2/ocsp/stats` endpoint reports:
- OCSP requests answered since the service started (`total_requests`)
- Of those, the ones served from the cache (`cache_hits`)
- Responses currently in the cache (`cached_responses`, since v2.252)

### Logs

View OCSP activity:
```bash
sudo journalctl -u ucm | grep OCSP
```

Shows:
- Incoming requests (certificate serial)
- Response status sent
- Errors (invalid requests, signing failures)

---

## Performance

### Response Caching

UCM caches OCSP responses:
- **Duration**: the OCSP response validity set in **Settings → Security** (default 24 hours, max 168 hours)
- **Invalidation**: On certificate revocation or unhold
- **Auto-Cleanup**: Expired responses are purged daily by the scheduler
- **Benefits**: Faster responses, reduced load

### HSM Note

OCSP response signing is fully supported for CAs backed by an HSM provider: responses are signed through the HSM, the private key never leaves the device. In [FIPS mode](FIPS-Mode), a CA whose HSM key the FIPS rules refuse (RSA under 2048 bits, of an odd length or over 16384 bits, an elliptic curve other than P-256, P-384 and P-521, or Ed25519, Ed448 and ML-DSA when the FIPS module does not approve them) answers `unauthorized`, unless a valid delegated responder answers for it (3.0). Since v2.227 the response names the digest the provider actually signs with (SHA-256 unless the provider binds another one to the key), so responses from RSA-4096 or P-384 HSM keys verify.

### High Availability

In [High Availability](High-Availability) mode (`UCM_HA=1`, new in 3.0), every node answers OCSP from the shared PostgreSQL database behind the load balancer, so the responder stays available while a node is down or updated. A single instance answers while UCM runs.

A caching reverse proxy in front of `GET /ocsp` can also answer during a short outage (RFC 5019 §6.2): a response to a request without a nonce carries `Cache-Control: max-age` up to its `nextUpdate`, at most 3600 seconds, with `Expires` and `Last-Modified`; a response to a request with a nonce carries `max-age=0`.

During a restore, OCSP keeps answering from the state before it. With SQLite, while the restore's transaction holds the database, OCSP answers `tryLater`: a client or a monitor that treats it as an outage should retry.

---

## Troubleshooting

### OCSP Request Fails

**Check connectivity:** an HTTP status alone proves nothing, since the responder answers HTTP 200 even when OCSP is disabled or the request is invalid (the error travels in the OCSP payload). Send a real request instead:
```bash
openssl ocsp -issuer ca.pem -cert cert.pem \
  -url http://your-ucm-server:8080/ocsp -resp_text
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

The CA is identified by the issuer name and key hashes inside the request, not by the URL.

**Causes:**
- The issuer is not a CA managed by UCM (wrong `-issuer` certificate)
- OCSP is disabled for this CA
- One request asks about certificates of several CAs
- UCM holds no key for this CA (a CA certificate imported without its key) and no delegated responder is assigned: UCM signs no OCSP answer for it
- In FIPS mode, the CA's HSM key is one FIPS mode refuses and no valid delegated responder is assigned

**Fix:**
- Tick **Answer OCSP for this authority** in the **OCSP** section of the CA on the **CRL / OCSP** page
- Pass the certificate of the CA that issued the certificate as `-issuer`
- Query one CA per request

### "Malformed Request"

```
OCSP response: unsuccessful (1)
Response status: malformedRequest
```

**Causes:**
- Invalid OCSP request format
- Corrupted certificate data
- Missing or wrong Content-Type header: **POST requests must include `Content-Type: application/ocsp-request`** (RFC 6960 Appendix A.1)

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

If the client includes a nonce extension in its request, UCM echoes it back in the response, allowing the client to detect replayed responses. Nonces are never required: requests without a nonce are answered normally.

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
from cryptography.hazmat.primitives import hashes, serialization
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
