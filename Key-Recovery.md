# Key Recovery (Escrow)

UCM stores server-generated private keys **encrypted at rest** when private key encryption is enabled: each private key is encrypted under a data key stored in the database, itself wrapped by `master.key` or `KEY_ENCRYPTION_KEY`. Key recovery lets an authorised operator retrieve an archived private key (for example when an employee leaves and their encrypted data must be recovered) through a **dual-control, fully-audited workflow**. It is the path for roles that cannot export keys themselves. It is a role-based governance flow, not a barrier against administrators: an admin holds `read:private_keys` and can export the same key directly from the certificate (see [Certificate Export](Certificate-Export)), and dual control can be switched off.

## Workflow

```
request  ──►  approve / reject  ──►  recover (download PKCS#12)
(reason)      (admin, four-eyes)      (once, before the approval expires)
```

Open **Modules** > **Governance** > **Key Recovery**. The page is a work queue: open requests are grouped as **To approve** (or **To approve by another administrator** under dual control) and **To recover**, with an action on each row and, for an approved request, when its approval expires (3.12); the closed requests, expired ones included, are folded below. A certificate in a row opens its detail. The list is paged (`page`, `per_page`, `sort_by` on `GET /api/v2/key-recovery`, the total in `meta`; 500 per page by default, the former cap).

1. **Request**: anyone with `write:key_recovery` opens a request for a certificate that has an archived private key, with a mandatory **reason** (audited). In the certificate's inspector, use **Recover key** in its ⋯ menu, then **Submit request**.
2. **Approve / reject**: an admin (`admin:key_recovery`) decides on the Key Recovery page with **Approve…** or **Reject…**, with an optional note kept with the decision. Several requests can be ticked and decided together. By default **dual control** is on: the approver must be a *different* user than the requester (four-eyes). Only the admin role holds `admin:key_recovery`, so with dual control on, a request opened by the only admin account can never be approved.
3. **Recover**: once approved, and before the approval expires (seven days by default, see [below](#an-approval-expires-312)), the requester (or an admin) clicks **Recover…**, types a **PKCS#12 password** (8 to 256 characters; a password out of these bounds is refused with `400`) and downloads the key as a password-protected **PKCS#12** (`.p12`). This is meant to be done **once**: the request is marked `recovered` when the file is sent, so if the download is interrupted a new request and approval are needed.

The steps `requested`, `approved`, `rejected` and `recovered`, a refusal under dual control, a download that failed while its file was built and, since 3.12, a download refused because the approval expired (`key_recovery.recover_denied`) are written to the [audit log](Audit-Logs) with the actor and the certificate; other refused attempts are not.

One decision counts per request: when two administrators decide it at the same moment, the second gets `409`. Before 3.12 the second decision could reopen a request whose key was already downloaded, and the key could be downloaded again.

## An approval expires (3.12)

Since 3.12 ([#520](https://github.com/NeySlim/ultimate-ca-manager/issues/520)) an approval stands for a limited time, **seven days** by default. Past it the request reads **Expired** and the key is not released, not even to an administrator: open a new request on the certificate. Before 3.12 an approval had no end.

- **Settings > Security > Key Recovery > Approval valid for (hours)** sets the duration, from 1 to 720 hours (`key_recovery_approval_hours`, `admin:settings`). There is no value for "never".
- A change applies to the approvals that follow: it neither extends nor shortens those already given.
- A request that waits for a decision does not expire.
- After an upgrade, an approval given before 3.12 counts seven days from the day it was approved: an older one never downloaded is expired at once.
- In the API, `expires_at` gives the deadline, and `GET /api/v2/key-recovery?status=expired` lists the expired requests; `?status=approved` leaves them out. `POST /api/v2/key-recovery/{id}/recover` answers `409` past the deadline.

## Permissions

| Permission | Grants |
|------------|--------|
| `read:key_recovery` | View the Key Recovery page and requests |
| `write:key_recovery` | Open a request, and download an approved key |
| `admin:key_recovery` | Approve / reject requests |

Built-in roles: **operator** gets `read`/`write`, **admin** gets everything (`*`). So an operator can request and collect, while an admin must approve: separation of duty by role.

> **This flow is the only path for an operator**, not for an admin. Direct private-key export from the certificate export endpoint is gated behind the `read:private_keys` scope, which among the built-in roles only Admin holds. Since 2.243 a custom role can grant it: a user holding it through a custom role can export keys directly as well. Before v2.204 it only required `write:certificates`, which operators hold, so an operator could simply export a key directly and skip the approval entirely. Closing that bypass is what makes the four-eyes separation effective: roles without `read:private_keys` must go through Key Recovery. See [Certificate Export](Certificate-Export).

## Dual control

Four-eyes approval is enabled by default: the approver must differ from the requester. To allow an admin to self-approve (small / single-admin deployments), you can disable it. Leave it on for production.

Since **v2.172** there are two ways to control it:

- **Settings > Security > Key Recovery**: a *Dual control (four-eyes)* toggle (admin only). This is the normal way to manage it from the UI.
- **`KEY_RECOVERY_DUAL_CONTROL` environment variable**: an operator escape hatch. When set, it **overrides** the stored setting: an explicit `false` / `0` / `no` disables dual control, anything else enables it. While the variable is set, the Settings toggle is shown **read-only** so it is clear the value comes from the environment.

Resolution order: environment variable → Settings toggle → default (on).

## What can be recovered

End-entity **certificate** private keys that UCM generated server-side and archived (the certificate shows *Has key*). Keys provided by an external CSR (where UCM never held the private key) cannot be recovered: there is nothing archived.

> The recovered `.p12` contains the leaf certificate, its chain and the private key, protected by the password you provide at download time. Handle it like any other key material.
