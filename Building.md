# Building from Source

This guide covers building Ultimate Certificate Manager from source code.

## Prerequisites

### System Requirements

**Operating Systems:**
- Any system with Python 3.12+ and Node.js 20.19+ or 22.12+ (for example Ubuntu 24.04, Debian 13, Fedora 43, RHEL/Rocky/Alma 9 with `python3.12`, RHEL/Rocky/Alma 10); the project's CI and the Docker image run Python 3.13
- The packages built here install on the platforms listed in the [Installation Guide](Installation-Guide)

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

# Rocky Linux/AlmaLinux 9 (the system python3 is 3.9: use python3.12)
sudo dnf install -y \
  python3.12 \
  python3.12-pip \
  python3.12-devel \
  git \
  gcc \
  openssl-devel \
  libffi-devel
```

**Python Version:**
- Python 3.12+ required

**Node.js (for frontend):**
```bash
# Node.js 20.19+ or 22.12+ and npm required for frontend build
# Ubuntu/Debian
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo bash -
sudo apt install -y nodejs

# Rocky Linux/AlmaLinux
curl -fsSL https://rpm.nodesource.com/setup_22.x | sudo bash -
sudo dnf install -y nodejs
```

**Verify Installation:**
```bash
python3 --version  # Should be 3.12+
pip3 --version
node --version     # Should be 20.19+ or 22.12+
npm --version
git --version
```

## Clone Repository

### From GitHub

```bash
# Clone main branch
git clone https://github.com/NeySlim/ultimate-ca-manager.git
cd ultimate-ca-manager

# Or clone a specific release (latest: https://github.com/NeySlim/ultimate-ca-manager/releases/latest)
git clone --branch v3.11 https://github.com/NeySlim/ultimate-ca-manager.git
cd ultimate-ca-manager
```

### From Git Archive

```bash
# Download release tarball
wget https://github.com/NeySlim/ultimate-ca-manager/archive/refs/tags/v3.11.tar.gz

# Extract
tar -xzf v3.11.tar.gz
cd ultimate-ca-manager-3.11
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
pip install -r backend/requirements.txt

# Verify installation
pip list
```

### 3. Build Frontend

```bash
cd frontend
npm ci
npm run build
cd ..
```

The frontend is built with Vite and outputs to `frontend/dist/`.

### 4. Initialize Database

The database (SQLite) is automatically initialized on first startup, in WAL mode. Migrations in `backend/migrations/` run automatically. The first start also creates the `admin` account: with neither `INITIAL_ADMIN_PASSWORD_FILE` nor `INITIAL_ADMIN_PASSWORD` set, its password is generated into `initial-admin-password` in the data directory and must be changed at first login (there is no default password).

The data directory is `DATA_DIR`: `/opt/ucm/data` under the DEB, the RPM and the Docker image, `data/` at the repository root for a source checkout that sets nothing. The database is `ucm.db` in that directory.

### 5. Start UCM

UCM uses Gunicorn as the application server, driven by the bundled `backend/gunicorn_config.py` (binds `0.0.0.0:8443`, or the address in `HOST` such as `::` for dual stack, single gevent WebSocket worker, TLS cert/key from `$DATA_DIR/https_cert.pem` / `https_key.pem`, `DATA_DIR` defaulting to `/opt/ucm/data` here, or the `HTTPS_CERT_PATH` / `HTTPS_KEY_PATH` environment variables). `SECRET_KEY` must be set (in `/etc/ucm/ucm.env` or `.env` at the repository root):

```bash
export DATA_DIR=/opt/ucm/data
cd backend
gunicorn -c gunicorn_config.py wsgi:app
```

## Development Build

### Run Development Server

```bash
# Activate venv
source venv/bin/activate

# Build frontend
cd frontend && npm install && npm run build && cd ..

