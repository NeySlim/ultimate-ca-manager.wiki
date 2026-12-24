# FAQ - Frequently Asked Questions

---

## Security and PKI

### What's the difference between Root CA and Intermediate CA?

**Root CA** (Root Authority):
- At the top of the PKI hierarchy
- Self-signed
- Long validity (20-30 years)
- **Must be stored offline** (cold storage)
- Used only to sign Intermediate CAs

**Intermediate CA** (Intermediate Authority):
- Signed by the Root CA
- Used for daily issuance
- Medium validity (5-10 years)
- Can be revoked without affecting other Intermediate CAs
- **Online**, accessible for issuance

**Why this separation?**
- Security: If Intermediate is compromised, only it gets revoked
- Root CA remains secure offline
- Allows creating CAs for different purposes

---

### Should I really store my Root CA offline?

**Yes, absolutely** for production PKI!

**Best practices**:
```
1. Create Root CA in UCM
2. Create Intermediate CA(s) signed by the root
3. Take a backup of UCM, then take the Root CA offline
   (CA Offline Mode): its key is protected by a password,
   or exported to a file and removed from UCM
4. Keep the exported key and its password apart:
   encrypted USB drive in a safe, off-site encrypted copy
5. Restore the root briefly when it must sign
   (new intermediate, CRL); publish its CRL meanwhile
```

Do not delete the Root CA from UCM: offline mode keeps its certificate for chains, CRL publishing and restores. Earlier backups still contain the key, so protect or retire them too. See [CA Offline Mode](CA-Offline-Mode).

**For test/dev environments**:
- Keeping Root CA online is acceptable
- Clearly mark as "TEST" in the CN

---

### What key length should I use?

**2026 Recommendations**:

| Usage | Algorithm | Length | Comment |
|-------|-----------|--------|---------|
| Root CA | RSA | 4096 bits | Maximum security |
| Intermediate CA | RSA | 4096 bits | Security + compatibility |
| Server certificates | RSA | 2048 bits | Current standard |
| Server certificates | ECDSA | P-256 | Modern, faster |
| Client certificates | RSA | 2048 bits | Compatible everywhere |
| Code signing | RSA | 4096 bits | Maximum security |
| IoT/Embedded | ECDSA | P-256 | Low power consumption |

**ECDSA vs RSA**:
- ECDSA P-256 ≈ RSA 3072 (equivalent security)
- ECDSA faster, smaller keys
- But less compatible (older systems)

---

### What validity period for my certificates?

**Publicly trusted TLS certificates** (CA/Browser Forum ballot SC-081):
- Issued since 15 March 2026: **200 days** maximum
- From 15 March 2027: 100 days; from 15 March 2029: 47 days

These limits bind public CAs. A certificate from a private CA such as UCM is not subject to them: choose the lifetime yourself, preferably 1 year or less with automatic renewal (ACME, EST, SCEP).

**CA certificates**:
- Root CA: 20-30 years
- Intermediate CA: 5-10 years

**Other certificates**:
- Web servers (private CA): 90-365 days, renewed automatically
- Clients: 1-3 years
- Code signing: 1-3 years
- IoT: 1-5 years (depending on use case)

**Trend**: Increasingly shorter validity periods for security

---

## SCEP

### SCEP vs manual enrollment, when to use what?

**Use SCEP when**:
- Many devices (>10)
- Mobile devices (iOS, Android)
- Automatic renewal desired
- MDM (Mobile Device Management) environment
- IoT / embedded devices
- Large-scale network deployment

**Manual enrollment when**:
- Few certificates (<10)
- Individual servers
- Need for strict control
- Certificates with custom configurations

---

### My iPhone rejects the SCEP profile, why?

**Common causes**:

1. **UCM certificate not trusted**
   ```
   Solution: First install Root CA on iOS
   Settings → General → VPN & Device Management → Install Profile
   ```

2. **URL with IP instead of FQDN**
   ```
   ❌ https://192.0.2.100:8443/scep/pkiclient.exe
   ✅ https://pki.example.com:8443/scep/pkiclient.exe
   ```

