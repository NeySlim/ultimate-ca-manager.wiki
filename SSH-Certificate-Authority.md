# SSH Certificate Authority

UCM provides full SSH Certificate Authority (CA) management, allowing you to issue, sign, and manage SSH host and user certificates — eliminating the need for manual key distribution and `known_hosts` management.

## Overview

SSH certificates provide centralized trust for SSH connections:

- **Host certificates** — Servers prove their identity to clients (no more "unknown host key" warnings)
- **User certificates** — Users authenticate to servers without distributing public keys to every machine

Unlike X.509 certificates, SSH certificates use OpenSSH's native format and are signed with `ssh-keygen`.

## Creating an SSH CA

Navigate to **SSH → Certificate Authorities** and click **Create SSH CA**.

| Field | Description |
|-------|-------------|
| **Name** | Descriptive name (e.g., "Production Host CA") |
| **Description** | Optional notes |
| **Key Type** | `ed25519` (recommended), `rsa` (2048/4096), or `ecdsa` (256/384/521) |
| **Default TTL** | Default certificate lifetime — accepts seconds or duration suffixes, e.g. `24h`, `7d`, `365d` (see below) |
| **Max TTL** | Upper bound on any certificate lifetime signed by this CA |

The CA generates a key pair automatically. The public key is available for download and distribution (the detail panel's download and copy buttons were repaired in v2.207).

### TTL format (since v2.205)

`default_ttl` and `max_ttl` accept **duration suffixes** on create, update and import: `s` (seconds), `m` (minutes), `h` (hours), `d` (days), `w` (weeks), `y` (years) — e.g. `24h`, `7d`, `365d`. Bare numbers are still treated as **seconds** (API compatibility). A malformed value fails with an explicit `400` naming the accepted formats. Before v2.205 the fields only accepted bare integers, despite the UI placeholders advertising the suffixed format.

### Importing an Existing SSH CA

Click **Import SSH CA** to import an existing CA:

- Paste or upload the **private key** (OpenSSH format)
- Paste or upload the **public key**
- Both must form a valid key pair

## Signing SSH Certificates

From the SSH CAs page, click **Sign Certificate** on any CA. Since v2.207, the certificate type selector auto-syncs to the selected SSH CA (`user` CA → user certificate, `host` CA → host certificate).

### Host Certificates

| Field | Description |
|-------|-------------|
| **Type** | Host |
| **Public Key** | The server's SSH public key (`/etc/ssh/ssh_host_ed25519_key.pub`) |
| **Principals** | Hostnames the certificate is valid for (e.g., `server1.example.com`) |
| **Validity** | Preset lifetime: 1h, 8h, 24h, 7d, 30d, 90d, 365d, or a custom value |
| **Key ID** | Identifier for audit logs (defaults to first principal) |

### User Certificates

| Field | Description |
|-------|-------------|
| **Type** | User |
| **Public Key** | The user's SSH public key (`~/.ssh/id_ed25519.pub`) |
| **Principals** | Usernames the certificate authorizes (e.g., `deploy`, `admin`) |
| **Validity** | Preset lifetime: 1h, 8h, 24h, 7d, 30d, 90d, 365d, or a custom value |
| **Key ID** | Identifier for audit logs (e.g., `john.doe@company`) |

## Client Trust Setup

UCM provides a **curl-friendly setup script** for each SSH CA to automate client trust configuration.

### One-Command Setup

From the SSH CAs detail panel, copy the setup command:

```bash
curl -sk -H "X-API-Key: ucm_ak_..." \
  https://your-ucm-server:8443/api/v2/ssh/cas/1/setup-script | sudo bash
```

The endpoint requires authentication (`read:ssh`) — use an API key as shown, or a session cookie.

This script automatically:
1. Downloads the CA public key to `/etc/ssh/`
2. Configures `sshd_config` with `TrustedUserCAKeys` (for user CAs) or `HostCertificate` directives
3. Restarts the SSH daemon

### Manual Setup

#### Trust a Host CA (client-side)

Add to `~/.ssh/known_hosts` or `/etc/ssh/ssh_known_hosts`:

```
@cert-authority *.example.com <CA-PUBLIC-KEY>
```

#### Trust a User CA (server-side)

Add to `/etc/ssh/sshd_config`:

```
TrustedUserCAKeys /etc/ssh/user_ca.pub
```

## Importing SSH Certificates

Click **Import Certificate** on the SSH Certificates page to import existing certificates:

- Paste or upload the SSH certificate (`-cert.pub` file)
- The certificate is parsed and validated
- CA association is automatically detected if the signing CA exists in UCM

## RBAC Permissions

SSH operations are governed by 3 dedicated permissions:

| Permission | Roles | Description |
|-----------|-------|-------------|
| `read:ssh` | Admin, Operator, Viewer | View SSH CAs and certificates |
| `write:ssh` | Admin, Operator | Create CAs, sign certificates |
| `delete:ssh` | Admin, Operator | Delete CAs and certificates |

Custom roles can include any combination of these permissions.

## Dashboard Integration

The Dashboard includes an **SSH Certificates** widget showing:
- Total SSH certificates
- Valid / Expired counts
- Expiring soon (within 30 days)

## API Reference

### SSH CAs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v2/ssh/cas` | List all SSH CAs |
| POST | `/api/v2/ssh/cas` | Create SSH CA |
| GET | `/api/v2/ssh/cas/:id` | Get SSH CA details |
| PUT | `/api/v2/ssh/cas/:id` | Update SSH CA |
| DELETE | `/api/v2/ssh/cas/:id` | Delete SSH CA |
| POST | `/api/v2/ssh/cas/import` | Import existing SSH CA |
| GET | `/api/v2/ssh/cas/:id/public-key` | Download CA public key (OpenSSH format) |
| GET | `/api/v2/ssh/cas/:id/setup-script` | Get trust setup script |
| GET | `/api/v2/ssh/cas/:id/krl` | Download the CA's Key Revocation List (KRL) |

### SSH Certificates

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v2/ssh/certificates` | List SSH certificates |
| POST | `/api/v2/ssh/certificates` | Sign a public key (issue a certificate) |
| POST | `/api/v2/ssh/certificates/generate` | Generate a key pair AND issue a certificate |
| GET | `/api/v2/ssh/certificates/:id` | Get certificate details |
| GET | `/api/v2/ssh/certificates/:id/export` | Export certificate (OpenSSH format) |
| POST | `/api/v2/ssh/certificates/:id/revoke` | Revoke certificate |
| DELETE | `/api/v2/ssh/certificates/:id` | Delete certificate — since v2.213 a valid, non-revoked certificate returns 409: revoke it first so servers checking the KRL see the change |
| POST | `/api/v2/ssh/certificates/import` | Import SSH certificate |
| POST | `/api/v2/ssh/certificates/verify` | Decode and verify a certificate |
| GET | `/api/v2/ssh/stats` | SSH certificate statistics |

Full request/response contracts with all fields: [API Reference — SSH Endpoints](API-Reference#ssh-endpoints).

### Example: Create CA and Sign Certificate

```bash
# Create an SSH host CA
curl -sk -X POST https://ucm:8443/api/v2/ssh/cas \
  -H "X-API-Key: ucm_ak_..." \
  -H "Content-Type: application/json" \
  -d '{"descr": "Production Host CA", "ca_type": "host", "key_type": "ed25519"}'

# Sign a host certificate (validity in seconds — here 1 year)
curl -sk -X POST https://ucm:8443/api/v2/ssh/certificates \
  -H "X-API-Key: ucm_ak_..." \
  -H "Content-Type: application/json" \
  -d '{
    "ca_id": 1,
    "cert_type": "host",
    "public_key": "ssh-ed25519 AAAA... server1",
    "principals": ["server1.example.com"],
    "validity_seconds": 31536000,
    "key_id": "server1.example.com"
  }'
