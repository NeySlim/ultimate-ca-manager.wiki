# Approval Workflows

UCM includes an approval workflow system that requires designated approvers to review and approve certificate operations before they are executed. This adds a governance layer to your PKI: issuance (the issue form, Sign CSR, bulk signing), renewals and, since 2.243, revocations of certificates and intermediate CAs and renewals by the scheduler. Before 2.243 revocation was never held for approval. Certificates requested through ACME, SCEP, EST or WSTEP, and the mTLS certificates a user generates or an administrator issues from the account pages, do not enter this approval queue (SCEP has its own manual approval of requests, see [SCEP-Server](SCEP-Server)), and an ACME revocation that a revocation policy covers is refused.

## Overview

When approval policies are configured, certain certificate operations are held in a pending state until approved by a user with the appropriate permissions. This is critical for organizations that require multi-person authorization for PKI changes.

## How It Works

1. **Admin creates a policy** defining which operations require approval and for which CAs
2. **User requests an operation** (e.g., issue a certificate) — the request enters "pending" state
3. **Approver reviews the request** — can approve (with an optional comment) or reject (with a required reason)
4. **On approval** — the operation executes automatically
5. **On rejection** — the request is closed with the reason, shown on the Approvals page, and the `csr.rejected` webhook is sent; no e-mail goes to the requester

## Policies

Navigate to **Governance → Policies** to manage approval policies.

### Policy Settings

