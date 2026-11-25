# Certificate Templates
Templates provide predefined configurations for common certificate types.

## Overview

Instead of manually configuring each certificate, use templates for:
- Consistent settings across certificates
- Faster certificate issuance
- Reduced configuration errors

**Permissions.** Every built-in role can read and use templates (`read:templates`). Creating, editing, duplicating and importing need `write:templates`, deleting needs `delete:templates`: among the built-in roles only Admin holds them (Operator has `read:templates` only). Pinning a template to a CA needs both `write:cas` and `write:templates`.

## Built-in Templates

| Template | Purpose | Key Usage | EKU |
|----------|---------|-----------|-----|
| **Web Server (TLS/SSL)** | Web servers, APIs | Digital Signature, Key Encipherment | Server Auth |
| **Email Certificate (S/MIME)** | Email encryption/signing | Digital Signature, Key Encipherment, Data Encipherment | Email Protection |
| **VPN Server** | OpenVPN, IPsec, WireGuard servers | Digital Signature, Key Encipherment | Server Auth, IPsec End System |
| **VPN Client** | VPN user authentication | Digital Signature, Key Encipherment | Client Auth, IPsec User |
| **Code Signing** | Software signing | Digital Signature | Code Signing |
| **Client Authentication** | User/device authentication (802.1X, mTLS) | Digital Signature, Key Encipherment | Client Auth |
| **Smartcard Logon** (since v2.224) | Windows smartcard / PKINIT logon to Active Directory | Digital Signature, Key Encipherment | Client Auth, Microsoft Smartcard Logon (`1.3.6.1.4.1.311.20.2.2`), with the user's UPN as an otherName SAN |

Key usage is adjusted to the key algorithm at issuance. `keyEncipherment` and `dataEncipherment` describe RSA key transport, so a certificate issued for a non-RSA key (EC, Ed25519) never carries them whatever the template lists (RFC 5480 §3): a TLS template yields `digitalSignature` only, and an S/MIME template yields `keyAgreement` in their place. RSA keys get the bits exactly as listed.

Since v2.224 the template editor offers `msSmartcardLogin` in the Extended Key Usage list and `UPN` among the SAN types, so a custom smartcard logon template can be assembled as well. At issuance, enter the account's UPN (`john.doe@example.com`) as a UPN SAN: it is encoded as the Microsoft UPN otherName (`1.3.6.1.4.1.311.20.2.3`) that smartcard logon and PKINIT expect.

## Using Templates

### When Issuing Certificates

1. Go to **Certificates** > **Issue Certificate**
2. Select a **Template** from the dropdown
3. Template settings are applied automatically
4. Override any settings as needed
5. Fill in the subject (CN, SANs, etc.)
6. Click **Issue**

### Template Settings Applied

- **Validity Period** - Default certificate lifetime
- **Key Type & Size** - RSA/ECDSA and key size
- **Digest Algorithm** - SHA256, SHA384, SHA512
- A template saved without a key type takes the default issue key: RSA-2048, or RSA-3072 when the compliance profile in scope refuses RSA-2048.
- **Key Usage** - What the key can be used for
- **Extended Key Usage** - Specific purposes (TLS, signing, etc.)
- **Subject DN Template** - Default subject fields

## Creating Custom Templates