# The signed certificate is in the "certificate" field of the response —
# save it next to the host key as /etc/ssh/ssh_host_ed25519_key-cert.pub
```

Notes:

- `cert_type` must match the CA's `ca_type` (`user` or `host`).
- `validity_seconds` is optional: defaults to the CA's default TTL (86400s if unset) and is capped by the CA's max TTL. This field is an **integer number of seconds** — the duration suffixes (`24h`, `7d`, …) apply to the CA-level `default_ttl`/`max_ttl` fields (since v2.205), not to `validity_seconds`.
- `principals` accepts a list or a comma-separated string; the CA's allowed-principals patterns are enforced server-side.

## Key Types Comparison

| Type | Size | Speed | Compatibility | Recommendation |
|------|------|-------|---------------|----------------|
| ED25519 | 256-bit | Fastest | OpenSSH 6.5+ | ✅ Recommended |
| ECDSA | 256/384/521 | Fast | OpenSSH 5.7+ | Good alternative |
| RSA | 2048/4096 | Slower | Universal | Legacy compatibility |

## Differences from X.509

| Feature | X.509 (CAs page) | SSH (SSH CAs page) |
|---------|-------------------|---------------------|
| Format | ASN.1/DER/PEM | OpenSSH native |
| Signing tool | OpenSSL | ssh-keygen |
| Chain of trust | CA hierarchy | Single CA per scope |
| Revocation | CRL/OCSP | KRL (Key Revocation List) |
| Use case | TLS, S/MIME, code signing | SSH authentication |
| Interoperability | Cannot sign SSH certs | Cannot sign X.509 certs |
