# Import from OPNsense

**Version:** 3.10

## Overview

UCM can import certificates and CAs directly from OPNsense firewalls, once per run (there is no ongoing sync).

![Operations, Import, OPNsense Connection](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/operations.png)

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
   - Open **Operations** (in the **Administration** group of the **Modules** menu, or through the search), section **Import**
   - **OPNsense Connection** group
   - Enter:
     - Host / IP: opnsense.example.com
     - Port: 443
     - API Key: your-key
     - API Secret: your-secret
     - Leave **Ignore SSL certificate (self-signed)** unchecked, so the OPNsense certificate is verified (see below)

3. **Test Connection**
   - Click **Test Connection**: it tests the values typed and imports nothing
   - The line beside the button shows "Connected: CAs N, certificates N." and the CAs and certificates found are listed under it
   - Since 3.10, for an account holding `write:cas`, a CA the import would not create is marked: **Completes the pending CA** *name* for a CA waiting here for its certificate, **Already held as** *name* (or **Already held**, when your CA read rights leave it out) for a CA UCM already holds

A successful test keeps the host, API key **and API secret** in the browser's session storage (cleared when the tab or browser closes), to fill the form again. Do not run it on a shared workstation.

## TLS Verification

`verify_ssl` defaults to **`true`**: UCM verifies the OPNsense TLS certificate before sending API credentials.

- **UI**: the **Ignore SSL certificate (self-signed)** checkbox is unchecked by default, so the certificate is verified, as with the API default. If your OPNsense serves a self-signed certificate, either give it a certificate from a CA the UCM host trusts (recommended) or tick the box knowingly: the form then warns that the connection is open to man-in-the-middle attacks.
- **API**: pass `"verify_ssl": false` explicitly to skip the verification. It sends your API credentials over a channel open to man-in-the-middle attacks and is logged with a warning.

```bash
# Test the connection via API (verify_ssl defaults to true)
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
   - Every item found is ticked; untick those to leave out, or use **Select all**

3. **Import**
   - Click **Import N selected**
   - Without messages, a closing line counts the items imported and skipped. Since 3.10, when the import returns messages, the **OPNsense import report** dialog opens instead: the counts (**Imported**, **CAs completed**, **Skipped**), then every message grouped under **Refused**, **Already present** and **Notices**, each with the reason, and a link to the CA or certificate already held when you can read it

The import is `POST /api/v2/import/opnsense/import` with the same connection fields and `items`, the identifiers the test returned. The answer counts `imported`, `cas_completed` and `skipped`, and since 3.10 lists each message in `messages` with its `kind` (`refused`, `held` or `note`), `type` (`ca` or `certificate`), row `name`, a stable `code` and its `params`; `errors` keeps the same messages as plain text. In the test answer, an item the import would not create carries `status` (`completes` or `held`) and `target`, the CA concerned (`null` outside your CA read rights).

Private keys are always imported when OPNsense returns them; there is no option to leave them out. They are stored encrypted like any other key in UCM.

## CAs and Certificates Already Here

Since 3.10 ([#504](https://github.com/NeySlim/ultimate-ca-manager/issues/504), [#341](https://github.com/NeySlim/ultimate-ca-manager/issues/341)) the import no longer stores a second, keyless copy of a CA UCM knows:

- A CA waiting here for its certificate (created with a CSR, its key stored or in an HSM) is **completed** with the appliance's certificate, found by its key, and counted in `cas_completed`. It must be online: an offline CA is reported, restore it and import again.
- A CA or a certificate already held is skipped, and the certificates the appliance files under such a CA are linked to the CA already held.
- A certificate issued for a request pending here completes that request.

## What Gets Imported

- Certificate Authorities (Root, Intermediate)
- Server certificates
- Client certificates
- Private keys (if exported from OPNsense)
- Certificate chains: a CA is chained under the stored CA whose key signed it, whatever the order of the batch, rather than a CA of the same name; a CA whose parent signature cannot be verified here (SLH-DSA, GOST) is imported without a parent and names its probable parent, to confirm on the CA page. Since 3.10 a parent proposed by the batch itself gives one notice instead of the "Issuing CA not found" warning
- Intermediate CAs whose key UCM cannot load (GOST, for instance) are imported like any other CA since 3.10; only a cross-certificate of a CA held here is refused for such a key
- A cross-certificate carrying the key of a root held here in another encoding (compressed EC point, RSA parameters left out) is attached to that root (3.10) instead of being refused or stored as a second CA

Each new certificate fires `certificate.imported` (webhooks and live updates) once the import is committed.

## What Is Refused

- A certificate whose extensions cannot be read (repeated or malformed): a per-item error names the extension
- A CA whose RSA key is under 2048 bits, imported with its private key: that CA alone is skipped and named

## Limitations

- OPNsense must have export enabled
- Some data may not be preserved (custom extensions)
- Requires manual configuration of OCSP/CRL URLs
- The OPNsense host must not target loopback or cloud-metadata addresses (SSRF guard); private addresses are allowed, and HTTP redirects are not followed

See [Troubleshooting](Troubleshooting) for import issues.
