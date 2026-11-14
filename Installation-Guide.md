# Installation Guide
Complete installation guide for Ultimate Certificate Manager on various platforms.

---

## System Requirements

### Minimum Requirements
- **OS**: Debian 13, Ubuntu 24.04 or later, RHEL/Rocky/Alma 9 (el9 RPM), Fedora 43 (fc43 RPM); any Linux host with Docker (amd64, arm64)
- **Python**: 3.12+ (the DEB and RPM packages depend on it; Debian 12, Ubuntu 22.04 and older ship an older Python and cannot install them: use Docker there)
- **Node.js**: 20.19+ or 22.12+ (building from source only)
- **Platforms**: Linux (Debian/Ubuntu, RHEL/Fedora, Docker)
- **RAM**: 1 GB minimum, 2 GB recommended. Since v2.251 the scheduled tasks run in a process of their own (`scheduler_main`), which adds about 150 MB; the 2 GiB limit of the bundled `docker-compose.yml` and the 1 GiB of the Helm chart leave room for it
- **Disk**: 500 MB for application + space for certificates
- **Network**: Port 8443 (HTTPS), Port 8080 (HTTP — CDP/OCSP protocol endpoints)

### Recommended Requirements
- **OS**: Ubuntu 24.04 LTS, Debian 13, Rocky Linux 9, or Fedora 43
- **RAM**: 4 GB
- **Disk**: 10 GB SSD
- **CPU**: 2 cores

---

## Installation Methods

### Method 1: DEB Package (Debian/Ubuntu) Recommended

```bash
# Download (check https://github.com/NeySlim/ultimate-ca-manager/releases/latest for the current version)
UCM_VERSION=2.254.1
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
UCM_VERSION=2.254.1
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v${UCM_VERSION}/ucm-${UCM_VERSION}-1.fc43.noarch.rpm

# Install
sudo dnf install ./ucm-${UCM_VERSION}-1.fc43.noarch.rpm

# RHEL, AlmaLinux and Rocky Linux 9 (from v2.241): use ucm-el9-${UCM_VERSION}-1.el9.noarch.rpm instead

# Verify
sudo systemctl status ucm
```

Access at: `https://YOUR_SERVER:8443`

---

### Method 3: Docker

```bash
# Pull image
docker pull neyslim/ultimate-ca-manager:2.254.1

# Or from GitHub Container Registry
# docker pull ghcr.io/neyslim/ultimate-ca-manager:2.254.1

# Run
docker run -d \
  --name ucm \
  -p 8443:8443 \
  -p 8080:8080 \
  -v ucm-data:/opt/ucm/data \
  -v ucm-config:/etc/ucm \
  neyslim/ultimate-ca-manager:2.254.1
```

Since v2.240 the Docker image is based on Debian 13 (trixie) instead of 12, with system OpenSSL 3.5 and the PostgreSQL 17 client. Existing volumes are upgraded in place.

Since v2.251 the standard and `-fips` images ship pyspnego's Kerberos backend, at the pyspnego version the requirements resolve, so the Kerberos binding of [Windows Autoenrollment](Windows-Autoenrollment) works in a container once its keytab is in place.

> ⚠️ **The `/etc/ucm` volume is critical.** UCM creates `master.key` there at its first start (since v2.252) when `/etc/ucm` is a named volume or a host directory; on an anonymous volume it creates none, and enabling encryption is refused. It holds `master.key` — the symmetric key that decrypts every private key stored in the database. If the container is recreated without this volume, `master.key` is destroyed and **all encrypted CA / certificate / ACME / SSH-CA private keys become unrecoverable**. Always mount both `/opt/ucm/data` and `/etc/ucm` to named volumes or host paths.

