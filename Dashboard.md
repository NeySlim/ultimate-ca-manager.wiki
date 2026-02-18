# Dashboard

**Version:** 2.1.0

## Overview

The Dashboard provides at-a-glance statistics, charts, and quick access to common tasks. It features a draggable grid layout with persistent widget positions.

![Dashboard](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/dashboard-dark.png)

## Widgets

### System Overview
- Total certificates, CAs, users, and trust store entries
- Color-coded stat cards with trend indicators

### Certificate Activity Chart
- Area chart showing Issued, Expired, and Revoked certificates over time
- Day selector: **7 days**, **15 days**, or **30 days**
- Dynamic X-axis labels (day names for 7d, dates for longer periods)
- Optimized backend queries (3 grouped SQL queries instead of per-day)

### Status Distribution
- Donut chart showing certificate status breakdown
- Active, Expired, Revoked, Expiring Soon counts

### Expiring Certificates
- List of certificates expiring within 30 days
- Click to open floating detail window

### Recent Activity
- Latest certificate operations (issue, revoke, renew)
- Timestamped entries with user attribution

### System Health
- Service status, uptime, memory usage
- Database size, certificate count

## Layout

- **Draggable grid** - Drag widgets to rearrange
- **Responsive** - Adapts to mobile/tablet/desktop
- **Persistent** - Layout saved to localStorage
- **Reset** - Click the reset button to restore default layout

## Quick Actions

Available via the command palette (Ctrl+K) or sidebar navigation:
- Create Certificate
- Create CA
- Import Certificate
- View Reports

See [User-Manual](User-Manual) for detailed usage.
