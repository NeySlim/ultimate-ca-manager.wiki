# Reports & Analytics

**Version:** 3.7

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

---

## Overview

The Reports feature provides comprehensive reporting and analytics for your PKI infrastructure. You can:

- **Generate on-demand reports** in CSV or JSON format
- **Download an executive PDF** with charts, risk assessment, and recommendations
- **Schedule automated reports** with email delivery on a daily, weekly, or monthly basis

Open **Reports** from the **Governance** group of the **Modules** menu, or through the search (Ctrl K). The page is listed for holders of `read:audit`, but generating or downloading a report also needs `export:audit`, which no built-in role except Admin holds; a custom role can grant it (see [Permissions](#permissions)). Every report except the audit summary, and every PDF, also needs `read:certificates`, and lists only the CAs the caller reads.

---

## Reports Page

![Reports](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/reports.png)

In UCM 3.0 Phare the Reports page is a work queue of the scheduled reports:

- **Scheduled**: the scheduled reports grouped by next run (*Next run within 24 h*, then *Scheduled*), each with its frequency and time, its current figure or format, its recipients, when it next runs and a **Download** button
- **Not scheduled**: the other reports, data reports and PDF templates, folded below, each with **Download** and **Schedule…**
- **Bulk**: tick several reports to download them together, or to **Suspend the schedule** of each
- **Inspector**: a report's name opens it in the dock, with its sections **Report** (schedule, next run, current figure, and *See these certificates* for the inventory, expiring and revoked reports), **Runs** (the server keeps no run history: the schedule and the next run are what is known) and **Preview** (**Compute** generates the rows now). Its ⋯ menu holds **Change the schedule…** and **Send a test…**
- **Page actions**: **Build a PDF…** composes a PDF from chosen sections, **Schedule a report** opens the schedule dialog

---

## Available Report Types

UCM provides 6 data report types, plus the [Executive PDF](#executive-pdf-report) and the other PDF templates (Certificate Inventory, Compliance Report, CA Overview, Security & Audit). All of them can be scheduled:

| Report Type | Description | Formats |
|------------|-------------|---------|
| **Expiring Certificates** | Certificates expiring within a configurable window (default 30 days) | CSV, JSON |
| **CA Hierarchy** | Certificate Authority structure (each CA with its parent) and the number of certificates each issued | CSV, JSON |
| **Audit Summary** | The ten most frequent actions, users and resources over the period | CSV, JSON |
| **Compliance Status** | Three fixed checks with a count and a severity: active certificates, expired CAs, certificates expiring within 30 days; certificate policies are not read | CSV, JSON |
| **Certificate Inventory** | Every row of the certificate store with status, issuer, and expiry (pending CSRs included, listed as valid) | CSV, JSON |
| **Revoked Certificates** | Certificates revoked during the last 30 days, with revocation date and reason. Through the API, `params.days` sets the period and `params.reason` keeps one reason | CSV, JSON |

### Generating a Report

1. Open **Reports**
2. Find the report in **Scheduled** or **Not scheduled**
3. Click **Download**: the report downloads at once, in the format of its schedule (CSV unless JSON was chosen)
4. To see its rows on screen first, open the report and click **Compute** in its **Preview** section

In CSV files a cell starting with `=`, `+`, `-`, `@`, a tab or a carriage return is written with a leading `'`, so a spreadsheet does not run it as a formula. An expiry of 9999-12-31T23:59:59Z, a certificate or CA without expiry, is written `No expiry` (since 3.9).

---

## Executive PDF Report

The Executive PDF is a comprehensive multi-section document designed for management review and compliance audits.

### Contents

The PDF report includes the following sections:

1. **Cover Page**: report title, generation date, and UCM branding
2. **Table of Contents**: section list
3. **Executive Summary**: high-level PKI health overview with key metrics
4. **Risk Assessment**: identified risks with severity levels and mitigation recommendations
5. **Certificate Inventory**: total certificates by status (valid, expired, revoked, expiring)
6. **Compliance Status**: policy compliance breakdown with violation details
7. **Lifecycle Analysis**: certificate issuance and expiry trends with charts
8. **CA Infrastructure**: CA hierarchy overview with chain statistics
9. **Recommendations**: actionable recommendations based on current PKI state

### Charts

The PDF draws horizontal bar charts (status distribution, expiry timeline, compliance breakdown); it has no pie or line chart.

### How to Download

1. Open **Reports**
2. Click **Download** on **Executive Summary (PDF)** (under **Not scheduled** until it is scheduled)
3. The PDF downloads as `ucm-report-executive-<date>.pdf` (`ucm-executive-report.pdf` when fetched through `/executive-pdf`)

**Build a PDF…** composes a PDF from the sections you tick (`POST /api/v2/reports/pdf/generate` with `sections`, or `template`).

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
| **Day of Week** | Day for weekly reports | `0` to `6` (0=Monday, 1=Tuesday, ..., 6=Sunday) |
| **Day of Month** | Day for monthly reports | `1` to `28` |
| **Recipients** | Email addresses for delivery | Up to 50 email addresses per report |
| **Format** | Attachment format | `csv` (default) or `json` for data reports; always `pdf` for the PDF templates |

The scheduler runs on UTC time and the API takes the time in UTC. The page shows and takes the time in your timezone; where converting would move a weekly or monthly run to another day, it keeps the UTC time and says so. In high availability a scheduled report is sent once, by the leader node.

### Setting Up a Schedule

1. Open **Reports** and click **Schedule a report** (or **Schedule…** on a report not scheduled)
2. Choose the report under **Content** (a data report or a PDF template)
3. Select **Frequency** (daily, weekly, or monthly)
4. Set the **Sending time** (e.g., `08:00`)
5. For weekly: select the **Day of week**
6. For monthly: select the **Day of month** (1 to 28)
7. Add **Recipients**: one or more addresses separated by commas (up to 50)
8. Choose the **Format** (CSV or JSON; PDF for a template)
9. Click **Schedule**

A scheduled report is changed with **Change the schedule…** and stopped with **Suspend the schedule**.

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

PDF templates are scheduled under `pdf_<template>` keys (`pdf_executive`, `pdf_certificate_inventory`, `pdf_compliance`, `pdf_ca_overview`, `pdf_security_audit`); the older `executive_pdf` key is still accepted.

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

1. Configure SMTP in **Settings → SMTP**
2. Open the report on the **Reports** page and choose **Send a test…** in its ⋯ menu
3. Enter the **Recipient Email** and click **Send**
4. Check the inbox for the test report. It is attached in the schedule's saved format; a send that fails answers `400` as a failed connection test (`details.reason` `not_configured`, `secret_unreadable` or `failed`); an unexpected error answers `500`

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

`report_type` is one of `certificate_inventory`, `expiring_certificates`, `ca_hierarchy`, `audit_summary`, `compliance_status` and `revoked_certificates`. Without `params.format` the content is JSON. `params.days` is the look-ahead of the expiring report (default 30) and the look-back of the revoked report (default 30) and of the audit summary (default 7); `params.reason` keeps one revocation reason (`keyCompromise`, for instance) in the revoked report.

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

### PDF Templates and Custom PDF

```
GET  /api/v2/reports/pdf/templates
POST /api/v2/reports/pdf/generate
```

The first lists the templates and the sections (`read:audit`). The second generates a PDF from a `template` or a list of `sections` (all sections when neither is given; `400` when none of the sections given is valid), named `ucm-report-<template or custom>-<date>.pdf` (`read:audit`, `export:audit`).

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
- `time`: must be `HH:MM` format (00:00 to 23:59), UTC
- `day_of_week`: 0 to 6, 0 being Monday (defaults to 1, Tuesday, when left out)
- `day_of_month`: 1 to 28 (defaults to 1)
- `recipients`: valid email addresses, maximum 50 per report
- `format`: `csv` or `json`; another value falls back to `csv`. Always `pdf` for `executive_pdf` and `pdf_<template>` keys
- A body that is not an object, or a schedule that is not one, is refused with `400`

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

`report_type` may be any schedule key (a report type, `pdf_<template>` or `executive_pdf`). The report is attached in the schedule's saved format (PDF for the PDF templates), an optional `format` (`csv` or `json`) overrides it, and a send that fails answers `400` as a failed connection test (`details.reason` `not_configured`, `secret_unreadable` or `failed`); an unexpected error answers `500`.

**Permission:** `write:settings`

---

## Permissions

| Action | Required Permissions |
|--------|---------------------|
| View report types and PDF templates | `read:audit` |
| Generate/download reports | `read:audit` + `export:audit`, plus `read:certificates` for every report except the audit summary (rows limited to the CAs the caller reads) |
| Download executive PDF | `read:audit` + `export:audit` + `read:certificates` |
| View schedule settings | `read:audit` |
| Modify schedule settings | `write:settings` |
| Send test report | `write:settings` |

**Roles:**
- **Admin**: full access to all report features.
- **Operator**: sees the page, the report types and the schedules (`read:audit`), and can change schedules and send a test report (`write:settings`). Cannot generate or download a report: it lacks `export:audit`, so the page shows no Download button.
- **Auditor**: sees the page, the report types and the schedules. Cannot generate or download a report.
- **Viewer**: no access (no `read:audit`).

Groups cannot grant `export:audit`. A [custom role](User-Management#custom-roles) can, so a user who must generate reports does not need the Admin role.

---

**See also:** [Overview](Dashboard) | [Audit Logs](Audit-Logs) | [API Reference](API-Reference)

[← Back to Wiki Home](Home)
