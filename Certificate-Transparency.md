# Certificate Transparency (RFC 6962)

Certificate Transparency (CT) is a framework defined in [RFC 6962](https://www.rfc-editor.org/rfc/rfc6962) that provides an open, auditable log of all issued TLS/SSL certificates. CT helps detect misissued or rogue certificates.

## Overview

CT works by requiring Certificate Authorities to submit certificates (or pre-certificates) to public CT logs before or after issuance. The logs return **Signed Certificate Timestamps (SCTs)** that prove the certificate was logged.

## How UCM Supports CT

UCM can submit the certificates it issues to CT logs, and embed the resulting SCTs in the certificate. Everything is off by default.

> **Privacy and scope.** CT logs are public and permanent. Submitting a certificate publishes its subject and every DNS name in its SANs, including internal hostnames, for anyone to read. Public logs normally accept only chains that end in a publicly trusted root, so certificates from a private UCM root are usually refused. Enable CT only for CAs whose certificates are meant to be publicly logged.

### Settings

**Settings** > **Certificate Transparency** (admin; `/settings?tab=ct` opens the section). The section's changes are stored with the save bar of the Settings page.

| Setting | Effect |
|---------|--------|
| **Enable Certificate Transparency** | Allows manual submission, auto-submit and, since 2.243, SCT embedding: the embedding switches below apply, and are shown, only while CT is enabled. Before 2.243 they applied even with CT disabled |
| **CT Log URLs** | Logs to submit to. Default since 2.243: Google Argon 2026h2 and 2027h1 (`https://ct.googleapis.com/logs/us1/argon2026h2/`, `.../argon2027h1/`) and Cloudflare Nimbus 2026 and 2027 (`https://ct.cloudflare.com/logs/nimbus2026/`, `.../nimbus2027/`); before, the list named the retired Argon 2026h1 shard. Temporally sharded logs only accept certificates whose expiry falls in their window, so review the list as shards roll over. Saving the settings without a `ct_log_urls` field (API) keeps the built-in logs; a list emptied in the interface is saved as no log at all, so submissions go nowhere: restore the URLs to submit again. Since 2.245 a URL that is not `http(s)://`, or that targets loopback or a cloud metadata address, is refused when saving |
| **Auto-submit new certificates to CT logs** | With embedding off, submits each issued certificate and its issuer to the logs in the background and stores the returned SCTs, which appear in its details when the logs answer. Since 2.243 on every issuance path (form, CSR signing, renewals, approvals, ACME, SCEP, EST); before, only mTLS enrolment certificates were submitted |
| **Embed SCTs at issuance (pre-certificate flow)** | Submits a pre-certificate before issuance and embeds the SCT list (OID `1.3.6.1.4.1.11129.2.4.2`) in the final certificate |
| **Require SCTs (fail issuance if no log responds)** | With embedding on, refuses to issue when no log returns an SCT |

> **Warning:** while CT is enabled, **Require SCTs** applies to every issuance path (web, ACME, EST and the others). If the CT logs are unreachable or refuse your chain, **all** issuance fails until the setting is turned off.

UCM produces RFC 6962 pre-certificates and talks to RFC 6962 logs only.

### Manual submission

An already issued certificate can be submitted with `POST /api/v2/certificates/<id>/submit-ct` (`write:certificates`). CT must be enabled; the call fails if no log accepts the certificate.

### Display

In the certificate's inspector, **Overview** > **More details** > **Fingerprints** lists under **CT SCTs** the log of each SCT UCM recorded for the certificate, each URL in a chip that copies it, or "No SCTs, not submitted to CT logs"; embedded SCTs are recorded only for certificates issued from the issue form and renewals. The **Extensions** tab shows whether a Signed Certificate Timestamps (SCT) list extension is present. Manual submission has no button: use the API above.

## CT in the PKI Ecosystem

### Why CT Matters

1. **Transparency**: All publicly trusted certificates are logged and auditable
2. **Detection**: Domain owners can monitor logs for unauthorized certificates
3. **Accountability**: CAs that misissue certificates can be identified
4. **Browser requirements**: Chrome, Safari, and other browsers require SCTs for trusted certificates

### CT Requirements by Browser

| Browser | CT Required | SCTs Needed |
|---------|-------------|-------------|
| Chrome | Yes (since 2018) | 2-3 SCTs from independent logs |
| Safari | Yes (since 2021) | 2 SCTs from once/currently qualified logs |
| Firefox | No (planned) | N/A |

### CT for Internal PKI

CT is primarily relevant for **publicly trusted certificates**. For internal/private PKI:

- Internal CAs are not required to log to public CT logs
- Private CT logs can be deployed for internal audit purposes. UCM checks a log's TLS certificate against the Mozilla roots bundled with Python, not the system store: for a log served under an internal CA, point `REQUESTS_CA_BUNDLE` at a PEM bundle that includes it, in `ucm.env` (in `/etc/ucm`, or the `UCM_CONFIG_DIR` directory) or the container environment, then restart UCM (on every node in [High Availability](High-Availability) mode)
- UCM issues certificates without SCTs unless CT is configured (see above)

## Monitoring Certificate Transparency

### External CT Monitoring Tools

- [crt.sh](https://crt.sh): Search CT logs for certificates issued to your domains
- [Google CT Dashboard](https://transparencyreport.google.com/https/certificates): Google's CT log statistics

### Setting Up Monitoring

To detect unauthorized certificate issuance for your domains:

1. Visit [crt.sh](https://crt.sh) and search for your domain
2. Set up alerts via a monitoring service such as [Cert Spotter](https://sslmate.com/certspotter/)
3. Review alerts for any unexpected certificates

## See Also

- [Certificate Operations](Certificate-Operations): Managing certificates
- [Certificate Discovery](Certificate-Discovery): Discovering certificates on your network
- [RFC 6962](https://www.rfc-editor.org/rfc/rfc6962): Certificate Transparency specification
- [RFC 9162](https://www.rfc-editor.org/rfc/rfc9162): Certificate Transparency Version 2.0
