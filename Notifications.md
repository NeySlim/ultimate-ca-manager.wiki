# Notifications: Email & Webhooks

**Version:** 3.11

UCM can notify operators (and external systems) when meaningful events happen: a certificate is about to expire, a certificate is revoked, a CSR is submitted for approval, etc.

Two delivery channels are supported:

| Channel | Use case | Configured in |
|---|---|---|
| **Email (SMTP)** | Human notifications, expiry alerts, scheduled reports | Settings → SMTP |
| **Webhooks** | Machine notifications to Slack, Teams, Mattermost, Jenkins, n8n, Home Assistant, custom backends | Settings → Webhooks |

Both channels coexist: you can route the same event to email *and* a webhook.

The console has a third, in-app channel: the bell of the top bar lists what needs attention (pending approvals, CRLs due, failed ACME renewals, deployments a renewal left on the previous certificate...), and the status bar links what is pending or running. In a [high-availability cluster](High-Availability), expiry e-mails and webhooks, scheduled reports and the other scheduled notifications go out once, from the leader, even during a change of leader.

---

## Email (SMTP)

UCM supports both classic password-based SMTP and OAuth2 (presets for Gmail, Outlook.com, Microsoft 365, and a custom provider), or no authentication. The settings are in **Settings → SMTP → Mail relay**.

![Settings, SMTP: mail relay, e-mail template and expiry alerts](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/notifications.png)

### SMTP with password

| Field | Notes |
|---|---|
| SMTP Server / Port | e.g. `smtp.gmail.com`, `587` |
| Encryption | `None`, `STARTTLS` (usually port 587) or `SSL/TLS`, implicit TLS (usually port 465). Before v2.236 only STARTTLS could be turned on, so a port 465 server timed out |
| Authentication method | `Password`, `OAuth2 (XOAUTH2)` or `None` |
| SMTP Username | Full mailbox address |
| SMTP Password | App password recommended for Gmail / Outlook |
| Sender | Must match (or be allowed as alias of) the authenticated mailbox |
| Email format | HTML, Plain text or Both; **Edit Template** customizes the HTML template |

**Test sending by SMTP** sends a probe email to the saved server and shows the result beside its button: save your changes first. The **Test recipient** defaults to the signed-in user's email and stays filled in after a save (v2.238).

**Changing the server (since 2.243).** A saved password goes only to the server it was saved for: saving a new host, port, encryption or username with the password left blank is refused until it is typed again. The same holds for the OAuth2 client secret and its tenant, client ID, endpoints and provider. A move also drops the saved secret the chosen method does not use and the OAuth2 refresh token, so OAuth2 needs a new authorization. Since 3.0, choosing **None** after OAuth2 erases the saved OAuth2 client secret, client ID and refresh token, and a saved secret that the database key cannot decrypt stops the sending with an error naming it instead of sending without the login.

### SMTP with OAuth2 (Microsoft 365)

For Exchange Online tenants that disabled Basic Auth, configure OAuth2 instead:

1. Register an Entra ID app with **SMTP.Send** API permission (delegated)
2. Grant admin consent
3. In UCM: **Settings → SMTP**, set **Authentication method** to **OAuth2 (XOAUTH2)** and **Provider** to **Microsoft 365 (work/school)**
4. Enter Tenant ID, Client ID, Client secret and Sender
5. Click **Save & Authorize** to complete the OAuth flow in the consent window

UCM stores the refresh token encrypted and renews access tokens automatically.

---

## Webhooks

A webhook is just an HTTP POST to a URL you control. UCM sends a JSON payload describing the event.

### Adding a webhook

**Settings → Webhooks → Add Webhook**

Creating and editing webhooks needs `write:settings`, which the built-in Operator role holds as well as Admin.

| Field | Notes |
|---|---|
| Name | Display label |
| URL | Target endpoint (HTTP or HTTPS); LAN addresses are accepted, loopback and cloud metadata addresses are refused |
| Secret | Optional: used to compute the `X-UCM-Signature` HMAC-SHA256 header. In [FIPS mode](FIPS-Mode) it must be at least 14 bytes |
| Events | Subscribe to one or more event types (see table below) |
| Headers | Optional extra HTTP headers (e.g. `Authorization: Bearer …`) |
| Enabled | Turn delivery on/off without deleting the webhook |

Since 2.243, changing the URL of a webhook that has a saved authentication token or custom headers requires typing the token or the headers again; the HMAC secret only signs the payload and is kept.

