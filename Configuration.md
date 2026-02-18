# Configuration

**Version:** 2.1.0

Quick guide to UCM configuration options.

## Configuration File

DEB/RPM installations store configuration in `/etc/ucm/ucm.env`. Docker uses environment variables.

```bash
# /etc/ucm/ucm.env (auto-generated on install)
DATABASE_PATH=/opt/ucm/data/ucm.db
DATA_DIR=/opt/ucm/data
HTTPS_PORT=8443
LOG_LEVEL=INFO

# Security (auto-generated - keep secret)
SECRET_KEY=<random-hex>
JWT_SECRET_KEY=<random-hex>
INITIAL_ADMIN_PASSWORD=changeme123
```

## Environment Variables

### Core Settings
```bash
DATABASE_PATH=/opt/ucm/data/ucm.db  # SQLite database path
DATA_DIR=/opt/ucm/data              # Data storage
HTTPS_PORT=8443                     # HTTPS port
LOG_LEVEL=INFO                      # Logging level
```

### Security
```bash
SECRET_KEY=<random>                  # Flask session encryption (auto-generated)
JWT_SECRET_KEY=<random>              # API token signing (auto-generated)
INITIAL_ADMIN_PASSWORD=changeme123   # Initial admin password (first install only)
INITIAL_ADMIN_USERNAME=admin         # Initial admin username
INITIAL_ADMIN_EMAIL=admin@localhost  # Initial admin email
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

---

## Email & Notifications

### SMTP Setup

Configure email delivery under **Settings → Email**:

| Setting | Description |
|---------|-------------|
| SMTP Host | Mail server hostname |
| SMTP Port | Mail server port (25, 465, 587) |
| Encryption | None, STARTTLS, or SSL/TLS |
| Username / Password | SMTP authentication credentials |
| From Address | Sender email for all notifications |
| Content Type | HTML, Plain Text, or Both |
| Alert Recipients | Email addresses for expiry alerts (tag input) |

Use the **Test** button to verify connectivity with a test email.

### Email Template Editor

Customize notification emails with the built-in split-pane editor:

1. Go to **Settings → Email → Email Template** and click **Edit Template**
2. A floating, resizable window opens with two tabs:
   - **HTML** — Full HTML source editor with live preview
   - **Plain Text** — Plain text version for non-HTML clients
3. Template variables: `{{title}}`, `{{content}}`, `{{datetime}}`, `{{instance_url}}`, `{{logo}}`, `{{title_color}}`
4. **Save** to apply, **Reset to Default** to restore the UCM default

### Expiry Alerts

Enable automatic certificate expiry notifications:
- Select warning thresholds: 90d, 60d, 30d, 14d, 7d, 3d, 1d
- **Check Now** runs an immediate scan
- Requires SMTP to be configured and at least one alert recipient
