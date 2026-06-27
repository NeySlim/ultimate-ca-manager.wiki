# Release Notes v2.179

**Release Date:** June 27, 2026

## Overview

UCM v2.179 is a focused maintenance release: two user-reported UI bugs are fixed and a downloadable diagnostic log bundle makes support tickets easier to file.

## Fixed

### Dashboard could not be scrolled on smaller desktop viewports (#144)

On laptops where the sidebar narrowed the dashboard grid below the large breakpoint, the grid rendered a non-scrollable multi-row layout clipped inside a fixed-height container. The lower widgets (Recent Activity, System Health, ACME Accounts, Trust Store Expiry) were unreachable. The grid container now scrolls vertically when the layout overflows instead of being clipped.

### Certificate linting spawned a cascade of error toasts (#145)

The conformance-lint modal (`CertificateLintModal`) retriggered its own fetch in a loop whenever a lint call failed, because the toast-dispatch callbacks it depended on were recreated on every render — so a failed lint surfaced as an unbounded stack of "Could not lint certificate" toasts. Toast / notification callbacks are now stable, and the modal guards against concurrent lint calls, so a failed lint surfaces a single error.

## Added

### Downloadable diagnostic log bundle

A new **Settings → About → Diagnostic** section exposes an admin-only button that downloads a ZIP of the most relevant logs (`ucm.log`, `error.log`, `access.log`, the last lines of the systemd journal when available) plus a short secret-free system diagnostic (version, DB backend, migration number, services status).

Sensitive tokens are redacted before packaging:

- `Authorization: Bearer ...` / bare `Bearer ...` tokens
- `password=...`, `secret=...`, `pass=...`, `passwd=...` assignments
- `token=...`, `api_key=...`, `access_token=...`, `refresh_token=...`
- JWT-like strings (three base64 segments)
- whole PEM private-key blocks

Each log file is capped (2 MB for app/error logs, 1 MB for access log), so the bundle stays lightweight and the most recent activity is always present. The download is audited as `log_bundle_downloaded`. See [Monitoring → Diagnostic Log Bundle](Monitoring#diagnostic-log-bundle-v2179).

## Upgrade Notes

- No action required. No schema migration in this release.
- On Docker the container logs go to stdout/journald rather than `/var/log/ucm/*` files, so the bundle contains only `system.txt`; use `docker logs` for full container logs.
- On systemd hosts where the `ucm` user is not in the `systemd-journal` group, the journal is omitted (file logs are still included).

## Validation

Smoke-tested on the Debian package, RPM package and Docker image (SQLite and PostgreSQL); all three distro targets passed the 13/13 API smoke and 12/12 real-UI use-case suites. The three fixes of the release were individually re-validated on each target. See the [v2.179 release](https://github.com/NeySlim/ultimate-ca-manager/releases/tag/v2.179).
