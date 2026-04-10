# Certificate Export

****Version:** 2.112

## Export Formats

UCM supports multiple export formats via the unified ExportModal and API.

### Web UI Export

1. Open a certificate detail (click row or floating window)
2. Click the **Export** button
3. The ExportModal opens with tabs for each format:
   - **PEM** — Certificate in PEM format, optionally with private key and chain
   - **DER** — Binary DER format (certificate only)
   - **PKCS#12** — Password-protected archive (.p12/.pfx) with certificate + key
   - **PKCS#7** — Certificate chain in PKCS#7 format (.p7b)
   - **Chain PEM** — Full certificate chain in PEM format
   - **JKS** — Password-protected Java KeyStore with certificate + key
4. Click **Download** to save the file

**RBAC**: Private key access requires `write:certificates` permission. Users without this permission will see the key toggle disabled.

### API Export

All exports use session cookies or API keys for authentication.

**PEM Format:**
```bash
# Certificate only
curl -b "session=..." \
  https://ucm.example.com/api/v2/certificates/123/export?format=pem

# With private key
curl -b "session=..." \
  https://ucm.example.com/api/v2/certificates/123/export?format=pem&include_key=true

# With chain
curl -b "session=..." \
  https://ucm.example.com/api/v2/certificates/123/export?format=pem&chain=true
```

**DER Format:**
```bash
curl -b "session=..." \
  https://ucm.example.com/api/v2/certificates/123/export?format=der
```

**PKCS#12 (.p12/.pfx):**
```bash
curl -X POST \
  -b "session=..." \
  -H "Content-Type: application/json" \
  -d '{"password": "your-password"}' \
  https://ucm.example.com/api/v2/certificates/123/export/pkcs12
```

**JKS (Java KeyStore):**
```bash
# Certificate + key (password required)
curl -b "session=..." \
  "https://ucm.example.com/api/v2/certificates/123/export?format=jks&password=your-password"

# With full CA chain
curl -b "session=..." \
  "https://ucm.example.com/api/v2/certificates/123/export?format=jks&password=your-password&include_chain=true"
```

## Exportable Resources

| Resource | Formats | Notes |
|----------|---------|-------|
| Certificates | PEM, DER, PKCS#12, PKCS#7, Chain PEM, JKS | Private key requires write permission |
| CAs | PEM, DER, Chain PEM, JKS | CA certificates and chains |
| Trust Store | PEM, Bundle PEM | Trusted root certificates |

## JKS (Java KeyStore)

JKS is a password-protected Java keystore format used by Java/Tomcat/Spring applications and other JVM-based systems.

### Details

| Property | Value |
|----------|-------|
| File extension | `.jks` |
| MIME type | `application/x-java-keystore` |
| Password | Required |
| Private key | Always included |
| CA chain | Optional (`include_chain=true`) |
| Key format | PKCS#8 (DER) |
| Certificate format | X.509 (DER) |
| Alias | Auto-generated from certificate name (lowercase, hyphens) |
| Library | pyjks |

### How It Works

1. Certificate and private key are converted to DER format
2. If chain is requested, the full CA hierarchy is traversed (leaf → root)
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

JKS export always includes the private key and requires `write:certificates` permission.

See [Certificate-Operations](Certificate-Operations) for more.
