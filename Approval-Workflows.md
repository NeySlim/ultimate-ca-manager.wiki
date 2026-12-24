# Approval Workflows

**Version:** 3.12

UCM includes an approval workflow system that requires designated approvers to review and approve certificate operations before they are executed. This adds a governance layer to your PKI: issuance (the issue form, Sign CSR, bulk signing), renewals, revocations of certificates and intermediate CAs, renewals by the scheduler and, new in UCM 3.0 Phare, the requests of the enrolment protocols **ACME, EST, SCEP and WSTEP** (see [Enrolment protocol requests](#enrolment-protocol-requests)). The mTLS certificates a user generates or an administrator issues from the account pages do not enter this approval queue, and an ACME revocation that a revocation policy covers is refused. SCEP also keeps the manual approval of its own profiles (see [SCEP Server](SCEP-Server)).

## Overview

When approval policies are configured, certain certificate operations are held in a pending state until approved by a user with the appropriate permissions. This is critical for organizations that require multi-person authorization for PKI changes.

## How It Works

1. **Admin creates a policy** defining which operations require approval and for which CAs
2. **User or protocol client requests an operation** (e.g., issue a certificate): the request enters "pending" state
3. **Approver reviews the request**: can approve (with an optional comment) or reject (with a required reason of at least five characters)
4. **On approval**: the operation executes automatically
5. **On rejection**: the request is closed with the reason, shown on the Approvals page, and the `csr.rejected` webhook is sent; no e-mail goes to the requester

## Policies

Open the **Policies** module (Modules menu, group **Governance**) to manage approval policies. The page lists the policies with their state; a click on a row opens one in the inspector.

### Policy Settings

| Setting | Description |
|---------|-------------|
| **Name** | Policy name for identification |
| **Description** | Explanation of what the policy covers |
| **Operations** | One or more of **Issuance**, **Renewal** and **Revocation** (see [Operations](#operations)) |
| **Target CA** | All CAs, or one Certificate Authority |
| **Template** | Optionally restrict to one certificate template (API field `template_id`) |
| **Priority** | Lower number = evaluated first |
| **Require approval before issuance** | Queue requests in scope for approval, with the **Approval Group** and **Min Approvers** |
| **Don't require approval for ACME renewals** | Off by default (3.12). Lets an ACME order that renews a certificate near its end through (see [ACME renewals](#acme-renewals-without-approval-312)) |
| **Active** | Toggle the policy on/off without deleting it |
| **Notify on policy violation** | On by default. E-mails a refusal by the policy's rules or a request held for approval (see [Notifications](#notifications)) |
| **Notification addresses** | One address per line (at most 50). Empty: the policy's approvers |

In [FIPS mode](FIPS-Mode) a read-only system policy (RSA 2048 to 4096, EC P-256 to P-521, SHA-256 to SHA-512) applies ahead of these; policies can only narrow it.

### Rules

A policy's **Rules** bind every request in the policy's scope, whether or not it requires approval, and for every role (administrators bypass the approval workflow only):

| Rule | Effect |
|------|--------|
| **Max Validity (days)** | The requested validity is capped to this value; a request without expiry under it is refused (3.9) |
| **Allowed Key Types** | A request whose key type (RSA-2048, EC-P256, ML-DSA-65, ...) is not in the list is refused, Ed25519 and Ed448 included. None selected means any key type |
| **Allowed Signature Hashes** | SHA-256, SHA-384 or SHA-512. A request signed with another hash is refused; when nobody chose a hash, the default applies if allowed, else the weakest allowed one. None selected means any hash |
| **Max SANs** | A request carrying more DNS names than this (a DNS name carried by the CN alone included) is refused |
| **DNS Pattern Restriction** | Scoping only: the policy applies to requests whose CN or DNS SANs match the pattern, by DNS label and ignoring case: `*.company.com` covers the names under company.com, `company.com` covers the domain as well. A pattern holding a comma or a space is refused: create one policy per domain |
| **Signature schemes** (API only, `allowed_signature_schemes`) | PKCS#1 v1.5, RSA-PSS, ECDSA, EdDSA, ML-DSA or SLH-DSA, matched against the signing CA's key. Editing the policy in the form keeps this rule |

Max Validity and Max SANs apply on the issue form, Sign CSR, bulk signing, renewals, approved requests, and ACME, SCEP, EST and WSTEP requests; a refused request names the policy and the rule, and a validity shortened by a policy or by the CA's own expiry is reported with what was asked and what decided, to the requester and the approver alike. The allowed key types and allowed signature hashes also bind every other issuance: CSR signing, ACME, SCEP, EST, WSTEP, CA creation, renewals, mTLS, and TSA and OCSP responder certificates. A policy saved from the Policies page carries a 50-name maximum by default: an ACME order with more names is refused (`rejectedIdentifier`); raise it on active policies that cover larger requests.

The issue form, now in two steps (**Configure** then **Review**), shows beside the form what the template and the policies impose, and offers only the key types and hashes the policies allow; its preselected key is the server default for the chosen CA and template. A request that names no key, and whose template names none, takes the first key that the policies and the CA's compliance profile allow: RSA-2048, RSA-3072, EC-P256 and EC-P384 first, then since 3.9 RSA-4096, EC-P521 and the other keys UCM issues (Brainpool curves outside FIPS mode, ML-DSA where available, never EdDSA) ([#500](https://github.com/NeySlim/ultimate-ca-manager/issues/500)). When none is allowed the request answers `400`, and the refusal names the policies in conflict (up to four), each once.

<a id="operations-since-2243"></a>

### Operations

A policy governs one or more operations; its approval requirement and its rules apply to those.

| Operation | Covers |
|-----------|--------|
| **Issuance** | The issue form, CSR signing and bulk signing, and the renewals an operator performs |
| **Renewal** | Renewals by an operator, one or in bulk, and by the renewal scheduler. Under a renewal policy that requires approval, the scheduler queues the renewal instead of performing it, and the approval re-signs the key the server holds |
| **Revocation** | Revocations of certificates (one, in bulk, from the user certificates), of intermediate CAs and of cross-certificates. Scoped by the issuing CA, the template and the DNS pattern; a CA's revocation is also held by the policies scoped on that CA, since every certificate it issued falls with it. The rules (validity, key types, hashes, SANs) do not apply |

An ACME client cannot wait for a decision: under a revocation policy, its `revokeCert` is refused (`403 unauthorized`) and the revocation is left to the operators. Under such a policy, removing an mTLS enrolment is also refused (`409`) until its certificate is revoked; administrators bypass.

### Creating a Policy

1. Open **Policies**
2. Click **Create Policy**
3. Fill in the name and description, and tick the **Operations** the policy governs
4. Choose the **Target CA** (all CAs, or one CA) and the priority
5. Set the rules, and the approval settings (approval group, minimum approvers) if requests in scope must be approved
6. Click **Create**

A policy can be restricted to one template through the API (`template_id`); the form does not offer it.

### Checks when a policy is saved (3.11)

Before 3.11 the API accepted any `min_approvers` (0, 500, text), an unknown approval group, and a policy needing more approvals than users can give, whose requests then waited until they expired. `POST /api/v2/policies` and `PUT /api/v2/policies/{id}` now answer `400` with `details.reason`:

| Reason | Refused |
|--------|---------|
| `requires_approval_invalid` | `requires_approval` that is not true or false |
| `min_approvers_invalid` | **Min Approvers** that is not a whole number from 1 to 10 |
| `acme_renewal_without_approval_invalid` | `acme_renewal_without_approval` that is not true or false (3.12) |
| `approval_group_not_found` | an **Approval Group** that does not exist |
| `not_enough_approvers` | an active policy requiring approval whose **Min Approvers** is above the users who can approve its requests |

The users who can approve are the active administrators and the active holders of `write:approvals` on every CA or on the policy's CA, members of its approval group when it names one. `POST /api/v2/policies/{id}/toggle` refuses to turn such a policy on. A policy that needs every approver it has is saved with a warning: since nobody approves their own request, a request made by one of them can never get enough approvals. The answers gain `warnings`, and a policy requiring approval gains `eligible_approvers`, shown as **Users who can approve**.

Existing policies are not changed, and a save that leaves their approval fields as stored still passes; the list marks **Cannot be approved** on a stored policy no request can pass.

### Policy Scope

Policies can be scoped to:

- **All CAs**: applies globally
- **One CA**: only certificates issued by that CA
- **One template** (API only): only certificates using that template
- **DNS pattern**: only requests whose CN or DNS SANs match the pattern, label by label (`*.company.com` for the names under company.com)

The **Operations** choose what the policy governs.

## Approval Requests

Open the **Approvals** module (group **Governance**) to view and decide pending requests. The status bar of the console shows how many approvals are pending and links to this page.

![Approvals: a work queue grouped by deadline](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/approvals.png)

The page is a work queue: open requests are grouped by deadline, each with its subject, type, requester, policy and CA, its deadline, and **Approve…** and **Reject…** buttons. Tick several requests to approve or reject them together (a bulk decision runs request by request and lists each outcome). The requests decided recently are folded under **Recently handled**. A click on a subject opens the request in the inspector.

### Request States

| State | Description |
|-------|-------------|
| `pending` | Waiting for approver review |
| `approved` | Approved and executed |
| `rejected` | Rejected by approver |
| `expired` | Not decided within seven days; never counted as pending, and can no longer be decided |
| `cancelled` | Its requester performed the action directly, or approved another request for the same target. Nobody approves their own request, so it is closed without a vote |

### Reviewing a Request

1. Open **Approvals**
2. Click the subject of a pending request to open it in the inspector
3. Review the requested operation, parameters, and requester (for a protocol request, the protocol identity and the CSR)
4. Click **Approve…** (optional comment) or **Reject…** (a reason of at least five characters is required)

The inspector offers only the decisions the server accepts: no **Approve** on your own request, and neither decision after your vote or outside the policy's approval group, with the reason shown instead (`decision_rights` in the API).

### Approval Permissions

- Users with `write:approvals` permission can approve/deny requests (Admin and Operator by default)
- When the policy names an **Approval group**, only members of that group can vote; admins are exempt from the group restriction
- Nobody, admin included, can approve their own request (enforced by the system)

### Race-safe quorum

Concurrent approvals on the same request are serialised with a per-request DB lock and the quorum is **recounted inside the transaction** before the request is marked approved. Two simultaneous approvals can no longer both observe `quorum - 1` and double-trip the request to approved state.

Re-submitting an approval from the **same user** is never double-counted: the second vote is refused with `409` "You have already voted".

### Template-faithful issuance

When a deferred certificate request is finally issued after approval, the issuance honors the certificate template exactly like direct issuance:

- Key Usage / Extended Key Usage come from the template's extensions, and signing uses the **template digest**
- The template's key type and validity are the defaults when the request did not specify them
- The issued private key is stored **encrypted**
- The `template_id` link and the `template_overrides` divergence record are preserved (see [Certificate Templates](Certificate-Templates))
- Validity extending beyond the CA's own expiration is refused

### Sign CSR, bulk signing and renewal

A policy that requires approval binds every operator issuance path, not only the issue form:

- **Sign CSR** (`POST /api/v2/csrs/{id}/sign`) and **bulk signing** (Operations) queue a request of type `csr`; approving it performs the signing with the stored parameters (CA, validity, type, extra EKUs)
- **Renew** (`POST /api/v2/certificates/{id}/renew`) and **bulk renew** queue a request of type `renewal`; approving it performs the renewal. A renewal that could not be honoured (revoked certificate, key not held by the server) is refused at once (HTTP 409) rather than queued
- The queued call returns `approval_required: true` with the `approval_id`; bulk operations report the requests they queued under `pending_approval`
- Administrators bypass the queue on every path, as on the issue form
- The Approvals page shows what each request is about (type, target, validity, extra key usages)

<a id="revocation-since-2243"></a>

### Revocation

- **Revoke** (a certificate, in bulk, a user certificate, an intermediate CA) under a revocation policy that requires approval queues a request of type `revocation` or `ca_revocation`; the approval revokes with the reason and invalidity date asked for, once checked again (a certificate renewed since the request is not revoked)
- The call returns `approval_required: true` with the `approval_id` and the `request_type`; bulk revocation reports the requests it queued under `pending_approval`
- A queued revocation whose certificate was revoked directly is closed as approved (cancelled when its requester revoked it); one whose certificate was renewed since is closed as rejected when approved; approved during a certificate hold, it revokes the certificate for good with the requested reason
- Administrators bypass the queue, as for issuance

### Renewal scheduler

Under a renewal policy that requires approval, the renewal scheduler queues the renewal once instead of performing it, and the approval performs it as the scheduler would have. Under a renewal policy the scheduler never renews without a decision. A certificate revoked since the listing, or holding a key FIPS mode refuses, opens no request: the scheduled pass records it as failed with the reason and goes on.

### Notifications

With **Notify on policy violation** on, UCM e-mails when the policy refuses an operation (a rule broken) or holds one for approval. The mail goes to the policy's notification addresses, else to its approvers: the members of its approval group, or without one every active user who holds `write:approvals`. Each held request is reported once, with a link to it; the same refusal repeated (an ACME client retrying, for instance) is reported once per hour. SMTP must be configured.

### Requests closed by another action

- A queued request whose target an administrator **signed or renewed directly** meanwhile is closed as `approved` by that action (the signer or renewer is recorded as approver) and linked to the certificate. A request completed by a certificate issued elsewhere, or signed through the Microsoft CA connector, is closed the same way
- A request whose target was **deleted or revoked** is closed as `rejected` ("Request deleted", "Certificate deleted", "Certificate revoked"). A `certificateHold` keeps the renewal request pending: approving it during the hold is refused, and it becomes approvable again after the unhold
- Approving a request **already satisfied** closes it on the existing certificate (`already_issued: true` in the response); approving one of several requests for the same target closes the others as approved by the same approver ("Approved with request #N")
- Approving a request whose stored request, certificate or signing CA **no longer exists** closes it as `rejected` (`request_closed: true`)
- A closure as `rejected` notifies webhooks as a rejection does (`csr.rejected`); a closure as `approved` sends no webhook

### Deadline and expiry

A request waits **seven days** for a decision (a request restored from a backup without an expiry gets the same lifetime). Past that deadline it is closed as `expired` by whichever comes first: an hourly task, the pending list or counters, or an action on its target. An expired request is never counted as pending (badge, user deletion, policy deletion) and never holds anything back.

The renewal scheduler leaves a certificate whose renewal awaits approval to that decision, as long as the decision (or the request's expiry) comes before the certificate expires; otherwise it renews and closes the request as "Renewed by the scheduler".

## Enrolment protocol requests

New in UCM 3.0 Phare: a policy that requires approval also covers ACME, EST, SCEP and WSTEP requests. Each one appears in the queue as **ACME order**, **EST enrolment**, **SCEP request** or **WSTEP request**, with the protocol identity and the CSR in its detail. The client is told the request is pending, in its protocol's terms, and polls:

| Protocol | What the client sees while the request is held |
|----------|-----------------------------------------------|
| ACME | The order stays `processing` after finalize, unless the policy lets [renewals](#acme-renewals-without-approval-312) through (3.12) |
| EST | `202 Accepted` with `Retry-After` (enrolment, re-enrolment, server key generation) |
| SCEP | `PENDING`, even on a profile that approves automatically |
| WSTEP | A pending RSTR with a `RequestID`; Windows asks again with `QueryTokenStatus` (see [Windows Autoenrollment](Windows-Autoenrollment#requests-held-for-approval)) |

Approving issues the certificate through the protocol that received it, and a rejection or an expiry reaches the client as a refusal. The approver's comment stays in UCM (vote, audit log, webhook): the client only reads that the request was rejected or expired.

### ACME renewals without approval (3.12)

With **Don't require approval for ACME renewals** (`acme_renewal_without_approval`, [#514](https://github.com/NeySlim/ultimate-ca-manager/issues/514)), a policy that holds issuance lets an ACME order through when it renews the newest certificate of the same account, names, CA and profile, still valid, not revoked and near its end, with the same subject and no added usage. A first certificate, a changed list of names, dates chosen by the client or a renewal that comes too early still wait. The full criteria, the log line that says why an order waits and the Traefik setting are in [ACME Support](ACME-Support#renewals-without-approval-312).

- It has no effect on a policy that also governs **Renewal**: that policy always holds them, and the form disables the option.
- Every other policy that holds the order must have the option too.
- The inspector of a policy says it under **ACME renewals**: **Without approval near expiry** or **Held for approval**.
- Requests of [attested devices](ACME-Support#apple-device-attestation-312) never benefit from the option: under a policy that holds issuance, each one waits, renewals included. Their detail lists the **Names set by UCM**, the ones the certificate will carry (`request_summary.posed_names` in the API); only the public key of the CSR is used.

> **Upgrading from 2.254:** 2.x applied a policy that requires approval to the requests made in the interface and the API only, while ACME, EST, SCEP and WSTEP requests were issued without waiting (the rules of the policy still applied). Before upgrading, review the scope of these policies, name the approvers, and check that the clients wait and retry.

## RBAC Integration

Approval workflows integrate with UCM's Role-Based Access Control:

| Role | Can Request | Can Approve |
|------|-------------|-------------|
| **Admin** | ✅ (bypasses the queue) | ✅ (any request except their own) |
| **Operator** | ✅ | ✅ (holds `write:approvals`; approval group applies; not their own request) |
| **Auditor** | ❌ | ❌ (`read:approvals` only) |
| **Viewer** | ❌ | ❌ |
| **No access** | ❌ | ❌ |

## Audit Trail

The audit log records, under resource type `approval`: each approval vote (`approval_approved`, or `approval_issue_failed` when the issuance fails), without its comment; a request cancelled because its requester acted directly (`approval_cancelled`); and a request closed as rejected because it can no longer be satisfied (`approval_closed`, with the reason), by the approver whose vote found its target gone or by the server when an approved protocol request can no longer be delivered. Since 3.12 an ACME renewal let through without approval is recorded as `acme.order.approval_waived`, under resource type `acme_order`, with the policy and the previous certificate. A queued request and any other rejection write no audit entry: the request's own timeline on the Approvals page keeps who decided, when, and the comment or reason.

Find these entries in the **Audit** module by filtering on those actions.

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

Both take the text in `comment`. Since 3.12 a `comment` that is not a string, or a body that is not a JSON object, answers `400` and decides nothing.

### POST /api/v2/csrs/{id}/sign and POST /api/v2/certificates/{id}/renew

When a policy requires approval for the caller, these return `200` with `approval_required: true`, `approval_id` and `status: pending_approval` instead of performing the action.

### Revocation routes

`POST /api/v2/certificates/{id}/revoke`, `POST /api/v2/certificates/bulk/revoke` (under `pending_approval`), `POST /api/v2/user-certificates/{id}/revoke`, `POST /api/v2/cas/{id}/revoke` and `POST /api/v2/cas/{id}/cross-certificates/{xid}/revoke` answer `approval_required: true` with the `approval_id` and the `request_type` (`revocation`, `ca_revocation` or `cross_revocation`) instead of revoking.

### GET /api/v2/policies

List all approval policies.

**Permission**: `read:policies`

### POST /api/v2/policies

Create a new approval policy. `operations` lists what it governs (`issuance`, `renewal`, `revocation`); without it, the older `policy_type` names a single operation, and with neither the policy governs `issuance`. `notify_on_violation` and `notification_emails` (a list of mailbox addresses, `400` otherwise) set the notifications. `acme_renewal_without_approval` (3.12, `false` by default) is the option for ACME renewals.

**Permission**: `write:policies`

## Best Practices

1. **Separation of duties**: Ensure requesters and approvers are different people
2. **Minimal scope**: Apply policies to specific CAs rather than globally when possible
3. **Document policies**: Use clear descriptions so approvers understand what to check
4. **Review regularly**: Periodically audit active policies and pending requests
5. **Template-based policies**: Use templates to standardize what gets approved

## See Also

- [User Management](User-Management): roles and role-based access control
- [User Groups](User-Groups): approval groups
- [Audit Logs](Audit-Logs): viewing approval history
- [Certificate Templates](Certificate-Templates): template-based issuance
- [Windows Autoenrollment](Windows-Autoenrollment): WSTEP requests held for approval
