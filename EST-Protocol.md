# EST Protocol

**Version:** 2.243  
**Status:** ✅ Production Ready  
**RFC:** [RFC 7030](https://datatracker.ietf.org/doc/html/rfc7030)

---

## Overview

**Enrollment over Secure Transport (EST)** provides certificate enrollment, re-enrollment, and CA certificate retrieval over HTTPS. EST is the modern successor to SCEP, offering stronger security through mutual TLS (mTLS) authentication and standard HTTPS transport.

### Why EST?

| Feature | EST | SCEP |
|---------|-----|------|
| Transport | HTTPS (TLS) | HTTP or HTTPS |
| Authentication | mTLS + Basic Auth | Challenge password |
| Standard | RFC 7030 (2013) | RFC 8894 (2020, but legacy protocol) |
| Key generation | Server-side option | Client-only |
| Renewal | mTLS re-enrollment | Re-enrollment |
| Security | Strong (TLS-based) | Weaker (shared secret) |
| Recommendation | ✅ Preferred for new deployments | Legacy devices only |

---

## Features

### ✅ RFC 7030 Compliant
- `/cacerts` — CA certificate retrieval (returns complete CA hierarchy)
- `/simpleenroll` — Certificate enrollment (returns certificate + full CA chain)
- `/simplereenroll` — Certificate re-enrollment / renewal (returns certificate + full CA chain)
- `/csrattrs` — CSR attributes discovery
- `/serverkeygen` — Server-side key generation (returns key + certificate + full CA chain)

### 🔐 Authentication
- **Mutual TLS (mTLS)** — Client certificate authentication (strongest)
- **HTTP Basic Auth** — Username/password fallback over HTTPS

> **Since v2.142 — proxy-injected mTLS is gated.** EST mTLS client certificates passed via `X-SSL-Client-*` (or equivalent) headers are only honoured when the request originates from an IP listed in the `UCM_TRUSTED_PROXIES` environment variable (comma-separated IP addresses or, since v2.224, CIDR networks; defaults to loopback). Direct hits without TLS termination by UCM no longer accept proxy-injected client cert headers. Direct deployments (UCM terminates TLS itself) are unaffected.

### 🛡️ Per-request enable check (since v2.142)

Every EST endpoint (`/cacerts`, `/simpleenroll`, `/simplereenroll`, `/serverkeygen`, `/csrattrs`) enforces the `est_enabled` flag on each request. If EST is disabled, the endpoint returns `503 EST disabled` instead of falling through to the SPA — clients now get a deterministic protocol-level error instead of an HTML page. The `/serverkeygen` request body is also size-capped and stricter about content negotiation.

### 📊 Monitoring
- Enrollment statistics in the Information tab
- Audit log integration for all EST operations
- Dashboard system status includes EST state

---

## Configuration

### Navigate to EST

1. Click **EST** in the sidebar (under Protocols section)
2. Go to the **Settings** tab

### Enable EST

| Setting | Description | Default |
|---------|-------------|---------|
| Enable EST | Toggle the EST protocol on or off | Off |
| Signing CA | CA that signs EST-enrolled certificates | — |
| Username | HTTP Basic Auth username | — |
| Password | HTTP Basic Auth password | — |
| Validity Days | Certificate validity period (days) | 365 |

### Steps

1. **Enable EST** — Toggle the switch on
2. **Select Signing CA** — Choose a CA with a private key
3. **Configure Authentication** — Set username and password for Basic Auth
4. **Set Validity** — Default certificate lifetime in days
5. **Click Save**

> ⚠️ The signing CA must have a private key. CAs without private keys (imported cert-only) cannot sign EST certificates.

---

## Endpoints

All EST endpoints are served under `/.well-known/est/`.

### CA labels — serving several CAs

Per RFC 7030 §3.2.2, every operation is **also** available under an arbitrary path label, which selects a specific CA:

```
/.well-known/est/<label>/cacerts
/.well-known/est/<label>/simpleenroll
/.well-known/est/<label>/simplereenroll
/.well-known/est/<label>/csrattrs
/.well-known/est/<label>/serverkeygen
```

Configure the mapping in **EST → Settings → CA labels**: each row is a label plus the CA it serves. Label names accept letters, digits, dot, dash and underscore (max 64 characters).

```bash
# Enroll against the CA published under the "branch-office" label
curl -k --user est-user:est-password \
  --data-binary @request.b64 \
  -H "Content-Type: application/pkcs10" \
  https://your-server:8443/.well-known/est/branch-office/simpleenroll
```

**Opt-in and closed by default.** Only CAs explicitly listed are reachable — the feature never exposes every CA in the system to enrollment. A label that is not configured returns **404** and *never* falls back to the default CA, so a client can never be enrolled by an authority it did not address. With no labels configured, only the unlabelled endpoints exist and behaviour is unchanged.

The unlabelled paths keep serving the single CA chosen in **Issuing CA**.

### GET /.well-known/est/cacerts

Retrieve the complete CA certificate hierarchy in PKCS#7 format. **No authentication required.**

The response includes all certificates in the chain from the signing CA up to the root CA, allowing clients to build the complete trust path.

Use this to bootstrap trust — clients fetch the CA certificate before enrollment.

```bash
# Fetch and decode CA certs (returns full chain: signing CA → intermediates → root)
curl -k https://your-server:8443/.well-known/est/cacerts | \
  base64 -d | openssl pkcs7 -inform DER -print_certs
```

### POST /.well-known/est/simpleenroll

Submit a PKCS#10 CSR (base64-encoded) and receive a signed certificate with the full CA chain in a PKCS#7 response (RFC 7030 §4.2.3).

**Requires authentication** (mTLS or Basic Auth).

```bash
# Enroll with Basic Auth
curl -k --user est-user:est-password \
  -H "Content-Type: application/pkcs10" \
  --data-binary @<(openssl req -in client.csr -outform DER | base64) \
  https://your-server:8443/.well-known/est/simpleenroll
```

### POST /.well-known/est/simplereenroll

Renew an existing certificate. Returns the renewed certificate with the full CA chain in a PKCS#7 response (RFC 7030 §4.2.3). **Requires mTLS** — the client must present the certificate being renewed during the TLS handshake.

Since v2.228 the presented certificate must be one this CA issued and still holds, byte for byte, neither revoked (even after deletion) nor expired; a certificate from another CA with the same names is refused. The CSR must keep the certificate's Subject Alternative Names, the renewed record is archived, and a renewal webhook is sent.

```bash
# Re-enroll with mTLS
curl -k --cert client.pem --key client.key \
  -H "Content-Type: application/pkcs10" \
  --data-binary @<(openssl req -in renew.csr -outform DER | base64) \
  https://your-server:8443/.well-known/est/simplereenroll
```

### GET /.well-known/est/csrattrs

Get the CSR attributes (OIDs) recommended by the server. Helps clients construct proper CSRs.

### POST /.well-known/est/serverkeygen

Server generates a key pair and returns both the private key and the certificate with the full CA chain (RFC 7030 §4.2.3). The response is a multipart message containing the PKCS#8 private key and a PKCS#7 certs-only message with the enrolled certificate and issuing CA chain. Useful when the client cannot generate keys locally.

## Full CA Chain in Enrollment Responses

Per RFC 7030 §4.2.3, all enrollment responses (`/simpleenroll`, `/simplereenroll`, `/serverkeygen`) return a PKCS#7 certs-only message that includes the enrolled certificate **and** the complete issuing CA chain (all intermediates up to the root CA).

This allows clients to:
- Build the full trust path without a separate `/cacerts` call
- Validate the certificate chain immediately after enrollment
- Configure TLS servers with the complete chain in a single step

The chain is built by traversing the CA hierarchy from the signing CA to the root, using the `CAService.get_certificate_chain()` method.

---

## Authentication

### Mutual TLS (mTLS) — Recommended

The client presents a certificate during the TLS handshake:

1. UCM's TLS layer requests a client certificate
2. The reverse proxy (Gunicorn/Nginx) passes it via `SSL_CLIENT_CERT` environment variable
3. UCM validates the certificate and authenticates the client

**Requirements:**
- Client must have a valid certificate (typically issued by the same CA or a trusted CA)
- TLS termination must be configured to request and forward client certificates
- The `/simplereenroll` endpoint **requires** mTLS (client must present the certificate being renewed)
- For `/simpleenroll` and `/serverkeygen`, a presented certificate signed by the EST CA must be one the CA still holds: a revoked, superseded or deleted certificate is refused (RFC 7030 §3.3.2). A certificate from another authority the TLS layer trusts is still accepted (since v2.228)

### HTTP Basic Auth — Fallback

Username and password over HTTPS:

1. Client sends `Authorization: Basic <base64>` header
2. UCM validates credentials against the EST configuration
3. Only works for `/simpleenroll` and `/serverkeygen`

Configure credentials in **EST → Settings**.

---

## Usage Examples

### Using OpenSSL

```bash
# Step 1: Fetch CA certificates
curl -k https://your-server:8443/.well-known/est/cacerts | \
  base64 -d > cacerts.p7
openssl pkcs7 -in cacerts.p7 -inform DER -print_certs > ca.pem

# Step 2: Generate key pair and CSR
openssl req -new -newkey rsa:2048 -nodes \
  -keyout device.key -out device.csr \
  -subj "/CN=my-device.example.com/O=MyOrg/C=US"

# Step 3: Enroll (Basic Auth)
CSR_B64=$(openssl req -in device.csr -outform DER | base64 -w 0)
curl -k --user est-user:est-password \
  -H "Content-Type: application/pkcs10" \
  -d "$CSR_B64" \
  https://your-server:8443/.well-known/est/simpleenroll | \
  base64 -d | openssl x509 -inform DER -out device.pem

# Step 4: Verify
openssl verify -CAfile ca.pem device.pem
```

### Using est client (libest)

```bash
estclient -s your-server -p 8443 \
  --srp-user est-user --srp-password est-password \
  -o /tmp/certs --enroll
```

### Re-enrollment (Certificate Renewal)

```bash
# Client presents its current cert for mTLS
curl -k --cert device.pem --key device.key \
  -H "Content-Type: application/pkcs10" \
  -d "$(openssl req -in renew.csr -outform DER | base64 -w 0)" \
  https://your-server:8443/.well-known/est/simplereenroll | \
  base64 -d | openssl x509 -inform DER -out device-renewed.pem
```

### Windows (certutil)

```cmd
certutil -enrollmentServerURL add ^
  "https://your-server:8443/.well-known/est" ^
  kerberos
```

---

## Information Tab

The Information tab in the UCM interface shows:

- **Endpoint URLs** — Copy-paste ready URLs for each EST operation
- **Enrollment Statistics** — Total enrollments, re-enrollments, errors
- **Recent Activity** — Latest EST operations from audit logs

---

## Monitoring

### Dashboard

The Dashboard System Status widget shows:
- **EST** — Enabled/Disabled with the assigned CA name

### Audit Logs

EST operations are logged with these audit actions:
- `certificate.issued` — Certificate enrollment (`/simpleenroll`)
- `certificate.renewed` — Certificate re-enrollment (`/simplereenroll`)
- `est_serverkeygen_request` / `est_serverkeygen_denied` — Server key generation

`/cacerts` retrieval is not audited (public, read-only).

### Logs

```bash
# View EST activity in UCM logs
sudo journalctl -u ucm | grep EST
tail -f /var/log/ucm/ucm.log | grep est
```

---

## TLS Configuration

### Reverse Proxy (Nginx)

For mTLS to work, the reverse proxy must forward **both** the client certificate **and the verification result**:

```nginx
server {
    listen 8443 ssl;
    
    ssl_certificate /path/to/server.pem;
    ssl_certificate_key /path/to/server.key;
    
    # Request client certificate (optional = don't reject if missing)
    ssl_verify_client optional;
    ssl_client_certificate /path/to/ca.pem;
    
    location /.well-known/est/ {
        proxy_pass http://127.0.0.1:5000;
        # The full client certificate (PEM), not just the subject DN
        proxy_set_header X-SSL-Client-Cert   $ssl_client_escaped_cert;
        # REQUIRED since v2.204: explicit verification result — without
        # "SUCCESS" here, the forwarded certificate is ignored (fail-closed)
        proxy_set_header X-SSL-Client-Verify $ssl_client_verify;
    }
}
```

> ⚠️ **Fail-closed verification (since v2.204).** When EST runs behind a TLS-terminating reverse proxy, UCM requires an **explicit verification-success header**: the forwarded client certificate is only honoured when `X-SSL-Client-Verify` (or the `SSL_CLIENT_VERIFY` WSGI variable) is `SUCCESS`. A missing or non-`SUCCESS` value is **not** treated as verified — the certificate is refused and the client falls back to HTTP Basic authentication. Proxies that forward the certificate but not the verify result therefore stop authenticating clients via mTLS after upgrading to v2.204: add the `X-SSL-Client-Verify` header shown above.
>
> The proxy's IP (or its network as a CIDR, since v2.224) must also be listed in `UCM_TRUSTED_PROXIES` (see the gate above) — client-cert headers from any other peer are ignored and logged as a spoof attempt.

### Gunicorn (Direct)

UCM's built-in Gunicorn server handles TLS directly:
- Client certificate verification is configured via `--ca-certs`
- The `SSL_CLIENT_CERT` environment variable is set automatically

---

## Troubleshooting

### EST Endpoints Return 404

**Cause:** EST is not enabled or no signing CA configured.

**Fix:**
1. Navigate to EST → Settings
2. Enable EST and select a signing CA
3. Save configuration

### Authentication Failed (401)

**Causes:**
- Invalid username/password for Basic Auth
- Client certificate not trusted (mTLS)
- Missing `SSL_CLIENT_CERT` environment variable
- Behind a reverse proxy: missing or non-`SUCCESS` `X-SSL-Client-Verify` header (fail-closed since v2.204)
- Behind a reverse proxy: proxy IP not listed in `UCM_TRUSTED_PROXIES`

**Fix:**
- Verify credentials in EST Settings
- Check that client cert is issued by a trusted CA
- Verify the reverse proxy forwards **both** the client certificate and `X-SSL-Client-Verify: $ssl_client_verify` (see [Reverse Proxy (Nginx)](#reverse-proxy-nginx))
- Add the proxy IP (or CIDR network) to `UCM_TRUSTED_PROXIES`
- Check the logs: `EST: SSL_CLIENT_VERIFY=... — refusing client cert` means the certificate arrived without a verification-success result; `EST: ignoring SSL_CLIENT_CERT from untrusted peer` means the peer is not a trusted proxy

### simplereenroll Fails

**Cause:** Re-enrollment requires mTLS — the client must present its current certificate.

**Fix:**
```bash
# Include --cert and --key flags
curl -k --cert client.pem --key client.key \
  -H "Content-Type: application/pkcs10" \
  --data-binary @csr.pem \
  https://your-server:8443/.well-known/est/simplereenroll
```

### Certificate Not Signed by Expected CA

**Cause:** Wrong signing CA configured.

**Fix:** Go to EST → Settings and verify the Signing CA selection.

---

## Security Considerations

### Transport Security
EST operates exclusively over HTTPS. All communication is encrypted and authenticated.

### mTLS Best Practice
- Use mTLS authentication whenever possible
- Basic Auth should only be used as a fallback
- Re-enrollment always requires mTLS (by design)

### CSR-Supplied Extensions Are Capped (since v2.204)
Extended Key Usages carried in an enrollment CSR are **capped to the profile of the resolved certificate type** — an EST enrollee can request fewer EKUs than the profile allows, but never additional ones (e.g. no code-signing EKU through an EST device enrollment). `anyExtendedKeyUsage` and Smartcard Logon are never honoured from a CSR, and a CSR whose EKUs are all disallowed still receives the profile's EKU extension rather than a certificate with no EKU restriction at all. The RSA ≥ 2048 / NIST P-256+ key-strength floor applies to every EST enrollment as well.

### Credential Storage
- Basic Auth credentials are stored in UCM's system configuration
- Passwords are stored as salted hashes (never in plaintext or reversible form)

---

## Related Documentation

- [SCEP Server](SCEP-Server) — Legacy enrollment protocol
- [ACME Support](ACME-Support) — ACME protocol for automated enrollment
- [Certificate Operations](Certificate-Operations) — Certificate lifecycle management
- [CA Management](CA-Management) — Configure signing CAs
- [mTLS Authentication](MTLS-Authentication) — Mutual TLS setup guide
- [Security](Security) — Security features overview

---

## Standards Compliance

- ✅ **RFC 7030** — Enrollment over Secure Transport (incl. §3.2.2 CA labels, §4.4 server-side key generation)
- ✅ **RFC 5272** — CMC (Certificate Management over CMS)
- ✅ **RFC 2986** — PKCS#10 (Certificate Request Syntax)

---

**Need Help?** See [Troubleshooting](Troubleshooting) or [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