| Setting | Description |
|---------|-------------|
| **Name** | Policy name for identification |
| **Description** | Explanation of what the policy covers |
| **Operations** | Since 2.243, one or more of **Issuance**, **Renewal** and **Revocation** (see [Operations](#operations-since-2243)). Before 2.243 a policy had a single type, and only Issuance was evaluated |
| **Target CA** | All CAs, or one Certificate Authority |
| **Template** | Optionally restrict to one certificate template (API field `template_id`) |
| **Priority** | Lower number = evaluated first |
| **Require approval** | Queue requests in scope for approval, with the **Approval group** and **Min approvers** |
| **Active** | Toggle the policy on/off without deleting it |
| **Notify on policy violation** | On by default. Since 2.243, e-mails a refusal by the policy's rules or a request held for approval (see [Notifications](#notifications-since-2243)) |
| **Notification addresses** | Since 2.243, one address per line (at most 50). Empty: the policy's approvers |

In [FIPS mode](FIPS-Mode) a read-only system policy (RSA 2048 to 4096, EC P-256 to P-521, SHA-256 to SHA-512) applies ahead of these; policies can only narrow it.

> Since v2.231, the five example policies seeded active and unscoped on installations upgraded from older releases are switched off when nobody adapted them: their contradicting ceilings capped every request (a three-year request came back valid for 90 days). Policies renamed, scoped, edited or created by hand are left as they are.

### Rules (enforced since v2.223)

A policy's **Rules** bind every request in the policy's scope, whether or not it requires approval, and for every role (administrators bypass the approval workflow only):

| Rule | Effect |
|------|--------|
| **Max Validity (days)** | The requested validity is capped to this value |
| **Allowed Key Types** | A request whose key type (RSA-2048, EC-P256, ...) is not in the list is refused, Ed25519 and Ed448 included (v2.240). None selected means any key type; since v2.240 the form no longer ticks key types on its own |
| **Allowed Signature Hashes** | SHA-256, SHA-384 or SHA-512. A request signed with another hash is refused; when nobody chose a hash, UCM uses the weakest allowed one. None selected means any hash (v2.240) |
| **Max SANs** | A request carrying more DNS names than this (CN included when it is added as a SAN) is refused |
| **DNS Pattern** | Scoping only: the policy applies to requests whose CN or DNS SANs match the pattern, by DNS label and ignoring case (since v2.252): `*.company.com` covers the names under company.com, `company.com` covers the domain as well. A pattern holding a comma or a space is refused: create one policy per domain |

Max Validity and Max SANs apply on the issue form, Sign CSR, bulk signing, renewals and approved requests (since v2.228), and since 2.243 on ACME, SCEP, EST and WSTEP requests too; a refused request names the policy and the rule, and a validity shortened by a policy or by the CA's own expiry is reported with what was asked and what decided (v2.231), to the requester and the approver alike (v2.236). Since v2.240 the allowed key types and allowed signature hashes also bind every other issuance: CSR signing, ACME, SCEP, EST, WSTEP, CA creation, renewals, mTLS, and TSA and OCSP responder certificates. The issue and CA forms only offer the key types and hashes the policies allow.

> **Upgrade note (v2.240):** an active policy with allowed key types or hashes now also refuses ACME, SCEP, EST and WSTEP requests outside them, and CAs created outside them. Review active policies before upgrading.

> **Upgrade note (2.243):** ACME, SCEP, EST and WSTEP now also cap the validity and refuse a request with too many DNS names. A policy saved from the Policies page carries a 50-name maximum by default, so an ACME order with more names fails at finalize (`badCSR`): raise it on active policies that cover larger requests.

### Operations (since 2.243)

A policy governs one or more operations; its approval requirement and its rules apply to those.

| Operation | Covers |
|-----------|--------|
| **Issuance** | The issue form, CSR signing and bulk signing, and the renewals an operator performs |
| **Renewal** | Renewals by an operator, one or in bulk, and by the renewal scheduler. Under a renewal policy that requires approval, the scheduler queues the renewal instead of performing it, and the approval re-signs the key the server holds |
| **Revocation** | Revocations of certificates (one, in bulk, from the user certificates) and of intermediate CAs. Scoped by the issuing CA, the template and the DNS pattern; a CA's revocation is also held by the policies scoped on that CA, since every certificate it issued falls with it. The rules (validity, key types, hashes, SANs) do not apply |

An ACME client cannot wait for a decision: under a revocation policy, its `revokeCert` is refused (`403 unauthorized`) and the revocation is left to the operators. Under such a policy, removing an mTLS enrolment is also refused (`409`) until its certificate is revoked; administrators bypass.

> **Upgrade note (2.243):** a policy created before operations existed keeps what it did: an issuance policy stays one, and a renewal or revocation type, never enforced, governs nothing until you choose its operations.

### Creating a Policy

1. Go to **Governance → Policies**
2. Click **Create Policy**
3. Fill in the name and description, and tick the **Operations** the policy governs
4. Choose the **Target CA** (all CAs, or one CA) and the priority
5. Set the rules, and the approval settings (approval group, minimum approvers) if requests in scope must be approved
6. Click **Create**

A policy can be restricted to one template through the API (`template_id`); the form does not offer it.

### Policy Scope

Policies can be scoped to:

- **All CAs**: applies globally
- **One CA**: only certificates issued by that CA
- **One template** (API only): only certificates using that template
- **DNS pattern**: only requests whose CN or DNS SANs match the pattern, label by label (`*.company.com` for the names under company.com)

Since 2.243 the **Operations** choose what the policy governs. Before, an active Issuance policy covered issuance, CSR signing and renewal alike.

## Approval Requests

Navigate to **Governance → Approvals** to view and manage pending requests.

### Request States

| State | Description |
|-------|-------------|
| `pending` | Waiting for approver review |
| `approved` | Approved and executed |
| `rejected` | Rejected by approver |
| `expired` | Not decided within seven days; never counted as pending (since v2.228) |
| `cancelled` | Since 2.243: its requester performed the action directly, or approved another request for the same target. Nobody approves their own request, so it is closed without a vote |

### Reviewing a Request

1. Go to **Governance → Approvals**
2. Click on a pending request to see details
3. Review the requested operation, parameters, and requester
4. Click **Approve** (optional comment) or **Reject** (a reason is required)

### Approval Permissions

- Users with `write:approvals` permission can approve/deny requests (Admin and Operator by default)
- When the policy names an **Approval group**, only members of that group can vote; admins are exempt from the group restriction
- Nobody, admin included, can approve their own request (enforced by the system)

### Race-safe quorum (since v2.142)

Concurrent approvals on the same request are serialised with a per-request DB lock and the quorum is **recounted inside the transaction** before the request is marked approved. Two simultaneous approvals can no longer both observe `quorum - 1` and double-trip the request to approved state.

Re-submitting an approval from the **same user** is never double-counted: the second vote is refused with `409` "You have already voted".

### Template-faithful issuance (since v2.205)

When a deferred certificate request is finally issued after approval, the issuance honors the certificate template exactly like direct issuance:

- Key Usage / Extended Key Usage come from the template's extensions, and signing uses the **template digest**
- The template's key type and validity are the defaults when the request did not specify them
- The issued private key is stored **encrypted**
- The `template_id` link and the `template_overrides` divergence record are preserved (see [Certificate Templates](Certificate-Templates))
- Validity extending beyond the CA's own expiration is refused

### Sign CSR, bulk signing and renewal (since v2.228)

A policy that requires approval binds every operator issuance path, not only the issue form:

- **Sign CSR** (`POST /api/v2/csrs/{id}/sign`) and **bulk signing** (Operations) queue a request of type `csr`; approving it performs the signing with the stored parameters (CA, validity, type, extra EKUs)
- **Renew** (`POST /api/v2/certificates/{id}/renew`) and **bulk renew** queue a request of type `renewal`; approving it performs the renewal. A renewal that could not be honoured (revoked certificate, key not held by the server) is refused at once (HTTP 409) rather than queued
- The queued call returns `approval_required: true` with the `approval_id`; bulk operations report the requests they queued under `pending_approval`
- Administrators bypass the queue on every path, as on the issue form
- The Approvals page shows what each request is about (type, target, validity, extra key usages)

### Revocation (since 2.243)

- **Revoke** (a certificate, in bulk, a user certificate, an intermediate CA) under a revocation policy that requires approval queues a request of type `revocation` or `ca_revocation`; the approval revokes with the reason and invalidity date asked for, once checked again (a certificate renewed since the request is not revoked)
- The call returns `approval_required: true` with the `approval_id` and the `request_type`; bulk revocation reports the requests it queued under `pending_approval`
- A queued revocation whose certificate was revoked directly is closed as approved (cancelled when its requester revoked it); one whose certificate was renewed since is closed as rejected when approved; approved during a certificate hold, it revokes the certificate for good with the requested reason (since v2.252)
- Administrators bypass the queue, as for issuance

### Renewal scheduler (since 2.243)

Under a renewal policy that requires approval, the renewal scheduler queues the renewal once instead of performing it, and the approval performs it as the scheduler would have. Under a renewal policy the scheduler never renews without a decision.

### Notifications (since 2.243)

With **Notify on policy violation** on, UCM e-mails when the policy refuses an operation (a rule broken) or holds one for approval. The mail goes to the policy's notification addresses, else to its approvers: the members of its approval group, or without one every active user who holds `write:approvals`. Each held request is reported once, with a link to it; the same refusal repeated (an ACME client retrying, for instance) is reported once per hour. SMTP must be configured.

> **Upgrade note (2.243):** the setting was stored before but sent nothing. It is on by default, so existing policies start mailing on upgrade; untick it on the policies that should stay silent.

### Requests closed by another action (since v2.228)

- A queued request whose target an administrator **signed or renewed directly** meanwhile is closed as `approved` by that action (the signer or renewer is recorded as approver) and linked to the certificate. A request completed by a certificate issued elsewhere, or signed through the Microsoft CA connector, is closed the same way
- A request whose target was **deleted or revoked** is closed as `rejected` ("Request deleted", "Certificate deleted", "Certificate revoked"). A `certificateHold` keeps the renewal request pending: approving it during the hold is refused, and it becomes approvable again after the unhold
- Approving a request **already satisfied** closes it on the existing certificate (`already_issued: true` in the response); approving one of several requests for the same target closes the others as approved by the same approver ("Approved with request #N")
- Approving a request whose stored request, certificate or signing CA **no longer exists** closes it as `rejected` (`request_closed: true`)
- A closure as `rejected` notifies webhooks as a rejection does (`csr.rejected`); a closure as `approved` sends no webhook

### Deadline and expiry (since v2.228)

A request waits **seven days** for a decision (a request restored from a backup without an expiry gets the same lifetime). Past that deadline it is closed as `expired` by whichever comes first: an hourly task, the pending list or counters, or an action on its target. An expired request is never counted as pending (badge, user deletion, policy deletion) and never holds anything back.

The renewal scheduler leaves a certificate whose renewal awaits approval to that decision, as long as the decision (or the request's expiry) comes before the certificate expires; otherwise it renews and closes the request as "Renewed by the scheduler".

## Enrolment protocol requests (3.0)

A policy that requires approval also covers ACME, EST, SCEP and WSTEP requests. Each one appears in the queue as **ACME order**, **EST enrolment**, **SCEP request** or **WSTEP request**, with the protocol identity and the CSR in its detail. The client is told the request is pending and polls; approving issues the certificate through the protocol that received it, and a rejection or an expiry reaches the client as a refusal. The approver's comment stays in UCM (vote, audit log, webhook): the client only reads that the request was rejected or expired.

## RBAC Integration

Approval workflows integrate with UCM's Role-Based Access Control:

| Role | Can Request | Can Approve |
|------|-------------|-------------|
| **Admin** | ✅ (bypasses the queue) | ✅ (any request except their own) |
| **Operator** | ✅ | ✅ (holds `write:approvals`; approval group applies; not their own request) |
| **Auditor** | ❌ | ❌ (`read:approvals` only) |
| **Viewer** | ❌ | ❌ |

## Audit Trail

The audit log records each approval vote (`approval_approved`, or `approval_issue_failed` when the issuance fails), under resource type `approval`, without its comment. A queued request and a rejection write no audit entry: the request's own timeline on the Approvals page keeps who decided, when, and the comment or reason.

Find approval votes in **Administration → Audit Logs** by filtering on those actions.

## API Endpoints

### GET /api/v2/approvals

List approval requests. Supports filtering by status.

**Permission**: `read:approvals`

### POST /api/v2/approvals/{id}/approve

Approve a pending request.

**Permission**: `write:approvals`

### POST /api/v2/approvals/{id}/reject

Reject a pending request with a reason.

**Permission**: `write:approvals`

### POST /api/v2/csrs/{id}/sign and POST /api/v2/certificates/{id}/renew

When a policy requires approval for the caller, these return `200` with `approval_required: true`, `approval_id` and `status: pending_approval` instead of performing the action (since v2.228).

### Revocation routes (since 2.243)

`POST /api/v2/certificates/{id}/revoke`, `POST /api/v2/certificates/bulk/revoke` (under `pending_approval`), `POST /api/v2/user-certificates/{id}/revoke` and `POST /api/v2/cas/{id}/revoke` answer `approval_required: true` with the `approval_id` and the `request_type` (`revocation` or `ca_revocation`) instead of revoking.

### GET /api/v2/policies

List all approval policies.

**Permission**: `read:policies`

### POST /api/v2/policies

Create a new approval policy. Since 2.243, `operations` lists what it governs (`issuance`, `renewal`, `revocation`); without it, the older `policy_type` names a single operation, and with neither the policy governs `issuance`. `notify_on_violation` and `notification_emails` (a list of mailbox addresses, `400` otherwise) set the notifications.

**Permission**: `write:policies`

## Best Practices

1. **Separation of duties** — Ensure requesters and approvers are different people
2. **Minimal scope** — Apply policies to specific CAs rather than globally when possible
3. **Document policies** — Use clear descriptions so approvers understand what to check
4. **Review regularly** — Periodically audit active policies and pending requests
5. **Template-based policies** — Use templates to standardize what gets approved

## See Also

- [Approval Policies](Approval-Workflows) — Managing approval policies
- [RBAC](User-Management) — Role-based access control
- [Audit Logs](Audit-Logs) — Viewing approval history
- [Certificate Templates](Certificate-Templates) — Template-based issuance
