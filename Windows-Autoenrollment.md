# Windows Autoenrollment (MS-XCEP / MS-WSTEP)

**Version:** 3.11 (introduced in 2.207)  
**Status:** ✅ Production Ready  
**Specs:** [MS-XCEP](https://learn.microsoft.com/openspecs/windows_protocols/ms-xcep/), [MS-WSTEP](https://learn.microsoft.com/openspecs/windows_protocols/ms-wstep/)

---

## Overview

UCM natively serves the **Active Directory Certificate Services enrollment protocols**, so Windows clients can enroll certificates against UCM exactly as they would against a real AD CS deployment, **without installing AD CS at all**:

- **MS-XCEP** (Certificate Enrollment Policy): `GetPolicies` policy discovery. It advertises the certificate templates, key requirements, EKUs and enrollment URIs Windows clients use to decide what to enroll and where.
- **MS-WSTEP** (WS-Trust X.509v3 Token Enrollment): certificate issuance and renewal. It parses a `RequestSecurityToken` (RST) SOAP request and returns a `RequestSecurityTokenResponseCollection` with the issued certificate.

This is the protocol pair behind:

- **MMC → Request New Certificate** (interactive enrollment)
- **`certreq` / `certutil`** command-line enrollment
- **GPO machine and user autoenrollment**: fully unattended certificate deployment at boot/logon, driven by Group Policy

In UCM 3.0 Phare the configuration is organized in **enrollment profiles**, one per Active Directory realm, and UCM can hold **several AD connectors**, one per forest or domain. A single UCM can therefore serve several forests that do not trust each other.

> **Direction matters:** this page covers UCM acting **as the enrollment CA for Windows clients**. For the opposite direction (UCM submitting CSRs **to** an existing Microsoft AD CS), see [Microsoft CA Integration](Microsoft-CA-Integration).

---

## Requirements

| Requirement | Needed for | Notes |
|-------------|-----------|-------|
| A UCM CA with a private key | Everything | Chosen as the issuing CA of a profile. An Ed25519 or Ed448 CA is refused: Windows does not validate EdDSA signatures |
| `pyspnego` with the `gssapi` backend | Kerberos binding only | Shipped in the Docker images. On a DEB/RPM or source install: `pip install pyspnego[kerberos]` in the UCM venv (needs the system Kerberos libraries, e.g. `libkrb5-dev`, at build time). Username/Password and certificate-renewal bindings work without it |
| A Kerberos keytab per realm + one shared SPN | Kerberos binding only | Generated on a domain controller of each forest with `ktpass` (or `ktutil`), e.g. for `HTTP/ucm.example.com@CORP.EXAMPLE`, and uploaded on the profile of that realm |
| An AD connector for the realm | Unattended GPO autoenrollment | Lets UCM derive the subject of the deliberately empty CSRs GPO submits, and the SID of strong certificate mapping. See [Active Directory connectors](#active-directory-connectors) |
| At least one template with **Allow autoenrollment** | Unattended GPO autoenrollment | See [Template flags](#template-flags) |

> **Warning: enabling WSTEP caps TLS at 1.2 for the whole HTTPS listener (8443).** Browsers, ACME, SCEP, EST and the API on that port lose TLS 1.3 while WSTEP is enabled. Switching WSTEP reloads the TLS listener without stopping the service or the container (a rolling restart of the nodes in [High Availability](High-Availability)). See [Windows Interop Notes](#windows-interop-notes).

The Kerberos availability check requires the actual `gssapi` backend, not just an importable `spnego` package: XCEP never advertises, and clients never attempt, a Kerberos binding that would fail at request time. Since 3.11 the library also reads as missing with the `gssapi` module but without `krb5` (both come with `pyspnego[kerberos]`), or with a `gssapi` build lacking a function pyspnego uses; before, it read as present while every Kerberos request was refused with 401. The shared settings and the **Add a forest** assistant say so.

**FIPS mode.** The Kerberos binding is served in [FIPS mode](FIPS-Mode) only when the Kerberos library (`libk5crypto`) uses the system OpenSSL in FIPS mode and can derive the AES-SHA1 keys of Active Directory, as on RHEL with the `FIPS:AD-SUPPORT` crypto subpolicy (the readiness check may still warn about how KRB5KDF is served). Elsewhere, the `-fips` Docker image included, both Kerberos endpoints answer 503, the policy stops offering the binding and the FIPS readiness check lists the profiles concerned under `kerberos.acceptor_outside_fips`: renew those clients over the Certificate policy URL and enroll them the first time over the Username/Password binding.

---

## Configuration

### Settings → Windows Autoenrollment

The tab has two parts: the **Shared settings**, which apply to every profile, and the list of **Enrollment profiles**.

**Shared settings:**

| Setting | Description | Default |
|---------|-------------|---------|
| Policy Discovery (XCEP) | Serve MS-XCEP `GetPolicies` | Off |
| Certificate Issuance (WSTEP) | Serve MS-WSTEP issuance and renewal (needs `write:wstep`) | Off |
| Kerberos / SPNEGO | Accept `Authorization: Negotiate` on the Kerberos endpoints (needs `write:kerberos`) | Off |
| Service Principal Name (SPN) | One SPN for all profiles, e.g. `HTTP/ucm.example.com`, with or without `@REALM`. Each forest maps that name to its own service account and issues its own key | Empty |
| Keytab | Read only: the number of key entries served and their realms. UCM composes this file from the keytabs of every profile | |

When XCEP is on, the tab also shows the **Enrollment Policy URLs** (Username/Password for manual enrollment, Kerberos for unattended GPO autoenrollment, Certificate for renewal without Kerberos), with a copy button. They are the same for every profile: UCM routes a client to its profile by realm, not by URL.

**Enrollment profiles.** The list is paginated and filtered by the server (search by name or realm, CA, state: Complete, Keytab missing, Connector failing, Disabled). **Add profile** opens the editor:

| Field | Description |
|-------|-------------|
| Profile name | Unique name, up to 100 characters |
| Kerberos realm | In capital letters exactly as the KDC writes it (`CORP.EXAMPLE`): a KDC compares realms character by character. Two profiles cannot hold the same realm |
| Enabled | A disabled profile refuses the machines of its realm. Its keytab stays served, so the refusal is made and audited by realm |
| Default profile | Offered only while no profile is the default. The default profile serves the Username/Password binding and holds its accounts; it cannot be deleted while other profiles remain (disable it instead) |
| AD connector | The connector that resolves the requesters of this realm. A connector whose domain differs from the realm is flagged |
| Issuing CA | CA that signs the certificates of this profile |
| Policy CA | CA whose identity the policy announces; **Same as the issuing CA** by default |
| Former CAs that still renew | Shown on a saved profile. See [Renewal](#renewal) |
| Validity | Validity of issued certificates when the request matches no template; a matched template's validity wins. Entered in seconds, minutes, hours, days or years (API `validity_days` or `validity_seconds`), one hour at least. Default 365 days |
| Required AD group | Replaces the group the template requires, for every issuance of this profile. Empty keeps the template's |
| Templates offered | None selected: the templates of the CA are offered |
| Pinned subject fields | JSON object of subject fields forced on every certificate of this profile, e.g. `{"O": "Example Corp"}` |
| Policy Discovery (XCEP) / Certificate Issuance (WSTEP): Username, Password | Default profile only: the shared credentials of the Username/Password binding (stored hashed). The API refuses them on any other profile (400) |
| Keytab | The keytab of this realm, uploaded with the profile (max 256 KB). Before saving, the editor lists the entries of the selected file by realm; a file with an entry outside the profile's realm is refused (400), as is a keytab merged for several realms |
| Setup Checklist | What this profile still lacks: realm set, issuing CA chosen, keytab uploaded, AD connector reachable (when one is chosen), realm matching the domain of the connector, at least one template that allows autoenrollment, profile enabled |

A profile with valid issued certificates cannot be deleted (a held certificate counts as valid): disable it, or revoke them first. The default profile cannot be deleted while other profiles remain. Since 3.11 ([#511](https://github.com/NeySlim/ultimate-ca-manager/issues/511)) the default profile is deleted when it is the last one and no valid certificate depends on it; before, it could never be deleted, so the profile and its connector stayed for good. Once no profile remains, Windows enrollment can be [withdrawn](#withdrawing-windows-enrollment-311). The certificate list and detail name the profile that issued each certificate.

API: `/api/v2/windows-profiles` (list, create, change, delete), `/api/v2/windows-profiles/{id}/keytab` and `/api/v2/windows-profiles/settings`; see [API Reference](API-Reference).

### Settings → Active Directory

The AD connectors; see [Active Directory connectors](#active-directory-connectors) below.

### Add a forest (3.11)

**Add a forest**, under the profile list of **Settings → Windows Autoenrollment** (and in its empty state), sets up one Active Directory forest in one dialog, **Add an Active Directory forest**. It needs `write:xcep`, `write:kerberos` and `read:kerberos`, and is unavailable while the shared settings hold unsaved changes. Each **Next** saves its step: what a step saved stays saved if you close the dialog, and reopening it resumes where it stood. It does what the manual steps [below](#setting-up-a-forest-step-by-step) do:

1. **Settings** (shared by every forest): **Policy Discovery (XCEP)**, **Certificate Issuance (WSTEP)** (which caps TLS at 1.2 on the HTTPS port) and **Kerberos / SPNEGO**, and the **Service host name**, the DNS name the stations reach UCM by, saved as the SPN `HTTP/<host>` for every forest. It cannot be an IP address, and once forests use it, it is changed in the shared settings only. **Next** is disabled while the Kerberos library is missing; the step shows how to install it, with **Check again**.
2. **AD connector**: use an existing connector or add one (domain controllers, LDAPS, base DN, bind account). **Next** tests it; a failed test offers **Fix** or **Continue anyway**. The realm of the connector, read from the DC components of its base DN, becomes the realm of the profile.
3. **Profile**: the profile of the realm (a profile already serving it is completed): **Profile name**, **Issuing CA**, **Required AD group**, **Templates offered** and, while there is none, **Default profile**. It warns when no active template has autoenrollment on. Validity, policy CA, pinned fields and shared accounts stay in the profile editor.
4. **Keytab**: commands composed from the service name, the realm and the **Service account (sAMAccountName)** (`svc-ucm` by default), to copy. With **New account (ktpass, on the controller)**, PowerShell on a domain controller as a domain administrator: `New-ADUser` for the account, `setspn -S HTTP/<host> <account>`, `ktpass /out ucm-<REALM>.keytab /princ HTTP/<host>@<REALM> /mapuser <account>@<REALM> +rndPass /crypto AES256-SHA1 /ptype KRB5_NT_PRINCIPAL`, then a check of the SPN and of the account's key version. With **Existing account (ktutil, on Linux)**: `setspn` on the controller, the salt read with `kinit` on a Linux host with MIT Kerberos, then `ktutil` commands built from the key version and the salt you type. Then upload the keytab: the dialog lists its entries first, and refuses an entry for another principal. Delete the keytab file where it was produced: it is worth the password of the account.
5. **Stations**: a checklist (XCEP, WSTEP and Kerberos on, library present, SPN set, key of the realm served, connector reachable, an autoenrollment template offered, profile enabled, Kerberos served for the profile); the Kerberos policy address the stations use (`https://<host>/ADPolicyProvider_CEP_Kerberos/service.svc`, to change when they go through a proxy); the GPO to set (**Certificate Services Client - Certificate Enrollment Policy** with that address and Windows integrated authentication, **Certificate Services Client - Auto-Enrollment**, and the roots of the issuing CA and of UCM's HTTPS certificate in **Trusted Root Certification Authorities**); and the commands that check a station (`klist get`, `gpupdate /force`, `certutil -pulse`, `Get-Certificate`). Nothing is saved at this step.

### Setting up a forest, step by step

1. **Install the Kerberos library** once per UCM (not needed in Docker), then enable Kerberos and set the SPN in the shared settings. Windows clients must reach UCM by the host name of that SPN, over HTTPS, and trust the CA of the UCM HTTPS certificate.
2. **Create the AD connector** (**Settings → Active Directory → Add connector**): domain controllers, bind account and a base DN naming the domain with DC components (`DC=corp,DC=example`). **Test Connection** also reads the domain SID.
3. **Register the SPN and export a keytab** in the forest: `setspn -S HTTP/ucm.example.com CORP\svc-ucm`, then `ktpass` for `HTTP/ucm.example.com@CORP.EXAMPLE`. The keytab of each forest holds only that forest's key.
4. **Add the profile** (**Settings → Windows Autoenrollment → Add profile**): name, realm in capitals, the connector, the issuing CA, the templates to offer and, optionally, the required AD group.
5. **Upload the keytab** in the profile and check that the Setup Checklist is complete.
6. **Repeat** steps 2 to 5 for each forest. No trust between the forests is needed, and a profile serves only its own realm. In a forest, only the domain whose account holds the SPN is served.
7. **Check** from a domain-joined client: `Get-Certificate -Url <Kerberos policy URL> -Template <template>`, or wait for the GPO (see [GPO Client Setup](#gpo-client-setup)).

Computer certificates need a machine template (web server, VPN server, VPN client) with **Allow autoenrollment** in the profile: a template whose subject is built from the user's directory entry is refused to computers.

### Withdrawing Windows enrollment (3.11)

Once no profile remains ([#511](https://github.com/NeySlim/ultimate-ca-manager/issues/511)), **Withdraw Windows enrollment**, under the profile list, turns off XCEP, WSTEP and Kerberos and clears the service principal name; turning WSTEP off lifts the TLS 1.2 cap, and the listener reloads. It is offered while one of these is still on or set, or a template still carries a Windows enrollment flag, and needs `write:xcep`, `write:wstep` and `write:kerberos`. The dialog lists the templates that still carry **Allow autoenrollment** or **Build subject from Active Directory**, all ticked: the ticked ones lose both flags (clearing them needs `write:templates`), and a template whose common name pattern needs **Build subject from Active Directory** is marked **Loses its common name pattern** and loses it too. Untick a template to keep its flags; the section then says how many templates keep one.

API: `GET /api/v2/windows-profiles/withdrawal` (`read:xcep`) and `POST /api/v2/windows-profiles/withdrawal` with `template_ids`, refused with `409` while a profile remains.

---

## Endpoints

The URL shape follows Microsoft's own AD CS convention of encoding the authentication binding in the path. All endpoints are public protocol endpoints (no UCM session auth) and return **503** when the corresponding protocol is administratively disabled. When the issuing CA of the profile is revoked (itself or up its chain), the policy bindings (CEP) and the CES Certificate binding also answer **503**, a refusal that is audited. `GET`/`HEAD` reachability probes return an empty **200** (they never trigger an HTTP Basic challenge, which would break real Windows clients expecting message-level auth).

### Policy discovery (MS-XCEP, `GetPolicies`)

| Endpoint | Authentication |
|----------|----------------|
| `/ADPolicyProvider_CEP_UsernamePassword/service.svc` | WS-Security UsernameToken (HTTP Basic fallback) |
| `/ADPolicyProvider_CEP_Kerberos/service.svc` | HTTP `Negotiate` (Kerberos/SPNEGO) |
| `/ADPolicyProvider_CEP_Certificate/service.svc` | TLS client certificate issued through Windows enrollment (needs mTLS or a proxy forwarding the verified certificate). Serves the policy of the profile the certificate records, so a computer renews without Kerberos, FIPS mode included |

### Certificate issuance & renewal (MS-WSTEP, RST → RSTRC)

| Endpoint | Authentication | Purpose |
|----------|----------------|---------|
| `/ADCertificateService_CES_UsernamePassword/service.svc` | WS-Security UsernameToken (HTTP Basic fallback) | Initial enrollment |
| `/ADCertificateService_CES_Certificate/service.svc` | Existing certificate (XML-DSig-signed RST, or TLS client certificate) | Renewal only |
| `/ADCertificateService_CES_Kerberos/service.svc` | HTTP `Negotiate` (Kerberos/SPNEGO) | Initial enrollment and renewal: GPO autoenrollment's usual path |

**Which profile serves a request:**

- **Kerberos binding:** the enabled profile whose realm is the realm of the authenticated principal (exact, case-sensitive match, as RFC 4120 compares realms), with that profile's CAs, templates, connector and group. There is no fallback: the default profile never serves another realm, and a realm without a profile is refused with a SOAP fault and an audit entry.
- **Username/Password binding:** the default profile.
- **Certificate binding:** the profile recorded on the presented certificate.

The XCEP policy advertises the UsernamePassword and Certificate CES URIs unconditionally, but the **Kerberos CES URI only when Kerberos is actually usable** (enabled, a realm and a key for it, the `gssapi` backend installed, and in FIPS mode a Kerberos library on the system OpenSSL): a client is never pointed at a binding guaranteed to fail. The CA the policy names is the policy CA of the profile serving the client.

The MS-XCEP policy identifier and template OIDs belong to the profile, not to its CA: they are set when the profile is created and never change, so changing its policy or issuing CA does not break the policy that registered clients cached. Two profiles never share an identifier, even on the same CA. Windows keeps the policy it read for up to 8 hours.

### Requests held for approval

When an [approval policy](Approval-Workflows) that requires approval covers an enrollment or a renewal, the RSTR carries the `Pending` disposition and a `RequestID`. Windows stores the request and asks again with `QueryTokenStatus`; the answer is the certificate once approved, or a fault once rejected or expired. A held renewal is refused at the approval if the certificate being renewed was revoked, renewed or expired meanwhile.

---

## Authentication Bindings

Three bindings, mirroring real AD CS CES endpoints:

### 1. WS-Security UsernameToken (+ HTTP Basic fallback)

Credentials arrive as a `wsse:UsernameToken` inside the SOAP message header, **not** as an HTTP `Authorization` header. This matches real Windows client behavior: a client configured for the UsernamePassword binding refuses to answer an HTTP Basic challenge (`WS_E_SERVER_REQUIRES_BASIC_AUTH`). HTTP Basic is still *accepted* as a fallback (convenient for curl/testing), but the endpoints never challenge for it; authentication failures come back as SOAP faults. The username/password is the shared credential of the default profile (stored hashed).

### 2. Client-certificate renewal (XML-DSig or TLS)

For renewal, the RST itself can be **WS-Security signed (XML-DSig)** with the private key of the client's current certificate; there is no HTTP-level authentication. UCM verifies that:

- the signature covers the embedded CSR,
- the signing certificate **matches byte-for-byte a certificate UCM itself issued through Windows enrollment**: matching on serial/subject alone is deliberately not enough, since both are public and could be forged onto a self-signed lookalike,
- the stored certificate is neither revoked, expired nor superseded by a newer renewal,
- the CSR's subject (and SAN, if present) match the signing certificate,
- the WS-Security signature uses RSA or ECDSA with SHA-256, SHA-384 or SHA-512; other algorithms are refused.

Windows itself sends no XML-DSig: it presents the certificate being renewed as TLS client certificate and signs the CMS request with it. UCM accepts that form when the same certificate signed the request, is current and was issued by the profile's issuing CA or a former CA it lists. It needs [mTLS](MTLS-Authentication) enabled, and works only for a certificate issued under the mTLS trusted CA (the CA or a CA under it) or by a listed former CA; see [Renewal](#renewal).

A certificate signed in the interface and renewed with `certreq -Renew` is refused (`The certificate was not issued through Windows enrollment`): reissue it through Windows enrollment.

### 3. Kerberos/SPNEGO (`Negotiate`)

Transport-level HTTP authentication per RFC 4559, exactly like IIS Windows Integrated Authentication: `Authorization: Negotiate <SPNEGO token>`, verified against the keytab UCM composes from the profiles. This is what unattended GPO autoenrollment uses: the machine (or user) authenticates with its own Kerberos ticket, no credential prompt. Multi-leg SPNEGO exchanges (e.g. a request-MIC round) are supported. Behind a trusted reverse proxy, pending handshakes are keyed by the client address, not the proxy's.

---

## Active Directory connectors

**Settings → Active Directory** lists the LDAP connections UCM uses to query Active Directory directly, **one per forest or domain**, each with its realm, the domain SID read at the last test and its health. They are deliberately **separate from any LDAP provider under SSO**: that one is for logging into UCM; these are for certificate-related AD lookups, and work whether or not SSO is configured. Each lookup, renewal check and health probe uses the connector of the domain concerned, and a SID the directory returns outside its connector's domain is refused at issuance.

| Setting | Description |
|---------|-------------|
| Name | e.g. `corp-forest` |
| Domain Controllers / Port | One domain controller per row, each by its own hostname, tried in order with failover; default port 389. A server is a host name: one written with a port or a scheme (`dc1:389`, `ldap://dc1`) is refused with 400 `servers are host names; set the port in the port field`. The Global Catalog ports 3268 and 3269 are refused with 400 `the connector must reach a domain controller, not a global catalog`: use 389 or 636 |
| Use LDAPS / Verify SSL Certificate | LDAP over SSL/TLS, with an optional Custom CA Bundle (PEM) used while verification is on. Naming each DC by its own hostname is what makes verification usable on a multi-DC domain: a DC certificate names only its own host |
| Base DN | Search base, e.g. `DC=example,DC=com`. Its `DC=` components, in capitals, name the realm (`EXAMPLE.COM`); a base DN without one is refused with 400 `base_dn must name the domain with DC components, such as DC=corp,DC=example` |
| Bind DN / Bind Password | Service account for lookups. The bind password is **encrypted at rest**. Both are required while the connector is enabled |
| Health Check Interval (seconds) | Seconds between real binds to each DC (default 120). An unreachable DC is skipped at enrollment time; the verdict shows on the row (Reachable, Degraded, All DCs down) and against each DC, and never rules out every DC |
| Test Connection | Verifies connectivity and credentials and reads the domain SID |

The saved bind password stays with the saved domain controllers, port, TLS settings and bind DN: changing one of them requires typing the password again, both to save and to test.

A connector that profiles use cannot be deleted; since 3.11 the refusal, **Connector** *name* **is in use**, links each profile that uses it, to point it at another connector. Changing the domain of a connector's base DN moves the realm of its keytab-less profiles that held the old domain, and refuses the save (409, naming the profile) for a profile that cannot follow, such as one with a keytab. A disabled connector looks nothing up.

API: `/api/v2/ad-connectors`, `/api/v2/ad-connectors/{id}`, `/api/v2/ad-connectors/test`, `/api/v2/ad-connectors/{id}/test` (`read:ad_connector`, `write:ad_connector`).

### Why it exists: subject derivation for empty CSRs

Windows GPO machine autoenrollment deliberately submits a **subject-less ("naked") CSR** (no CN, no SAN), trusting the CA to build the subject from the directory, the way a real AD CS template configured with "Build from this Active Directory information" does. When a naked CSR arrives on the Kerberos-bound WSTEP endpoint, UCM resolves the authenticated Kerberos principal through the connector of the profile:

- **Machine principal** (e.g. `WIN11$@EXAMPLE.COM`): the subject becomes `CN=<dNSHostName>` of the computer object, and the DNS SAN that dNSHostName. Always on (no template opt-in needed).
- **User principal**: **opt-in per template** via the **Build subject from Active Directory** flag. The subject becomes the AD user object's own directory-path DN (e.g. `CN=Jane Doe, CN=Users, DC=example, DC=com`), plus the `userPrincipalName` as a UPN `otherName` SAN, matching the shape of a real AD CS-issued User certificate. If the AD `mail` attribute is set, it is added opportunistically as an `E=` RDN and an rfc822Name SAN; a missing email never blocks enrollment. Since 3.11 the mail is trimmed before use, and a non-ASCII one is logged and left out, on renewal too; a non-ASCII domainComponent in the requester's directory path refuses the enrollment and is logged (see [Certificate Operations](Certificate-Operations#values-strict-x509-readers-refuse-311)).

If the profile has no connector, no template opted in, or the lookup fails, the request is refused: derivation never fails open. The fault names the directory's reason, whatever the shape of the request: `The certificate subject is built from Active Directory, which found no account for the requester`, `... which found the account but it has no userPrincipalName`, or, when no domain controller answers, `The directory that builds the certificate subject could not be reached`.

**Templates whose subject the CA builds.** On the Kerberos binding the derivation is not limited to naked CSRs: under a machine template, a **Build subject from Active Directory** template, or when the request matches no template, the subject and SAN come from Active Directory whatever the CSR names. Only a matched template that lets the client supply the subject keeps the request's, and it issues only its own EKUs. Refusals name the reason:

- `Template '<name>' is issued to computers, not users`: a user principal on a machine template
- `Template '<name>' is issued to users, not computers`: a computer on an AD-derived user template
- `The request matches no certificate template whose subject it may supply`: a user request naming its own subject under no template

The Username/Password binding carries no directory identity: its policy (CEP) announces a client-supplied subject for every template, machine templates included, and the request keeps its subject.

---

## Template Flags

Opt-in settings on [certificate templates](Certificate-Templates) control autoenrollment behavior. The template detail shows them under **Subject rules** and **Enrollment**:

| Setting | Effect |
|------|--------|
| **Allow autoenrollment** (`autoenroll_enabled`) | Advertises the template with `autoEnroll=true` in the XCEP policy: the Enroll vs. Autoenroll permission split real AD CS enforces. Without it, the template is offered for manual enrollment (`enroll=true`) but unattended GPO autoenrollment ignores it |
| **Build subject from Active Directory** (`ad_derived_subject`) | Opts *user* enrollments into AD-derived subjects (see above). Machine subject derivation is always available |
| **Common name pattern (Windows enrollment)** (`subject_cn_pattern`) | Builds the CN from fixed text and directory variables; see [Common name pattern](#common-name-pattern) |
| **Restrict enrollment to AD group** (`allowed_ad_group`) | Per-template Enroll ACL: Kerberos-authenticated requesters must be a member of this AD group; **nested group membership counts** (resolved via the AD `LDAP_MATCHING_RULE_IN_CHAIN` matching rule). Non-members are refused with a fault. A group name shared by several groups is refused with 500 `The directory could not be reached to check enrollment rights`: name the group by its DN. A **Required AD group** set on the profile replaces it |
| **Pinned subject fields** | See [Pinned Subject Fields](#pinned-subject-fields) |

Which templates a profile advertises: the **Templates offered** of the profile, or, when none is selected, the templates of its CA (those pinned to the CA, or every active template when none are pinned). A deactivated template is never offered.

> **Template named in the request.** The template a request names is issued: the Certificate Template extension (`1.3.6.1.4.1.311.21.7`, by OID) or the enrollment type name (`1.3.6.1.4.1.311.20.2`, by name). Only the template OIDs the profile's policy announces are issued; an unknown, inactive or conflicting template is refused (`Certificate template <OID> is not offered by this CA`), and a certificate issued under a template carries that template's EKUs, not those the request asks for. A request naming no template is matched by its requested EKUs, among the templates the request key fits (same curve, same ML-DSA set, an RSA key at least as long). On the Kerberos binding, a request that names no template and whose EKUs match none the profile offers is refused with `The request names no certificate template and its Extended Key Usages match none this profile offers` (audited `windows_enrollment.refused`), as AD CS does; CertEnroll copies the template extension the policy announces into its requests, so Windows clients are served. A script that sends its own PKCS#10 must add that extension or the EKUs of an offered template. The matched template is recorded on the issued or renewed certificate: it counts in the template's usage, the template cannot be deleted while in use, and its [approval policies](Approval-Workflows) cover revocation and renewal.

### Certificate profile by template

A WSTEP certificate issued or renewed under a template takes its profile from the template's EKUs: the first matching row wins. The names taken from the CN apply to a request without SAN.

| Template EKUs | Certificate issued |
|---------------|--------------------|
| serverAuth, or no EKU | Server: a CN in DNS syntax, one label included, becomes a DNS name |
| emailProtection or EFS, without serverAuth | S/MIME: no DNS name is taken from the CN |
| clientAuth without serverAuth (VPN Client included), or Smartcard Logon alone or with clientAuth | Client: a one-label CN (`jdoe`) gives no DNS name |
| Any other set | Server |

**Key Usage.** The certificate gets the Key Usage of the CSR. A CSR without one gets the Key Usage the template configures, else the default of its kind: digitalSignature and keyEncipherment for a server, digitalSignature, keyEncipherment and nonRepudiation for S/MIME, digitalSignature and keyEncipherment for Smartcard Logon, digitalSignature alone for clientAuth. The same rule applies at issuance and at renewal.

**Templates no enrollee may hold.** OCSP Signing, Time Stamping and anyExtendedKeyUsage are never issued over WSTEP. A template whose EKUs are all among them, such as the built-in OCSP Signing template, is left out of the XCEP policy, and a request or renewal under it is refused: `Template '<name>' configures only Extended Key Usages this service does not issue`. On a template mixing them with other EKUs, they are dropped.

### ECDSA and ML-DSA templates

A template with an ECDSA P-256, P-384 or P-521 key is announced as a schema 3 policy with the Microsoft Software Key Storage Provider, its curve as key algorithm (`ECDSA_P256`, `ECDSA_P384`, `ECDSA_P521`), keySpec AT_SIGNATURE (`2`) and a request hash: the stronger of the template digest and the curve's (SHA-384 for P-384, SHA-512 for P-521). RSA templates stay schema 2 outside FIPS mode, MS-XCEP requiring the request hash of a schema 2 policy to be nil; Brainpool templates are not announced. ML-DSA templates are announced by their key algorithm OID, have not been tested with a real Windows client yet, and cannot renew by certificate (XML-DSig has no ML-DSA signature).

---

## Common name pattern

A template whose subject UCM builds on the Kerberos binding (a computer template, or a user template with **Build subject from Active Directory**) can take the CN of its certificates from a pattern (**Common name pattern (Windows enrollment)** in the template editor): fixed text and variables in braces, read from the requester's directory object, never from the request. Examples: `{hostname}-WiFi`, `{username}`, `{displayName} ({username})`. An empty pattern keeps the built-in subject.

| Variable | Templates | Value |
| --- | --- | --- |
| `{hostname}` | computer | `sAMAccountName` without its trailing `$` |
| `{fqdn}` | computer | `dNSHostName` |
| `{username}` | user | `sAMAccountName` |
| `{upn}` | user | `userPrincipalName` |
| `{mail}` | user | `mail`, when it is a valid address |
| `{displayName}`, `{givenName}`, `{surname}` | user | `displayName`, `givenName`, `sn` |
| `{domain}` | both | the `DC` components of the object's DN, joined with dots |
| `{realm}` | both | the realm of the profile |

- `{{` and `}}` write a literal brace. An unknown variable, a variable of the other kind of template or a stray brace is refused when the template is saved.
- With **Keep the directory path** off (the default), the subject is `CN=<pattern>` alone, plus the pinned fields; on, the object's DN after its own name follows the CN.
- The SAN and the SID extension are unchanged: `{hostname}-WiFi` is never a DNS name of the certificate.
- A variable the directory leaves empty, or a CN longer than 64 characters, refuses the request (`s:Sender`), audited `windows_enrollment.refused`.
- **One subject per account.** A subject the pattern builds is refused at issuance, renewal and approval when a certificate of the same CA, whatever its status, already carries it without the requester's SID (compared per RFC 5280, case and extra spaces ignored): a second `John Smith` under `{displayName}` is refused, the first one renews. Add a variable that tells accounts apart, such as `{upn}` or `{fqdn}`.
- The pattern does not apply to the Username/Password binding.

---

## Pinned Subject Fields

A template can **pin** the `C`, `ST`, `L`, `O` and `OU` subject fields to fixed values (**Pinned subject fields** in the template editor), and a profile can pin fields for all its certificates. On every WSTEP issuance, pinned values **override whatever the client's CSR (or the AD derivation) supplied** for those fields, while **CN and SAN always stay dynamic**. CN can never be pinned.

This gives a "hybrid subject template": organizational identity controlled centrally, host/user identity still per-request. If the request could not be matched to a specific template and several templates pin the *same* field to *different* values, that field is skipped (with a warning in the logs) rather than silently picking a winner.

---

## Strong Certificate Mapping (KB5014754)

On **Kerberos-bound issuance**, when the profile's AD connector is enabled, UCM embeds the authenticated requester's AD SID in the issued certificate as the **SID security extension** (`szOID_NTDS_CA_SECURITY_EXT`, OID `1.3.6.1.4.1.311.25.2`): the same extension real AD CS adds automatically, and what domain controllers use for **strong certificate mapping** under [KB5014754](https://support.microsoft.com/topic/kb5014754-certificate-based-authentication-changes-on-windows-domain-controllers-ad2c23b0-15d8-4340-a468-4d4f3b188f16) (certificate-based authentication enforcement).

This is **unconditional** (no per-template opt-in) and applies to naked and fully-populated Kerberos-bound CSRs alike. Fail-closed: if the connector is enabled but the SID lookup fails, issuance is **refused** rather than issuing a weaker-mapped certificate. If the profile has no connector, the extension is not added. UsernamePassword-bound requests never get it: there is no per-request AD principal to resolve.

With the connector enabled, a Kerberos request is refused whenever the connector cannot resolve its principal:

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

Users and computers of another realm are served by the profile of their own realm, with its own connector; without such a profile they can use the Username/Password binding.

---

## Renewal

Every certificate issued over WSTEP (Kerberos, UsernamePassword, Certificate binding, deferred approval) records the profile that issued it; a `wstep` certificate issued by 2.x belongs to the default profile.

- **Certificate binding.** Served by the profile the certificate records, under its issuing CA, and refused when that profile was deleted or is disabled, or when the certificate was not issued through Windows enrollment. Only the SID is checked again, by the profile's connector: group membership is not, so a computer or user removed from the group keeps renewing until its certificate is revoked. The renewed certificate is marked superseded, and a second renewal of it is refused.
- **TLS client certificate** (Windows `certreq ... Renew`). Works only for a certificate issued under the mTLS trusted CA (**Settings → Security → mTLS Authentication**, the CA or a CA under it) or by a former CA its profile lists. Otherwise it is refused, during the TLS handshake for a CA the listener does not trust, or with `Certificate renewal over TLS is served only for a certificate issued under the mTLS trusted CA, or by a former CA its profile lists; renew over the Kerberos binding`.
- **Kerberos binding.** A renewal is an issuance routed by the realm of the principal. A request signed by the requester's own valid certificate of the same profile that names the same template renews it: audited `certificate.renewed` with the old and new serials, the `cert.renewed` webhook, the old certificate marked superseded (a second request signed by it is refused with `Renewed certificate superseded by a newer one`). A request naming another template is an enrollment (`certificate.issued`).
- **Change of the issuing CA.** The outgoing CA is added to the profile's **Former CAs that still renew**: certificates it issued under this profile renew under the current CA on both bindings, and with mTLS on the listener trusts it for WSTEP renewal only. Remove a CA from the list to stop its renewals at once, for example after a compromise; a revoked or deleted CA renews nothing. A save that changes the former CAs reloads the TLS listener and needs `admin:system`.
- **Not over EST or SCEP.** EST `/simplereenroll` and SCEP RenewalReq refuse a certificate of a Windows enrollment profile and audit the refusal (`windows_enrollment.refused`): it renews over WSTEP only.
- **Deployments.** The deploy bindings of the renewed certificate follow it; a binding that pushes the private key, or the HTTPS binding, stays on the previous certificate (UCM holds no key for the new one) and is flagged until the key is imported.

---

## Windows Interop Notes

Details verified against real Windows clients:

- **TLS 1.2 cap while WSTEP is enabled.** Some schannel-based TLS 1.2-only clients abort the handshake against a TLS 1.3-capable server. UCM caps its TLS at 1.2 **only while WSTEP is enabled**; installs that never use Windows autoenrollment keep TLS 1.3. Switching WSTEP reloads the TLS listener so the cap tracks the setting.
- **Microsoft Certificate Template extension.** Issued certificates carry the Certificate Template extension with the profile's template OID; without it, `CX509Enrollment::Enroll` fails with `CERTSRV_E_PROPERTY_EMPTY`. The XCEP policy announces this extension (`1.3.6.1.4.1.311.21.7`, revision 100.0) in each template. CertEnroll copies it into the request, so the request names its template, and the issued certificate carries the same OID and revision.
- **SOAP faults**, on XCEP and WSTEP: an error caused by the request is `s:Sender` with HTTP 400. It covers an unknown template, EKUs the template does not issue, failed authentication, a malformed message, a realm without a profile and a Kerberos requester missing from Active Directory. A failure on the server side is `s:Receiver` with HTTP 500: a signing error, an unreachable directory, an AD connector enabled without a server or base DN, a CA with no template to issue under. Windows shows its own error for a fault (for example `WS_E_ENDPOINT_FAULT_RECEIVED`, `0x803d0013`), never the reason: read it in the audit log.
- **CMC / full PKCS#7 requests.** Windows "Full PKCS#7" requests are unwrapped (CMC envelope → inner PKCS#10). Every request gets a CMC Full PKI Response, with CMCStatusInfoV2 under `id-cmc-statusInfoV2`, referencing the request's CMC body part, or body part 1 for a plain PKCS#10. The request format is read from its content, whatever the `ValueType` says (a PKCS#10 under `#PKCS7`, as in the MS-WSTEP example, is accepted).
- **Request type and freshness.** A request whose `wst:RequestType` is absent or other than Issue, or whose `wsu:Timestamp` expired (5 minutes of skew), gets a SOAP fault (`wsse:MessageExpired` for the latter) carrying `RelatesTo`.
- **ECDSA request envelope.** CertEnroll signs the CMC envelope of an ECDSA request naming the key type (`id-ecPublicKey`) as signature algorithm. UCM accepts it and verifies the signature with the digest the envelope declares.
- **Proof of possession**: always enforced. For plain PKCS#10 requests, via the CSR's self-signature; for PKCS#7/CMC-wrapped requests (whose inner self-signature is not reliable from real clients), via the outer CMS SignedData signature, which must verify against, and identify itself by the subject key identifier of, the CSR's own public key.
- **SHA-1 CSRs are rejected.** `certreq` defaults to SHA-1 unless the INF sets `HashAlgorithm=sha256`; UCM refuses a plain PKCS#10 signed with MD5/SHA-1 with an explicit message. The autoenrollment request, signed with SHA-1 inside its CMC envelope, is served.

---

## GPO Client Setup

On the Windows side (Group Policy Management, `Computer Configuration` and/or `User Configuration` → `Policies → Windows Settings → Security Settings → Public Key Policies`):

1. **Certificate Services Client – Certificate Enrollment Policy**
   - Set *Configuration Model* to **Enabled**.
   - Add a policy server: URL `https://ucm.example.com:8443/ADPolicyProvider_CEP_Kerberos/service.svc`, authentication type **Windows integrated** (Kerberos), required for silent autoenrollment. The **Username/password** URL (`.../ADPolicyProvider_CEP_UsernamePassword/service.svc`) is for interactive "Request New Certificate" enrollment only.
   - **Validate** the server, then save. (The UCM server's TLS certificate must be trusted by the client.)
   - A GPO that names UCM alone replaces the policy server list of the clients, so autoenrollment from the forest's own AD CS stops. To keep both, keep **Active Directory Enrollment Policy** in the list next to UCM.
2. **Certificate Services Client – Auto-Enrollment**
   - Set to **Enabled**, and check *Renew expired certificates…* and *Update certificates that use certificate templates*. With the policy server registered but this policy off, Windows reads the policy and requests nothing, with no error on either side.
3. Ensure the profile of the realm offers at least one template with **Allow autoenrollment** set, and (for user certificates with AD-derived subjects) **Build subject from Active Directory**.

At the next policy refresh (or `gpupdate /force` + `certutil -pulse`), eligible machines and users enroll silently against UCM. Interactive enrollment is available immediately in `certlm.msc` / `certmgr.msc` → *Request New Certificate*.

### Command-line enrollment and renewal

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
| `certificate.renewed` | WSTEP renewal (Certificate binding, or Kerberos renewal of the requester's own certificate) |
| `windows_enrollment.refused` | A Kerberos, certificate or Username/Password request refused by the profile logic (realm not served, no template, directory refusal, group, CN pattern, subject held by another account, revoked issuing CA), and EST or SCEP renewals of a Windows profile certificate. Details: binding, source address, reason, principal, realm and profile |
| `windows_profile_create` / `windows_profile_update` / `windows_profile_delete` | Profile changes (including `former CA listed for renewal`) |
| `ad_connector_create` / `ad_connector_update` / `ad_connector_delete` | Connector changes |

XCEP `GetPolicies` policy discovery is not audited (read-only). Two refusals leave no audit entry: a ticket for a realm no keytab holds (a 401 Negotiate challenge, logged as `no key for this realm`), and a client certificate the TLS listener refuses during the handshake.

### Logs

```bash
sudo journalctl -u ucm | grep -i -E "wstep|xcep|kerberos"
tail -f /var/log/ucm/ucm.log | grep -i wstep
```

---

## Troubleshooting

### Kerberos endpoints return 503 "Kerberos binding not configured"

**Causes:**
- The `gssapi` backend is not installed: `pip install pyspnego[kerberos]` in the UCM venv (needs `libkrb5-dev` or equivalent to build). The Kerberos binding is then not *advertised* in the XCEP policy either.
- Kerberos is not enabled, no SPN is set, or no profile holds a keytab.
- FIPS mode with a Kerberos library outside the system OpenSSL (the Docker images): see [Requirements](#requirements).

**Fix:** check **Settings → Windows Autoenrollment**: the shared settings warn when the library is missing and show the keytab entries served, and each profile's Setup Checklist shows what it lacks.

### "No realm": Kerberos refused on the default profile

After an upgrade from 2.254 that could not name the realm (no connector base DN, no `@REALM` in the SPN, no single-realm keytab), the default profile refuses Kerberos until a realm is set; the Username/Password and Certificate bindings answer as before. Set the realm in capitals in the profile, or upload its keytab. The reason is also in `kerberos_refusal` of `GET /api/v2/windows-profiles/{id}`.

### A ticket under a key version the keytab lacks (3.11)

A keytab made before the last password reset of the service account holds an older key than the KDC's. Since 3.11 a ticket under a key version the keytab lacks is logged as a warning naming both key versions and saying that the keytab is older than the key of the KDC (before, an unexpected error). A ticket for a principal the keytab lacks, or of an older key the client still holds, gets its own warning. Export a new keytab and upload it on the profile.

### Kerberos clients get a 401 challenge and nothing is audited

No keytab of any profile holds a key for the client's realm, or the client realm differs from the realm of the key that accepted the ticket. The service log says which. Add a profile for the realm and upload its keytab.

### "The requester's realm is not served"

A key of that realm is served but no enabled profile has the realm, or the profile is disabled. Set the realm on the profile that holds the keytab, or enable it.

### Autoenrollment silently enrolls nothing

- The profile of the realm must offer a template with **Allow autoenrollment** set: `enroll=true` alone is ignored by the unattended autoenrollment engine. A computer needs a machine template.
- The GPO policy server must use **Kerberos** authentication; the Username/Password URL cannot be used unattended.
- The **Certificate Services Client - Auto-Enrollment** policy must be enabled on the client.
- If an AD group is required (on the profile or the template), the machine/user must be a (possibly nested) member.

### "The certificate subject is built from Active Directory, which ..."

UCM could not derive a subject from AD. The end of the message says why (no account, no `userPrincipalName`). Check that the profile has an AD connector, that its **Test Connection** passes, and, for user enrollment, that the template has **Build subject from Active Directory** set.

### "Could not resolve requester identity for strong certificate mapping"

The connector is enabled but could not query the directory for the requester's SID: no domain controller answered, a search returned an LDAP error, or the connector has no server or no base DN naming a realm. The fault is `s:Receiver` with HTTP 500. Issuance fails closed: fix connectivity or the connector settings, or remove the connector from the profile if AD lookups are not wanted. The other refusals are listed under [Strong Certificate Mapping](#strong-certificate-mapping-kb5014754).

### "The request names no certificate template and its Extended Key Usages match none this profile offers"

A Kerberos request without a template extension and with EKUs no offered template carries. Name the template (CertEnroll does it from the policy), or request the EKUs of an offered template.

### Enrollment fails with `CERTSRV_E_PROPERTY_EMPTY`

The issued certificate reached the client but carried no Certificate Template extension: in practice the request did not match any advertised template. Check the profile's **Templates offered**, the template's EKU configuration, and that its key type fits the request key.

### Renewal refused: "Renewal request is not signed by the certificate being renewed"

Schannel presented a TLS client certificate other than the one being renewed. Put the issuing intermediate CA in the computer's Intermediate Certification Authorities store and leave a single candidate client certificate in the personal store (see [Command-line enrollment and renewal](#command-line-enrollment-and-renewal)).

### Renewal refused: "The certificate was not issued through Windows enrollment"

The certificate was signed in the interface or by another protocol. Reissue it through Windows enrollment (autoenrollment or `certreq` against the policy); its renewals then work.

### Policy server shows no templates

A CA with no template to announce sends nil policy and OID collections, and the client sees a policy server with no templates: select templates on the profile, or pin or activate a template for the CA.

### CSR rejected: "signed with an unsupported hash algorithm (sha1)"

`certreq` INF files default to SHA-1. Add `HashAlgorithm=sha256` to the `[NewRequest]` section.

---

## Upgrading from 2.254

- The XCEP, WSTEP and Kerberos settings become the profile `default`, with the same policy identifier and template OIDs, so registered clients keep their cached policy. Its realm is taken from the base DN of the enabled AD connector, else the `@REALM` of the SPN, else the single realm of the keytab; without one, Kerberos is refused until it is set (see [Troubleshooting](#no-realm-kerberos-refused-on-the-default-profile)).
- The 2.x keytab becomes that of the default profile at the first start; a forest added later gets its own profile and keytab.
- The single-row API routes `/api/v2/xcep/config`, `/wstep/config`, `/kerberos/config`, `/kerberos/keytab` and `/ad-connector` are removed: use `/api/v2/windows-profiles` and `/api/v2/ad-connectors`. Every profile and settings route needs the XCEP scope first: an API key that only held the WSTEP or Kerberos scope now gets 403.
- An approval policy that requires approval now holds WSTEP requests too (pending RSTR, `QueryTokenStatus`).
- Renewal by certificate is limited to certificates issued through Windows enrollment, and with the TLS client certificate to those under the mTLS CA or a listed former CA. Check **Former CAs that still renew** on each profile after the upgrade.

See [UPGRADE.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/UPGRADE.md) for the full list.

---

## Security Considerations

- **Renewal identity is byte-exact**: the certificate signing a renewal must match a certificate UCM issued through Windows enrollment, byte for byte; serial/subject lookalikes are refused.
- **Realm routing is exact**: a profile serves its own realm only, and the default profile never serves another.
- **Enroll ACL fails closed**: unresolvable principals, cross-realm tickets and failed group lookups deny enrollment rather than skipping the check.
- **AD connector bind passwords are encrypted at rest**; saving fails closed if encryption is unavailable.
- The UsernamePassword binding authenticates a single shared credential: prefer the Kerberos binding for per-machine/per-user identity, group ACLs and strong certificate mapping.
- Request bodies are size-capped (64 KB XCEP / 128 KB WSTEP), the composed keytab is refused above 1 MiB, and disabled protocols answer 503 on every endpoint.

---

## Related Documentation

- [Certificate Templates](Certificate-Templates): template configuration, including the autoenrollment flags
- [Microsoft CA Integration](Microsoft-CA-Integration): the opposite direction, UCM as a client of an existing AD CS
- [Approval Workflows](Approval-Workflows): holding WSTEP requests for approval
- [mTLS Authentication](MTLS-Authentication): the trusted CA used for renewal with the TLS client certificate
- [SCEP Server](SCEP-Server): enrollment for network/mobile devices
- [EST Protocol](EST-Protocol): RFC 7030 enrollment
- [CA Management](CA-Management): configure signing CAs
- [Security](Security): security features overview

---

## Standards Compliance

- ✅ **MS-XCEP**: X.509 Certificate Enrollment Policy Protocol (`GetPolicies`)
- ✅ **MS-WSTEP**: WS-Trust X.509v3 Token Enrollment Extensions (RST/RSTRC)
- ✅ **WS-Security / WS-Trust 1.3**: UsernameToken and XML-DSig message security
- ✅ **RFC 4559**: SPNEGO-based Kerberos HTTP authentication
- ✅ **RFC 5272**: CMC (full PKCS#7 request/response)
- ✅ **RFC 2986**: PKCS#10 Certificate Request Syntax

---

**Need Help?** See [Troubleshooting](Troubleshooting) or [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
