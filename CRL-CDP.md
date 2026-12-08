# CRL & CDP Distribution Guide

**Version:** 3.7  
**Status:** ✅ Production Ready

Complete guide to Certificate Revocation Lists (CRL), Delta CRLs, Distribution Points (CDP), and the HTTP Protocol Server in UCM.

---

## What are CRLs?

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
- **Delta CRL Indicator** (RFC 5280 §5.2.4): incremental CRL updates
- **FreshestCRL** extension (RFC 5280 §5.2.6): points base CRLs to delta CRL CDP
- **AKI = signing CA SKI** (RFC 5280 §5.2.1, since v2.194): CRLs identify the key that signed them, critical for intermediate CAs
- **reasonCode hygiene** (§5.3.1, since v2.194): `unspecified` omitted, `removeFromCRL` on delta CRLs only, optional `invalidityDate` (§5.3.2)
- **IDP parity** (§5.2.4, since v2.194): IssuingDistributionPoint omitted on both base and delta (unpartitioned CRLs)
- **Configurable signature digest** (since v2.195): SHA-256, SHA-384 or SHA-512 per CA, the digest matching the CA key by default
- **Signed with the CA certificate's key only** (3.0): a CA whose stored key is not the key of its certificate (a certificate or key replaced alone) signs no CRL: the scheduled CRL is skipped with an error in the log, and a manual full or delta regeneration answers `409` with the reason. UCM signs no CRL either for a CA held without its key

---

## HTTP Protocol Server

UCM includes a dedicated **HTTP-only protocol server** for serving CDP and OCSP endpoints on a separate port.

### Why a Separate HTTP Server?

When a client connects to UCM over TLS, it may need to verify UCM's certificate by checking the CRL or OCSP responder. If those endpoints are also served over TLS on the same server, the client enters a **TLS verification loop**: it can't verify the certificate because it needs to fetch the CRL, but it can't fetch the CRL without first verifying the certificate.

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

1. **Explicit configuration**: `protocol_base_url` set in **Settings → General** (highest priority)
2. **Auto-generated from HTTP port**: `http://{hostname}:{http_protocol_port}` (if HTTP server is enabled)
3. **Current request URL**: falls back to the HTTPS URL of the main server

Example: If the protocol base URL is `http://pki.example.com:8080`, CDP URLs will be `http://pki.example.com:8080/cdp/{refid}.crl`.

**Public port behind a reverse proxy.** A Protocol Base URL without a port takes the HTTP protocol port (the listen port, 8080 by default). When a reverse proxy publishes the CDP/OCSP/AIA endpoints on another port, type that port explicitly, `:80` included: `http://pki.example.com:80` advertises `http://pki.example.com/cdp/{refid}.crl` while UCM keeps listening on 8080. The same rule applies to the admin Base URL (`https://admin.example.com:443` with UCM listening on 8443). Since v2.224.

**HTTP protocol port set to 0** (since v2.249): with the built-in listener disabled and a Protocol Base URL without a port, the CDP, OCSP and AIA URLs use port 80, where they used to read `http://host:0/...`, and the public endpoint preflight probes port 80. The upgrade removes the `:0` from the URLs stored on each CA (migration 122); certificates issued before keep it and must be reissued.

### Endpoints Served

The HTTP protocol server only responds to:
- `/cdp/*`: CRL Distribution Point downloads
- `/ocsp`: OCSP responder
- `/ca/*`: AIA CA Issuers certificate downloads
- `/health`: health check
- `/.well-known/acme-challenge/*`: HTTP-01 files of the ACME client's pending orders
- `/scep/.../pkiclient.exe` and `/cgi-bin/pkiclient.exe`: only with **Serve on plain HTTP** on the SCEP page (since v2.252)

All other paths return `404 Not Found`.

### DoS hardening: per-CA CRL serialisation (since v2.142)

On-demand CRL generation (`/cdp/<ca-id>.crl`) is **serialised per CA** with a per-CA lock. If a generation is already in flight for the same CA, a new request waits up to 30 seconds for it and then serves the freshly generated CRL; only when generation takes longer does it answer:

