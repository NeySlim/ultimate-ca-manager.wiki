# Configuration

**Version:** 1.8.2

Quick guide to UCM configuration options.

## Environment Variables

Main configuration in `.env` file (Docker) or system environment (native).

### Core Settings
```bash
BASE_DIR=/opt/ucm              # Installation directory
DATA_DIR=/opt/ucm/data         # Data storage
FQDN=ucm.example.com           # Server FQDN
HTTPS_PORT=8443                # HTTPS port
HTTP_PORT=8080                 # HTTP port (redirects to HTTPS)
```

### Database
```bash
SQLALCHEMY_DATABASE_URI=sqlite:///data/ucm.db
```

### Security
```bash
SECRET_KEY=your-secret-key           # Flask sessions
JWT_SECRET_KEY=your-jwt-secret       # API tokens
SESSION_TIMEOUT=3600                 # 1 hour
```

### Features
```bash
SCEP_ENABLED=true
ACME_ENABLED=true
OCSP_ENABLED=true
CRL_AUTO_REGEN=true
EMAIL_NOTIFICATIONS=true
```

### CORS / Reverse Proxy
```bash
# Add extra allowed origins for reverse proxy access (comma-separated)
# Required for WebSocket (real-time updates) to work through a proxy
CORS_EXTRA_ORIGINS=https://pki.example.com,https://ucm.internal.corp

# Rate limiting (disable if reverse proxy handles it)
RATE_LIMIT_ENABLED=true
RATE_LIMIT_WHITELIST=127.0.0.1,::1,10.0.0.1
```

> If users access UCM via a reverse proxy URL (e.g., `https://pki.example.com`), that origin **must** be listed in `CORS_EXTRA_ORIGINS`. Otherwise, WebSocket connections will be blocked by CORS.
> See [FAQ — UCM behind a reverse proxy](FAQ#ucm-behind-a-reverse-proxy) for full nginx configuration.

See [System-Config](System-Config) for web UI configuration.
