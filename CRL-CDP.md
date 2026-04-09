# CRL & CDP Distribution Guide

****Version:** 2.111  
**Status:** ✅ Production Ready

Complete guide to Certificate Revocation Lists (CRL), Delta CRLs, Distribution Points (CDP), and the HTTP Protocol Server in UCM.

---

## 📋 What are CRLs?

**Certificate Revocation List (CRL)** is a signed list of revoked certificates published by a Certificate Authority.

### Why CRLs Matter
- ✅ Clients can verify if a certificate has been revoked
- ✅ Standard method for revocation checking (RFC 5280)
- ✅ Public access without authentication
- ✅ Distributed via HTTP for easy access

### RFC 5280 Compliance
UCM implements RFC 5280-compliant CRLs with:
- CRL Number extension (sequential versioning)
- Authority Key Identifier (links to CA)
- Revocation Reason codes
- Next Update time
- **Delta CRL Indicator** (RFC 5280 §5.2.4) — incremental CRL updates
- **FreshestCRL** extension (RFC 5280 §5.2.6) — points base CRLs to delta CRL CDP

---

## 🌐 HTTP Protocol Server

UCM includes a dedicated **HTTP-only protocol server** for serving CDP and OCSP endpoints on a separate port.

### Why a Separate HTTP Server?

When a client connects to UCM over TLS, it may need to verify UCM's certificate by checking the CRL or OCSP responder. If those endpoints are also served over TLS on the same server, the client enters a **TLS verification loop** — it can't verify the certificate because it needs to fetch the CRL, but it can't fetch the CRL without first verifying the certificate.

The HTTP protocol server on port 8080 breaks this cycle by serving CDP and OCSP responses over plain HTTP. Since CRLs and OCSP responses are **cryptographically signed** by the CA, transport-layer encryption is not required for integrity.

### Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| **HTTP_PROTOCOL_PORT** | `8080` | Port for the HTTP protocol server. Set to `0` to disable. |
| **Protocol Base URL** | Auto-generated | Configurable in **Settings → General**. Used in CDP/OCSP URLs embedded in certificates. |

The port can be configured via:
1. Environment variable: `HTTP_PROTOCOL_PORT=8080`
2. Database setting: `http_protocol_port` in SystemConfig
3. Default: `8080`

### Protocol Base URL

The protocol base URL determines how CDP and OCSP URLs are embedded in issued certificates. UCM resolves it with this priority:

1. **Explicit configuration** — `protocol_base_url` set in Settings → General (highest priority)
2. **Auto-generated from HTTP port** — `http://{hostname}:{http_protocol_port}` (if HTTP server is enabled)
3. **Current request URL** — falls back to the HTTPS URL of the main server

Example: If the protocol base URL is `http://pki.example.com:8080`, CDP URLs will be `http://pki.example.com:8080/cdp/{refid}.crl`.

### Endpoints Served

The HTTP protocol server only responds to:
- `/cdp/*` — CRL Distribution Point downloads
- `/ocsp` — OCSP responder
- `/ca/*` — AIA CA Issuers certificate downloads
- `/health` — Health check

All other paths return `404 Not Found`.

### Docker Configuration

When running UCM in Docker, you must expose the HTTP protocol port in addition to the HTTPS port:

```bash
docker run -p 8443:8443 -p 8080:8080 ucm:latest
```

### Firewall

Port 8080 must be open for external clients to fetch CRLs, OCSP responses, and CA certificates:

```bash
# UFW (Debian/Ubuntu)
sudo ufw allow 8080/tcp

# firewalld (RHEL/Rocky)
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

---

## 🔐 Enabling CDP for a CA

### Automatic CDP

Starting with v2.107, UCM **automatically enables CDP** when creating a new CA — provided a **Protocol Base URL** or HTTP protocol server is configured. The CDP URL is auto-generated as `http://{base_url}/cdp/{ca_refid}.crl`. No manual steps required.

> 💡 To benefit from auto-CDP, configure your **FQDN** and/or **Protocol Base URL** in Settings → General **before** creating CAs.

### Manual CDP Configuration

If CDP was not auto-enabled (e.g., no protocol base URL was configured at creation time), enable it manually:

