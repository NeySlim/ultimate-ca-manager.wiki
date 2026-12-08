# Certificate Export

**Version:** 3.7

## Export Formats

UCM exports a certificate from its inspector or a detached window, and through the API.

### Web UI Export

1. On the **Certificates** page, click the certificate's row: it opens in the inspector (also from a detached window)
2. Click **Export** in the heading of the inspector
3. The export dialog shows the formats as cards:
   - **PEM**: base64 text, optionally with the chain and the private key (**Include private key**)
   - **DER**: binary ASN.1, the certificate alone
   - **PKCS#12**: certificate and key in a password-protected archive (.p12/.pfx)
   - **PKCS#7**: certificates only (.p7b)
   - **JKS**: Java keystore, certificate and key, password-protected (refused in FIPS mode)
   - **Private Key**: the key alone, PEM
   - **Hybrid bundle**: for a related pair (RFC 9763), a ZIP with both certificates of the pair (and their keys when both are held)

   A format that needs the key stays listed but greyed, saying why (*Private key absent*, *Key export not allowed*). The chain is added with **Include the certification chain** (on by default), not as a separate format; **Include Root CA** adds the self-signed root. A **Structure preview** shows what the file will hold.
4. Click **Download** to save the file

The Certificates page also exports, without keys, the ticked rows as PEM and the list itself as PEM, CSV or JSON (the CSV and JSON exports walk the whole filtered list, up to 10 000 rows). A file named after an object with non-ASCII characters keeps them.

**Root CA in chains (since v2.230).** PEM, PKCS#7, PKCS#12/PFX and JKS exports carry the intermediate certificates but omit the self-signed Root CA unless **Include Root CA** is ticked (API: `include_root: true`). The option applies to account and user-certificate exports too; deployment full chains have their own per-binding setting (see [Deploy Hooks](Deploy-Hooks)). The issuer chain is rebuilt from key identifiers and verified signatures, so homonymous CAs and rollover certificates cannot produce a wrong chain.

**Chain to present (since v2.247).** When a CA on the certificate's path has [cross-certificates](CA-Management#cross-signed-ca-certificates-since-v2247), the export dialog shows **Chain to present** under the chain box: **Default (the chain UCM serves)** (the served cross-certificate when there is one), **Self-signed root**, or one cross-certificate, even one that is not served. API: `chain_variant` = `auto`, `primary` or `cross:<id>` on certificate and CA exports; the variants of a certificate are listed in `chain_status.variants` of `GET /api/v2/certificates/{id}`, those of a CA by `GET /api/v2/cas/{id}/chain-variants`. The export of all CAs takes `chain_variant` = `primary` (default), `auto`, `all` or `cross:<id>` to add cross-certificates after each CA certificate.