3. **Incorrect challenge password**
   ```
   The challenge is generated per CA in Modules → Protocols → SCEP,
   "Challenges of the authorities" view. Regenerate it there if the CA has none, then copy it: it is
   not free-text, and it is regenerated (invalidating the previous one)
   on demand.
   ```

4. **HTTPS port not accessible**
   ```
   Test from Safari: https://pki.example.com:8443
   Check firewall
   ```

---

### Can Apple devices enroll by ACME instead of SCEP?

Yes, since 3.12 ([#515](https://github.com/NeySlim/ultimate-ca-manager/issues/515)), when the MDM can deploy Apple's ACME certificate payload. The device proves which device it is with Apple's attestation, and its key stays in its hardware. List its serial number or UDID in **ACME → Devices** first. See [Apple device attestation](ACME-Support#apple-device-attestation-312).

---

### SCEP automatic renewal doesn't work

**Checklist**:
- [ ] SCEP is enabled and a CA is selected (Modules → Protocols → SCEP, Configuration view)
- [ ] The challenge password on the device is still valid (it expires)
- [ ] Device has network access to UCM
- [ ] UCM HTTPS certificate still valid
- [ ] SCEP logs: `/var/log/ucm/ucm.log` (SCEP handlers log the rejection reason there)

**Manual test**:
```bash
# Force immediate renewal
# Temporarily modify existing certificate validity
# to expire within <30 days
```

---

## Database

### SQLite or PostgreSQL?

**SQLite** (default):
- ✅ Simple installation, zero configuration
- ✅ No separate server needed
- ✅ Perfect for most deployments
- ✅ Database at `/opt/ucm/data/ucm.db`, in WAL mode since 3.0: reads never wait for a write
- ❌ One writer at a time: a write that meets another waits up to 5 seconds, then answers `503` with `Retry-After`
- ❌ Not for a network filesystem (NFS), nor for high availability

**PostgreSQL** (optional):
- ✅ High performance
- ✅ Concurrent writes
- ✅ Scalable (>100k certificates)
- ✅ Replication, advanced backups
- ✅ Required for high availability (two or more nodes)
- ❌ Separate server required, with a UTF8 database

**Configuration** (`/etc/ucm/ucm.env`):
```bash
# SQLite (default): leave DATABASE_URL unset; the database is
# <DATA_DIR>/ucm.db (/opt/ucm/data/ucm.db on DEB/RPM)

# PostgreSQL (optional)
DATABASE_URL=postgresql://user:pass@localhost:5432/ucm
```

**Recommendation**:
- Dev/Test: SQLite
- Single-node install, moderate volume: SQLite is fine (the default)
- High write concurrency, high availability, or you already run PostgreSQL: use PostgreSQL
- Note: UCM enforces no certificate-count limit on either backend

---

### How to migrate from SQLite to PostgreSQL?

From the UI: **Settings → Database**. Enter your PostgreSQL URL, use
**Test**, then **Migrate data and switch**: UCM copies the data across and
switches the active backend. Full procedure in [Database Backend](Database-Backend).

There is no automatic detection: the backend is whichever `DATABASE_URL` is
configured, and the data migration is an explicit action you trigger.

---

### How often should I make backups?

**Recommendations**:

**Full backup**:
- Daily minimum
- Before any critical operation (upgrade, etc.)
- Retention: 7-30 days

**Root CA backup** (if online):
- After each modification
- Secure storage, multiple copies
- Regular restore testing

**Automatic with UCM**:
```bash
# Scheduled backups are written to:
/opt/ucm/data/backups/ucm_backup_YYYYMMDD_HHMMSS_<microseconds>_<random>.ucmbkp

# Configure the schedule, retention and an optional size ceiling in Settings → Backup
# In HA mode the archives are stored in PostgreSQL, shared by every node
```

Backups are **encrypted archives**, not plain database copies: the password you
set is required to restore them, so store it somewhere you will still have if the
server is gone. See [Backup & Restore](Backup-Restore).

---

## Deployment

### Which port to use: 8443 or 443?

**8443** (UCM default, HTTPS):
- ✅ No root required
- ✅ Can coexist with other web server
- ✅ HTTPS by default (self-signed cert on first run)
- ❌ Non-standard port in URL (https://host:8443)

**443** (standard HTTPS):
- ✅ Standard URL (https://host)
- ❌ Requires root or CAP_NET_BIND_SERVICE capability
- ❌ Conflicts with other web server

**Recommended solution**:
```
Reverse proxy (nginx, Traefik, HAProxy)
Internet:443 → Proxy → UCM:8443

Advantages:
- Standard URL
- Load balancing possible
- Rate limiting
- WAF (Web Application Firewall)
```

---

### UCM behind a reverse proxy?

**Yes, recommended configuration!**

**nginx example** (with WebSocket support for real-time updates):
```nginx
# Required at http {} level for WebSocket upgrade
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 443 ssl http2;
    server_name pki.example.com;
    
    ssl_certificate /etc/ssl/certs/pki.example.com.crt;
    ssl_certificate_key /etc/ssl/private/pki.example.com.key;
    
    # Socket.IO WebSocket (must be before the catch-all location)
    location /socket.io/ {
        proxy_pass https://localhost:8443/socket.io/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 86400;
        proxy_send_timeout 86400;
    }

    location / {
        proxy_pass https://localhost:8443;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Apache example** (mod_proxy + mod_proxy_wstunnel for WebSocket):
```apache
# Required modules:
#   a2enmod ssl proxy proxy_http proxy_wstunnel headers rewrite

<VirtualHost *:443>
    ServerName pki.example.com

    SSLEngine on
    SSLCertificateFile      /etc/ssl/certs/pki.example.com.crt
    SSLCertificateKeyFile   /etc/ssl/private/pki.example.com.key

    # UCM's backend serves HTTPS (self-signed by default)
    SSLProxyEngine on
    SSLProxyVerify none
    SSLProxyCheckPeerName off

    # Socket.IO WebSocket upgrade (must come before the catch-all)
    RewriteEngine on
    RewriteCond %{HTTP:Upgrade} =websocket [NC]
    RewriteRule ^/socket.io/(.*) wss://localhost:8443/socket.io/$1 [P,L]

    ProxyPreserveHost On
    ProxyPass        /socket.io/ https://localhost:8443/socket.io/
    ProxyPassReverse /socket.io/ https://localhost:8443/socket.io/
    ProxyPass        /            https://localhost:8443/
    ProxyPassReverse /            https://localhost:8443/

    RequestHeader set X-Forwarded-Proto "https"
    RequestHeader set X-Forwarded-Port "443"
</VirtualHost>
```

**Traefik example** (file provider; WebSockets work out of the box):
```yaml
# dynamic configuration (e.g. /etc/traefik/dynamic/ucm.yml)
http:
  routers:
    ucm:
      rule: Host(`pki.example.com`)
      entryPoints: [websecure]
      tls: {}
      service: ucm
  services:
    ucm:
      loadBalancer:
        # UCM's backend serves HTTPS (self-signed by default)
        serversTransport: ucm-skipverify
        servers:
          - url: https://ucm-host:8443
  serversTransports:
    ucm-skipverify:
      insecureSkipVerify: true
```

Docker labels equivalent (UCM container):
```yaml
labels:
  - traefik.enable=true
  - traefik.http.routers.ucm.rule=Host(`pki.example.com`)
  - traefik.http.routers.ucm.entrypoints=websecure
  - traefik.http.routers.ucm.tls=true
  - traefik.http.services.ucm.loadbalancer.server.scheme=https
  - traefik.http.services.ucm.loadbalancer.server.port=8443
  - traefik.http.services.ucm.loadbalancer.serverstransport=ucm-skipverify@file
```

**Caddy example** (automatic HTTPS and WebSocket support):
```caddy
pki.example.com {
    reverse_proxy https://localhost:8443 {
        transport http {
            # UCM's backend serves HTTPS (self-signed by default)
            tls_insecure_skip_verify
        }
    }
}
```

> 💡 Instead of skipping backend TLS verification (Traefik `insecureSkipVerify`, Caddy `tls_insecure_skip_verify`, Apache `SSLProxyVerify none`), you can install a UCM-issued certificate on the backend and trust its CA on the proxy.

**UCM configuration** (add the reverse proxy origin for CORS/WebSocket, same for every proxy):
```bash
# /etc/ucm/ucm.env (native), or the container's environment (Docker:
# environment: or -e; the entrypoint rewrites /opt/ucm/.env at each start)
CORS_EXTRA_ORIGINS=https://pki.example.com
UCM_BEHIND_PROXY=1
```

> **⚠️ Important:** The WebSocket accepts the origin of the admin **Base URL** (Settings → General), of the host itself and those listed in `CORS_EXTRA_ORIGINS`, and refuses any other with 403 and a warning in the log (since 3.0, a default port making no difference: `https://host:443` is `https://host`). When users reach UCM through a proxy name that is not the Base URL, list it in `CORS_EXTRA_ORIGINS`, exactly as they type it (including protocol, no trailing slash).

> 💡 `X-Forwarded-*` headers are read only with `UCM_BEHIND_PROXY=1` (or `UCM_TRUSTED_PROXY_HOPS` set to the number of proxies). If the proxy runs on a different host than UCM, also add its IP or CIDR network to `UCM_TRUSTED_PROXIES`. Since v2.224 `X-Forwarded-*` headers from a peer outside that list are dropped, so without it client IPs are logged as the proxy's address and rate limits apply to the proxy; it was already required to forward client certificates for mTLS (see [mTLS Authentication](MTLS-Authentication)).

**Nginx Proxy Manager (NPM):**
1. Enable **Websockets Support** in the proxy host settings
2. Add in **Advanced** tab:
```nginx
location /socket.io/ {
    proxy_pass https://YOUR_UCM_HOST:8443/socket.io/;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 86400;
    proxy_send_timeout 86400;
}
```
3. Create `/data/nginx/custom/http_top.conf` with:
```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}
```

**Public ports behind the proxy.** The URLs UCM advertises (admin canonical URL, CDP/OCSP/AIA in issued certificates) take the listen ports (8443 and 8080) unless the Base URL and Protocol Base URL in **Settings → General** carry an explicit port. When the proxy publishes UCM on 443 and the protocol endpoints on 80, type the port: `https://pki.example.com:443` and `http://pki.example.com:80`. Since v2.224; earlier versions dropped a default port and applied the listen port again. See [CRL & CDP](CRL-CDP#protocol-base-url).

---

### Can UCM be deployed in high availability (HA)?

**Yes, since UCM 3.0 Phare.** With `UCM_HA=1`, two or more nodes share one PostgreSQL database: one elected node runs the scheduled tasks (CRL refresh, auto-renewal, webhook delivery, scheduled backups), so each runs once; sessions, locks and real-time events are shared; settings, encryption and HTTPS certificate changes reach every node; backups and restores work from any node; and DEB and RPM nodes are updated one at a time. It works with Docker, Docker Compose (`docker-compose.ha.yml`), the DEB and RPM packages and the Helm chart (`ha.enabled`). A single instance stays the default.

Requirements: PostgreSQL, the same `SECRET_KEY`, `KEY_ENCRYPTION_KEY` and `UCM_DB_ENCRYPTION_KEY` on every node, synchronised clocks and a load balancer that probes `/health/ready` and passes the WebSocket upgrade. Only the Kerberos enrollment endpoints need source-address affinity. See [High Availability](High-Availability).

You can also place a caching reverse proxy in front of `GET /ocsp`: responses follow RFC 5019 §6.2, cacheable for at most one hour and never past their nextUpdate, with `Expires`, `Last-Modified` and `ETag`.

### Why does UCM run an extra process since 2.251?

The scheduled tasks (CRL refresh, auto-renewal, webhook delivery, scheduled backups) now run in a process of their own, `scheduler_main`, started and restarted by the Gunicorn master, so a long task no longer delays requests. Since 3.0 backups, restores and the audit chain check also run there, as background jobs. In HA mode each node has this process, and only the elected leader runs the scheduled tasks. It adds about 150 MB of memory: the Helm chart's memory request rose from 256Mi to 512Mi, and its 1Gi limit, like the 2 GiB of `docker-compose.yml`, leaves room for it. See [Architecture](Architecture#scheduler-process).

---

### How do I upgrade from 2.x to UCM 3.0?

Bring the installation to **2.254** first (any 2.254.N) and start it once: UCM 3.0 upgrades a database last started by 2.254, nothing older, and its packages refuse to install over an older UCM. Back up before the upgrade (SQLite is copied to `ucm.db.2.254-before-3.0` automatically; run `pg_dump` for PostgreSQL). A Docker container waits for `UCM_ACCEPT_MAJOR_UPGRADE=3` before upgrading a 2.254 database; the tag `2` stays on 2.x. Review your approval policies: in 3.0 they also hold ACME, EST, SCEP and WSTEP requests. See [Upgrading from Previous Versions](Installation-Guide#from-2x-to-30) and [UPGRADE.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/UPGRADE.md#upgrading-to-v30).

---

### What is the default admin password?

There is none since 3.0. The first administrator's password is the one you provided at installation (`INITIAL_ADMIN_PASSWORD_FILE` or `INITIAL_ADMIN_PASSWORD`), or one generated at the first start into `/opt/ucm/data/initial-admin-password` (`docker exec ucm cat /opt/ucm/data/initial-admin-password` in a container), which must be changed at first login. An installation upgraded from 2.x keeps its administrator and password. See [First Access](Installation-Guide#first-access).

---

### I lost my authenticator app, how do I sign in?

Choose **Use a backup code** at the second step and enter one of the eight codes saved when 2FA was enabled (3.12, [#518](https://github.com/NeySlim/ultimate-ca-manager/issues/518)). Each works once. Without any left, an administrator resets your second factor from **Users**. See [User Settings](User-Settings#two-factor-authentication).

---

## Operations

### How to revoke a certificate urgently?

**Via UI** (recommended):
```
1. Certificates → Search (serial or CN)
2. Open the certificate in the inspector → ⋯ → Revoke the certificate…
3. Reason: Key compromise
4. Confirm

Immediate effect:
- Added to CRL
- OCSP responds "revoked"
```

**Via API:**
```bash
curl -X POST -H "X-API-Key: $UCM_API_KEY" \
  https://ucm.example.com:8443/api/v2/certificates/{id}/revoke \
  -H "Content-Type: application/json" \
  -d '{"reason": "keyCompromise"}'
```

---

### The CRL is growing too large, what to do?

**Options**:

1. **Delta CRL**: enable it per CA on the CRL / OCSP page (Modules → Protocols; CDP must be enabled first); clients with a recent base CRL then only download the small delta from `/cdp/{ca_refid}-delta.crl`. See [CRL & CDP, Delta CRL Support](CRL-CDP#delta-crl-support-rfc-5280-524)

2. **Purge old revocations**
   ```
   Settings → Security → Auto-delete expired revoked certificates
   (expired revoked records are dropped at the next CRL generation)
   ```

3. **Reduce CRL lifetime**
   ```
   Next Update: 24h instead of 7 days
   But increases server load
   ```

4. **Prefer OCSP**
   ```
   Enable OCSP responder
   Modern clients prefer OCSP
   CRL as fallback only
   ```

---

### How to test my certificate?

**Web server test**:
```bash
# SSL Labs (online)
https://www.ssllabs.com/ssltest/analyze.html?d=example.com

# OpenSSL
openssl s_client -connect example.com:443 -showcerts

# Verify chain
openssl verify -CAfile chain.pem cert.pem
```

**OCSP test**:
```bash
openssl ocsp \
  -issuer intermediate-ca.pem \
  -cert cert.pem \
  -url http://pki.example.com:8080/ocsp \
  -CAfile root-ca.pem
```

**CRL test**:
```bash
curl http://pki.example.com:8080/cdp/<ca-refid>.crl -o crl.der
openssl crl -in crl.der -inform DER -text -noout
```

---

## Compatibility

### Which systems support SCEP?

**Natively supported**:
- ✅ iOS / iPadOS (all versions)
- ✅ macOS (10.7+)
- ✅ Android (with third-party app or MDM)
- ✅ Windows (through Microsoft Intune, since v2.232, see [SCEP Server](SCEP-Server#mdm-systems))
- ✅ Cisco routers/switches
- ✅ Palo Alto firewalls
- ✅ Juniper devices
- ✅ F5 load balancers

**With third-party apps**:
- Linux (sscep)
- OpenWrt / embedded

---

### Does UCM work on Windows?

**Not directly**, but options:

1. **WSL2** (Windows Subsystem for Linux)
   ```powershell
   wsl --install
   # Then install UCM in WSL Ubuntu
   ```

2. **Docker Desktop** (recommended)
   ```powershell
   # Install Docker Desktop
   docker-compose up -d
   ```

3. **Linux VM** (VirtualBox, Hyper-V)

**Windows clients** can use UCM (via browser/API)

---

## Support

### How do I export the logs?

Use **Settings → About → Diagnostic → Download** (requires the `admin:system` permission). You get a ZIP with the application log, the Gunicorn log, the access log, the systemd journal and a short system summary, already truncated to a size you can attach to an issue.

Credentials are redacted automatically (authorization headers, tokens, passwords, private keys). Identifiers are **not**: the bundle still contains your hostname, internal IPs and certificate names, so give it a look before posting it publicly.

Headless host? Same thing over the API:

```bash
curl -k -H "X-API-Key: ucm_ak_..." \
  -o ucm-diagnostic.zip \
  https://your-ucm-server:8443/api/v2/system/logs/bundle
```

Prefer reading them directly? `/var/log/ucm/ucm.log` holds application errors and Python tracebacks; `/var/log/ucm/error.log` is the Gunicorn process log (use it when the service won't start). Full detail in [Troubleshooting → Exporting logs](Troubleshooting#exporting-logs-support-bundle).

---

### I found a bug, where to report it?

**GitHub Issues**: https://github.com/NeySlim/ultimate-ca-manager/issues

**Include**:
- The **diagnostic bundle**: *Settings → About → Diagnostic → Download*. It already contains the version, deployment type, logs and system state, so it replaces most of the list below.
- Steps to reproduce
- Screenshots if relevant

If you cannot use the bundle, state the UCM version (About section of Settings, or the status bar), the OS and deployment type (DEB / RPM / Docker / Helm, single node or HA), and attach the relevant part of `/var/log/ucm/ucm.log`.

---

### Where to ask for help?

1. **Documentation Wiki** (you are here!)
2. **[Troubleshooting](Troubleshooting)** - Common issues
3. **[GitHub Discussions](https://github.com/NeySlim/ultimate-ca-manager/discussions)** - General questions
4. **[GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)** - Bugs

---

### Is UCM free?

**Yes.** UCM is free software under the GNU AGPL v3.0 only ([LICENSE](https://github.com/NeySlim/ultimate-ca-manager/blob/main/LICENSE)). Running it costs nothing, at any scale and commercially, and paid hosting, support or integration by anyone is allowed.

- ✅ Free use (personal, business)
- ✅ Modification allowed
- ✅ Distribution allowed, with the source of what you distribute
- ✅ Paid hosting, support and integration
- ⚠️ A modified UCM offered to others over a network must make its source available to them (AGPL section 13)
- 💼 A [commercial licence](https://github.com/NeySlim/ultimate-ca-manager/blob/main/COMMERCIAL-LICENSE.md) lifts the source obligations for those who cannot meet them
- ✅ No certificate limit
- ✅ Community support

---

**More questions?** → [GitHub Discussions](https://github.com/NeySlim/ultimate-ca-manager/discussions)
