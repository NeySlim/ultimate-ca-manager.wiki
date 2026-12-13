# Trust Store
Manage trusted root and intermediate CA certificates.

![Trust Store](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/truststore.png)

## Overview

The Trust Store is a catalogue of external CA certificates (roots and intermediates) kept next to the CAs UCM manages. UCM uses it to:
- Complete the issuer chain and trust anchor shown on a certificate's detail
- Add missing issuers when it builds the chain of an exported certificate

Smart Import also reads it to qualify the chain of what it analyses. Nothing else reads it. In particular it is **not** used for mTLS client authentication (that uses the **Trusted Certificate Authority** chosen in the mTLS settings, see [MTLS-Authentication](MTLS-Authentication)), nor by the SSL Checker, the OCSP responder, or LDAP, SMTP and other outgoing connections.

## Accessing Trust Store

Open **Modules** > **PKI** > **Trust Store**. Viewing needs `read:truststore` (every built-in role except No access); adding, importing and syncing need `write:truststore` (Admin and Operator).

The list shows each entry's name, subject, usage (its description), type, expiry and state. The tabs filter by state (**All**, **Valid**, **Expiring soon**, **Expired**, as present), the type filter by purpose (**All purposes**, root, intermediate, system...), and the search field matches the name, subject, issuer, purpose and description. The header offers **Export Bundle**, **Sync**, **Import** and **Add**.

Trust store certificates that expire within 90 days (warning) and those already expired (critical) are listed in the **To handle** card of the Overview and in the notification bell, for accounts that may read the trust store.

## Adding Certificates

### From managed CAs
1. Click **Add**
2. In **Add from Managed CAs**, tick the CAs managed by UCM to add (those already in the trust store are marked)

### From the system store
**Sync** opens **Sync from system**, which adds the operating system's trusted roots (**Maximum certificates to import**, 1000 at most).

### From the SSL Checker
With **Include the chain**, the [SSL Checker](Certificate-Tools#ssl-checker) imports the CA certificates of a checked host's issuance path, roots included, into the trust store (`write:truststore`). Since 3.9 it does so for a whole list of hosts at once, each CA once, after a confirmation that lists every CA bound for the trust store with its SHA-256 fingerprint ([#480](https://github.com/NeySlim/ultimate-ca-manager/issues/480)).

### External certificates (API)
An external certificate is added with `POST /api/v2/truststore` (name, PEM, purpose, description) or a PEM or DER file with `POST /api/v2/truststore/import`. The page's **Import** button opens Smart Import, which creates CAs and certificates, not trust store entries.

The trust store keeps certificates only. Since 3.0 an entry that carries a private key (a `server.pem` holding the key) is refused, no export hands out anything but certificate blocks, and the upgrade to 3.0 and a restore remove a key already stored, audited (see [UPGRADE.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/UPGRADE.md)). A certificate whose extensions cannot be read (a repeated or malformed extension) is refused with `400`.

## Trust Store Contents

### System Roots
Imported from the operating system CA bundle with **Sync** (up to 1000 certificates; most systems hold about 150). Sync reads `/etc/ssl/certs/ca-certificates.crt`; when that file does not exist on the host, Sync fails with a not-found error.

### Custom Roots
User-imported root CA certificates.

### Intermediate CAs
User-imported intermediate certificates.

### Internal CAs
CAs managed in UCM are added with **Add from Managed CAs**.

## Certificate Details

Click any certificate to open it in the inspector (the address keeps it as `?item=<id>`; the former `/truststore/<id>` links still open it):
- **Overview**: subject, usage, type, expiry, state and notes
- **Details**: issuer, serial number, key type, signature algorithm, validity, fingerprints (SHA-256, SHA-1) and metadata (added at, added by). The serial and fingerprints sit in chips with a copy button
- **PEM**

**Export** in the inspector downloads that certificate; its ⋯ menu holds **Delete**.

## Managing Trust

### Delete
Remove a certificate from the trust store.

### Bulk removal (v2.238+)
Tick several rows and use **Delete selected** in the selection bar, for instance the system CAs filtered as expired. Only the rows the current filters show are removed. API: `POST /api/v2/truststore/bulk/delete` with `{"ids": [...]}` (100 per request, `delete:truststore`).

### Export
Download one certificate in PEM format, or the store with **Export Bundle** (one PEM file). Since 3.0 the bundle holds what the table lists: the purpose and the state selected on screen. API: `GET /api/v2/truststore/export?format=pem|p7b&purpose=...&expiry=...`, where `purpose` (`root_ca`, `intermediate_ca`, `system`, `custom`, `code_signing`, `email` or `all`) and `expiry` (`expired`, `expiring`, `valid`) may be repeated. An unreadable entry is left out of the bundle and logged; the response then lists its id in `X-Skipped-Certificates`, the page shows a warning with their number, and `404` answers when no entry is readable.

## Chain Status

The trust status shown on a certificate is a lookup, not a validation: UCM looks for the issuer by subject name among its managed CAs and the trust store entries. It does not check signatures along the path, and it does not check revocation (CRL or OCSP) of trust store entries.

## API Access

```bash
# List trusted certificates
curl -X GET "https://ucm:8443/api/v2/truststore" \
  -H "X-API-Key: $UCM_API_KEY"

# Add trusted certificate (name and certificate_pem are required)
curl -X POST "https://ucm:8443/api/v2/truststore" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "External Root CA",
    "certificate_pem": "-----BEGIN CERTIFICATE-----\n...",
    "purpose": "root_ca",
    "description": "Partner root"
  }'

# Import a PEM or DER file
curl -X POST "https://ucm:8443/api/v2/truststore/import" \
  -H "X-API-Key: $UCM_API_KEY" \
  -F "file=@partner-root.der"

# Delete trusted certificate
curl -X DELETE "https://ucm:8443/api/v2/truststore/{id}" \
  -H "X-API-Key: $UCM_API_KEY"
```

## Use Cases

### Complete exported chains
Import the external root or intermediate that issued certificates you manage in UCM (for example a CA imported without its parent), so certificate details and exported chains include it.

### Inventory of trusted roots
Keep a reviewed list of the external CAs your organization relies on, and export it as a PEM or PKCS#7 bundle for distribution.

`purpose` is one of `root_ca`, `intermediate_ca`, `system`, `custom`, `code_signing`, `email`. It is a label for filtering and export; it does not change how UCM uses the certificate.

---

[← Back to Home](Home) | [Security →](Security)