**Docker Compose:**
```yaml
version: '3.8'
services:
  ucm:
    image: neyslim/ultimate-ca-manager:2.254.1
    container_name: ucm
    ports:
      - "8443:8443"   # HTTPS (Web UI + API)
      - "8080:8080"   # HTTP (CDP/OCSP protocol endpoints)
    volumes:
      - ./data:/opt/ucm/data
      - ./config:/etc/ucm   # holds master.key — required for key recovery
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

With `docker-compose.simple.yml` the service is `ultimate-ca-manager` rather than `ucm`. Without the key UCM starts in safe mode and says so.

**Settings that are not environment variables.** SMTP, ACME, session timeout and certificate defaults are set in the web interface and stored in the database. Variables such as `UCM_SMTP_*`, `UCM_ACME_*` or `UCM_SESSION_TIMEOUT` were never read and were removed from the examples in v2.236.

**Changing the HTTPS port.** With `UCM_HTTPS_PORT`, UCM listens on that port inside the container: publish the same port (`"443:443"`) and point any health check at it. Since v2.236 the image's own health check follows `UCM_HTTPS_PORT`.

**Bind-mounted directories.** The container runs as UID 1000 and cannot change the owner of a bind-mounted directory, so give it to that user before the first start (`chown -R 1000:1000 ./data ./config`) rather than opening it with `chmod 777`. Since v2.238 the startup error names the directory's owner and this fix.

**CRL/OCSP on port 80.** Keep the container side at 8080 and publish it on the host as `"80:8080"`. The protocol port setting refuses ports below 1024, which the unprivileged DEB and RPM services could not bind.

---

## Default Credentials

After installation, login with:
- **Username**: `admin`
- **Password**: `changeme123`

⚠️ **The first login must set a new password.** Until then the server refuses every other request of that session, API included.

---

## Filesystem permissions (since v2.142)

UCM enforces strict permissions on its **session directory** at boot: it sets the directory to `0700` itself, and if that fails and the directory still has group or world bits, empty or not, the application **refuses to start** with an error like:

```
Session directory <path> has world/group-readable perms (755). Session files contain CSRF tokens; refusing to start.
```

The default session directory is `<DATA_DIR>/sessions/` — that is `/opt/ucm/data/sessions/` for DEB, RPM and Docker installs alike (inside the container for Docker).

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
| Database | `/opt/ucm/data/ucm.db` |
| Config | `/etc/ucm/ucm.env` |
| Logs | `/var/log/ucm/` |
| Service | `/lib/systemd/system/ucm.service` |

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

---

## Upgrading from Previous Versions

Take an encrypted backup from **Settings → Backup** before every upgrade: schema migrations only run forward, and the backup is the way back. Installing the new package then does the rest:
1. Keeps a copy of `/etc/ucm/ucm.env` (DEB: under `/var/lib/ucm/backups/`)
2. Builds the new Python environment beside the running service, which keeps serving during the build (about 5 minutes with `UCM_FIPS_BUILD=1`), then stops it only to switch environments; a failed or interrupted build leaves the previous environment in place (since v2.247; from v2.242 the service was stopped for the whole build)
3. Migrates the database schema at startup
4. Preserves all certificates and configuration

An `/etc/ucm/ucm.env` written before the first install is completed with the missing secrets and defaults, without changing any value already there (since v2.241). The in-app updater picks the package matching the host (Debian, Fedora or EL9 RPM).

```bash
# Debian/Ubuntu
sudo dpkg -i ucm_${UCM_VERSION}_all.deb

# Fedora
sudo dnf install ./ucm-${UCM_VERSION}-1.fc43.noarch.rpm

# RHEL, AlmaLinux, Rocky Linux 9
sudo dnf install ./ucm-el9-${UCM_VERSION}-1.el9.noarch.rpm
```

### What Gets Migrated
- ✅ All certificates and CAs
- ✅ User accounts and passwords
- ✅ ACME accounts and orders
- ✅ Audit logs
- ✅ System configuration

---

## Post-Installation

### 1. Change Admin Password
The first login with `admin` / `changeme123` asks for a new password before anything else. To change it later, open **My Account** from the user menu.

### 2. Configure HTTPS Certificate
By default, UCM generates a self-signed certificate. To use your own:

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

### Database locked
```bash
sudo systemctl restart ucm
```

Never delete `/opt/ucm/data/ucm.db-journal`: it holds the rollback data of an interrupted write, which SQLite replays the next time the database opens. Removing it can leave the database corrupted. See [Troubleshooting](Troubleshooting) for the causes and the PostgreSQL option.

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
- [API Reference](API-Reference) - REST API reference

---

**Last Updated**: 2026-10-19  
**Version**: 2.243
