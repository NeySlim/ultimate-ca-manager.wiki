# Monitoring

Ultimate Certificate Manager can be monitored through its dashboard, health endpoints, an opt-in Prometheus endpoint, logs and real-time WebSocket events.

## Dashboard Monitoring

### Real-Time Status

The main dashboard displays:
- **Statistics**: total certificates (expired and revoked included), CAs, pending CSRs, ACME accounts
- **Status Distribution**: valid, expiring (30 days), expired and revoked certificates
- **Next Expiry**: the six valid certificates that expire soonest
- **Recent CAs**: the latest CAs, Root or Sub
- **Recent Activity**: the whole audit trail with `read:audit`; without it, your own events only (v2.252)
- **System Health**: WebSocket, database, API and service badges (ACME, SCEP, EST, OCSP, CRL, TSA, auto-renewal, SMTP, webhooks)

### Expiration Alerts

Visual indicators:
- 🔴 **Critical** (< 7 days): Red highlighting
- 🟡 **Warning** (< 30 days): Yellow highlighting
- 🟢 **Healthy** (> 30 days): Green status

## System Monitoring

### Service Health Checks

**Built-in Health Endpoints:**
```bash
# General health check
curl https://ca.example.com:8443/health

# Readiness probe (dependencies ready)
curl https://ca.example.com:8443/health/ready

# Liveness probe (process alive)
curl https://ca.example.com:8443/health/live

# Also available at API prefix:
# /api/v2/health, /api/v2/health/ready, /api/v2/health/live
```

Responses (no authentication required):

| Endpoint | Body | HTTP status |
|----------|------|-------------|
| `/health` | `{"status": "ok", "service": "ucm", "version": "2.254.1", "started_at": ..., "websocket": true, "fips_active": false}`, plus `"safe_mode": true` when the master key is missing | always `200` while the process answers |
| `/health/ready` | `{"status": "ready" or "not_ready", "checks": {"database": {...}, "filesystem": {...}}}` (and `redis` when configured) | `200` when ready, `503` otherwise |
| `/health/live` | `{"status": "alive", "service": "ucm"}` | `200` |

Use `/health/ready` for monitoring: `/health` does not test the database.

### WebSocket Real-Time Events

UCM pushes real-time events via WebSocket for live dashboard updates:
- Certificate issued/revoked/expired events
- CA status changes
- System health updates

The dashboard system status widget consumes these events to update without page refresh.

### Log Monitoring

**Application Logs:**
```bash
# Systemd service
sudo journalctl -u ucm -f

# Direct logs
tail -f /var/log/ucm/ucm.log
```

The application log is written to `/var/log/ucm/ucm.log` on DEB and RPM installs, or to `DATA_DIR/ucm.log` when that file cannot be opened. The Docker image writes it to `/opt/ucm/data/ucm.log` (the data volume) as well as to standard output. It rotates by size: `UCM_LOG_MAX_BYTES` (default 10 MB) and `UCM_LOG_BACKUPS` (default 5 generations). Since v2.230 the DEB and RPM packages also install `/etc/logrotate.d/ucm`, which rotates the gunicorn `access.log` and `error.log` daily over 14 generations.

### System Logs viewer (v2.232+)

Administrators can read the server logs from the interface under **System Logs** (admin section of the sidebar), without SSH:

- **Source:** application log, gunicorn access and error streams, and the systemd journal where it exists
- **Filters:** subsystem, minimum level (INFO by default), time window, a search text and an exclusion text (plain substrings, case-insensitive)
- Filtering runs on the server, secrets are redacted before anything is returned, and a traceback stays one entry

Reading the log is restricted to administrators and deliberately not audited (the audit trail is written to that same log and the page polls). **REST endpoint:** `GET /api/v2/system/logs` (requires `admin:system`; `source`, `level`, `q`, `exclude`, `component`, `since`, `until`, `lines` up to 5000).

**Log Levels:**
- `INFO`: Normal operations
- `WARNING`: Non-critical issues
- `ERROR`: Operation failures
- `CRITICAL`: System failures

### Diagnostic Log Bundle (v2.179+)

Instead of gathering logs by hand over SSH, admins can download a ready-made
support bundle from the UI: **Settings → About → Diagnostic → Download**.

**Contents of the ZIP:**

| File | Source | Cap |
|------|--------|-----|
| `ucm.log` | Main application log | last 2 MB |
| `error.log` | Gunicorn / Python traceback log | last 2 MB |
| `access.log` | HTTP access log (if present) | last 1 MB |
| `journal.log` | `journalctl -u ucm` (last 2000 lines, systemd only) | best-effort |
| `system.txt` | Version, DB backend, migration number, services status | — |

**Sanitisation.** The bundle is meant to be shared with support or attached to
a GitHub issue, so sensitive material is redacted before packaging:

- `Authorization: Bearer ...` / bare `Bearer ...` tokens
- `password=...`, `secret=...`, `pass=...`, `passwd=...` assignments, and the
  prefixed names UCM's settings and providers use (`client_secret`,
  `challenge_password`...), in query-string, JSON and quoted forms (v2.232)
