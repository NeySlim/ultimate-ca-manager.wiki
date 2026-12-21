# Certificate Discovery
Certificate Discovery scans your network to find TLS certificates on hosts, endpoints, and services. It connects to targets on specified ports, opens STARTTLS first where the service needs it, performs TLS handshakes, extracts certificate data, and compares findings against the UCM managed certificate inventory, giving you full visibility into managed and unmanaged certificates across your infrastructure.

![Discovery](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/discovery-profiles.png)

---

## Overview

Open **Modules** > **Governance** > **Discovery**. It has three views, reached by the buttons of the page header:

| View | Purpose |
|------|---------|
| **Analyses** (default, `/discovery`) | Saved scan configurations (scan profiles), with their range, last result and optional schedule |
| **Found certificates** (`?tab=discovered`) | Every certificate found, with its state, expiry and details |
| **Run history** (`?tab=history`) | Every run of an analysis or a quick scan, newest first, with statistics |

**Quick scan…** in the header (for `admin:system` holders) runs an immediate ad-hoc scan without creating an analysis, and **New analysis…** creates one. Each view is a list that sorts from its headers, is searched and filtered, and opens a row in the inspector.

### Found certificates

![Found certificates](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/discovery.png)

The tabs count and filter the found certificates by state:

| Tab | Description |
|------|-------------|
| **All** | All discovered certificates |
| **In UCM** | Certificates that match a UCM-managed certificate (by SHA-256 fingerprint) |
| **Unknown to UCM** | Certificates not found in the UCM inventory |
| **Expiring within 30 days** | Certificates ending within 30 days, counted and filtered by the server |
| **Expired** | Certificates past their end date, counted and filtered by the server |
| **In error** (shown when not zero) | Targets that answered but whose STARTTLS, TLS handshake or certificate failed (a refused connection, a timeout, a DNS or network failure is not recorded) |

