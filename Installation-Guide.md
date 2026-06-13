# Installation Guide - UCM v2.142

Complete installation guide for Ultimate Certificate Manager on various platforms.

---

## 📋 System Requirements

### Minimum Requirements
- **OS**: Debian 11+, Ubuntu 20.04+, RHEL/Rocky/Alma 9+, Fedora 38+
- **Python**: 3.10+ (3.13 compatible)
- **Node.js**: 18+ (build only)
- **Platforms**: Linux (Debian/Ubuntu, RHEL/Fedora, Docker)
- **RAM**: 1 GB minimum, 2 GB recommended
- **Disk**: 500 MB for application + space for certificates
- **Network**: Port 8443 (HTTPS), Port 8080 (HTTP — CDP/OCSP protocol endpoints)

### Recommended Requirements
- **OS**: Ubuntu 22.04 LTS, Debian 12, Rocky Linux 9, or Fedora 43
- **RAM**: 4 GB
- **Disk**: 10 GB SSD
- **CPU**: 2 cores

---

## 🚀 Installation Methods

### Method 1: DEB Package (Debian/Ubuntu) ✅ Recommended

```bash
# Download v2.107
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v2.170/ucm_2.170_all.deb

# Install dependencies
sudo apt install -y python3-venv python3-pip

# Install UCM
sudo dpkg -i ucm_2.142_all.deb

# Verify
sudo systemctl status ucm
```

Access at: `https://YOUR_SERVER:8443`

---

### Method 2: RPM Package (RHEL/Rocky/Fedora) ✅ Tested

```bash
# Download v2.107
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v2.170/ucm-2.170-1.fc43.noarch.rpm

# Install
sudo dnf install ./ucm-2.142-1.fc43.noarch.rpm

# Verify
sudo systemctl status ucm
```

Access at: `https://YOUR_SERVER:8443`

---

### Method 3: Docker 🐳

```bash
# Pull image
docker pull neyslim/ultimate-ca-manager:2.142

# Or from GitHub Container Registry
# docker pull ghcr.io/neyslim/ultimate-ca-manager:2.142

# Run
docker run -d \
  --name ucm \
  -p 8443:8443 \
  -p 8080:8080 \
  -v ucm-data:/opt/ucm/data \
  neyslim/ultimate-ca-manager:2.107
```

**Docker Compose:**
```yaml
version: '3.8'
services:
  ucm:
    image: neyslim/ultimate-ca-manager:2.107
    container_name: ucm
    ports:
      - "8443:8443"   # HTTPS (Web UI + API)
      - "8080:8080"   # HTTP (CDP/OCSP protocol endpoints)
    volumes:
      - ./data:/opt/ucm/data
    environment:
      - UCM_FQDN=ucm.example.com
    restart: unless-stopped
```

---

## 🔐 Default Credentials

After installation, login with:
- **Username**: `admin`
- **Password**: `changeme123`

⚠️ **You will be forced to change the password on first login for security.**

---

## 🔒 Filesystem permissions (since v2.142)

UCM enforces strict permissions on its **session directory** at boot. If the directory has any group or world bits set, the application **refuses to start** with:

```
RuntimeError: Refusing to boot: session dir <path> has perms 0o755, expected 0o700
```

The default session directory is:

| Install method | Path |
|----------------|------|
| DEB / RPM (systemd) | `/var/lib/ucm/sessions/` |
| Source / `/opt/ucm` | `/opt/ucm/data/sessions/` |
| Docker | `/app/data/sessions/` (inside container) |

The DEB / RPM post-install scripts and the Docker entrypoint already set `0o700` and the correct ownership. **Manual installs** (or after a `cp -r` migration that lost permissions) must run:

```bash
sudo chown -R ucm:ucm /var/lib/ucm/sessions
sudo chmod 0700 /var/lib/ucm/sessions
sudo systemctl restart ucm
```

The same check is recommended for any directory holding TLS keys or HSM PINs (`/etc/ucm/`, `/var/lib/ucm/keys/`).

---

## 📁 File Locations (v2.107)

| Component | Path |
|-----------|------|
| Application | `/opt/ucm/` |
| Backend | `/opt/ucm/backend/` |
| Frontend | `/opt/ucm/frontend/` |
| Data | `/opt/ucm/data/` |
| Database | `/opt/ucm/data/ucm.db` |
| Config | `/etc/ucm/ucm.env` |
| Logs | `/var/log/ucm/` |
| Service | `/etc/systemd/system/ucm.service` |

---

## 📊 Service Management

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

## ⬆️ Upgrading from Previous Versions

Upgrades are **automatic**! The installer:
1. Creates a backup in `/opt/ucm/data/backups/`
2. Migrates database schema
3. Preserves all certificates and configuration

```bash
# Debian/Ubuntu
sudo dpkg -i ucm_2.142_all.deb

# RHEL/Rocky/Fedora
sudo dnf install ./ucm-2.142-1.fc43.noarch.rpm
```

### What Gets Migrated
- ✅ All certificates and CAs
- ✅ User accounts and passwords
- ✅ ACME accounts and orders
- ✅ Audit logs
- ✅ System configuration

---

## 🔧 Post-Installation

### 1. Change Admin Password
1. Login at `https://YOUR_SERVER:8443`
2. Go to **Settings** → **Users**
3. Change admin password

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

**UFW (Ubuntu/Debian):**
```bash
sudo ufw allow 8443/tcp
sudo ufw allow 8080/tcp   # CDP/OCSP protocol endpoints
```

**firewalld (RHEL/Fedora):**
```bash
sudo firewall-cmd --permanent --add-port=8443/tcp
sudo firewall-cmd --permanent --add-port=8080/tcp   # CDP/OCSP protocol endpoints
sudo firewall-cmd --reload
```

---

## 🐛 Troubleshooting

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
sudo systemctl stop ucm
sudo rm -f /opt/ucm/data/ucm.db-journal
sudo systemctl start ucm
```

### Check venv
```bash
# Verify Python environment
/opt/ucm/venv/bin/python --version
/opt/ucm/venv/bin/pip list | grep -E "flask|gunicorn"
```

---

## 🗑️ Uninstallation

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

**Remove data (optional):**
```bash
sudo rm -rf /opt/ucm /etc/ucm /var/log/ucm
```

---

## 📚 Next Steps

- [Quick Start](Quick-Start) - First steps with UCM
- [CA Management](CA-Management) - Create your first CA
- [Configuration](Configuration) - Customize settings
- [API Documentation](API-Documentation) - REST API reference

---

**Last Updated**: 2025-07-27  
**Version**: 2.107