### Step 1: Navigate to CA Details
1. Go to **CAs** page
2. Click on the CA you want to configure
3. Scroll to **"CRL Distribution Points"** section

### Step 2: Enable CDP
1. Toggle **"Enable CDP"** to ON
2. The CDP URL template field appears

### Step 3: Configure CDP URL Template

Enter the template URL where CRLs will be published:
```
http://your-server:8080/cdp/{ca_refid}.crl
```

**Template Variables**:
- `{ca_refid}` - Automatically replaced with the CA's refid (UUID)
- Example: `{ca_refid}` = `550e8400-e29b-41d4-a716-446655440000` → URL becomes `http://your-server:8080/cdp/550e8400-e29b-41d4-a716-446655440000.crl`

> **Why refid instead of numeric ID?** Using UUIDs (refid) prevents CA enumeration — sequential numeric IDs would allow an attacker to guess and probe for other CAs. Legacy numeric ID URLs (e.g., `/cdp/5.crl`) are still supported for backward compatibility.

**Multiple URLs** (optional):
```
http://primary-server:8080/cdp/{ca_refid}.crl
http://backup-server/cdp/{ca_refid}.crl
```

### Step 4: Save Configuration
1. Click **"Save Configuration"**
2. CDP is now enabled for this CA
3. All future certificates will include CDP extension

---

## 📤 CRL Distribution Endpoints

UCM provides **public CRL endpoints** per CA (no authentication required). These are served on both the main HTTPS server (port 8443) and the HTTP protocol server (port 8080).

### Full CRL Download
```bash
# Via HTTP protocol server (recommended — avoids TLS verification loops)
GET http://your-server:8080/cdp/{ca_refid}.crl

# Via HTTPS main server
GET https://your-server:8443/cdp/{ca_refid}.crl

# Legacy numeric ID (backward compatible)
GET http://your-server:8080/cdp/{ca_id}.crl
```
- Returns the full (base) CRL for the specified CA
- No authentication required
- Accepts both refid (UUID) and legacy numeric ID
- Includes `Cache-Control` and `Last-Modified` headers

### Delta CRL Download
```bash
GET http://your-server:8080/cdp/{ca_refid}-delta.crl
```
- Returns the latest delta CRL (only revocations since last base CRL)
- Only available when delta CRL is enabled for the CA
- Smaller payload — ideal for frequent polling

---

## 🔄 CRL Generation

### Automatic Generation

CRLs are **automatically generated** when:
1. ✅ A certificate is revoked
2. ✅ CRL "Next Update" time is reached — auto-regenerated by the background scheduler
3. ✅ Manual regeneration is triggered

### Manual Generation

#### Method 1: From CRL Management Page
1. Go to **CRL Management** (sidebar)
2. Find the CA in the table
3. Click **"Generate CRL"** button
4. CRL is regenerated immediately

#### Method 2: From CA Details Page
1. Go to CA Details
2. Scroll to CDP section
3. Click **"Generate CRL"** button

#### Method 3: Via API
```bash
curl -X POST https://your-server:8443/api/v2/crl/{ca_id}/generate \
  -H "Cookie: session=YOUR_SESSION_COOKIE"
```

---

## 📊 CRL Management Page

Access: **Sidebar → CRL Management**

### Features

**Table Columns**:
- **CA Name** - Certificate Authority name
- **CDP Status** - Enabled/Disabled badge
- **CRL Status** - Up-to-date/Expiring Soon/Stale/Never Generated
- **Revoked Certificates** - Count of revoked certs
- **Last Update** - When CRL was last generated
- **Actions** - Download PEM, Download DER, Generate

**Status Badges**:
- 🟢 **Up-to-date** - CRL is fresh, valid until Next Update
- 🟡 **Expiring Soon** - Less than 24 hours until Next Update
- 🔴 **Stale** - Next Update time has passed
- ⚪ **Never Generated** - No CRL created yet

**Bulk Actions**:
- **Refresh All** - Regenerate CRLs for all CAs with CDP enabled

---

## 🔍 Viewing CRL Information

### CRL Download
**URL**: `http://your-server:8080/cdp/{ca_refid}.crl`
- No authentication required
- Public access for revocation checking