### Subscribed event types

| Event | Fired when |
|---|---|
| `certificate.issued` | A new cert is signed (a form request issued after approval sends none) |
| `certificate.revoked` | A cert is revoked (any reason) |
| `certificate.unheld` | A certificate hold is lifted (3.0) |
| `certificate.renewed` | A cert is renewed; since 3.0 also a certificate replaced through import with a new serial |
| `certificate.binding_left_behind` | An EST, SCEP or WSTEP renewal left a deployment or the HTTPS binding on the previous certificate, because UCM does not hold the new key (3.0) |
| `certificate.expiring` | Daily, for every non-revoked certificate expiring within 30 days (independent of the e-mail thresholds, see below) |
| `certificate.expired` | Daily, for certificates that expired since the last pass, at most 30 days back (the last 24 hours before 3.0) |
| `certificate.imported` | A cert is imported through Smart Import (the other import routes send none) |
| `certificate.deleted` | A cert is deleted |
| `ca.created` / `ca.updated` / `ca.deleted` | CA lifecycle |
| `csr.submitted` / `csr.approved` / `csr.rejected` | CSR workflow: `csr.submitted` fires when UCM generates a CSR, not on an upload nor when a request is queued for approval |
| `template.created` / `template.updated` | Offered for subscription; template changes made in the interface or the API do not emit them |
| `acme.preflight` | ACME client preflight check |
| `acme_order.renewal_failed` / `acme_order.revocation_failed` | An ACME client order failed to renew or to revoke |
| `system.update_available` | A new UCM version is available on the configured channel (once per version). The next major version is announced once too, with `major_upgrade: true` in its `update` object; in HA only one node emits it |
| `system.update_initiated` | An update was checksum-verified and its install trigger written: the privileged watcher performs the actual install on restart |
| `system.update_installed` | The watcher installed the update and the installed package version was verified against the target; emitted after the post-install restart |
| `system.update_failed` | The watcher could not complete the install (package manager error, version mismatch, …); carries the failing step and a bounded error message |

### Payload format

Every delivery is a `POST` with `Content-Type: application/json`, `User-Agent: UCM-Webhook/2.0` and an `X-UCM-Event: <event>` header. The body is an envelope whose `data` depends on the event:

```json
{
  "event": "certificate.expiring",
  "timestamp": "2026-04-24T15:30:00.123456",
  "data": {
    "certificate": {
      "id": 42,
      "serial_number": "...",
      "common_name": "api.example.com",
      "subject": "CN=api.example.com",
      "valid_to": "2026-05-08T00:00:00Z",
      "days_until_expiry": 14,
      "issuer_ca_id": "...",
      "revoked": false
    },
    "days_left": 14
  }
}
```

Certificate events carry the certificate under `data.certificate` (`certificate.revoked` adds `data.reason`); CA events carry it under `data.ca`. `timestamp` is UTC without an offset suffix. For the other certificate events `data.certificate` is the full certificate object returned by the REST API.

### Signature verification

When a secret is set, UCM signs each request:

```
X-UCM-Signature: sha256=<hex>
```

Where `<hex>` is `HMAC-SHA256(secret, raw_request_body)`. Always verify it server-side before trusting the payload, for example in Python:

```python
import hmac, hashlib
expected = "sha256=" + hmac.new(secret.encode(), raw_body, hashlib.sha256).hexdigest()
ok = hmac.compare_digest(expected, request_headers["X-UCM-Signature"])
```

### LAN / on-prem targets

UCM is designed for on-prem deployments. Webhooks to RFC1918 addresses, `.lan` / `.local` / `.corp` hostnames are **allowed by design**: Slack/Mattermost/Jenkins/Gitea/n8n/Home Assistant on your LAN all work out of the box.

Cloud metadata IPs (`169.254.169.254` and the AWS/GCP/Azure/Oracle/Scaleway equivalents, including IPv4 written as IPv6) are blocked to prevent SSRF abuse. Every redirect hop is checked again, and since v2.230 a hop to another origin is followed as a bare GET: the body, the query and every header but a small harmless set (so no `Authorization`) are left behind.

### DNS-rebinding protection (since v2.142)

The resolved IP is **revalidated at the moment the HTTP request is sent**, not just at configuration time. This closes a DNS-rebinding window where:
1. The webhook URL `https://attacker.example.com` resolves to a public IP at *configuration time* (passes the SSRF check).
2. The attacker switches the DNS record to `169.254.169.254` before the actual delivery.

