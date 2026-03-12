# Building from Source

This guide covers building Ultimate Certificate Manager v2.50 from source code.

## Prerequisites

### System Requirements

**Operating Systems:**
- Ubuntu 20.04/22.04/24.04 LTS
- Debian 11/12
- Rocky Linux 8/9
- AlmaLinux 8/9
- macOS 12+ (development only)

**Hardware:**
- CPU: 1+ cores
- RAM: 512 MB minimum, 1 GB recommended
- Disk: 500 MB for application + space for certificates

### Required Software

**Core Dependencies:**
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y \
  python3 \
  python3-pip \
  python3-venv \
  git \
  build-essential \
  libssl-dev \
  libffi-dev \
  python3-dev

# Rocky Linux/AlmaLinux
sudo dnf install -y \
  python3 \
  python3-pip \
  python3-virtualenv \
  git \
  gcc \
  openssl-devel \
  libffi-devel \
  python3-devel
```

**Python Version:**
- Python 3.10+ required

**Node.js (for frontend):**
```bash
# Node.js 18+ and npm required for frontend build
# Ubuntu/Debian
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo bash -
sudo apt install -y nodejs

# Rocky Linux/AlmaLinux
curl -fsSL https://rpm.nodesource.com/setup_18.x | sudo bash -
sudo dnf install -y nodejs
```

**Verify Installation:**
```bash
python3 --version  # Should be 3.10+
pip3 --version
node --version     # Should be 18+
npm --version
git --version
```

## Clone Repository

### From GitHub

```bash
# Clone main branch
git clone https://github.com/fabriziosalmi/ultimate-ca-manager.git
cd ultimate-ca-manager

# Or clone specific version
git clone --branch v2.50 https://github.com/fabriziosalmi/ultimate-ca-manager.git
cd ultimate-ca-manager
```

### From Git Archive

```bash
# Download release tarball
wget https://github.com/fabriziosalmi/ultimate-ca-manager/archive/refs/tags/v2.50.tar.gz

# Extract
tar -xzf v2.50.tar.gz
cd ultimate-ca-manager-2.50
```

## Build Process

### 1. Create Virtual Environment

```bash
# Create venv
python3 -m venv venv

# Activate venv
source venv/bin/activate  # Linux/macOS
# or
venv\Scripts\activate  # Windows
```

### 2. Install Backend Dependencies

```bash
# Upgrade pip
pip install --upgrade pip

# Install requirements
pip install -r requirements.txt

# Verify installation
pip list
```

### 3. Build Frontend

```bash
cd frontend
npm install
npm run build
cd ..
```

The frontend is built with Vite and outputs to `frontend/dist/`.

### 4. Initialize Database

The database (SQLite) is automatically initialized on first startup. Migrations in `backend/migrations/` run automatically.

```bash
# Data directory
mkdir -p /opt/ucm/data

# Database will be created at /opt/ucm/data/ucm.db
```

### 5. Start UCM

UCM uses Gunicorn as the application server:

```bash
cd backend
gunicorn --bind 0.0.0.0:8443 \
  --certfile /opt/ucm/ssl/server.crt \
  --keyfile /opt/ucm/ssl/server.key \
  "app:create_app()"
```

## Development Build

### Run Development Server

```bash
# Activate venv
source venv/bin/activate

# Build frontend
cd frontend && npm install && npm run build && cd ..

# Run with Gunicorn (HTTPS on port 8443)
cd backend
gunicorn --bind 0.0.0.0:8443 \
  --certfile /opt/ucm/ssl/server.crt \
  --keyfile /opt/ucm/ssl/server.key \
  --reload \
  "app:create_app()"
```

**Access Application:**
```
https://localhost:8443
# Or: https://your-server-fqdn:8443
```

### Development Configuration

**Create `/etc/ucm/ucm.env`:**
```bash
cat > /etc/ucm/ucm.env << 'EOF'
SECRET_KEY=dev-secret-key-change-in-production
LOG_LEVEL=DEBUG
UCM_HTTPS_PORT=8443
EOF
```

## Production Build

### 1. Install Production Server

```bash
# Gunicorn already in requirements.txt
pip install gunicorn

