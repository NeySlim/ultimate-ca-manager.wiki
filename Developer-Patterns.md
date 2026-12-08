# Developer Patterns

**Version:** 3.7

Reusable backend helpers and conventions every contributor must follow when touching `backend/api/v2/*`, `backend/services/*`, or any code that handles credentials, encryption keys, database transactions, or state that several HA nodes share.

This page documents the **canonical helpers** and explains **what each helper exists to prevent**, so reviewers can spot regressions in PRs. The first ones date from 2.142 to 2.144; the HA, sorting and integration-secret helpers are new in 3.0.

---

## Table of Contents

- [Why these helpers exist](#why-these-helpers-exist)
- [PEM key load/store: `utils.key_codec`](#pem-key-loadstore-utilskey_codec)
- [Database commits: `utils.db_transaction`](#database-commits-utilsdb_transaction)
- [Symmetric encryption at rest: `security.encryption` and `utils.encryption`](#symmetric-encryption-at-rest-securityencryption-and-utilsencryption)
- [Trusted-proxy gating: `utils.trusted_proxy`](#trusted-proxy-gating-utilstrusted_proxy)
- [SSRF outbound checks: `utils.ssrf_protection`](#ssrf-outbound-checks-utilsssrf_protection)
- [API response shape: `utils.response`](#api-response-shape-utilsresponse)
- [Sorting server-paged lists: `utils.pagination`](#sorting-server-paged-lists-utilspagination)
- [High availability: `utils.ha` and `services.cluster_commands`](#high-availability-utilsha-and-servicescluster_commands)
- [Default-deny opt-in pattern](#default-deny-opt-in-pattern)
- [Pre-commit checklist](#pre-commit-checklist)

---

## Why these helpers exist

Several production incidents in the v2.140 → v2.143 window were caused by **the same code pattern being inlined in many places** with subtle drift between sites:

| Issue | Pattern that drifted | Helper introduced |
|---|---|---|
| #103, #104 | Migration runner connection contract on PostgreSQL | (fixed inline; tests added) |
| #105 | Mixed `encrypt()` (base64-input) vs `encrypt_string()` (text-input) on PEM blobs | `encrypt_text()` / `decrypt_text()` |
| latent | `base64.b64decode(decrypt_private_key(model.prv))` repeated 26× with no error context | `utils.key_codec.load_pem_bytes()` |
| latent | Bare `db.session.commit()` in service layer with no rollback on `IntegrityError` | `utils.db_transaction.commit_or_rollback()` |
| latent | Bare `db.session.commit()` in API handlers | `utils.db_transaction.safe_commit()` |
| #106-class | Silent `except Exception: pass` in auth/CSRF/email/syslog made post-mortems impossible | `logger.warning(..., exc_info=True)` everywhere |

**Rule of thumb:** if you're about to write `base64.b64decode(decrypt_private_key(...))` or `db.session.commit()` or `except Exception: pass`, stop. There is a helper. Use it.

---

## PEM key load/store: `utils.key_codec`

### Problem this prevents

Before v2.144, every site that had to materialise a stored private key did this:

```python
import base64
from security.encryption import decrypt_private_key
pem = base64.b64decode(decrypt_private_key(ca.prv))
key = serialization.load_pem_private_key(pem, password=None, backend=default_backend())
```

Drift symptoms in production:
- When `ca.prv` is malformed (corruption, manual DB edit, restore from a different `KEY_ENCRYPTION_KEY`), the inline pattern raised `binascii.Error: Invalid base64-encoded string` with **no indication of which CA / certificate**.
- Some sites wrapped it in `try/except`, others didn't. Some logged the model id, others the model object's `__repr__`.
- 26 import sites for `base64` + `security.encryption` that were really doing one thing.

### How to use

```python
from utils.key_codec import load_pem_bytes, store_pem_bytes
from cryptography.hazmat.backends import default_backend
from cryptography.hazmat.primitives import serialization

# Load: always pass a context string for diagnostic errors.
pem = load_pem_bytes(ca.prv, context=f"CA {ca.id}")
key = serialization.load_pem_private_key(pem, password=None, backend=default_backend())

# Store: symmetric inverse.
ca.prv = store_pem_bytes(pem_bytes)
```

`load_pem_bytes()`:
- Accepts the wire format (`base64(encrypt_private_key(pem))`) used by `CA.prv` and `Certificate.prv`.
- Raises `ValueError` with the supplied `context` (`"CA 42"`, `"certificate 17"`, `"SCEP CA 3"`), **never** an opaque `binascii.Error`.
- Tolerates plaintext PEM round-trips through the v2.143 passthrough fix in `decrypt_private_key()`.

### When NOT to use

- HSM-backed CAs: call [`services.hsm.ca_key_loader.get_ca_signing_key(ca)`](https://github.com/NeySlim/ultimate-ca-manager/blob/main/backend/services/hsm/ca_key_loader.py) instead. It transparently returns either the local PEM key or an `HsmRSAPrivateKey` / `HsmECPrivateKey` wrapper depending on whether `ca.hsm_key_id` is set.

### Test coverage

`backend/tests/test_key_codec.py`: tests including a `TestEquivalenceWithLegacyPattern` class that asserts byte-for-byte parity with the inline pattern, both with and without `KEY_ENCRYPTION_KEY` set.

---

## Database commits: `utils.db_transaction`

### Problem this prevents

A bare `db.session.commit()` that hits a constraint violation leaves the SQLAlchemy session in an aborted state. The next query in the same request raises `InvalidRequestError: This Session's transaction has been rolled back due to a previous exception`. Before v2.144:

- 10 sites in `auth/unified.py`, `services/mtls_auth_service.py`, `services/webauthn_service.py` had this bug latent.
- The HTTP 500 had nothing to do with the original `IntegrityError`; debugging required reading the gunicorn error log line by line.

### Two helpers, two layers

| Helper | Location | Returns | Use in |
|---|---|---|---|
| `commit_or_rollback(logger, msg)` | `utils/db_transaction.py` | `bool` (True = success) | service layer, background jobs, anywhere that doesn't return a Flask response |
| `safe_commit(logger, msg, on_conflict=None)` | `utils/db_transaction.py` | `(ok, response)`: `(True, None)` or `(False, error_response(msg, 500))` | `api/v2/*` handlers |

`safe_commit` takes an optional `on_conflict` callable: after the rollback of an `IntegrityError` (a constraint a concurrent request won first, on another worker or another HA node), the response it returns answers instead of the 500, typically a 409 naming what is taken.

### How to use: service layer

```python
from utils.db_transaction import commit_or_rollback

def link_mtls_certificate(user, certificate):
    user.mtls_certificate_id = certificate.id
    if not commit_or_rollback(logger, "Failed to link the mTLS certificate"):
        # Already rolled back. Logged with exc_info=True. Caller decides what to do.
        return False
    return True
```

### How to use: API handler

```python
from utils.db_transaction import safe_commit

@bp.route('/things', methods=['POST'])
@require_auth(['write:things'])
@require_json_body
def create_thing():
    thing = Thing(**request.json)
    db.session.add(thing)
    ok, err = safe_commit(logger, 'Failed to create thing')
    if not ok:
        return err
    return created_response(data=thing.to_dict())
```

### Test coverage

`backend/tests/test_db_transaction.py`: success, `IntegrityError` rollback, double-call idempotency.

### A busy SQLite database

Since 3.0 SQLite runs in WAL mode, and a write that meets another one waits up to 5 seconds without holding the web worker. A request whose write still meets the lock answers `503` with `Retry-After` and the problem type `urn:ucm:problem:database-busy` (`utils/sqlite_wait.py`), instead of a 500: do not catch `database is locked` yourself to turn it into a 500; a route that turns the error into another status keeps it. On PostgreSQL, a block that may meet a deadlock runs in `deadlock_savepoint()` and checks `is_deadlock(exc)` to stage the work again.

---

## Symmetric encryption at rest: `security.encryption` and `utils.encryption`

UCM encrypts secrets under two keys:

- **The master key** (`security/encryption.py`): `master.key` or `KEY_ENCRYPTION_KEY` is the KEK. Since 3.0 it wraps data keys (DEKs) stored in the database, and private keys and the other values of `MASTER_KEY_COLUMNS` are encrypted under the active DEK; an administrator rotates the DEK from Settings → Security without changing the KEK.
- **The database encryption key** (`utils/encryption.py`): `UCM_DB_ENCRYPTION_KEY`, else a key derived from the machine id, encrypts the integration secrets (DNS provider, LDAP, SMTP, SSO, webhook, ACME EAB and TSIG, Microsoft CA and HSM credentials). It is required, and identical on every node, in HA.

| Category | Helper pair | Wire format |
|---|---|---|
| Private key blobs (`CA.prv`, `Certificate.prv`), base64 input | `encrypt_private_key()` / `decrypt_private_key()` | `b64(MARKER + Fernet token of base64-input)` |
| Text/PEM/JSON secrets under the master key (ACME proxy key and the other `text` columns of `MASTER_KEY_COLUMNS`) | `encrypt_text()` / `decrypt_text()` | `b64(MARKER + Fernet token of utf-8 text)` |
| Integration secrets under the database encryption key | `encrypt_value()` / `decrypt_required(stored, what)` in `utils.encryption` | Fernet token |
| Legacy `encrypt()` / `decrypt()` and `encrypt_string()` / `decrypt_string()` | **Don't use directly in new code** | |

**An unreadable integration secret is an error, never an empty value.** Read a secret an integration is about to use with `decrypt_required(stored, "the SMTP password")`: a value this node's key cannot open raises `SecretUnreadable`, whose message names the secret (never its value), so the integration stops with that reason instead of sending a webhook unsigned or a mail without its login. A secret sent back masked or blank in an update keeps the stored one only for the same target.

### The #105 regression

`encrypt()` expects **base64-encoded bytes** as input (it's the worker for `encrypt_private_key`). When a site passed a raw PEM string to `encrypt()`, it was silently re-base64-encoded as if it were already base64, producing garbage on decrypt. **Always** match the helper to the input contract:

```python
# PEM, JSON, plain text, OIDC tokens → encrypt_text / decrypt_text
encrypted_blob = encrypt_text(pem_string)
pem_back = decrypt_text(encrypted_blob)

# Already-base64 private key blobs (CA.prv, Certificate.prv) → encrypt_private_key / decrypt_private_key
ca.prv = encrypt_private_key(base64.b64encode(pem_bytes).decode())
```

### Singleton + key rotation

`KeyEncryption` is a singleton (`__new__`-based) that holds the KEK and every DEK of the process. After enabling, disabling or rotating encryption, or after mutating `KEY_ENCRYPTION_KEY` in the environment (tests), call `KeyEncryption().reload()`: otherwise the cached instance keeps the old keys. In HA the other nodes reload through the `reload_encryption` cluster command; never send a key in a cluster command.

### Test coverage

- `tests/test_pem_encryption_helpers.py`: `encrypt_text`/`decrypt_text` round-trip
- `tests/test_acme_proxy_key_encrypted.py`: #105 regression
- `tests/test_key_encryption_pem_passthrough.py`: `decrypt_private_key()` tolerates plaintext PEM

---

## Trusted-proxy gating: `utils.trusted_proxy`

```python
from utils.trusted_proxy import (
    is_request_from_trusted_proxy,   # True only if the immediate peer is in UCM_TRUSTED_PROXIES
    client_ip,                       # respects X-Forwarded-For ONLY behind a trusted proxy, else remote_addr
    reject_untrusted_proxy_headers,  # True when the named headers must be ignored (logs a spoof attempt)
)
```

**Use `client_ip()` for every audit log.** Reading `request.remote_addr` directly when `ProxyFix` is in the chain logs the proxy IP, not the user's. Reading `X-Forwarded-For` directly without checking trust lets unauthenticated callers spoof their IP in the audit log.

**Use `reject_untrusted_proxy_headers()` for any route that consumes proxy-injected client cert headers** (`X-SSL-Client-Cert`, `X-SSL-Client-Verify`, etc.): EST, SCEP, mTLS login, the Kerberos handshakes of XCEP and WSTEP. It returns `True` when the request did not come from a trusted proxy: ignore the headers then, never trust them.

---

## SSRF outbound checks: `utils.ssrf_protection`

UCM is a **LAN-deployed** PKI. RFC1918, loopback, `.lan` / `.local` / `.corp` are the **primary use case**, not an attack vector.

| Helper | Blocks | Use for |
|---|---|---|
| `validate_url_not_cloud_metadata` | cloud metadata IPs (AWS/GCP/Azure/Alibaba) + loopback only | **Default** for any user-supplied URL/host |
| `validate_url_not_private` | private + loopback + reserved + link-local | **Almost never.** Only for hosts that must be public Internet. |
| `safe_request(method, url, ...)` (and `safe_request_get` / `_post` / `_head`) | the metadata rule on **every hop**: each redirect is resolved, vetted and pinned | **Default** for the request itself, not only the first URL |

`safe_request` follows redirects itself: at a change of origin the hop becomes a bare GET without credentials, body or query, and the address checked is the address connected to (no DNS rebinding between the check and the connection). Do not call `requests` on a vetted URL with redirects on: the check would cover the first hop only.

The v2.124 release accidentally swapped to `validate_url_not_private` for webhooks, ACME local validation, and OPNsense import, breaking every internal use case. Fixed in v2.126. **Don't repeat that mistake.** Checklist when adding any outbound feature:

- [ ] Use `validate_url_not_cloud_metadata` (or `safe_request`), not `validate_url_not_private`.
- [ ] Test with an RFC1918 target.
- [ ] Test with a `.local` / `.lan` hostname.
- [ ] Confirm cloud metadata IP (`http://169.254.169.254`) is still blocked.

---

## API response shape: `utils.response`

```python
from utils.response import success_response, error_response, created_response, no_content_response

return success_response(data=result, message="Optional message", meta={"total": 42})
return error_response("Generic message, never internals", 400, details={"field": "name"})
return created_response(data=new_item)
return no_content_response()        # 204: takes NO parameters
```

`error_response` answers `application/problem+json`: the RFC 7807 members (`type`, `title`, `status`, `detail`, `instance`) plus the legacy `error`, `message` and `code` keys that existing clients read. Pass `problem_type` (a `urn:ucm:problem:*` URN) when a client must tell a case apart from the status alone, as `urn:ucm:problem:session-locked` or `urn:ucm:problem:database-busy` do. Protocol endpoints (ACME, EST) build their own problem documents and must not use it.

Never call `jsonify(...)` directly in `api/v2/*`. Never echo exception text to the client (`error_response(str(e), 500)` is a leak: log with `exc_info=True`, return a generic message).

---

## Sorting server-paged lists: `utils.pagination`

Since 3.0 every server-paged list that sorts follows one contract: `sort_by` and `sort_order` from the query string, text compared alike on SQLite and PostgreSQL, absent values last in both directions, ties settled by `id` so pages never share a row, and an unknown key answering `400` with the keys allowed.

```python
from utils.pagination import parse_request_pagination, parse_request_sort

page, per_page = parse_request_pagination(default_per_page=50)
sort = parse_request_sort({
    'name': Profile.name,
    'created_at': Profile.created_at,
}, ('name', 'asc'), tiebreak=Profile.id)
items = query.order_by(*sort.clauses).paginate(page=page, per_page=per_page, error_out=False)
```

`parse_request_sort` raises `InvalidSort`, which the application answers with `400` and `details.allowed_sort_by`: never fall back to a default order in silence. A new sortable list documents its keys in `docs/API_REFERENCE.md`. Escape `%`, `_` and `\` in a user search before an `ilike` (`escape='\\'`), so that they match literally on both databases.

---

## High availability: `utils.ha` and `services.cluster_commands`

With `UCM_HA=1`, several nodes share one PostgreSQL database. Code that only reads and writes the database works unchanged; code that touches the local host does not.

| Need | Helper |
|---|---|
| A route that only changes the local host (a file, a service of this machine) | `@reject_in_ha()` from `utils.ha`: answers `409` with `code: ha_mode` |
| A service refusing such an operation deep in a call | `raise HaRestricted(reason)`: the application answers the same `409 ha_mode` |
| A token only one node reaches (SoftHSM, a local smart card reader) | `refuse_softhsm_in_ha()`, `refuse_reader_in_ha()` |
| A setting other nodes hold in memory (rate limits, syslog, allowlist, keys, keytab) | `cluster_commands.emit(kind, payload)` in the transaction of the change, or `emit_committed()` for a change outside the database; each node applies the rows in id order within seconds. A payload never carries a secret |
| A restart | `cluster_commands.request_restart()`: a rolling restart, one node at a time |
| Scheduled work | Runs on the elected leader only; a task that must not run twice during a leader change takes a lease compared on the PostgreSQL server's clock, never on the node's |

Outside HA, `emit()` returns `None` and does nothing, so the same code serves both. A migration that removes or narrows what the previous release uses declares `requires_full_stop` (see [Contributing](Contributing#migrations)).

---

## Default-deny opt-in pattern

Some operations are **disabled by default** and only enabled by an explicit operator-set environment variable. They return `403` with a hint message naming the env var.

| Feature | Env var | Endpoint |
|---|---|---|
| Runtime HSM `pip install` | `UCM_ALLOW_RUNTIME_PIP=1` | `POST /api/v2/hsm/dependencies/install` |

Template for new "danger" features (running shell, mutating system packages, executing user code):

```python
import os
ALLOW = os.environ.get('UCM_ALLOW_FEATURE_X', '').lower() in ('1', 'true', 'yes')

@bp.route(...)
@require_auth(['admin:system'])
def dangerous_op():
    if not ALLOW:
        return error_response(
            "Feature X is disabled. Set UCM_ALLOW_FEATURE_X=1 to opt in, "
            "or perform the operation via your system package manager.",
            403
        )
    ...
```

Tests must monkeypatch the env var **and** the module-level constant if it's read at import time:

```python
def test_dangerous_allowed(client, monkeypatch):
    monkeypatch.setenv('UCM_ALLOW_FEATURE_X', '1')
    monkeypatch.setattr('api.v2.hsm.ALLOW', True)
```

---

## Pre-commit checklist

Before opening a PR that touches `backend/`:

- [ ] No new `base64.b64decode(decrypt_private_key(...))`: use `utils.key_codec.load_pem_bytes()`.
- [ ] No new bare `db.session.commit()`: use `commit_or_rollback()` or `safe_commit()`.
- [ ] No new `except Exception: pass`: at minimum `logger.warning("...", exc_info=True)`.
- [ ] No `error_response(str(e), 500)`: generic message, log with `exc_info=True`.
- [ ] Audit log call uses `client_ip()`, not `request.remote_addr`.
- [ ] If outbound to user-supplied URL: `validate_url_not_cloud_metadata`, never `validate_url_not_private`.
- [ ] If new auth method: returns `{user, role, permissions, csrf_token}`, and refuses a locked session.
- [ ] If new public protocol endpoint: exempted from CSRF, FQDN redirect, HTTPS redirect, safe-mode check, SPA catch-all.
- [ ] Integration secrets read with `decrypt_required()`, never a silent `None`.
- [ ] Host-local operation guarded with `reject_in_ha()` or `HaRestricted`; a setting held in memory propagated with a cluster command.
- [ ] New sortable list uses `parse_request_sort()`.
- [ ] Migration numbered from 301, `pg_compatible = True`, expand-only or marked `requires_full_stop`.
- [ ] Backend suite green on SQLite and PostgreSQL (`pip install -r backend/requirements-dev.txt`, then `cd backend && python3 -m pytest tests/ -q`).
- [ ] If frontend touched: frontend suite green (`cd frontend && npm test`) and `npm run check:i18n`.

---

## See also

- [Architecture](Architecture): full system diagram and module layout
- [Contributing](Contributing): code style, PR process, commit message conventions
- [API Reference](API-Reference): public API surface
- [Building](Building): local dev setup, package builds
