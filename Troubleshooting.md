# Troubleshooting

Troubleshooting guide to resolve common issues.

---

## Table of Contents

1. [Quick Diagnostics](#quick-diagnostics)
2. [Installation](#installation)
3. [Login and Authentication](#login-and-authentication)
4. [mTLS Issues](#mtls-issues)
5. [SCEP](#scep)
6. [Performance](#performance)
7. [Database](#database)
8. [Docker](#docker)
9. [General Debugging](#general-debugging)
10. [Getting Help](#getting-help)

---

## Quick Diagnostics

### Exporting logs (support bundle)

The fastest way to collect everything needed for a bug report — no SSH required.

**Settings → About → Diagnostic → Download** produces a ZIP containing:

| File | Contents |
|------|----------|
| `ucm.log` | Application log — **Python tracebacks land here** (last ~2 MB) |
| `error.log` | Gunicorn process log — startup failures, worker crashes (last ~2 MB) |
| `access.log` | HTTP access log, when present (last ~1 MB) |
| `journal.log` | Last 2000 lines of `journalctl -u ucm` (systemd installs only) |
| `system.txt` | Version, deployment type, DB backend, migration version, service status |

Requires the **`admin:system`** permission. Each file is truncated to its most recent portion, so the archive stays small enough to attach to an issue.

**Secrets are redacted** before the archive is written: `Authorization` headers and bearer tokens, `password=` / `secret=` / `token=` / `api_key=` assignments and the prefixed names UCM uses (`client_secret`, `challenge_password`...) in query-string, JSON and quoted forms, cookies, passwords in URLs, JWT-like strings, and whole PEM private-key blocks.

Administrators can also read and filter these logs in the interface under **System Logs** (v2.232+); see [Monitoring](Monitoring#system-logs-viewer-v2232).

> ⚠️ **Review before posting publicly.** Redaction covers credentials, not identifiers: the bundle still contains your **hostname**, internal IP addresses, certificate subjects and domain names. That is exactly what makes it useful for diagnosis — but check it before attaching to a public GitHub issue, or send it privately instead.

**From the API** (headless hosts, automation):

```bash
curl -k -H "X-API-Key: ucm_ak_..." \
  -o ucm-diagnostic.zip \
  https://your-ucm-server:8443/api/v2/system/logs/bundle
```

### Reading the logs directly

**DEB / RPM (systemd):**
```bash
# Application log — start here for Python tracebacks and request errors
tail -50 /var/log/ucm/ucm.log

# Gunicorn — boot failures, worker crashes, "service won't start"
tail -50 /var/log/ucm/error.log

# Systemd journal (unit-level: start/stop, dependency failures)
journalctl -u ucm --no-pager -n 50
```

**Docker:**
```bash
docker logs <container_id> --tail 50        # both streams
docker exec <container_id> tail -50 /opt/ucm/data/ucm.log   # application log in the data volume
```

**Which file for which symptom:**

| Symptom | Look at |
|---------|---------|
| HTTP 500 on a page or API call | `ucm.log` |
| Service won't start / restarts in a loop | `error.log`, then `journalctl -u ucm` |
| Boot stops on a migration | `ucm.log` (migration lines are logged at startup) |
| Slow responses, timeouts | `access.log` (durations) + `ucm.log` |
| Protocol client failing (ACME/EST/SCEP) | `ucm.log` — protocol handlers log the rejection reason |

**More detail** — raise the log level temporarily:

```bash
# /etc/ucm/ucm.env
LOG_LEVEL=debug
sudo systemctl restart ucm
```

Revert to `info` afterwards: debug logging is verbose and rotates your history away faster. The application log rotates by size (10 MB, 5 generations kept as `ucm.log.1` … `ucm.log.5`, adjustable with `UCM_LOG_MAX_BYTES` and `UCM_LOG_BACKUPS`), so verbose logging shortens how far back you can look.

### Common 500 Errors

If you see HTTP 500 errors, check `/var/log/ucm/ucm.log` for Python tracebacks. Common causes:
- Missing `SECRET_KEY` in `/etc/ucm/ucm.env`
- Database migration failure
- Permission issues on `/opt/ucm/data/`

### Service Won't Start

```bash
# Check systemd status
systemctl status ucm

# Common cause: SECRET_KEY not set
grep SECRET_KEY /etc/ucm/ucm.env

# If missing, generate one:
echo "SECRET_KEY=$(python3 -c 'import secrets; print(secrets.token_hex(32))')" >> /etc/ucm/ucm.env
sudo systemctl restart ucm
```

---

## Installation

### Issue: Installer fails

**Symptoms**: the package manager refuses the package (unmet dependencies) on a distribution UCM does not package for.

**Solution**:
```bash
# Check distribution
cat /etc/os-release

# Packaged distributions:
# - Debian 13 and Ubuntu 24.04 or later (DEB)
# - RHEL/Rocky/Alma 9 (el9 RPM)
# - Fedora 43 (fc43 RPM)
# Anything else: run the Docker image
```

### Issue: Python 3.12+ not available

**Symptoms**:
```
dpkg: dependency problems prevent configuration of ucm:
 ucm depends on python3 (>= 3.12); however:
```

The DEB depends on the distribution's own `python3 (>= 3.12)`, so a separately installed `python3.12` (for example from a PPA) does not satisfy it. Debian 12, Ubuntu 22.04 and older cannot install the DEB: upgrade to Debian 13 or Ubuntu 24.04, or use the Docker image.

**RHEL/Rocky/Alma 9**: use the el9 RPM (`ucm-el9-<version>-1.el9.noarch.rpm`), which depends on the `python3.12` package from AppStream:
```bash
sudo dnf install python3.12
```

### Issue: Port 8443 already in use

**Symptoms**:
```
ERROR: Address already in use: 0.0.0.0:8443
```

**Solution**:
```bash
# Find process using the port
sudo lsof -i :8443
sudo netstat -tlnp | grep 8443

# Stop the process, or change UCM's port:
# Edit /etc/ucm/ucm.env
HTTPS_PORT=9443

sudo systemctl restart ucm
```

---

## Login and Authentication

### Issue: "Certificate not trusted" in browser

**Cause**: Self-signed certificate during initial installation

**Temporary solution**:
```
1. Click "Advanced"
2. Click "Proceed to site" or "Continue to site"
```

**Permanent solution**:
```
1. Download the self-signed certificate
2. Add it to browser trusted authorities
   
   OR
   
3. Generate a certificate with your own CA
4. Replace /opt/ucm/data/https_cert.pem and https_key.pem
   (or point HTTPS_CERT_PATH / HTTPS_KEY_PATH in /etc/ucm/ucm.env elsewhere)
5. Restart UCM
```

### Issue: Forgotten password

If another administrator can log in, reset the password from **Users**. If the only admin account is lost, reset it from the host, as the `ucm` user, with the service environment loaded:

```bash
cd /opt/ucm/backend && sudo -u ucm bash -c 'set -a; . /etc/ucm/ucm.env; set +a; /opt/ucm/venv/bin/python3 -c "
from app import create_app
from models import db, User
app = create_app()
with app.app_context():
    user = User.query.filter_by(username=\"admin\").first()
    user.set_password(\"CHANGE-ME-now-1\")
    user.failed_logins = 0
    user.locked_until = None
    db.session.commit()
    print(\"Password reset for\", user.username)
"'
```

Loading `/etc/ucm/ucm.env` first gives the script the same database, `SECRET_KEY` and OpenSSL settings as the service. Use `set_password()` rather than writing `password_hash` directly: a hash produced any other way will not authenticate. Change the temporary password after logging in.

### Issue: "Account locked"

**Cause**: Too many failed login attempts (5 by default, then locked for 15 minutes; both are set in **Settings → General**). The lock is stored in the database, so restarting UCM does not clear it.

**Solution**:
- Wait for the lockout period to end; the next login after that resets the counter.
- Or have another administrator unlock the account through the API:

```bash
curl -X POST -H "X-API-Key: $UCM_API_KEY" \
  https://ucm.example.com:8443/api/v2/users/<user_id>/unlock
```

The log records the event as `Account <username> locked after <n> failed attempts` (`LDAP account locked for ...` for an LDAP account) in `/var/log/ucm/ucm.log`. The forgotten-password procedure above also clears the lock.

---

## mTLS Issues

### Issue: mTLS authentication not working

**Check CA names in CertificateRequest:**
```bash
# Verify the server is sending the correct CA names in the TLS CertificateRequest
openssl s_client -connect your-server:8443 -showcerts 2>&1 | grep -A5 "Acceptable client certificate CA names"

# The CA names must match the CAs configured for mTLS in UCM
# Check Settings → Security → mTLS configuration
```

**Check serial format matching:**
```bash
# Ensure client certificate serial number format matches what UCM expects
openssl x509 -in client.pem -noout -serial

# UCM stores serials in hex format — verify consistency
```

### Issue: Browser not showing certificate selection dialog

**Cause**: OpenSSL 3.x changed the way client certificate negotiation works. UCM includes an automatic ctypes-based workaround for this.

**If still not working:**
```bash
# Verify UCM is requesting client certificates
openssl s_client -connect your-server:8443 2>&1 | grep "CertificateRequest"

# Check /var/log/ucm/ucm.log for mTLS-related errors

# Ensure the client CA is imported in UCM's Trust Store
# and mTLS is enabled in Settings → Security
```

**Browser-specific tips:**
- Chrome: Certificate dialog appears automatically if certs are in OS store
- Firefox: Import .p12 into Firefox certificate manager (Settings → Privacy → Certificates)
- Safari: Certificate must be in macOS Keychain

---

### Issue: Certificate rejected by browser

**Symptoms**:
```
NET::ERR_CERT_COMMON_NAME_INVALID
```

**Cause**: Missing SANs (Subject Alternative Names)

**Solution**:
```
Modern browsers IGNORE CN and use SANs only.

When issuing, ALWAYS add:
- SANs → DNS Names → www.example.com
- SANs → DNS Names → example.com

Then revoke and reissue the certificate.
```

### Issue: "Certificate has expired"

**Verification**:
```bash
# Check validity
openssl x509 -in certificate.pem -noout -dates

notBefore=Jan  1 00:00:00 2025 GMT
notAfter=Jan  1 00:00:00 2024 GMT  # ← EXPIRED!
```

**Solution**:
```
1. UCM → Certificates → Select certificate
2. Actions → Renew
3. Choose new validity (e.g., 365 days)
4. Export and redeploy
```

### Issue: "unable to get local issuer certificate"

**Cause**: Incomplete certificate chain

**Solution**:
```bash
# Verify chain
openssl verify -CAfile root-ca.pem intermediate-ca.pem

# Export full chain from UCM
Export → Full chain (PEM)

# Chain should contain:
# 1. Server certificate
# 2. Intermediate CA
# 3. Root CA (optional but recommended)
```

### Issue: PKCS#12 certificate won't open

**Symptoms**:
```
Error: Invalid password or corrupted file
```

**Solutions**:
```bash
# Verify file
openssl pkcs12 -info -in certificate.pfx

# If "mac verify error":
# → Incorrect password

# If "asn1 encoding routines":
# → Corrupted file, regenerate from UCM

# Convert to PEM for debugging
openssl pkcs12 -in cert.pfx -out cert.pem -nodes
```

---

## SCEP

### Issue: iOS refuses SCEP profile

**Symptoms**:
```
"Profile Installation Failed"
"Cannot verify server identity"
```

**Solution**:
```
1. UCM HTTPS certificate must be trusted
2. Options:
   a) First install Root CA on iOS
   b) Use public certificate (Let's Encrypt)
   
3. Verify SCEP URL:
   https://<FQDN>:8443/scep/pkiclient.exe
   https://<FQDN>:8443/scep/<profile>/pkiclient.exe  (profile endpoint)
   ↑ Full FQDN, not IP
```

### Issue: "Challenge password incorrect"

**Verification**:
```
1. Global endpoint: Protocols → SCEP → Challenges tab, challenge of the issuing CA
   Profile endpoint: the profile's own challenge (Profiles tab)
2. Copy-paste exactly (watch for spaces); the challenge goes in the
   CSR challengePassword attribute
3. The challenge expires after "Challenge Password Validity" (Config tab,
   default 24 hours): "Challenge password has expired" in the log means
   it must be regenerated and redistributed
```

Intune profiles use Intune's per-device challenge instead, validated against Intune: see [SCEP Server](SCEP-Server).

### Issue: SCEP enrollment stuck "Pending"

**Cause**: Auto-approval disabled

**Solution**:
```
1. Protocols → SCEP → Config tab (or the profile, for a profile URL)
2. Auto-approve requests: ✅ Enabled
3. Save

OR manually:
1. Protocols → SCEP → Requests tab
2. Review → Approve
```

Auto-approval is refused when no challenge password is configured: such requests stay pending.

### Issue: Automatic renewal doesn't work

SCEP renewal is started by the device (or its MDM); UCM has no renewal setting for it.

**Verification**:
```
1. The device's SCEP profile must have renewal enabled
2. The renewal request must be signed by the current certificate, which
   must have been issued by this CA and be neither revoked nor expired
3. It must keep the certificate's Subject Alternative Names
4. Device must have network access to UCM
5. Logs: /var/log/ucm/ucm.log

tail -f /var/log/ucm/ucm.log
```

---

## Performance

### Issue: UCM slow / timeout

**Diagnostic**:
```bash
# Check load
htop
top

# Check the Gunicorn process
ps aux | grep gunicorn
```

> ⚠️ **Do not add worker processes.** UCM runs a **single** Gunicorn worker on a
> gevent worker class, and that is deliberate: WebSocket broadcast between
> browser tabs relies on all connections living in one process. Raising the
> worker count breaks real-time updates. Concurrency is handled by greenlets
> (1000+ simultaneous connections in that single worker), so a busy instance
> does not need more processes.

**Where to look instead**:
```bash
# Slow requests show their duration in the access log
tail -f /var/log/ucm/access.log

# Database contention (SQLite) — consider the PostgreSQL backend
grep -i "database is locked" /var/log/ucm/ucm.log
```

### Issue: Database slow

**Symptoms**:
```
Queries > 5 seconds
Timeout when listing certificates
```

**SQLite solution** (default):
```bash
# Reclaim space and rebuild indexes
sudo -u ucm sqlite3 /opt/ucm/data/ucm.db "VACUUM; REINDEX;"
```

**Migration to PostgreSQL**: UCM migrates the data for you from
**Settings → Database** (Switch / migrate database) — point it at your PostgreSQL URL and run the
migration from the UI. See [Database Backend](Database-Backend).

### Issue: Scheduled tasks stop, or the Scheduler page says the status may be out of date

**Cause**: since v2.251 the scheduled tasks run in a separate process,
`scheduler_main`, which the Gunicorn master starts and restarts (see
[Architecture](Architecture#scheduler-process-v2251)). **Settings → Scheduler**
shows what that process last wrote to `scheduler_state.json`, and warns once
it has missed two passes.

**Diagnostic**:
```bash
# Is the scheduler process running?
ps aux | grep scheduler_main

# Its start, exit and restart messages (Docker: docker logs ucm)
grep -i "scheduler process" /var/log/ucm/error.log /var/log/ucm/ucm.log
```

A process that keeps exiting is restarted after 1 second, then 2, 4 and so on
up to 60 seconds, and the reason is in those logs. It needs write access to
the data directory (`/opt/ucm/data`), where it keeps `scheduler.lock` and
`scheduler_state.json`. `sudo systemctl restart ucm` starts it again.

**Run now** waits up to 30 seconds: a longer task is reported as started and
still running, and its result appears on the page once it ends.

**Memory**: the process adds about 150 MB. A container or pod whose memory
limit was tight before 2.251 needs that much more.

---

## Database

### Issue: "database is locked"

**Cause**: SQLite accepts one writer at a time. A long write, or another process holding the database file (an open `sqlite3` shell, a copy or backup tool), makes other writes wait and then fail.

**Immediate solution**:
```bash
# Restart UCM
sudo systemctl restart ucm
```

**Permanent solution**: switch to the PostgreSQL backend from
**Settings → Database Backend** (see [Database Backend](Database-Backend)).

### Issue: Corrupted database

**Symptoms**:
```
sqlite3.DatabaseError: database disk image is malformed
```

**Recovery**:
```bash
# Stop the service, then copy the database AND its journal if one exists
sudo systemctl stop ucm
sudo cp -a /opt/ucm/data/ucm.db /opt/ucm/data/ucm.db.backup
[ -f /opt/ucm/data/ucm.db-journal ] && sudo cp -a /opt/ucm/data/ucm.db-journal /opt/ucm/data/ucm.db-journal.backup

# Attempt repair, as the ucm user so the files keep their owner
cd /opt/ucm/data
sudo -u ucm sqlite3 ucm.db "PRAGMA integrity_check;"

# If errors:
sudo -u ucm sh -c 'sqlite3 ucm.db ".recover" | sqlite3 ucm_recovered.db'
sudo -u ucm mv ucm.db ucm.db.corrupted
[ -f ucm.db-journal ] && sudo -u ucm mv ucm.db-journal ucm.db.corrupted-journal
sudo -u ucm mv ucm_recovered.db ucm.db

sudo systemctl start ucm
```

**If recovery fails**:
```bash
# Restore from backup
# Scheduled backups live in:
ls -lh /opt/ucm/data/backups/

# Restore most recent
# Backups are encrypted archives (.ucmbkp) — restore them from
# Settings → Backup (upload + password), not by copying a file.
sudo systemctl restart ucm
```

---

## Docker

### Issue: Container won't start

**Diagnostic**:
```bash
# Container logs
docker compose logs ucm

# Status
docker compose ps

# Inspect
docker compose exec ucm /bin/bash
```

### Issue: Permission denied on volumes

**Symptoms**:
```
PermissionError: [Errno 13] Permission denied: '/data'
```

**Solution**:
```bash
# Check ownership
ls -ld ./data

# Fix (UID 1000 = ucm user in container)
sudo chown -R 1000:1000 ./data ./config

# Restart
docker compose down
docker compose up -d
```

### Issue: Port already in use

**Symptoms**:
```
Error: port is already allocated
```

**Solution**:
```bash
# Publish the container port on another host port in docker-compose.yml
ports:
  - "9443:8443"

# Restart
docker compose up -d
```

### Issue: Host migration fails

**Recommended**: move UCM with an encrypted backup, not by copying files.

1. On the old host, create a backup in **Settings → Backup & Restore** and download the `.ucmbkp` file
2. On the new host, install the same UCM version (or a newer one) and restore the archive from **Settings → Backup & Restore**

The archive carries the private keys and the integration secrets and re-encrypts them with the new server's keys. See [Backup & Restore](Backup-Restore).

**Copying the Docker volumes instead** works only if both keys move with them:

```bash
# On the old host: stop the container, then archive BOTH volumes
docker stop ucm
docker run --rm -v ucm-data:/data -v ucm-config:/config -v "$PWD":/backup \
  alpine tar czf /backup/ucm-volumes.tar.gz -C / data config

# On the new host: recreate the volumes from the archive
docker volume create ucm-data
docker volume create ucm-config
docker run --rm -v ucm-data:/data -v ucm-config:/config -v "$PWD":/backup \
  alpine tar xzf /backup/ucm-volumes.tar.gz -C /

# Start the same image tag with the same environment and volumes
```

- The `ucm-config` volume (`/etc/ucm`) holds `master.key`. Without it the CA and certificate private keys are unrecoverable.
- Integration secrets (DNS provider, LDAP, SMTP, SSO, webhook, EAB and HSM credentials) are encrypted with `UCM_DB_ENCRYPTION_KEY` when it is set: give the new container the same value. When it is not set, the key is derived from the machine id the container sees (`/etc/machine-id` or `/var/lib/dbus/machine-id`), or else from `/opt/ucm/data/.machine-key` in the data volume. Since 2.243 an empty machine-id file is skipped; before, a container with an empty `/etc/machine-id` derived a new key at every start and lost those secrets after a restart. If the new host yields a different one, those secrets read back empty and must be entered again.
- With PostgreSQL, the database is not in these volumes: move it with `pg_dump`/`pg_restore`, or use the encrypted backup.

---

## General Debugging

### Enable debug mode

**⚠️ DO NOT use in production!**

```bash
# /etc/ucm/ucm.env; Docker: set UCM_LOG_LEVEL=DEBUG in the container environment
LOG_LEVEL=DEBUG

# Restart
sudo systemctl restart ucm
```

Set `LOG_LEVEL` back to `INFO` afterwards: debug logging is verbose.

### Follow logs live

```bash
tail -f /var/log/ucm/ucm.log        # application
sudo journalctl -u ucm -f           # systemd unit
docker logs <container_id> -f       # Docker
```

To export logs for a bug report, see [Exporting logs (support bundle)](#exporting-logs-support-bundle) above.

### Verify configuration

```bash
# Configuration file
cat /etc/ucm/ucm.env

# Systemd service
systemctl status ucm
systemctl cat ucm
```

---

## Getting Help

If the problem persists:

1. **Consult the [FAQ](FAQ)**
2. **Search in [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)**
3. **Create a new issue** with:
   - UCM version and deployment type (DEB / RPM / Docker)
   - Steps to reproduce
   - The **diagnostic bundle** (Settings → About → Diagnostic → Download) — it already carries the version, logs and system state, so there is nothing else to gather by hand. Review it first (see the warning in [Exporting logs](#exporting-logs-support-bundle)), or send it privately if you prefer.

---

**Related sections**: [FAQ](FAQ) | [Installation Guide](Installation-Guide) | [Configuration](Configuration)
