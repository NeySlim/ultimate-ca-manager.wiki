# Certificate Export

## Export Formats

UCM supports multiple export formats via the unified ExportModal and API.

### Web UI Export

1. Open a certificate detail (click row or floating window)
2. Click the **Export** button
3. The export dialog shows a grid of formats:
   - **PEM** — Certificate in PEM format, optionally with private key and chain
   - **DER** — Binary DER format (certificate only)
   - **PKCS#12** — Password-protected archive (.p12/.pfx) with certificate + key
   - **PKCS#7** — Certificate chain in PKCS#7 format (.p7b)
   - **JKS** — Password-protected Java KeyStore with certificate + key (refused in FIPS mode)
   - **Private key**: the key alone (.key), optionally password-protected
   - **Hybrid bundle**: for a related pair (RFC 9763), both certificates and keys in a .zip

   The chain is added to PEM with the **Include CA chain** box, not as a separate format.
4. Click **Download** to save the file

**Root CA in chains (since v2.230).** PEM, PKCS#7, PKCS#12/PFX and JKS exports carry the intermediate certificates but omit the self-signed Root CA unless **Include Root CA** is ticked (API: `include_root: true`). The option applies to account and user-certificate exports too; deployment full chains have their own per-binding setting (see [Deploy Hooks](Deploy-Hooks)). The issuer chain is rebuilt from key identifiers and verified signatures, so homonymous CAs and rollover certificates cannot produce a wrong chain.

**Chain to present (since v2.247).** When a CA on the certificate's path has [cross-certificates](CA-Management#cross-signed-ca-certificates-since-v2247), the export dialog shows **Chain to present**: **Default** (the chain UCM serves: the served cross-certificate when there is one), **Self-signed root**, or one cross-certificate, even one that is not served. API: `chain_variant` = `auto`, `primary` or `cross:<id>` on certificate and CA exports; the variants of a certificate are listed in `chain_status.variants` of `GET /api/v2/certificates/{id}`, those of a CA by `GET /api/v2/cas/{id}/chain-variants`. The export of all CAs takes `chain_variant` = `primary` (default), `auto`, `all` or `cross:<id>` to add cross-certificates after each CA certificate.

