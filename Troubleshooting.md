# Troubleshooting

Troubleshooting guide to resolve common issues.

---

## Table of Contents

1. [Quick Diagnostics](#quick-diagnostics)
2. [Installation](#installation)
3. [Upgrading to 3.0](#upgrading-to-30)
4. [ACME and API](#acme-and-api)
5. [Login and Authentication](#login-and-authentication)
6. [mTLS Issues](#mtls-issues)
7. [SCEP](#scep)
8. [Performance](#performance)
9. [Database](#database)
10. [Docker](#docker)
11. [High Availability](#high-availability)
12. [General Debugging](#general-debugging)
13. [Getting Help](#getting-help)

---

## Quick Diagnostics

### Exporting logs (support bundle)

The fastest way to collect everything needed for a bug report, with no SSH required.

**Settings → About → Diagnostic → Download** produces a ZIP containing:

| File | Contents |
|------|----------|
| `ucm.log` | Application log: **Python tracebacks land here** (last ~2 MB) |
| `error.log` | Gunicorn process log: startup failures, worker crashes (last ~2 MB) |
| `access.log` | HTTP access log, when present (last ~1 MB) |
| `journal.log` | Last 2000 lines of `journalctl -u ucm` (systemd installs only) |
| `system.txt` | Version, deployment type, DB backend, migration version, service status |

Requires the **`admin:system`** permission. Each file is truncated to its most recent portion, so the archive stays small enough to attach to an issue.

**Secrets are redacted** before the archive is written: `Authorization` headers and bearer tokens, `password=` / `secret=` / `token=` / `api_key=` assignments and the prefixed names UCM uses (`client_secret`, `challenge_password`...) in query-string, JSON and quoted forms, cookies, passwords in URLs, JWT-like strings, and whole PEM private-key blocks.

Administrators can also read and filter these logs in the interface under **Modules** > **Administration** > **System Logs** (v2.232+); see [Monitoring](Monitoring#system-logs-viewer-v2232).

> ⚠️ **Review before posting publicly.** Redaction covers credentials, not identifiers: the bundle still contains your **hostname**, internal IP addresses, certificate subjects and domain names. That is exactly what makes it useful for diagnosis, but check it before attaching to a public GitHub issue, or send it privately instead.

**From the API** (headless hosts, automation):

```bash
curl -k -H "X-API-Key: ucm_ak_..." \
  -o ucm-diagnostic.zip \
  https://your-ucm-server:8443/api/v2/system/logs/bundle
```

### Reading the logs directly

**DEB / RPM (systemd):**
```bash
# Application log: start here for Python tracebacks and request errors
tail -50 /var/log/ucm/ucm.log

# Gunicorn: boot failures, worker crashes, "service won't start"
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
| Service stopped with exit code 78 | `journalctl -u ucm`: a start refused on purpose (database UCM cannot upgrade, failed upgrade, invalid setting), not restarted until fixed |
| Boot stops on a migration | `ucm.log` (migration lines are logged at startup) |
| Slow responses, timeouts | `access.log` (durations) + `ucm.log` |
| Protocol client failing (ACME/EST/SCEP) | `ucm.log`: protocol handlers log the rejection reason |

**More detail**: raise the log level temporarily:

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
# - RHEL/Rocky/Alma 9 (el9 RPM) and 10 (el10 RPM)
# - Fedora 43 (fc43 RPM)
# Kubernetes: the Helm chart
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

**RHEL/Rocky/Alma 10**: use the el10 RPM (`ucm-el10-<version>-1.el10.noarch.rpm`), which runs on the system `python3` (3.12).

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

## Upgrading to 3.0

### Issue: the package refuses to install

**Symptoms**: installing the 3.0 DEB or RPM stops before writing any file, naming the installed version.

**Cause**: the installed UCM is older than 2.254. The installed version keeps running.

**Solution**: install 2.254 (the latest 2.254.N), start it once so it completes its migrations, then install 3.0.

### Issue: "This database was last started by a release older than 2.254"

**Symptoms**: the service (`journalctl -u ucm`) or the container (`docker logs <container>`) stops with this message, which counts the missing migrations of 2.254. A database without a migration registry gives the same message with `it has no migration registry`.

**Cause**: 3.0 upgrades only a database last started by 2.254. Nothing was written: 2.254 still starts on this database.

**Solution**: put 2.254 back (the 2.254 package, or the 2.254 image on the same volume), start it once, then upgrade to 3.0 again. A database copied from SQLite to PostgreSQL must itself have been started by 2.254.

### Issue: the Docker container exits with code 78 after pulling `latest`

**Cause**: `latest` now points to 3.0, and the 3.x image started on a 2.254 database stops before writing anything until you agree to the major upgrade.

**Solution**: back up the volumes (and run `pg_dump` on a PostgreSQL database), then set `UCM_ACCEPT_MAJOR_UPGRADE=3` and start again. To stay on 2.x, use the image tag `2` instead of `latest`.

### Issue: going back to 2.254

The first 3.0 start copies a SQLite database to `ucm.db.2.254-before-3.0`, next to it: stop UCM, put that copy back as `ucm.db`, and reinstall 2.254. A PostgreSQL database is not copied: restore the `pg_dump` taken before the upgrade. 2.254 cannot read the backup archives 3.0 writes, so keep an archive taken by 2.254. See [UPGRADE.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/UPGRADE.md#upgrading-to-v30).

### Issue: protocol enrollments stay pending after the upgrade

**Cause**: in 3.0 a policy that requires approval also holds ACME, EST, SCEP and WSTEP requests. Each client is told the request is pending in its own protocol's terms (ACME `processing`, EST 202 with Retry-After, SCEP PENDING, WSTEP pending).

**Solution**: decide them in **Modules** > **Governance** > **Approvals**, or narrow the policy's scope. See [Approval Workflows](Approval-Workflows).

---

## ACME and API

### Issue: an ACME renewal still waits for approval

**Cause**: the policy that holds it lacks **Don't require approval for ACME renewals** (3.12), or the order does not meet its criteria: the client often renews before the window.

**Solution**: search the application log for `not exempt from approval as a renewal`; the line gives the reason and, for a renewal that comes too early, the date from which it passes. See [Renewals without approval](ACME-Support#renewals-without-approval-312), Traefik's `certificatesDuration` included.

### Issue: an API call answers "Invalid JSON body" since 3.12

**Cause**: the action received a body that is not a JSON object. Before 3.12 it went ahead on default values.

**Solution**: send a JSON object with `Content-Type: application/json`, or no body at all. See [API Reference](API-Reference#actions-that-refuse-an-unreadable-body-312).

---

## Login and Authentication

### Issue: where is the admin password?

UCM has no default password since 3.0 (`changeme123` is gone). Unless you provided one at installation, the first start generated it into a file readable only on the host:

```bash
sudo cat /opt/ucm/data/initial-admin-password            # DEB or RPM
docker exec ucm cat /opt/ucm/data/initial-admin-password  # Docker
kubectl -n ucm get secret ucm-secrets -o jsonpath='{.data.UCM_INITIAL_ADMIN_PASSWORD}' | base64 -d; echo   # Helm
```

The file disappears once the password is changed. In HA mode only the node that created the administrator holds it, and every node's log names that node. If the file was lost before anyone logged in, start again from an empty database: stop UCM, remove `/opt/ucm/data/ucm.db` (with PostgreSQL, drop and recreate the database), start UCM. See [First Access](Installation-Guide#first-access).

### Issue: the session is locked

**Lock** in the account menu, or Alt+Shift+L outside a text field, locks every tab of the session; the screen also locks at the end of the inactivity timeout. The server keeps the session locked until the same account unlocks it with its password (then its second factor, or a backup code since 3.12), its client certificate or its passkey, all offered on the lock screen. Switching to another account from the lock screen signs the locked session out first.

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

If another administrator can log in, reset the password from **Modules** > **Administration** > **Users** (**Reset Password**). If the only admin account is lost, reset it from the host, as the `ucm` user, with the service environment loaded:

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

### Issue: the authenticator app is lost

**Solution**: at the second step of the sign-in, choose **Use a backup code** and enter one of the codes saved when 2FA was enabled (3.12, [#518](https://github.com/NeySlim/ultimate-ca-manager/issues/518)). A backup code also disables 2FA in **My Account**, to enable it again with a new app. Without any code left, an administrator resets the second factor from **Users**: open the user, section **Security**, **Reset 2FA**. Before 3.12 the sign-in screen refused backup codes; only the API accepted them.

### Issue: "Account locked"

**Cause**: Too many failed login attempts (5 by default, then locked for 15 minutes; both are set in **Settings** > **General**). The lock is stored in the database, so restarting UCM does not clear it.

**Solution**:
- Wait for the lockout period to end; the next login after that resets the counter.
- Or have another administrator unlock the account through the API:

```bash
curl -X POST -H "X-API-Key: $UCM_API_KEY" \
  https://ucm.example.com:8443/api/v2/users/<user_id>/unlock
```

The log records the event as `Account <username> locked after <n> failed attempts` (`LDAP account <username> locked after <n> failed attempts` for an LDAP account) in `/var/log/ucm/ucm.log`. The forgotten-password procedure above also clears the lock.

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

# The API returns serial_number in decimal since 3.0: compare the values, not their spelling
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
1. UCM → Certificates → click the certificate (inspector)
2. Renew
3. Choose new validity (e.g., 365 days), Review, then Renew the certificate
4. Export and redeploy
```

A certificate whose key UCM does not hold (enrolled by a device, or imported without its key) is renewed through its enrollment protocol, by signing a new request, or by issuing a new certificate.

### Issue: "unable to get local issuer certificate"

**Cause**: Incomplete certificate chain

**Solution**:
```bash
# Verify chain
openssl verify -CAfile root-ca.pem intermediate-ca.pem

# Export the chain from UCM
Inspector → Export → PEM, with "Include the certification chain"
(add "Include Root CA" if the target needs the root)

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
1. Global endpoint: Modules → Protocols → SCEP, "Challenges of the authorities"
   view, challenge of the issuing CA
   Profile endpoint: the profile's own challenge (Profiles view)
2. Copy-paste exactly (watch for spaces); the challenge goes in the
   CSR challengePassword attribute
3. The challenge expires after its validity (Configuration view,
   default 24 hours): "Challenge password has expired" in the log means
   it must be regenerated and redistributed
```

Intune profiles use Intune's per-device challenge instead, validated against Intune: see [SCEP Server](SCEP-Server).

### Issue: SCEP enrollment stuck "Pending"

**Cause**: Auto-approval disabled

**Solution**:
```
1. Modules → Protocols → SCEP, Configuration view (or the profile, for a profile URL)
2. Auto-approve requests: ✅ Enabled
3. Save

OR manually:
1. Modules → Protocols → SCEP, Requests view
2. Open the request → Approve
```

Auto-approval is refused when no challenge password is configured: such requests stay pending. Since 3.0 a policy that requires approval also holds SCEP requests, even on an auto-approving profile: decide them in **Approvals**.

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

# Database contention (SQLite): requests answered 503 database-busy
grep -i "database is locked\|database-busy" /var/log/ucm/ucm.log /var/log/ucm/access.log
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

**Built-in**: **Settings** > **Database** > **Optimize Database** refreshes the planner statistics (a scheduled task also does it every hour).

**Migration to PostgreSQL**: UCM migrates the data for you from
**Settings** > **Database** (Switch / migrate database): point it at your PostgreSQL URL and run the
migration from the UI. See [Database Backend](Database-Backend).

### Issue: Scheduled tasks stop, or the Scheduler page says the status may be out of date

**Cause**: since v2.251 the scheduled tasks run in a separate process,
`scheduler_main`, which the Gunicorn master starts and restarts (see
[Architecture](Architecture#scheduler-process)). **Settings → Scheduler**
shows what that process last wrote to `scheduler_state.json`, and warns once
it has missed two passes.

**Diagnostic**:
```bash
# Is the scheduler process running?
ps aux | grep scheduler_main

# Its start, exit and restart messages (Docker: docker logs ucm)
grep -i "scheduler process" /var/log/ucm/error.log /var/log/ucm/ucm.log
```

In HA mode every node runs this process, but only the elected leader runs the scheduled tasks: the status bar names the node and whether it is the leader, and [High Availability](High-Availability#checking-the-cluster) explains how to check the cluster.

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

### Issue: "database is locked" or "the server is busy"

**Cause**: SQLite accepts one writer at a time. Since 3.0 it runs in WAL mode, so reads never wait; a write that meets another one waits up to 5 seconds, then answers `503` with `Retry-After` (problem type `urn:ucm:problem:database-busy`), and the interface says the server is busy and to try again in a few seconds. A long write, or another process holding the database file (an open `sqlite3` shell, a copy or backup tool), causes it. During a restore every write answers `503` until it ends.

**Immediate solution**: retry after a few seconds; if it persists, close the other process holding the file, or:
```bash
# Restart UCM
sudo systemctl restart ucm
```

Keep the database on a local disk: WAL does not work over a network filesystem such as NFS.

**Permanent solution**: switch to the PostgreSQL backend from
**Settings** > **Database** (see [Database Backend](Database-Backend)).

### Issue: Corrupted database

**Symptoms**:
```
sqlite3.DatabaseError: database disk image is malformed
```

**Recovery**:
```bash
# Stop the service, then copy the database AND its WAL if one exists
sudo systemctl stop ucm
sudo cp -a /opt/ucm/data/ucm.db /opt/ucm/data/ucm.db.backup
[ -f /opt/ucm/data/ucm.db-wal ] && sudo cp -a /opt/ucm/data/ucm.db-wal /opt/ucm/data/ucm.db.backup-wal

# Attempt repair, as the ucm user so the files keep their owner
cd /opt/ucm/data
sudo -u ucm sqlite3 ucm.db "PRAGMA integrity_check;"

# If errors:
sudo -u ucm sh -c 'sqlite3 ucm.db ".recover" | sqlite3 ucm_recovered.db'
sudo -u ucm mv ucm.db ucm.db.corrupted
[ -f ucm.db-wal ] && sudo -u ucm mv ucm.db-wal ucm.db.corrupted-wal
[ -f ucm.db-shm ] && sudo -u ucm mv ucm.db-shm ucm.db.corrupted-shm
sudo -u ucm mv ucm_recovered.db ucm.db

sudo systemctl start ucm
```

**If recovery fails**:
```bash
# Restore from backup
# Scheduled backups live in:
ls -lh /opt/ucm/data/backups/

# Restore most recent
# Backups are encrypted archives (.ucmbkp): restore them from
# Settings > Backup (upload + password), not by copying a file.
# The restore runs in the background and ends with a report.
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

1. On the old host, create a backup in **Settings** > **Backup** and download the `.ucmbkp` file
2. On the new host, install the same UCM version (or a newer one) and restore the archive from **Settings** > **Backup**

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

## High Availability

### Issue: a node refuses to start in HA mode

Read its log: a node with `UCM_HA=1` refuses to start on SQLite, without `SECRET_KEY`, `KEY_ENCRYPTION_KEY` or `UCM_DB_ENCRYPTION_KEY`, or with the `UCM_NODE_ID` of a live node (two cloned VMs keep the same host name: set it explicitly). A node whose key-encryption key differs from the database's runs in safe mode, refusing writes.

### Issue: the status bar says a node is late or the cluster is degraded

Click the node count in the status bar: the **Cluster nodes** dialog lists each node with its state, version and last heartbeat, the leader marked **Active**. A node that stopped sending heartbeats, or runs another version during a rolling update, shows there. See [High Availability](High-Availability#checking-the-cluster).

### Issue: writes answer 503 on every node

A restore or another cluster maintenance holds the writes on every node until it ends, and a banner says so; reads, OCSP, CRLs and health checks are still served.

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
   - UCM version and deployment type (DEB / RPM / Docker / Helm, single node or HA)
   - Steps to reproduce
   - The **diagnostic bundle** (Settings → About → Diagnostic → Download): it already carries the version, logs and system state, so there is nothing else to gather by hand. Review it first (see the warning in [Exporting logs](#exporting-logs-support-bundle)), or send it privately if you prefer.

---

**Related sections**: [FAQ](FAQ) | [Installation Guide](Installation-Guide) | [Configuration](Configuration)
