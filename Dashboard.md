# Overview (Dashboard)

**Version:** 3.11

## Overview

In UCM 3.0 Phare the home page is the **Overview**, the first page of the top bar (`/`, and `/dashboard` still answers). It shows what needs your action today, then the state of automation, of the hierarchy and of compliance: a strip of four figures, then ten cards you choose and order. It replaces the 2.x dashboard and its draggable widget grid.

![Overview, dark mode](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/dashboard-dark.png)

![Overview, light mode](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/dashboard.png)

Each card loads on its own and shows its own loading, empty, error or missing-permission state. Every figure that has a list opens the certificate list filtered to exactly the certificates it counts; on the Certificates page those filters show as chips, removed with their x.

## Figures

The strip at the top holds four figures. Pointing at a figure or focusing it shows its details.

- **Certificates**: the inventory, its issuances per day over 30 days and the active ones
- **To handle**: the items to act on, split into critical, to do and to watch; it opens the **To handle** card
- **Expiring within 30 days**: the next 30 UTC days in weekly columns, the busiest day named, those already expired under it
- **Failures today**: the ACME, SCEP and EST failures of the current UTC day, 14 days in columns and the gap with yesterday; it opens the **Automation health** card, one row per protocol

## Cards

| Card | What it shows |
|------|---------------|
| **To handle** | The interventions by urgency, critical first, six shown and *Show the others* for the rest. Each row gives the name and its type, the cause, a short delay with the exact date under it, and a button: **Renew**, **Retry** or **Publish now** where UCM can act, **Review**, **View the CA** or **Open** otherwise. Chips filter by type (Renewals, ACME failures, Requests, CRL, Authorities, Deployments) with their totals; what only needs watching is folded apart |
| **Automation health** | Per protocol (ACME, SCEP, EST) the last operation, 30 days of bars and the success rate; then pills for the TSA signer, the scheduler and, with `read:settings`, email, webhooks, auto-renewal and, since 3.11, **Strict X.509 readers**: the stored certificates and CAs that strict X.509 readers refuse, to renew or reissue (see [Certificate Operations](Certificate-Operations#values-strict-x509-readers-refuse-311)) |
| **Issuances by source** | Certificates issued and renewed per UTC day over 7, 30 or 90 days, stacked by source (ACME, SCEP, EST, WSTEP, import, manual), with the total, its gap with the period before and the automated share |
| **Expiry horizon** | Expirations over 30 days, 90 days or a year, one column per UTC week (automatic renewals below, manual ones hatched above), then a calendar of days; a day or a week opens the Certificates page on that interval |
| **Compliance** | The average score as a ring with its grade and the grades A+ to F, then one gauge per rule (RSA keys of at least 3072 bits, server validity of 398 days at most, safe signature hash, complete chain, private key kept in UCM); a rule opens the list of its gaps |
| **Revocation coverage** | The share of active authorities whose CRL is current, split into current, to publish and without distribution point, then the authorities to publish first, each with **Publish** where it can sign a CRL |
| **Hierarchy** | At most ten authorities, one column per root, with offline mark, CRL, OCSP, cross-signing and issuances over 7 days; **Explore** opens the Authorities page |
| **Latest operations** | The latest operations on a timeline grouped by day, filtered by All, PKI or Access; with the audit permission an operation opens the audit log on it |
| **Authorities and HSM** | Six tiles at most: authorities in alert first, then the most active, then the HSM modules with their last test, which **Test** runs again |
| **Revocations per day** | The certificates revoked per UTC day over the chosen period (30 days by default) |

The compliance figures cover the active certificates (issued, not revoked, not archived, not expired).

## Layout

- **Presets**: **Operator** (To handle, Automation health, Hierarchy, Expiry horizon) and **Manager** (Compliance, Expiry horizon, Hierarchy, Latest operations) in the page header
- **Cards**: the **Cards** button opens a dialog to show, hide and reorder the cards; the menu (⋯) of a card hides it or opens the same dialog. A hidden **To handle** card comes back when a figure asks for it
- **Saved with your account**: the order and the hidden cards are a preference of your account, so they follow you to every browser. The 2.x widget layout kept in the browser is not carried over
- **Width**: cards pair on one line where the window is wide enough

## Charts

The menu of a card with a chart shows its figures as a table, which **Download as CSV** saves. On a chart, the arrow keys read one day at a time and Escape closes the tooltip.

## Initial setup

While no CA and no certificate exist, an administrator sees three steps above the figures (a root CA, an issuing CA, a protocol), each leading to its screen. **Later** folds them into one line that keeps the progress, **Resume** brings them back.

## Updates

The cards reload on their own when certificates or CAs change (live events over the WebSocket), and the **Refresh** button of the header reloads them all.

## Actions

**Issue** in the header opens the certificate form (for who may write certificates). The search (Ctrl K) also runs *Issue New Certificate*, *Create New CA* and *Upload CSR*, and since 3.11 *Set up a PKI*, listed before *Create New CA* for whoever holds `write:cas` and `read:settings` (see [CA Management](CA-Management#set-up-a-pki-311)).

## API

The cards read `GET /api/v2/dashboard/queue`, `/health`, `/compliance`, `/issuance`, `/expirations`, `/revocation` and `/certificate-trend` (scope `read:dashboard`, held by every built-in role except No access and grantable to groups; each queue item and each protocol series also needs the read permission of its resource, such as `read:acme`, `read:scep` or `read:certificates`); the Latest operations card reads `GET /api/v2/dashboard/activity`. The `smtp`, `webhooks` and `auto_renewal` entries of `GET /api/v2/dashboard/system-status` need `read:settings`.

See [User-Manual](User-Manual) for detailed usage.
