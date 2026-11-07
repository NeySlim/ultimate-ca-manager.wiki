# SSH Certificate Authority

UCM provides full SSH Certificate Authority (CA) management, allowing you to issue, sign, and manage SSH host and user certificates — eliminating the need for manual key distribution and `known_hosts` management.

## Overview

SSH certificates provide centralized trust for SSH connections:

- **Host certificates** — Servers prove their identity to clients (no more "unknown host key" warnings)
- **User certificates** — Users authenticate to servers without distributing public keys to every machine

Unlike X.509 certificates, SSH certificates use OpenSSH's native format. UCM signs them itself (Python `cryptography`); `ssh-keygen` is used only to build the KRL.

## Creating an SSH CA

Navigate to **SSH → SSH CAs** and click **Create SSH CA**.

| Field | Description |
|-------|-------------|
| **Description** | Name shown for the CA (e.g., "Production Host CA") |
| **Key Type** | `ed25519` (recommended), `rsa` (always 4096 bits; the size selector, which was ignored, is gone since 2.243), or `ecdsa` (256/384/521) |
| **Default TTL** | Default certificate lifetime — accepts seconds or duration suffixes, e.g. `24h`, `7d`, `365d` (see below) |
| **Max TTL** | Upper bound on any certificate lifetime signed by this CA |
| **Allowed Principals** | Comma-separated patterns (`deploy`, `team-*`, `web??.example.com`); every principal in a request must match one |
| **Allow any principal** | Lets a CA with an empty list sign for any name, `root` included (since 2.245) |
| **Let requesters set the key ID** | Lets a request choose the certificate's key ID; off by default (since 2.249) |