**Export passwords.** Every export that encrypts a bundle (PKCS#12, PFX, JKS, or a password-protected key) requires a password of 8 to 256 characters (at most 1023 bytes in UTF-8); the rule is published at `GET /api/v2/export/password-policy`. In 3.0 the rule holds on every key export, the CSR key export included: a password outside it, or a value such as `0`, `false`, `[]` or `{}`, answers `400` instead of returning the key in clear. A PEM export with the key and a password writes the key as PKCS#8 encrypted with that password. In the dialog the password field shows for PKCS#12 and JKS; a PEM with the key or the key alone are written in clear from the dialog, and encrypted through the API.

**RBAC**: Since v2.204, exporting a certificate's **private key** (the `include_key` option, or any key-carrying format: `pkcs12`/`pfx`/`key`/`jks`) requires the **`read:private_keys` scope**, which among the built-in roles only Admin holds (groups cannot grant it; since 2.243 a custom role can). `write:certificates` alone, which the built-in operator role holds, no longer grants direct key export. Roles without `read:private_keys` must go through the approval-gated [Key Recovery](Key-Recovery) flow instead; certificate-only exports (PEM, DER, PKCS#7, chain) are unaffected.

**CA private keys** follow the same rule since 2.243: exporting a CA's key (`include_key`, or the `pkcs12`/`pfx`/`key`/`jks` formats on `/api/v2/cas/<id>/export`) requires `read:private_keys` on top of `write:cas`. An operator can export a CA certificate and its chain, not its key.

**Audit (since 2.243).** Every certificate or CA private key export is recorded in the audit log as `private_key_exported`, with the user, the format and whether the file was password-protected.

### API Export

All exports accept an API key (`X-API-Key` header) or a browser session. The examples use an API key; with a session cookie, POST requests also need the `X-CSRF-Token` header returned at login.

**Where the options go (3.0).** The exports that can return a private key (`/certificates/{id}/export`, `/cas/{id}/export`, `/user-certificates/{id}/export`, `/csrs/{id}/export`, `/mtls/certificates/{id}/download`, `/key-recovery/{id}/recover`) read only the options they list, spelled exactly: from the query string of a GET, or from the JSON object body of a POST whose query string stays empty. A private key leaves only through a POST: a GET with `include_key=true` or `format=key`, `pkcs12`, `pfx` or `jks` answers `400`. A body on a GET, a form body, an unknown or repeated option, a value of another type (booleans are JSON booleans in a body, `true` or `false` in a query string) and an option the format cannot carry (the key with DER or PKCS#7, the chain with DER) also answer `400`. See [API Reference](API-Reference).

**PEM Format:**
```bash
# Certificate only
curl -H "X-API-Key: $UCM_API_KEY" \
  "https://ucm.example.com/api/v2/certificates/123/export?format=pem"

# With private key (POST only, requires read:private_keys); add "password" to encrypt the key
curl -X POST \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"format": "pem", "include_key": true, "password": "your-password"}' \
  https://ucm.example.com/api/v2/certificates/123/export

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

**PKCS#12 compatibility mode.** UCM's PKCS#12 archives use the OpenSSL 3 profile: PBES2 with AES-256-CBC and PBKDF2-SHA256, HMAC-SHA256 integrity check. Some importers cannot read it and report a wrong password instead: Android 15 and earlier, macOS 14 and earlier (iOS 17 and earlier), Windows Server 2016 and earlier, Java before 8u301 / 11.0.1. Tick **Compatibility mode (3DES/SHA-1)** in the export dialog, or send `"legacy": true` with the password, to get the 3DES/SHA-1 profile these importers accept (the LegacyDES profile of go-pkcs12 and cert-manager). It protects the archive less well than AES-256, so it is a per-export choice, never a stored default. The option exists on every PKCS#12 producer: certificate and CA export, the User Certificates page, mTLS downloads and key recovery.

```bash
curl -X POST \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"format": "pkcs12", "password": "your-password", "legacy": true}' \
  https://ucm.example.com/api/v2/certificates/123/export
```

**JKS (Java KeyStore):**
```bash
# Certificate + key (password required, in the POST body, never the query string)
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

> The `pkcs12`/`pfx`/`jks`/`key` formats, `include_key` and passwords are rejected on GET requests (`400`): always POST with a JSON body so the password never appears in URLs or access logs. All of these formats also require the `read:private_keys` scope. ML-DSA keys cannot be written into PKCS#12 or JKS yet: export them as PEM with the private key.

## Exportable Resources

| Resource | Formats | Notes |
|----------|---------|-------|
| Certificates | PEM (optionally with chain and key), DER, PKCS#12, PKCS#7, JKS, key, hybrid bundle | Private key requires `read:private_keys` |
| CAs | PEM, DER, PKCS#7, PKCS#12, PFX, JKS, key | Certificate and chain for `read:cas`; any key-carrying export requires `write:cas` and `read:private_keys`. `include_key` and `include_chain` must be JSON booleans in a body (`true` or `false` in a query string), else `400`. Bulk CA export is PEM or PKCS#7 only |
| Trust Store | PEM, Bundle PEM, PKCS#7 (`format=p7b`) | Certificates only; the bundle follows the expiry and purpose filters of the table |

A bulk export skips an unreadable row and names it in `X-Skipped-Certificates` or `X-Skipped-CAs` (first 100, total in `-Count`); `404` when none is readable. `X-Exported-Count` gives the number of certificates in the file.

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

- **Apache Tomcat**: `server.xml` keystore configuration
- **Spring Boot**: `server.ssl.key-store` property
- **Java applications**: `javax.net.ssl.keyStore` system property
- **WildFly/JBoss**: SSL/TLS subsystem configuration
- **Android**: app signing and debug keystores

### Example: Tomcat Configuration

```xml
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
    SSLEnabled="true"
    keystoreFile="/path/to/certificate.jks"
    keystorePass="your-password"
    keyAlias="my-cert" />
```

### RBAC

JKS export always includes the private key and therefore requires the `read:private_keys` permission, held by the admin role or granted by a custom role. Roles without it must use the [Key Recovery](Key-Recovery) approval flow.

See [Certificate-Operations](Certificate-Operations) for more.
