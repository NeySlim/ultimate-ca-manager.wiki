# Import & Export

Comprehensive certificate and data import/export capabilities.

## Smart Import

UCM's intelligent import system automatically detects and processes various certificate formats.

### Accessing Import

Navigate to **Import/Export** > **Import** tab.

### Supported Formats

| Format | Extension | Description |
|--------|-----------|-------------|
| PEM | .pem, .crt, .cer | Base64 encoded, most common |
| DER | .der, .cer | Binary format |
| PKCS#7 | .p7b, .p7c | Certificate chain bundle |
| PKCS#12 | .pfx, .p12 | Certificate + private key |
| JKS | .jks | Java KeyStore |

### Import Process

1. Click **Import** or drag-and-drop files
2. UCM automatically detects format
3. Review detected certificates
4. Select destination CA or Trust Store
5. Click **Import**

### Chain Detection

UCM automatically:
- Identifies certificate chains
- Orders certificates correctly
- Links to existing CAs if matching

### What Gets Imported

- ✅ Certificates (to Certificates or Trust Store)
- ✅ Private keys (to Certificates)
- ✅ CA certificates (to CAs or Trust Store)
- ❌ CSRs are decoded, not imported

---

## Bulk Export

Export multiple certificates at once.

### Accessing Export

Navigate to **Import/Export** > **Export** tab.

### Export Options

#### Select Certificates
1. Check certificates to export
2. Choose export format
3. Click **Export**

#### Export All from CA
1. Select CA from dropdown
2. Click **Export All**

#### Export by Filter
1. Set filters (status, expiry, etc.)
2. Click **Export Filtered**

### Export Formats

| Format | Contents | Use Case |
|--------|----------|----------|
| PEM Bundle | All certs in one file | General purpose |
| ZIP | Individual PEM files | Distribution |
| PKCS#7 | Chain bundle | Chain validation |
| PKCS#12 | Cert + key (if available) | Server deployment |
| CSV | Metadata only | Inventory/reporting |
| JSON | Full data | API/automation |

### Include Options

- ☐ Include private keys (password required)
- ☐ Include CA chain
- ☐ Include revoked certificates
- ☐ Include expired certificates

---

## OPNsense Import

Special integration for OPNsense firewalls.

See: [Import from OPNsense](Import-OPNsense)

---

## Backup & Restore

For full system backup (all data, not just certificates):

See: [Backup & Restore](Backup-Restore)

---

## API Access

```bash
# Import certificate
curl -X POST "https://ucm:8443/api/v2/import" \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@certificate.pem"

# Import with private key
curl -X POST "https://ucm:8443/api/v2/import" \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@certificate.pfx" \
  -F "password=secretpass"

# Export certificate
curl -X GET "https://ucm:8443/api/v2/certificates/{id}/export?format=pem" \
  -H "Authorization: Bearer $TOKEN"

# Export with chain
curl -X GET "https://ucm:8443/api/v2/certificates/{id}/export?format=pem&chain=true" \
  -H "Authorization: Bearer $TOKEN"

# Bulk export
curl -X POST "https://ucm:8443/api/v2/export/bulk" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"certificate_ids": [1, 2, 3], "format": "zip"}'
```

---

## Tips

1. **Password protection** - Always use strong passwords for PKCS#12 exports
2. **Chain inclusion** - Include CA chain for easier deployment
3. **Regular exports** - Schedule periodic exports for backup
4. **Format selection** - Match format to destination system requirements

---

[← Back to Home](Home)
