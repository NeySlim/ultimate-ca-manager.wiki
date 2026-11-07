# CA Offline Mode

Take a Certificate Authority offline to prevent unauthorized issuance, then restore it later when needed. Available since **UCM v2.153**.

---

## Overview

Offline mode is the recommended posture for **Root CAs** between intermediate-CA signing events. While a CA is offline, UCM blocks all operations that require its private key:

- ❌ Sign CSRs
- ❌ Issue certificates
- ❌ Issue Intermediate CAs
- ❌ Sign new CRLs

The CA certificate (public part) remains fully usable for chain validation and trust-store distribution, and existing CRLs keep being served. OCSP for an offline CA only answers through a delegated OCSP responder whose own key stays online; without one, new OCSP requests for that CA are refused, while responses already cached are served until their nextUpdate.

Taking a CA offline and restoring it requires `write:cas` (Admin and Operator by default). Since 2.243 the file-exported mode, which hands the key to the caller, also requires `read:private_keys`, as a CA key export does: administrators hold it, and a custom role can grant it. A CA that is already offline, revoked or still pending (`409`), or whose key is HSM-backed or not stored in UCM (`400`), cannot be taken offline.

---

## Two Offline Modes

UCM offers two ways to take a CA offline. The choice determines **where the encrypted private key lives** while the CA is offline.

### 1. Password-Protected (key stays in UCM)

The private key is re-wrapped with a password you provide and kept in the UCM database (still master-key encrypted on top). Restore = enter the password.

**Use when**: you want offline protection but expect to bring the CA back online from the same UCM instance occasionally (e.g. quarterly intermediate signing).

### 2. File-Exported (key leaves UCM)

The private key is encrypted with your password, returned as a downloadable PKCS#8 PEM file, and **deleted from the UCM database** (`ca.prv` set to `NULL`). Restore = re-upload the file + password.

**Use when**: you want true cold storage. Move the file to a hardware token, an air-gapped USB drive, a safe, etc.

Only the live database row loses the key. Backups, database dumps, PostgreSQL WAL archives and replicas made before the operation still contain it (under the master key). For a true cold root, delete or re-create those copies once the exported file is verified.

The database change is committed **before** the file is returned. If the download is lost (closed tab, proxy timeout), the key is gone from UCM too. Take a backup just before the operation, and check the downloaded file before you discard that backup:

```bash
openssl pkey -in <ca-name>-offline.key -noout && echo "key OK"   # prompts for the offline password
```

---

## Password Requirements

The offline password must satisfy the UCM password policy:

- Minimum **8 characters** by default (configurable)
- At least one uppercase, one lowercase, one digit, one symbol
- No 4+ character sequential or repeated runs (e.g. `aaaa`, `1234`, `abcd`)

The password is **never stored**. If you lose it:
- Password-protected mode → the CA is unrecoverable, you must delete it
- File-exported mode → the exported file is unusable, you must delete it

---

## Taking a CA Offline

1. Open the CA detail panel (click the CA in the list)
2. Click **Take Offline**
3. Confirm the operation
4. Enter and confirm the offline password
5. Choose a mode:
   - **Keep in UCM** (password-protected)
   - **Download file** (file-exported): your browser downloads `<ca-name>-offline.key` immediately; this is the **only copy** UCM hands out (see the warning above about older backups and lost downloads)
6. The CA list now shows an **Offline** badge in place of the regular status

---

## Restoring a CA

1. Open the offline CA's detail panel
2. Click **Restore**
3. Enter the offline password
4. If the CA was exported to file, also select the previously downloaded `-offline.key` file
5. The CA returns to its previous status (Active, Expired, etc.) and resumes signing

---

## Effect on Operations

| Operation | Online | Offline |
|---|:-:|:-:|
| Sign CSR | ✅ | ❌ |
| Issue end-entity certificate | ✅ | ❌ |
| Issue intermediate CA | ✅ | ❌ |
| Generate new CRL | ✅ | ❌ |
| Upload an externally-generated CRL (since v2.215) | ❌ | ✅ |
| Serve existing CRL via CDP | ✅ | ✅ |
| OCSP responses | ✅ (CA key or delegated responder) | ✅ only through a delegated responder |
| Export CA certificate (public) | ✅ | ✅ |
| View / list / search | ✅ | ✅ |
| Delete | ⚠️ | ⚠️ |

