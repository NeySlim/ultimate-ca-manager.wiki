# Import from OPNsense
**Version:** 2.254.1

## Overview

UCM can import certificates and CAs directly from OPNsense firewalls.

## Prerequisites

- OPNsense API key and secret
- Network access to OPNsense (typically port 443)
- Admin role in UCM to use the **Operations** page (the import API itself needs `write:certificates`, which Operators hold, plus `write:cas` once a CA is selected)
- Preferably a dedicated OPNsense user whose API key can only read the certificate store

## Configuration

1. **Get OPNsense API Credentials**
   - Login to OPNsense
   - System → Access → Users
   - Edit your user → API Keys
   - Generate new key
   - Save key and secret

2. **Configure in UCM**
   - Navigate to **Tools & Data → Operations**, **Import** tab
   - **OPNsense Connection** section
   - Enter:
     - Host / IP: opnsense.example.com
     - Port: 443
     - API Key: your-key
     - API Secret: your-secret
     - Leave **Ignore SSL certificate (self-signed)** unchecked, so the OPNsense certificate is verified (see below)

3. **Test Connection**
   - Click "Test Connection"
   - Should show "Connected successfully" and the list of CAs and certificates found

Saving the configuration in the form stores the host, API key **and API secret** in the browser's session storage (cleared when the tab or browser closes). Do not save it on a shared workstation.

## TLS Verification

Since **v2.204**, `verify_ssl` defaults to **`true`**: UCM verifies the OPNsense TLS certificate before sending API credentials.

- **UI**: the **Ignore SSL certificate (self-signed)** checkbox is unchecked by default, so the certificate is verified, as with the API default. If your OPNsense serves a self-signed certificate, either give it a certificate from a CA the UCM host trusts (recommended) or tick the box knowingly.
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

1. **Test the connection** (see above): the CAs and certificates found are listed

2. **Select Items**
   - Tick the items to import, or **Select all**

3. **Import**
   - Click **Import N selected**
   - A summary is displayed

Private keys are always imported when OPNsense returns them; there is no option to leave them out. They are stored encrypted like any other key in UCM.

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
- The OPNsense host must not target loopback or cloud-metadata addresses (SSRF guard); private addresses are allowed, and HTTP redirects are not followed

See [Troubleshooting](Troubleshooting) for import issues.