```http
503 Service Unavailable
Retry-After: 5
```

This closes a CPU/IO DoS vector where many concurrent clients could pin the worker pool by hitting the same `/cdp/<ca>.crl` endpoint simultaneously. The lock is **per CA**: generation for *different* CAs still proceeds in parallel.

Clients (browsers, OpenSSL, validators) honour `Retry-After` automatically. Custom integrations should retry after the indicated delay.

When a cached CRL is available, it is served directly (pre-generated bytes) without holding the lock.

### Docker Configuration

When running UCM in Docker, you must expose the HTTP protocol port in addition to the HTTPS port:

```bash
docker run -p 8443:8443 -p 8080:8080 \
  -v ucm-data:/opt/ucm/data -v ucm-config:/etc/ucm \
  neyslim/ultimate-ca-manager:3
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

## Enabling CDP for a CA

### Automatic CDP

Starting with v2.107, UCM **automatically enables CDP** when creating a new CA, provided a **Protocol Base URL** or HTTP protocol server is configured. The CDP URL is auto-generated as `http://{base_url}/cdp/{ca_refid}.crl`. No manual steps required.

> 💡 To benefit from auto-CDP, configure your **FQDN** and/or **Protocol Base URL** in **Settings → General** **before** creating CAs.

### Manual CDP Configuration

If CDP was not auto-enabled (e.g., no protocol base URL was configured at creation time), enable it on the **CRL / OCSP** page (**Modules → Protocols → CRL / OCSP** in the top bar):

1. Click the CA's row: it opens in the inspector. The switches are unavailable for CAs without a private key
2. In the **Publication** section, tick **Auto-Regen**. This enables CDP for the CA: UCM generates and refreshes its CRL, and, when the CA has no HTTP CDP URL yet, adds `{protocol base URL}/cdp/{ca_refid}.crl` (it refuses with an error while neither FQDN nor Protocol Base URL is set in Settings)
3. The **Distribution Points** section lists the CDP URLs embedded in new certificates, and **Add URL** adds another one

`{ca_refid}` is the CA's refid (UUID), for example `http://your-server:8080/cdp/550e8400-e29b-41d4-a716-446655440000.crl`.

> **Why refid instead of numeric ID?** Using UUIDs (refid) prevents CA enumeration: sequential numeric IDs would allow an attacker to guess and probe for other CAs. Legacy numeric ID URLs (e.g., `/cdp/5.crl`) are still supported for backward compatibility.

> **Named URLs (since v2.195, opt-in):** a CA created with *Use CA name in protocol URLs* (Create CA → Advanced), or switched over later with **Use CA name** in the **Named URLs** part of its **Distribution Points** section, gets an immutable slug derived from its name, and CDP/AIA paths of new certificates use it instead of the refid: `/cdp/my-issuing-ca.crl`. Much easier when CRL/OCSP paths are configured manually in relying products. Both slug and refid forms always resolve; the slug cannot be changed once set and reveals the CA name in URLs.

**Multiple URLs** (optional):
```
http://primary-server:8080/cdp/{ca_refid}.crl
http://backup-server/cdp/{ca_refid}.crl
```

Certificates issued after the change include the CDP extension; existing certificates keep theirs.

---

### Revoked intermediate CAs (since v2.226)

