# Certificate Discovery
Certificate Discovery scans your network to find TLS certificates on hosts, endpoints, and services. It connects to targets on specified ports, performs TLS handshakes, extracts certificate data, and compares findings against the UCM managed certificate inventory — giving you full visibility into managed and unmanaged certificates across your infrastructure.

![Discovery](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/dev/docs/screenshots/discovery.png)

---

## Overview

The Discovery page is organized into three tabs:

| Tab | Purpose |
|-----|---------|
| **Discovered** | View all found certificates with status, expiry, and details |
| **Profiles** | Manage reusable scan configurations with optional scheduling |
| **History** | Review past scan runs with statistics and error counts |

A **Quick Scan** button in the top toolbar (for `admin:system` holders; an icon alone on a phone) runs an immediate ad-hoc scan without creating a profile.

### Summary Statistics

Stat cards appear at the top of the Discovered tab (Expiring Soon and Errors only when not zero):

| Card | Description |
|------|-------------|
| **Total** | All discovered certificates |
| **Managed** | Certificates that match a UCM-managed certificate (by SHA-256 fingerprint) |
| **Unmanaged** | Certificates not found in the UCM inventory |
| **Expired** | Certificates past their `notAfter` date |
| **Expiring Soon** | Certificates expiring within 30 days |
| **Errors** | Targets that answered but whose TLS handshake or certificate failed (a refused connection, a timeout, a DNS or network failure is not recorded) |

The Managed, Unmanaged and Errors cards are **clickable** and filter the table to that category; Expired and Expiring Soon do not filter.

---

## Quick Start

### Run Your First Scan

1. Navigate to **Discovery** in the sidebar
2. Click the **Quick Scan** button in the toolbar
3. Enter one or more targets:
   - Hostnames: `mail.example.com`
   - IP addresses: `10.0.1.50`
   - CIDR ranges: `192.168.1.0/24`
   - Host with port: `myserver.local:8443`
4. Optionally adjust ports (default: **443**)
5. Click **Scan**
6. Watch real-time progress via the progress bar
7. Review results in the **Discovered** tab

### What Happens During a Scan

