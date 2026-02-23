# ACME Protocol Support

**Version:** 2.50  
**Status:** ✅ Production Ready  
**RFC:** [RFC 8555](https://datatracker.ietf.org/doc/html/rfc8555)

---

## Overview

UCM provides a **full ACME v2 server** implementation, making it compatible with all Let's Encrypt clients like certbot, acme.sh, and more. Run your own internal certificate authority with automated certificate issuance!

UCM also includes an integrated **Let's Encrypt client** with DNS-01 proxy support for requesting public certificates.

### What is ACME?

**Automatic Certificate Management Environment (ACME)** is a protocol for automating certificate issuance and renewal. It's the technology behind Let's Encrypt.

---

## Features

### ✅ Complete ACME v2 Implementation
- **Account Management** - Create, update, deactivate accounts
- **Order Processing** - Handle certificate requests
- **Challenge Validation** - HTTP-01 and DNS-01
- **Certificate Issuance** - Automated signing and delivery
- **Renewal Support** - Seamless certificate renewal
- **Multi-CA Support** - Per-domain CA selection

### 🔐 Challenge Types Supported

#### HTTP-01 Challenge
- Place a file at `http://domain/.well-known/acme-challenge/`
- Best for public-facing web servers
- Automatic validation

#### DNS-01 Challenge  
- Add a TXT record to DNS
- Works with wildcard certificates
- Supports multiple domains

---

## Architecture

UCM ACME is organized into two distinct sections:

### Let's Encrypt (ACME Client)

For requesting **public certificates** from Let's Encrypt:

| Tab | Description |
|-----|-------------|
| **Settings** | LE client configuration, proxy settings |
| **DNS Providers** | Configure DNS providers (Cloudflare, Route53, DuckDNS, OVH, inwx, BookMyName) for DNS-01 challenges |
| **Domains** | Map domains to DNS providers for automated validation |

### Local ACME (ACME Server)

For running your **own ACME server** with internal CAs:

| Tab | Description |
|-----|-------------|
| **Settings** | Server configuration, default CA, challenge settings |
| **Local Domains** | Map domains to specific CAs for multi-CA issuance |
| **Accounts** | Manage ACME client accounts |
| **History** | View order and certificate history |

---

## Multi-CA Support

### Overview

UCM supports issuing certificates from **multiple CAs** based on the requested domain. This allows you to use different CAs (root or intermediate) for different parts of your infrastructure.

### CA Resolution Order

When a certificate is requested, UCM determines which CA signs it:

1. **Local Domain Mapping** — Check `acme_local_domains` for a domain → CA mapping
2. **DNS Domain Mapping** — Check `acme_domains` for a domain-specific `issuing_ca_id`
3. **Global Default** — Use the default CA configured in ACME server settings
4. **First Available** — Fall back to the first CA with a private key

### Configuring Local Domain Mappings

1. Navigate to **ACME** → **Local Domains** tab
2. Click **+ Add Domain**
3. Enter the domain (e.g., `example.com`) — subdomains are matched automatically
4. Select the **Issuing CA** — only CAs with private keys are shown
5. Optionally enable **Auto-approve** for automatic certificate issuance

> **Note:** Both root CAs and intermediate CAs can sign certificates, as long as they have a private key.

### Example Setup

| Domain | Issuing CA | Notes |
|--------|-----------|-------|
| `internal.corp.com` | Corp Root CA | Internal services |
| `dev.corp.com` | Dev Intermediate CA | Development environment |
| `iot.corp.com` | IoT Root CA | IoT devices |

---

## Configuration

### Enable ACME Server

1. **Navigate to ACME** → **Settings** tab (under Local ACME)
2. **Enable ACME**
   ```
   ☑ Enable ACME Server
   Directory URL: https://your-ucm:8443/acme/directory
   ```
3. **Configure Defaults**
   - Default CA for ACME certificates
   - Challenge timeout (default: 300s)
   - Rate limiting (optional)

### ACME Directory URL

```
https://your-ucm-server:8443/acme/directory
```

This is the URL you'll use with ACME clients.

---

## Usage with Certbot

### Initial Setup

```bash
# Install certbot
sudo apt install certbot  # Debian/Ubuntu
sudo dnf install certbot  # RHEL/Rocky/Alma

# Set your UCM ACME directory
export ACME_DIR="https://ucm.example.com:8443/acme/directory"
```

### HTTP-01 Challenge

```bash
# Request a certificate
sudo certbot certonly \
  --standalone \
  --server $ACME_DIR \
  --preferred-challenges http \
  -d example.com \
  -d www.example.com \
  --email admin@example.com \
  --agree-tos \
  --no-eff-email
```

### DNS-01 Challenge (Wildcard)

```bash
# For wildcard certificates
sudo certbot certonly \
  --manual \
  --server $ACME_DIR \
  --preferred-challenges dns \
  -d "*.example.com" \
  -d example.com \
  --email admin@example.com \
  --agree-tos
```

### Auto-Renewal

```bash
# Test renewal
sudo certbot renew --dry-run --server $ACME_DIR

# Setup cron for auto-renewal
sudo crontab -e
# Add: 0 2 * * * /usr/bin/certbot renew --quiet --server https://ucm.example.com:8443/acme/directory
```

---

## Usage with acme.sh

### Installation

```bash
curl https://get.acme.sh | sh
source ~/.bashrc
```

### Request Certificate

```bash
# Set ACME server
export ACME_SERVER="https://ucm.example.com:8443/acme/directory"

# HTTP-01 validation
acme.sh --issue \
  --server $ACME_SERVER \
  -d example.com \
  -w /var/www/html

# DNS-01 validation (example with Cloudflare)
export CF_Token="your-cloudflare-token"
export CF_Account_ID="your-account-id"

acme.sh --issue \
  --server $ACME_SERVER \
  --dns dns_cf \
  -d example.com \
  -d "*.example.com"
```

### Auto-Renewal

```bash
# acme.sh sets up auto-renewal automatically
# Check with:
acme.sh --cron --server $ACME_SERVER
```

---

## Account Management

### View ACME Accounts

Navigate to: **ACME Accounts** page in UCM

Shows:
- Account ID
- Email address
- Status (active/deactivated)
- Created date
- Number of certificates

### Deactivate Account

```bash
# With certbot
certbot unregister --server $ACME_DIR

# Account remains in UCM but is marked inactive
```

---

## Certificate Orders

### View Orders

**ACME Orders** page shows:
- Order ID
- Domain(s) requested
- Status (pending, processing, valid, invalid)
- Challenges (pending, valid, invalid)
- Created/expires dates

### Order Lifecycle

```
1. New Order     → Client requests certificate
2. Pending       → Awaiting challenge validation
3. Processing    → UCM validates challenges
4. Valid         → Certificate issued
5. (or Invalid)  → Challenge failed
```

---

## Troubleshooting

### Certificate Request Failed

**Check order status in UCM:**
- Go to ACME Orders
- Find your order
- Check challenge status

**Common issues:**

1. **HTTP-01 challenge fails**
   ```
   - Ensure port 80 is accessible
   - Check firewall rules
   - Verify domain points to your server
   ```

2. **DNS-01 challenge fails**
   ```
   - Verify TXT record was created
   - Wait for DNS propagation (up to 5 minutes)
   - Check DNS with: dig _acme-challenge.example.com TXT
   ```

3. **Rate limiting**
   ```
   - UCM may have rate limits configured
   - Check System Settings → ACME
   - Contact admin to adjust limits
   ```

### Debug Mode

```bash
# Certbot verbose mode
sudo certbot certonly --server $ACME_DIR --verbose

# acme.sh debug mode
acme.sh --issue --server $ACME_SERVER -d example.com --debug 2
```

---

## Security Considerations

### HTTPS Required

- ACME server MUST use HTTPS
- Self-signed UCM certificates may need CA import:

```bash
# Import UCM CA certificate
sudo cp ucm-ca.pem /usr/local/share/ca-certificates/ucm-ca.crt
sudo update-ca-certificates

# Or with certbot --no-verify-ssl (NOT recommended for production)
```

### Account Authentication

- ACME accounts are authenticated via key pairs
- Private keys stored client-side
- UCM stores public keys only

### Challenge Security

- HTTP-01: Validates domain ownership via web server
- DNS-01: Validates domain ownership via DNS
- Both prevent unauthorized certificate issuance

---

## API Endpoints

### ACME Directory (RFC 8555)

```
GET /acme/directory
```

Returns ACME directory with endpoints for:
- newAccount
- newOrder  
- newNonce
- revokeCert

### Example Response

```json
{
  "newAccount": "https://ucm.example.com:8443/acme/new-account",
  "newOrder": "https://ucm.example.com:8443/acme/new-order",
  "newNonce": "https://ucm.example.com:8443/acme/new-nonce",
  "revokeCert": "https://ucm.example.com:8443/acme/revoke-cert"
}
```

### Management API (v2)

#### Local ACME Server Settings
```
GET    /api/v2/acme/settings          # Get server settings
PATCH  /api/v2/acme/settings          # Update server settings
```

#### Let's Encrypt Client Settings
```
GET    /api/v2/acme/client/settings   # Get client settings (includes proxy)
PATCH  /api/v2/acme/client/settings   # Update client settings
POST   /api/v2/acme/client/proxy/register    # Register proxy account
DELETE /api/v2/acme/client/proxy/unregister  # Unregister proxy account
```

#### ACME Accounts
```
GET    /api/v2/acme/accounts          # List accounts
GET    /api/v2/acme/accounts/:id      # Get account details
DELETE /api/v2/acme/accounts/:id      # Deactivate account
```

#### DNS Domains (Let's Encrypt)
```
GET    /api/v2/acme/domains           # List domain mappings
POST   /api/v2/acme/domains           # Create domain mapping
PUT    /api/v2/acme/domains/:id       # Update domain mapping
DELETE /api/v2/acme/domains/:id       # Delete domain mapping
GET    /api/v2/acme/domains/resolve?domain=  # Resolve domain provider
POST   /api/v2/acme/domains/test      # Test DNS access
```

#### Local Domains (Multi-CA)
```
GET    /api/v2/acme/local-domains     # List local domain mappings
POST   /api/v2/acme/local-domains     # Create local domain mapping
PUT    /api/v2/acme/local-domains/:id # Update local domain mapping
DELETE /api/v2/acme/local-domains/:id # Delete local domain mapping
```

**Create/Update Local Domain payload:**
```json
{
  "domain": "example.com",
  "issuing_ca_id": 1,
  "auto_approve": true
}
```

#### DNS Providers
```
GET    /api/v2/dns/providers          # List DNS providers
POST   /api/v2/dns/providers          # Create DNS provider
PUT    /api/v2/dns/providers/:id      # Update DNS provider
DELETE /api/v2/dns/providers/:id      # Delete DNS provider
GET    /api/v2/dns/providers/types    # List supported provider types
```

#### History
```
GET    /api/v2/acme/history           # ACME order/certificate history
```

---

## Use Cases

### Internal Services

```bash
# Automated certificates for internal services
acme.sh --issue --server $ACME_SERVER \
  -d gitlab.internal.example.com \
  -d jenkins.internal.example.com
```

### Development Environments

```bash
# Quick certificates for dev/staging
certbot certonly --server $ACME_DIR \
  -d dev.example.com --standalone
```

### Wildcard Certificates

```bash
# Cover all subdomains
certbot certonly --server $ACME_DIR \
  --manual --preferred-challenges dns \
  -d "*.example.com"
```

---

## Related Documentation

- [Certificate Operations](Certificate-Operations) - Manual certificate management
- [CA Management](CA-Management) - Configure CAs for ACME
- [API Reference](API-Reference) - ACME API details
- [Troubleshooting](Troubleshooting) - Common issues

---

## Standards Compliance

- ✅ **RFC 8555** - ACME Protocol
- ✅ **RFC 8738** - ACME IP Identifier Validation
- ✅ **HTTP-01** - Web-based validation
- ✅ **DNS-01** - DNS-based validation

---

**Need Help?** See [Troubleshooting](Troubleshooting) or [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