The CA generates a key pair automatically. The public key is available for download and distribution (the detail panel's download and copy buttons were repaired in v2.207).

### Allowed principals (since 2.245)

A CA with no allowed principals signs nothing unless **Allow any principal** is ticked (`allow_any_principal: true` in the API). Before 2.245, an empty list meant any principal, `root` included; the upgrade ticks the option on the CAs that had no list, so they keep signing. Untick it once their principals are listed.

### Key ID (since 2.249)

sshd logs a certificate's key ID as the holder's identity. The CA sets it to `principals@CA name`, and refuses a request that sets another one (400), unless **Let requesters set the key ID** is ticked (`allow_custom_key_id: true` in the API). The option is off for every CA, existing ones included: a client that sends `key_id` must have the option ticked on its CA, or stop sending it. Sending the CA's own `principals@CA name` is still accepted.

### TTL format (since v2.205)

`default_ttl` and `max_ttl` accept **duration suffixes** on create, update and import: `s` (seconds), `m` (minutes), `h` (hours), `d` (days), `w` (weeks), `y` (years) — e.g. `24h`, `7d`, `365d`. Bare numbers are still treated as **seconds** (API compatibility). A malformed value fails with an explicit `400` naming the accepted formats. Before v2.205 the fields only accepted bare integers, despite the UI placeholders advertising the suffixed format.

### Importing an Existing SSH CA

Click **Import SSH CA** to import an existing CA:

- Paste the **private key** (OpenSSH format); the public key is derived from it

## Signing SSH Certificates

From the **SSH Certificates** page, click **Issue Certificate** and pick the CA. Since v2.207, the certificate type selector auto-syncs to the selected SSH CA (`user` CA → user certificate, `host` CA → host certificate).

Certificates are valid from 5 minutes before issuance, so a server whose clock lags accepts them at once (v2.252).

### Host Certificates

| Field | Description |
|-------|-------------|
| **Type** | Host |
| **Public Key** | The server's SSH public key (`/etc/ssh/ssh_host_ed25519_key.pub`) |
| **Principals** | Hostnames the certificate is valid for (e.g., `server1.example.com`) |
| **Validity** | Preset lifetime: 1h, 8h, 24h, 7d, 30d, 90d, 365d, or a custom value |
| **Key ID** | Set by the CA to `principals@CA name`; editable only where the CA allows it |

### User Certificates

| Field | Description |
|-------|-------------|
| **Type** | User |
| **Public Key** | The user's SSH public key (`~/.ssh/id_ed25519.pub`) |
| **Principals** | Usernames the certificate authorizes (e.g., `deploy`, `admin`) |
| **Validity** | Preset lifetime: 1h, 8h, 24h, 7d, 30d, 90d, 365d, or a custom value |
| **Key ID** | Set by the CA to `principals@CA name`; editable only where the CA allows it (e.g., `john.doe-ticket-42`) |
| **Critical options** | User certificates only: `force-command`, `source-address` (addresses or CIDR networks, checked), `verify-required` and `name@domain` options; any other one is refused, and a host certificate carries none (v2.252) |

## Client Trust Setup

UCM provides a **curl-friendly setup script** for each SSH CA to automate client trust configuration.

### One-Command Setup

The SSH CA detail panel copies a command of this form (the setup URL is public and addressed by the CA's random reference ID):

```bash
curl -sSL https://your-ucm-server:8443/ssh/setup/<ca-refid> | sudo bash
```

Optional query parameters: `?type=user` or `?type=host`, `?hostname=<name>` for a host CA, `?platform=windows` for the PowerShell variant. The panel also offers **Download setup script** buttons.

Piping a download into a root shell runs whatever the server returns. Prefer downloading the script, reading it, and previewing it first:

```bash
curl -sSL -o ucm-ssh-setup.sh "https://your-ucm-server:8443/ssh/setup/<ca-refid>"
less ucm-ssh-setup.sh
sudo sh ucm-ssh-setup.sh --dry-run
sudo sh ucm-ssh-setup.sh
```

Keep TLS verification on (no `-k`): make the host trust the CA that issued UCM's HTTPS certificate. An authenticated variant also exists at `GET /api/v2/ssh/cas/<id>/setup-script` (`read:ssh_cas`, for example with `-H "X-API-Key: $UCM_API_KEY"`).

The script:
1. Writes the CA public key under `/etc/ssh/ssh_ca_keys/`
2. Adds a `TrustedUserCAKeys` (user CA) or `HostCertificate` (host CA) directive to `sshd_config`, unless one already exists
3. Checks the configuration with `sshd -t`, then reloads the SSH daemon

Keep an open session while it runs: an `sshd_config` change can lock you out of a remote host.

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
- The certificate is parsed; its signature is computed but an invalid one does not stop the import
- CA association is automatically detected if the signing CA exists in UCM

## RBAC Permissions

SSH operations are governed by 6 dedicated permissions:

| Permission | Roles | Description |
|-----------|-------|-------------|
| `read:ssh_cas` | Admin, Operator, Auditor, Viewer | View SSH CAs, download their public key, setup script and KRL |
| `write:ssh_cas` | Admin, Operator | Create, import and edit SSH CAs |
| `delete:ssh_cas` | Admin, Operator | Delete SSH CAs |
| `read:ssh` | Admin, Operator, Auditor, Viewer | View SSH certificates |
| `write:ssh` | Admin, Operator | Sign, import and revoke SSH certificates |
| `delete:ssh` | Admin, Operator | Delete SSH certificates |

Before 2.248, `write:ssh` also created and edited SSH CAs. On upgrade, and when an older backup is restored, every role, group and API key holding an `ssh` permission receives the matching `ssh_cas` one, so nobody loses access; remove it where CA management should not follow. The "Certificates Only" API key scope includes `read:ssh`, `write:ssh` and `read:ssh_cas`.

Groups (see [User-Groups](User-Groups)) and, since 2.243, custom roles (see [User-Management](User-Management#custom-roles)) can grant these permissions on top of the built-in role.

## Dashboard Integration

The Dashboard statistics include an **SSH Certificates** card with the total number of SSH certificates and of SSH CAs, shown once an SSH certificate exists.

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
| GET | `/api/v2/ssh/cas/:id/krl` | Download the CA's Key Revocation List (KRL). Authenticated (`read:ssh_cas`), so sshd cannot fetch it itself: download it with an API key and copy it to each server as the file named by `RevokedKeys` in `sshd_config`. The setup script does not configure `RevokedKeys`. |

### SSH Certificates

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v2/ssh/certificates` | List SSH certificates |
| POST | `/api/v2/ssh/certificates` | Sign a public key (issue a certificate) |
| POST | `/api/v2/ssh/certificates/generate` | Generate a key pair AND issue a certificate |
| GET | `/api/v2/ssh/certificates/:id` | Get certificate details |
| GET | `/api/v2/ssh/certificates/:id/export` | Export certificate (OpenSSH format) |
| POST | `/api/v2/ssh/certificates/:id/revoke` | Revoke certificate |
| DELETE | `/api/v2/ssh/certificates/:id` | Delete certificate. A certificate that has not expired returns 409, revoked or not: since v2.252 a revoked one stays until it expires, so that it stays in the KRL. Each KRL generation carries a higher version |
| POST | `/api/v2/ssh/certificates/import` | Import SSH certificate |
| POST | `/api/v2/ssh/certificates/verify` | Decode and verify a certificate |
| GET | `/api/v2/ssh/stats` | SSH certificate statistics |

Full request/response contracts with all fields: [API Reference — SSH Endpoints](API-Reference#ssh-endpoints).

### Example: Create CA and Sign Certificate

```bash
# Create an SSH host CA (since 2.245 a CA needs allowed principals, or allow_any_principal, to sign)
curl -sk -X POST https://ucm:8443/api/v2/ssh/cas \
  -H "X-API-Key: ucm_ak_..." \
  -H "Content-Type: application/json" \
  -d '{"descr": "Production Host CA", "ca_type": "host", "key_type": "ed25519",
       "allowed_principals": ["*.example.com"]}'

# Sign a host certificate (validity in seconds — here 1 year)
curl -sk -X POST https://ucm:8443/api/v2/ssh/certificates \
  -H "X-API-Key: ucm_ak_..." \
  -H "Content-Type: application/json" \
  -d '{
    "ca_id": 1,
    "cert_type": "host",
    "public_key": "ssh-ed25519 AAAA... server1",
    "principals": ["server1.example.com"],
    "validity_seconds": 31536000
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
| RSA | 4096 | Slower | Universal | Legacy compatibility |

## Differences from X.509

| Feature | X.509 (CAs page) | SSH (SSH CAs page) |
|---------|-------------------|---------------------|
| Format | ASN.1/DER/PEM | OpenSSH native |
| Signing tool | Python `cryptography` | Python `cryptography` (KRL built with ssh-keygen) |
| Chain of trust | CA hierarchy | Single CA per scope |
| Revocation | CRL/OCSP | KRL (Key Revocation List) |
| Use case | TLS, S/MIME, code signing | SSH authentication |
| Interoperability | Cannot sign SSH certs | Cannot sign X.509 certs |