1. **Target parsing** — Hostnames, IPs, and CIDR ranges are expanded into individual targets
2. **Address validation**: link-local, multicast and reserved addresses are refused; private (RFC 1918) and loopback addresses are allowed on purpose (see [Security](#security-considerations))
3. **DNS resolution** — Hostnames are resolved and the first resolved address is validated
4. **TLS handshake** — Connects to each target:port and performs a TLS handshake
5. **SNI probing** — Tries multiple Server Name Indication hostnames for better coverage (PTR record, target hostname, bare IP fallback)
6. **Certificate extraction** — Subject, Issuer, SANs, serial number, validity dates, and SHA-256 fingerprint
7. **Inventory matching** — Fingerprint compared against all UCM-managed certificates
8. **Status assignment** — Each result is tagged as managed, unmanaged, or error; connection-level failures (refused, timeout, DNS, network) are dropped
9. **Optional reverse DNS** — PTR records resolved for all discovered targets

---

## Quick Scan

Quick Scan lets you scan targets immediately without saving a profile.

### Basic Fields

| Field | Description | Default |
|-------|-------------|---------|
| **Targets** | Hostnames, IPs, or CIDR subnets (tag input, one per entry) | Required |
| **Ports** | Comma-separated port numbers | 443 |

**Port presets** are available for convenience:

| Preset | Ports |
|--------|-------|
| HTTPS | 443 |
| HTTPS + Alt | 443, 8443 |
| All Common | 443, 8443, 8080, 636, 993, 995, 465, 587 |

### Advanced Options

Expand the **Advanced** section to configure:

| Field | Description | Range | Default |
|-------|-------------|-------|---------|
| **Reverse DNS** | Enable PTR record resolution for targets | on/off | off |
| **Timeout** | Connection timeout per target (seconds) | 1–30 | 5 |
| **Concurrency** | Number of parallel connections | 1–50 | 20 |

### Target Formats

| Format | Example | Notes |
|--------|---------|-------|
| Hostname | `mail.example.com` | Resolved via DNS |
| IPv4 address | `10.0.1.50` | Direct connection |
| IPv6 address | `[2001:db8::1]` | Brackets required |
| Host:port | `myserver:8443` | Overrides port list for this target |
| IPv6:port | `[2001:db8::1]:8443` | Brackets with port |
| CIDR range | `192.168.1.0/24` | Expands to individual host IPs (up to 65,536 hosts; the profile **subnet** field is capped at /22) |

Ad-hoc scans accept up to **500 targets** per request.

---

## Scan Profiles

Scan Profiles save scan configurations for reuse and optional automated scheduling.

### Creating a Profile

1. Go to the **Profiles** tab
2. Click **Create Profile**
3. Fill in the profile form
4. Click **Save**

### Profile Fields

| Field | Description | Required | Default |
|-------|-------------|----------|---------|
| **Name** | Unique profile name | Yes | — |
| **Description** | Optional description | No | — |
| **Targets** | Hostnames, IPs, CIDR ranges (tag input) | Yes | — |
| **Ports** | Port numbers (tag input with presets) | No | 443 |
| **Schedule** | How often to scan automatically | No | Manual |
| **Reverse DNS** | Enable PTR resolution | No | off |
| **Timeout** | Connection timeout (seconds) | No | 5 |
| **Concurrency** | Parallel connections | No | 20 |
| **Notification Email** | Recipient of scan notifications; empty: the SMTP sender address | No | none |

Profile targets accept up to **1,000 entries**.

### Schedule Options

| Option | Interval |
|--------|----------|
| Manual | No automatic scanning |
| Every hour | 60 minutes |
| Every 6 hours | 360 minutes |
| Every 12 hours | 720 minutes |
| Every 24 hours | 1,440 minutes |
| Every 7 days | 10,080 minutes |

The scheduler checks for due scans every **60 seconds**. After each scheduled scan completes, the next run time is calculated as `now + interval`.

### Managing Profiles

From the Profiles tab, each profile row shows:

- **Name** and description
- **Targets** (first 3 shown, with `+N` overflow indicator)
- **Schedule** badge (Manual or interval like "24h")
- **Status** badge (Enabled/Disabled)
- **Actions**: Run scan, Edit, Delete

### Running a Profile Scan

Click the **play** button on any profile row to trigger an immediate scan using that profile's configuration, regardless of schedule.

### Email Notifications

Since 2.243, when a profile has notifications on (new, changed and expiring certificates, each on by default), UCM sends an HTML email summary after each scan to the profile's Notification Email, or to the SMTP sender address when it is empty. Before 2.243 no notification was sent and the address was not saved, so existing profiles start sending on upgrade: set the address or clear the switches to stop them. The summary lists:

- Total certificates found
- New certificates discovered (a certificate found through SNI on an IP target is counted as new at every scan)
- Changed certificates (fingerprint changed since last scan)
- Error count

A certificate expiring within 30 days, or expired, is reported once; it is reported again only when the target presents a different certificate.

---

## Understanding Results

### Certificate Statuses

| Status | Meaning | Icon Color |
|--------|---------|------------|
| **Managed** | Certificate fingerprint matches a UCM-managed certificate | Green |
| **Unmanaged** | Certificate not found in the UCM inventory | Yellow/Warning |
| **Error** | Scan could not retrieve a certificate from this target | Red |

### Discovered Certificate Details

Click any row in the Discovered tab to open the detail panel showing:

- **Subject** — Full distinguished name and extracted Common Name
- **Issuer** — Certificate issuer DN
- **Serial Number** — Certificate serial
- **Validity** — Not Before / Not After dates with expiry highlighting
- **Fingerprint** — SHA-256 fingerprint (uppercase hex)
- **SANs** — Subject Alternative Names (DNS names and IP addresses)
- **Target** — Scanned host:port
- **SNI Hostname** — Server Name Indication used during handshake
- **DNS Hostname** — Reverse DNS (PTR) result, if resolved
- **First Seen / Last Seen** — Timestamps of initial and most recent discovery
- **Last Changed** — When the fingerprint last changed (certificate rotation detection)

### Error Types and Troubleshooting

When a scan reaches a TLS endpoint that fails, the error message is stored with the result (there is no separate error type). The messages correspond to these cases; only `blocked`, `tls` and `sni_rejected` leave a row, the connection-level ones (`dns`, `refused`, `timeout`) none:

| Error Type | Meaning | Troubleshooting |
|------------|---------|-----------------|
| `blocked` | Target IP is in a blocked range | Target is a link-local, multicast or reserved address; use a routable or private address |
| `dns` | DNS resolution failed for hostname | Check that the hostname resolves correctly; verify DNS server configuration |
| `refused` | Connection refused on the target port | Service may not be running on that port; check firewall rules |
| `timeout` | Connection timed out | Host may be unreachable; try increasing the timeout value or check network connectivity |
| `tls` | TLS/SSL handshake error | Target may not support TLS, or may require a specific protocol version or cipher |
| `sni_rejected` | TLS handshake rejected (SNI mismatch) | Server requires a specific SNI hostname; try scanning with the correct hostname instead of IP |
| `no_cert` | TLS connected but no certificate returned | Unusual server configuration; the endpoint may not present a certificate |
| `network` | Network-level error (OSError) | Check network routing and connectivity to the target |

### Expiry Highlighting

- **Red** — Certificate is expired (past `notAfter`)
- **Yellow** — Certificate expires within 30 days

---

## Scan History

The **History** tab shows all past scan runs with:

| Column | Description |
|--------|-------------|
| **Profile** | Profile name (or "Ad-hoc" for Quick Scans) |
| **Status** | Completed, Running, or Failed |
| **Certs Found** | Number of certificates discovered |
| **Targets Scanned** | Total targets attempted |
| **Date** | Scan start time |
| **Duration** | Time taken (e.g., "12s" or "2m") |

Each run record also tracks:
- `triggered_by` — `manual` (UI or API) or `scheduled`
- `triggered_by_user` — Which user or system initiated the scan
- `new_certs` / `changed_certs` — Counts of new and rotated certificates (`new_certs` includes the SNI-found certificates at every scan)

---

## Export

Export discovered certificates in CSV or JSON format.

### How to Export

1. Go to the **Discovered** tab
2. Click the **Export** button in the toolbar
3. The file downloads as `discovered_certificates.csv`

The page exports every discovered certificate, whatever the filters. The API (`GET /api/v2/discovery/export`) also offers `format=json` and takes `profile_id` and `status` (`managed`, `unmanaged`, `error`).

### Exported Fields

| Field | Description |
|-------|-------------|
| target | Scanned host |
| port | Scanned port |
| sni_hostname | SNI used during handshake |
| dns_hostname | Reverse DNS result |
| subject | Certificate subject DN |
| issuer | Certificate issuer DN |
| serial_number | Certificate serial |
| not_before | Validity start date |
| not_after | Validity end date |
| fingerprint_sha256 | SHA-256 fingerprint |
| status | managed / unmanaged / error |
| first_seen | First discovery timestamp |
| last_seen | Most recent discovery timestamp |
| is_expired | Boolean |
| days_until_expiry | Days remaining (negative if expired) |
| san_dns_names | Subject Alternative Name DNS entries |
| san_ip_addresses | Subject Alternative Name IP entries |
| scan_error | Error message (if status is error) |

Export is limited to **10,000 records** per request.

---

## Real-Time Progress

When a scan is running, a **progress bar** appears showing `scanned / total` targets. Progress updates are delivered via WebSocket events:

| Event | Description |
|-------|-------------|
| `discovery.scan_started` | Scan initiated — progress bar appears |
| `discovery.scan_progress` | Incremental update with scanned/total/found counts |
| `discovery.scan_complete` | Scan finished — results automatically reload |

Progress is emitted approximately every **10 targets** or **3 seconds**, whichever comes first.

---

## SNI Probing

Server Name Indication (SNI) is critical for scanning servers that host multiple certificates behind a single IP (e.g., reverse proxies, CDNs, shared hosting).

UCM uses an intelligent SNI strategy:

1. **Hostname targets** — The hostname is sent as the SNI value, and the first resolved IP is checked against SSRF rules
2. **IP targets** — Connects without SNI first (per RFC 6066, IP addresses are never sent as SNI), then retries using the PTR (reverse DNS) hostname if available
3. **SAN re-probing** — After the initial scan, UCM examines discovered SAN DNS names and re-probes the same IP using those hostnames as SNI. This discovers additional certificates behind the same endpoint (limited to the first **20 SANs** per target, skipping wildcards)
4. **DNS rebinding protection** — PTR hostnames are forward-resolved to verify they point back to the original IP before being used as SNI

> **Scan bounds (since v2.213)**: a scan is capped at **65,536 host×port probes** (rejected with 400 "Invalid parameter value" beyond), probes run through a bounded window so large scheduled scans cannot exhaust memory, reverse-DNS lookups are lazy, a profile's next-run timestamp advances when a scan *starts*, and scans orphaned by a service restart are marked failed at startup.

---

## Bulk Operations

Several bulk operations are available from the toolbar:

| Action | Description |
|--------|-------------|
| **Bulk Resolve DNS** | Runs reverse DNS (PTR) resolution for all non-error discovered certificates and updates the `dns_hostname` field |
| **Retry All Errors** | Re-scans the error targets shown on the current page, without their SNI name |
| **Delete All** | Removes all discovered certificates (requires confirmation) |

---

## Security Considerations

### SSRF Protection

Discovery exists to scan internal networks, so private ranges (10/8, 172.16/12, 192.168/16) **and loopback** (127/8, `::1`) are deliberately allowed: whoever can run a scan can make the UCM host open TLS connections to any internal address and port it can reach, including services bound to localhost on the UCM host itself. Only these ranges are refused:

**Blocked IPv4 ranges:**
- `169.254.0.0/16`: link-local (includes cloud metadata endpoints)
- `224.0.0.0/4`: multicast
- `240.0.0.0/4`: reserved

**Blocked IPv6 ranges:**
- `fe80::/10`: link-local
- `ff00::/8`: multicast

Hostnames are resolved first and the first resulting address is checked against the same list; the connection resolves the name again. Running scans is reserved to administrators (`admin:system`, see below).

### DNS Rebinding Protection

When reverse DNS (PTR) records are used for SNI probing, UCM validates that the PTR hostname forward-resolves back to the original IP address. This prevents DNS rebinding attacks where a malicious PTR record could redirect the connection to an internal host.

### Input Validation

- **Targets** are validated with the regex pattern `^[a-zA-Z0-9._:\-\[\]/]+$` — only alphanumeric characters, dots, colons, brackets, slashes, and dashes are allowed
- **Ports** must be integers in the range **1–65535**
- **CIDR ranges** entered as targets expand up to 65,536 hosts; the profile **subnet** field is limited to **/22** (1,024 addresses)
- **Ad-hoc scans** accept up to **500 targets**
- **Profile targets** accept up to **1,000 entries**

### RBAC Permissions

| Permission | Required For |
|------------|-------------|
| `read:certificates` | View discovered certificates, profiles, history, and stats |
| `admin:system` | Create/update/delete profiles, trigger scans, bulk operations (admin only: Operators and Viewers see the page but cannot scan) |
| `delete:certificates` | Delete discovered certificate records |

### Audit Logging

Scans started by hand, profile changes and exports are recorded in the [Audit Logs](Audit-Logs); scheduled scans are not.

---

## API Reference

### Discovered Certificates

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v2/discovery` | List discovered certificates |
| `GET` | `/api/v2/discovery/stats` | Get summary statistics |
| `DELETE` | `/api/v2/discovery/<id>` | Delete a single discovered certificate |
| `DELETE` | `/api/v2/discovery` | Delete all discovered certificates |

**Query parameters for `GET /discovery`:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | int | 50 | Results per page (1–200) |
| `offset` | int | 0 | Pagination offset |
| `profile_id` | int | — | Filter by scan profile |
| `status` | string | — | Filter by status (managed, unmanaged, error) |

**Query parameters for `GET /discovery/stats`:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `profile_id` | int | — | Scope statistics to a specific profile |

### Scanning

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v2/discovery/scan` | Start an ad-hoc scan (Quick Scan) |
| `POST` | `/api/v2/discovery/profiles/<id>/scan` | Start a scan using a saved profile |

**Request body for `POST /discovery/scan`:**

```json
{
  "targets": ["10.0.1.0/24", "mail.example.com"],
  "ports": [443, 8443],
  "timeout": 5,
  "max_workers": 20,
  "resolve_dns": false
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `targets` | list | Yes | — | Hostnames, IPs, or CIDR ranges |
| `subnet` | string | Alt | — | CIDR notation (alternative to targets) |
| `ports` | list | No | [443] | Port numbers to scan |
| `timeout` | int | No | 5 | Connection timeout in seconds (1–30) |
| `max_workers` | int | No | 20 | Parallel connections (1–50) |
| `resolve_dns` | bool | No | false | Enable reverse DNS resolution |

### Scan Profiles

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v2/discovery/profiles` | List all scan profiles |
| `POST` | `/api/v2/discovery/profiles` | Create a new scan profile |
| `GET` | `/api/v2/discovery/profiles/<id>` | Get a single profile |
| `PUT` | `/api/v2/discovery/profiles/<id>` | Update a profile |
| `DELETE` | `/api/v2/discovery/profiles/<id>` | Delete a profile |

**Request body for `POST /discovery/profiles`:**

```json
{
  "name": "Production Servers",
  "description": "Weekly scan of production infrastructure",
  "targets": ["10.0.1.0/24", "web.example.com", "mail.example.com"],
  "ports": [443, 8443],
  "schedule_enabled": true,
  "schedule_interval_minutes": 1440,
  "timeout": 5,
  "max_workers": 20,
  "resolve_dns": true,
  "notify_on_new": true,
  "notify_on_change": true,
  "notify_on_expiry": true
}
```

### Scan History

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v2/discovery/runs` | List scan run history |
| `GET` | `/api/v2/discovery/runs/<id>` | Get details of a single run |

**Query parameters for `GET /discovery/runs`:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | int | 50 | Results per page (1–200) |
| `offset` | int | 0 | Pagination offset |
| `profile_id` | int | — | Filter by scan profile |

### Export and Bulk Operations

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v2/discovery/export` | Export discovered certificates |
| `POST` | `/api/v2/discovery/bulk-resolve-dns` | Bulk reverse DNS resolution |

**Query parameters for `GET /discovery/export`:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `format` | string | csv | Export format: `csv` or `json` |
| `profile_id` | int | — | Filter by scan profile |
| `status` | string | — | Filter by status |

---

## Tips and Best Practices

**Start small, then expand** — Begin with a Quick Scan of a few known hosts to verify connectivity and results before scanning large CIDR ranges.

**Use scan profiles for recurring scans** — Save your target lists and scan settings in profiles rather than re-entering them each time. Enable scheduling for continuous monitoring.

**Choose appropriate concurrency** — The default of 20 parallel workers works well for most networks. Reduce it if you observe connection drops or rate limiting from target hosts. Increase (up to 50) for fast local networks.

**Set reasonable timeouts** — The default 5-second timeout handles most scenarios. Increase to 10–15 seconds for targets across slow or high-latency links. Decrease to 2–3 seconds for fast local networks to speed up scans.

**Use CIDR notation for subnets** — Instead of entering individual IPs, use CIDR notation like `10.0.1.0/24` to scan an entire subnet. A target CIDR expands up to 65,536 hosts per scan.

**Monitor the Expiring Soon count** — Set up a scheduled profile for your critical infrastructure and check the Expiring Soon stat regularly to catch certificates before they expire.

**Review unmanaged certificates** — Unmanaged certificates may indicate shadow IT, forgotten services, or certificates issued outside of UCM. Investigate and either import them into UCM or document why they exist.

**Check scan errors** — Don't ignore the Errors count. Connection refused often means a service has moved or stopped. DNS failures may indicate stale DNS records. Use the Retry All Errors action after fixing underlying issues.

**Export for compliance** — Use the CSV export to generate periodic certificate inventory reports for compliance or audit purposes. The page exports every discovered certificate; to export only unmanaged ones, call `GET /api/v2/discovery/export?status=unmanaged`.

**Enable reverse DNS** — Turn on the Reverse DNS option to automatically resolve PTR records for discovered targets. This makes it easier to identify which services are running on each IP address.

---

## See Also

- [Dashboard](Dashboard) — Overview of the UCM dashboard with certificate stats
- [Certificate Operations](Certificate-Operations) — Managing certificates in UCM
- [Security](Security) — UCM security architecture and network protection
- [Audit Logs](Audit-Logs) — Viewing security and operational audit events
- [API Reference](API-Reference) — Complete API documentation
- [Troubleshooting](Troubleshooting) — Common issues and solutions
