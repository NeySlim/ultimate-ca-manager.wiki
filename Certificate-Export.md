# Certificate Export

**Version:** 2.50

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

## Exportable Resources

| Resource | Formats | Notes |
|----------|---------|-------|
| Certificates | PEM, DER, PKCS#12, PKCS#7, Chain PEM | Private key requires write permission |
| CAs | PEM, DER, Chain PEM | CA certificates and chains |
| Trust Store | PEM, Bundle PEM | Trusted root certificates |

See [Certificate-Operations](Certificate-Operations) for more.
