# Installation Guide - UCM v1.6.0

Complete installation guide for Ultimate CA Manager on various platforms.

---

## 📋 System Requirements

### Minimum Requirements
- **OS**: Debian 11+, Ubuntu 20.04+, RHEL/CentOS 8+, Fedora 35+
- **Python**: 3.11 or higher
- **RAM**: 1 GB minimum, 2 GB recommended
- **Disk**: 500 MB for application + space for certificates
- **Network**: Port 8443 (HTTPS), optional ports for SCEP/OCSP

### Recommended Requirements
- **OS**: Ubuntu 22.04 LTS or Debian 12
- **Python**: 3.11+
- **RAM**: 4 GB
- **Disk**: 10 GB SSD
- **CPU**: 2 cores

---

## 🚀 Installation Methods

### Method 1: DEB Package (Debian/Ubuntu)

**Step 1: Download the package**
```bash
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v1.6.0/ucm_1.6.0_all.deb
```

**Step 2: Verify checksums (optional but recommended)**
```bash
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v1.6.0/ucm_1.6.0_all.deb.sha256
sha256sum -c ucm_1.6.0_all.deb.sha256
```

**Step 3: Install**
```bash
sudo dpkg -i ucm_1.6.0_all.deb
```

**Step 4: Verify installation**
```bash
sudo systemctl status ucm
```

The service should be active and running. Access UCM at: `https://YOUR_SERVER_IP:8443`

---

### Method 2: RPM Package (RHEL/CentOS/Fedora)

**Step 1: Download the package**
```bash
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v1.6.0/ucm-1.6.0-1.noarch.rpm
```

**Step 2: Verify checksums (optional but recommended)**
```bash
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v1.6.0/ucm-1.6.0-1.noarch.rpm.sha256
sha256sum -c ucm-1.6.0-1.noarch.rpm.sha256
```

**Step 3: Install**
```bash
sudo rpm -ivh ucm-1.6.0-1.noarch.rpm
```

**Step 4: Verify installation**
```bash
sudo systemctl status ucm
```

---

### Method 3: Manual Installation (All Linux)

**Step 1: Install dependencies**

*Debian/Ubuntu:*
```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv nginx git
```

*RHEL/CentOS/Fedora:*
```bash
sudo dnf install -y python3 python3-pip nginx git
```

**Step 2: Clone repository**
```bash
cd /opt
sudo git clone -b v1.6.0 https://github.com/NeySlim/ultimate-ca-manager.git ucm
cd ucm
```

**Step 3: Run installer**
```bash
sudo ./install.sh
```

The installer will:
- Create `ucm` system user
- Set up Python virtual environment
- Install Python dependencies
- Configure systemd service
- Generate self-signed HTTPS certificate
- Start the service

**Step 4: Verify**
```bash
sudo systemctl status ucm
```

---

## 🔧 Post-Installation Configuration

### 1. First Login

Access UCM at: `https://YOUR_SERVER_IP:8443`

**Default credentials:**
- Username: `admin`
- Password: `admin`

⚠️ **Important**: Change the default password immediately after first login!

### 2. Change Admin Password

1. Log in with default credentials
2. Go to **Settings** → **Users**
3. Click on `admin` user
4. Click **Change Password**
5. Enter new strong password

### 3. Configure Environment

Edit `/opt/ucm/.env`:
```bash
sudo nano /opt/ucm/.env
```

Key settings:
```bash
# Application
SECRET_KEY=your-secret-key-here
FLASK_ENV=production

# Security
SESSION_COOKIE_SECURE=True
SESSION_COOKIE_HTTPONLY=True

# Database
DATABASE_PATH=/opt/ucm/data/ucm.db

# HTTPS
HTTPS_PORT=8443
HTTPS_CERT=/opt/ucm/data/https_cert.pem
HTTPS_KEY=/opt/ucm/data/https_key.pem
```

After changes:
```bash
sudo systemctl restart ucm
```

### 4. Firewall Configuration

**UFW (Ubuntu/Debian):**
```bash
sudo ufw allow 8443/tcp
sudo ufw reload
```

**firewalld (RHEL/CentOS/Fedora):**
```bash
sudo firewall-cmd --permanent --add-port=8443/tcp
sudo firewall-cmd --reload
```

**iptables:**
```bash
sudo iptables -A INPUT -p tcp --dport 8443 -j ACCEPT
sudo iptables-save | sudo tee /etc/iptables/rules.v4
```

---

## 🔄 Upgrading from Previous Versions

### From 1.5.x or earlier

**Step 1: Backup**
```bash
sudo systemctl stop ucm
sudo cp -r /opt/ucm/data /opt/ucm/data.backup-$(date +%Y%m%d)
```

**Step 2: Install new version**

*DEB (Debian/Ubuntu):*
```bash
sudo dpkg -i ucm_1.6.0_all.deb
```

*RPM (RHEL/CentOS):*
```bash
sudo rpm -Uvh ucm-1.6.0-1.noarch.rpm
```

**Step 3: Verify**
```bash
sudo systemctl status ucm
journalctl -u ucm -n 50
```

Your data is preserved automatically during upgrade!

---

## 🗑️ Uninstallation

**DEB (Debian/Ubuntu):**
```bash
sudo systemctl stop ucm
sudo dpkg -r ucm
```

**RPM (RHEL/CentOS):**
```bash
sudo systemctl stop ucm
sudo rpm -e ucm
```

**Manual Installation:**
```bash
cd /opt/ucm
sudo ./uninstall.sh
```

**To also remove data:**
```bash
sudo rm -rf /opt/ucm
```

---

## 🐛 Troubleshooting

### Service won't start

**Check logs:**
```bash
sudo journalctl -u ucm -n 100 --no-pager
```

**Common issues:**
1. Port 8443 already in use
   ```bash
   sudo netstat -tlnp | grep 8443
   ```

2. Permission issues
   ```bash
   sudo chown -R ucm:ucm /opt/ucm
   ```

3. Python dependencies
   ```bash
   cd /opt/ucm
   source venv/bin/activate
   pip install -r backend/requirements.txt
   ```

### Can't access web interface

1. Check firewall (see Firewall Configuration above)
2. Verify service is running: `sudo systemctl status ucm`
3. Check HTTPS certificate: `ls -la /opt/ucm/data/https_*`

### Database issues

**Reinitialize database (⚠️ destroys all data!):**
```bash
sudo systemctl stop ucm
sudo rm /opt/ucm/data/ucm.db
sudo -u ucm /opt/ucm/venv/bin/python /opt/ucm/backend/init_db.py
sudo systemctl start ucm
```

---

## 📚 Next Steps

After installation:
1. ✅ [Quick Start Guide](Quick-Start) - Create your first CA
2. ✅ [User Manual](User-Manual) - Complete feature documentation
3. ✅ [API Reference](API-Reference) - REST API documentation
4. ✅ [Security Best Practices](Security-Best-Practices) - Harden your installation

---

## 💬 Support

- 📖 [Documentation Wiki](Home)
- 🐛 [Report Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
- 💬 [GitHub Discussions](https://github.com/NeySlim/ultimate-ca-manager/discussions)

---

**Last Updated:** January 5, 2026  
**Version:** 1.6.0
