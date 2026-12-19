# Installation Guide
Complete installation guide for Ultimate Certificate Manager on various platforms.

---

## System Requirements

### Minimum Requirements
- **OS**: Debian 13, Ubuntu 24.04 or later, RHEL/Rocky/Alma 9 (el9 RPM) or 10 (el10 RPM), Fedora 43 (fc43 RPM); any Linux host with Docker (amd64, arm64); Kubernetes through the Helm chart
- **Python**: 3.12+ (the DEB and RPM packages depend on it; Debian 12, Ubuntu 22.04 and older ship an older Python and cannot install them: use Docker there)
- **Node.js**: 20.19+ or 22.12+ (building from source only)
- **Platforms**: Linux (Debian/Ubuntu, RHEL/Fedora, Docker, Kubernetes)
- **RAM**: 1 GB minimum, 2 GB recommended. Since v2.251 the scheduled tasks run in a process of their own (`scheduler_main`), which adds about 150 MB; the 2 GiB limit of the bundled `docker-compose.yml` and the 1 GiB of the Helm chart leave room for it. Backups and restores run in that process and their memory grows with the number of certificates: 1 GiB holds about 25,000 certificates, about 5 GiB is needed for 250,000
- **Disk**: 500 MB for application + space for certificates
- **Network**: Port 8443 (HTTPS), Port 8080 (HTTP, CDP/OCSP protocol endpoints)

### Recommended Requirements
- **OS**: Ubuntu 24.04 LTS, Debian 13, Rocky Linux 9 or 10, or Fedora 43
- **RAM**: 4 GB
- **Disk**: 10 GB SSD
- **CPU**: 2 cores

For two or more nodes on one PostgreSQL database, see [High Availability](High-Availability).

---

## Installation Methods

### Method 1: DEB Package (Debian/Ubuntu) Recommended

```bash
# Download (check https://github.com/NeySlim/ultimate-ca-manager/releases/latest for the current version)
UCM_VERSION=3.10
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v${UCM_VERSION}/ucm_${UCM_VERSION}_all.deb

# Install dependencies
sudo apt install -y python3-venv python3-pip

# Install UCM
sudo dpkg -i ucm_${UCM_VERSION}_all.deb

# Verify
sudo systemctl status ucm
```

Access at: `https://YOUR_SERVER:8443`

---

### Method 2: RPM Package (RHEL/Rocky/Fedora) Tested

```bash
# Download (check https://github.com/NeySlim/ultimate-ca-manager/releases/latest for the current version)
UCM_VERSION=3.10
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v${UCM_VERSION}/ucm-${UCM_VERSION}-1.fc43.noarch.rpm

# Install
sudo dnf install ./ucm-${UCM_VERSION}-1.fc43.noarch.rpm

# RHEL, AlmaLinux and Rocky Linux 9: use ucm-el9-${UCM_VERSION}-1.el9.noarch.rpm instead (python3.12 package)
# RHEL, AlmaLinux and Rocky Linux 10: use ucm-el10-${UCM_VERSION}-1.el10.noarch.rpm (system python3)

# Verify
sudo systemctl status ucm
```

Access at: `https://YOUR_SERVER:8443`

