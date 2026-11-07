# Reports & Analytics

Complete documentation for the UCM Reports feature, including on-demand report generation, executive PDF reports, and the report scheduler.

---

## Table of Contents

1. [Overview](#overview)
2. [Reports Page](#reports-page)
3. [Available Report Types](#available-report-types)
4. [Executive PDF Report](#executive-pdf-report)
5. [Report Scheduler](#report-scheduler)
6. [API Endpoints](#api-endpoints)
7. [Permissions](#permissions)
8. [Screenshots](#screenshots)

---

## Overview

The Reports feature provides comprehensive reporting and analytics for your PKI infrastructure. You can:

- **Generate on-demand reports** in CSV or JSON format
- **Download an executive PDF** with charts, risk assessment, and recommendations
- **Schedule automated reports** with email delivery on a daily, weekly, or monthly basis

Access Reports from the sidebar: **Governance → Reports**. The page is listed for holders of `read:audit`, but generating or downloading a report also needs `export:audit`, which no built-in role except Admin holds; since 2.243 a custom role can grant it (see [Permissions](#permissions)).

---

## Reports Page

The Reports page uses a modern list-based layout with:

- **Stat cards** at the top: number of report types, scheduled reports, the 3 formats, and the expiring certificates report
- **Report type list** with description, available formats, and inline schedule status
- **Quick actions** — generate, download, or configure schedule for each report type
- **Mobile-responsive** layout that adapts to all screen sizes

---

## Available Report Types

UCM provides 6 report types (5 before 2.243), plus the [Executive PDF](#executive-pdf-report) and the other PDF templates. All of them can be scheduled:

| Report Type | Description | Formats |
|------------|-------------|---------|
| **Expiring Certificates** | Certificates expiring within a configurable window (default 30 days) | CSV, JSON |
| **CA Hierarchy** | Certificate Authority structure (each CA with its parent) and the number of certificates each issued | CSV, JSON |
| **Audit Summary** | The ten most frequent actions, users and resources over the period | CSV, JSON |
| **Compliance Status** | Three fixed checks with a count and a severity: active certificates, expired CAs, certificates expiring within 30 days; certificate policies are not read | CSV, JSON |
| **Certificate Inventory** | Every row of the certificate store with status, issuer, and expiry (pending CSRs included, listed as valid) | CSV, JSON |
| **Revoked Certificates** (since 2.243) | Certificates revoked during the last 30 days, with revocation date and reason. Through the API, `params.days` sets the period and `params.reason` keeps one reason | CSV, JSON |

### Generating a Report

1. Navigate to **Reports** in the sidebar
2. Find the report type you want
3. Click **Generate** or **Download**
4. Select the output format (CSV or JSON)
5. The report downloads immediately

---

## Executive PDF Report

The Executive PDF is a comprehensive multi-section document designed for management review and compliance audits.

### Contents

The PDF report includes the following sections:

1. **Cover Page** — Report title, generation date, and UCM branding
2. **Table of Contents** — Section list
3. **Executive Summary** — High-level PKI health overview with key metrics
4. **Risk Assessment** — Identified risks with severity levels and mitigation recommendations
5. **Certificate Inventory** — Total certificates by status (valid, expired, revoked, expiring)
6. **Compliance Status** — Policy compliance breakdown with violation details
7. **Lifecycle Analysis** — Certificate issuance and expiry trends with charts
8. **CA Infrastructure** — CA hierarchy overview with chain statistics
9. **Recommendations** — Actionable recommendations based on current PKI state

### Charts

The PDF draws horizontal bar charts (status distribution, expiry timeline, compliance breakdown); it has no pie or line chart.

### How to Download

1. Navigate to **Reports**
2. Open the **PDF Reports** tab and click **Download PDF** on the Executive Summary
3. The PDF downloads as `ucm-report-executive-<date>.pdf` (`ucm-executive-report.pdf` when fetched through the API)

Or via API:
```bash
curl -H "X-API-Key: $UCM_API_KEY" \
  https://your-server:8443/api/v2/reports/executive-pdf \
  -o ucm-executive-report.pdf
```

---

## Report Scheduler

The scheduler allows automated report generation and email delivery on a recurring basis.

### Configuration Options

Each report type can be independently scheduled with:

| Setting | Description | Values |
|---------|-------------|--------|
| **Enabled** | Turn scheduling on/off | `true` / `false` |
| **Frequency** | How often to generate | `daily`, `weekly`, `monthly` |
| **Time** | Time of day to generate | `HH:MM` (24-hour format, e.g., `08:00`) |
| **Day of Week** | Day for weekly reports | `0`–`6` (0=Monday, 1=Tuesday, ..., 6=Sunday) |
| **Day of Month** | Day for monthly reports | `1`–`28` |
| **Recipients** | Email addresses for delivery | Up to 50 email addresses per report |
| **Format** | Attachment format | `csv` (default) or `json` for data reports; always `pdf` for the PDF templates. Since 2.243 the report is attached in this format; before, it was always sent as CSV and announced as CSV |

### Setting Up a Schedule

1. Navigate to **Reports**
2. Open the **Schedule** tab
3. Tick the report type to schedule
4. Select **Frequency** (daily, weekly, or monthly)
5. Set the **Time** (e.g., `08:00` for 8 AM)
6. For weekly: select the **Day of Week**
7. For monthly: select the **Day of Month** (1–28)
8. Add **Recipients** — enter email addresses (up to 50)
9. Choose the **Format** (CSV or JSON)
10. Click **Save**

### Schedule Examples

**Daily expiring certificates report at 7 AM:**
```json
{
  "expiring_certificates": {
    "enabled": true,
    "frequency": "daily",
    "time": "07:00",
    "recipients": ["pki-team@example.com"],
    "format": "csv"
  }
}
```

**Weekly compliance report every Monday at 9 AM:**
```json
{
  "compliance_status": {
    "enabled": true,
    "frequency": "weekly",
    "time": "09:00",
    "day_of_week": 0,
    "recipients": ["security@example.com", "compliance@example.com"],
    "format": "json"
  }
}
```

**Monthly executive PDF on the 1st at 8 AM:**

PDF templates are scheduled under `pdf_<template>` keys (`pdf_executive`, `pdf_certificate_inventory`, `pdf_compliance`, `pdf_ca_overview`, `pdf_security_audit`) since 2.243; the older `executive_pdf` key is still accepted. Before 2.243, PDF schedules saved from the Reports page were dropped by the API.

```json
{
  "pdf_executive": {
    "enabled": true,
    "frequency": "monthly",
    "time": "08:00",
    "day_of_month": 1,
    "recipients": ["ciso@example.com", "it-director@example.com"],
    "format": "pdf"
  }
}
```

### Testing Email Delivery

Before relying on scheduled reports, verify your SMTP configuration:

1. Configure SMTP in **Settings → Email**
2. Go to **Reports** and click the test-send button on the report's row
3. Select a report type and enter a recipient
4. Check the inbox for the test report. Since 2.243 it is attached in the schedule's saved format, and a send that fails answers `502` instead of reporting success

Or via API:
```bash
curl -X POST https://your-server:8443/api/v2/reports/send-test \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"report_type": "expiring_certificates", "recipient": "admin@example.com"}'
```

---

## API Endpoints

### List Report Types

```
GET /api/v2/reports/types
```

Returns all available report types with descriptions.

**Permission:** `read:audit`

### Generate Report

```
POST /api/v2/reports/generate
```

Generate a report on-demand.

**Request:**
```json
{
  "report_type": "expiring_certificates",
  "params": {"format": "csv", "days": 30}
}
```

`report_type` is one of `certificate_inventory`, `expiring_certificates`, `ca_hierarchy`, `audit_summary`, `compliance_status` and, since 2.243, `revoked_certificates`. Without `params.format` the content is JSON. `params.days` is the look-ahead of the expiring report (default 30) and the look-back of the revoked report (default 30) and of the audit summary (default 7); `params.reason` keeps one revocation reason (`keyCompromise`, for instance) in the revoked report.

**Permission:** `read:audit`, `export:audit`

### Download Report

```
GET /api/v2/reports/download/<report_type>
```

Download a report as CSV or JSON.

**Query Parameters:**
- `format`: `csv` or `json` (default: `csv`)
- `days`: window for the expiring and revoked reports and the audit summary, 1 to 3650 (default: 30)

**Permission:** `read:audit`, `export:audit`

**Example:**
```bash
curl -H "X-API-Key: $UCM_API_KEY" \
  "https://your-server:8443/api/v2/reports/download/expiring_certificates?format=csv&days=30" \
  -o expiring-certs.csv
```

### Download Executive PDF

```
GET /api/v2/reports/executive-pdf
```

Generate and download the executive PDF report.

**Response:** Binary PDF file (`Content-Type: application/pdf`)

**Permission:** `read:audit`, `export:audit`

### Get Schedule Configuration

```
GET /api/v2/reports/schedule
```

Returns the schedule configuration for all report types.

**Permission:** `read:audit`

**Response:**
```json
{
  "success": true,
  "data": {
    "expiring_certificates": {
      "enabled": true,
      "frequency": "daily",
      "time": "07:00",
      "day_of_week": 1,
      "day_of_month": 1,
      "recipients": ["admin@example.com"],
      "format": "csv"
    },
    "compliance_status": {
      "enabled": false,
      "frequency": "weekly",
      "time": "08:00",
      "day_of_week": 1,
      "day_of_month": 1,
      "recipients": [],
      "format": "csv"
    }
  }
}
```

### Update Schedule Configuration

```
PUT /api/v2/reports/schedule
```

Update the schedule for one or more report types.

**Request:**
```json
{
  "expiring_certificates": {
    "enabled": true,
    "frequency": "daily",
    "time": "07:00",
    "recipients": ["pki-team@example.com"],
    "format": "csv"
  }
}
```

**Validation:**
- `frequency`: must be `daily`, `weekly`, or `monthly`
- `time`: must be `HH:MM` format (00:00–23:59)
- `day_of_week`: 0–6 (required for weekly)
- `day_of_month`: 1–28 (required for monthly)
- `recipients`: valid email addresses, maximum 50 per report
- `format`: `csv` or `json`; another value falls back to `csv` (since 2.243). Always `pdf` for `executive_pdf` and `pdf_<template>` keys
- A body that is not an object, or a schedule that is not one, is refused with `400` (since 2.243)

**Permission:** `write:settings`

### Send Test Report

```
POST /api/v2/reports/send-test
```

Send a test report email to verify SMTP configuration.

**Request:**
```json
{
  "report_type": "expiring_certificates",
  "recipient": "admin@example.com"
}
```

`report_type` may be any schedule key (a report type, `pdf_<template>` or `executive_pdf`). Since 2.243 the report is attached in the schedule's saved format (PDF for the PDF templates), an optional `format` (`csv` or `json`) overrides it, and a send that fails answers `502`.

**Permission:** `write:settings`

---

## Permissions

| Action | Required Permissions |
|--------|---------------------|
| View report types | `read:audit` |
| Generate/download reports | `read:audit` + `export:audit` |
| Download executive PDF | `read:audit` + `export:audit` |
| View schedule settings | `read:audit` |
| Modify schedule settings | `write:settings` |
| Send test report | `write:settings` |

**Roles:**
- **Admin**: full access to all report features.
- **Operator**: sees the page, the report types and the schedules (`read:audit`), and can change schedules and send a test report (`write:settings`). Cannot generate or download a report: it lacks `export:audit`.
- **Auditor**: sees the page, the report types and the schedules. Cannot generate or download a report.
- **Viewer**: no access (no `read:audit`).

Groups cannot grant `export:audit`. Since 2.243 a [custom role](User-Management#custom-roles) can, so a user who must generate reports does not need the Admin role.

---

## Screenshots

*Screenshots will be added in a future update.*

<!-- TODO: Add screenshots
- Reports page overview with stat cards
- Report scheduler modal
- Executive PDF cover page
- Executive PDF charts section
-->

---

**See also:** [Dashboard](Dashboard) | [Audit Logs](Audit-Logs) | [API Reference](API-Reference)

[← Back to Wiki Home](Home)
