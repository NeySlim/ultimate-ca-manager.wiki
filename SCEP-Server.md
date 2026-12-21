# SCEP Server

**Version:** 3.11  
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

### Full SCEP Implementation
- **GetCACert** - Retrieve CA certificate
- **GetCACaps** - Query server capabilities
- **PKIOperation** - Certificate enrollment
- **Auto-Approval** - Optional automated enrollment
- **Manual Approval** - Admin review before issuance

### Supported Operations
- Initial enrollment (new devices)
- Certificate renewal
- Challenge-based authentication

### Protocol behaviour (since v2.232)
- The session key may be wrapped with PKCS#1 v1.5 or RSAES-OAEP (the Windows SCEP client uses OAEP); the reply is wrapped the way the request was. In [FIPS mode](FIPS-Mode) PKCS#1 v1.5 key transport is refused
- The reply carries the issued certificate only, as RFC 8894 requires, so Apple clients pair it with their key whatever the CA certificate's size
- A request reusing an already-issued transactionID with a different key is refused with `badRequest`
- With SCEP switched off or not configured, every operation answers **503** with the reason (capabilities are no longer advertised), and an unknown profile answers **404**
- A renewal must keep the certificate's Subject Alternative Names and be signed by a certificate this CA issued and still holds, neither revoked nor expired (since v2.228)
- **PKCSReq renewal (3.0).** A PKCSReq signed by a valid certificate this endpoint issued is a renewal, as clients that renew with PKCSReq expect: the challenge is still compared but may have expired, the CSR must keep that certificate's subject and SANs, the signer must not be revoked, expired or superseded, and the old certificate is replaced. 2.x issued such a request as a new certificate; 3.0 refuses a changed subject with `badMessageCheck`. A device that changes its subject signs its request with a self-signed key
- A certificate of a [Windows enrollment](Windows-Autoenrollment) profile is not renewed over SCEP (`badMessageCheck`, audited `windows_enrollment.refused`): it renews over WSTEP
- A CSR signed with SHA-1 or MD5 is refused with `badAlg` and "CSR signed with an unsupported hash algorithm"
- A `PKIOperation` sent by GET with an unencoded `+` in its `message` is read correctly

### Security hardening (since v2.142)

- **RFC 8894 P0/P1/P2 hardening**: stricter PKCS#7 parsing, transaction-ID validation, signed/encrypted response envelope checks. iOS / macOS enrollment regressions (#102) are fixed.
- **KU / EKU whitelist on CSR copy**: when SCEP issues a certificate from an incoming CSR, only a whitelisted set of Key Usage and Extended Key Usage bits is propagated:
  - **KU**: end-entity bits only (`keyCertSign` and `cRLSign` are never copied)
  - **EKU**: `serverAuth`, `clientAuth`, `emailProtection`, `codeSigning`, `ipsecIKE`
  
  Other KU/EKU bits supplied by the client (`OCSPSigning`, `timeStamping`, raw OIDs, etc.) are stripped. A request carrying neither Key Usage nor Extended Key Usage gets the TLS defaults (`digitalSignature`, `keyEncipherment`, `serverAuth`, `clientAuth`) since v2.228, instead of a certificate usable for anything. Templates and policies remain the only path to grant non-default usages.
- **EKU capping with a safe fallback (since v2.204)**: CSR-supplied Extended Key Usages are capped to the profile of the resolved certificate type. If **every** EKU the CSR requested is refused, the certificate is issued with `serverAuth` + `clientAuth` instead: the EKU extension is **never omitted**, since an absent EKU extension would make the certificate unrestricted for every purpose (RFC 5280 §4.2.1.12). Renewals preserve the certificate's existing EKUs at par, so e.g. a delegated OCSP responder certificate renewing over SCEP keeps working.
- **Proxy headers gated.** Client-identifying headers such as `X-Forwarded-For` are only honoured when the request comes from an IP listed in the `UCM_TRUSTED_PROXIES` environment variable (comma-separated IPs or CIDR networks since v2.224, loopback by default). Direct deployments (UCM terminates TLS itself) are unaffected.