The toolbar holds the search, a profile filter (**All Profiles** or one analysis), **Export**, and for administrators **Resolve all names** (**Resolve this profile's names** when the list is filtered on one analysis), **Retry all errors** (when there are errors) and **Delete All…**. The list shows the name, host, issuer (the error message for a row in error), expiry and state; a row in error has a **Retry** button, and a row can be deleted with `delete:certificates`. The stats API (`GET /api/v2/discovery/stats`) also counts `expired` and `expiring_soon` (within 30 days).

---

## Quick Start

### Run Your First Scan

1. Open **Modules** > **Governance** > **Discovery**
2. Click **Quick scan…** in the page header
3. Enter one or more targets under **Range**, one per line:
   - Hostnames: `mail.example.com`
   - IP addresses: `10.0.1.50`
   - IPv4 ranges: `192.168.1.0/24`
   - Host with port: `myserver.local:8443`
4. Optionally adjust ports (default: **443**)
5. Click **Start Scan**
6. Watch the progress note ("Scan in progress: N of M targets, K certificates found")
7. Review results in **Found certificates**

### What Happens During a Scan

1. **Target parsing**: Hostnames, IPs, and CIDR ranges are expanded into individual targets
2. **Address validation**: link-local, multicast and reserved addresses are refused; private (RFC 1918) and loopback addresses are allowed on purpose (see [Security](#security-considerations))
3. **DNS resolution**: Hostnames are resolved and the first resolved address is validated
4. **TLS handshake**: Connects to each target:port, runs STARTTLS first when the protocol asks for it (see [STARTTLS](#starttls)), and performs a TLS handshake
5. **SNI probing**: Tries multiple Server Name Indication hostnames for better coverage (PTR record, target hostname, bare IP fallback)
6. **Certificate extraction**: Subject, Issuer, SANs, serial number, validity dates, and SHA-256 fingerprint
7. **Inventory matching**: Fingerprint compared against all UCM-managed certificates
8. **Status assignment**: Each result is tagged as managed, unmanaged, or error; connection-level failures (refused, timeout, DNS, network) are dropped
9. **Optional reverse DNS**: PTR records resolved for all discovered targets

---

## Quick Scan

**Quick scan…** scans targets immediately without saving an analysis (`admin:system`).

### Fields

| Field | Description | Default |
|-------|-------------|---------|
| **Range** | Host names, addresses or IPv4 ranges, one per line (commas and spaces also separate them); a port can follow, as in `mail.example.com:465` | Required |
| **Common ports** | A preset that fills **Ports**, or **Ports typed** | |
| **Ports** | Comma-separated TCP ports | 443 |
| **Protocol** | Direct TLS or STARTTLS for every port, see [STARTTLS](#starttls) | Automatic (by port) |
| **Timeout** | Seconds per connection | 5 (1-30) |
| **Concurrency** | Connections at once | 20 (1-50) |
| **Resolve reverse DNS (PTR records)** | PTR resolution for the targets | off |

**Port presets**:

| Preset | Ports |
|--------|-------|
| HTTPS (443) | 443 |
| HTTPS and 8443 | 443, 8443 |
| Every common TLS port | 443, 8443, 8080, 636, 993, 995, 465, 587 |

The form refuses before sending, naming the target: a DNS wildcard (`*.example.com` names no host: list the hosts), an IPv6 range (IPv6 ranges are not scanned: list the addresses), an IPv4 range of more than 65,536 hosts, and anything that is not a host name, an address or a range. An invalid port (outside 1-65535) is refused too.

### Target Formats

| Format | Example | Notes |
|--------|---------|-------|
| Hostname | `mail.example.com` | Resolved via DNS |
| IPv4 address | `10.0.1.50` | Direct connection |
| IPv6 address | `[2001:db8::1]` | Brackets required |
| Host:port | `myserver:8443` | Overrides port list for this target |
| IPv6:port | `[2001:db8::1]:8443` | Brackets with port |
| IPv4 range | `192.168.1.0/24` | Expands to individual host IPs (up to 65,536 hosts; the API's profile **subnet** field is capped at /22) |

Ad-hoc scans accept up to **500 targets** per request.

---

## Analyses (scan profiles)

An analysis saves a scan configuration (a scan profile in the API) for reuse and optional automated scheduling.

![Analysis](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/discovery-profile.png)

### Creating an Analysis

1. Open the **Analyses** view
2. Click **New analysis…**
3. Fill in the form
4. Click **Create**

### Analysis Fields

| Field | Description | Required | Default |
|-------|-------------|----------|---------|
| **Name** | Unique name (100 characters at most) | Yes | |
| **Description** | Optional description | No | |
| **Range** | Host names, addresses, IPv4 ranges, one per line | Yes | |
| **Common ports** / **Ports** | Port presets or typed ports | No | 443 |
| **Protocol** | Direct TLS or STARTTLS for every port of the analysis, see [STARTTLS](#starttls) | No | Automatic (by port) |
| **Schedule** | How often to scan automatically | No | Manual only |
| **Notification Email** | Shown when a schedule is set. Recipient of scan notifications; empty: the SMTP settings' sender address | No | none |
| **Notification events** | Shown when a schedule is set: new certificates, a certificate that changes on an endpoint, expiring certificates | No | all three on |
| **Timeout** | Seconds per connection (1-30) | No | 5 |
| **Concurrency** | Connections at once (1-50) | No | 20 |
| **Resolve reverse DNS (PTR records)** | PTR resolution | No | off |

Analysis targets accept up to **1,000 entries**.

### Schedule Options

| Option | Interval |
|--------|----------|
| Manual only | No automatic scanning |
| Every hour | 60 minutes |
| Every 6 hours | 360 minutes |
| Every 12 hours | 720 minutes |
| Every day | 1,440 minutes |
| Every week | 10,080 minutes |

The scheduler checks for due scans every **60 seconds**. After each scheduled scan completes, the next run time is calculated as `now + interval`. In [High Availability](High-Availability) mode, scheduled scans run on the elected node, and their schedules are claimed and compared on the PostgreSQL server's clock, so a scan is not run twice when node clocks drift apart.

### Managing Analyses

The **Analyses** list shows each analysis's name, range, found certificates (with the new ones of its last run), last analysis and state (**Running**, **Completed**, **Failed**, **Scheduled** or **Never run**); the tabs filter by state. Opening one shows, in its **Overview**, the range, found certificates, last and next analysis, state, ports, protocol, schedule and notification email, and its **Runs** tab lists its runs. The inspector offers:

- **Analyse now**: runs the analysis immediately, regardless of schedule
- **Edit…**: the same form as creation
- **Delete…**: deletes the analysis and its schedule; the certificates it found stay in Found certificates

### Email Notifications

Since 2.243, when an analysis has notifications on (new, changed and expiring certificates, each on by default), UCM sends an HTML email summary after each scan to its Notification Email, or to the SMTP sender address when it is empty. Before 2.243 no notification was sent and the address was not saved, so existing profiles start sending on upgrade: set the address or clear the switches to stop them. The summary lists:

- Total certificates found
- New certificates discovered (a certificate found through SNI on an IP target is counted as new at every scan)
- Changed certificates (fingerprint changed since last scan)
- Error count

A certificate expiring within 30 days, or expired, is reported once; it is reported again only when the target presents a different certificate.

---

## Understanding Results

### Certificate States

| State | Meaning | Colour |
|--------|---------|------------|
| **In UCM** (`managed`) | Certificate fingerprint matches a UCM-managed certificate | Green |
| **Unknown to UCM** (`unmanaged`) | Certificate not found in the UCM inventory | Amber |
| **In error** (`error`) | Scan could not retrieve a certificate from this target | Red |

### Discovered Certificate Details

![Found certificate](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/discovery-detail.png)

Click any row of Found certificates to open it in the inspector:

- **Properties**: host (`target:port`), protocol (**Direct TLS**, or for example **SMTP (STARTTLS)**, since 3.8), SNI, DNS hostname (reverse DNS, if resolved), state, a link to the certificate when it is **In the inventory**, serial number, expiry (with the days left, or Expired), key algorithm, signature algorithm, first seen, last seen and last changed (when the fingerprint last changed: certificate rotation detection)
- **Subject** and **Issuer**: the distinguished names, attribute by attribute
- **Extensions**: Subject Alternative Names (DNS names and IP addresses)
- **Retry** (a row in error) and **Delete…**

### Error Types and Troubleshooting

When a scan reaches a TLS endpoint that fails, the error message is stored with the result (there is no separate error type) and shown in the Issuer column of the row. The messages correspond to these cases; only `blocked`, `tls`, `sni_rejected`, `no_cert` and `starttls` leave a row, the connection-level ones (`dns`, `refused`, `timeout`, `network`) none:

| Error Type | Meaning | Troubleshooting |
|------------|---------|-----------------|
| `blocked` | Target IP is in a blocked range | Target is a link-local, multicast or reserved address; use a routable or private address |
| `dns` | DNS resolution failed for hostname | Check that the hostname resolves correctly; verify DNS server configuration |
| `refused` | Connection refused on the target port | Service may not be running on that port; check firewall rules |
| `timeout` | Connection timed out | Host may be unreachable; try increasing the timeout value or check network connectivity |
| `tls` | TLS/SSL handshake error | Target may not support TLS, may require a specific protocol version or cipher, or may expect STARTTLS first (see [STARTTLS](#starttls)) |
| `starttls` | STARTTLS not offered, refused, or answered out of protocol (since 3.8) | Check that the service offers STARTTLS on that port, or choose **Direct TLS** if it speaks TLS at once |
| `sni_rejected` | TLS handshake rejected (SNI mismatch) | Server requires a specific SNI hostname; try scanning with the correct hostname instead of IP |
| `no_cert` | TLS connected but no certificate returned | Unusual server configuration; the endpoint may not present a certificate |
| `network` | Network-level error (OSError) | Check network routing and connectivity to the target |

Discovery dates are stored in UTC whatever offset the probe reports, and the expired and expiring counts compare in UTC (since 3.0). On PostgreSQL with a server time zone other than UTC, dates stored before 3.0 are in local time: run a scan of the analyses after upgrading to rewrite them.

---

## Run History

![Run history](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/discovery-scan.png)

The **Run history** view lists every run, newest first, with:

| Column | Description |
|--------|-------------|
| **Name** | Analysis name (or the quick scan) |
| **Started** | Scan start time |
| **Found** | Number of certificates discovered |
| **Targets** | Targets scanned |
| **Duration** | Time taken (e.g., "43 s" or "2 min 3 s") |
| **State** | Completed, Running or Failed |

The tabs filter by state, and the search and the profile filter narrow the list. A run opens with its analysis, certificates found, new and changed counts, targets scanned out of the total, start, end, duration, who started it and its state. Each run record also tracks:
- `triggered_by`: `manual` (UI or API) or `scheduled`, shown as **Started by** (Manual or Schedule)
- `triggered_by_user`: Which user or system initiated the scan
- `new_certs` / `changed_certs`: Counts of new and rotated certificates (`new_certs` includes the SNI-found certificates at every scan)

---

## Export

Export discovered certificates in CSV or JSON format.

### How to Export

1. Open **Found certificates**
2. Narrow the list as needed (search, state tab, profile)
3. Click **Export** in the toolbar: the file downloads as `discovered_certificates.csv`

Since 3.0 the file holds what the list filters to: the search, the state and the analysis. The API (`GET /api/v2/discovery/export`) also offers `format=json` and takes `profile_id`, `search` and `status` (`managed`, `unmanaged`, `error`, may be repeated). A CSV cell that starts with `=`, `+`, `-`, `@`, a tab or a carriage return is written with a leading `'`, so that a spreadsheet does not run it as a formula.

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
| protocol | `tls` (direct TLS), `smtp`, `imap`, `pop3`, `ldap` or `ftp` (since 3.8, last column of the CSV) |

Export is limited to **10,000 records** per request.

---

## Real-Time Progress

When a scan is running, a note under the page header shows "Scan in progress: N of M targets, K certificates found", and the scan buttons wait until it ends. Progress updates are delivered via WebSocket events, to the browsers connected to any node:

| Event | Description |
|-------|-------------|
| `discovery.scan_started` | Scan initiated: the progress note appears |
| `discovery.scan_progress` | Incremental update with scanned/total/found counts |
| `discovery.scan_complete` | Scan ended: the progress note goes and the results reload |

Progress is emitted approximately every **10 targets** or **3 seconds**, whichever comes first.

Since 3.8 ([#496](https://github.com/NeySlim/ultimate-ca-manager/issues/496)), `discovery.scan_complete` is also sent when a scan fails or is lost to a restart. Its data holds `scan_run_id` and `summary`, whose `status` is `completed` (with `total_targets`, `certs_found`, `new_certs`, `changed_certs`, `expiring_certs` and `errors`) or `failed`.

---

## SNI Probing

Server Name Indication (SNI) is critical for scanning servers that host multiple certificates behind a single IP (e.g., reverse proxies, CDNs, shared hosting).

UCM uses an intelligent SNI strategy:

1. **Hostname targets**: The hostname is sent as the SNI value, and the first resolved IP is checked against SSRF rules
2. **IP targets**: Connects without SNI first (per RFC 6066, IP addresses are never sent as SNI), then retries using the PTR (reverse DNS) hostname if available
3. **SAN re-probing**: After the initial scan, UCM examines discovered SAN DNS names and re-probes the same IP using those hostnames as SNI. This discovers additional certificates behind the same endpoint (limited to the first **20 SANs** per target, skipping wildcards)
4. **DNS rebinding protection**: PTR hostnames are forward-resolved to verify they point back to the original IP before being used as SNI

> **Scan bounds (since v2.213)**: a scan is capped at **65,536 host×port probes** (rejected with 400 "Invalid parameter value" beyond), probes run through a bounded window so large scheduled scans cannot exhaust memory, reverse-DNS lookups are lazy, a profile's next-run timestamp advances when a scan *starts*, and scans orphaned by a service restart are marked failed at startup (and, since 3.8, announced by `discovery.scan_complete`).

---

## STARTTLS

Since 3.8 ([#496](https://github.com/NeySlim/ultimate-ca-manager/issues/496)), discovery reads the certificates of services that start in cleartext and switch to TLS on request: SMTP, IMAP, POP3, LDAP and FTP. The **Protocol** of a quick scan or an analysis applies to every port it scans:

| Protocol | Behaviour |
|----------|-----------|
| **Automatic (by port)** (default) | STARTTLS on ports 25 and 587 (SMTP), 143 (IMAP), 110 (POP3), 389 (LDAP) and 21 (FTP); direct TLS on any other port |
| **Direct TLS** | TLS handshake at once on every port |
| **SMTP (STARTTLS)**, **IMAP (STARTTLS)**, **POP3 (STARTTLS)**, **LDAP (STARTTLS)**, **FTP (STARTTLS)** | That protocol's STARTTLS on every port, for a service on another port |

An analysis saved before 3.8 reads as **Automatic (by port)**: from its next scan, its ports 25, 587, 143, 110, 389 and 21 are probed with STARTTLS. The **Every common TLS port** preset includes 587, probed as SMTP.

Before the handshake UCM sends only the protocol's greeting or capability query and its STARTTLS command (`EHLO` then `STARTTLS` for SMTP, `CAPABILITY` then `STARTTLS` for IMAP, `CAPA` then `STLS` for POP3, `AUTH TLS` for FTP, the StartTLS extended operation for LDAP), never credentials. The **Timeout** bounds the cleartext exchange, then the handshake.

- A server that does not offer STARTTLS, refuses it or answers out of protocol leaves a row **In error** with the reason, for example `the server does not offer STARTTLS on SMTP` or `the server refused STARTTLS on IMAP (NO)`.
- A direct TLS probe answered in cleartext shows the hint "This port may expect STARTTLS before TLS: choose its protocol in the analysis settings."
- A found certificate shows the protocol it was read with as **Protocol** in its inspector (not in the list); the SNI re-probes of a target use that protocol.
- **Retry** keeps the protocol of the row, and **Retry all errors** runs one scan per protocol, each started when the previous one ends.

---

## Bulk Operations

Several bulk operations are available from the toolbar of Found certificates (`admin:system`):

| Action | Description |
|--------|-------------|
| **Resolve all names** (or **Resolve this profile's names** when the list is filtered on one analysis) | Resolves the reverse DNS (PTR) names in the background, eight lookups at a time with two seconds each by default, and shows the progress (done of total) in a notice above the list |
| **Retry all errors** | Re-scans the error targets shown on the current page, without their SNI name, with a 10-second timeout, keeping each row's protocol (one scan per protocol, one after the other) |
| **Delete All…** | Removes all discovered certificates (requires confirmation) |

---

## Security Considerations

### SSRF Protection

Discovery exists to scan internal networks, so private ranges (10/8, 172.16/12, 192.168/16) **and loopback** (127/8, `::1`) are deliberately allowed: whoever can run a scan can make the UCM host open TLS connections to any internal address and port it can reach, including services bound to localhost on the UCM host itself. With a STARTTLS protocol it first sends that protocol's fixed capability and STARTTLS commands in cleartext, never credentials. Only these ranges are refused:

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

- **Targets** are validated with the regex pattern `^[a-zA-Z0-9._:\-\[\]/]+$`: only alphanumeric characters, dots, colons, brackets, slashes, and dashes are allowed
- **Ports** must be integers in the range **1–65535**
- **IPv4 ranges** entered as targets expand up to 65,536 hosts; the profile **subnet** field of the API is limited to **/22** (1,024 addresses). IPv6 ranges and DNS wildcards are refused by the form
- **Ad-hoc scans** accept up to **500 targets**
- **Profile targets** accept up to **1,000 entries**

### RBAC Permissions

| Permission | Required For |
|------------|-------------|
| `read:certificates` | View discovered certificates, profiles, history, and stats |
| `admin:system` | Create/update/delete analyses, trigger scans, resolve names, Retry all errors, Delete All (admin only: Operators and Viewers see the page but cannot scan) |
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
| `GET` | `/api/v2/discovery/<id>` | Get one discovered certificate |
| `DELETE` | `/api/v2/discovery/<id>` | Delete a single discovered certificate (`delete:certificates`) |
| `DELETE` | `/api/v2/discovery` | Delete all discovered certificates, or those of one profile with `?profile_id=` (`admin:system`) |

Since 3.8 each discovered certificate carries `protocol`, the protocol it was read with: `tls` for direct TLS (every certificate found before 3.8), or `smtp`, `imap`, `pop3`, `ldap`, `ftp`.

**Query parameters for `GET /discovery`:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page`, `per_page` | int | 1, 50 | Page and page size (1-200); used when either is given |
| `limit` | int | 50 | Results per page (1-200) |
| `offset` | int | 0 | Pagination offset |
| `profile_id` | int | | Filter by scan profile |
| `status` | string | | Filter by status (managed, unmanaged, error); may be repeated |
| `expiry` | string | | `expiring` (within 30 days) or `expired`; `400` for another value |
| `search` | string | | Text search |
| `sort_by`, `sort_order` | string | `last_seen`, `desc` | Sort key: `last_seen`, `first_seen`, `not_after`, `target`, `issuer`, `subject` or `status` (error first, then unmanaged); an unknown key answers `400` with the keys allowed |

**Query parameters for `GET /discovery/stats`:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `profile_id` | int | | Scope statistics to a specific profile |

### Scanning

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v2/discovery/scan` | Start an ad-hoc scan (quick scan) |
| `POST` | `/api/v2/discovery/profiles/<id>/scan` | Start a scan using a saved profile |

**Request body for `POST /discovery/scan`:**

```json
{
  "targets": ["10.0.1.0/24", "mail.example.com"],
  "ports": [443, 8443],
  "timeout": 5,
  "max_workers": 20,
  "resolve_dns": false,
  "protocol": "auto"
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `targets` | list | Yes | | Hostnames, IPs, or CIDR ranges |
| `subnet` | string | Alt | | CIDR notation (alternative to targets) |
| `ports` | list | No | [443] | Port numbers to scan |
| `timeout` | int | No | 5 | Connection timeout in seconds (1–30) |
| `max_workers` | int | No | 20 | Parallel connections (1–50) |
| `resolve_dns` | bool | No | false | Enable reverse DNS resolution |
| `protocol` | string | No | auto | `auto`, `tls`, `smtp`, `imap`, `pop3`, `ldap` or `ftp` (since 3.8, see [STARTTLS](#starttls)); another value answers `400` |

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
  "protocol": "auto",
  "notify_on_new": true,
  "notify_on_change": true,
  "notify_on_expiry": true
}
```

`protocol` takes the values of the ad-hoc scan (`auto` when absent; a profile reads it back as `auto` when none was chosen), and a profile scan, manual or scheduled, uses it.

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
| `profile_id` | int | | Filter by scan profile |

### Export and Bulk Operations

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v2/discovery/export` | Export discovered certificates |
| `POST` | `/api/v2/discovery/bulk-resolve-dns` | Bulk reverse DNS resolution in the background: `202`, or `409` while one runs |
| `GET` | `/api/v2/discovery/bulk-resolve-dns` | State of the background resolution |

**Query parameters for `GET /discovery/export`:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `format` | string | csv | Export format: `csv` or `json` |
| `profile_id` | int | | Filter by scan profile |
| `status` | string | | Filter by status; may be repeated |
| `search` | string | | Text search, as in the list (since 3.0) |
| `expiry` | string | | `expiring` or `expired`, as in the list; `400` for another value |

---

## Tips and Best Practices

**Start small, then expand**: Begin with a quick scan of a few known hosts to verify connectivity and results before scanning large CIDR ranges.

**Use analyses for recurring scans**: Save your target lists and scan settings in analyses rather than re-entering them each time. Set a schedule for continuous monitoring.

**Choose appropriate concurrency**: The default of 20 parallel workers works well for most networks. Reduce it if you observe connection drops or rate limiting from target hosts. Increase (up to 50) for fast local networks.

**Set reasonable timeouts**: The default 5-second timeout handles most scenarios. Increase to 10–15 seconds for targets across slow or high-latency links. Decrease to 2–3 seconds for fast local networks to speed up scans.

**Use CIDR notation for subnets**: Instead of entering individual IPs, use CIDR notation like `10.0.1.0/24` to scan an entire IPv4 subnet. A target range expands up to 65,536 hosts per scan.

**Watch the expiry dates**: Set up a scheduled analysis for your critical infrastructure, turn on its expiring certificates notification, and sort Found certificates by **Expires** to catch certificates before they expire.

**Review certificates unknown to UCM**: They may indicate shadow IT, forgotten services, or certificates issued outside of UCM. Investigate and document why they exist, or issue or import a replacement certificate through the usual UCM routes. Discovery itself has no action that imports a found certificate.

**Check scan errors**: Don't ignore the **In error** tab. A TLS or SNI failure often means a service has changed or needs its host name. Use **Retry all errors** after fixing underlying issues.

**Export for compliance**: Use the CSV export to generate periodic certificate inventory reports for compliance or audit purposes. The file follows the list: to export only the certificates unknown to UCM, open the **Unknown to UCM** tab, then **Export** (API: `GET /api/v2/discovery/export?status=unmanaged`).

**Enable reverse DNS**: Turn on **Resolve reverse DNS (PTR records)** to automatically resolve PTR records for discovered targets. This makes it easier to identify which services are running on each IP address.

---

## See Also

- [Dashboard](Dashboard): the Overview home page with certificate stats
- [Certificate Operations](Certificate-Operations): Managing certificates in UCM
- [Security](Security): UCM security architecture and network protection
- [Audit Logs](Audit-Logs): Viewing security and operational audit events
- [API Reference](API-Reference): Complete API documentation
- [Troubleshooting](Troubleshooting): Common issues and solutions