# Run the development server (HTTPS on port 8443, data in data/ at the repository root)
cd backend
python app.py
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
HTTPS_PORT=8443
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
HTTPS_PORT=8443
```

UCM uses session-based authentication (not JWT). Configuration is managed via `/etc/ucm/ucm.env`.

### 3. Install

For a production host, build and install the DEB or RPM package (below) rather than copying files by hand. The package creates the `ucm` user, the virtual environment in `/opt/ucm/venv`, `/etc/ucm/ucm.env` with generated secrets, and the hardened systemd unit (`packaging/systemd/ucm.service`, one unit for both packages, installed in `/lib/systemd/system` or `/usr/lib/systemd/system`).

> **Note:** the worker count is fixed to `workers = 1` in `gunicorn_config.py`: a single gevent worker is required for WebSocket broadcast across browser tabs. Do not override it with `--workers`. To run several instances, use the HA mode instead (`UCM_HA=1`, see [High Availability](High-Availability)).

## Building Packages

### Debian/Ubuntu Package

`packaging/scripts/build-deb.sh` reads the version from `VERSION`, generates the changelog and runs `dpkg-buildpackage` on `packaging/debian`, the same packaging the release pipeline uses. The frontend must be built first.

```bash
sudo apt install -y dpkg-dev debhelper dh-python
(cd frontend && npm ci && npm run build)
./packaging/scripts/build-deb.sh

# Package is created in the parent directory
ls -l ../ucm_*_all.deb
```

### RPM Package (Fedora, RHEL/Rocky/Alma 9 and 10)

`packaging/scripts/build-rpm.sh` builds from `packaging/rpm/ucm.spec` (version from `VERSION`, or as first argument). Built on Fedora it gives the `fc43` package; built on an EL9 host it gives the `el9` package, which depends on `python3.12`; built on an EL10 host it gives the `el10` package, which depends on the system `python3` (3.12).

```bash
sudo dnf install -y rpm-build
(cd frontend && npm ci && npm run build)
./packaging/scripts/build-rpm.sh

ls -l ~/rpmbuild/RPMS/noarch/ucm-*.rpm
```

### Docker Image

**Build Image:**

The `Dockerfile` copies the prebuilt `frontend/dist/`, so build the frontend first (step 3 above). It also needs BuildKit, for the standard image as for the FIPS one: its `RUN --mount` steps are refused by the legacy builder ("the --mount option requires BuildKit"). Docker uses BuildKit when its buildx plugin is installed (`docker buildx version`).

```bash
# Build the frontend, then the image
(cd frontend && npm ci && npm run build)
docker build -t ucm:local .
```

**Multi-arch Build:**
```bash
# Setup buildx
docker buildx create --use

# Build for multiple architectures
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t registry.example.com/ucm:local \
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

The pre-commit hook (`scripts/pre-commit`, installed by hand into `.git/hooks`) runs before each commit:
- **i18n sync**: validates that the 10 locale files are in sync
- **Frontend tests**: runs the Vitest tests of the touched modules
- **Backend tests**: runs the pytest tests of the touched modules

### Verify Installation

```bash
# Check health and version (HTTPS, port 8443)
curl -k https://localhost:8443/api/v2/health

# Readiness and liveness, as load balancers and Kubernetes probe them
curl -k https://localhost:8443/health/ready
curl -k https://localhost:8443/health/live
```

## Build Troubleshooting

### Common Issues

**Python Version Mismatch:**
```bash
# Check Python version (3.12+ required)
python3 --version

# Use specific version
python3.12 -m venv venv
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
# Applied migrations are listed in the _migrations table
# Logs: /var/log/ucm/ucm.log
```

**Permission Errors:**
```bash
# Fix ownership of the data directory
sudo chown -R ucm:ucm /opt/ucm/data
```

## Build Optimization

### Reduce Package Size

```bash
# Remove development files
find . -type d -name __pycache__ -exec rm -rf {} +
find . -type f -name "*.pyc" -delete
rm -rf .git tests/ docs/

# Use --no-cache-dir for pip
pip install --no-cache-dir -r backend/requirements.txt
```

### Compile Python

```bash
# Compile Python files
python3 -m compileall backend/

# Use optimized mode
python3 -O -m compileall backend/
```

## Continuous Integration

### GitHub Actions

The project's own pipelines are in `.github/workflows/`: `tests.yml` runs the backend and frontend suites (on SQLite and PostgreSQL), the HA bench and the Helm chart checks; `build-release.yml` builds, on a release tag, the DEB, the three RPMs (Fedora 43, AlmaLinux 9 and AlmaLinux 10 containers), the multi-arch standard and FIPS Docker images, a CycloneDX SBOM per deliverable and the Helm chart. Use them as the reference for a CI of your own. The SBOM format is described in [docs/SBOM.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/SBOM.md).

## See Also

- [Configuration](Configuration) - Configuration options
- [Architecture](Architecture) - System architecture
- [Contributing](Contributing) - Development guidelines
- [Installation Guide](Installation-Guide) - Docker deployment