---

## Configuration

### Enable SCEP Server

1. **Open the SCEP page**
   - **Modules → Protocols → SCEP** in the top bar, then the **Configuration** tab. The page opens on **Profiles**; its other tabs are **Requests**, **Challenges of the authorities** and **Intune app registrations**. **Configuration** holds three sections: **Server Settings**, **Security Settings** and **Connection Details** (the endpoint URL, the supported operations and a Cisco example)

2. **Enable SCEP**
   ```
   ☑ Enable SCEP Server
   SCEP Endpoint URL: https://your-ucm:8443/scep/pkiclient.exe
   ```

3. **Configure Options**
   - **Issuing CA** (Server Settings): the CA that signs certificates enrolled through the global endpoint
   - **Auto-approve requests** (Security Settings, like the options below): issue immediately when the challenge password is valid, unless a policy requires approval
   - **Challenge Password Validity**: how long a generated challenge password is accepted (1 to 720 hours, default 24; before 2.243 the form stopped at 168). The limit is enforced: once it has passed, initial enrollments are refused with "Challenge password has expired" until the challenge is regenerated. A renewal (RenewalReq) signed by a certificate the same endpoint issued is not subject to the challenge at all, whether it is the current one, an older one or absent (v2.252)
   - **Return full chain in GetCACert**, **Enforce signingTime clock skew** and **Allowed clock skew (minutes)** (default 10)
   - **Serve on plain HTTP** (off by default, v2.252): also answers SCEP on the HTTP protocol port, see [Requirements](#requirements)

   Certificates enrolled through the global endpoint are issued with a default validity of 365 days. To control validity (and key usage / extended key usage) per enrollment type, bind a certificate template to a [SCEP profile](#scep-profiles-multiple-endpoints): the template's policy then governs issuance on that profile's URL.

---

## SCEP setup assistant (3.11)

**SCEP setup**, in the head of the SCEP page's **Profiles** view (and in its empty state), connects Microsoft Intune, another MDM or a network device in one dialog, **Set up SCEP**. It needs `write:scep`, and is unavailable while the **Configuration** view has unsaved changes. Each **Next** saves its step: what a step saved stays saved if you close the dialog, and reopening it resumes where it stood.

1. **Client**: **Microsoft Intune**, **Another MDM (shared challenge password)** or **Network device or SCEP client**. For Intune, tick the **Platforms**, **Windows** and **iOS/iPadOS** (one UCM profile serves both, unless it uses the RA certificate). If the SCEP server is off, a button turns it on (global setting). Nothing else is saved at this step.
2. **Entra app registration** (Intune only): use an existing [Intune app registration](#mdm-systems) or create one (**Name**, **Tenant ID**, **Client ID**, **Client secret**). The registration needs the Intune `scep_challenge_provider` and Microsoft Graph `Application.Read.All` application permissions, with admin consent. **Next** saves it, then tests it; a failed test offers **Fix** or **Continue anyway**. An app registration with the same tenant and client ID is reused rather than created twice.
3. **Profile**: **Name**, **URL segment** (derived from the name), **Certificate Authority** (only CAs SCEP can use: an RSA CA whose key UCM holds in software) and **Certificate template** (required for Intune, the bundled Client Authentication template by default). For Intune on Windows under an intermediate CA, choose which certificate Intune declares as Root Certificate: the issuing CA (recommended), or the root CA, in which case UCM issues an RA certificate for this profile. For another MDM or a device, generate the challenge password or type your own, choose **Issue without manual approval** (on by default) and, if needed, change **Challenge Password Validity** (a global setting, 1 to 720 hours). **Next** saves the profile; a profile that approves on its own is created with auto-approval off, its challenge is generated, then auto-approval is turned on, since auto-approval is refused without a challenge (see [Auto-Approval](#auto-approval)).
4. **Values to report**: what to type in the Intune SCEP certificate profile (one tab per platform) or in the MDM or the device, built from **UCM's public address for the devices** (not saved; devices must reach it over HTTPS).
   - Intune: the **SCEP Server URLs** (for Windows without `/pkiclient.exe`, which the Windows client adds), the **Root Certificate** and its **SHA-1 thumbprint**, certificate type, subject name format (`CN={{DeviceId}}`), subject alternative name (`IntuneDeviceId://{{DeviceId}}`), key usage, extended key usage and validity of the template, key size, hash algorithm and renewal threshold; then the **trusted certificates** to create first in Intune, root first, each with **Download (.cer)** and, for Windows, its store (Root or Intermediate).
   - Another MDM or a device: the enrollment URL (and the plain HTTP address when SCEP is served over HTTP), the challenge password (shown once, when generated or typed in the dialog, with its expiry date), the CA to declare with its SHA-1 and SHA-256 thumbprints, the template's key usages and validity, the trusted certificates to download, and for a network device a Cisco IOS example.

**Finish** closes the dialog and opens the profile. **Values to report**, in the inspector of a profile, shows the last step again for that profile. For the Intune side of the setup (profiles per platform, assignment), see [docs/integrations/intune-scep.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/integrations/intune-scep.md).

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

> **Note:** The alternate path `/cgi-bin/pkiclient.exe` is also supported for compatibility with legacy SCEP clients. SCEP settings live in the database and are edited on the SCEP page or through `/api/v2/scep/config`; no environment variable configures them. The only SCEP environment variable is `UCM_SCEP_ALLOW_NO_CHALLENGE=1`, which lifts a safety check: by default UCM refuses to auto-approve an initial enrollment when no challenge password is configured, since any anonymous client could then obtain a certificate.

Check the endpoint with:

```bash
curl "https://your-ucm-server:8443/scep/pkiclient.exe?operation=GetCACaps"
```

It lists the advertised capabilities (`POSTPKIOperation`, `SHA-256`, `SHA-384`, `SHA-512`, `AES`, `Renewal`, `GetNextCACert`, `SCEPStandard`).

RFC 8894 leaves the digest of the signed CertRep reply open; since 3.0 UCM signs it with the digest of the client's PKCSReq when it is SHA-256, SHA-384 or SHA-512 and not weaker than the default digest of the CA key, else with that default (#397). 2.x always signed it with SHA-256: test devices that accept only a SHA-256 reply.

### CA rollover (GetNextCACert)

`GetNextCACert` serves the successor of the endpoint's CA, signed by the current CA: another CA with the same parent and the same subject DN, usable by SCEP (not revoked, not offline, software RSA key) and expiring later. A CA that only shares the display name is never served; without a successor the answer is 404 (v2.252).

### Requirements

- SCEP is served over HTTPS (port 8443). With **Serve on plain HTTP** on the Configuration tab (off by default, v2.252), it is also served on the plain HTTP protocol port: `http://<host>:8080/scep/pkiclient.exe`, the profile URLs and `/cgi-bin/pkiclient.exe`, for clients such as sscep that cannot use HTTPS. RFC 8894 §7.10 needs no TLS: the CMS envelope protects the request and its challenge password. The Helm chart's `ingress.protocolHttp` routes do not include the SCEP paths.
- The CA bound to the endpoint must hold its private key and certificate, be online (not in [Offline Mode](CA-Offline-Mode)) and not revoked. Its key must be RSA and held in software: the client encrypts its request to the CA certificate, and UCM decrypts it with the CA key. HSM-backed CAs are refused, and since v2.248 EC and other non-RSA CAs too: the SCEP pickers leave them out, the API refuses them, and a CA already saved is reported as not usable on the overview. Otherwise every operation answers **503** with the reason.

---

## SCEP Profiles (multiple endpoints)

Profiles let one UCM instance serve **several independent SCEP endpoints**, each with its own certificate policy: device certs, user certs, or per-tenant enrollments no longer share a single global endpoint. Requested in [#228](https://github.com/NeySlim/ultimate-ca-manager/issues/228).

### Per-profile URL

```
https://your-ucm-server:8443/scep/<profile>/pkiclient.exe
```

`<profile>` is the profile's URL segment (lowercase letters, digits, hyphens), chosen when creating the profile. All standard operations (`GetCACaps`, `GetCACert`, `PKIOperation`) work on the profile URL. The unlabelled `/scep/pkiclient.exe` endpoint keeps serving the global configuration, so existing enrollments are unaffected.

### What a profile binds

| Setting | Effect |
|---------|--------|
| **CA** | The CA that signs certificates enrolled through this profile |
| **Certificate template** (optional) | The template's key usage, extended key usage and **validity** govern every certificate issued through the profile; SANs still come from the device's CSR. Since v2.251 its signature digest and [custom extensions](Certificate-Templates#custom-extensions-since-v2251) apply too. Without a template, the CSR's requested extensions apply, filtered by the standard SCEP allowlist |
| **Challenge password** | Per-profile secret, stored encrypted, with the same enforced expiry window as the global challenge (`Challenge Password Validity`) |
| **Auto-approve** | Per-profile approval policy |
| **Enabled** | Disable a profile to refuse its enrollments without deleting it |
| **Manual approval** | A request that came through the profile is approved with the profile's template (validity, key usages), exactly as auto-approval issues it, even if the profile was disabled meanwhile; the profile cannot be deleted while such requests are pending, and a renewal request approved by hand archives the certificate it renews (since v2.228) |

A template bound to a profile cannot carry the purposes no enrollee may hold (OCSP signing, timestamping, any purpose, Smartcard Logon), and a SCEP renewal never carries them over from the previous certificate. Smartcard Logon is the one exception: it is allowed when the profile validates against Microsoft Intune, which vouches for the requester's identity (since v2.228).

### Managing profiles

- **UI**: SCEP page → **Profiles** tab (the view the page opens on), with chips by state: **New profile** in the page head; a profile opens in the inspector to edit, disable, delete, copy its URL or regenerate its challenge. Regenerating asks first, then shows the new value once in a dialog to copy.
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

1. **Download CA Certificate** (response is DER-encoded; a PKCS#7 bundle of the chain only with **Return full chain in GetCACert**)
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

Windows has no command-line SCEP client: `certreq` builds a PKCS#10 request but cannot submit it over SCEP. Windows devices enroll over SCEP through Microsoft Intune (see [Microsoft Intune](#mdm-systems) below). Domain-joined machines can use [Windows Autoenrollment](Windows-Autoenrollment) instead.

---

## Linux Enrollment

### Using sscep

sscep speaks plain HTTP only (sscep 0.10.0 refuses an `https://` URL): turn on **Serve on plain HTTP** on the SCEP **Configuration** tab, and use the HTTP protocol port.

```bash
# Install sscep
sudo apt install sscep  # Debian/Ubuntu
sudo dnf install sscep  # RHEL/Rocky

# Get CA certificate
sscep getca \
  -u http://ucm.example.com:8080/scep/pkiclient.exe \
  -c ca.pem

# Generate key and request; the challenge password goes in the CSR
openssl genrsa -out device.key 2048
cat > device.cnf <<'EOF'
[req]
prompt = no
distinguished_name = dn
attributes = attrs
[dn]
CN = device01.example.com
[attrs]
challengePassword = your-challenge-password
EOF
openssl req -new -key device.key -config device.cnf -out device.csr

# Enroll (AES envelope, SHA-256 signature)
sscep enroll \
  -u http://ucm.example.com:8080/scep/pkiclient.exe \
  -c ca.pem \
  -k device.key \
  -r device.csr \
  -l device.pem \
  -E aes -S sha256
```

When GetCACert returns the chain (**Return full chain in GetCACert**), `sscep getca` writes one file per certificate (`ca.pem-0`, `ca.pem-1`, ...); pass the CA certificate's file to `-c`. With manual approval, `sscep enroll` keeps polling (`-t`, `-T`, `-n`) while the request is pending.

---

## SCEP Request Management

### View Pending Requests

Navigate to: **Modules → Protocols → SCEP**, **Requests** tab

The list has chips by state (**All**, **Pending**, **Approved**, **Rejected**, each with its count) and shows for each request its name (the subject), transaction ID, profile (or the CA-wide endpoint), authority, request date and state. It is paged and sorted by the server, so every request is reachable (`GET /api/v2/scep/requests`, `page`, `per_page`, `sort_by`; 2.x showed the first 50 only).

![SCEP requests](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/scep.png)

### Approve Request

1. Click the request in the list: it opens in the inspector
2. Review the request details: transaction ID, subject, status, date, and the CSR in PEM (collapsed)
3. Click **Approve** or **Reject**

### Auto-Approval

The global endpoint has its own **Auto-approve requests** toggle on the **Configuration** tab, and each [profile](#scep-profiles-multiple-endpoints) has its own. When on, enrollment requests with a valid challenge password are issued immediately without manual review. There is no per-IP-range or per-subject-pattern filtering.

Since 3.11 auto-approval needs a challenge, or Intune validation on a profile. Before, it could be saved without one, and every enrollment was then refused. Creating a profile, or changing its `auto_approve`, `intune_enabled` or challenge, into auto-approval with no challenge and no Intune validation now answers `400` with `details.reason` `scep_challenge_required`; so does `PATCH /api/v2/scep/config` turning **Auto-approve requests** on, or changing the CA while it is on, toward a CA without a challenge. `UCM_SCEP_ALLOW_NO_CHALLENGE` lifts the check. Profiles and settings saved so before are not changed: such a profile carries `enrollment_blocked` `no_challenge` and shows **Enrollment refused**, and `GET /api/v2/scep/config` gives `auto_approve_blocked`.

---

### Requests held for approval (3.0)

A policy that requires approval holds a SCEP request as PENDING even on a profile that approves automatically, and queues it in **Approvals** (see [Approval Workflows](Approval-Workflows)). Approving it from either queue issues the certificate, which the client fetches with GetCertInitial; a rejection answers FAILURE. The approval request decides and the SCEP request follows it. In 2.x such a policy did not hold SCEP requests: before upgrading, check that your devices poll while PENDING. An approved renewal fires `certificate.renewed`.

### Renewal and deployments (3.0)

When a SCEP renewal issues the certificate into a new row, its deploy bindings move to the new certificate and the renewal is deployed. A binding that sends the private key, and the HTTPS listener binding, stay on the previous certificate while UCM holds no key for the new one: they are flagged (`needs_attention`, the bell, the overview queue and the `certificate.binding_left_behind` event) until the key is imported or the binding is set again. See [Deploy Hooks](Deploy-Hooks).

## Challenge Password

The challenge password is a shared secret, not tied to a specific device: one per CA for the global endpoint, and one per [profile](#scep-profiles-multiple-endpoints) on profile URLs. The one of a CA is always generated by UCM (a CA has none until it is regenerated) and cannot be typed. The one of a profile is either typed in the profile form (`challenge_password` on the profile API) or generated by **Regenerate**.

1. Generate (or rotate) the challenge for a CA, or use **Regenerate** in the CA inspector of the **Challenges of the authorities** tab (requires `write:scep`):
   ```bash
   curl -X POST -H "X-API-Key: $UCM_API_KEY" \
     https://your-ucm:8443/api/v2/scep/challenge/{ca_id}/regenerate
   ```
2. Read the current challenge on the **Challenges of the authorities** tab of the SCEP page: the list shows each CA's challenge state and age without the secret (`GET /api/v2/scep/challenges`, `read:scep`), and a CA opens in the inspector, where **Show** or **Copy** reads the secret, one audited read per action. The API reads it with `GET /api/v2/scep/challenge/{ca_id}` (also requires `write:scep`)
3. Distribute it to devices enrolling against that CA
4. The challenge is **not** consumed on first use, but it expires: after the **Challenge Password Validity** period (default 24 hours) initial enrollments are refused until it is regenerated. A renewal signed by a certificate the same endpoint issued does not use the challenge, so neither expiry nor rotation stops it; a certificate issued by another profile, ACME, EST or the UI still needs the endpoint's challenge

---

## Certificate Templates

### Default behaviour (global endpoint)

Certificates enrolled through the global endpoint are issued with:
- **Validity**: 365 days
- **Key Usage / Extended Key Usage**: taken from the device's CSR, filtered by the SCEP allowlist (serverAuth, clientAuth, emailProtection, codeSigning, IPsec IKE; sensitive EKUs such as OCSPSigning/timeStamping are stripped)
- **Subject / SANs**: from the CSR

### Template-governed issuance (via profiles)

To enforce a policy per device type, bind a certificate template to a [SCEP profile](#scep-profiles-multiple-endpoints): the template's key usage, extended key usage and validity then govern every certificate issued through that profile's URL, regardless of what the CSR requests. For example:

**Mobile devices**: template *Mobile* (validity 730 days, EKU clientAuth + emailProtection) bound to profile `mobile`:
```
https://your-ucm-server:8443/scep/mobile/pkiclient.exe
```

**Network equipment**: template *Network* (validity 1095 days, EKU clientAuth + serverAuth) bound to profile `network`:
```
https://your-ucm-server:8443/scep/network/pkiclient.exe
```

---

## Monitoring

### SCEP Statistics

The state chips of the **Requests** tab (and `GET /api/v2/scep/stats`) show the number of requests: total, pending, approved and rejected. The automation health card of the overview charts the SCEP requests of each day, succeeded and failed.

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
   - Check the Requests tab of the SCEP page
   - Check Approvals: a policy that requires approval holds the request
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

- ✅ Rotate challenge passwords regularly (regenerate endpoint); enrolled devices keep renewing with their certificate
- ❌ Don't hardcode in profiles
- ❌ Don't use weak passwords

### Network Security

- ✅ Prefer HTTPS; turn on **Serve on plain HTTP** only for clients that need it (the CMS envelope still protects the challenge)
- ✅ Restrict SCEP endpoint to internal network
- ✅ Use firewall rules for IP filtering

### Certificate Policies

- ✅ Short validity periods
- ✅ Renew before expiration (renewal is started by the device)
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

Intune issues a per-device challenge that only its own API can validate, so the profile needs Intune validation switched on and an Entra app registration, defined once under **SCEP → Intune app registrations** (since 2.233) and picked by every profile of that tenant; on upgrade, profiles that shared the same credentials share one registration, a different secret keeps its own. Since 2.243, changing the tenant or client ID of a registration with a saved secret requires typing the secret again, to save and to test. The full walkthrough, from the app registration to the per-platform Intune profile, is in the repository: [docs/integrations/intune-scep.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/integrations/intune-scep.md). Two platform details from it: the Windows client appends `/pkiclient.exe` to the URL it is given, so the Windows profile takes the URL without it, and Windows needs UCM v2.232 or later.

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
- [Approval Workflows](Approval-Workflows) - Requests held for approval
- [Troubleshooting](Troubleshooting) - Common issues

---

## Standards Compliance

- ✅ **RFC 8894** - Simple Certificate Enrollment Protocol (SCEP)
- ✅ **PKCS#7** - Cryptographic Message Syntax
- ✅ **PKCS#10** - Certificate Request Syntax

---

**Need Help?** See [Troubleshooting](Troubleshooting) or [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