With v2.142 the second resolution is checked again against the cloud-metadata block-list, so a rebound DNS record cannot trick UCM into hitting cloud metadata or loopback. RFC1918 / `.lan` / `.local` targets remain allowed in both checks.

### Delivery, retries and logs

- Webhooks are dispatched **asynchronously** from a **durable delivery queue** (since v2.170): the UI action that triggered the event is not blocked, and queued deliveries survive a restart
- Each delivery is recorded in the webhook's delivery history (**Settings → Webhooks**, the clock button of the row, **Deliveries**). The list pages over every delivery and shows the event, status (`pending` / `delivered` / `failed`), attempt count, last HTTP code and error, filterable by status
- Failed deliveries (HTTP non-2xx, connection error, timeout) are retried automatically with exponential backoff (up to **5 attempts**)
- Any delivery can be **re-queued manually** with the **Retry** button in the history modal
- After the final failure, the webhook stays enabled: only that single event is marked `failed`
- **Send a test event** on a row sends a test delivery to the webhook
- In HA mode a delivery is claimed by one node at a time, on the database server's clock, so it is sent once
- Delivery history is pruned (v2.231+): delivered rows after **30 days**, failed rows after **90 days**; a delivery still pending or awaiting a retry is never removed, and deleting a webhook removes its history. The windows are the system settings `deliveries.retention.succeeded_days` and `deliveries.retention.failed_days` (0 keeps that kind for ever); deployment deliveries and the notification log follow the same rule

---

## Expiry alerts

Independent of the channels above, UCM has a dedicated **expiry alert** scheduler, in **Settings → SMTP → Expiry Alerts** (it needs an SMTP server; **Check Now** runs it at once):

| Setting | Default |
|---|---|
| Enable certificate expiry email alerts | Off |
| Alert Days Before Expiry | 30, 14, 7, 1 (any of 90, 60, 30, 14, 7, 3, 1) |
| Include revoked certificates | Off |
| Skip certificates issued over ACME | Off (v2.238+): their ACME clients renew them |
| Alert Recipients | The addresses that receive the alerts (certificate contacts are not mailed) |
| Webhook event | Not tied to these thresholds: `certificate.expiring` is emitted every day for each certificate within 30 days of expiry, so receivers should de-duplicate |

The scheduled check runs **daily**. Since v2.220 every selected threshold is stored and fires **once per validity period** (and again after a renewal); before, only the largest threshold was kept and a reminder went out every day inside it. API: `GET`/`PUT /api/v2/system/alerts/expiry` (`alert_days`, `include_revoked`, `exclude_acme`).

Since 3.11 the alerts need at least one recipient. Turning them on, or removing the last address while they stay on, answers `400` with `details.reason` `recipients_required` (`PUT /api/v2/system/alerts/expiry`, and `PATCH /api/v2/settings/notifications` on `cert_expiring`); the screen asks to **Add at least one recipient, or turn the alerts off.** A configuration saved before 3.11 with the alerts on and no address is left as it is: the section says **Expiry alerts are on but have no recipient: no e-mail is sent.**, and **Check Now** says **No e-mail sent: expiry alerts have no recipient.** (`skipped: "no_recipients"` under `cert_expiring` in the API) instead of reporting 0 alerts sent.

---

## Scheduled reports

PDF reports (compliance, inventory, expiry) can be emailed on a schedule.

Reports → **Schedule** → choose template, frequency, recipients.

Recipients receive the report as an attachment using the SMTP configuration above: the PDF for a PDF template, and since 2.243 the CSV or JSON file for a data report (before, data reports arrived without the file). See [Reports](Reports#report-scheduler). If SMTP is not configured the schedule is created but not delivered.

---

## Troubleshooting

| Symptom | Where to look |
|---|---|
| **Test sending by SMTP** fails | `tail -f /var/log/ucm/error.log`, check firewall, app password |
| Webhook never fires | Verify the event is in the subscription list; check the delivery log |
| Webhook fires but receiver returns 401 | Confirm the secret server-side, or add an `Authorization` header in the webhook config |
| Expiry alerts not arriving | Check that SMTP test passes and that the certificate's `notAfter` is within a configured threshold |
| Slack/Teams payload doesn't render | UCM sends a generic JSON envelope; pass it through n8n or a custom webhook to format for Slack/Teams |

E-mail sends are recorded in the notification log and webhook deliveries in the delivery history; neither writes an audit log entry.