FIPS hosts (RHEL 9, Ubuntu 24.04 Pro) can have the package build its cryptography against the system OpenSSL with `UCM_FIPS_BUILD=1`: see [FIPS Mode](FIPS-Mode) and the [installation guide of the repository](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/installation/README.md#fips-hosts-deb-and-rpm-built-against-the-system-openssl).

---

### Method 3: Docker

```bash
# Pull image
docker pull neyslim/ultimate-ca-manager:3.10

# Or from GitHub Container Registry
# docker pull ghcr.io/neyslim/ultimate-ca-manager:3.10

# Run
docker run -d \
  --name ucm \
  -p 8443:8443 \
  -p 8080:8080 \
  -v ucm-data:/opt/ucm/data \
  -v ucm-config:/etc/ucm \
  neyslim/ultimate-ca-manager:3.10
```

**Image tags.** `3.10` names one release (use the latest from the releases page), `3` follows every 3.x release and `latest` the highest stable release; the FIPS image adds `-fips` (`3.10-fips`, `3-fips`, `latest-fips`). Set `UCM_VERSION`, the image tag and the chart version to the current release. The tag `2` stays on the 2.254.N security updates of the 2.x line.

Since v2.240 the Docker image is based on Debian 13 (trixie) instead of 12, with system OpenSSL 3.5 and the PostgreSQL 17 client. Existing volumes are upgraded in place.

Since v2.251 the standard and `-fips` images ship pyspnego's Kerberos backend, at the pyspnego version the requirements resolve, so the Kerberos binding of [Windows Autoenrollment](Windows-Autoenrollment) works in a container once its keytab is in place. Since 3.0 they also ship OpenSC and the PC/SC client library, for a smart card reader shared from the host.

> ⚠️ **The `/etc/ucm` volume is critical.** UCM creates `master.key` there at its first start (since v2.252) when `/etc/ucm` is a named volume or a host directory; on an anonymous volume it creates none, and enabling encryption is refused. `master.key` is the symmetric key that decrypts every private key stored in the database. If the container is recreated without this volume, `master.key` is destroyed and **all encrypted CA / certificate / ACME / SSH-CA private keys become unrecoverable**. Always mount both `/opt/ucm/data` and `/etc/ucm` to named volumes or host paths.

**Docker Compose:**
```yaml
version: '3.8'
services:
  ucm:
    image: neyslim/ultimate-ca-manager:3.10
    container_name: ucm
    ports:
      - "8443:8443"   # HTTPS (Web UI + API)
      - "8080:8080"   # HTTP (CDP/OCSP protocol endpoints)
    volumes:
      - ./data:/opt/ucm/data
      - ./config:/etc/ucm   # holds master.key, required for key recovery
    environment:
      - UCM_FQDN=ucm.example.com
    restart: unless-stopped
```

**Compose files from the repository.** Since 2.243 the bundled compose files (`docker-compose.yml`, `docker-compose.simple.yml`, `docker-compose.hsm.yml`) mount the named volume `ucm-config` at `/etc/ucm`; the development file `docker-compose.dev.yml` does not. Before, `/etc/ucm` was left on an anonymous volume, so `docker compose down` then `up` lost `master.key` and with it every encrypted private key. If your compose file has no `/etc/ucm` volume, copy the key out before switching, then into the new volume:

```bash
docker compose cp ucm:/etc/ucm/master.key ./master.key   # old file, container running
docker compose down && docker compose up -d                # new file
docker compose cp ./master.key ucm:/etc/ucm/master.key
docker compose exec -u root ucm chown 1000:1000 /etc/ucm/master.key
docker compose exec -u root ucm chmod 600 /etc/ucm/master.key
docker compose restart ucm
```

With `docker-compose.simple.yml` the service is `ultimate-ca-manager` rather than `ucm`. Without the key UCM starts in safe mode and says so. `docker-compose.ha.yml` starts two nodes on one PostgreSQL database: see [High Availability](High-Availability).

**Settings that are not environment variables.** SMTP, ACME, session timeout and certificate defaults are set in the web interface and stored in the database. Variables such as `UCM_SMTP_*`, `UCM_ACME_*` or `UCM_SESSION_TIMEOUT` were never read and were removed from the examples in v2.236.

**Changing the HTTPS port.** With `UCM_HTTPS_PORT`, UCM listens on that port inside the container: publish the same port (`"443:443"`) and point any health check at it. Since v2.236 the image's own health check follows `UCM_HTTPS_PORT`.

**Bind-mounted directories.** The container runs as UID 1000 and cannot change the owner of a bind-mounted directory, so give it to that user before the first start (`chown -R 1000:1000 ./data ./config`) rather than opening it with `chmod 777`. Since v2.238 the startup error names the directory's owner and this fix.

**CRL/OCSP on port 80.** Keep the container side at 8080 and publish it on the host as `"80:8080"`. The protocol port setting refuses ports below 1024, which the unprivileged DEB and RPM services could not bind.

**SQLite on a local disk.** SQLite runs in WAL mode since 3.0, which does not work over a network filesystem such as NFS: keep the data volume on a local or block filesystem, or use PostgreSQL.

---

### Method 4: Kubernetes (Helm chart)

Each stable release publishes the chart to `oci://ghcr.io/neyslim/charts/ucm`, versioned as the release in semver form (UCM 3.10 is chart `3.10.0`):

```bash
helm install ucm oci://ghcr.io/neyslim/charts/ucm --version 3.10.0 \
  --namespace ucm --create-namespace --set fqdn=ucm.example.com
```

By default the chart runs one replica on SQLite. `ha.enabled=true` with `database.type=postgresql` and two or more replicas runs a cluster: see [High Availability](High-Availability). The chart's values and the move from one replica to a cluster are described in its [README](https://github.com/NeySlim/ultimate-ca-manager/blob/main/charts/ucm/README.md).

---

## First Access

UCM has no default password (`changeme123` is gone since 3.0). The first administrator (`admin`, or `INITIAL_ADMIN_USERNAME`) gets its password from one of two sources, read only at the first start:

- **Provided:** `INITIAL_ADMIN_PASSWORD_FILE` names a file holding it (a Docker, Compose or Kubernetes secret), or `INITIAL_ADMIN_PASSWORD` holds it. Setting both refuses the start. A provided password is yours: no change is forced.
- **Generated:** with neither set, the first start writes a random password to `initial-admin-password` in the data directory, readable only by the service user. It never appears in a log or in the container output: they give the path and the command to read it. The first login must change it, and that change removes the file.

**DEB and RPM:**

```bash
sudo cat /opt/ucm/data/initial-admin-password
```

To provide it, write `/etc/ucm/ucm.env` before installing the package:

```bash
sudo install -d -m 750 /etc/ucm
sudo sh -c 'umask 077; printf "%s\n" "Your-Chosen-Password" > /etc/ucm/admin-password'
echo 'INITIAL_ADMIN_PASSWORD_FILE=/etc/ucm/admin-password' | sudo tee /etc/ucm/ucm.env
sudo apt install ./ucm_VERSION_all.deb      # or: sudo dnf install ./ucm-...rpm
```

**Docker:**

```bash
docker exec ucm cat /opt/ucm/data/initial-admin-password
```

To provide it, mount a file and point `INITIAL_ADMIN_PASSWORD_FILE` at it: `-v /path/to/admin-password:/run/secrets/ucm_admin_password:ro -e INITIAL_ADMIN_PASSWORD_FILE=/run/secrets/ucm_admin_password`.

**Helm:** the chart uses `initialAdminPassword` when set, otherwise generates one into its Secret (it must be changed at first login):

```bash
kubectl -n ucm get secret ucm-secrets -o jsonpath='{.data.UCM_INITIAL_ADMIN_PASSWORD}' | base64 -d; echo
```

⚠️ **A generated password must be changed at the first login.** Until then the server refuses every other request of that session, API and WebSocket included. Once the administrator exists, neither variable is read again: remove it from your environment or secret. The [installation guide of the repository](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/installation/README.md#first-access) covers Compose secrets, HA clusters and a lost initial password.

---

## Filesystem permissions (since v2.142)

When sessions are stored as files (SQLite without Redis; on PostgreSQL they live in the database), UCM enforces strict permissions on its **session directory** at boot: it sets the directory to `0700` itself, and if that fails and the directory still has group or world bits, empty or not, the application **refuses to start** with an error like:

```
Session directory <path> has world/group-readable perms (755). Session files contain CSRF tokens; refusing to start.
```

The default session directory is `<DATA_DIR>/sessions/`, that is `/opt/ucm/data/sessions/` for DEB, RPM and Docker installs alike (inside the container for Docker).

The DEB / RPM post-install scripts and the Docker entrypoint already set `0700` and the correct ownership. **Manual installs** (or after a `cp -r` migration that lost permissions) must run:

```bash
sudo chown -R ucm:ucm /opt/ucm/data/sessions
sudo chmod 0700 /opt/ucm/data/sessions
sudo systemctl restart ucm
```

The same care is recommended for any directory holding TLS keys or secrets (`/etc/ucm/`, `/opt/ucm/data/private/`).

---

## File Locations

| Component | Path |
|-----------|------|
| Application | `/opt/ucm/` |
| Backend | `/opt/ucm/backend/` |
| Frontend | `/opt/ucm/frontend/` |
| Data | `/opt/ucm/data/` |
| Database | `/opt/ucm/data/ucm.db` (with `ucm.db-wal` and `ucm.db-shm` while it runs) |
| Initial password | `/opt/ucm/data/initial-admin-password` (until the first change) |
| Config | `/etc/ucm/ucm.env` |
| Logs | `/var/log/ucm/` |
| Service | `/lib/systemd/system/ucm.service` (DEB), `/usr/lib/systemd/system/ucm.service` (RPM) |
| Archive of a removed older installation | `/opt/ucm-archive/` (only after one was archived, see below) |

---

## Service Management

```bash
# Start
sudo systemctl start ucm

# Stop
sudo systemctl stop ucm

# Restart
sudo systemctl restart ucm

# Status
sudo systemctl status ucm

# Logs
sudo journalctl -u ucm -f

# Enable on boot
sudo systemctl enable ucm
```

A start refused on purpose (a database UCM cannot upgrade, a failed upgrade, an invalid setting such as `UCM_WORKER_TIMEOUT`) stops the service with exit code 78, which systemd does not restart: read `journalctl -u ucm`, fix the cause, then start it again. A crash while it runs is restarted, at most 5 times in 5 minutes.

---

## Upgrading from Previous Versions

Take an encrypted backup from **Settings** > **Backup** before every upgrade: schema migrations only run forward, and the backup is the way back. Installing the new package then does the rest:
1. Keeps a copy of `/etc/ucm/ucm.env` (DEB: under `/var/lib/ucm/backups/`)
2. Builds the new Python environment beside the running service, which keeps serving during the build (about 5 minutes with `UCM_FIPS_BUILD=1`), then stops it only to switch environments; a failed or interrupted build leaves the previous environment in place (since v2.247; from v2.242 the service was stopped for the whole build)
3. Migrates the database schema at startup
4. Preserves all certificates and configuration

An `/etc/ucm/ucm.env` written before the first install is completed with the missing secrets and defaults, without changing any value already there (since v2.241). The in-app updater picks the package matching the host (Debian, Fedora, EL9 or EL10 RPM); in HA mode it updates the nodes one at a time.

```bash
# Debian/Ubuntu
sudo dpkg -i ucm_${UCM_VERSION}_all.deb

# Fedora
sudo dnf install ./ucm-${UCM_VERSION}-1.fc43.noarch.rpm

# RHEL, AlmaLinux, Rocky Linux 9
sudo dnf install ./ucm-el9-${UCM_VERSION}-1.el9.noarch.rpm

# RHEL, AlmaLinux, Rocky Linux 10
sudo dnf install ./ucm-el10-${UCM_VERSION}-1.el10.noarch.rpm
```

### From 2.x to 3.0

- **Start from 2.254.** UCM 3.0 upgrades a database last started by UCM 2.254 (any 2.254.N), nothing older. From an earlier 2.x, install 2.254 first, start it once so it completes its own migrations, then install 3.0. On a database 2.254 has not started, 3.0 stops before writing anything and says which migrations are missing.
- **Packages.** The 3.0 DEB and RPM refuse to install over a UCM older than 2.254, before any file is written, and leave that version running. Where an older UCM was removed but left its data, the 3.0 package installs as new: if 3.0 cannot start on the SQLite database left there, it moves those files, unchanged, into `/opt/ucm-archive/<UTC date and time>/` with a `README.txt` giving the way back through 2.254, then starts a new, empty UCM.
- **Docker.** The `latest` tag now points to 3.x. Started on a 2.254 database, the image stops (exit code 78) without changing anything until `UCM_ACCEPT_MAJOR_UPGRADE=3` is set; to stay on 2.x, use the tag `2`. The Helm chart sets the variable; the DEB and RPM packages do not ask.
- **Back up first.** A SQLite database is copied before the upgrade (`ucm.db.2.254-before-3.0`, next to it): that copy is the way back to 2.254. A PostgreSQL database is not copied: run `pg_dump` first. Keep a backup archive taken by 2.254 too, since 2.254 cannot read the archives 3.0 writes.
- **Behaviour changes.** A policy that requires approval now holds ACME, EST, SCEP and WSTEP requests until an approver decides; the `serial_number` of certificates and revocation records is returned in decimal; the Windows enrollment settings become profiles per realm (`/xcep/config`, `/wstep/config`, `/kerberos/config` and `/ad-connector` are replaced); long backups and restores answer `202` with a job to follow; on PostgreSQL without Redis everyone signs in again once.
- **Automatic updates.** UCM 2.254.2 and later never install 3.0 by themselves: the Updates page offers it as a separate, explicit upgrade. 2.254 and 2.254.1 see 3.0 as an ordinary update and install it when unattended install is on: update to the latest 2.254.N first, or turn unattended install off.

Read [UPGRADE.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/UPGRADE.md#upgrading-to-v30) before you upgrade.

### What Gets Migrated
- ✅ All certificates and CAs
- ✅ User accounts and passwords
- ✅ ACME accounts and orders
- ✅ Audit logs
- ✅ System configuration

---

## Post-Installation

### 1. Set the Admin Password
The first login with a generated password asks for a new one before anything else (see [First Access](#first-access)). To change it later, open **My Account** from the account menu (right end of the top bar), **Security** tab.

### 2. Configure HTTPS Certificate
By default, UCM generates a self-signed certificate. To use your own, apply a certificate issued by UCM or import one in **Settings** > **HTTPS**: the binding follows renewals, and the certificate is served without a restart. From the host:

```bash
# Copy your certificate
sudo cp your-cert.pem /opt/ucm/data/https_cert.pem
sudo cp your-key.pem /opt/ucm/data/https_key.pem
sudo chown ucm:ucm /opt/ucm/data/https_*.pem

# Restart
sudo systemctl restart ucm
```

### 3. Configure Firewall

Open 8443 (web interface, API, ACME, SCEP, EST). Open 8080 only if clients outside the host fetch CRLs, OCSP or CA certificates (AIA) over plain HTTP.

**UFW (Ubuntu/Debian):**
```bash
sudo ufw allow 8443/tcp
sudo ufw allow 8080/tcp   # only if CDP/OCSP/AIA are published over HTTP
```

**firewalld (RHEL/Fedora):**
```bash
sudo firewall-cmd --permanent --add-port=8443/tcp
sudo firewall-cmd --permanent --add-port=8080/tcp   # only if CDP/OCSP/AIA are published over HTTP
sudo firewall-cmd --reload
```

---

## Troubleshooting

### Service won't start
```bash
# Check logs
sudo journalctl -u ucm -n 50

# Check permissions
sudo chown -R ucm:ucm /opt/ucm
```

### Port already in use
```bash
# Find process
sudo ss -tlnp | grep 8443
```

### Database busy
Since 3.0 SQLite runs in WAL mode: reads never wait for a write, and a write that meets another one waits up to 5 seconds, then answers `503` with `Retry-After`. Never delete `/opt/ucm/data/ucm.db-wal` or `ucm.db-shm` (nor a `ucm.db-journal` left by an older version): they hold writes not yet in `ucm.db`, which SQLite replays the next time the database opens. Removing them can lose data or corrupt the database. See [Troubleshooting](Troubleshooting) for the causes and the PostgreSQL option.

### Check venv
```bash
# Verify Python environment
/opt/ucm/venv/bin/python --version
/opt/ucm/venv/bin/pip list | grep -E "flask|gunicorn"
```

---

## Uninstallation

**Debian/Ubuntu:**
```bash
sudo systemctl stop ucm
sudo dpkg -r ucm
```

**RHEL/Fedora:**
```bash
sudo systemctl stop ucm
sudo dnf remove ucm
```

> **Warning:** `/etc/ucm` holds `master.key`, which decrypts every private key in the database. Deleting it, or purging the DEB (`dpkg --purge ucm` / `apt purge ucm`, which removes `/etc/ucm`, the key created at first start included), makes the private keys in any copy of the database unrecoverable. Keep an encrypted backup and a copy of `/etc/ucm` until you are sure the data is no longer needed.

**Remove data (optional, irreversible):**
```bash
sudo rm -rf /opt/ucm /etc/ucm /var/log/ucm
```

---

## Next Steps

- [Quick Start](Quick-Start) - First steps with UCM
- [CA Management](CA-Management) - Create your first CA
- [Configuration](Configuration) - Customize settings
- [High Availability](High-Availability) - Run several nodes
- [API Reference](API-Reference) - REST API reference

---

**Last Updated**: 2026-12-19  
**Version**: 3.10
