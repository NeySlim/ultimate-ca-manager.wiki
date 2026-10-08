# Import from OPNsense
**Version:** 2.236

## Overview

UCM can import certificates and CAs directly from OPNsense firewalls.

## Prerequisites

- OPNsense API key and secret
- Network access to OPNsense (typically port 443)
- Admin permissions in UCM

## Configuration

1. **Get OPNsense API Credentials**
   - Login to OPNsense
   - System → Access → Users
   - Edit your user → API Keys
   - Generate new key
   - Save key and secret

2. **Configure in UCM**
   - Navigate to **Operations** page
   - OPNsense Import section
   - Enter:
     - Host: https://opnsense.example.com
     - API Key: your-key
     - API Secret: your-secret
     - Verify TLS certificate: checked (recommended — see below)

3. **Test Connection**
   - Click "Test Connection"
   - Should show: ✅ Connected to OPNsense

## TLS Verification

Since **v2.204**, `verify_ssl` defaults to **`true`**: UCM verifies the OPNsense TLS certificate before sending API credentials.

- **UI** — the "verify TLS" checkbox is checked by default and aligned with the API default. If your OPNsense serves a self-signed certificate, either import its CA into the system trust store (recommended) or uncheck the box knowingly.
- **API** — this is a **breaking change** for API callers that relied on the old non-verifying default: pass `"verify_ssl": false` explicitly to keep the previous behaviour. Disabling verification sends your API credentials over a MITM-able channel and is logged with a warning.

```bash
# Test the connection via API (verify_ssl defaults to true since v2.204)
curl -X POST "https://ucm:8443/api/v2/import/opnsense/test" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "host": "opnsense.example.com",
    "port": 443,
    "api_key": "your-key",
    "api_secret": "your-secret",
    "verify_ssl": true
  }'
```

## Import Process

1. **Navigate to Import**
   - Operations → Import from OPNsense

2. **Select Items**
   - ☑ Root CAs
   - ☑ Intermediate CAs
   - ☑ Certificates
   - ☑ Include private keys (if available)

3. **Import**
   - Click "Start Import"
   - Progress shown for each item
   - Summary displayed

## What Gets Imported

- Certificate Authorities (Root, Intermediate)
- Server certificates
- Client certificates
- Private keys (if exported from OPNsense)
- Certificate chains

## Limitations

- OPNsense must have export enabled
- Some data may not be preserved (custom extensions)
- Requires manual configuration of OCSP/CRL URLs
- The OPNsense host must not target loopback or cloud-metadata addresses (SSRF guard)

See [Troubleshooting](Troubleshooting) for import issues.
