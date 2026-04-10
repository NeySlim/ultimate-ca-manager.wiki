# Dashboard

****Version:** 2.112

## Overview

The Dashboard provides at-a-glance statistics, charts, and quick access to common tasks. It features a draggable grid layout with persistent widget positions.

![Dashboard](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/dashboard-dark.png)

## Widgets

### Stats Overview
- Total certificates, CAs, CSRs, expiring soon, and expired counts
- Color-coded stat cards with trend indicators

### Certificate Activity Chart
- Area chart showing Issued, Expired, and Revoked certificates over time
- Day selector: **7 days**, **15 days**, or **30 days**
- Dynamic X-axis labels (day names for 7d, dates for longer periods)
- Optimized backend queries (3 grouped SQL queries instead of per-day)

### Status Distribution
- Pie chart showing certificate status breakdown
- Active, Expired, Revoked, Expiring Soon counts

### Recent CAs
- Recently created or updated Certificate Authorities
- Quick access to CA details

### Expiring Certificates
- List of certificates expiring within 30 days
- Click to open floating detail window

### System Status
- Service health for 8 components: Database, ACME, SCEP, EST, OCSP, CRL/CDP, Auto-Renewal, Core
- EST status shows enabled/disabled and assigned CA
- CRL/CDP shows count of CAs with CDP enabled
- Auto-renewal shows enabled/disabled status
- OCSP shows active responder count
- Service uptime and memory usage
- Database size, certificate count
- Real-time updates via WebSocket

## Layout

- **Draggable grid** - Drag widgets to rearrange
- **Responsive** - Adapts to mobile/tablet/desktop
- **Persistent** - Layout saved to localStorage
- **Reset** - Click the reset button to restore default layout

## Real-Time Updates

The dashboard receives real-time updates via WebSocket connections. When certificates are issued, revoked, or expire, widgets update automatically without page refresh.

## Quick Actions

Available via the command palette (Ctrl+K) or sidebar navigation:
- Create Certificate
- Create CA
- Import Certificate
- View Reports

See [User-Manual](User-Manual) for detailed usage.