- `token=...`, `api_key=...`, `access_token=...`, `refresh_token=...`
- Cookies and the password in a URL (`scheme://user:password@host`)
- JWT-like strings (three base64 segments)
- Whole PEM private-key blocks (`-----BEGIN ... PRIVATE KEY-----`)

The bundle stays well under 5 MB. Each log file is truncated to its last bytes,
so the most recent activity (where issues usually live) is always present.

**Notes**
- Only the `admin:system` role can download the bundle.
- On Docker the bundle holds the application log from the data volume and
  `system.txt`; the gunicorn streams go to standard output, so use
  `docker logs` for those.
- Since v2.232 the DEB and RPM units run the service with the
  `systemd-journal` supplementary group so it can read its own journal; on a
  host where the journal cannot be read, it is omitted (the file logs are
  still included).
- Each download is recorded in the audit log as `log_bundle_downloaded`.

**REST endpoint:** `GET /api/v2/system/logs/bundle` (requires `admin:system`,
returns `application/zip`).

### Database Monitoring

**Check Database Status:** `/health/ready` reports database connectivity. UCM applies its schema migrations with its own runner at startup (not `flask db`); the current migration number is in `system.txt` of the diagnostic bundle above.

**Database Size (SQLite):**
```bash
du -h /opt/ucm/data/ucm.db
```

## Prometheus Metrics (v2.170+)

UCM exposes an **opt-in**, bearer-gated `/metrics` endpoint in the Prometheus exposition format.

**Enable it** in **Settings → General → Prometheus metrics**: click **Generate** to create a token, then **Enable**. The token is shown only once — copy it into your Prometheus scrape config. You can **Rotate** or **Disable** it at any time. While no token is configured the endpoint returns `404` (disabled).

**Scrape** with the token as a bearer credential:
```bash
curl -H "Authorization: Bearer <token>" https://your-ucm-host/metrics
```

**Prometheus job:**
```yaml
scrape_configs:
  - job_name: ucm
    scheme: https
    metrics_path: /metrics
    authorization:
      credentials: "<token>"
    static_configs:
      - targets: ["your-ucm-host:8443"]
```

**Exposed series** (selection):

| Metric | Labels | Meaning |
|--------|--------|---------|
| `ucm_build_info` | `version` | Build/version info |
| `ucm_certificates` | `status=valid\|revoked\|expired` | Certificate counts by status |
| `ucm_certificates_expiring` | `days=30\|7` | Certificates expiring within N days |
| `ucm_certificate_authorities` | `status=total\|offline\|expired` | CA counts |
| `ucm_scheduler_task_runs_total` | `task` | Scheduler task run counter |
| `ucm_scheduler_task_last_duration_milliseconds` | `task` | Last run duration |
| `ucm_scheduler_task_failed` | `task` | 1 when the task's last run failed, else 0 (gauge) |
| `ucm_scheduler_state_stale` | — | `1` when the scheduler process has stopped reporting, else `0` (v2.251+) |
| `ucm_webhook_deliveries` | `status` | Webhook delivery counts |
| `ucm_acme_accounts` | — | ACME accounts |
| `ucm_acme_orders` | `status` | ACME orders by status |

> Returns `401` if the bearer token is missing or wrong, `404` if metrics are disabled, `200` with the exposition payload otherwise.

## Background Task Scheduler (v2.170+)

**Settings → Scheduler** lists UCM's background tasks with their **status**, **last run**, **last duration** and **failure count**, and lets an admin **Run now** on demand. Covered tasks include expiry checks, CRL refresh, webhook delivery, scheduled backups and certificate auto-renewal.

