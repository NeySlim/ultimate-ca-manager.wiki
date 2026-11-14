# Dashboard

**Version:** 2.254.1

## Overview

The Dashboard provides at-a-glance statistics, charts, and quick access to common tasks. It features a draggable grid layout with persistent widget positions.

![Dashboard](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/dev/docs/screenshots/dashboard-dark.png)

## Widgets

### Stats Overview
- Total certificates (expired and revoked included), CAs, pending CSRs and ACME accounts, plus SSH certificates when an SSH CA exists
- Color-coded stat cards

### Certificate Activity Chart
- Area chart showing Issued, Expired, and Revoked certificates over time (Issued counts every row created that day, imports and CSRs included)
- Day selector: **7 days**, **15 days**, or **30 days**
- Dynamic X-axis labels (day names for 7d, dates for longer periods)
- Optimized backend queries (3 grouped SQL queries instead of per-day)

### Status Distribution
- Pie chart showing certificate status breakdown
- Active, Expired, Revoked, Expiring Soon counts

### Recent CAs
- The most recently created Certificate Authorities
- Quick access to CA details

### Expiring Certificates
- The six valid certificates that expire soonest, whatever their date
- The configured dedicated TSA signer is tagged with a "TSA signer" chip (since v2.218), so its expiry reads as an infrastructure event
- Click to open floating detail window

### System Status
- Service health badges: Database, ACME, SCEP, EST, OCSP, CRL/CDP, TSA (since v2.218), Auto-Renewal, SMTP, Webhooks, Core
- Badges have a distinct amber **warning** state (since v2.218): near-expiry TSA signer, SMTP configured but disabled, webhook endpoints all inactive; hover a badge to see its status message
- Since v2.221 the **SCEP** badge follows the SCEP configuration: Disabled, Enabled with no CA assigned, Enabled with CA not usable (offline, without key, HSM-backed...), or Configured with the number of usable profiles; it follows the CA chain, so a CA under a revoked ancestor is not usable (v2.227). The **SMTP** badge reads the Email settings: Not configured without a host, Configured but disabled, a warning when the port or From address is missing, and the host name when ready
- TSA shows disabled, signing with the CA certificate, or dedicated signer health; a grey badge means `/tsa` is returning 503
- EST status shows enabled/disabled and assigned CA
- CRL/CDP shows count of CAs with CDP enabled
- Auto-renewal shows enabled/disabled status
- OCSP shows the number of CAs with OCSP enabled
- Database shows its connection state
- Real-time updates via WebSocket

## Layout

- **Draggable grid** - Drag widgets to rearrange
- **Responsive** - Adapts to mobile/tablet/desktop
- **Persistent** - Layout saved to localStorage
- **Reset** - Click the reset button to restore default layout

## Real-Time Updates

The dashboard receives real-time updates via WebSocket connections. When certificates are issued or revoked, widgets update automatically without page refresh; an expiry shows at the next refresh.

## Quick Actions

The command palette (Ctrl+K) opens the pages to create a certificate or a CA, or to view reports; the creation itself is done on that page.

See [User-Manual](User-Manual) for detailed usage.
