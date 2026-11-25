# FIPS Mode

> Run UCM's cryptography in the validated OpenSSL FIPS Provider.

**Version:** 3.0  
**Delivered as:** Docker image `-fips`, DEB and RPM packages built on a FIPS host

---

## Overview

When deployed as documented on this page, UCM performs its cryptographic operations using the CMVP-validated **OpenSSL FIPS Provider 3.5.9 (certificate #5586)**, or, with the DEB and RPM packages, the FIPS module of the distribution. **UCM itself is not a validated cryptographic module**; the validation applies only to that module, not to UCM or how it is configured.

FIPS mode first appeared in 2.241. UCM 3.0 Phare moves the `-fips` image from the 3.1.2 provider (#4985) to 3.5.9, which also approves ML-DSA, Ed25519 and Ed448: UCM allows an algorithm in FIPS mode when the loaded module approves it. FIPS mode needs two things:

| Piece | Role |
|-------|------|
| The **`-fips` image** (`<version>-fips`, `3-fips`) | Ships the 3.5.9 provider (`fips.so`) and links the libraries that carry UCM's cryptography (cryptography, psycopg, xmlsec, Python's `ssl` and `hashlib`) to the system OpenSSL. The components that do not use it are listed in the [dependency matrix](#dependency-matrix) |
| **`UCM_FIPS=1`** | Turns FIPS mode on: the module is configured at start, checked, and UCM refuses the algorithms the module does not approve |

The same `-fips` image without `UCM_FIPS` runs in standard mode. The standard image with `UCM_FIPS=1` refuses to start.

On RHEL 9 and Ubuntu 24.04 Pro, the DEB and RPM packages can instead run on the FIPS module of the host (see [DEB and RPM packages](#deb-and-rpm-packages)).

| Installation | FIPS module (CMVP certificate) | ML-DSA-44/65/87 | Ed25519, Ed448 |
|---|---|---|---|
| Docker image `-fips` | OpenSSL FIPS Provider 3.5.9 (#5586) | allowed | allowed |
| DEB, Ubuntu 24.04 Pro | Ubuntu 24.04 OpenSSL Cryptographic Module (#5115) | refused | refused |
| RPM, RHEL 9 | Red Hat Enterprise Linux 9 OpenSSL FIPS Provider (#5573) | refused | refused |

RSA keys of an even length from 2048 to 16384 bits and ECDSA on P-256, P-384 and P-521 are allowed on every installation (EST, SCEP and WSTEP enrollment caps RSA at 8192 bits in every mode). FIPS 186-5 approves every such RSA length, but the module validations test only 2048, 3072 and 4096 bits.

---

## Deployment

### Requirements

- Image `neyslim/ultimate-ca-manager:<version>-fips` (also on `ghcr.io/neyslim/ultimate-ca-manager`), for **amd64** and **arm64**. `3-fips` follows every stable 3.x release and never a later major version; `latest-fips` follows the highest stable release
- `UCM_FIPS=1` (also accepted: `true`, `yes`, `on`)
- A writable `/run/ucm` for the container user (uid 1000): the entrypoint writes the module configuration there at every start. The image provides it; with a read-only root filesystem (`--read-only`), mount a tmpfs there, and one on `/tmp`, which UCM needs for temporary files
- The usual volumes: `/opt/ucm/data` and `/etc/ucm` (see [Installation Guide](Installation-Guide))

### Docker

```bash
docker run -d \
  --name ucm \
  -p 8443:8443 \
  -p 8080:8080 \
  -e UCM_FIPS=1 \
  -v ucm-data:/opt/ucm/data \
  -v ucm-config:/etc/ucm \
  neyslim/ultimate-ca-manager:3-fips

# With a read-only root filesystem, add:
#   --read-only --tmpfs /run/ucm:uid=1000 --tmpfs /tmp
```

### Docker Compose

```yaml
services:
  ucm:
    image: neyslim/ultimate-ca-manager:3-fips
    container_name: ucm
    ports:
      - "8443:8443"
      - "8080:8080"
    environment:
      - UCM_FIPS=1
    volumes:
      - ucm-data:/opt/ucm/data
      - ucm-config:/etc/ucm
    # Only with a read-only root filesystem:
    # read_only: true
    # tmpfs:
    #   - /run/ucm:uid=1000
    #   - /tmp

volumes:
  ucm-data:
  ucm-config:
```

### Helm

```bash
helm install ucm oci://ghcr.io/neyslim/charts/ucm --set fips.enabled=true
```

`fips.enabled: true` adds the `-fips` suffix to the image tag (unless the tag already has it), sets `UCM_FIPS=1` and mounts an in-memory volume on `/run/ucm`. The pod refuses to start if the provider is missing, fails its self-tests, or was modified since the image was built.

### Building the image yourself

```bash
docker build --build-arg UCM_FIPS_BUILD=1 -t ucm:fips .
# or
./docker/build.sh --fips
```

The build downloads `openssl-3.5.9.tar.gz`, checks its SHA-256, builds the provider with the commands of its security policy (`./Configure enable-fips`, `make`), keeps only `fips.so` and records the module's integrity value (module-mac) in `/usr/share/ucm/fips-module.mac`. It also compiles cryptography, psycopg (`psycopg[c]`, against the system libpq since v2.252), lxml and xmlsec from source against the system libraries, and fails if any of them still bundles its own OpenSSL or libxml2. Expect a longer build than the standard image. `docker/build.sh --fips` tags the result `<tag>-fips`.

### DEB and RPM packages

On a host in FIPS mode, the packages can use the FIPS module of the distribution instead of the 3.5.9 provider. Supported hosts: **RHEL, AlmaLinux and Rocky Linux 9** (RPM `ucm-el9-VERSION-1.el9.noarch.rpm`) and **Ubuntu 24.04 with Ubuntu Pro** (`sudo pro enable fips-updates`, then reboot). With `UCM_FIPS_BUILD=1`, the package compiles cryptography, psycopg (`psycopg[c]` against the system libpq since v2.252, with the `libpq-dev` or `libpq-devel` headers and compiler already required), lxml and xmlsec against the system OpenSSL; other distributions refuse the option.

RHEL, AlmaLinux and Rocky Linux 9 (on RHEL, enable CodeReady Builder with `sudo subscription-manager repos --enable codeready-builder-for-rhel-9-$(arch)-rpms` instead of the first line):

```bash
sudo dnf config-manager --set-enabled crb
sudo dnf install -y python3.12-devel gcc pkgconf-pkg-config libpq-devel libxml2-devel libxslt-devel \
    openssl-devel xmlsec1-devel xmlsec1-openssl libtool-ltdl-devel rust cargo
sudo install -d -m 750 /etc/ucm && echo 'UCM_FIPS_BUILD=1' | sudo tee /etc/ucm/ucm.env
sudo dnf install ./ucm-el9-VERSION-1.el9.noarch.rpm
```

Ubuntu 24.04 with Ubuntu Pro:

```bash
sudo apt-get install -y gcc pkg-config python3-dev python3-venv libpq-dev libxml2-dev libxslt1-dev \
    zlib1g-dev libssl-dev libxmlsec1-dev libxmlsec1t64-openssl rustc-1.91 cargo-1.91
sudo install -d -m 750 /etc/ucm && echo 'UCM_FIPS_BUILD=1' | sudo tee /etc/ucm/ucm.env
sudo apt install ./ucm_VERSION_all.deb
```

The first build takes about five minutes (log: `/var/log/ucm/fips-build.log`); later installs rebuild a package only when its version changed. When a tool is missing, the installation stops with the command to run and downloads nothing. On a host in FIPS mode, the package adds `UCM_FIPS=1` to `ucm.env` (an explicit `UCM_FIPS=0` is kept) and prints the readiness report. The built-in updater checks the build tools before each update and refuses it when one is missing.

The readiness check runs the same way on a native install:

```bash
cd /opt/ucm/backend && sudo -u ucm bash -c 'set -a; . /etc/ucm/ucm.env; set +a; /opt/ucm/venv/bin/python -m scripts.fips_preflight'
```

---

## What Happens at Startup

With `UCM_FIPS=1`, the entrypoint and then the application check the module before anything is served:

1. **Provider present:** without `fips.so` in the image (standard image), the container stops and says to use the `-fips` variant or remove `UCM_FIPS`
2. **`/run/ucm` writable:** otherwise the container stops and names the tmpfs to mount
3. **`openssl fipsinstall -pedantic`** runs on the machine at every start and writes the module configuration with the settings its security policy requires in the approved mode; it runs the module's self-tests, and a failure stops the container. The module's integrity value must match the one recorded when the image was built (`/usr/share/ucm/fips-module.mac`): when it differs, or the record is missing or malformed, the container stops and the published image has to be pulled again. The entrypoint then checks that `security-checks`, `conditional-errors`, `tls1-prf-ems-check` and `drbg-no-trunc-md` are set to 1, and stops otherwise. `OPENSSL_MODULES` set to anything but the checked module's directory also stops it
4. **OpenSSL configuration:** `fips` and `base` providers, `default_properties = fips=yes` (approved algorithms only), and TLS groups limited to the hybrid post-quantum groups X25519MLKEM768, SecP256r1MLKEM768 and SecP384r1MLKEM1024, then P-256, P-384, P-521 and ffdhe2048 to ffdhe4096, for every TLS context of the process. The entrypoint also sets `PGGSSENCMODE=disable` unless it is already set
5. **Pre-checks:** the `fips` provider is active, MD5 is refused, SHA-256 works, and Python's `hashlib` reports FIPS mode
6. **Application checks**, after which UCM logs the reason and exits on any failure:
   - both `cryptography` and `hashlib` run on the FIPS provider; approved operations (ECDSA P-256, AES-GCM, PBKDF2) work, MD5 in `cryptography` and scrypt in `hashlib` fail, and each of Ed25519, Ed448 and ML-DSA that the module approves signs and verifies
   - an in-memory TLS handshake fails on X25519 alone and on X448 alone, and succeeds on P-256
   - on the OpenSSL FIPS Provider, `security-checks`, `tls1-prf-ems-check` and `drbg-no-trunc-md` report 1 (a distribution module follows its own security policy and is not checked here)
   - PostgreSQL over TCP uses `sslmode=require` or stricter, and neither `gssencmode` in `DATABASE_URL` nor `PGGSSENCMODE` asks for anything other than `disable`. UCM then sets `PGGSSENCMODE=disable` for itself and for `pg_dump`

When everything passes, the log shows:

```
FIPS mode active: OpenSSL FIPS Provider 3.5.9 (library OpenSSL 3.5.x ...)
```

UCM then runs the blocker checks of the readiness check (see [Switching](#switching-an-existing-instance-to-fips-mode)) and logs each blocker as an error with its remedy, at every start; it still starts and refuses each affected operation when it is used. In HA mode every node logs its own.

The entrypoint also forces `HSM_AUTO_INIT=false`: no default SoftHSM token is created in FIPS mode (see [Limitations](#limitations)).

---

## Verifying FIPS Mode

**Health endpoint** (no authentication):

```bash
curl -sk https://localhost:8443/api/v2/health
# {"status": "ok", ..., "fips_active": true}
```

`fips_active` is `true` only when `UCM_FIPS=1` is set and the provider is active.

**Service status** (authenticated): `GET /api/v2/system/service/status` includes a `crypto` block:

```json
"crypto": {
  "fips_requested": true,
  "fips_active": true,
  "provider_active": true,
  "library": "OpenSSL 3.5.x ...",
  "provider": {"name": "OpenSSL FIPS Provider", "version": "3.5.9", "buildinfo": "3.5.9"},
  "module_settings": {"security-checks": 1, "tls1-prf-ems-check": 1, "drbg-no-trunc-md": 1},
  "blockers": [],
  "blockers_checked_at": "..."
}
```

`blockers` lists the blockers found at the last start, with their time in `blockers_checked_at`. `module_settings` lists the approved-mode settings as the provider reports them (`null` for one it does not report; `provider` and `module_settings` are `null` without an active provider). UCM refuses to start when one of them is not 1 on the OpenSSL FIPS Provider; a distribution module follows its own security policy.

**From inside the container:** the entrypoint sets `OPENSSL_CONF` for UCM's own process only, so name it in `docker exec`:

```bash
docker exec -e OPENSSL_CONF=/run/ucm/openssl-fips.cnf ucm openssl list -providers
# Providers:
#   base
#     name: OpenSSL Base Provider
#     ...
#   fips
#     name: OpenSSL FIPS Provider
#     version: 3.5.9
#     status: active

docker exec -e OPENSSL_CONF=/run/ucm/openssl-fips.cnf ucm sh -c 'echo x | openssl md5'
# must fail: MD5 is not in the module
```

---

## What Changes in FIPS Mode

A refused operation usually answers HTTP 400 with the problem type `urn:ucm:problem:fips-restricted` and a message of the form `<feature> not available in FIPS mode`; a few refusals give their own message (Argon2id restore, NTLM channel, SSH deployment). Protocol endpoints answer in their own terms (SCEP `badAlg`, or 503 for a SCEP CA whose key is refused; OCSP `unauthorized`). In the web interface, forms stop offering what FIPS mode refuses (Brainpool curves, for example, and Ed25519, Ed448 or ML-DSA when the module does not approve them), and the Policies page shows a FIPS rules notice.

| Feature | In FIPS mode | Alternative |
|---------|--------------|-------------|
| **Ed25519 and Ed448 keys** (X.509 CAs and certificates, SSH CAs, OCSP responders) | Allowed with the `-fips` image, whose 3.5.9 module approves them. Refused on the DEB and RPM packages, whose modules do not: at creation and import (Smart Import and the converter refuse such a file before parsing it), and existing objects stay in the database but cannot sign (CRL, OCSP, SCEP and renewal answer a clear error naming the CA or certificate). Ed25519 SSH keys of deployment targets and Ed25519 host keys stay refused everywhere: paramiko handles them with libsodium, outside the module | ECDSA P-256, P-384, P-521 or RSA. Where the module does not approve Ed25519, the SSH CA and SSH user keys default to **ECDSA P-256**; deploy keys always do in FIPS mode |
| **ML-DSA keys** (ML-DSA-44, -65, -87) | Allowed with the `-fips` image; refused on the DEB and RPM packages | RSA or NIST ECDSA |
| **SLH-DSA keys** | Refused: the module approves them, but the Python cryptography library does not provide them | ML-DSA, RSA or NIST ECDSA |
| **RSA of an odd length, below 2048 or above 16384 bits; curves other than P-256/P-384/P-521** | Refused at issuance, for OCSP responder and TSA signer keys, and for HSM signatures | RSA of an even length from 2048 to 16384 bits; NIST P-256, P-384, P-521 |
| **HSM and OpenBao keys** | Only RSA of an even length from 2048 to 16384 bits and ECDSA P-256, P-384 and P-521: the provider signs, not the module. Since 3.0 a CA bound to another key (ML-DSA and EdDSA included) issues no certificate and no CRL, and its OCSP answers `unauthorized`, unless a valid delegated responder answers for it | Move the CA to an approved key before the switch |
| **HMAC keys under 14 bytes** (112 bits) | Refused with the FIPS reason: a webhook secret or TSIG key when saved; a webhook secret, Constellix, DNS Made Easy, INWX or Tencent Cloud secret, external EAB key or `SECRET_KEY` when used. A short `SECRET_KEY` makes every sign-in fail | Longer secrets. The readiness check lists them (`hmac.short_secret`, and the blocker `session.short_secret_key`) |
| **SHA-1 signatures** | The FIPS mode system policy allows SHA-256, SHA-384 and SHA-512 only; SCEP requests signed with SHA-1 are refused with `badAlg` (the FIPS reason is only in the log) | SHA-256 or stronger. SHA-1 as a plain digest stays (OCSP CertID, SHA-1 fingerprint) |
| **MD5 fingerprint** | Not computed: the `md5` field is `null` | SHA-256 (or SHA-1) fingerprint |
| **TSIG `hmac-md5`** (RFC 2136 DNS provider) | Not offered; creating or switching a provider to it is refused, and an existing one sends nothing | `hmac-sha256` or another SHA-2 TSIG algorithm |
| **PKCS#12 legacy export** (3DES/SHA-1) | Refused | Default PKCS#12 export (AES-256), or PEM |
| **JKS export** | Refused | PKCS#12 (default mode), which Java reads as a keystore |
| **PKCS#12 import** | Refused: the module has no PKCS#12 key derivation, so no archive's MAC can be verified | Import the certificate as PEM and the private key as PEM or encrypted PKCS#8 |
| **Argon2id backups** | New backups use PBKDF2; requesting `"kdf": "argon2id"` is refused, and an Argon2id archive cannot be restored | On the standard instance, create a backup with `"kdf": "pbkdf2"` (API, see [Backup and Restore](Backup-Restore)), and set **Key derivation** of scheduled backups to PBKDF2 |
| **scrypt password hashes** (from before v2.240) | Cannot be verified: the login fails and the password must be reset | Before switching, have each local user log in once on v2.240 or later: the hash is replaced with PBKDF2 at login |
| **SCEP** | 3DES content encryption and PKCS#1 v1.5 key transport are refused (`badAlg`); GetCACaps announces nothing refused, and replies never use PKCS#1 v1.5 | Clients using RSA-OAEP and AES are served |
| **TLS key exchange** (HTTPS server and UCM's TLS clients) | X25519 and X448 alone are neither offered nor accepted. The `-fips` image offers the hybrid groups X25519MLKEM768, SecP256r1MLKEM768 and SecP384r1MLKEM1024, then P-256, P-384, P-521 and ffdhe2048 to ffdhe4096. In the `-fips` image, TLS 1.2 without Extended Master Secret is refused in both directions: a client that does not send it cannot connect, and an outgoing connection (ACME server, LDAP, SMTP, webhook, DNS API, PostgreSQL) to such a server fails | Peers that support one of these groups, and Extended Master Secret with TLS 1.2. With the DEB and RPM packages, the groups follow the host's configuration, and UCM refuses to start if TLS still accepts X25519 or X448 |
| **SSH deployment** | Deployments negotiate only ECDSA or RSA (SHA-2) host keys, ECDH on P-256, P-384 or P-521, AES and HMAC-SHA-1/SHA-2. A target that offers only an Ed25519 host key or only Diffie-Hellman key exchange is refused with a message naming what is missing; a target pinned to an Ed25519 host key fails until its pin is reset | Give the host an ECDSA or RSA host key, then reset the pinned host key of the target: the next connection pins that key (see [Deploy Hooks](Deploy-Hooks#host-key-pinning-trust-on-first-use)) |
| **NTLM to a Microsoft AD CS** (WinRM admin channel) | Testing or saving an NTLM channel is refused; a stored NTLM channel is not opened | Turn the WinRM channel off, or use Kerberos where it is allowed (next row) |
| **Kerberos** (Microsoft CA connections and their WinRM channel, the Kerberos binding of Windows autoenrollment) | Allowed only when the `libk5crypto` that UCM loads hands its cryptography to the system OpenSSL, as on RHEL. The Docker images' Debian library does its own, so a Microsoft CA Kerberos sign-in answers `400` and the XCEP and WSTEP Kerberos endpoints answer `503` and are no longer advertised | Certificate or Basic authentication to the Microsoft CA; the UsernamePassword or Certificate binding for Windows enrollment. The readiness check lists them (`msca.kerberos_outside_fips`, `kerberos.acceptor_outside_fips`) |
| **OpenBao / Vault Transit keys** | Ed25519 and ChaCha20-Poly1305 Transit keys are not listed | RSA or ECDSA Transit keys |
| **Issuance policy** | An implicit **FIPS mode** system policy applies ahead of all others on every issuance path: RSA of an even length from 2048 to 16384 bits, EC P-256 to P-521, and Ed25519, Ed448 and ML-DSA when the module approves them; SHA-256 to SHA-512 signatures. It cannot be edited; your [policies](Approval-Workflows#policies) can only narrow it, and saving a policy that allows a key type the module does not approve is refused | |
| **Key generation and randomness** | RSA and EC keys are generated by `openssl genpkey` on the module. The salts, IVs and nonces of backups and of the EST and SCEP envelopes come from the module's DRBG; the encryption of stored private keys and secrets (Fernet) takes its IV from the kernel, as do tokens, TOTP seeds and challenges (see [Outside the module](#outside-the-module)) | |

### Dependency matrix

In the `-fips` image, every component listed as "System OpenSSL" is linked to the image's OpenSSL 3.5 library, which loads the OpenSSL FIPS Provider 3.5.9 (the validated module). With the DEB and RPM packages built with `UCM_FIPS_BUILD=1`, the same libraries are linked to the distribution's OpenSSL and its FIPS module. Rows marked **outside the module** are detailed below the table.

| Component | Used in UCM for | Cryptographic path | In FIPS mode |
|---|---|---|---|
| **cryptography** (pyca), built from source | Certificate, CRL, OCSP, TSA, SCEP and EST signing; CSRs; SSH CA; ACME JWS; OIDC ID token checks; backup encryption (AES-GCM, PBKDF2); Fernet | System OpenSSL | In the module. MD5 and X25519 alone refused; Ed25519, Ed448 and ML-DSA allowed when the module approves them |
| **openssl** command | RSA and EC key generation (`genpkey`), PKCS#7 certificate bundles | System OpenSSL | In the module |
| **Python `ssl`** (gunicorn, requests/urllib3, ldap3, smtplib, redis) | HTTPS server; TLS clients (ACME, OIDC, OpenBao, Azure, webhooks, DNS APIs, LDAPS/StartTLS, SMTP, Redis) | System OpenSSL | In the module. X25519 and X448 refused (see TLS key exchange above) |
| **Python `hashlib` / `hmac`** | Password hashes (PBKDF2-HMAC-SHA256), HMACs (webhooks, CSRF, TSIG, DNS provider APIs), digests | System OpenSSL | In the module. scrypt refused. Python falls back to its own MD5 when OpenSSL refuses it; UCM does not use MD5 in FIPS mode |
| **`ssl.RAND_bytes`** | Backup salts and nonces, EST and SCEP content keys and IVs, master key and ACME EAB key generation | Module DRBG | In the module |
| **`secrets` / `os.urandom`** | Session IDs, CSRF and API tokens and other random tokens, TOTP seeds, WebAuthn challenges, SCEP sender nonces, PKCS#11 key IDs, Fernet IVs | Kernel random generator | **Outside the module** |
| **psycopg 3** (`psycopg[c]` from source, since v2.252), **libpq**, `pg_dump` | PostgreSQL connection and backups | System libpq and OpenSSL | In the module. TCP without `sslmode=require` or stricter refused at startup; GSSAPI encryption turned off |
| **xmlsec** (from source), **python3-saml** | SAML signature checks; WS-Security signatures (WSTEP renewal) | System libxmlsec1-openssl and OpenSSL | In the module. SHA-1 XML signatures rejected |
| **ldap3** | LDAP and Active Directory lookups and login | Python `ssl`, simple bind | In the module |
| **pyotp** | TOTP (2FA) | Python `hmac` (HMAC-SHA-1) | In the module; the seed comes from the kernel |
| **webauthn**, **pyOpenSSL** | WebAuthn (ES256, RS256) | cryptography and system OpenSSL | In the module |
| **josepy**, **PyJWT**, **msal** | ACME JWS; Azure sign-in | cryptography and Python `ssl` | In the module |
| **Fernet** (cryptography) | Private keys and integration secrets at rest | System OpenSSL (AES-128-CBC, HMAC-SHA-256) | In the module. Optional: without a master key, private keys are stored unencrypted, and the FIPS preflight warns about it |
| **dnspython** | TSIG for RFC 2136 DNS updates | Python `hmac` | In the module. `hmac-md5` refused |
| **paramiko** | SSH and SFTP certificate deployment | ECDH, ECDSA, RSA, AES and HMAC through cryptography and `hmac` | In the module. Ed25519 host keys and Diffie-Hellman key exchange, which paramiko runs outside OpenSSL, are not negotiated |
| **PyNaCl** (libsodium) | Ed25519 SSH keys in paramiko | Own implementation | Not reached: Ed25519 deploy keys are refused and Ed25519 host keys are not negotiated |
| **bcrypt** | Passphrase-protected OpenSSH keys in paramiko | Own implementation | Not reached: UCM never passes a passphrase |
| **argon2-cffi** | Argon2id backup key derivation | Own implementation | Refused (backup and restore) |
| **pyjks**, **pycryptodomex** | JKS export | Own implementation | Refused |
| **pyspnego**, **requests-ntlm** | NTLM for the AD CS WinRM channel | Own MD4, RC4 through cryptography | Refused |
| **grpcio** (google-cloud-kms) | TLS to Google Cloud KMS | Bundled BoringSSL | **Outside the module**; the FIPS preflight warns about it |
| **MIT Kerberos** (libkrb5) | GSSAPI for libpq; Kerberos for WSTEP, XCEP, Microsoft CA connections and WinRM | Its own cryptography in the image (not OpenSSL); the system OpenSSL on RHEL | Refused in FIPS mode unless `libk5crypto` is linked to the system OpenSSL; PostgreSQL's GSSAPI authentication stays **outside the module** |
| **python-pkcs11** | HSM-backed CA keys | The HSM's PKCS#11 module | Outside OpenSSL: the HSM's own validation applies |
| **SoftHSM** | Software PKCS#11 token | System OpenSSL, inside a module that is not validated | **Outside the module**: no default token, no new provider unless `UCM_FIPS_ALLOW_SOFTHSM=1`; one configured before the switch still works, and the FIPS preflight warns about it |
| asn1crypto, pyasn1, pkilint, cbor2, lxml, SQLite, OpenSSH `ssh-keygen -k` | ASN.1, CBOR and XML parsing, certificate linting, database, SSH revocation lists | No cryptography | Not cryptographic |

### Outside the module

In FIPS mode, these components perform authentication or cryptographic generation outside the validated module:

- **Kernel random generator** (`secrets`, `os.urandom`): session IDs, CSRF and API tokens, TOTP seeds, WebAuthn challenges, SCEP sender nonces, PKCS#11 key IDs and the IVs of Fernet encryption. Keys, salts and nonces of backups and of EST and SCEP envelopes come from the module's DRBG.
- **Google Cloud KMS:** its gRPC client carries its own TLS (BoringSSL). It is not refused; the FIPS preflight warns about it. Signing happens in Cloud KMS.
- **Kerberos:** in the image, the Kerberos library has its own cryptography, so FIPS mode refuses Kerberos to a Microsoft CA and the Kerberos binding of Windows enrollment there. UCM turns GSSAPI encryption off for PostgreSQL, but a PostgreSQL server that requires GSSAPI authentication (`gss` in `pg_hba.conf`) still authenticates through libpq's own Kerberos library, which UCM neither inspects nor refuses: authenticate UCM's database account with SCRAM or a client certificate in FIPS mode.
- **HMAC outside the module's key check:** TSIG (dnspython), TOTP codes (pyotp) and Fernet tokens compute HMAC in OpenSSL around the module's digests, where the module checks no key length; for TSIG keys only UCM's own 14-byte check, at save, applies.
- **SoftHSM:** its operations run on the system OpenSSL, but SoftHSM itself (key storage, PIN protection) is not a validated module.
- **External HSMs and cloud key services** (PKCS#11, Azure Key Vault, OpenBao) sign under their own validation, if any: check it (see [HSM Support](HSM-Support)).

---

## Switching an Existing Instance to FIPS Mode

1. **Upgrade the standard instance** to 3.0, on the standard image, and check that it runs normally.
2. **Run the FIPS preflight**, which lists what FIPS mode would refuse on this instance and changes nothing: **Settings > About > Check FIPS readiness**, `GET /api/v2/system/fips-preflight` (permission `admin:system`), or from the command line:
   ```bash
   docker exec -u ucm -w /opt/ucm/backend ucm python -m scripts.fips_preflight          # add --json for JSON
   ```
   Run it with the `-fips` image, without `UCM_FIPS`: it then judges EdDSA and ML-DSA keys by that image's module. Without a FIPS module the check lists them as refused and says so (`module_known: false`). Each finding is a blocker, a warning or an information, with a remedy. The command exits with 0 when nothing blocks, 1 with blockers, 2 when a check could not run. On an instance already in FIPS mode, add `-e OPENSSL_CONF=/run/ucm/openssl-fips.cnf` to `docker exec`: without it the command runs outside the module, reports a `fips.provider` error and exits with 2.
3. **Replace what FIPS mode refuses:** on the DEB and RPM packages, Ed25519, Ed448 and ML-DSA CAs and SSH CAs (create ECDSA or RSA replacements and reissue); everywhere, HSM keys FIPS mode refuses (`hsm.unapproved_keys`), Ed25519 deploy keys, deploy targets pinned to an Ed25519 host key (reset the pin), TSIG `hmac-md5` DNS providers, HMAC secrets under 14 bytes and a short `SECRET_KEY`, NTLM admin channels to AD CS and Kerberos connections where the Kerberos library is not on the system OpenSSL (see the table above), SCEP clients that only send 3DES or PKCS#1 v1.5, policies that allow a key type the module does not approve, `gssencmode` or `PGGSSENCMODE` set to anything other than `disable`. The preflight also warns when private keys are stored without a master key.
4. **Refresh password hashes:** every local user logs in once (the scrypt hash is replaced at login). 2FA backup codes generated before v2.240 and EST, WSTEP and XCEP passwords set before v2.240 are not replaced at use: regenerate the codes and set the passwords again.
5. **Back up with PBKDF2**, so that the FIPS instance can restore the archive:
   ```bash
   POST /api/v2/system/backup/create
   {"password": "...", "kdf": "pbkdf2"}
   ```
   Set **Key derivation** of scheduled backups to PBKDF2 too. Keep a copy of both volumes as well (see [Backup and Restore](Backup-Restore#docker-backup)).
6. **Switch the image** to `<version>-fips` with the same volumes, add `UCM_FIPS=1` (and the `/run/ucm` and `/tmp` tmpfs if the root filesystem is read-only).
7. **Verify:** the startup log line, `fips_active: true` on `/api/v2/health`, then issue a test certificate from each CA you use.

To go back, remove `UCM_FIPS` (the `-fips` image then runs in standard mode) or return to the standard image. Backups and password hashes written in FIPS mode use PBKDF2, which a standard instance reads.

**From a 2.x FIPS instance.** Pulling the 3.x `-fips` image changes the module from 3.1.2 (#4985) to 3.5.9 (#5586) with nothing to do: the instance starts with its keys, CAs and backups. 3.0 adds rules (HSM keys, HMAC secrets under 14 bytes, Kerberos): read the blockers logged at the first start, or run the readiness check, and check that TLS 1.2 peers send Extended Master Secret. A key of a type that only 3.5.9 approves does not load if the image is rebuilt on 3.1.2.

---

## Limitations

- **UCM is not a validated module, it is an application.** Only the module holds a validation (OpenSSL FIPS Provider 3.5.9, CMVP #5586, in the image). Whether a deployment meets your requirements for certification is your assessment.
- **Operational environment.** The image is based on **Debian 13**, and the **arm64** image runs on Linux aarch64: neither is among the tested configurations of certificate #5586. The module runs there on platforms outside its tested configurations: what the CMVP calls user affirmation, which extends no validation to them. The library is the system OpenSSL 3.5 of Debian 13; the validated part is the provider it loads.
- **Windows and macOS hosts.** Docker Desktop runs the `-fips` image in a Linux virtual machine: UCM's cryptography runs in the image's provider on that machine's kernel, not in the validated module of the host. The host's validated module only applies to the host's own programs that talk to UCM, such as a browser or `certutil`. The image was tested under Docker Desktop (WSL 2) on Windows 11 with the Windows FIPS policy enabled: startup in FIPS mode, the API, Windows TLS clients in FIPS mode (TLS 1.3 and 1.2) and `certutil -verify` of EC and RSA chains with CRL and OCSP checks. It has not been tested on macOS yet.
- **Entropy.** The module expects an entropy source supplied by its environment, outside the module boundary. The image relies on the host kernel's entropy (with Docker Desktop, the kernel of its Linux virtual machine), through OpenSSL.
- **SoftHSM is not a validated module.** In FIPS mode no default SoftHSM token is created, and a new SoftHSM provider is refused unless `UCM_FIPS_ALLOW_SOFTHSM=1` is set for a test setup. A SoftHSM provider configured before the switch still works, but its keys are not protected by a validated module, and the HSM page says so.
- **PKCS#11 module.** A connection test records what the PKCS#11 library reports (library, manufacturer, library and firmware versions); the HSM page shows it next to the provider's declared certification. UCM does not verify the module's validation: check its certificate with the vendor.
- **External HSMs** carry their own validation: with an HSM-backed CA, signatures are made by the HSM, so check that HSM's certificate and mode (see [HSM Support](HSM-Support)).
- **DEB and RPM packages** run on the FIPS module of the distribution, whose validation is the distribution's: check its certificate and the configurations it covers for your release. Without `UCM_FIPS_BUILD=1`, the packages install Python wheels that bundle their own OpenSSL, and `UCM_FIPS=1` refuses to start. Ubuntu 22.04 is not supported.
- **PostgreSQL:** in the `-fips` image, psycopg 3 (`psycopg[c]`) is linked to the system libpq and OpenSSL. In FIPS mode, UCM refuses to start when `DATABASE_URL` reaches PostgreSQL over TCP without `sslmode=require` or stricter, or when `gssencmode` or `PGGSSENCMODE` asks for GSSAPI encryption; use `verify-full` when the server certificate can be checked. A server on the same host can be reached through its Unix socket instead, which needs no TLS: `DATABASE_URL=postgresql://ucm:<password>@/ucm?host=/var/run/postgresql`. See [Database Backend](Database-Backend).

---

## Compliance Frameworks

In FIPS mode, UCM performs its cryptographic operations in a CMVP-validated module: the OpenSSL FIPS Provider 3.5.9 (certificate #5586) in the `-fips` image, or the FIPS module of the distribution with the DEB and RPM packages. Record the module's CMVP certificate in your register, with the systems that rely on it. UCM itself is not a validated cryptographic module and is not FIPS certified.

- **NIST SP 800-53 Rev. 5 (FedRAMP), SC-13:** a validated module is necessary but not sufficient. Authorization covers the whole system, including its environment, its operations and the provider's development controls.
- **NIST SP 800-171 Rev. 2 (CMMC Level 2), 3.13.11:** the requirement is FIPS-validated cryptography to protect CUI; FIPS mode helps meet it when the deployment is configured and operated as documented on this page.
- **Outside the US and Canada**, FIPS mode is supporting evidence at most (Australia's ISM, Germany's BSI TR-02102, France's ANSSI guide PG-083), and it does not cover national algorithm suites such as SM2/SM3/SM4 or GOST, which UCM does not implement today.

Whether a deployment meets a given framework depends on that framework and on how your organization supports it.

For the European references named above, UCM also offers per-CA [compliance profiles](Compliance-Profiles) aligned with ANSSI PG-083, BSI TR-02102-1 and the ECCG agreed mechanisms; they combine with FIPS mode by intersection.

---

## Related Documentation

- [Compliance Profiles](Compliance-Profiles): ANSSI, BSI and EU ACM profiles per CA
- [Security](Security): password hashing, key protection
- [HSM Support](HSM-Support): HSM-backed CA keys
- [Backup and Restore](Backup-Restore): backup encryption and KDF
- [Installation Guide](Installation-Guide): Docker volumes and environment
- [Microsoft CA](Microsoft-CA-Integration): WinRM admin channel transports