CRL signing requires the CA private key, so plan your CRL refresh window before going offline. Existing CRLs continue to be served until they expire — and since v2.215 a CRL generated next to the offline key can be uploaded to keep the CDP fresh (see below).

### Extended CRL validity for offline CAs (since v2.206)

The CRL validity window accepts up to **1825 days (5 years)** — the CRL/OCSP page offers 90d/180d/1y/3y/5y options. The intended workflow for an offline root:

1. Before taking the CA offline, set a long CRL validity on **CRL/OCSP → CA detail → Full CRL Schedule** (e.g. 3y or 5y)
2. Generate the CRL
3. Take the CA offline — the pre-signed CRL keeps being served for its whole window

The UI warns for any validity beyond one year: relying parties may keep stale revocation data for the full window. If you must revoke a certificate while the root is offline, either upload an externally-generated CRL (since v2.215, see below) or — for a password-protected CA — restore it, revoke, re-sign the CRL, and take it offline again. See [CRL & CDP](CRL-CDP) for details.

Since v2.204, the **CRL scheduler skips offline CAs** entirely (base and delta CRLs) instead of failing on every cycle — a CA offlined in password-protected mode still holds its (passphrase-encrypted) key, which previously made the scheduler select it and error out.

### Uploading an externally-signed CRL (since v2.215)

For a file-exported offline CA the key lives outside UCM — revocations are decided next to that key, and the resulting CRL can be uploaded back so UCM keeps serving fresh revocation data:

1. Revoke the certificate at the offline CA (its own tooling, e.g. `openssl ca -revoke`)
2. Generate the CRL in the air-gapped environment (`openssl ca -gencrl`)
3. Upload it from the **CA detail view → Revocation list (CRL)** (PEM or DER) — the key never goes online

UCM validates the upload before serving it (signature against the CA certificate, issuer match, CRL-number/thisUpdate monotonicity) and serves it at the CA's existing CDP URL; OCSP answers `revoked` for the serials it lists. See [CRL & CDP](CRL-CDP#externally-signed-crls-for-offline--key-less-cas-since-v2215) for details. The same mechanism covers certificate-only CA imports (an external root whose key UCM never had).

---

## Sub-CAs and Hierarchy

Taking a parent CA offline does **not** automatically take its children offline. Each CA is offlined independently.

If you take a Root CA offline, its already-issued Intermediate CAs continue to operate normally — they have their own private keys.

---

## Security Notes

- The offline password is validated server-side against the same policy as user passwords.
- Password-protected mode wraps the key with `BestAvailableEncryption(password)` (PKCS#8) and then, when private key encryption is enabled, applies the UCM master-key wrap on top: two layers of encryption at rest.
- File-exported mode produces a single-layer PKCS#8 PEM (password-encrypted). The master key is **not** part of the export — the file is portable to any PKCS#8-aware tool (`openssl pkcs8`, HSM import utilities, etc.).
- Audit log entries record `ca_offline` (taking offline) and `ca_restored` (restore), with the mode in the details (`mode=password_protected` or `mode=file_exported`).
- The legacy free-text "offline reason" prompt has been removed — the mode itself is the audit record.

---

## Troubleshooting

**"Password does not meet complexity requirements"** — see [Password Requirements](#password-requirements). The error response lists exactly which rules failed.

**"CA is offline" when trying to sign a CSR** — expected. Restore the CA first.

**Restore fails with "Invalid password or corrupted key"** — wrong password, wrong file, or file was modified. There is no recovery path other than deleting the CA.

**Offline badge missing after taking offline** — refresh the page; the list view subscribes to `ucm:data-changed` and should update automatically. If not, check browser console for errors.

---

## See Also

- [CA Management](CA-Management) — general CA operations
- [Security](Security) — encryption model and master key
- [Audit Logs](Audit-Logs) — tracking offline/restore events
