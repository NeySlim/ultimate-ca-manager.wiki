# SCEP Server

**Version:** 2.242  
**Status:** ✅ Production Ready  
**RFC:** [RFC 8894](https://datatracker.ietf.org/doc/html/rfc8894)

---

## Overview

**Simple Certificate Enrollment Protocol (SCEP)** enables automated certificate enrollment for network devices, mobile devices, and IoT equipment. UCM provides a full SCEP server for enterprise device management.

### What is SCEP?

SCEP automates certificate distribution to devices that can't use interactive enrollment methods. Common uses include:
- Mobile Device Management (MDM)
- Network equipment (routers, switches, firewalls)
- IoT devices
- VPN clients

---

## Features

### ✅ Full SCEP Implementation
- **GetCACert** - Retrieve CA certificate
- **GetCACaps** - Query server capabilities
- **PKIOperation** - Certificate enrollment
- **Auto-Approval** - Optional automated enrollment
- **Manual Approval** - Admin review before issuance

### 🔐 Supported Operations
- Initial enrollment (new devices)
- Certificate renewal
- Challenge-based authentication

### Protocol behaviour (since v2.232)
- The session key may be wrapped with PKCS#1 v1.5 or RSAES-OAEP (the Windows SCEP client uses OAEP); the reply is wrapped the way the request was. In [FIPS mode](FIPS-Mode) PKCS#1 v1.5 key transport is refused
- The reply carries the issued certificate only, as RFC 8894 requires, so Apple clients pair it with their key whatever the CA certificate's size
- A request reusing an already-issued transactionID with a different key is refused with `badRequest`
- With SCEP switched off or not configured, every operation answers **503** with the reason (capabilities are no longer advertised), and an unknown profile answers **404**
- A renewal must keep the certificate's Subject Alternative Names and be signed by a certificate this CA issued and still holds, neither revoked nor expired (since v2.228)

### 🛡️ Security hardening (since v2.142)

- **RFC 8894 P0/P1/P2 hardening** — stricter PKCS#7 parsing, transaction-ID validation, signed/encrypted response envelope checks. iOS / macOS enrollment regressions (#102) are fixed.
- **KU / EKU whitelist on CSR copy** — when SCEP issues a certificate from an incoming CSR, only a whitelisted set of Key Usage and Extended Key Usage bits is propagated:
  - **KU**: end-entity bits only (`keyCertSign` and `cRLSign` are never copied)
  - **EKU**: `serverAuth`, `clientAuth`, `emailProtection`, `codeSigning`, `ipsecIKE`
  
  Other KU/EKU bits supplied by the client (`OCSPSigning`, `timeStamping`, raw OIDs, etc.) are stripped. A request carrying neither Key Usage nor Extended Key Usage gets the TLS defaults (`digitalSignature`, `keyEncipherment`, `serverAuth`, `clientAuth`) since v2.228, instead of a certificate usable for anything. Templates and policies remain the only path to grant non-default usages.
- **EKU capping with a safe fallback (since v2.204)** — CSR-supplied Extended Key Usages are capped to the profile of the resolved certificate type. If **every** EKU the CSR requested is refused, the certificate is issued with `serverAuth` + `clientAuth` instead: the EKU extension is **never omitted**, since an absent EKU extension would make the certificate unrestricted for every purpose (RFC 5280 §4.2.1.12). Renewals preserve the certificate's existing EKUs at par, so e.g. a delegated OCSP responder certificate renewing over SCEP keeps working.
- **Proxy headers gated.** Client-identifying headers such as `X-Forwarded-For` are only honoured when the request comes from an IP listed in the `UCM_TRUSTED_PROXIES` environment variable (comma-separated IPs or CIDR networks since v2.224, loopback by default). Direct deployments (UCM terminates TLS itself) are unaffected.

---

## Configuration

### Enable SCEP Server

1. **Navigate to System Settings**
   - Go to "SCEP Configuration" tab

2. **Enable SCEP**
   ```
   ☑ Enable SCEP Server
   SCEP URL: https://your-ucm:8443/scep/pkiclient.exe
   ```

3. **Configure Options**
   - **Auto-Approval**: Enable for trusted networks
   - **Default CA**: Select CA for device certificates
   - **CA Identifier**: `ca_ident` string returned to clients
   - **Challenge Validity**: Intended lifetime of a generated challenge password (1–720 hours, default 24)

   Certificates enrolled through the global endpoint are issued with a default validity of 365 days. To control validity (and key usage / extended key usage) per enrollment type, bind a certificate template to a [SCEP profile](#scep-profiles-multiple-endpoints) — the template's policy then governs issuance on that profile's URL.

---

## SCEP Endpoints

### Base URL

```
https://your-ucm-server:8443/scep/pkiclient.exe
```

### Operations

- `GET /scep/pkiclient.exe?operation=GetCACert` - Download CA certificate
- `GET /scep/pkiclient.exe?operation=GetCACaps` - Query capabilities  
- `POST /scep/pkiclient.exe?operation=PKIOperation` - Enroll certificate

> **Note:** The alternate path `/cgi-bin/pkiclient.exe` is also supported for compatibility with legacy SCEP clients. Configuration is available via environment variables and the Settings UI.

---

## SCEP Profiles (multiple endpoints)

Profiles let one UCM instance serve **several independent SCEP endpoints**, each with its own certificate policy — device certs, user certs, or per-tenant enrollments no longer share a single global endpoint. Requested in [#228](https://github.com/NeySlim/ultimate-ca-manager/issues/228).

### Per-profile URL

```
https://your-ucm-server:8443/scep/<profile>/pkiclient.exe
```

`<profile>` is the profile's URL segment (lowercase letters, digits, hyphens), chosen when creating the profile. All standard operations (`GetCACaps`, `GetCACert`, `PKIOperation`) work on the profile URL. The unlabelled `/scep/pkiclient.exe` endpoint keeps serving the global configuration, so existing enrollments are unaffected.

### What a profile binds

| Setting | Effect |
|---------|--------|
| **CA** | The CA that signs certificates enrolled through this profile |
| **Certificate template** (optional) | The template's key usage, extended key usage and **validity** govern every certificate issued through the profile — SANs still come from the device's CSR. Without a template, the CSR's requested extensions apply, filtered by the standard SCEP allowlist |
| **Challenge password** | Per-profile secret, stored encrypted, with the same expiry window as the global challenge (`Challenge Validity`) |
| **Auto-approve** | Per-profile approval policy |
| **Enabled** | Disable a profile to refuse its enrollments without deleting it |
| **Manual approval** | A request that came through the profile is approved with the profile's template (validity, key usages), exactly as auto-approval issues it, even if the profile was disabled meanwhile; the profile cannot be deleted while such requests are pending, and a renewal request approved by hand archives the certificate it renews (since v2.228) |

A template bound to a profile cannot carry the purposes no enrollee may hold (OCSP signing, timestamping, any purpose, Smartcard Logon), and a SCEP renewal never carries them over from the previous certificate. Smartcard Logon is the one exception: it is allowed when the profile validates against Microsoft Intune, which vouches for the requester's identity (since v2.228).

### Managing profiles

- **UI**: SCEP page → **Profiles** tab — create, edit, disable, delete, copy the profile URL, regenerate the challenge (shown once and copied to the clipboard).
- **API**: `GET/POST /api/v2/scep/profiles`, `PATCH/DELETE /api/v2/scep/profiles/<id>`, `POST /api/v2/scep/profiles/<id>/challenge/regenerate`. Challenge secrets are never returned by read endpoints.

### Example: separate device and user endpoints

1. Create a template *Device Certs* (clientAuth, 90 days) and a template *User Certs* (clientAuth + emailProtection, 365 days).
2. Create profile `devices` bound to your device CA + *Device Certs* template, auto-approve on, its own challenge.
3. Create profile `users` bound to your user CA + *User Certs* template, manual approval.
4. Point each MDM/enrollment configuration at its URL:
   - `https://your-ucm-server:8443/scep/devices/pkiclient.exe`
   - `https://your-ucm-server:8443/scep/users/pkiclient.exe`

> The global SCEP enable switch still gates all profiles: disabling SCEP disables every endpoint.

---

## iOS/macOS Enrollment

### Configuration Profile

Create a `.mobileconfig` file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>PayloadContent</key>
    <array>
        <dict>
            <key>PayloadType</key>
            <string>com.apple.security.scep</string>
            <key>PayloadVersion</key>
            <integer>1</integer>
            <key>PayloadIdentifier</key>
            <string>com.example.scep</string>
            <key>PayloadUUID</key>
            <string>UNIQUE-UUID-HERE</string>
            <key>PayloadDisplayName</key>
            <string>Device Certificate</string>
            <key>PayloadDescription</key>
            <string>Automatically enrolls device certificate</string>
            <key>URL</key>
            <string>https://ucm.example.com:8443/scep/pkiclient.exe</string>
            <key>Subject</key>
            <array>
                <array>
                    <array>
                        <string>CN</string>
                        <string>Device Name</string>
                    </array>
                </array>
            </array>
            <key>Challenge</key>
            <string>your-challenge-password</string>
            <key>Keysize</key>
            <integer>2048</integer>
            <key>Key Type</key>
            <string>RSA</string>
            <key>Key Usage</key>
            <integer>5</integer>
        </dict>
    </array>
    <key>PayloadDisplayName</key>
    <string>UCM Device Enrollment</string>
    <key>PayloadIdentifier</key>
    <string>com.example.scep.profile</string>
    <key>PayloadUUID</key>
    <string>UNIQUE-PROFILE-UUID</string>
    <key>PayloadType</key>
    <string>Configuration</string>
    <key>PayloadVersion</key>
    <integer>1</integer>
</dict>
</plist>
```

### Deployment

1. Email profile to users
2. Use MDM to push profile
3. Host on web server for download
4. Users install via Settings → Profile

---

## Android Enrollment

### Using Native Certificate Installer

1. **Download CA Certificate** (response is DER-encoded, or a PKCS#7 bundle when the CA has a chain)
   ```
   curl -o ca.cer "https://ucm.example.com:8443/scep/pkiclient.exe?operation=GetCACert"
   ```

2. **Install CA**
   - Settings → Security → Install from storage
   - Select ca.cer

3. **Request Certificate via SCEP Client**
   - Use third-party SCEP client app
   - Enter SCEP URL
   - Provide challenge password

---

## Windows Enrollment

### Using certreq

1. **Create Request File** (`request.inf`)

```ini
[Version]
Signature="$Windows NT$"

[NewRequest]
Subject = "CN=Computer01,O=Example Corp"
KeyLength = 2048
Exportable = TRUE
MachineKeySet = TRUE
SMIME = FALSE
PrivateKeyArchive = FALSE
UserProtected = FALSE
UseExistingKeySet = FALSE
ProviderName = "Microsoft RSA SChannel Cryptographic Provider"
ProviderType = 12
RequestType = PKCS10
KeyUsage = 0xA0

[EnhancedKeyUsageExtension]
OID=1.3.6.1.5.5.7.3.1 ; Server Authentication
OID=1.3.6.1.5.5.7.3.2 ; Client Authentication
```

2. **Enroll via SCEP**

```powershell
# Create CSR
certreq -new request.inf request.csr

# Submit to SCEP (requires SCEP client)
# Use third-party tool like Klondike SCEP Client
```

---

## Linux Enrollment

### Using sscep

```bash
# Install sscep
sudo apt install sscep  # Debian/Ubuntu
sudo dnf install sscep  # RHEL/Rocky

# Get CA certificate
sscep getca \
  -u https://ucm.example.com:8443/scep/pkiclient.exe \
  -c ca.pem

# Generate key and request
openssl genrsa -out device.key 2048
openssl req -new -key device.key -out device.csr \
  -subj "/CN=device01.example.com"

# Enroll
sscep enroll \
  -u https://ucm.example.com:8443/scep/pkiclient.exe \
  -c ca.pem \
  -k device.key \
  -r device.csr \
  -l device.pem \
  -E device.cer \
  -C your-challenge-password
```

---

## SCEP Request Management

### View Pending Requests

Navigate to: **SCEP Requests** page

Shows:
- Request ID
- Device identifier (CN from CSR)
- Request date
- Status (pending, approved, rejected)
- Fingerprint

### Approve Request

1. Click request in list
2. Review CSR details:
   - Subject DN
   - Public key
   - Extensions
3. Click "Approve" or "Reject"

### Auto-Approval

Configure in System Settings → SCEP:

```
☑ Auto-approve SCEP requests
```

Auto-approval is a single global toggle: when enabled, enrollment requests with a valid challenge password are issued immediately without manual review. There is no per-IP-range or per-subject-pattern filtering.

---

## Challenge Password

The challenge password is a **per-CA shared secret**, randomly generated by UCM — it cannot be chosen freely and is not tied to a specific device.

1. Generate (or rotate) the challenge for a CA:
   ```bash
   curl -X POST https://your-ucm:8443/api/v2/scep/challenge/{ca_id}/regenerate
   ```
2. Read the current challenge from the SCEP configuration page (or `GET /api/v2/scep/challenge/{ca_id}`)
3. Distribute it to devices enrolling against that CA
4. The challenge is **not** consumed on first use — it remains valid until regenerated, so rotate it via the regenerate endpoint regularly (the **Challenge Validity** setting, 1–720 hours, defines the intended rotation window)

---

## Certificate Templates

### Default behaviour (global endpoint)

Certificates enrolled through the global endpoint are issued with:
- **Validity**: 365 days
- **Key Usage / Extended Key Usage**: taken from the device's CSR, filtered by the SCEP allowlist (serverAuth, clientAuth, emailProtection, codeSigning, IPsec IKE — sensitive EKUs such as OCSPSigning/timeStamping are stripped)
- **Subject / SANs**: from the CSR

### Template-governed issuance (via profiles)

To enforce a policy per device type, bind a certificate template to a [SCEP profile](#scep-profiles-multiple-endpoints): the template's key usage, extended key usage and validity then govern every certificate issued through that profile's URL, regardless of what the CSR requests. For example:

**Mobile devices** — template *Mobile* (validity 730 days, EKU clientAuth + emailProtection) bound to profile `mobile`:
```
https://your-ucm-server:8443/scep/mobile/pkiclient.exe
```

**Network equipment** — template *Network* (validity 1095 days, EKU clientAuth + serverAuth) bound to profile `network`:
```
https://your-ucm-server:8443/scep/network/pkiclient.exe
```

---

## Monitoring

### SCEP Statistics

Dashboard shows:
- Total enrollments (last 30 days)
- Pending requests
- Auto-approved vs manual
- Rejected requests
- Success rate

### Logs

View SCEP activity:
- Enrollment requests
- Approvals/rejections
- Challenge validation failures
- Certificate issuance

---

## Troubleshooting

### Enrollment Fails

**Check UCM logs:**
```bash
sudo journalctl -u ucm -f | grep SCEP
```

**Common issues:**

1. **Invalid challenge password**
   ```
   - Verify password in device config
   - Check UCM SCEP settings
   - Ensure no typos/encoding issues
   ```

2. **CA certificate not trusted**
   ```
   - Install UCM CA on device first
   - Use GetCACert operation
   - Verify certificate chain
   ```

3. **Request pending forever**
   ```
   - Auto-approval may be disabled
   - Check SCEP Requests page in UCM
   - Manually approve if needed
   ```

### iOS Profile Installation Fails

```
- Profile must be signed or device supervised
- SCEP URL must use HTTPS
- CA certificate must be trusted
- Check device logs in Console.app
```

### Android Enrollment Issues

```
- Some devices don't support SCEP natively
- Use third-party SCEP client from Play Store
- Verify CA is installed in system trust store
```

---

## Security Best Practices

### Challenge Passwords

- ✅ Rotate challenge passwords regularly (regenerate endpoint)
- ❌ Don't hardcode in profiles
- ❌ Don't use weak passwords

### Network Security

- ✅ Use HTTPS only (no HTTP)
- ✅ Restrict SCEP endpoint to internal network
- ✅ Use firewall rules for IP filtering
- ✅ Enable auto-approval only for trusted subnets

### Certificate Policies

- ✅ Short validity periods (1 year max)
- ✅ Automatic renewal before expiration
- ✅ Revoke certificates for lost devices
- ✅ Monitor enrollment activity

---

## Integration Examples

### MDM Systems

**Jamf Pro (macOS/iOS)**
```
- Create configuration profile with SCEP payload
- Deploy via Jamf policies
- Use Jamf variables for subject
```

**Microsoft Intune (Windows/Android/iOS)**

Intune issues a per-device challenge that only its own API can validate, so the profile needs Intune validation switched on and an Entra app registration, defined once under SCEP › Intune app registrations (since 2.233) and picked by every profile of that tenant; on upgrade, profiles that shared the same credentials share one registration, a different secret keeps its own. The full walkthrough, from the app registration to the per-platform Intune profile, is in the repository: [docs/integrations/intune-scep.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/integrations/intune-scep.md). Two platform details from it: the Windows client appends `/pkiclient.exe` to the URL it is given, so the Windows profile takes the URL without it, and Windows needs UCM v2.232 or later.

### Network Equipment

**Cisco IOS**
```ios
crypto pki trustpoint UCM
 enrollment url https://ucm.example.com:8443/scep/pkiclient.exe
 revocation-check none
 
crypto pki authenticate UCM
crypto pki enroll UCM
```

**Fortinet FortiGate**
```
config vpn certificate local
  edit "device-cert"
    set scep-url "https://ucm.example.com:8443/scep/pkiclient.exe"
    set scep-password "challenge-password"
  next
end
```

---

## API Reference

See [API Reference](API-Reference) for programmatic SCEP operations.

---

## Related Documentation

- [Certificate Operations](Certificate-Operations) - Manual certificate issuance
- [CA Management](CA-Management) - Configure CAs for SCEP
- [User Management](User-Management) - Admin approval workflow
- [Troubleshooting](Troubleshooting) - Common issues

---

## Standards Compliance

- ✅ **RFC 8894** - Simple Certificate Enrollment Protocol (SCEP)
- ✅ **PKCS#7** - Cryptographic Message Syntax
- ✅ **PKCS#10** - Certificate Request Syntax

---

**Need Help?** See [Troubleshooting](Troubleshooting) or [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
