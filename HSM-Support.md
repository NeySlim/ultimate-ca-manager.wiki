# HSM Support

> Hardware Security Module integration for secure key storage and cryptographic operations.

**Version:** 3.11

The providers are managed on the **HSM** page (**Modules → Administration → HSM**), which lists them with their type, number of keys, last connection test and state; a provider opens in the inspector beside the list.

![HSM page: providers with their type, keys, last check and state](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/hsm.png)

---

## Overview

UCM supports Hardware Security Modules (HSMs) for protecting CA private keys. HSM integration ensures that private keys never leave the secure hardware boundary, providing the highest level of key protection.

### Supported Providers

| Provider | Protocol | Description |
|----------|----------|-------------|
| **PKCS#11** | PKCS#11 v2.40 | Industry-standard HSM interface (SoftHSM, Thales Luna, SafeNet, YubiHSM, smart cards through OpenSC) |
| **AWS CloudHSM** | PKCS#11 | AWS-managed HSM clusters |
| **Azure Key Vault** | REST API | Azure-managed key vault with HSM-backed keys |
| **Google Cloud KMS** | REST API | Google Cloud Key Management Service |
| **OpenBao / Vault Transit** | REST API | OpenBao or HashiCorp Vault Transit Secrets Engine |

---

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│  UCM Web UI │────▶│  HSM Service  │────▶│  HSM Device  │
│             │     │  (Provider    │     │  (Keys never │
│  Create CA  │     │   Abstraction)│     │   leave HSM) │
└─────────────┘     └──────────────┘     └─────────────┘
```

- **HSM Service** abstracts all provider-specific logic
- **Provider plugins** implement a common interface (test connection, generate key, sign, list keys)
- **Keys stay in HSM**: UCM only stores key references (IDs/labels), never raw private keys

---

## Provider Configuration

### PKCS#11

Standard PKCS#11 interface for hardware HSMs and SoftHSM:

| Field | Description | Example |
|-------|-------------|---------|
| **Library Path** | Path to PKCS#11 shared library | `/usr/lib/softhsm/libsofthsm2.so` |
| **Token Label** | HSM token/partition label | `ucm-token` |
| **PIN** | User PIN for authentication | (stored encrypted) |
| **Slot ID** | Optional slot number | `0` |

**Supported HSMs:**
- SoftHSM v2 (development/testing)
- Thales Luna Network HSM
- SafeNet (Gemalto) HSMs
- YubiHSM 2
- Utimaco SecurityServer

**Smart card readers (3.0).** The standard and FIPS Docker images ship OpenSC (`opensc-pkcs11.so`) and the PC/SC client library, so a smart card or PIV token in a reader shared from the host can serve as a PKCS#11 provider: create a PKCS#11 provider with the image's `opensc-pkcs11.so` as library, the slot or token label and the card PIN, then **Sync keys**. The image does not ship `pcscd`: the reader, its daemon and the sharing of its socket with the container are the host's (see [docs/HSM_DOCKER.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/HSM_DOCKER.md)).

Since v2.251 each UCM process (the web worker, the scheduler process) initializes the PKCS#11 library itself instead of reusing the state inherited from the Gunicorn master, which Cryptoki leaves undefined after a fork. A module that resets itself in the child, such as SoftHSM with `library.reset_on_fork`, works; one that refuses a second initialization keeps the inherited state.

### AWS CloudHSM

AWS-managed HSM using the CloudHSM PKCS#11 provider:

| Field | Description | Example |
|-------|-------------|---------|
| **Cluster ID** | CloudHSM cluster ID (optional) | `cluster-abc123` |
| **Token Label** | Label of the CloudHSM token (since 2.243) | `<token-label>` |
| **Crypto User** | Crypto User (CU) name | `ucm-cu` |
| **Crypto Password** | Crypto User password | (stored encrypted) |

The CloudHSM client and its PKCS#11 library must be installed on the UCM host; the UI uses the library at `/opt/cloudhsm/lib/libcloudhsm_pkcs11.so` (API field `module_path`). UCM logs in as `<crypto user>:<password>`, the PIN format of the CloudHSM PKCS#11 library.

> Before 2.243, a CloudHSM provider created from the form could not connect: neither its token label nor its crypto user reached the PKCS#11 login. The Region and AWS access key fields, which nothing used, are gone.

### Azure Key Vault

Azure Key Vault with HSM-backed keys:

| Field | Description | Example |
|-------|-------------|---------|
| **Vault URL** | Key Vault URL | `https://my-vault.vault.azure.net` |
| **Tenant ID** | Azure AD tenant ID | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` |
| **Client ID** | Application (client) ID | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` |
| **Client Secret** | Application secret | (stored encrypted) |