Since v2.251 the tasks run in a dedicated [scheduler process](Architecture#scheduler-process-v2251), and the page shows the status that process last published. When it has not published for two passes (two minutes), the page warns that the status may be out of date, `GET /api/v2/system/scheduler` answers `"stale": true`, and `ucm_scheduler_state_stale` turns to `1`: alert on it. **Run now** waits up to 30 seconds for the result; a longer task is reported as started and still running.

## ACME/SCEP Monitoring

### ACME Server Status

Monitor certificate issuance:
```bash
# Check ACME logs
grep "ACME" /var/log/ucm/ucm.log

# ACME statistics
curl -H "X-API-Key: $UCM_API_KEY" \
  https://ca.example.com/api/v2/acme/stats
```

### SCEP Server Status

Track device enrollments:
```bash
# SCEP operations
grep "SCEP" /var/log/ucm/ucm.log

# SCEP statistics
curl -H "X-API-Key: $UCM_API_KEY" \
  https://ca.example.com/api/v2/scep/stats
```

## Performance Monitoring

### Resource Usage

**System Resources:**
```bash
# CPU and memory
systemctl status ucm

# Process details
ps aux | grep gunicorn

# Scheduler process (v2.251+), about 150 MB on its own
ps aux | grep scheduler_main
```

**Disk Usage:**
```bash
# Database and backups (certificates are stored in the database)
du -sh /opt/ucm/data/
```

### Response Times

```bash
# Time a request without side effects
curl -s -o /dev/null -w '%{time_total}\n' https://ca.example.com:8443/health/ready
```

## OCSP Responder Monitoring

### OCSP Health Check

```bash
# Check OCSP responder (served at /ocsp on the main HTTPS port)
openssl ocsp -issuer ca.crt -cert test.crt -CAfile ca-chain.pem \
  -url https://ca.example.com:8443/ocsp \
  -resp_text
```

**Expected Response:**
```
Response verify OK
test.crt: good
```

### OCSP Logs

```bash
# Monitor OCSP queries
grep "OCSP" /var/log/ucm/ucm.log | tail -20
```

## Email Notification Monitoring

### Test Email Delivery

```bash
# Send test notification
curl -X POST https://ca.example.com:8443/api/v2/settings/email/test \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com"}'
```

### Email Queue Status

Check pending notifications:
```bash
# Recent email activity
grep "Email sent" /var/log/ucm/ucm.log | tail -10
```

## Security Monitoring

### Failed Authentication Attempts

Failed logins are recorded in the audit log with the action `login_failure` (**Audit Logs**, or forward the audit trail to syslog). The application log only records lockouts:

```bash
# Accounts locked after too many failures (local and LDAP)
grep -E "Account .* locked after|LDAP account locked" /var/log/ucm/ucm.log

# WebAuthn attempts
grep "WebAuthn" /var/log/ucm/ucm.log
```

### Certificate Revocation Activity

```bash
# Recent revocations
grep "revoked" /var/log/ucm/ucm.log | tail -20

# CRL generation
grep "CRL" /var/log/ucm/ucm.log
```

## External Monitoring Integration

### Prometheus/Grafana

See **Prometheus Metrics** above: the endpoint is disabled until a token is generated, and every scrape must send it as a bearer token.

### Nagios/Icinga

**Health Check Plugin:**
```bash
#!/bin/bash
# /health/ready answers 200 when ready and 503 when the database or filesystem check fails
code=$(curl -s -o /dev/null -w '%{http_code}' https://ca.example.com:8443/health/ready)
if [ "$code" = "200" ]; then
  echo "OK - UCM is ready"
  exit 0
else
  echo "CRITICAL - UCM readiness returned HTTP $code"
  exit 2
fi
```

### Uptime Monitoring

Services to monitor:
- Web interface (HTTPS)
- ACME server (same HTTPS port)
- SCEP server (same HTTPS port)
- OCSP responder (`/ocsp` on the HTTPS port, also served on the plain-HTTP protocol port, default 8080, together with `/cdp/`)

## Automated Alerts

### Email Alerts

Certificate expiry alerts are configured under **Settings → Email** (thresholds 30, 14, 7 and 1 days by default). E-mail notifications also exist for issued and revoked certificates and new CAs. UCM has no e-mail alert for system errors; use the health endpoints and the metrics for that.

### Webhook Integration

Webhooks are configured under **Settings → Webhooks**; see [Notifications](Notifications) for the events and the payload.

## Backup Monitoring

### Verify Backup Status

```bash
# List backups
ls -lh /opt/ucm/data/backups/

# Check latest backup
ls -lt /opt/ucm/data/backups/ | head -2
```

### Test Backup Integrity

Backups are encrypted archives named `ucm_backup_<timestamp>_<id>.ucmbkp`; they cannot be listed with `tar`. The only meaningful test is to restore one on a test instance (see [Backup & Restore](Backup-Restore)).

## Troubleshooting Common Issues

### High CPU Usage

```bash
# Check worker processes
ps aux | grep gunicorn | wc -l

# Restart service
sudo systemctl restart ucm
```

### Database Lock Errors

```bash
# Check active connections
lsof /opt/ucm/data/ucm.db

# Restart if needed
sudo systemctl restart ucm
```

### Certificate Issuance Failures

```bash
# Check application logs for signing errors
grep -i "sign\|issue" /var/log/ucm/error.log | tail -20

# Check CA status (Active / Offline / Expired) in the UI or via API
curl -H "X-API-Key: $UCM_API_KEY" https://ca.example.com/api/v2/cas
```

## Best Practices

1. **Regular Monitoring**: Check dashboard daily for expiring certificates
2. **Log Rotation**: DEB and RPM packages ship `/etc/logrotate.d/ucm`; a source install needs its own rule for the gunicorn logs
3. **Disk Space**: Monitor `/opt/ucm/data/` growth
4. **Backup Verification**: Test backup restoration monthly
5. **Security Audits**: Review authentication logs weekly
6. **Performance Baselines**: Establish normal response times
7. **Alert Thresholds**: Set appropriate warning levels

## See Also

- [Dashboard](Dashboard.md) - Dashboard features and widgets
- [Security](Security.md) - Security monitoring and hardening
- [Backup & Restore](Backup-Restore.md) - Backup strategies
- [System Config](System-Config.md) - System configuration options