# Verify
gunicorn --version
```

### 2. Production Configuration

**Configure `/etc/ucm/ucm.env`:**
```bash
SECRET_KEY=your-secure-random-key
LOG_LEVEL=INFO
UCM_HTTPS_PORT=8443
```

UCM uses session-based authentication (not JWT). Configuration is managed via `/etc/ucm/ucm.env`.

### 3. Create Installation Package

**Directory Structure:**
```bash
mkdir -p /opt/ucm
cp -r * /opt/ucm/
cd /opt/ucm

# Set permissions
chmod 755 /opt/ucm
chmod -R 644 /opt/ucm/*
chmod 755 /opt/ucm/venv/bin/*
```

### 4. Create Systemd Service

**Create `/etc/systemd/system/ucm.service`:**
```ini
[Unit]
Description=Ultimate Certificate Manager
After=network.target

[Service]
Type=notify
User=ucm
Group=ucm
WorkingDirectory=/opt/ucm
Environment="PATH=/opt/ucm/venv/bin"
ExecStart=/opt/ucm/venv/bin/gunicorn \
    --workers 4 \
    --bind 0.0.0.0:8443 \
    --certfile /opt/ucm/instance/server.crt \
    --keyfile /opt/ucm/instance/server.key \
    --access-logfile /opt/ucm/logs/access.log \
    --error-logfile /opt/ucm/logs/error.log \
    --log-level info \
    "app:create_app()"
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Enable and Start:**
```bash
# Create ucm user
sudo useradd -r -s /bin/false ucm
sudo chown -R ucm:ucm /opt/ucm

# Enable service
sudo systemctl daemon-reload
sudo systemctl enable ucm
sudo systemctl start ucm

# Check status
sudo systemctl status ucm
```

## Building Packages

### Debian/Ubuntu Package

**Install Build Tools:**
```bash
sudo apt install -y devscripts debhelper dh-python
```

**Build Package:**
```bash
# Prepare build environment
cd ultimate-ca-manager
dpkg-buildpackage -us -uc

# Package will be created in parent directory
ls -l ../ucm_*.deb
```

**Manual Build:**
```bash
# Create package structure
mkdir -p ucm_2.50/DEBIAN
mkdir -p ucm_2.50/opt/ucm
mkdir -p ucm_2.50/etc/systemd/system

# Copy files
cp -r * ucm_2.50/opt/ucm/
cp packaging/debian/ucm.service ucm_2.50/etc/systemd/system/

# Create control file
cat > ucm_2.50/DEBIAN/control << 'EOF'
Package: ucm
Version: 2.50
Architecture: all
Maintainer: Your Name <you@example.com>
Depends: python3 (>= 3.10), python3-pip, python3-venv
Description: Ultimate Certificate Manager - Enterprise Certificate Authority
 Complete CA management solution with ACME, SCEP, WebAuthn, and more.
EOF

# Create postinst script
cat > ucm_2.50/DEBIAN/postinst << 'EOF'
#!/bin/bash
set -e

# Create user
useradd -r -s /bin/false ucm || true

# Setup venv
cd /opt/ucm
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt

# Set permissions
chown -R ucm:ucm /opt/ucm

# Enable service
systemctl daemon-reload
systemctl enable ucm

echo "UCM installed. Run 'sudo systemctl start ucm' to start."
EOF

chmod 755 ucm_2.50/DEBIAN/postinst

# Build package
dpkg-deb --build ucm_2.50

# Install
sudo dpkg -i ucm_2.50.deb
```

### RPM Package (Red Hat/Rocky/Alma)

**Install Build Tools:**
```bash
sudo dnf install -y rpm-build rpmdevtools
```

**Create RPM Structure:**
```bash
# Setup build environment
rpmdev-setuptree

# Copy files
cp ultimate-ca-manager-2.50.tar.gz ~/rpmbuild/SOURCES/
cp packaging/rpm/ucm.spec ~/rpmbuild/SPECS/

# Build
cd ~/rpmbuild
rpmbuild -ba SPECS/ucm.spec

# Package location
ls -l ~/rpmbuild/RPMS/noarch/ucm-*.rpm
```

### Docker Image

**Build Image:**
```bash
# Build
docker build -t ucm:2.50 .

# Tag
docker tag ucm:2.50 ghcr.io/fabriziosalmi/ucm:2.50
docker tag ucm:2.50 ghcr.io/fabriziosalmi/ucm:latest

# Push (if authenticated)
docker push ghcr.io/fabriziosalmi/ucm:2.50
docker push ghcr.io/fabriziosalmi/ucm:latest
```

**Multi-arch Build:**
```bash
# Setup buildx
docker buildx create --use

# Build for multiple architectures
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t ghcr.io/fabriziosalmi/ucm:2.50 \
  --push .
```

## Testing Build

### Frontend Tests (Vitest)

```bash
cd frontend
npm test
```

### Backend Tests (pytest)

```bash
cd backend
pytest
```

### Pre-commit Hooks

Pre-commit hooks automatically run before each commit:
- **i18n sync** — validates all 9 locale files are in sync
- **Frontend tests** — runs Vitest test suite (~450 tests)
- **Backend tests** — runs pytest test suite (~1364 tests)

### Verify Installation

```bash
# Check health (HTTPS, port 8443)
curl -k https://localhost:8443/api/v2/health

# Check version
curl -k https://localhost:8443/api/v2/version
```

## Build Troubleshooting

### Common Issues

**Python Version Mismatch:**
```bash
# Check Python version (3.10+ required)
python3 --version

# Use specific version
python3.10 -m venv venv
```

**Missing Dependencies:**
```bash
# Ubuntu/Debian
sudo apt install -y python3-dev libssl-dev

# Rocky/Alma
sudo dnf install -y python3-devel openssl-devel
```

**Database Migration Errors:**
```bash
# Migrations run automatically at startup
# Check migration status in system_config table
# Logs: /var/log/ucm/ucm.log
```

**Permission Errors:**
```bash
# Fix ownership
sudo chown -R ucm:ucm /opt/ucm

# Fix permissions
chmod 700 /opt/ucm/instance
chmod 600 /opt/ucm/instance/*.key
```

## Build Optimization

### Reduce Package Size

```bash
# Remove development files
find . -type d -name __pycache__ -exec rm -rf {} +
find . -type f -name "*.pyc" -delete
rm -rf .git tests/ docs/

# Use --no-cache-dir for pip
pip install --no-cache-dir -r requirements.txt
```

### Compile Python

```bash
# Compile Python files
python3 -m compileall app/

# Use optimized mode
python3 -O -m compileall app/
```

## Continuous Integration

### GitHub Actions

**`.github/workflows/build.yml`:**
```yaml
name: Build UCM

on:
  push:
    tags:
      - 'v*'

jobs:
  build-deb:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install backend dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
      
      - name: Install frontend dependencies
        run: cd frontend && npm install
      
      - name: Run backend tests
        run: cd backend && pytest
      
      - name: Run frontend tests
        run: cd frontend && npm test
      
      - name: Build package
        run: dpkg-buildpackage -us -uc
      
      - name: Upload artifact
        uses: actions/upload-artifact@v3
        with:
          name: debian-package
          path: ../ucm_*.deb
```

## See Also

- [Configuration](Configuration.md) - Configuration options
- [Architecture](Architecture.md) - System architecture
- [Contributing](Contributing.md) - Development guidelines
- [Docker Quick Start](../DOCKER_QUICKSTART.md) - Docker deployment