1. Navigate to **Templates** in the sidebar
2. Click **Create Template**
3. Configure:
   - **Name** - Template identifier
   - **Description** - Purpose description
   - **Type** - Template type (`web_server`, `email`, `vpn_server`, `vpn_client`, `code_signing`, `client_auth`, `ocsp_signing`, `smartcard_logon`, `piv`, `custom`)
   - **Validity Days** - Default lifetime
   - **Key Type** - Combined type and size: `RSA-2048`, `RSA-3072`, `RSA-4096`, `EC-P256`, `EC-P384`, `EC-P521`, `EC-BP256`, `EC-BP384`, `EC-BP512` and `ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87`. `ED25519` is refused since v2.222 (the issuance path cannot generate an Edwards key); key types are stored under these canonical labels, a legacy spelling such as `ec:p384` being converted at upgrade (v2.240)
   - **Digest** - Hash algorithm (sha256, sha384, sha512). Since v2.251 it is a preference on the issue form, Sign CSR, SCEP profiles, WSTEP and approvals: raised to the digest matching the CA key when weaker (SHA-384 under a P-384 CA, SHA-512 under P-521), and moved to the closest stronger one the [issuance policies](Approval-Workflows) allow when a policy forbids it. The issue form and approvals then show a notice (`Signature digest SHA256 replaced by SHA384 by policy "..."`) instead of failing with 400. An ACME profile keeps its own digest
   - **Key Usage** - Select applicable usages
   - **Extended Key Usage** - Select purposes
   - **SAN Types** - SAN types (DNS, IP, Email, URI, UPN) a request made with the template may carry. None checked: every type is allowed
   - **Enforce the allowed SAN types** (since 2.243) - When on, the issue form, Sign CSR, ACME profiles, SCEP, WSTEP, renewals and approvals refuse a request carrying another name type, naming it. On for new templates; templates created before 2.243 and the built-in ones accept every type until it is turned on. Before 2.243 the SAN types were never enforced
   - **DN Template** - Default subject fields, including a subject **Email** (v2.234) that Issue Certificate fills in when the template is chosen; on email and combined certificates it also becomes an email SAN
   - **Custom extensions** (since v2.251) - X.509 extensions UCM does not model, see [Custom extensions](#custom-extensions-since-v2251)
4. Click **Save**

A template describes end-entity certificates: the CA-only key usages `keyCertSign` and `cRLSign` are dropped (v2.228). Templates have no maximum validity: the field was removed in v2.236 because nothing stored it; a ceiling is set on an [issuance policy](Approval-Workflows), which caps issuance and renewal.

**Names taken from the CN (v2.252).** On Sign CSR, EST and WSTEP, a request without SAN gets a DNS name from its CN only when the CN is in DNS name syntax. A one-label CN (`intranet`) gives one only on a host type: a server, device or combined certificate. A client or code signing certificate needs a dotted CN, and an S/MIME certificate or a sub-CA never gets one. A host-like server CN that gives no DNS name returns a notice.

**S/MIME CN and name constraints (v2.252).** The dotted CN of an S/MIME certificate (`john.doe`) names a person. It is checked as a DNS name against the CA's [name constraints](CA-Management#advanced-constraints) only when the certificate also carries serverAuth, anyExtendedKeyUsage or no EKU. SCEP applies the same rule to the EKUs it issues.

**Recorded certificate type (v2.252).** EST, WSTEP and SCEP certificates record the type they are signed as, shown in their details and in the API of a renewal approval request. EST records device. SCEP and WSTEP share one rule on the issued EKUs: serverAuth, anyExtendedKeyUsage or no EKU gives server; emailProtection or EFS gives email; clientAuth, or Smartcard Logon alone or with clientAuth, gives client; code signing alone gives code signing; any other set gives server. A WSTEP template with EFS alone, Smartcard Logon alone or code signing alone is therefore no longer issued as a server certificate. Certificates issued earlier keep their recorded type.

## qcStatements (ETSI EN 319 412-5)

A template can add the qcStatements extension (RFC 3739, ETSI EN 319 412-5) and extra certificate policy OIDs. The editor has a **qcStatements and policy OIDs** block; every field is optional.

| Field | Meaning |
|---|---|
| **QcCompliance** | Qualified certificate statement |
| **QcCClegislation** | ISO 3166 country codes of the legal framework under which a non-EU certificate is qualified, used with QcCompliance; left out for an EU qualified certificate |
| **QcType** | `esign` (electronic signature), `eseal` (electronic seal) or `web` (website authentication) |
| **QcSSCD** | The private key is in a qualified signature creation device |
| **QcPDS** | PKI disclosure statements: an `https` URL and a two-letter language code each, at most one per language; an EU qualified certificate needs one in English |
| **QcRetentionPeriod** | Retention period, in years |
| **QcLimitValue** | Currency (ISO 4217), amount and exponent |
| **Semantics identifier** | `natural`, `legal`, `eidas-natural` or `eidas-legal` |

**Policy OIDs.** The template also takes certificate policy OIDs (up to 20), added after the CA's CPS policy. The ETSI policies usually paired with these statements:

| Policy | OID |
|---|---|
| QCP-n | `0.4.0.194112.1.0` |
| QCP-l | `0.4.0.194112.1.1` |
| QCP-n-qscd | `0.4.0.194112.1.2` |
| QCP-l-qscd | `0.4.0.194112.1.3` |
| QCP-w | `0.4.0.194112.1.4` |

**Where they apply.** Certificates issued from the UI, Sign CSR (single and bulk), ACME, SCEP and approvals carry the extension and the policies, and a renewal keeps them. EST, WSTEP and mTLS enrollment do not add them.

**Checking the result.** The certificate details decode the extension. Run the `etsi` profile of the lint dialog on the certificate (see [Certificate Operations](Certificate-Operations#conformance-linting-v2170)).

> **Warning.** QcCompliance is a legal statement that a certificate is a qualified certificate under eIDAS, and only a qualified trust service provider may make it. UCM adds what you declare and does not check your status: it does not make a certificate qualified.

Out of scope: QcIdentMethod, QcQSCDlegislation and the PSD2 statements (ETSI TS 119 495). The API fields are described in the [API reference](API-Reference).

## Custom extensions (since v2.251)

A template can add X.509 extensions UCM has no setting for, each given by its **OID**, a **Critical** flag and its **Value**: the DER encoding of the extension value in hex (`value_base64` is accepted over the API). The value must be one DER element and is copied as given, never parsed. The upgrade adds the `custom_extensions` column, empty for every existing template (migration 127).

- **Limits.** At most 20 extensions of 4096 bytes each, one entry per OID. An extension UCM sets itself or the X.509 parser reads (key usage, names, key identifiers, policies, qcStatements, the Microsoft template and SID extensions...) is refused with 400: it keeps its dedicated setting.
- **Critical.** A client that does not recognise a critical extension must reject the certificate (RFC 5280 §4.2): tick it only when every relying party understands it.
- **Where they apply.** Issue form, Sign CSR (end-entity certificates only), ACME and SCEP profiles bound to the template, WSTEP (the matched template) and approvals; a renewal keeps those of the certificate it renews, the template's current entries replacing those of the same OID. EST and mTLS enrollment use no template and add none.
- **Per request.** The issue form, and `custom_extensions` on `POST /api/v2/certificates` and Sign CSR, add extensions of their own; an entry with the OID of one of the template's replaces it.
- **Stored list invalid.** A list that no longer validates (a restored or hand-edited row) is reported in `custom_extensions_error`, and issuance from the template is refused until it is fixed or cleared.

The certificate and CA details list the extensions UCM has no section for, with their raw value.

## Managing Templates

### System and custom templates
The list's type column says **System** (built in) or **Custom** (since v2.233). A system template cannot be edited or deleted: both actions are greyed with the reason, while **Duplicate** (to make an editable copy) and **Export** stay available. The **Show system** toggle hides the built-in templates; it is remembered and forced on while no custom template exists.

Since 2.248 **Deactivate**, in the details of any template, system ones included, takes it out of use: the Issue Certificate form and Windows autoenrollment no longer offer it, and the list shows an **Inactive** badge. **Activate** brings it back. It is the one change a system template accepts (`PUT /api/v2/templates/<id>` with `{"is_active": false}` alone); to change anything else, duplicate it.

### Edit Template
Click on a template to view/edit its settings.

Since 2.243 a disabled template is refused by the issue form, CSR signing, approvals and new SCEP and ACME profile bindings, as Windows enrollment already did.

### Export Templates
Click **Export** on a template to download it as JSON. `GET /api/v2/templates/export` returns every non-system template at once, for backup or migration.

### Import Templates
Click **Import** to load templates from a JSON file or pasted JSON; one file can hold several templates (v2.234), and the result reports what was imported, updated or skipped. Subject fields, key usage, extended key usage, the AD-derived subject, autoenrollment, allowed AD group, pinned subject fields and, since v2.251, custom extensions survive an export and import round trip. Since v2.249 the switches `is_active`, `enforce_san_types`, `ad_derived_subject` and `autoenroll_enabled` take only `true` or `false`: the API answers 400 for anything else (`"false"`, `0`, `1`), and an import skips only that template, with the reason.

### Delete Template
Built-in templates cannot be deleted. Custom templates can be deleted if not in use; a template bound to an ACME profile or a SCEP profile must be unbound first. Since v2.252 certificates issued or renewed through [WSTEP](Windows-Autoenrollment) record the template they matched, so they count in the template's usage and keep it from being deleted; certificates issued before are unchanged.

### Templates bound to protocols
An [ACME profile](ACME-Support) or a [SCEP profile](SCEP-Server) can bind a template, whose key usage and extended key usage then govern the certificates issued there. Templates granting OCSP signing, timestamping, any purpose or Smartcard Logon are refused for ACME profiles, as are CA templates (since v2.221), and for SCEP profiles, where Smartcard Logon is allowed only with Intune validation (since v2.228).

## Template Pinning (v2.159+)

Pin templates to specific CAs for quick access during certificate issuance.

### Why Pin Templates?

- **Faster Workflows**: Pinned templates appear first in the dropdown
- **Reduced Errors**: Limit visible templates to relevant ones for each CA
- **Clear Separation**: Different template sets for dev/staging/prod CAs

### How to Pin Templates

1. Open the CA's floating detail window (click on a CA)
2. Click **Manage Pins** in the action bar
3. In the modal, click a template to pin or unpin it: each click applies at once
4. Click **Close**

### Using Pinned Templates

When issuing a certificate from a CA with pinned templates:

1. Go to **Certificates** > **Issue Certificate**
2. Select the CA
3. Pinned templates appear at the top with a pushpin icon
4. Click **Show all templates** to see the full list
5. Select your template and proceed as normal

### Managing Pins

- **Pin**: Select a template in the Manage Pins modal
- **Unpin**: Deselect a pinned template in the modal
- **View All**: Use the "Show all X templates" toggle in the dropdown

### API Access

```bash
# Pin a template to a CA
curl -X POST "https://ucm:8443/api/v2/cas/{ca_id}/templates/{template_id}/pin" \
  -H "X-API-Key: $UCM_API_KEY"

# Unpin a template from a CA
curl -X DELETE "https://ucm:8443/api/v2/cas/{ca_id}/templates/{template_id}/pin" \
  -H "X-API-Key: $UCM_API_KEY"

# List pinned templates for a CA
curl -X GET "https://ucm:8443/api/v2/cas/{ca_id}/templates" \
  -H "X-API-Key: $UCM_API_KEY"
```

## API Access

```bash
# List templates
curl -X GET "https://ucm:8443/api/v2/templates" \
  -H "X-API-Key: $UCM_API_KEY"

# Create template
curl -X POST "https://ucm:8443/api/v2/templates" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My Template",
    "template_type": "web_server",
    "validity_days": 365,
    "key_type": "RSA-2048",
    "digest": "sha256",
    "extensions_template": {
      "key_usage": ["digitalSignature", "keyEncipherment"],
      "extended_key_usage": ["serverAuth"]
    }
  }'
```

## Template Inheritance via the API (since v2.204)

An issuance request that carries a `template_id` but no `key_type` / `validity_days` inherits them from the template — the UI already prefilled them, and the API now behaves the same. Explicit request values still win.

## Divergence Tracking (since v2.205)

Key type and validity are template *defaults* that a request may legitimately override (the digest cannot be chosen by a request). Certificates issued from a template keep their template link and record **which of those fields were explicitly overridden**:

- The certificate detail shows the template name with a **"modified from template"** indicator listing the divergent fields
- The certificate list has a **Template filter** to find diverged certificates (API: `?template_modified=true` on `GET /api/v2/certificates`)
- The record is exposed as `template_overrides` (a list of field names) in the certificate API responses
- It is written at issuance and **frozen** — editing the template later does not rewrite history, and renewals at par keep it

## Active Directory Autoenrollment Flags (since v2.207)

Templates carry opt-in flags used by Windows autoenrollment (XCEP/WSTEP):

| Flag | Effect |
|------|--------|
| `autoenroll_enabled` | Advertise the template with `autoEnroll=true` in XCEP policy — the Enroll/Autoenroll split real AD CS enforces |
| `ad_derived_subject` | Derive the subject of deliberately-empty autoenrollment CSRs from Active Directory via the AD Connector |
| `allowed_ad_group` | Restrict enrollment to members of an AD group (nested groups included) |
| `pinned_subject_fields` (v2.208) | Pin C/ST/L/O/OU subject values — CSR/AD-supplied values are overridden, while CN and SANs stay dynamic |

See [Windows Autoenrollment](Windows-Autoenrollment) for the full setup.

---

[← Back to Home](Home) | [Certificate Operations →](Certificate-Operations)

---

## Notes (v2.195)

- The template **digest** is now honored when issuing from the certificate menu (previously the signature was always SHA-256 regardless of the template).
- The templates list shows a **live usage counter** computed from issued certificates, and each issued certificate keeps a link to the template used.