**Access**:
1. Go to CA Details page
2. Click **"View CRL Info"** in CDP section

---

## 📜 CRL Contents

### What's in a CRL?

```
Certificate Revocation List (CRL):
    Version: 2 (0x1)
    Signature Algorithm: ecdsa-with-SHA256
    Issuer: CN=Intermediate CA, O=Company, C=US
    Last Update: Jan  5 14:30:00 2026 GMT
    Next Update: Jan 12 14:30:00 2026 GMT
    CRL extensions:
        X509v3 CRL Number: 42
        X509v3 Authority Key Identifier:
            keyid:AB:CD:EF:12:34:56:78:90:...

Revoked Certificates:
    Serial Number: 1A2B3C4D5E6F7890
        Revocation Date: Jan  4 10:15:30 2026 GMT
        CRL entry extensions:
            X509v3 CRL Reason Code: Key Compromise
    Serial Number: 9876543210ABCDEF
        Revocation Date: Jan  5 09:22:11 2026 GMT
        CRL entry extensions:
            X509v3 CRL Reason Code: Superseded
```

### Extensions Included

**CRL Extensions** (apply to entire CRL):
- **CRL Number** - Sequential version number (auto-increment)
- **Authority Key Identifier** - Links CRL to issuing CA
- **Issuing Distribution Point** (optional) - Scope of this CRL

**Entry Extensions** (per revoked certificate):
- **Revocation Reason** - Why certificate was revoked
  - Key Compromise
  - CA Compromise
  - Affiliation Changed
  - Superseded
  - Cessation of Operation
  - Certificate Hold
  - Privilege Withdrawn
  - AA Compromise

---

## 🔄 Delta CRL Support (RFC 5280 §5.2.4)

Delta CRLs contain only the revocations that occurred since the last full (base) CRL was generated. This significantly reduces the download size for clients that already have a recent base CRL.

### What are Delta CRLs?

| Aspect | Full (Base) CRL | Delta CRL |
|--------|----------------|-----------|
| Content | All revoked certificates | Only new revocations since last base |
| Size | Grows over time | Always small |
| Use case | Initial download | Frequent updates |
| RFC Extension | CRL Number | DeltaCRLIndicator (CRITICAL) |

### Enabling Delta CRL

#### From the CRL/OCSP Page
1. Navigate to **CRL/OCSP** in the sidebar
2. Find the CA in the table
3. **CDP must be enabled first** (the Delta CRL toggle is disabled otherwise)
4. Toggle the **"Delta CRL"** column ON
5. Click the CA row to open the detail panel
6. Configure the **interval** (1h to 168h) — how often delta CRLs are auto-generated

#### Via API
```bash
# Enable delta CRL with 4-hour interval
curl -X POST https://your-server:8443/api/v2/crl/{ca_id}/delta-config \
  -H "Cookie: session=YOUR_SESSION_COOKIE" \
  -H "Content-Type: application/json" \
  -d '{"enabled": true, "interval": 4}'
```

### How It Works

1. **Base CRL generated** → includes `FreshestCRL` extension pointing to `http://server:8080/cdp/{ca_refid}-delta.crl`
2. **Delta CRL generated** → includes `DeltaCRLIndicator` (CRITICAL) with base CRL number reference
3. **CRL numbers are shared** → base and delta CRLs use the same monotonically increasing sequence
4. **Scheduler auto-generates** delta CRLs at the configured interval (e.g., every 4 hours)

### Delta CRL API Endpoints

| Method | Endpoint | Permission | Description |
|--------|----------|------------|-------------|
| GET | `/api/v2/crl/{ca_id}/delta` | `read:crl` | Get latest delta CRL metadata + PEM |
| POST | `/api/v2/crl/{ca_id}/delta/regenerate` | `write:crl` | Force delta CRL generation |
| POST | `/api/v2/crl/{ca_id}/delta-config` | `write:crl` | Configure enabled/interval |

### Delta CRL Configuration

| Parameter | Type | Range | Default | Description |
|-----------|------|-------|---------|-------------|
| `enabled` | boolean | — | `false` | Enable/disable delta CRL for this CA |
| `interval` | integer | 1–168 hours | 4 | How often to auto-generate delta CRLs |

