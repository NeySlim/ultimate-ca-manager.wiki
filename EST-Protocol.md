# EST Protocol

**Version:** 3.11  
**Status:** ✅ Production Ready  
**RFC:** [RFC 7030](https://datatracker.ietf.org/doc/html/rfc7030)

---

## Overview

**Enrollment over Secure Transport (EST)** provides certificate enrollment, re-enrollment, and CA certificate retrieval over HTTPS. EST is the modern successor to SCEP, offering stronger security through mutual TLS (mTLS) authentication and standard HTTPS transport.

### Why EST?

| Feature | EST | SCEP |
|---------|-----|------|
| Transport | HTTPS (TLS) | HTTP or HTTPS (HTTPS in UCM, plain HTTP as an option) |
| Authentication | mTLS + Basic Auth | Challenge password |
| Standard | RFC 7030 (2013) | RFC 8894 (2020, but legacy protocol) |
| Key generation | Server-side option | Client-only |
| Renewal | mTLS re-enrollment | Re-enrollment |
| Security | Strong (TLS-based) | Weaker (shared secret) |
| Recommendation | ✅ Preferred for new deployments | Legacy devices only |

---

## Features

### RFC 7030 Compliant
- `/cacerts`: CA certificate retrieval (returns complete CA hierarchy)
- `/simpleenroll`: Certificate enrollment (returns the issued certificate; the CA chain only when enabled, see [below](#ca-chain-in-enrollment-responses))
- `/simplereenroll`: Certificate re-enrollment / renewal (same response as `/simpleenroll`)
- `/csrattrs`: CSR attributes discovery
- `/serverkeygen`: Server-side key generation (returns the private key and the issued certificate)

Since 2.243 re-enrolment and server key generation also accept a Windows-shaped request (Basic Constraints `CA:FALSE` with a path length).

### Authentication
- **Mutual TLS (mTLS)**: client certificate authentication (strongest)
- **HTTP Basic Auth**: username/password fallback over HTTPS

> **Since v2.142, proxy-injected mTLS is gated.** EST mTLS client certificates passed via `X-SSL-Client-*` (or equivalent) headers are only honoured when the request originates from an IP listed in the `UCM_TRUSTED_PROXIES` environment variable (comma-separated IP addresses or, since v2.224, CIDR networks; defaults to loopback). Direct hits without TLS termination by UCM no longer accept proxy-injected client cert headers. Direct deployments (UCM terminates TLS itself) are unaffected.

### Per-request enable check (since v2.142)

Every EST endpoint (`/cacerts`, `/simpleenroll`, `/simplereenroll`, `/serverkeygen`, `/csrattrs`) enforces the `est_enabled` flag on each request. If EST is disabled, the endpoint returns `503 EST disabled` instead of falling through to the SPA: clients get a deterministic protocol-level error instead of an HTML page. The `/serverkeygen` request body is also size-capped and stricter about content negotiation.

### Monitoring
- Enrollment statistics in the detail of each endpoint (**Endpoints** tab)
- Audit log integration for all EST operations
- The automation health card of the overview charts EST enrollments per day

---

## Configuration

### Navigate to EST

1. Open **Modules → Protocols → EST** in the top bar. The page opens on **Endpoints**: the default endpoint and one row per CA label, with its CA, authentication and state; a row opens its URLs and enrollment counts in the inspector
2. Go to the **Configuration** tab. It holds three sections: **Server Settings**, **CA labels** and **HTTP Basic Authentication**

### Enable EST

| Setting | Description | Default |
|---------|-------------|---------|
| Enable EST Server | Toggle the EST protocol on or off | Off |
| Issuing CA | CA that signs EST-enrolled certificates | (none) |
| Validity | Default validity of EST-enrolled certificates, entered as a duration | 365 days |
| Include CA chain in enroll responses | Append the CA chain to enrollment responses, for legacy clients that build their bundle from the enroll response instead of `/cacerts` | Off |
| Username | HTTP Basic Auth username | (none) |
| Password | HTTP Basic Auth password | (none) |

### Steps

1. **Enable EST**: toggle **Enable EST Server** on
2. **Select Issuing CA**: choose a CA with a private key
3. **Configure Authentication**: set username and password under **HTTP Basic Authentication**
4. **Set Validity**: default certificate lifetime in days
5. **Click Save**

> ⚠️ The signing CA must have a private key. CAs without private keys (imported cert-only) cannot sign EST certificates. Deleting the CA chosen as **Issuing CA**, or reached through a CA label, is refused (409) until the setting names another CA or none.

---

## Endpoints

All EST endpoints are served under `/.well-known/est/`.

### CA labels: serving several CAs

Per RFC 7030 §3.2.2, every operation is **also** available under an arbitrary path label, which selects a specific CA:

```
/.well-known/est/<label>/cacerts
/.well-known/est/<label>/simpleenroll
/.well-known/est/<label>/simplereenroll
/.well-known/est/<label>/csrattrs
/.well-known/est/<label>/serverkeygen
```

Configure the mapping in **EST → Configuration → CA labels**: each row is a label plus the CA it serves. Label names accept letters, digits, dot, dash and underscore (max 64 characters). An operation name (`cacerts`, `simpleenroll`, `simplereenroll`, `fullcmc`, `serverkeygen`, `csrattrs`) is refused as a label; one already stored is ignored, left out of `GET /api/v2/est/config` and dropped on the next save (v2.252).

```bash
# Enroll against the CA published under the "branch-office" label
curl -k --user est-user:est-password \
  --data-binary @request.b64 \
  -H "Content-Type: application/pkcs10" \
  https://your-server:8443/.well-known/est/branch-office/simpleenroll
```

**Opt-in and closed by default.** Only CAs explicitly listed are reachable: the feature never exposes every CA in the system to enrollment. A label that is not configured returns **404** and *never* falls back to the default CA, so a client can never be enrolled by an authority it did not address. With no labels configured, only the unlabelled endpoints exist and behaviour is unchanged.

The unlabelled paths keep serving the single CA chosen in **Issuing CA**.

### GET /.well-known/est/cacerts

Retrieve the complete CA certificate hierarchy in PKCS#7 format. **No authentication required.**

The response includes all certificates in the chain from the signing CA up to the root CA, allowing clients to build the complete trust path.

Use this to bootstrap trust: clients fetch the CA certificate before enrollment.

```bash
# Fetch and decode CA certs (returns full chain: signing CA → intermediates → root)
curl -k https://your-server:8443/.well-known/est/cacerts | \
  base64 -d | openssl pkcs7 -inform DER -print_certs
```

### POST /.well-known/est/simpleenroll

Submit a PKCS#10 CSR (base64-encoded DER) and receive the signed certificate in a base64 PKCS#7 certs-only response (RFC 7030 §4.2.3). The CA chain is added only when **Include CA chain in enroll responses** is on.

Since v2.251 the certificate is signed with the digest matching the CA key (SHA-384 under a P-384 CA, SHA-512 under P-521, SHA-256 under RSA) instead of SHA-256 always; when an [issuance policy](Approval-Workflows) forbids that digest, the closest stronger one the policies allow is used.

**Requires authentication** (mTLS or Basic Auth).

```bash
# Enroll with Basic Auth
curl -k --user est-user:est-password \
  -H "Content-Type: application/pkcs10" \
  --data-binary @<(openssl req -in client.csr -outform DER | base64) \
  https://your-server:8443/.well-known/est/simpleenroll
```

### POST /.well-known/est/simplereenroll

Renew an existing certificate. Returns the renewed certificate in a PKCS#7 response, like `/simpleenroll`. **Requires mTLS**: the client must present the certificate being renewed during the TLS handshake.

Since v2.228 the presented certificate must be one this CA issued and still holds, byte for byte, neither revoked (even after deletion) nor expired; a certificate from another CA with the same names is refused. A CSR with another subject or other Subject Alternative Names is refused with 403; a CSR without SubjectAltName renews the certificate's own SAN, or none when it had none (v2.252). The renewed record is archived, and a renewal webhook is sent. Without a client certificate the answer is 403. A certificate of a [Windows enrollment](Windows-Autoenrollment) profile is refused with 403 (audited `windows_enrollment.refused`): it renews over WSTEP.

Since 3.0 the deploy bindings of the renewed certificate move to the new one and the renewal is deployed. A binding that sends the private key, and the HTTPS listener binding, stay on the previous certificate while UCM holds no key for the new one: they are flagged (`needs_attention`, the bell, the overview queue and the `certificate.binding_left_behind` event) until the key is imported or the binding is set again (see [Deploy Hooks](Deploy-Hooks)). A re-enrollment that waited behind an in-place renewal of the same certificate is refused.

```bash
# Re-enroll with mTLS
curl -k --cert client.pem --key client.key \
  -H "Content-Type: application/pkcs10" \
  --data-binary @<(openssl req -in renew.csr -outform DER | base64) \
  https://your-server:8443/.well-known/est/simplereenroll
```

### GET /.well-known/est/csrattrs

Get the CSR attributes recommended by the server: keyUsage, subjectAltName and extKeyUsage as bare OIDs, the form RFC 9908 §5.2 gives for an attribute asked for without a value (v2.252). A client that needs the former shape, the OIDs inside an extensionRequest attribute (some FortiGate releases), gets it back with `{"csrattrs_legacy_encoding": true}` on `PATCH /api/v2/est/config`.

### POST /.well-known/est/fullcmc

Full CMC is not implemented: the route answers 501 (RFC 7030 §3.2.2).

### POST /.well-known/est/serverkeygen

Server generates a key pair and returns both the private key and the certificate. Useful when the client cannot generate keys locally. The response is a multipart message with two parts:

- the private key. Since v2.251 it takes the issuing CA's strength (RSA-2048 or RSA-3072, P-256 or P-384) in the family of the CSR's key when it is RSA or EC (only its family is used), else in the CA's family (the CA's ML-DSA set under an ML-DSA CA, a NIST curve under an EdDSA CA), and moves to the closest type the [issuance policies](Approval-Workflows) allow. Since v2.252 a client authenticated with mTLS gets its key chosen the same way, ML-DSA under an ML-DSA CA included. Before v2.251 it was always **RSA-2048**
- a PKCS#7 certs-only message with the issued certificate only

The CSR subject must contain a non-empty CN (400 otherwise). The subject and requested extensions of the CSR are kept; its public key is replaced by the generated one.

#### How the key is returned (since v2.252)

- **Without a key identifier in the CSR** (Basic or mTLS): the key comes as an unencrypted PKCS#8 `PrivateKeyInfo` (`application/pkcs8`), protected by TLS only (RFC 7030 §4.4.2).
- **With `AsymmetricDecryptKeyIdentifier`** naming the key of the mTLS client certificate (its subject key identifier): the key comes as `application/pkcs7-mime; smime-type=server-generated-key`, an RFC 5958 key package (`id-ct-KP-aKeyPackage`) in a SignedData with content-type and message-digest signed attributes, then enveloped to the client certificate. An identifier sent over Basic, or one that does not match the client certificate, is refused with 400.
- **`DecryptKeyIdentifier`** (a symmetric key) is not supported and is refused with 400.

**EST key generator.** The key package is signed by an `EST key generator` certificate that the issuing CA issues on first use, HSM CAs included. It is valid 1 year (never beyond the CA), carries `digitalSignature` only, is reissued automatically when it is revoked, less than 30 days remain or the CA certificate changes, and travels in the SignedData so the client can chain it to `/cacerts`. Its key mirrors the CA (RSA-3072 under RSA, the CA's curve under EC, the CA's ML-DSA set under ML-DSA, Ed25519 under an EdDSA CA, Ed448 included). It is listed with the CA's certificates and can be revoked like a delegated OCSP responder; while it exists, the CA cannot be deleted until it is revoked and deleted. Migration 132 adds the `est_signer_certs` table that names the current one; backups carry the certificate but not that table, so a restored installation issues a new one on first use.

**Envelope.** The client certificate must allow it:

- **Key transport** (RSA): an RSA key of at least 2048 bits whose key usage, when present, includes `keyEncipherment`; RSAES-OAEP with SHA-1, SHA-224, SHA-256, SHA-384 or SHA-512 (default SHA-256). RSAES-PKCS1-v1_5 is used only when the client lists no usable OAEP; in [FIPS mode](FIPS-Mode) it is refused, OAEP with SHA-1 stays accepted.
- **Key agreement** (EC): ephemeral-static ECDH (RFC 5753, `dhSinglePass-stdDH` or `-cofactorDH` with a SHA-2 KDF and an AES key wrap) on a NIST P or Brainpool curve whose key usage, when present, includes `keyAgreement`.
- **Algorithms** follow the CSR's `SMIMECapabilities` attribute in the client's order of preference. The content cipher is AES-128, AES-192 or AES-256 in CBC mode, with AES-CBC as fallback when no listed content cipher is available; without the attribute, UCM uses AES-256-CBC with OAEP SHA-256 or ECDH SHA-256 and AES-256 key wrap. A list naming only key transport or agreement algorithms UCM lacks is refused with 400, naming the supported ones.

> **Upgrade note (2.252):** clients that read the old password-encrypted PKCS#8 (Basic) or the old CMS (mTLS) must change. Without `AsymmetricDecryptKeyIdentifier` the key now comes unencrypted; with it, the client takes the key from the RFC 5958 package and verifies it with the `EST key generator` certificate the SignedData carries.

## Requests held for approval (3.0)

When a policy that requires approval covers the request, `simpleenroll`, `simplereenroll` and `serverkeygen` answer **202 Accepted** with `Retry-After` (300 seconds, setting `est_retry_after_seconds`), as RFC 7030 §4.2.3 describes. The request waits in **Approvals** (see [Approval Workflows](Approval-Workflows)). The client sends the same request again: the same CSR from the same identity finds its pending request, and gets the certificate once it is approved, or 403 once it is rejected. After an expiry the next request starts a new one. In 2.x such a policy did not hold EST requests: before upgrading, check that your clients retry on 202.

## CA Chain in Enrollment Responses

As RFC 7030 §4.2.3 specifies, `/simpleenroll` and `/simplereenroll` return only the issued certificate by default; clients get the CA chain from `/cacerts`. Turning on **Include CA chain in enroll responses** in **EST → Configuration → Server Settings** appends the issuing CA chain to those two responses. The `/serverkeygen` certificate part always holds the issued certificate only.

---

## Authentication

### Mutual TLS (mTLS): Recommended

The client presents a certificate during the TLS handshake:

1. When UCM terminates TLS itself, it requests a client certificate on port 8443 only while client certificate authentication is enabled (Settings → Security, see [mTLS Authentication](MTLS-Authentication)); the certificate is validated against the trusted CA chosen there and the CAs below it only. Since v2.252 that CA is the only trust anchor: a device re-enrolling with a certificate from its parent or a sibling CA is refused at the handshake on 8443, so choose their common parent as trusted CA
2. Behind a TLS-terminating reverse proxy, the proxy validates the certificate and forwards it in the `X-SSL-Client-Cert` and `X-SSL-Client-Verify` headers (see [Reverse Proxy (Nginx)](#reverse-proxy-nginx))
3. UCM checks the certificate against the EST CA's records and authenticates the client

**Requirements:**
- Client must have a valid certificate (typically issued by the same CA or a trusted CA)
- TLS termination must be configured to request and forward client certificates
- The `/simplereenroll` endpoint **requires** mTLS (client must present the certificate being renewed)
- For `/simpleenroll` and `/serverkeygen`, a presented certificate signed by the EST CA must be one the CA still holds: a revoked, superseded or deleted certificate is refused (RFC 7030 §3.3.2). Since v2.252 a certificate that another CA of this server revoked, or holds as expired, or that was issued under a revoked CA, is refused too; a certificate from an authority UCM does not know is left to the TLS layer
- **tls-unique** (RFC 7030 §3.5): a CSR that carries a `challengePassword` must hold the `tls-unique` value of its TLS 1.2 connection to UCM, and is refused with 400 when the value differs or cannot be checked (TLS 1.3, a proxy in front). A client that puts a password there instead keeps enrolling with `{"ignore_challenge_password": true}` on `PATCH /api/v2/est/config`
- A CSR whose key was revoked as compromised is refused with 400, and enrollment refusals come as `text/plain` with the reason (RFC 8951 §5)

### HTTP Basic Auth: Fallback

Username and password over HTTPS:

1. Client sends `Authorization: Basic <base64>` header
2. UCM validates credentials against the EST configuration
3. Only works for `/simpleenroll` and `/serverkeygen`
4. With `{"allow_empty_username": true}` on `PATCH /api/v2/est/config`, an empty username with the password alone is accepted (RFC 7030 §3.2.3, v2.252)

Configure credentials in **EST → Configuration → HTTP Basic Authentication**.

Since 3.11 a username, or the empty username allowed, needs a password: HTTP Basic stays off without one. `PATCH /api/v2/est/config` answers `400` with `details.reason` `est_password_required` when it changes `username`, `password` or `allow_empty_username` and leaves a username, or the empty username allowed, without a password saved or sent, and `est_username_invalid` for a new username containing a colon. The username is stored without its surrounding spaces. A configuration saved before with a username and no password is not changed and stays saveable while those fields are left as they are; the settings say **A username is saved without a password: password authentication is off.** Save a password, or clear the username to keep certificate authentication only.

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
  base64 -d | openssl pkcs7 -inform DER -print_certs -out device.pem

# Step 4: Verify
openssl verify -CAfile ca.pem device.pem
```

### Using est client (libest)

Use `estclient` with HTTP Basic credentials or a client certificate. Its TLS-SRP options do not apply: UCM does not offer TLS-SRP.

### Re-enrollment (Certificate Renewal)

```bash
# Client presents its current cert for mTLS
curl -k --cert device.pem --key device.key \
  -H "Content-Type: application/pkcs10" \
  -d "$(openssl req -in renew.csr -outform DER | base64 -w 0)" \
  https://your-server:8443/.well-known/est/simplereenroll | \
  base64 -d | openssl pkcs7 -inform DER -print_certs -out device-renewed.pem
```

### Windows

Windows has no built-in EST client: `certutil -enrollmentServerURL` registers a certificate enrollment web service (WSTEP), not an EST server. For Windows machines, use [Windows Autoenrollment](Windows-Autoenrollment).

---

## Endpoints Tab

The **Endpoints** tab of the EST page lists the default endpoint and each CA label. A row opens in the inspector with:

- **Properties**: CA, authentication, state and certificate validity
- **Endpoints**: copy-paste ready URLs for each EST operation
- **Summary**: total, successful and failed enrollments (also shown above the list)

![EST endpoints](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/est.png)

---

## Monitoring

### Overview

The automation health card of the overview charts the EST enrollments of each day, succeeded and failed. `GET /api/v2/dashboard/system-status` reports `est` online once EST is enabled and a CA is configured; it does not check that CA.

### Audit Logs

EST operations are logged with these audit actions:
- `certificate.issued`: Certificate enrollment (`/simpleenroll`)
- `certificate_renewed`: Certificate re-enrollment (`/simplereenroll`)
- `est_serverkeygen_request` / `est_serverkeygen_denied`: Server key generation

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
    listen 443 ssl;
    
    ssl_certificate /path/to/server.pem;
    ssl_certificate_key /path/to/server.key;
    
    # Request client certificate (optional = don't reject if missing)
    ssl_verify_client optional;
    ssl_client_certificate /path/to/ca.pem;
    
    location /.well-known/est/ {
        proxy_pass https://127.0.0.1:8443;
        # The full client certificate (PEM), not just the subject DN
        proxy_set_header X-SSL-Client-Cert   $ssl_client_escaped_cert;
        # REQUIRED since v2.204: explicit verification result; without
        # "SUCCESS" here, the forwarded certificate is ignored (fail-closed)
        proxy_set_header X-SSL-Client-Verify $ssl_client_verify;
    }
}
```

> ⚠️ **Fail-closed verification (since v2.204).** When EST runs behind a TLS-terminating reverse proxy, UCM requires an **explicit verification-success header**: the forwarded client certificate is only honoured when `X-SSL-Client-Verify` (or the `SSL_CLIENT_VERIFY` WSGI variable) is `SUCCESS`. A missing or non-`SUCCESS` value is **not** treated as verified: the certificate is refused and the client falls back to HTTP Basic authentication. Proxies that forward the certificate but not the verify result therefore stop authenticating clients via mTLS after upgrading to v2.204: add the `X-SSL-Client-Verify` header shown above.
>
> Since 2.243 the forwarded certificate may be raw PEM, URL-encoded PEM (`$ssl_client_escaped_cert`), PEM folded on spaces (Apache) or bare base64 DER. Before 2.243 the URL-encoded form shown above could not be read.
>
> The proxy's IP (or its network as a CIDR, since v2.224) must also be listed in `UCM_TRUSTED_PROXIES` (see the gate above); client-cert headers from any other peer are ignored and logged as a spoof attempt.

### Gunicorn (Direct)

When clients connect to UCM directly, UCM's own TLS listener (port 8443) handles client certificates. It asks for one only while client certificate authentication is enabled in **Settings → Security**, and verifies it against the trusted CA selected there. See [mTLS Authentication](MTLS-Authentication).

---

## Troubleshooting

### EST Endpoints Return 503 or 404

**Causes:**
- `503 EST disabled`: EST is switched off
- `503 EST not configured`: no Issuing CA is selected
- `404 Unknown EST label`: the path uses a CA label that is not configured

**Fix:**
1. Navigate to **EST → Configuration**
2. Enable EST and select an Issuing CA (or add the label under CA labels)
3. Save configuration

### Authentication Failed (401)

**Causes:**
- Invalid username/password for Basic Auth
- Client certificate not trusted (mTLS)
- Behind a reverse proxy: missing or non-`SUCCESS` `X-SSL-Client-Verify` header (fail-closed since v2.204)
- Behind a reverse proxy: proxy IP not listed in `UCM_TRUSTED_PROXIES`

**Fix:**
- Verify credentials in **EST → Configuration → HTTP Basic Authentication**
- Check that client cert is issued by a trusted CA
- Verify the reverse proxy forwards **both** the client certificate and `X-SSL-Client-Verify: $ssl_client_verify` (see [Reverse Proxy (Nginx)](#reverse-proxy-nginx))
- Add the proxy IP (or CIDR network) to `UCM_TRUSTED_PROXIES`
- Check the logs: `EST: SSL_CLIENT_VERIFY=..., refusing client cert` means the certificate arrived without a verification-success result; `EST: ignoring SSL_CLIENT_CERT from untrusted peer` means the peer is not a trusted proxy

### simplereenroll Fails

**Cause:** Re-enrollment requires mTLS: the client must present its current certificate.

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

**Fix:** Go to **EST → Configuration** and verify the Issuing CA selection (or the CA mapped to the label the client uses).

---

## Security Considerations

### Transport Security
EST operates exclusively over HTTPS. All communication is encrypted and authenticated.

### mTLS Best Practice
- Use mTLS authentication whenever possible
- Basic Auth should only be used as a fallback
- Re-enrollment always requires mTLS (by design)

### CSR-Supplied Extensions Are Capped (since v2.204)
Extended Key Usages carried in an enrollment CSR are **capped to the profile of the resolved certificate type**: an EST enrollee can request fewer EKUs than the profile allows, but never additional ones (e.g. no code-signing EKU through an EST device enrollment). `anyExtendedKeyUsage` and Smartcard Logon are never honoured from a CSR, and a CSR whose EKUs are all disallowed still receives the profile's EKU extension rather than a certificate with no EKU restriction at all. The RSA ≥ 2048 / NIST P-256+ key-strength floor applies to every EST enrollment as well.

### Credential Storage
- Basic Auth credentials are stored in UCM's system configuration
- Passwords are stored as salted hashes (never in plaintext or reversible form)

---

## Related Documentation

- [SCEP Server](SCEP-Server): legacy enrollment protocol
- [ACME Support](ACME-Support): ACME protocol for automated enrollment
- [Certificate Operations](Certificate-Operations): certificate lifecycle management
- [CA Management](CA-Management): configure signing CAs
- [mTLS Authentication](MTLS-Authentication): mutual TLS setup guide
- [Security](Security): security features overview

---

## Standards Compliance

- ✅ **RFC 7030**: Enrollment over Secure Transport (incl. §3.2.2 CA labels, §4.4 server-side key generation)
- ✅ **RFC 2986**: PKCS#10 (Certificate Request Syntax)

---

**Need Help?** See [Troubleshooting](Troubleshooting) or [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