When an intermediate CA is [revoked from its parent](CA-Management#revoke-it-intermediate-cas-since-v2226), its serial is added to the parent's persistent revocation list and the parent's CRL is regenerated at once; the entry stays on the CRL until the sub-CA certificate's original expiry, even after the sub-CA is deleted from UCM.

## CRL Distribution Endpoints

UCM provides **public CRL endpoints** per CA (no authentication required). These are served on both the main HTTPS server (port 8443) and the HTTP protocol server (port 8080).

### Full CRL Download
```bash
# Via HTTP protocol server (recommended: avoids TLS verification loops)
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
- Since v2.252 a delta on the new base is generated right after every complete CRL, so a revocation reaches the delta at once; a delta also lists a revocation its base lacks or lists under another reason
- Smaller payload, ideal for frequent polling

---

## CRL Generation

### Automatic Generation

CRLs are **automatically generated** when:
1. ✅ A certificate is revoked
2. ✅ CRL "Next Update" time is reached, or the publish cadence falls due: regenerated by the background scheduler (whether it is due is judged on the CRL served, the one with the highest number)
3. ✅ Manual regeneration is triggered
4. ✅ A backup is restored: UCM signs a fresh CRL (and delta CRL) for each CA that publishes one with its own key, and the restore summary names the CAs it could not sign for (3.0)

In [High Availability](High-Availability) mode, the scheduled CRL of a CA is signed once, by the node that holds its lease (15 minutes); every node serves the CRL of the highest number from the shared database.

### Manual Generation

#### Method 1: From the CRL / OCSP Page
1. Go to **Modules → Protocols → CRL / OCSP**
2. Click the CA's row to open it in the inspector
3. Click **Regenerate CRL** in its heading
4. CRL is regenerated immediately

#### Method 2: Via API
```bash
curl -X POST https://your-server:8443/api/v2/crl/{ca_id}/regenerate \
  -H "X-API-Key: $UCM_API_KEY"     # requires write:crl
```

The regeneration answers `409` with the reason when the CA's stored key is not its certificate's key.

---


## CRL Schedule: validity vs publish cadence (since v2.195)

The CRL **validity** (`nextUpdate` window) and the **publish cadence** are decoupled per CA. Publishing more often than the validity window gives relying parties a **grace period**: if one publication is missed, the previous CRL is still valid.

Example: validity 2 days, publish every 24 hours → clients always hold a CRL with at least ~1 day of margin.

### Configuration (CRL / OCSP page → CA → Publication)

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Validity | 1–1825 days (since v2.206; was 1–365) | 7 days | `nextUpdate` window of generated CRLs |
| Publish every | 1 h – validity | Auto (near expiry) | Scheduler republishes at this cadence; empty = legacy regenerate-near-expiry behaviour |
| Signature digest | SHA-256/384/512 | Matches the CA key | CRL signature algorithm |

Since v2.251 a CA with no CRL digest set signs its CRLs with the digest matching its key: SHA-384 under P-384, SHA-512 under P-521, SHA-256 under RSA and P-256 (it signed with SHA-256 before, whatever the key); a digest set on the CA still applies. CRLs already issued are unchanged, the next one follows the new default (#397).

The publish interval must not exceed the validity (the API rejects it): the margin *is* the grace period. When a cadence is configured, `next_publish` is exposed in CRL metadata and shown in the UI.

**Extended validity for offline CAs (since v2.206):** the validity selector offers 1d/2d/3d/7d/14d/30d/**90d/180d/1y/3y/5y**, and the API accepts `validity_days` up to **1825** (5 years). This is intended for **offline root CAs** that cannot re-sign CRLs on schedule: sign a long-lived CRL before taking the root offline (see [CA Offline Mode](CA-Offline-Mode)). The UI shows a **warning for any validity beyond one year**: relying parties may keep stale revocation data for the full window, so a certificate revoked mid-window can still be accepted until the CRL expires. Online CAs should stay at short validity.

### Via API
```bash
# Read current schedule (returns crl_validity_days, crl_publish_interval_hours, crl_digest)
GET /api/v2/crl/{ca_id}/config            # read:crl

# Set validity 2 days, publish every 24h, sign with SHA-384 (write:crl)
curl -X POST https://your-server:8443/api/v2/crl/{ca_id}/config \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"validity_days": 2, "publish_interval_hours": 24, "digest": "sha384"}'

# Offline root CA: sign a 5-year CRL before taking the CA offline (since v2.206)
curl -X POST https://your-server:8443/api/v2/crl/{ca_id}/config \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"validity_days": 1825}'
```

`validity_days` outside 1 to 1825, or `publish_interval_hours` outside 1 to 8760 or above the validity, is rejected with `400`.

---

## Pushing CRLs to other hosts (since v2.233)

A CA's complete CRL can be pushed over SSH/SFTP to a deploy target every time it changes, for services that read a local CRL file (FreeRADIUS, nginx, HAProxy...). On the **CRL / OCSP** page, open the CA and use **CRL Deployment → Attach target** in its **Publication** section: destination path, PEM or DER, optional parent CRLs (PEM bundle) and an optional reload command. See [Deploy Hooks](Deploy-Hooks#deploying-crls-v2233).

## CRL Management Page

There is no separate CRL management page: CRLs are managed on **Modules → Protocols → CRL / OCSP**.

![CRL / OCSP page](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/crl-ocsp.png)

**List**: one row per CA, sorted by next update by default (the sort is kept in the address), with a search field and chips by CRL state: **All**, **Up to date**, **Under 24 h**, **Expired**, **No CRL**. The head of the list shows the OCSP responder's state, request count and cache hit rate.

**Columns**:
- **Name** of the CA
- **CRL**: number of the CRL served
- **Published**: date of the CRL served
- **Next update**
- **OCSP**: whether the CA answers OCSP
- **State**: the CRL state above

Clicking a CA opens it in the inspector, with **Regenerate CRL** and **Download** in its heading and four sections:
- **Overview**: CRL number, publication and next update, OCSP state, revoked count, summary
- **Publication**: **Auto-Regen** (CDP and automatic regeneration) and **Delta CRL** (needs Auto-Regen), **Validity**, **Publish every** and **Signature digest**, the delta CRL interval with **Generate Delta**, and **CRL Deployment**
- **OCSP**: **Answer OCSP for this authority**, request statistics and the delegated responder (see [OCSP Responder](OCSP-Responder))
- **Distribution Points**: **Named URLs**, the CDP and OCSP URLs, **AIA CA Issuers** (see [AIA CA Issuers](AIA-CA-Issuers)) and **Certificate Policies (CPS)**

The switches are unavailable for CAs without a private key.

---

## Viewing CRL Information

### CRL Download
**URL**: `http://your-server:8080/cdp/{ca_refid}.crl`
- No authentication required
- Public access for revocation checking

**Access**:
1. Go to **Modules → Protocols → CRL / OCSP**
2. Click the CA: the inspector shows the CRL and a **Download** button

---

## Persistent revocation records (since v2.214)

Revocations are stored independently of the certificate records (`revoked_serials` table):

- **Revocations survive deletion**: a revoked certificate that is later deleted keeps appearing on the CRL and answering `revoked` over OCSP until its original `notAfter` passes
- **Renewals publish the superseded serial**: an [in-place renewal](Certificate-Operations#renewing-certificates) records the previous serial with reason `superseded`, so relying parties that cached the old certificate see it invalidated
- Records expire naturally: once the original certificate's validity window has passed, the serial no longer needs a CRL entry
- **Compromised keys outlive deletion** (since v2.251): a record also keeps the SHA-256 of the revoked certificate's public key (migration 128), so a key revoked as compromised stays known once its certificate is deleted. See [Compromised keys](Certificate-Operations#compromised-keys-since-v2251)

- **Published or local** (3.0, #450): each record says whether UCM published the revocation. A local one, made under a CA held without its key, can be lifted by an administrator from the certificate's actions (`POST /api/v2/certificates/{id}/lift-local-revocation`, `admin:system`, audited `certificate_local_revocation_lifted`). A revocation that was published (a key held then or since, an offline CA, a delegated responder, a CRL UCM signed, an external CRL that lists it) is refused with `409`; a hold still lifts through Unhold

Two admin-only housekeeping toggles (**Settings → Security**, both **off by default** so records are kept as historical/renewal-chain data):
- **Auto-delete expired revoked certificates**: purge revoked *certificate records* (expired ones only) during CRL generation
- **Auto-purge stale revoked serials**: delete *revoked-serial records* (expired ones only) during CRL generation

---

## Externally-signed CRLs for offline / key-less CAs (since v2.215)

UCM can hold a CA it cannot sign for:

- an **offline CA** whose key was file-exported and wiped (or is password-protected)
- a **certificate-only import**: an external root imported without its key
- the **parent of an externally-signed CA** ([CSR mode](CA-Management#externally-signed-cas-csr-mode)), kept off the network

Such a CA cannot publish its own CRL, but a CRL generated **next to the offline key** can be uploaded and served in its place.

### Workflow

The typical case: a subordinate CA certificate is superseded or compromised, and its revocation belongs on the *root's* CRL.

1. Revoke the certificate at the offline root (its own tooling, e.g. `openssl ca -revoke sub-ca.pem`)
2. Generate the root CRL in the air-gapped environment (`openssl ca -gencrl -out root.crl`)
3. Upload it to UCM; the root key never goes online:

```bash
# Multipart file (PEM or DER)
curl -X POST https://your-server:8443/api/v2/cas/{ca_id}/crl \
  -H "X-API-Key: $UCM_API_KEY" \
  -F "file=@root.crl"

# Or from the UI: Authorities → the CA → Revocation → Upload CRL
```

Relying parties get the revocation from UCM's existing CDP endpoint (`/cdp/{ca_refid}.crl`, the same URL as self-generated CRLs), and OCSP answers `revoked` for the serials the uploaded CRL lists.

### Validation before acceptance

An upload is refused unless all of these hold:

| Check | Failure |
|---|---|
| CA is key-less or offline (UCM cannot sign for it) | `409`: CAs UCM signs for keep generating their own CRLs |
| Signature verifies against the CA certificate | `400` |
| CRL issuer DN matches the CA subject | `400` |
| Complete (non-delta) CRL with a `nextUpdate` | `400` |
| Newer than the currently served CRL: CRL number and `thisUpdate` must not regress | `409` |

A CRL without the CRLNumber extension (e.g. plain `openssl ca -gencrl` without `crlnumber` configured) is accepted; UCM keeps its internal numbering monotonic. When the extension is present, its number must be at least the currently served one: if the CA generated CRLs in UCM before going offline, continue from that number.

### UI

The detail of the CA on the **Authorities** page shows a **Revocation** section: CRL published, next update, CRL number, entry count with **External CRL** when it was uploaded, a warning when the next update is due in less than 24 hours or has passed (stale CRL: upload a fresh one), and **Upload CRL** for eligible CAs. Uploading requires the `write:crl` permission.

A stale CRL keeps being served rather than dropped (better stale than nothing, RFC 5280 §6.3.3): the warning is your cue to generate and upload a fresh one.

---

## CRL Contents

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
- **CRL Number** - Increasing number, never given to two CRLs of an issuer (allocated under a lock since v2.252). The highest number of each CA name and key is kept apart from the CA, carried by backups and never lowered by a restore, so a CA restored elsewhere or imported again continues above it
- **Authority Key Identifier** - Links CRL to issuing CA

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

## Delta CRL Support (RFC 5280 §5.2.4)

Delta CRLs contain only the revocations that occurred since the last full (base) CRL was generated. This significantly reduces the download size for clients that already have a recent base CRL.

### What are Delta CRLs?

| Aspect | Full (Base) CRL | Delta CRL |
|--------|----------------|-----------|
| Content | All revoked certificates | Only new revocations since last base |
| Size | Grows over time | Always small |
| Use case | Initial download | Frequent updates |
| RFC Extension | CRL Number | DeltaCRLIndicator (CRITICAL) |

### Enabling Delta CRL

#### From the CRL / OCSP Page
1. Navigate to **Modules → Protocols → CRL / OCSP**
2. Click the CA's row to open it in the inspector, section **Publication**
3. **Auto-Regen (CDP) must be enabled first** (the Delta CRL switch is unavailable otherwise)
4. Tick **Delta CRL**
5. In the **Delta CRL** part that appears, set the **Interval** (1h to 168h): how often delta CRLs are auto-generated. **Generate Delta** signs one at once

#### Via API
```bash
# Enable delta CRL with 4-hour interval
curl -X POST https://your-server:8443/api/v2/crl/{ca_id}/delta-config \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"enabled": true, "interval": 4}'
```

### How It Works

1. **Base CRL generated** → includes `FreshestCRL` extension pointing to `http://server:8080/cdp/{ca_refid}-delta.crl`
2. **Delta CRL generated** → includes `DeltaCRLIndicator` (CRITICAL) with base CRL number reference
3. **CRL numbers are shared** → base and delta CRLs use the same monotonically increasing sequence, which advances by two per regeneration (base, then its delta)
4. **Scheduler auto-generates** delta CRLs at the configured interval (e.g., every 4 hours), besides the one that follows each base

### Delta CRL API Endpoints

| Method | Endpoint | Permission | Description |
|--------|----------|------------|-------------|
| GET | `/api/v2/crl/{ca_id}/delta` | `read:crl` | Get latest delta CRL metadata + PEM |
| POST | `/api/v2/crl/{ca_id}/delta/regenerate` | `write:crl` | Force delta CRL generation |
| POST | `/api/v2/crl/{ca_id}/delta-config` | `write:crl` | Configure enabled/interval |

### Delta CRL Configuration

| Parameter | Type | Range | Default | Description |
|-----------|------|-------|---------|-------------|
| `enabled` | boolean | n/a | `false` | Enable/disable delta CRL for this CA |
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

## Testing CRL Distribution

### Test 1: Download CRL
```bash
# Download CRL via HTTP protocol server
curl http://your-server:8080/cdp/{ca_refid}.crl -o crl.crl
```

### Test 2: Verify CRL Signature
```bash
# Extract CA certificate
openssl x509 -in ca.pem -out ca.crt

# Verify CRL was signed by CA (the CDP serves DER)
openssl crl -inform DER -in crl.crl -CAfile ca.crt -noout
# Output: "verify OK" if valid
```

### Test 3: View CRL Contents
```bash
# Human-readable format
openssl crl -inform DER -in crl.crl -text -noout

# Check revoked certificates
openssl crl -inform DER -in crl.crl -text -noout | grep -A5 "Serial Number"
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

## Best Practices

### CRL Lifetime
- **Next Update**: 7 days (UCM default, configurable per CA since v2.195)
- **Rationale**: Balance between freshness and load
- **Recommendation**: 
  - High-security: 24 hours
  - Standard: 7 days
  - Low-risk: 30 days
  - Offline root CA: up to 5 years (since v2.206); accept that revocations published mid-window may not reach relying parties until the CRL expires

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
1. ✅ Check CRL status regularly (state chips of the CRL / OCSP page: **Under 24 h**, **Expired**, **No CRL**)
2. ✅ Monitor for CRLs past their next update: the overview's revocation coverage card and `GET /api/v2/dashboard/revocation` report the CRL state of the active CAs
3. ✅ Verify public endpoints are accessible
4. ✅ Set up alerts for CRL generation failures

---

## Troubleshooting

### CA Shows "No CRL"
- ✅ Open the CA and click **Regenerate CRL**
- ✅ Verify Auto-Regen is enabled for the CA
- ✅ A CA held without its key signs no CRL: upload one signed next to its key (see above)
- ✅ Check logs: `journalctl -u ucm -n 100`

### CRL Past Its Next Update
- ✅ Open the CA and click **Regenerate CRL** to force regeneration; a `409` names the reason (key not matching the CA certificate)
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

## Related Pages

- [CA Management](CA-Management)
- [Certificate Operations](Certificate-Operations)
- [OCSP Responder](OCSP-Responder)
- [AIA CA Issuers](AIA-CA-Issuers)
- [API Reference - CRL Endpoints](API-Reference#crl--ocsp-endpoints)

---

**Last Updated**: 2026-11-25