### Verifying Delta CRLs

```bash
# Download delta CRL
curl http://your-server:8080/cdp/{ca_refid}-delta.crl -o delta.crl

# View delta CRL contents
openssl crl -in delta.crl -inform DER -text -noout

# Expected output includes:
#   X509v3 Delta CRL Indicator: critical
#       4                              ← base CRL number
#   X509v3 CRL Number:
#       5                              ← delta CRL number
```

---

## 🛠️ Testing CRL Distribution

### Test 1: Download CRL
```bash
# Download CRL via HTTP protocol server
curl http://your-server:8080/cdp/{ca_refid}.crl -o crl.crl
```

### Test 2: Verify CRL Signature
```bash
# Extract CA certificate
openssl x509 -in ca.pem -out ca.crt

# Verify CRL was signed by CA
openssl crl -in crl.pem -CAfile ca.crt -noout
# Output: "verify OK" if valid
```

### Test 3: View CRL Contents
```bash
# Human-readable format
openssl crl -in crl.pem -text -noout

# Check revoked certificates
openssl crl -in crl.pem -text -noout | grep -A5 "Serial Number"
```

### Test 4: Check Certificate for CDP Extension
```bash
# View certificate
openssl x509 -in certificate.pem -text -noout | grep -A3 "CRL Distribution"

# Should show:
#   X509v3 CRL Distribution Points:
#       Full Name:
#           URI:http://your-server:8080/cdp/550e8400-e29b-41d4-a716-446655440000.crl
```

---

## 📊 Best Practices

### CRL Lifetime
- **Next Update**: 7 days (UCM default)
- **Rationale**: Balance between freshness and load
- **Recommendation**: 
  - High-security: 24 hours
  - Standard: 7 days
  - Low-risk: 30 days

### CDP URL Configuration
1. ✅ Use the HTTP protocol server (port 8080) for CDP URLs to avoid TLS verification loops
2. ✅ Ensure URL is publicly accessible
3. ✅ Test URL from external network
4. ✅ Use reliable hostname (not IP address)
5. ✅ Consider CDN for high-traffic scenarios

### CRL Regeneration
- ✅ Automatic regeneration on revocation (recommended)
- ✅ Manual regeneration for immediate updates
- ✅ Scheduled regeneration for predictable updates

### Monitoring
1. ✅ Check CRL status regularly (CRL Management page)
2. ✅ Monitor for "Stale" CRLs
3. ✅ Verify public endpoints are accessible
4. ✅ Set up alerts for CRL generation failures

---

## 🔍 Troubleshooting

### CRL Shows "Never Generated"
- ✅ Click "Generate CRL" manually
- ✅ Verify CDP is enabled
- ✅ Check logs: `journalctl -u ucm -n 100`

### CRL Shows "Stale"
- ✅ Click "Generate CRL" to force regeneration
- ✅ Check if auto-generation is working (revoke test cert)
- ✅ Verify database connectivity

### CDP URL Not Accessible
- ✅ Verify firewall allows port 8080 (HTTP protocol server) or 8443 (HTTPS)
- ✅ Test locally: `curl http://localhost:8080/cdp/{ca_refid}.crl`
- ✅ Check DNS resolution
- ✅ In Docker, ensure `-p 8080:8080` is set

### Certificate Doesn't Include CDP Extension
- ✅ CDP must be enabled **before** certificate issuance (since v2.107, CDP is auto-enabled for new CAs when a protocol base URL is configured)
- ✅ Existing certificates don't get CDP extension (reissue required)
- ✅ Verify in certificate: `openssl x509 -in cert.pem -text -noout | grep CRL`

### CRL Signature Verification Fails
- ✅ Ensure using correct CA certificate for verification
- ✅ Check CA is not revoked
- ✅ Verify CRL was generated by the right CA

---

## 📚 Related Pages

- [CA Management](CA-Management)
- [Certificate Operations](Certificate-Operations)
- [OCSP Responder](OCSP-Responder)
- [AIA CA Issuers](AIA-CA-Issuers)
- [API Reference - CRL Endpoints](API-Reference#crl-endpoints)

---

**Last Updated**: 2026-04-02
