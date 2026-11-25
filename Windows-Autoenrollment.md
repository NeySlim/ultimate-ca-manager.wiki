# Windows Autoenrollment (MS-XCEP / MS-WSTEP)

**Version:** 2.254.1 (introduced in 2.207)  
**Status:** ✅ Production Ready  
**Specs:** [MS-XCEP](https://learn.microsoft.com/openspecs/windows_protocols/ms-xcep/), [MS-WSTEP](https://learn.microsoft.com/openspecs/windows_protocols/ms-wstep/)

---

## Overview

UCM natively serves the **Active Directory Certificate Services enrollment protocols**, so Windows clients can enroll certificates against UCM exactly as they would against a real AD CS deployment — **without installing AD CS at all**:

- **MS-XCEP** (Certificate Enrollment Policy) — `GetPolicies` policy discovery: advertises the certificate templates, key requirements, EKUs and enrollment URIs Windows clients use to decide what to enroll and where.
- **MS-WSTEP** (WS-Trust X.509v3 Token Enrollment) — certificate issuance and renewal: parses a `RequestSecurityToken` (RST) SOAP request and returns a `RequestSecurityTokenResponseCollection` with the issued certificate.

This is the protocol pair behind:

- **MMC → Request New Certificate** (interactive enrollment)
- **`certreq` / `certutil`** command-line enrollment
- **GPO machine and user autoenrollment** — fully unattended certificate deployment at boot/logon, driven by Group Policy

> **Direction matters:** this page covers UCM acting **as the enrollment CA for Windows clients**. For the opposite direction — UCM submitting CSRs **to** an existing Microsoft AD CS — see [Microsoft CA Integration](Microsoft-CA-Integration).

---

## Requirements

| Requirement | Needed for | Notes |
|-------------|-----------|-------|
| A UCM CA with a private key | Everything | Selected in the XCEP/WSTEP configuration. Since v2.251 the XCEP settings refuse an Ed25519 or Ed448 CA: Windows does not validate EdDSA signatures |
| `pyspnego` with the `gssapi` backend | Kerberos binding only | Optional dependency: `pip install pyspnego[kerberos]` (needs the system Kerberos libraries, e.g. `libkrb5-dev`, at build time). Username/Password and certificate-renewal bindings work without it |
| A Kerberos keytab + SPN | Kerberos binding only | Generated on the domain controller with `ktpass` (or `ktutil`), e.g. for `HTTP/ucm.example.com@EXAMPLE.COM` |
| AD Connector configured | Unattended GPO autoenrollment | Lets UCM derive the subject of the deliberately empty CSRs GPO submits — see [AD Connector](#ad-connector) |
| At least one template with **Allow autoenrollment** | Unattended GPO autoenrollment | See [Template flags](#template-flags) |

> **Warning: enabling WSTEP caps TLS at 1.2 for the whole HTTPS listener (8443) and restarts UCM.** Browsers, ACME, SCEP, EST and the API on that port lose TLS 1.3 while WSTEP is enabled. On Docker, restart the container when prompted. See [Windows Interop Notes](#windows-interop-notes).

Since **v2.208**, the Kerberos availability check requires the actual `gssapi` backend, not just an importable `spnego` package (which ships transitively with other dependencies) — XCEP no longer advertises, and clients no longer attempt, a Kerberos binding that would fail at request time.

---

## Configuration

### Settings → Windows Autoenrollment

The tab starts with a **Setup Checklist** tracking what is configured versus what is still needed, separately for manual enrollment (MMC, `certreq`) and unattended GPO autoenrollment.

**Policy Discovery (XCEP):**

| Setting | Description | Default |
|---------|-------------|---------|
| Enabled | Serve MS-XCEP `GetPolicies` | Off |
| Certificate Authority | CA whose templates are advertised | — |
| Username / Password | Credential for the UsernamePassword binding | — |

**Certificate Issuance (WSTEP):**

| Setting | Description | Default |
|---------|-------------|---------|
| Enabled | Serve MS-WSTEP issuance/renewal | Off |
| Certificate Authority | CA that signs enrolled certificates | — |
| Username / Password | Credential for the UsernamePassword binding | — |
| Validity (days) | Validity of issued certificates when the request matches no template; since 2.243 a matched template's validity wins | 365 |

**Kerberos / SPNEGO:**

| Setting | Description |
|---------|-------------|
| Enabled | Accept `Authorization: Negotiate` on the Kerberos endpoints |
| Service Principal Name (SPN) | e.g. `HTTP/ucm.example.com@EXAMPLE.COM` |
| Keytab | Uploaded keytab file for the SPN above. The tab re-inspects the stored keytab and shows its principal, whether it parses, and whether it matches the configured SPN |

### Settings → Active Directory (AD Connector)

See [AD Connector](#ad-connector) below.

---

## Endpoints

The URL shape follows Microsoft's own AD CS convention of encoding the authentication binding in the path. All endpoints are public protocol endpoints (no UCM session auth) and return **503** when the corresponding protocol is administratively disabled. `GET`/`HEAD` reachability probes return an empty **200** (they never trigger an HTTP Basic challenge, which would break real Windows clients expecting message-level auth).

### Policy discovery (MS-XCEP, `GetPolicies`)

| Endpoint | Authentication |
|----------|----------------|
| `/ADPolicyProvider_CEP_UsernamePassword/service.svc` | WS-Security UsernameToken (HTTP Basic fallback) |
| `/ADPolicyProvider_CEP_Kerberos/service.svc` | HTTP `Negotiate` (Kerberos/SPNEGO) |

### Certificate issuance & renewal (MS-WSTEP, RST → RSTRC)

| Endpoint | Authentication | Purpose |
|----------|----------------|---------|
| `/ADCertificateService_CES_UsernamePassword/service.svc` | WS-Security UsernameToken (HTTP Basic fallback) | Initial enrollment |
| `/ADCertificateService_CES_Certificate/service.svc` | XML-DSig-signed RST (existing certificate) | Renewal only |
| `/ADCertificateService_CES_Kerberos/service.svc` | HTTP `Negotiate` (Kerberos/SPNEGO) | Initial enrollment and renewal — GPO autoenrollment's usual path |

The XCEP policy response advertises the UsernamePassword and Certificate CES URIs unconditionally, but the **Kerberos CES URI only when Kerberos is actually configured** (enabled + SPN + keytab) **and** the `gssapi` backend is installed — a client is never pointed at a binding guaranteed to fail.

---

### Requests held for approval (3.0)

When a policy that requires approval covers an enrolment or a renewal, the RSTR carries the `Pending` disposition and a `RequestID`. Windows stores the request and asks again with `QueryTokenStatus`; the answer is the certificate once approved, or a fault once rejected or expired.

## Authentication Bindings

Three bindings, mirroring real AD CS CES endpoints:

### 1. WS-Security UsernameToken (+ HTTP Basic fallback)

Credentials arrive as a `wsse:UsernameToken` inside the SOAP message header — **not** as an HTTP `Authorization` header. This matches real Windows client behavior: a client configured for the UsernamePassword binding refuses to answer an HTTP Basic challenge (`WS_E_SERVER_REQUIRES_BASIC_AUTH`). HTTP Basic is still *accepted* as a fallback (convenient for curl/testing), but the endpoints never challenge for it; authentication failures come back as SOAP faults. The username/password is the single shared credential configured in Settings (stored hashed).

### 2. Client-certificate renewal (XML-DSig)

For renewal, the RST itself is **WS-Security signed (XML-DSig)** with the private key of the client's current certificate — there is no HTTP-level authentication. UCM verifies that:

- the signature covers the embedded CSR,
- the signing certificate **matches byte-for-byte a certificate UCM itself issued from the configured CA** — matching on serial/subject alone is deliberately not enough, since both are public and could be forged onto a self-signed lookalike,
- the stored certificate is neither revoked nor expired,
- the CSR's subject (and SAN, if present) match the signing certificate,
- the WS-Security signature uses RSA or ECDSA with SHA-256, SHA-384 or SHA-512; other algorithms are refused since v2.241.

Windows itself sends no XML-DSig: it presents the certificate being renewed as TLS client certificate and signs the CMS request with it. Since v2.248 UCM accepts that form when the same certificate signed the request, is current and was issued by the WSTEP CA. It needs [mTLS](MTLS-Authentication) enabled with that CA, or one of its ancestors, as trusted CA; see [Command-line enrollment and renewal](#command-line-enrollment-and-renewal-v2251) for the client side.

### 3. Kerberos/SPNEGO (`Negotiate`)

Transport-level HTTP authentication per RFC 4559, exactly like IIS Windows Integrated Authentication: `Authorization: Negotiate <SPNEGO token>`, verified against the uploaded keytab via GSSAPI. This is what unattended GPO autoenrollment uses — the machine (or user) authenticates with its own Kerberos ticket, no credential prompt. Multi-leg SPNEGO exchanges (e.g. a request-MIC round) are supported. Requires the optional `pyspnego[kerberos]` dependency.

---

## AD Connector

**Settings → Active Directory** configures a single stored LDAP connection UCM uses to query Active Directory directly. It is deliberately **separate from any LDAP provider under SSO** — that one is for logging into UCM; this one is for certificate-related AD lookups, and works whether or not SSO is configured.

| Setting | Description |
|---------|-------------|
| Domain Controllers / Port | One domain controller per row, each by its own hostname, tried in order with failover (since v2.233); default port 389. Since v2.252 a server is a host name: one written with a port or a scheme (`dc1:389`, `ldap://dc1`) is refused with 400 `servers are host names; set the port in the port field`. The Global Catalog ports 3268 and 3269 are refused at save and on the inline test with 400 `the connector must reach a domain controller, not a global catalog`: use 389 or 636 |
| LDAPS / Verify SSL | LDAP over SSL/TLS, with optional custom CA bundle. Naming each DC by its own hostname is what makes Verify SSL usable on a multi-DC domain: a DC certificate names only its own host |
| Base DN | Search base, e.g. `DC=example,DC=com`. Its `DC=` components, in capitals, name the Kerberos realm (`EXAMPLE.COM`); since v2.252 a base DN without one is refused at save with 400 `base_dn must name the domain with DC components, such as DC=corp,DC=example` |
| Bind DN / Password | Service account for lookups — the bind password is **encrypted at rest**. Both are required while the connector is enabled (since v2.233) |
| Health Check Interval | Seconds between real binds to each DC (default 120). An unreachable DC is skipped at enrollment time; the verdict shows on the settings row and against each DC, expires, and never rules out every DC |
| Test Connection | Verifies connectivity and credentials before saving |

Since 2.243 the saved bind password stays with the saved domain controllers, port, TLS settings and bind DN: changing one of them requires typing the password again, both to save and to test. Before, a test with the password left blank sent the saved password to the server typed in the request.

> **Upgrade note (v2.252):** a connector saved on port 3268 or 3269, or with a port in a server name, must be moved to port 389 or 636 of a domain controller at its next save. An Enroll ACL group whose cn other groups share must be named by its DN.

> **Upgrade note (v2.233):** an enabled connector saved without a bind password stops answering lookups until credentials are entered in the settings dialog, and an API client must send both when it enables one.

### Why it exists: subject derivation for empty CSRs

Windows GPO machine autoenrollment deliberately submits a **subject-less ("naked") CSR** — no CN, no SAN — trusting the CA to build the subject from the directory, the way a real AD CS template configured with "Build from this Active Directory information" does. When a naked CSR arrives on the Kerberos-bound WSTEP endpoint, UCM resolves the authenticated Kerberos principal in AD:

- **Machine principal** (e.g. `WIN11$@EXAMPLE.COM`) → subject becomes `CN=<dNSHostName>` of the computer object, and the DNS SAN that dNSHostName. Always on (no template opt-in needed).
- **User principal** → **opt-in per template** via the **Build subject from Active Directory** flag: the subject becomes the AD user object's own directory-path DN (e.g. `CN=Jane Doe, CN=Users, DC=example, DC=com`), plus the `userPrincipalName` as a UPN `otherName` SAN — matching the shape of a real AD CS-issued User certificate. If the AD `mail` attribute is set, it is added opportunistically as an `E=` RDN and an rfc822Name SAN; a missing email never blocks enrollment.

If the connector is not configured, no template opted in, or the lookup fails, the naked CSR is rejected with the normal "subject required" error — derivation never fails open.

**Templates whose subject the CA builds (v2.252).** On the Kerberos binding the derivation is not limited to naked CSRs: under a machine template, a **Build subject from Active Directory** template, or when the request matches no template, the subject and SAN come from Active Directory whatever the CSR names. Only a matched template that lets the client supply the subject keeps the request's, and it issues only its own EKUs. Refusals name the reason:

- `Template '<name>' is issued to computers, not users`: a user principal on a machine template
- `Template '<name>' is issued to users, not computers`: a computer on an AD-derived user template
- `The certificate subject is built from Active Directory, which could not resolve the requester`
- `The request matches no certificate template whose subject it may supply`: a user request naming its own subject under no template

The Username/Password binding carries no directory identity: its policy (CEP) announces a client-supplied subject for every template, machine templates included, and the request keeps its subject. Kerberos principals from a realm other than the connector's own domain are refused (cross-realm tickets must not be resolved against a same-named account in the wrong domain).

---

## Template Flags

Three opt-in flags on [certificate templates](Certificate-Templates) (Templates → Enrollment) control autoenrollment behavior:

| Flag | Effect |
|------|--------|
| **Allow autoenrollment** (`autoenroll_enabled`) | Advertises the template with `autoEnroll=true` in the XCEP policy — the Enroll vs. Autoenroll permission split real AD CS enforces. Without it, the template is offered for manual enrollment (`enroll=true`) but unattended GPO autoenrollment ignores it |
| **Build subject from Active Directory** (`ad_derived_subject`) | Opts *user* enrollments into AD-derived subjects (see above). Machine subject derivation is always available |
| **Restrict enrollment to AD group** (`allowed_ad_group`) | Per-template Enroll ACL: Kerberos-authenticated requesters must be a member of this AD group; **nested group membership counts** (resolved via the AD `LDAP_MATCHING_RULE_IN_CHAIN` matching rule). Non-members are refused with a fault. Since v2.252 a group name shared by several groups is refused with 500 `The directory could not be reached to check enrollment rights`: name the group by its DN |

Which templates are advertised at all follows the CA's template pinning: templates pinned to the configured CA, or every active template when none are pinned.

> **Note:** since v2.252 the template a request names is issued: the Certificate Template extension (`1.3.6.1.4.1.311.21.7`, by OID) or the enrollment type name (`1.3.6.1.4.1.311.20.2`, by name). An unknown, inactive or conflicting template is refused, and a certificate issued under a template carries that template's EKUs, not those the request asks for. A request naming no template is matched by its requested EKUs, as before. Since v2.251 that match is made among the templates the request key fits (same curve, same ML-DSA set, an RSA key at least as long), not by EKU alone: a P-384 request is no longer issued under a P-256 template sharing its EKUs, and a request whose EKUs name only a template of another key is refused with the reason. A naked GPO CSR (no EKU extension) matches no template: in that case the Enroll ACL fails closed: the requester must satisfy **at least one** restricted template's group, rather than none of them. Since v2.252 the matched template is recorded on the issued or renewed certificate: it counts in the template's usage, the template cannot be deleted while in use, its [approval policies](Approval-Workflows) cover revocation and renewal, and an in-place renewal applies its SAN types, policy OIDs and custom extensions. Certificates issued before are left as they are.

### Certificate profile by template (v2.252)

A WSTEP certificate issued or renewed under a template takes its profile from the template's EKUs: the first matching row wins. The names taken from the CN apply to a request without SAN.

| Template EKUs | Certificate issued |
|---------------|--------------------|
| serverAuth, or no EKU | Server: a CN in DNS syntax, one label included, becomes a DNS name |
| emailProtection or EFS, without serverAuth | S/MIME: no DNS name is taken from the CN |
| clientAuth without serverAuth (VPN Client included), or Smartcard Logon alone or with clientAuth | Client: a one-label CN (`jdoe`) gives no DNS name |
| Any other set | Server |

**Key Usage.** The certificate gets the Key Usage of the CSR. A CSR without one gets the Key Usage the template configures, else the default of its kind: digitalSignature and keyEncipherment for a server, digitalSignature, keyEncipherment and nonRepudiation for S/MIME, digitalSignature and keyEncipherment for Smartcard Logon, digitalSignature alone for clientAuth. The same rule applies at issuance and at renewal.

**Templates no enrollee may hold.** OCSP Signing, Time Stamping and anyExtendedKeyUsage are never issued over WSTEP. A template whose EKUs are all among them, such as the built-in OCSP Signing template, is left out of the XCEP policy, and a request or renewal under it is refused: `Template '<name>' configures only Extended Key Usages this service does not issue`. On a template mixing them with other EKUs, they are dropped.

> **Upgrade note (v2.252):** in 2.251 a request without Extended Key Usage (`openssl req -new` with a CN alone) was issued under the built-in OCSP Signing template, with its OCSP Signing and serverAuth EKUs. The renewal of such a certificate is now refused: enroll these clients again under another template.

### ECDSA templates (v2.251)

A template with an ECDSA P-256, P-384 or P-521 key is announced as a schema 3 policy with the Microsoft Software Key Storage Provider, its curve as key algorithm (`ECDSA_P256`, `ECDSA_P384`, `ECDSA_P521`), keySpec AT_SIGNATURE (`2`) and a request hash: the stronger of the template digest and the curve's (SHA-384 for P-384, SHA-512 for P-521). Before v2.251 the curve was not announced, so Windows generated an RSA key and the enrollment failed. RSA templates stay schema 2 outside FIPS mode, MS-XCEP requiring the request hash of a schema 2 policy to be nil; Brainpool templates are not announced.

---

## Pinned Subject Fields (v2.208)

A template can **pin** the `C`, `ST`, `L`, `O` and `OU` subject fields to fixed values (Templates → edit → Pinned subject fields). On every WSTEP issuance, pinned values **override whatever the client's CSR (or the AD derivation) supplied** for those fields — while **CN and SAN always stay dynamic**. CN can never be pinned.

This gives a "hybrid subject template": organizational identity controlled centrally, host/user identity still per-request. If the request could not be matched to a specific template and several CA-resolvable templates pin the *same* field to *different* values, that field is skipped (with a warning in the logs) rather than silently picking a winner.

---

## Strong Certificate Mapping (v2.208, KB5014754)

On **Kerberos-bound issuance**, when the AD Connector is enabled, UCM embeds the authenticated requester's AD SID in the issued certificate as the **SID security extension** (`szOID_NTDS_CA_SECURITY_EXT`, OID `1.3.6.1.4.1.311.25.2`) — the same extension real AD CS adds automatically, and what domain controllers use for **strong certificate mapping** under [KB5014754](https://support.microsoft.com/topic/kb5014754-certificate-based-authentication-changes-on-windows-domain-controllers-ad2c23b0-15d8-4340-a468-4d4f3b188f16) (certificate-based authentication enforcement).

Unlike the other AD Connector features this is **unconditional** (no per-template opt-in) and applies to naked and fully-populated Kerberos-bound CSRs alike. Fail-closed: if the connector is enabled but the SID lookup fails for a request, issuance is **refused** rather than issuing a weaker-mapped certificate. If the connector is not configured at all, the extension simply is not added. UsernamePassword-bound requests never get it — there is no per-request AD principal to resolve.

**Fail-closed resolution (v2.252).** With the connector enabled, a Kerberos request is refused whenever the connector cannot resolve its principal, instead of being issued without the SID extension:

| Case | Answer |
|------|--------|
| Principal of another realm than the connector's domain, a child domain (`CHILD.CORP.EXAMPLE`) included | 400 `The requester's realm is not served by the directory connector` |
| Malformed principal, naming no account | 400 `The requester's principal names no directory account` |
| Account absent from the directory | 400 `The requester was not found in the directory` |
| objectSid missing or malformed | 400 `The requester has no usable directory identity` |
| Connector without a server, or without a base DN naming a realm (no `DC=` component) | 500 `Could not resolve requester identity for strong certificate mapping` |
| No domain controller answers, or a search returns an LDAP error | 500, same message |
| sAMAccountName found more than once (computer, user or SID lookup) | 500, same message |

A 400 is an `s:Sender` fault, a 500 an `s:Receiver` one. The principal's realm is compared exactly (RFC 4120 §6.1) with the realm taken from the base DN's `DC=` components. The LDAP result code of each search is read: a busy or unavailable DC, a time limit, a base DN the DC does not hold or missing read rights counts as a directory failure, not as an account not found. A base DN written with spaces (`DC=corp, DC=example`) names its realm as Active Directory reads it.

> **Upgrade note (v2.252):** users and computers of a trusted realm other than the connector's domain are now refused on the Kerberos binding. They can use the Username/Password binding, or a UCM whose connector points at their own domain.

---

## Windows Interop Notes

Details verified against real Windows clients:

- **TLS 1.2 cap while WSTEP is enabled** — some schannel-based TLS 1.2-only clients abort the handshake against a TLS 1.3-capable server. UCM caps its TLS at 1.2 **only while WSTEP is enabled**; installs that never use Windows autoenrollment keep TLS 1.3. Toggling WSTEP automatically restarts the service so the cap tracks the setting (on Docker, restart the container when prompted).
- **Microsoft Certificate Template extension**: issued certificates carry the Certificate Template extension with a stable per-(CA, template) policy OID; without it, `CX509Enrollment::Enroll` fails with `CERTSRV_E_PROPERTY_EMPTY`. Since v2.252 the XCEP policy announces this extension (`1.3.6.1.4.1.311.21.7`, revision 100.0) in each template. CertEnroll copies it into the request, so the request names its template, and the issued certificate carries the same OID and revision.
- **XCEP and WSTEP on two CAs** (v2.252): the certificate carries the template OID XCEP announced, not one derived from the WSTEP CA, so autoenrollment recognizes it. Its renewal is recognized under its template for an OID derived from any CA of this instance, also after the XCEP CA setting changes. An OID derived by another UCM instance names no template.
- **SOAP faults** (v2.252), on XCEP and WSTEP: an error caused by the request is `s:Sender` with HTTP 400. It covers an unknown template, EKUs the template does not issue, failed authentication, a malformed message and a Kerberos requester missing from Active Directory. A failure on the server side is `s:Receiver` with HTTP 500: a signing error, an unreachable directory, an AD Connector enabled without a server or base DN, a CA with no template to issue under.
- **CMC / full PKCS#7 requests** — Windows "Full PKCS#7" requests are unwrapped (CMC envelope → inner PKCS#10). Since v2.252 every request gets a CMC Full PKI Response, with CMCStatusInfoV2 under `id-cmc-statusInfoV2`, referencing the request's CMC body part, or body part 1 for a plain PKCS#10. The request format is read from its content, whatever the `ValueType` says (a PKCS#10 under `#PKCS7`, as in the MS-WSTEP example, is accepted).
- **Request type and freshness** (v2.252): a request whose `wst:RequestType` is absent or other than Issue, or whose `wsu:Timestamp` expired (5 minutes of skew), gets a SOAP fault (`wsse:MessageExpired` for the latter) carrying `RelatesTo`.
- **ECDSA request envelope**: CertEnroll signs the CMC envelope of an ECDSA request naming the key type (`id-ecPublicKey`) as signature algorithm. Since v2.251 UCM accepts it and verifies the signature with the digest the envelope declares.
- **Proof of possession** — always enforced. For plain PKCS#10 requests, via the CSR's self-signature; for PKCS#7/CMC-wrapped requests (whose inner self-signature is not reliable from real clients), via the outer CMS SignedData signature, which must verify against — and identify itself by the subject key identifier of — the CSR's own public key.
- **SHA-1 CSRs are rejected** — `certreq` defaults to SHA-1 unless the INF sets `HashAlgorithm=sha256`; UCM refuses MD5/SHA-1-signed CSRs with an explicit message.

---

## GPO Client Setup

On the Windows side (Group Policy Management, `Computer Configuration` and/or `User Configuration` → `Policies → Windows Settings → Security Settings → Public Key Policies`):

1. **Certificate Services Client – Certificate Enrollment Policy**
   - Set *Configuration Model* to **Enabled**.
   - Add a policy server: URL `https://ucm.example.com:8443/ADPolicyProvider_CEP_Kerberos/service.svc`, authentication type **Windows integrated** (Kerberos) — required for silent autoenrollment. The **Username/password** URL (`.../ADPolicyProvider_CEP_UsernamePassword/service.svc`) is for interactive "Request New Certificate" enrollment only.
   - **Validate** the server, then save. (The UCM server's TLS certificate must be trusted by the client.)
2. **Certificate Services Client – Auto-Enrollment**
   - Set to **Enabled**, and check *Renew expired certificates…* and *Update certificates that use certificate templates*.
3. Ensure at least one UCM template has **Allow autoenrollment** set, and (for user certificates with AD-derived subjects) **Build subject from Active Directory**.

At the next policy refresh (or `gpupdate /force` + `certutil -pulse`), eligible machines and users enroll silently against UCM. Interactive enrollment is available immediately in `certlm.msc` / `certmgr.msc` → *Request New Certificate*.

### Command-line enrollment and renewal (v2.251)

Checked on Windows Server 2025:

- **Initial enrollment over the Username/Password binding:** use PowerShell, which sends the credential in the UsernameToken:
  ```powershell
  Get-Certificate -Template <template name> -Url https://ucm.example.com:8443/ADPolicyProvider_CEP_UsernamePassword/service.svc -Credential (Get-Credential) -CertStoreLocation Cert:\LocalMachine\My
  ```
  `certreq -enroll -q` without credentials fails there with `NTE_SILENT_CONTEXT`: quiet mode cannot prompt for the UsernameToken.
- **Renewal with the TLS client certificate:** the issuing intermediate CA must be in the computer's **Intermediate Certification Authorities** store, and the personal store should hold a single candidate client certificate for UCM. Otherwise Schannel may present another certificate, and UCM answers 400 `Renewal request is not signed by the certificate being renewed`.

---

## Monitoring

### Audit Logs

| Action | Operation |
|--------|-----------|
| `certificate.issued` | WSTEP enrollment (UsernamePassword or Kerberos binding) |
| `certificate.renewed` | WSTEP certificate-bound renewal |

XCEP `GetPolicies` policy discovery is not audited (read-only).

### Logs

```bash
sudo journalctl -u ucm | grep -i -E "wstep|xcep|kerberos"
tail -f /var/log/ucm/ucm.log | grep -i wstep
```

---

## Troubleshooting

### Kerberos endpoints return 503 "Kerberos binding not configured"

**Causes:**
- The `gssapi` backend is not installed — `pip install pyspnego[kerberos]` (needs `libkrb5-dev` or equivalent to build). Since v2.208 the Kerberos binding is also no longer *advertised* in the XCEP policy in this case, so clients stop attempting it.
- Kerberos is not enabled, no SPN is set, or no keytab has been uploaded.

**Fix:** check Settings → Windows Autoenrollment → Kerberos/SPNEGO — the tab shows whether the library is available, and whether the uploaded keytab parses and matches the configured SPN.

### Autoenrollment silently enrolls nothing

- The template must have **Allow autoenrollment** set — `enroll=true` alone is ignored by the unattended autoenrollment engine.
- The GPO policy server must use **Kerberos** authentication; the Username/Password URL cannot be used unattended.
- If an **Allowed AD group** is set, the machine/user must be a (possibly nested) member.

### Naked CSR rejected: "CSR subject must include a non-empty CN or a SubjectAltName"

GPO submitted a subject-less CSR but UCM could not derive a subject from AD. Check that the **AD Connector** (Settings → Active Directory) is enabled and its connection test passes, and — for user enrollment — that a template has **Build subject from Active Directory** set. Cross-realm Kerberos principals are refused by design.

### "Could not resolve requester identity for strong certificate mapping"

The AD Connector is enabled but could not query the directory for the requester's SID: no domain controller answered, a search returned an LDAP error, or the connector has no server or no base DN naming a realm. The fault is `s:Receiver` with HTTP 500 (v2.252). Issuance fails closed: fix connectivity or the connector settings, or disable the connector if AD lookups are not wanted.

Since v2.252 an account the directory does not hold gets 400 `The requester was not found in the directory`, and an account whose objectSid is missing or malformed gets 400 `The requester has no usable directory identity`. The other refusals are listed under [Strong Certificate Mapping](#strong-certificate-mapping-v2208-kb5014754).

### Enrollment fails with `CERTSRV_E_PROPERTY_EMPTY`

The issued certificate reached the client but carried no Certificate Template extension: in practice this means the request did not match any advertised template. Check the CA's template pinning and the template's EKU configuration, and since v2.251 that its key type fits the request key.

### Renewal refused: "Renewal request is not signed by the certificate being renewed"

Schannel presented a TLS client certificate other than the one being renewed. Put the issuing intermediate CA in the computer's Intermediate Certification Authorities store and leave a single candidate client certificate in the personal store (see [Command-line enrollment and renewal](#command-line-enrollment-and-renewal-v2251)).

### Policy server refused with `WS_E_INVALID_FORMAT`

Before v2.249, a CA with no template to announce sent empty policy and OID collections, which Windows refuses. Since v2.249 both are nil, and the client sees a policy server with no templates: pin or activate a template for the CA.

### CSR rejected: "signed with an unsupported hash algorithm (sha1)"

`certreq` INF files default to SHA-1. Add `HashAlgorithm=sha256` to the `[NewRequest]` section.

---

## Security Considerations

- **Renewal identity is byte-exact** — the certificate signing a renewal RST must match a UCM-issued certificate byte-for-byte; serial/subject lookalikes are refused.
- **Enroll ACL fails closed** — unresolvable principals, cross-realm tickets and failed group lookups deny enrollment rather than skipping the check.
- **AD Connector bind password is encrypted at rest**; saving fails closed if encryption is unavailable.
- The UsernamePassword binding authenticates a single shared credential — prefer the Kerberos binding for per-machine/per-user identity, group ACLs and strong certificate mapping.
- Request bodies are size-capped (64 KB XCEP / 128 KB WSTEP) and disabled protocols answer 503 on every endpoint.

---

## Related Documentation

- [Certificate Templates](Certificate-Templates) — Template configuration, including the autoenrollment flags
- [Microsoft CA Integration](Microsoft-CA-Integration) — The opposite direction: UCM as a client of an existing AD CS
- [SCEP Server](SCEP-Server) — Enrollment for network/mobile devices
- [EST Protocol](EST-Protocol) — RFC 7030 enrollment
- [CA Management](CA-Management) — Configure signing CAs
- [Security](Security) — Security features overview

---

## Standards Compliance

- ✅ **MS-XCEP** — X.509 Certificate Enrollment Policy Protocol (`GetPolicies`)
- ✅ **MS-WSTEP** — WS-Trust X.509v3 Token Enrollment Extensions (RST/RSTRC)
- ✅ **WS-Security / WS-Trust 1.3** — UsernameToken and XML-DSig message security
- ✅ **RFC 4559** — SPNEGO-based Kerberos HTTP authentication
- ✅ **RFC 5272** — CMC (full PKCS#7 request/response)
- ✅ **RFC 2986** — PKCS#10 Certificate Request Syntax

---

**Need Help?** See [Troubleshooting](Troubleshooting) or [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