If the tenant ID, client ID and client secret are all left empty, UCM uses the managed identity of the host. Before 2.243 the typed credentials were ignored and UCM always signed in with the host's identity.

### Google Cloud KMS

Google Cloud Key Management Service:

| Field | Description | Example |
|-------|-------------|---------|
| **Project** | GCP project ID | `my-project-123` |
| **Location** | KMS key ring location | `us-east1` |
| **Key Ring** | Key ring name | `ucm-keyring` |
| **Credentials** | Service account JSON key (since 2.243; before, only the server's default credentials were used). Empty, or removed with **Remove the stored key and use the server's default credentials**, uses the server's default credentials | (stored encrypted) |

With an ML-DSA key, KMS signs at most 64 KiB of data, which rules out a larger CRL; the key's notice says so since v2.249.

### OpenBao / Vault Transit (v2.117+)

OpenBao or HashiCorp Vault Transit Secrets Engine. Keys are managed remotely via the Transit API: no PKCS#11 library required.

| Field | Description | Example |
|-------|-------------|---------|
| **URL** | Server address | `https://openbao.example.com:8200` |
| **Token** | Authentication token | (stored encrypted) |
| **Mount Path** | Transit engine mount point | `transit` (default) |
| **Namespace** | Optional namespace (multi-tenant) | `admin/pki` |
| **Skip TLS Verify** | Skip TLS certificate verification | For self-signed certs |

**Supported key types:**
- RSA 2048, 3072, 4096
- ECDSA P-256, P-384, P-521
- ML-DSA-44, ML-DSA-65, ML-DSA-87
- AES-256-GCM (symmetric)

> **Note:** OpenBao is a community fork of HashiCorp Vault. UCM works with both OpenBao and Vault.

#### OpenBao/Vault Setup

1. **Enable Transit secrets engine:**
   ```bash
   bao secrets enable transit
   # or for Vault:
   vault secrets enable transit
   ```

2. **Create a policy for UCM:**
   ```hcl
   # Required: read sys/mounts so UCM can verify the transit engine is enabled
   # during the connection test ("Test" button on the provider page).
   path "sys/mounts" {
     capabilities = ["read"]
   }
   path "transit/keys/*" {
     capabilities = ["create", "read", "update", "delete", "list"]
   }
   path "transit/sign/*" {
     capabilities = ["update"]
   }
   path "transit/verify/*" {
     capabilities = ["update"]
   }
   ```

3. **Create a token:**
   ```bash
   bao token create -policy=ucm-transit -period=768h
   ```

4. **Add provider in UCM:**
   - Navigate to **HSM** page
   - Click **New Provider**
   - Select **OpenBao / Vault Transit** as provider type
   - Enter URL, token, and optional mount path
   - Click **Create**
   - Click **Test** on the new provider to verify the connection

---

### Declared certification

Each provider has an optional **Declared certification** field: Common Criteria EAL 4+, EUCC (high assurance), FIPS 140-3 level 3, FIPS 140-2 level 3 or Other. It is declarative: the operator states it and UCM does not verify the device. The [`eu-acm` compliance profile](Compliance-Profiles) reads it to decide whether a CA key held on this provider is accepted. In the API it is the `certification` field (`cc-eal4+`, `eucc-high`, `fips-140-3-l3`, `fips-140-2-l3`, `other`; empty means not declared), and it travels in backups.

## Key Management

### Generating Keys

1. Navigate to the **HSM** page
2. Open a provider
3. Click **Generate HSM Key**
4. Choose:
   - **Key Label**: descriptive name
   - **Algorithm**: RSA (2048, 3072, 4096), ECDSA (P-256, P-384, P-521), Brainpool (PKCS#11 only), ML-DSA-44/65/87 (PKCS#11, OpenBao, Google Cloud KMS) or AES-128/AES-256; the form offers what the provider supports and FIPS mode allows
5. The key is generated inside the HSM; only a reference is stored in UCM

Since v2.249 a name the provider already holds answers 409 instead of being adopted, whatever the requested algorithm (OpenBao and Azure Key Vault adopted it, and deleting the key then destroyed a live CA's key): bring an existing key in with a sync. Generations take turns per provider, and one that waits more than 60 seconds answers 409; a key whose record cannot be stored is removed from the HSM, unless a record holds its name. `extractable` must be `true` or `false`: text such as `"false"` answers 400.

### Using HSM Keys for CAs

When creating a Certificate Authority, you can store the CA private key inside the HSM instead of in the UCM database.

1. Go to **Authorities** and create a CA
2. Fill in DN, validity, type as usual
3. Under **Key Storage**, select **HSM**
4. Pick the **HSM Provider**. Since 3.11 every provider is listed with its state: one never tested since its creation or last change, or whose last test failed, is marked **not tested** or **last test failed**, says why, and with `write:hsm` can be tested from the form (**Test Connection**). Before, it was left out, and the form said no provider was connected. **Use a key from the HSM** and the SSH CA form list providers the same way
5. Under **HSM Key**, either generate a new key (UCM creates it in the HSM with the label and **HSM Key Algorithm** you specify) or pick an **Existing HSM Key** (an unused signing key of the provider)
6. Submit: the CA certificate is signed by the HSM and stored

Since 3.0 creating a CA on an HSM key requires `read:hsm` besides `write:cas`: add it to custom roles and API keys that do this.

If the CA creation fails after its key was generated, the key is removed from the HSM and from the key list where the provider allows it (v2.249+).

Once the CA is HSM-backed, every certificate it issues, every CRL it generates and every OCSP response it produces is signed by the HSM. The private key never leaves the HSM and **cannot be exported**: PKCS#12 / JKS / raw-key export endpoints return HTTP 409.

Before 3.10, importing again the certificate an HSM-backed CA already held, in a file that also carried a private key, replaced the HSM key with that key ([#504](https://github.com/NeySlim/ultimate-ca-manager/issues/504)). The same certificate now answers **CA certificate already installed** on the upload and the CA and certificate imports, and changes nothing but a `name` or `description` sent with it; Smart Import skips it as a duplicate by default. A CA created on an HSM key with an external signer (CSR mode) is completed by importing its signed certificate: UCM finds it by its key, see [CA Management](CA-Management#install-the-signed-certificate).

### SSH CAs on an HSM key (3.0)

An SSH user or host CA can be created on an RSA or NIST ECDSA key of an HSM provider (`hsm_key_id` in the API, with `read:hsm`); its private key never leaves the token, and the key type comes from the HSM.

### One key, one authority (3.0)

An HSM key backs one authority, X.509 or SSH: the creation forms offer only unused keys and show the server's refusal otherwise. A restore that would leave one key backing two authorities (an archive that holds them so, or a merge onto a key already used here) is refused with both names and changes nothing. An upgrade from a 2.254 database where two X.509 CAs share a key is refused before anything is written: keep one CA per key in 2.254 first.

Full details, prerequisites and limitations: [CA-Management → HSM-backed CAs](CA-Management#hsm-backed-cas).

### Key Operations

| Operation | Description |
|-----------|-------------|
| **Generate** | Create a new key pair in the HSM |
| **List** | View all keys in a provider |
| **Delete** | **Destroys** the key inside the HSM and removes its record (see warning below) |
| **Sign** | Sign data using an HSM key (used internally for CA operations) |

> **Warning: deleting a key is irreversible.** `DELETE /api/v2/hsm/keys/{id}` destroys the key in the HSM itself, not only UCM's reference to it. UCM refuses with 409 while a CA uses the key; anything else signed or encrypted with it cannot be recovered. The deletion is audited as `hsm_key_deleted`. Deleting requires `delete:hsm` (admin only by default; operators and auditors hold `read:hsm`).

**Key sync:** **Sync keys** on a provider reads its keys again from the token (one sync at a time) and adds the keys it lists and removes keys it no longer lists, except that it never removes a key used by a CA, and removes nothing when the listing reports unreadable keys. Its message counts the keys the token could not read and the missing keys it kept. EC keys show their real curve (for example `EC-P384`), or `UNKNOWN` when it cannot be read; since 3.0 a slot re-keyed with another algorithm no longer keeps the old public key. A sync of a provider whose secret this node cannot decrypt answers 400 naming the field.

---

## API Endpoints

### Providers

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v2/hsm/providers` | List all HSM providers |
| POST | `/api/v2/hsm/providers` | Create a new provider |
| GET | `/api/v2/hsm/providers/{id}` | Get provider details |
| PUT | `/api/v2/hsm/providers/{id}` | Update provider config |
| DELETE | `/api/v2/hsm/providers/{id}` | Delete provider |
| POST | `/api/v2/hsm/providers/{id}/test` | Test connection |
| POST | `/api/v2/hsm/providers/{id}/sync` | Read the provider's keys again (**Sync keys**) |
| POST | `/api/v2/hsm/providers/{id}/keys` | Generate a key |
| POST | `/api/v2/hsm/dependencies/install` | Install missing PKCS#11 Python deps (opt-in, `admin:system`, see below) |

#### Runtime dependency installer (`UCM_ALLOW_RUNTIME_PIP`)

Since **v2.142**, `POST /api/v2/hsm/dependencies/install` is **disabled by default** and returns:

```http
403 Forbidden
```

with an error explaining that runtime pip install is disabled and how to opt in.

This closes a remote-code-installation surface in default deployments. The PKCS#11 library (`python-pkcs11`) already ships in UCM's Python environment; what a PKCS#11 HSM needs is the vendor's module (`.so`) on the host. Should an extra Python package be needed:

**Recommended: UCM's own environment**
```bash
# Install into UCM's own environment, then restart UCM
sudo /opt/ucm/venv/bin/pip install <package>
sudo systemctl restart ucm
```

**Opt-in: runtime pip**
```bash
# Add to /etc/ucm/ucm.env (or a systemd drop-in)
UCM_ALLOW_RUNTIME_PIP=1
# On DEB and RPM the service runs with ProtectSystem=strict, so the venv is read-only to it:
# install packages from a shell with /opt/ucm/venv/bin/pip instead

# Restart, then call POST /api/v2/hsm/dependencies/install (the HSM page has no button for it)
sudo systemctl restart ucm
```

For the Docker image, set the env var on the container:
```yaml
services:
  ucm:
    image: neyslim/ultimate-ca-manager:3
    environment:
      - UCM_ALLOW_RUNTIME_PIP=1
```

### Keys

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v2/hsm/keys?provider_id={id}` | List keys for a provider |
| GET | `/api/v2/hsm/keys/{id}` | Key details |
| GET | `/api/v2/hsm/keys/{id}/public` | Public key |
| DELETE | `/api/v2/hsm/keys/{id}` | Destroy a key in the HSM (irreversible; 409 if a CA uses it) |

---

## Docker SoftHSM

The UCM Docker image includes SoftHSM v2 for testing HSM features without physical hardware.

### Auto-Registration

When the `UCM-Default` SoftHSM token is initialized in Docker, UCM automatically registers it as an HSM provider on startup; other tokens are added by hand.

In [FIPS mode](FIPS-Mode) no default token is created: SoftHSM is not a validated module.

In [HA mode](High-Availability) (`UCM_HA=1`) no default token is created either, whatever `HSM_AUTO_INIT` says: a SoftHSM token lives on one node's disk. Creating a SoftHSM provider, pointing a provider at SoftHSM, generating or syncing its keys, and creating a CA on a SoftHSM key or on a local smart card reader (OpenSC, YubiKey PIV) answer `409` `ha_mode`. A SoftHSM provider already in the database is kept, named in a warning at start, and signs only on the node that holds the token. In a cluster, use a network HSM or a cloud key service.

### Persistent tokens (since v2.233)

Tokens live in the data volume, under `/opt/ucm/data/softhsm/tokens`, so a recreated container (an upgrade) keeps every SoftHSM key without an extra volume. Before 2.233 tokens stayed inside the container unless a volume was mounted at `/var/lib/softhsm/tokens`. Keep such a volume mounted for the first start of 2.233 or later: its tokens are copied into the data volume when that one holds none yet, and the `SoftHSM-Default` provider keeps its PIN. Details in [docs/HSM_DOCKER.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/HSM_DOCKER.md).

On DEB and RPM installs the service unit opens the SoftHSM token directory to the service (since v2.233), so creating a SoftHSM key no longer fails with a read-only file system error.

### Manual Setup

```bash
# Inside Docker container (test only: choose your own PINs)
softhsm2-util --init-token --free --label "ucm-token" --pin <user-pin> --so-pin <so-pin>
```

Then add it on the HSM page as a PKCS#11 provider (token label `ucm-token`, user PIN). Only the `UCM-Default` token that the image creates itself is registered automatically, as the `SoftHSM-Default` provider.

---

## Security Considerations

- **FIPS mode** (3.0): a CA bound to an HSM key that FIPS mode refuses (RSA under 2048 bits, of an odd length or over 16384 bits, a curve other than P-256, P-384 and P-521, Ed25519, Ed448 or ML-DSA) issues no certificate and no CRL, and its OCSP answers `unauthorized`; the FIPS readiness check lists these keys (see [FIPS Mode](FIPS-Mode))
- **PIN/secrets** are stored encrypted in the UCM database (Fernet: AES-128-CBC + HMAC-SHA256). Since v2.249 a [backup](Backup-Restore) carries them in the clear inside its encrypted archive and a restore stores them under its own key; a value from an older archive that only the source's key opens is dropped with a log entry asking to enter it again, which names the provider and the field since v2.251, as the restore result does. Editing a provider without retyping its PIN, password, client secret or token keeps the stored one (since v2.233), unless the edit changes where it is sent: since 2.243, changing the library path, token label or slot (PKCS#11), the URL, mount, namespace or TLS check (OpenBao), the vault URL, tenant, client or managed identity (Azure), the project, location or key ring (Google Cloud KMS), or the cluster, region or crypto user (CloudHSM) requires typing the secret again
- **Private keys** stay with the provider: inside the HSM for hardware HSMs, or on the provider side for software-backed services (OpenBao/Vault Transit, software-protected cloud keys)
- **SCEP** cannot use an HSM-backed CA: SCEP needs RSA envelope decryption, which HSM-resident keys do not offer, so UCM refuses SCEP requests for such a CA
- HSM operations are **audited** in UCM's audit log
- Use **network HSMs** (not SoftHSM) for production deployments
- Rotate HSM authentication credentials regularly
- For OpenBao/Vault: use short-lived tokens with minimal policies

---

## Troubleshooting

### Connection Issues

- **PKCS#11:** Verify library path exists and is readable by the UCM process
- **Cloud providers:** Check credentials and network connectivity
- **OpenBao/Vault:** Verify URL, token validity, and Transit engine is enabled

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `PKCS#11 library not found` | Wrong library path | Check path in provider config |
| `Token not found` | Wrong token label or slot | Verify with `softhsm2-util --show-slots` |
| `PIN incorrect` | Wrong PIN | Re-enter PIN in provider settings |
| `Connection refused` | HSM not reachable | Check network and firewall rules |
| `403 Forbidden` | Insufficient permissions | Check token policy (OpenBao/Vault) |
| `mount not found` | Wrong mount path | Verify Transit engine mount path |

---

## Related Documentation

- [CA Management](CA-Management): creating CAs with HSM keys
- [SSH Certificate Authority](SSH-Certificate-Authority): SSH CAs
- [FIPS Mode](FIPS-Mode): HSM keys in FIPS mode
- [High Availability](High-Availability): HSM providers in a cluster
- [Configuration](Configuration): HSM-related settings
- [Architecture](Architecture): system design overview