**Export passwords (since v2.230).** Every export that encrypts a bundle (PKCS#12, PFX, JKS, or a password-protected key) requires a password of 8 to 256 characters, except the key export of a pending CSR; the rule is published at `GET /api/v2/export/password-policy`. The downloaded file name is sanitised from the certificate name.

**RBAC**: Since v2.204, exporting a certificate's **private key** (the `include_key` option, or any key-carrying format: `pkcs12`/`pfx`/`key`/`jks`) requires the **`read:private_keys` scope**, which among the built-in roles only Admin holds (groups cannot grant it; since 2.243 a custom role can). `write:certificates` alone, which the built-in operator role holds, no longer grants direct key export. Roles without `read:private_keys` must go through the approval-gated [Key Recovery](Key-Recovery) flow instead; certificate-only exports (PEM, DER, PKCS#7, chain) are unaffected.

> **Upgrade note (v2.204):** operators can no longer export certificate private keys directly. Where direct export is required, use an admin account or an admin-scoped API key, or since 2.243 a custom role that grants `read:private_keys` (a group cannot); otherwise route the request through Key Recovery. This closes the bypass that made the four-eyes Key Recovery approval pointless.

**CA private keys** follow the same rule since 2.243: exporting a CA's key (`include_key`, or the `pkcs12`/`pfx`/`key`/`jks` formats on `/api/v2/cas/<id>/export`) requires `read:private_keys` on top of `write:cas`. An operator can export a CA certificate and its chain, not its key. Before 2.243 `write:cas` alone was enough, so an operator could export any CA key.

**Audit (since 2.243).** Every certificate or CA private key export is recorded in the audit log as `private_key_exported`, with the user, the format and whether the file was password-protected.

### API Export

All exports accept an API key (`X-API-Key` header) or a browser session. The examples use an API key; with a session cookie, POST requests also need the `X-CSRF-Token` header returned at login.

**PEM Format:**
```bash
# Certificate only
curl -H "X-API-Key: $UCM_API_KEY" \
  "https://ucm.example.com/api/v2/certificates/123/export?format=pem"

# With private key (unencrypted PEM, requires read:private_keys)
curl -H "X-API-Key: $UCM_API_KEY" \
  "https://ucm.example.com/api/v2/certificates/123/export?format=pem&include_key=true"

# With chain (intermediates; add include_root=true for the Root CA)
curl -H "X-API-Key: $UCM_API_KEY" \
  "https://ucm.example.com/api/v2/certificates/123/export?format=pem&include_chain=true&include_root=true"
```

**DER Format:**
```bash
curl -H "X-API-Key: $UCM_API_KEY" \
  "https://ucm.example.com/api/v2/certificates/123/export?format=der"
```

**PKCS#12 (.p12/.pfx):**
```bash
curl -X POST \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"format": "pkcs12", "password": "your-password"}' \
  https://ucm.example.com/api/v2/certificates/123/export
```

**PKCS#12 compatibility mode (since v2.222).** UCM's PKCS#12 archives use the OpenSSL 3 profile: PBES2 with AES-256-CBC and PBKDF2-SHA256, HMAC-SHA256 integrity check. Some importers cannot read it and report a wrong password instead: Android 15 and earlier, macOS 14 and earlier (iOS 17 and earlier), Windows Server 2016 and earlier, Java before 8u301 / 11.0.1. Tick **Compatibility mode (3DES/SHA-1)** in the export dialog, or send `"legacy": true` with the password, to get the 3DES/SHA-1 profile these importers accept (the LegacyDES profile of go-pkcs12 and cert-manager). It protects the archive less well than AES-256, so it is a per-export choice, never a stored default. The option exists on every PKCS#12 producer: certificate and CA export, the user portal, mTLS downloads and key recovery.

```bash
curl -X POST \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"format": "pkcs12", "password": "your-password", "legacy": true}' \
  https://ucm.example.com/api/v2/certificates/123/export
```

**JKS (Java KeyStore):**
```bash
# Certificate + key (password required — must be sent via POST body, never the query string)
curl -X POST \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"format": "jks", "password": "your-password"}' \
  https://ucm.example.com/api/v2/certificates/123/export

# With full CA chain
curl -X POST \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"format": "jks", "password": "your-password", "include_chain": true}' \
  https://ucm.example.com/api/v2/certificates/123/export
```

> The `pkcs12`/`pfx`/`jks` formats and passwords are rejected on GET requests (`400`): always POST with a JSON body so the password never appears in URLs or access logs. All of these formats also require the `read:private_keys` scope (v2.204).

## Exportable Resources

| Resource | Formats | Notes |
|----------|---------|-------|
| Certificates | PEM (optionally with chain and key), DER, PKCS#12, PKCS#7, JKS, key | Private key requires `read:private_keys` (since v2.204) |
| CAs | PEM, DER, PKCS#7, PKCS#12, PFX, JKS, key | Certificate and chain for `read:cas`; any key-carrying export requires `write:cas` and `read:private_keys` (since 2.243). Bulk CA export is PEM or PKCS#7 only |
| Trust Store | PEM, Bundle PEM, PKCS#7 (`format=p7b`) | Trusted root certificates |

## JKS (Java KeyStore)

JKS is a password-protected Java keystore format used by Java/Tomcat/Spring applications and other JVM-based systems.

### Details

| Property | Value |
|----------|-------|
| File extension | `.jks` |
| MIME type | `application/x-java-keystore` |
| Password | Required |
| Private key | Always included |
| FIPS mode | Refused |
| CA chain | Optional (`include_chain=true`) |
| Key format | PKCS#8 (DER) |
| Certificate format | X.509 (DER) |
| Alias | Auto-generated from certificate name (lowercase, hyphens) |
| Library | pyjks |

### How It Works

1. Certificate and private key are converted to DER format
2. If chain is requested, the CA hierarchy is traversed from the leaf; the Root CA is added only with `include_root` (since v2.230)
3. A `PrivateKeyEntry` is created with an auto-generated alias
4. The keystore is serialized with the provided password

### Use Cases

- **Apache Tomcat** — `server.xml` keystore configuration
- **Spring Boot** — `server.ssl.key-store` property
- **Java applications** — `javax.net.ssl.keyStore` system property
- **WildFly/JBoss** — SSL/TLS subsystem configuration
- **Android** — App signing and debug keystores

### Example: Tomcat Configuration

```xml
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
    SSLEnabled="true"
    keystoreFile="/path/to/certificate.jks"
    keystorePass="your-password"
    keyAlias="my-cert" />
```

### RBAC

JKS export always includes the private key and therefore requires the `read:private_keys` permission (since v2.204), held by the admin role or, since 2.243, granted by a custom role. Roles without it must use the [Key Recovery](Key-Recovery) approval flow.

See [Certificate-Operations](Certificate-Operations) for more.
