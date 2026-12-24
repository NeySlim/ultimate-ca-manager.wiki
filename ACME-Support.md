# ACME Protocol Support

**Version:** 3.12  
**Status:** ✅ Production Ready  
**RFC:** [RFC 8555](https://datatracker.ietf.org/doc/html/rfc8555)

---

## Overview

UCM provides a **full ACME v2 server** implementation, making it compatible with all ACME clients like certbot, acme.sh, and more. Run your own internal certificate authority with automated certificate issuance!

UCM also includes an integrated **ACME client** with support for any RFC 8555-compliant CA, not just Let's Encrypt. Connect to ZeroSSL, HARICA, Google Trust Services, or any custom ACME CA.

### What is ACME?

**Automatic Certificate Management Environment (ACME)** is a protocol for automating certificate issuance and renewal. It's the technology behind Let's Encrypt.

---

## Features

### Complete ACME v2 Implementation
- **Account Management** - Create, update, deactivate accounts
- **Order Processing** - Handle certificate requests
- **Challenge Validation** - HTTP-01, DNS-01, TLS-ALPN-01 and DNS-PERSIST-01, and DEVICE-ATTEST-01 for [Apple devices](#apple-device-attestation-312) (3.12)
- **IP Address Certificates** - IPv4/IPv6 identifiers per RFC 8738
- **Certificate Issuance** - Automated signing and delivery
- **Renewal Support** - Seamless certificate renewal
- **Multi-CA Support** - Per-domain CA selection

### Key Type Support
- **RSA-2048** - Standard, widely compatible
- **RSA-4096** - Higher security
- **ECDSA P-256** - Modern, efficient (recommended)
- **ECDSA P-384** - Higher security
- **Brainpool P-256r1 / P-384r1** - certificate keys only (no JWS algorithm exists for a Brainpool account key)
- **ML-DSA-44 / 65 / 87** - certificate keys only, when the CA accepts them; refused in FIPS mode

The key type set in the client settings applies to new orders (v2.240); an unknown type fails at finalize instead of falling back to RSA-2048. Certificates obtained by the ACME client have their private key encrypted at rest like every other key when private key encryption is enabled (v2.234; older ones are encrypted with **Encrypt remaining keys** under Settings → Security).

### Account Key Algorithms
- **ES256** - ECDSA P-256 (recommended, default)
- **ES384** - ECDSA P-384
- **RS256** - RSA 2048

Creating an account refuses a key type the installation does not support, and an RSA key above 8192 bits is refused everywhere (since v2.230; before, EC-P521 silently produced P-256 and an unknown label RSA-2048).

> **Account keys encrypted at rest (since v2.142).** ACME account private keys stored in the UCM database are encrypted with the master key. Stolen DB snapshots no longer expose ACME account credentials. Existing accounts are migrated transparently on first read.

### Custom ACME Server Support
Connect to any RFC 8555-compliant CA:

| CA Provider | Directory URL |
|---|---|
| **Let's Encrypt** | *(default, leave empty)* |
| **ZeroSSL** | `https://acme.zerossl.com/v2/DV90` |
| **HARICA** | `https://acme-v02.harica.gr/acme/<token>/directory` |
| **Google Trust** | `https://dv.acme-v02.api.pki.goog/directory` |

### External Account Binding (EAB)
Per [RFC 8555 §7.3.4](https://datatracker.ietf.org/doc/html/rfc8555#section-7.3.4), UCM supports EAB on **both sides**:

**As a client**: UCM connects to a CA that requires EAB:
- ZeroSSL, HARICA, Google Trust Services, and most enterprise CAs
- Configure **EAB Key ID** and **HMAC Key** in client settings
- HMAC key is base64url-encoded (as provided by the CA)

**As a server (v2.139+)**: UCM issues EAB credentials of its own:
- Manage credentials under **ACME → EAB credentials** (issue, list, edit notes, allowed domains, restrictions and quotas, revoke `kid` / `hmac` pairs); to rotate, issue a new pair and revoke the old one
- Distribute the `kid` + HMAC to clients (cert-manager, certbot, acme.sh)
- Clients sign a JWS over the MAC key on `newAccount` to bind their account
- Revoking a `kid` refuses new bindings; existing bound accounts continue to work
- A key that is already registered gets its existing account back from `newAccount` (`200`), with or without EAB, and no EAB is checked or consumed again (RFC 8555 §7.3.1, since v2.246). A deactivated or revoked account still gets `401`
- All issuance and revocation operations are audited under the operator who performed them
- Since v2.252 the account object returned by `newAccount`, on the server and the proxy, carries `externalAccountBinding` with the value of the request (RFC 8555 §7.3.4)
- Brings UCM in line with public ACME CAs (Let's Encrypt EAB, ZeroSSL, Google Trust Services)
- Backup/restore round-trips `acme_eab_credentials` alongside `acme_accounts`

**Per-credential domain restrictions (since v2.204)**: each EAB credential can be limited to the domains it may request certificates for:

| Pattern | Meaning |
|---------|---------|
| `*` | Any domain (the default: existing credentials stay unrestricted after upgrade, new ones default to unrestricted) |
| `*.example.com` | All sub-domains of `example.com` |
| Explicit list | Only the listed names |
| Empty list | Blocks issuance entirely |

- Enforced on **new-order and new-authz**, on both the built-in ACME server and the ACME proxy; non-matching identifiers are refused with `rejectedIdentifier`
- Restrictions are only meaningful when EAB is **required** (`acme_eab_required`); otherwise clients can simply register without a credential

**Restrictions and quotas** (since 3.8, [#491](https://github.com/NeySlim/ultimate-ca-manager/issues/491)): a credential can also limit the certificates its account obtains from the built-in ACME server. Set them when issuing the credential (**Restrictions and quotas**) or later with **Edit restrictions and quotas** in its detail:

- **Validation types**: DV, OV, IV, EV or **No type** (`none`). An order's type comes from the CA/Browser Forum policy of the certificate template bound to its ACME profile (when it holds exactly one), else from the CA/Browser Forum mode of the issuing CA, else from the CA's published CPS policy when its OID is a reserved CA/Browser Forum one; otherwise it is `none`
- **ACME profiles**: the [certificate profiles](#certificate-profiles) the account may order under. Once a list is set, an order without a profile (no **Default profile** on the server) is refused
- **Issuance limits**: up to 20 rules, each of 1 to 1,000,000 certificates over a sliding window of 1 second to 10 years (3,650 days), counting every certificate or a single validation type; every rule applies. Each certificate issued under the credential counts, renewals included; a signing that fails does not
- **All types** and **All profiles** (the default) leave the field unrestricted; with nothing selected, every order is refused

newOrder checks them after the domain restrictions: a type or profile not allowed answers `unauthorized` (403), a limit already reached `rateLimited` (429) with a `Retry-After` of the seconds until every reached limit has room again. Finalize checks again: a type or profile no longer allowed leaves the order `invalid` with `unauthorized`, a limit reached in the meantime answers `rateLimited` and leaves the order `ready`. An order held for approval counts when it is issued, and turns `invalid` with `rateLimited` if a limit is reached by then. Refusals are audited.

- The **EAB credentials** list shows each limit with its current use under **Issuance limits** (`3 / 10 in 10 minutes`, `OV: 1 / 2 in 1 hour`); the detail also shows the allowed **Validation types** and **ACME profiles**
- The ACME proxy applies the domain restrictions only, not these limits
- Like the domain restrictions, they bind only the account registered with the credential: require EAB so that no account escapes them. Deleting a used credential lifts its limits from its account, and a restore starts every window again

### Custom DNS Resolvers (DNS-01, v2.139+)
Resolvers used to check `_acme-challenge` TXT records, for the client, the proxy and the ACME server (SystemConfig `acme.dns01_nameservers`, comma-separated):
- Useful for split-horizon DNS where the public view caches stale records
- Useful when the authoritative server is internal and not reachable from public resolvers
- Avoids public-resolver caching during fast automated renewals
- Entries accept `host:port` (since v2.205) for resolvers not listening on port 53, e.g. a loopback-only BIND or a dnsmasq instance on an alternate port; since v2.239 each entry keeps its own port and `[ipv6]:port` is accepted
- **Resolver mode (v2.239)**, under **ACME → Client settings → DNS-01 resolvers** (`acme.dns01_resolver_mode`): **Automatic** (listed resolvers, then the zone's authoritative servers, then 9.9.9.9 / 8.8.8.8 / 1.1.1.1, then the system resolver), **System resolver only**, or **Listed resolvers only**. The restricted modes never contact public resolvers, for networks that block them; the public-endpoints preflight skips its public DNS check too

### ACME on Internal / Private IPs (v2.139+)
HTTP-01 and TLS-ALPN-01 validation works out of the box for RFC1918, loopback, `.lan` / `.local` / `.corp` targets, UCM's primary deployment model:
- Controlled by **Allow private and internal addresses** under **ACME → Server settings → Challenge targets** (default: on; since 2.243, before which it could only be changed in the database)
- Cloud metadata IPs (`169.254.169.254`, `fd00:ec2::254`, etc.) are blocked unconditionally regardless of this setting
- Turn it off to force public-only validation

### Challenge Types Supported

#### HTTP-01 Challenge
- Place a file at `http://domain/.well-known/acme-challenge/`
- Best for public-facing web servers
- Automatic validation
- **Redirects are followed** (RFC 8555 §8.3, since v2.212): a site-wide http→https 301 on the challenge path no longer fails validation. Up to 5 hops, http/https on default ports only, TLS not verified on https hops, every hop re-vetted by the SSRF policy

#### DNS-01 Challenge  
- Add a TXT record to DNS
- **Every authoritative nameserver must serve the TXT** (CNAME delegations are followed) before UCM submits the challenge (v2.240), followed by a settle delay (`acme.client.dns_propagation_delay`, 10 s by default, 0 to 300 s)
- Works with wildcard certificates
- Supports multiple domains

#### DNS-PERSIST-01 Challenge (draft-ietf-acme-dns-persist)
- Validation via a **persistent** TXT record bound to the ACME account: clients renew without writing DNS records
- Create `_validation-persist.<domain>` with RFC 8659 issue-value syntax:
  ```
  _validation-persist.app.example.com. IN TXT "ca.example.com; accounturi=https://ca.example.com/acme/acct/<id>"
  ```
- The challenge object advertises the expected `accounturi` and `issuer-domain-names` (derived from the configured CAA identifiers, or the ACME public hostname)
- Append `policy=wildcard` to also authorize **wildcard certificates** and **subdomains** of the validated name (a record on a parent domain then covers its children)
- Optional `persistUntil=<unix-timestamp>` stops new validation attempts after that time
- **Opt-in, off by default** (**ACME → Server settings → Persistent DNS Validation (dns-persist-01)**): the record grants issuance capability to the ACME account key for as long as it exists; delete the TXT record to revoke it

### IP Address Certificates (RFC 8738)

**RFC:** [RFC 8738](https://datatracker.ietf.org/doc/html/rfc8738)

The local ACME server can issue certificates for **IPv4 and IPv6 addresses**, not just DNS names, useful for internal services, appliances, and hosts addressed directly by IP.

Use the `ip` identifier type in the order:

```json
{
  "identifiers": [
    { "type": "ip", "value": "192.0.2.10" },
    { "type": "ip", "value": "2001:db8::1" }
  ]
}
```

- **Challenges:** only **HTTP-01** and **TLS-ALPN-01** are offered for IP identifiers. **DNS-01 is forbidden** for IPs by RFC 8738.
- **HTTP-01:** validation connects directly to the IP (IPv6 literals are bracketed, e.g. `http://[2001:db8::1]/...`).
- **TLS-ALPN-01:** uses the reverse-DNS form of the IP (`in-addr.arpa` / `ip6.arpa`) as the SNI hostname (RFC 8738 §6). Since v2.252 the validation certificate's subjectAltName must hold exactly the identifier being validated, one dNSName or one iPAddress, for IP and DNS identifiers alike (RFC 8737 §3).
- **CSR:** a common name that is one of the order's IP addresses, as lego v4 and the UCM ACME client send, is accepted (v2.252).
- **Issued certificate:** carries an `iPAddress` SubjectAltName entry for each validated IP.
- **Mixed orders:** DNS names and IP addresses can be combined in a single order.
- **Internal IPs:** RFC1918 and loopback addresses validate out of the box; cloud-metadata IPs remain blocked.

### Renewal Information (ARI, RFC 9773, v2.170+)

The local ACME server advertises a **`renewalInfo`** resource in its directory, letting clients learn the ideal moment to renew each certificate and spread renewals over time.

- **Endpoint:** `GET /acme/renewalInfo/<certID>`, unauthenticated (no account or JWS required, per RFC 9773 §4.1). The `<certID>` is `base64url(AKI keyIdentifier) "." base64url(serialNumber)`.
- **Response:** a `suggestedWindow` with `start`/`end` (RFC 3339), centered before expiry so a fleet of clients does not all renew at once. A `Retry-After` header advises the re-poll cadence.
- **Revocation:** a revoked certificate returns a window in the **past**, so compliant clients renew immediately. Since v2.252 a revocation recorded on any stored row of the certificate counts, an imported copy included.
- **Compatibility:** works with ARI-aware clients such as recent certbot and acme.sh.

Example:
```bash
curl https://your-ucm-host/acme/renewalInfo/aI1bZdbpgDoULv12QIq4qbJvqX8.UuEIAekhfR8yAPYe8NwHyBqwLZY
# {"suggestedWindow":{"start":"2027-05-05T15:05:40Z","end":"2027-05-20T05:29:40Z"}}
```

The ACME client also asks its CA for the ARI window of each certificate it renews, and falls back to **Days before expiry** when the CA gives none. Since v2.249 the client's certID keeps the leading zero byte of a serial whose first bit is set (RFC 9773 §4.1), and a new order whose `replaces` field the CA refuses is sent again without it, unless the refusal is a rate limit. Since v2.252 a rate limit is recognised by its problem type (`rateLimited`) or an HTTP 429 only, not by a message that merely contains the word (RFC 8555 §6.7).

---

## Architecture

The **ACME** module (**Modules → Protocols → ACME** in the top bar) opens on the accounts of the local server. Its views are tabs under the page head, in three groups: the local ACME server, the ACME client, and the issued certificates. Each tab counts what its view lists, the address keeps the view (`/acme?tab=…`, the names of 2.x unchanged), and the command palette (Ctrl K) finds each view by its name. **Copy the directory URL**, in the page head, copies the URL ACME clients point at. A row opens its detail in the inspector beside the list.

![ACME accounts view](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/acme.png)

### ACME Client

For requesting certificates from **any RFC 8555-compliant CA**:

| Tab | Description |
|-----|-------------|
| **Client settings** | One form in three sections: **Client settings** (environment, contact e-mail, **Auto-Renewal** and **Days before expiry**, DNS waits, **DNS-01 resolvers**, key type, account key algorithm, TLS-ALPN port), **ACME Proxy**, and the **DNS UPDATE listener port**. **Request Certificate** sits in the page head |
| **Client orders** | Orders placed by the client (and proxy orders, for tracking), with chips by state and the renewal failures on each row |
| **Upstream CAs** | The external CA accounts, listed as **Certificate Authorities (CA)**: directory URL, EAB, registration, timing, proxy path, DNS UPDATE keys. **Add a CA** creates one |
| **DNS providers** | Configure DNS providers (Cloudflare, Route53, Azure, GCP, Tencent Cloud DNSPod, OVH, inwx, BookMyName, Plesk since 2.243, and more, plus a Custom Command escape hatch since v2.205) for DNS-01 challenges. Plesk uses its XML API; TLS verification can be turned off for a panel with a self-signed certificate, and a propagation delay added before validation |
| **Client domains** | Map domains to DNS providers for automated validation. **Allow Wildcard Certificates** (per domain, on by default): since 2.243, when off, the ACME server and the ACME proxy refuse `*.` identifiers for that domain (`rejectedIdentifier`); before, the switch had no effect |

Since 2.243, editing a DNS provider so that its saved credentials would reach another server or account (any other credential field, such as an endpoint, account or key ID) requires typing the secret again; saving with it left blank is refused. Since 3.0 a provider's credentials change only when entered again in full, every required field and the secret when the provider has one, in one request (an optional secret left out is then dropped), and a saved secret this node cannot decrypt is named as such by the provider's challenges, cleanups and tests.

**Several TXT values on one name**: a certificate for `example.com` and `*.example.com` needs two values on `_acme-challenge.example.com`. Since v2.247 UCM reads the values already there and adds its own (Hetzner, Route 53, Azure, Gandi, deSEC, PowerDNS and NS1; GoDaddy since v2.248), and two writers of one name take turns. DuckDNS, Hurricane Electric and FreeDNS hold one value per name (DuckDNS: one per sub-name, whatever is under it): request the apex and the wildcard in two orders. Since v2.252 an order for a domain and its wildcard on these providers, or on DuckDNS two hosts under one sub-name, is refused at the request with a message naming the identifiers, before the CA is asked, in the client, renewal and proxy paths (the proxy answers `rejectedIdentifier`). Provider notes:

- **Route 53**: the key needs `route53:ListResourceRecordSets` besides `route53:ChangeResourceRecordSets` (without it, UCM writes its value alone). Since v2.248 an alias or routing-policy (weighted, latency…) TXT record on the name is left untouched and the challenge fails with that reason
- **deSEC**: since v2.248 the TTL is raised to the domain's minimum TTL, 3600 s unless deSEC support lowered it; a lower TTL was refused
- **GoDaddy**: since v2.248 the records are read, merged and written back with `PUT`, and removed with `DELETE` (the `PATCH` used before is not part of the API); TTL at least 600 s

**Removing a TXT value** (v2.251+): the client and the proxy remove only the value of the order being cleaned up, so the challenge of another order, or of the wildcard and the apex sharing the name, is left in place. DuckDNS, Hurricane Electric and FreeDNS (whose record list truncates TXT values) still clear the whole name and log a warning; since v2.252 they leave it in place while another order in progress uses the name, whose own cleanup then clears it, and FreeDNS no longer removes the `_acme-challenge` record of another domain of the account. A cleanup or a record listing the provider refuses is logged as a warning with the provider's answer.

**RFC 2136 provider** (v2.252): the server may be given by host name (each of its addresses is tried); a configured zone is used for the names inside it, otherwise the zone is read from the configured server's SOA, not from the system resolver.

**Provider requests** (v2.252): the HTTP API providers no longer follow redirects, so their credentials never reach another host, and a Cloudflare delete the API refuses is reported as a failure instead of a success.

**Loopback ACME CA** (3.11): **Allow loopback ACME CA** (Client settings, `allow_loopback_upstream`, off by default) permits a CA on this machine, such as a colocated Pebble or step-ca. Before 3.11 the connection test, the creation and registration of an account and the directory and proxy upstream URLs of the client settings refused it whatever the setting said; they now follow it, and cloud metadata stays refused. Their refusals carry `details.reason` (`not_https`, `loopback_blocked`, `forbidden_target`, `unresolvable`, `invalid`) and `details.field`, and a loopback refusal names the setting that lifts it.

**Connection tests in your language** (3.11): the proxy setup and SSO setup dialogs and the ACME page give the reason a test failed in the reader's language, followed by the server's or the provider's own answer, instead of a raw code or the server's English text. The domain test (`POST /api/v2/acme/domains/test`) names a TXT record the DNS provider refused to create or delete (`details.reason` `record_create_failed` or `record_delete_failed`, with `details.provider_message`). The labels and help texts of DNS provider credentials are translated too; the API keeps the English text for API clients.

**Preferred chain** (since v2.247): when a CA offers alternate chains, the client follows certbot's rule: it keeps the default chain when the issuer CN of its topmost certificate matches the preferred one, otherwise it takes the first alternate that matches, and falls back to the default chain.

#### External CA accounts (v2.181+)

The client manages **multiple external CA accounts**, in **ACME → Upstream CAs** (Let's Encrypt staging/production, Actalis, ZeroSSL, Google Trust Services, HARICA, custom directory URLs) with per-account EAB credentials, registration status and a default selection. Each certificate request picks its CA; the order is **pinned** to that account so renewals stay on the same authority even if the default changes later. Per-account timing (order poll timeout/interval, HTTP timeout, v2.182) accommodates slow authorities.

Each client and proxy order records the environment of its CA account: **Staging** or **Production** for the exact Let's Encrypt directory URLs, **Custom CA** for any other CA (`environment` `staging`, `production` or `custom` in the API, and in the `?environment=` filter of `GET /api/v2/acme/client/orders`). Before 3.10 the order list, the order panel and the certificate history showed an order on another CA as Staging or Production ([#507](https://github.com/NeySlim/ultimate-ca-manager/issues/507)); the upgrade corrects the existing proxy orders whose account still exists, and a restore corrects those of an older archive. In a cluster, a node still on 3.9 may store the former value until it is updated.

Since v2.210, **several accounts may share the same CA directory URL** (#276), e.g. two Let's Encrypt production accounts with distinct contact emails for administrative separation (useful alongside dns-persist-01, where the `_validation-persist` TXT record binds a domain to one account URI). The account row, not the URL, is the identity, and URL-based lookups resolve to the default account. An **empty Directory URL** field creates a Let's Encrypt Production account.

Since v2.251 an account label is unique: a label already in use answers 409, on creation and on rename, and the upgrade renames duplicates to `name (2)`, `name (3)`, oldest first (migration 124). The same rule holds for DNS providers and webhooks. Deleting or deactivating an account is refused (409) while issued orders renew through it: turn off their automatic renewal in the order list, or delete them, first. Since 3.0, unticking *default* on the default account, or changing the key algorithm of an account that already has a key, answers 400 instead of a success that changed nothing, and the edit form disables both. In [FIPS mode](FIPS-Mode) a TSIG key shorter than 14 bytes (112 bits) is refused when saved, and an external EAB key or DNS provider secret that short fails when used, with the FIPS reason (SP 800-131A).

#### Key Source (v2.184)

Each request chooses where the private key comes from:

- **Generate new key** *(default)*: a fresh key pair per order
- **Reuse key on renewal**: the same private key across renewals (needed for DANE/TLSA and key pinning)
- **Provide external CSR**: UCM submits your PEM CSR at finalize; the private key never enters UCM. CSR domains must exactly match the order identifiers

A key revoked as compromised is never sent to a CA again. Since v2.249 a **Reuse key** renewal whose key was revoked as compromised generates a new key. Since v2.251 a CSR holding such a key is refused with a 409 when the request is made and before a renewal opens any order, whatever CA issued the revoked certificate and even once it is deleted (see [Compromised keys](Certificate-Operations#compromised-keys-since-v2251)).

#### Preflight dry-run (v2.184)

**Run preflight** validates a request against the Let's Encrypt **staging** directory without consuming production rate limits: domain syntax, contact email, account/EAB, CA connectivity, and (in Full mode) a staging order with a preview of the exact `_acme-challenge` TXT records, plus optional DNS propagation verification. Custom CAs have no staging endpoint, so preflight validates configuration and connectivity only. Since 3.0 the preflight also checks the key type: one the request would refuse (unknown, or not allowed in FIPS mode) answers 400.

#### HTTP-01 hosting (v2.239)

UCM serves the HTTP-01 file of its own pending orders at `/.well-known/acme-challenge/<token>`, on the HTTP protocol port (8080 by default) and on HTTPS. The CA fetches it on port 80 of the domain, so forward that path to UCM:

```nginx
location /.well-known/acme-challenge/ {
    proxy_pass http://<ucm-host>:8080;
}
```

With Docker, `-p 80:8080` also works. **Verify Challenge** fetches the URL first and does not submit when the file is not served (a failed CA validation invalidates the order); **Force Verify** submits anyway, for split-horizon setups where UCM and the CA see the domain differently. HTTP-01 orders renew automatically; when the URL does not answer, the renewal stops before reaching the CA and the new order stays pending with the reason; the next attempt reuses it.

#### Order renewal (v2.249+)

Issued orders renew under the CA account they were issued under, when the CA's ARI window opens or **Days before expiry** is reached. Since v2.251 each order's automatic renewal can be turned off from **Client orders** (`PATCH /api/v2/acme/client/orders/<id>` with `{"renewal_enabled": false}`).

- **In place** (v2.251+): the renewal writes the new certificate into the existing certificate record, which keeps its id and refid, so the HTTPS binding, deployment bindings and webhooks follow it, and `certificate.renewed` is emitted. Certificates that earlier renewals imported as new rows stay in the inventory: archive or delete them by hand
- **One at a time** (v2.251+): a renewal or finalization holds a lease on its order, so a manual and a scheduled renewal never both obtain a certificate. A second one gets a 409, the scheduler skips the order, and a stopped process leaves the lease for 10 minutes
- **Nothing lost on restart** (v2.251+): the key of a finalization is stored encrypted on the order before the request goes to the CA (migration 123). After a restart or a failed import, a status check, a finalization or the next renewal imports the certificate the CA already issued
- **Failures** (v2.251+): after 5 failed scheduled renewals an order is retried once a day, where it used to stop for good without a word. The order list shows the failure count and last error, each failure emits the `acme_order.renewal_failed` webhook event, and the scheduler task reports a warning. A failed manual renewal answers 409 or 422 with the reason and counts as a failure. Orders the old limit had stopped resume at one attempt a day: turn off the automatic renewal of an order you no longer want renewed, or delete it
- **Stopped before the CA** (v2.251+), with a message on the order: an order whose CA account was deleted (it used to renew under another account, possibly at another CA), an order whose DNS provider is disabled, and a **Reuse key** order whose source certificate was deleted. Deleting a revoked certificate turns off the automatic renewal of its order
- **Threshold** (v2.249+): a threshold above two thirds of the certificate's life, that is a life shorter than 1.5 times the threshold, renews it in its last third instead of far too often
- **Timing** (v2.249+): validation and finalization poll up to the CA account's order timeout and honour `Retry-After`, instead of a fixed 20 and 30 seconds
- **No duplicate orders** (v2.249+): a successful renewal used to leave a second order on the schedule, so the orders doubled at each cycle; the renewed order now absorbs it, and the upgrade removes the leftovers (migration 121). A failed renewal removes the order it opened unless the CA may still complete it, and a status check keeps an issued order `issued`, on the schedule. Two orders for the same names that already renewed apart cannot be told from two wanted orders: both keep renewing, so delete the one you do not want

Since v2.249 a first name longer than 64 characters goes in the SAN alone, marked critical, instead of failing at finalization once the challenges had passed.

#### Changing the DNS provider of an order (3.8)

Since 3.8 ([#495](https://github.com/NeySlim/ultimate-ca-manager/issues/495)) a finished DNS-01 order can move to another DNS provider, or from **Manual (copy/paste records)** to an automatic provider, which lets it renew on its own (a manual DNS order cannot renew automatically). Its detail in **Client orders** offers **Change DNS provider**, and ticking several orders brings the same action to the selection bar. The next renewal, scheduled or **Renew Now**, publishes its TXT records through the new provider. The change clears the order's renewal failure count and last error, and is audited.

The change is refused:

- for an order still in progress: only an `issued`, `invalid` or `expired` order, or a `valid` one holding its certificate, can change (409); likewise while a renewal or finalization of it runs (409)
- for a proxy order, renewed by the client that placed it (409), and for an order opened by a renewal: change the order it renews (409)
- for an HTTP-01 or TLS-ALPN-01 order (400)
- for an unknown (404) or disabled (400) provider, and for a provider holding one TXT value per name when the order's names need two, as on a new request (400)

API: `PATCH /api/v2/acme/client/orders/<id>` with `{"dns_provider_id": <id>}` (`null` for manual DNS), or `POST /api/v2/acme/client/orders/bulk/dns-provider` with `{"ids": [...], "dns_provider_id": <id>}` for up to 100 orders. The bulk request checks each order and saves it on its own, and answers with the ids changed (`success`) and the others with their reason (`failed`). Both need `write:acme`.

#### Interrupted and stale orders (v2.251)

- An order the automatic validation left `processing`, because UCM restarted meanwhile, goes back to `pending` with a message, ready for **Verify**, about 15 minutes after its last activity: at startup, then through the `acme_order_recovery` scheduler task every 15 minutes. An order updated in the last 15 minutes is left alone, since another instance on the same database may be validating it
- An order the CA answers 404 or 410 for turns `invalid` at once, with the reason, instead of being polled until the timeout
- The TXT records of a DNS-01 order are removed once its automatic validation leaves it invalid or its finalization fails; an order left `pending` keeps them for **Verify**
- The renewal task removes the orders left `pending` for more than 7 days whose order at the CA has expired or whose expiry is unknown, with their TXT records, and audits each removal

Proxy orders are neither set back to `pending` nor removed: their client drives them.

#### DNS providers realigned on their API (v2.251)

Since v2.251 these drivers follow their provider's documented API, where they called endpoints, fields or pages it does not have, and a refusal the API reports fails the operation, where several of them reported success with the record still published.

| Provider | Credentials | Behaviour since v2.251 |
|----------|-------------|------------------------|
| Constellix | API key, secret key | v4 records endpoint (v1 paths before), every page read; a value is added to or removed from the name's single TXT record, disabled values staying disabled |
| Checkdomain | API token | every page of domains and records read; a value is removed by writing the zone's records back without it, as the API documents, leaving the SOA, the apex NS and the generated `www` copies to the server |
| Core Networks | Username, password | documented `/dnszones` endpoints and JSON login; one value deleted through `records/delete`, and a failed zone commit fails the operation |
| Hostinger | API token | documented `/api/dns/v1/zones` endpoints; a value is appended on creation, and the name's other TXT values, disabled ones included, are written back on deletion |
| Epik | API key | documented v2 host-records calls; the key goes in the `Authorization` header instead of the deprecated `SIGNATURE` query parameter |
| Mythic Beasts | API key, API secret | a value is deleted as the API lists it, and a deletion that removed nothing fails |
| RcodeZero | API token with zone read and write access | v2 API (v1 is deprecated except for its ACME calls): a token limited to the ACME permission is not enough. A second value rewrites the whole rrset, and `status: failed` fails even under HTTP 200 |
| Vultr | API key | every page of domains and records, following `meta.links.next` |
| Vercel | API token, optional team ID | every page of the v5 listing; a refused deletion fails; the team ID is needed for a domain owned by a team |
| Google Cloud DNS | Project ID, service account JSON | every page of managed zones; a failed read of the TXT records fails instead of reading as an absent record |
| Porkbun | API key, secret API key | a failed listing or deletion fails, the TTL is sent as an integer, and the API's warnings (such as a domain not delegated to Porkbun) are logged |
| Hurricane Electric | DDNS key of the TXT record | a clear the update endpoint does not confirm (`badauth` included) fails |
| FreeDNS | Username, password | a record missing after creation, still listed after deletion, or a record list that cannot be read fails |
| Namecheap | API user, API key, whitelisted client IP | the hosts and the mail setting (`EmailType`) are read and written back with the new value, and nothing is written when the read fails. Before, the XML namespace of the answers hid every host, so publishing a TXT record replaced every record of the zone with it |

#### Custom Command DNS provider (v2.205)

For DNS providers UCM ships no native driver for, the `custom_command` provider type runs **admin-configured local commands** to create and delete the DNS-01 TXT record: the escape hatch for any provider reachable from a script (e.g. a small wrapper around one of lego's drivers; lego itself exposes no record-level CLI, so a wrapper is required).

- Record details are passed through **environment variables**: `DOMAIN`, `RECORD_NAME`, `RECORD_VALUE`, `TTL`, and `ACTION` (`create` or `delete`)
- Commands run **without a shell** (argv split: no pipes, no expansion) and the binary must be an **absolute path** to an existing executable
- Hard timeout, 5–300 s (default 60), configurable per provider; command output is truncated in error reports
- Credentials: `create_command` (required), `delete_command`, `timeout_seconds`, `working_directory` (optional)
- The provider **Test** verifies the configured binaries exist and are executable

Example wrapper (`/usr/local/bin/ucm-dns-hook.sh`):

```sh
#!/bin/sh
# Called with ACTION=create|delete; record in $RECORD_NAME / $RECORD_VALUE
your-dns-cli txt "$ACTION" "$RECORD_NAME" "$RECORD_VALUE" --ttl "$TTL"
```

> **Security note:** a command provider executes local code as the UCM service account; configuring one requires the `write:acme` permission, and only absolute paths to existing executables are accepted.

### Local ACME (ACME Server)

For running your **own ACME server** with internal CAs:

| Tab | Description |
|-----|-------------|
| **Accounts** | The ACME client accounts registered with the server, the view the page opens on |
| **Orders** | Orders received by the local ACME server |
| **Domains** | Map domains to specific CAs for multi-CA issuance |
| **EAB credentials** | Create EAB credentials and require EAB for new accounts |
| **Devices** | The Apple devices allowed to obtain a certificate by attestation, and their settings (3.12) |
| **Server settings** | Server switch and default issuing CA, certificate profiles, renewal policy, challenge targets, CAA checking, dns-persist-01, terms of service, endpoints |
| **Issued certificates** | Certificates issued over ACME (the **History** group), paged and sorted by the server |

Since 2.243 the ACME server also finalizes orders whose CSR has the Windows shape (Basic Constraints `CA:FALSE` with a path length).

#### Alternate chains (v2.247)

When the issuing CA's path has [cross-certificates](CA-Management#cross-signed-ca-certificates-since-v2247), the certificate is downloaded with the default chain (the served cross-certificate, or the primary chain without one) and every other servable chain is offered as an RFC 8555 §7.4.2 alternate (`Link: <.../acme/cert/{order}/alt/{variant}>;rel="alternate"`). The alternate URLs apply the same account, ownership, order state and signature checks as the main one. Pick one with certbot:

```bash
certbot certonly --server https://ucm.example.com/acme/directory \
  --preferred-chain "Old Root CA" -d host.example.com
```

`--preferred-chain` matches the common name of the issuer of the topmost certificate in the chain. The ACME proxy does not relay the upstream CA's alternate chains.

### ACME Proxy Mode (v2.116+)

ACME Proxy lets internal clients request certificates from a **public CA** (Let's Encrypt, ZeroSSL, etc.) through UCM, without direct internet access. UCM acts as an intermediary, handling DNS-01 challenges and forwarding requests to the upstream CA.

#### When to Use Proxy Mode

- Internal clients have **no direct internet access**
- You want to **centralize** all certificate management through UCM
- You need to **audit** all certificate issuance through a single point
- Network policies **prohibit direct connections** to public CAs

#### Configuration

1. Navigate to **ACME** → **Client settings** → **ACME Proxy** section
2. Select the **Upstream CA account** among the accounts of **ACME → Upstream CAs**: it serves the default proxy path. The upstream (directory URL, credentials, EAB) lives on the CA account (since v2.185)
3. To give a CA account its own path, turn on **Expose via ACME proxy** on that account in **Upstream CAs** (see [Per-CA proxy endpoints](#per-ca-proxy-endpoints-v2185))
4. Click **Test Connection**, then register the upstream account if needed. Registering it from this page needs a contact e-mail (400 otherwise); only the automatic registration at the first proxied request goes without one, where the CA allows it

To stop a proxy endpoint, turn off **Expose via ACME proxy** on its CA account, or clear the account selected for the default path. The global "Enable ACME proxy" switch, which never stopped the proxy, was removed in 2.243.

#### Set up the proxy (3.11)

**Set up the proxy**, in the head of the ACME client views (and in the notice the **Client settings** view shows while no upstream account serves the proxy), sets up the ACME proxy in one dialog, **Set up the ACME proxy**. It needs write access to ACME. Each **Next** saves its step: what a step saved stays saved if you close the dialog, and reopening it resumes where it stood.

1. **DNS provider**: use an existing provider or add one (name, type and API credentials, as in **DNS providers**). A **Manual** provider writes no TXT record and cannot serve the proxy. **Next** saves the provider and tests it; a failed test offers **Fix** or **Continue anyway**.
2. **Domains**: the zones whose names your clients request certificates for, one per line or separated by commas, and **Allow wildcard certificates** (off by default for DuckDNS, Hurricane Electric and FreeDNS, which hold one TXT value per name). **Next** tests each new zone, then adds the zones that passed; a zone already served by another provider keeps it.
3. **Upstream CA account**: use an existing account or create one from a preset: **Let's Encrypt (production)**, **Let's Encrypt (staging)**, **ZeroSSL**, **Google Trust Services**, **HARICA** (from its token or directory URL) or another CA by its `https://` directory URL. The dialog reads the CA's directory to show its terms of service and whether it requires External Account Binding (EAB key ID and HMAC key, required for ZeroSSL, Google Trust Services and HARICA). Give a **Contact e-mail** on a public domain and a **Label**, and accept the terms. **Next** tests the CA, creates and registers the account, then makes it serve the proxy: the default path `/acme/proxy/directory` when no account serves it yet, otherwise a path of its own (see [Per-CA proxy endpoints](#per-ca-proxy-endpoints-v2185)).
4. **Clients**: the **Proxy directory URL** to give your clients (they must trust UCM's HTTPS certificate), and a **certbot**, **acme.sh** or **Traefik** configuration to copy, written for the first zone and the account's e-mail. The UCM proxy publishes the TXT record itself, so these configurations use a DNS hook that does nothing, and the Traefik one turns off its propagation check (see [Client configuration notes](#client-configuration-notes)). When UCM's own ACME server requires EAB, they carry placeholders for a credential of UCM's **EAB** view, not of the upstream CA.

**Finish** closes the dialog and opens **Client settings**. An account created for a CA you then changed in step 3 is named, with **Delete**.

#### Proxy Directory URL

Internal ACME clients should use the proxy directory endpoint:

```
https://your-ucm-server:8443/acme/proxy/directory
```

#### Per-CA proxy endpoints (v2.185)

Each external CA account can expose its own dedicated proxy path. Enable **Expose via ACME proxy** on the CA account and set a unique slug:

```
https://your-ucm-server:8443/acme/proxy/<slug>/directory
```

For example `.../acme/proxy/letsencrypt-staging/directory` and `.../acme/proxy/zerossl/directory` can be served in parallel, each forwarding to its own upstream with its own credentials. The legacy `/acme/proxy/directory` endpoint keeps working and targets the account selected in the proxy settings. Reserved slugs (`directory`, `new-order`, `acct`, `challenge`, …) are rejected to avoid route collisions.

#### Proxy hardening (v2.213)

- **`new-order` requires a kid** (RFC 8555 §6.2): jwk-signed new-orders are refused, every order is bound to its account's RFC 7638 thumbprint, and deactivated **and revoked** accounts are refused. ⚠️ **Upgrade note**: a *pending* proxy order created before v2.213 through a jwk-signed new-order becomes inaccessible and must be re-created; ACME automation self-heals on its next run; already-issued certificates are unaffected
- Resource access (authz, challenge, order, certificate) requires a **positive owner match**; challenge-to-order resolution has no approximate fallback and fails closed when the identifier cannot be determined
- An authorization the upstream CA already reports as valid (a pre-validated or onboarded domain, typically on an EAB-bound account) is passed through untouched, so the client goes straight to finalize (since v2.220); a pending authorization without a dns-01 challenge is still refused, since the proxy automates dns-01 only
- Proxied calls **cache the upstream directory, finalize URLs, challenge mappings and pool `Replay-Nonce` values**: fewer upstream round-trips per request; all caches are advisory (a miss falls back to the upstream)
- **The upstream is matched on its full origin** (3.11): an order, authorization or certificate URL must reach the upstream's host on the same effective port (443 when none is written); one naming another port is refused and logged with both ports. An explicit `:443` matches the same URL without it, for the proxy and for redirects of outbound requests, which keep their credentials within one origin. A redirect from https to http on a request to an upstream CA is refused (RFC 8555 §6.1)

#### Upstream fidelity (v2.252)

- **Upstream errors are relayed**: the CA's problem type, status, subproblems and `Retry-After` reach the client, revocation and certificate download included. An error that concerns the proxy's own upstream account comes as `serverInternal`
- **`profile`, `notBefore` and `notAfter` are passed upstream**; a profile the upstream CA does not offer is refused with `invalidProfile`. A retried request reuses a pending order only when it carries the same dates, profile and `replaces`
- **A TXT record the DNS provider refuses** turns the order invalid without any upstream request, and its other challenges are not submitted; the TXT records of invalid or deactivated orders are removed
- **The CSR must name exactly the order's identifiers**, in its CN or SAN: otherwise finalize answers `badCSR` without calling the upstream CA (RFC 8555 §7.4)
- **`Link: rel="index"`** is set on every proxy response but the directory, problems included (RFC 8555 §7.1). A successful revocation answers 200 with no body and no media type (§7.6), on the proxy and the ACME server
- **The challenge is read through its authorization**, never with a POST-as-GET that could start the validation upstream (RFC 8555 §7.5.1); a challenge none of the requesting account's orders lists answers 404
- **`keyChange` is not advertised** in the proxy directory, which refuses it
- Upstream requests carry a UCM `User-Agent`, and the `Retry-After` of orders, authorizations and finalizations is relayed (RFC 8555 §6.1)
- **renewalInfo is relayed** (RFC 9773): for a certificate obtained through the proxy, the client gets the upstream CA's window and its `Retry-After`, so an upstream revocation or incident brings the renewal forward. The answer is cached for its `Retry-After`, at least 60 seconds and at most one hour. The local window is served when the upstream directory announces no renewalInfo, gives no usable answer, or the certificate is revoked here
- **An unknown URL or method under `/acme/`**, on the proxy and the ACME server, gets an `application/problem+json` document of type `urn:ietf:params:acme:error:malformed` with `Link: rel="index"` to the directory: 404, or 405 with `Allow` when another method is served there (RFC 8555 §6.3, §7.1)

#### Failed challenge submission (v2.252)

Once the TXT record is published, the proxy submits the challenge to the upstream CA. When that request fails:

- **A 4xx answer or a connection timeout** is a refusal: the order turns invalid with the upstream error.
- **A read timeout, a 5xx or another error** may hide a request the CA received. The proxy then reads the upstream authorization. A challenge shown as processing, valid or invalid, or an authorization valid or invalid, counts as submitted. Otherwise the order turns invalid with the upstream error.
- **A local failure is final** (RFC 8555 §7.1.6): the order, its authorizations and its challenges read invalid, even when the upstream CA validates them later. Finalize answers `orderNotReady` without an upstream call.
- **Retry**: the client's next order on the same names is validated again. When the upstream CA already validated the authorization, the new order reuses it and is `ready` at once, with no new validation.
- **TXT records** of the failed order are removed, unless another pending order shares the authorization. The record of a challenge submitted, or whose submission is in flight or unconfirmed, goes two minutes later, since the CA may still read it. If a service stop lost that deletion, it runs at the next read of the order. Since v2.252 the `acme_order_recovery` task, every 15 minutes, also deletes it when no client reads the order again, unless another pending order still needs the value.
- **badNonce**: an upstream `badNonce` answer is retried up to three times with the nonce it carries, by the proxy and by the ACME client (RFC 8555 §6.5).

#### Authorization deactivation (v2.246)

A client can deactivate an authorization (RFC 8555 §7.5.2), as lego does after a failed validation, on the native server and through the proxy. The proxy deactivates the upstream authorization only when no other pending order shares it; otherwise only the requesting client's order sees it deactivated. Either way a pending order becomes invalid. An order the upstream CA already issued stays valid with its certificate, since valid is final (RFC 8555 §7.1.6).

#### DNS UPDATE listener (v2.246)

Standard DNS-01 solvers that speak RFC 2136 (cert-manager `rfc2136`, lego, certbot, acme.sh, win-acme, Posh-ACME) can answer their challenge by sending a TSIG-signed DNS UPDATE to UCM, with no DNS API token of their own. UCM checks the TXT value against the client's pending proxy order and publishes the record itself through its DNS provider (ACME → Domains); the update only proves the client holds the right value.

- **Off by default.** Enable it with `UCM_DNS_UPDATE_PORT=8053`, or the **DNS UPDATE listener port** of **ACME → Client settings** (`dns_update_port`), and restart. UDP and TCP on the same port, 1024 to 65535; map port 53 to it with a firewall redirect, `-p 53:8053/udp -p 53:8053/tcp` in Docker, or `dnsUpdate.enabled=true` in the Helm chart
- **Keys per proxy account.** Create a TSIG key (`hmac-sha256` by default) on the CA account (**ACME → Upstream CAs**, **DNS UPDATE keys (RFC 2136)**); the secret is shown once. A key can be linked to an EAB credential, and then works only for orders of the ACME account registered with it
- **Internal network only.** The listener answers unsigned SOA queries for pending names: bind it to an internal address with `UCM_DNS_UPDATE_HOST` and a firewall

Details: [Admin Guide, DNS UPDATE listener](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/ADMIN_GUIDE.md#acme-proxy-dns-update-listener-rfc-2136), per-client settings in [acme-proxy-dns-update.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/integrations/acme-proxy-dns-update.md), and clients without DNS access in [acme-proxy-clients.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/integrations/acme-proxy-clients.md).

#### Example: certbot via proxy

```bash
# Request a certificate through UCM proxy
certbot certonly \
  --server https://your-ucm-server:8443/acme/proxy/directory \
  --preferred-challenges dns \
  -d example.com
```

#### Local server order management (v2.217)

The built-in ACME server's orders have their own view (**ACME → Orders**, under the local ACME group): status filter, per-order delete, and a purge action. A scheduled task also purges expired non-issued orders (with their authorizations and challenges) every 6 hours; orders that reached `valid` are kept as history. Retrying clients get their still-pending order back on the proxy instead of opening a new upstream order each time, and once an authorization is validated the unused sibling challenges are deprovisioned (RFC 8555 §7.1.6), so clients like Caddy only see the validated challenge.

Since v2.218 the purge (scheduled and button) also removes leftover pending sibling challenges of authorizations that were validated before 2.217, cleaning up pre-existing data. The client orders have their own view, **ACME → Client orders**, with a count, chips by state and the same presentation as the server's orders.

#### Local account e-mail (v2.218)

The contact e-mail of a local ACME account can be edited from its detail in the inspector (**ACME → Accounts**). Per RFC 8555 the `contact` field belongs to the ACME client, so the client's next account update may overwrite a server-side edit; the form spells that caveat out. The value is not validated on input ("tag only" contacts are fine): invalid addresses are simply skipped at e-mail send time.

#### Client configuration notes

Through the proxy, a client only has to fetch the authorization, answer the dns-01 challenge, poll and finalize: UCM publishes the TXT record with its DNS provider as soon as the authorization is fetched, waits for propagation and triggers the upstream validation itself. Two consequences for the client side:

- **Client propagation pre-checks pass as-is since v2.217**: the proxy also publishes the TXT values computed with each client's account key, so lego/Traefik/Caddy find the value they expect. Since v2.252 it no longer does so on DuckDNS, Hurricane Electric and FreeDNS, whose single value must stay the one the CA validates: disable the client pre-check for domains served by these providers. On earlier versions (or with very slow DNS TTLs) disable the client-side check: the value it computes derives from *its* account key, while the upstream CA validates the one derived from UCM's upstream account.
- **Use a DNS provider that does nothing.** Interactive providers that wait for a keypress (lego's `manual`, used by Traefik) fail immediately without a terminal.

Traefik example (`exec` provider with a script that just exits 0, `EXEC_PATH=/bin/true` when it exists in the image):

```yaml
certificatesResolvers:
  ucm-proxy:
    acme:
      email: admin@example.com
      storage: /data/ucm-proxy-acme.json
      caServer: "https://your-ucm-server:8443/acme/proxy/directory"
      dnsChallenge:
        provider: exec
        propagation:
          disableChecks: true
```

certbot works with `--manual` (press Enter when prompted, the record is already there) or non-interactively with `--manual --manual-auth-hook /bin/true`. acme.sh works as is.

Orders placed through the proxy appear in **Client orders** for tracking only: the client answers the challenges, finalizes with its own key and downloads the certificate, so Verify / Finalize / Renew are not offered for them (v2.216). An order whose challenge failed turns invalid (see [Failed challenge submission](#failed-challenge-submission-v2252)): re-run the client, whose new order is validated again.

#### How It Works

1. Internal client sends ACME requests to UCM's proxy directory
2. UCM rewrites all upstream URLs to route through the proxy
3. DNS-01 challenges are handled by UCM using configured DNS providers
4. Certificate is issued by the upstream CA and returned to the client
5. All operations are logged in UCM's audit trail

> **Note:** The upstream EAB is stored on the selected CA account (**Upstream CAs**) and authenticates UCM with the upstream CA. Whether your internal clients must present EAB to the proxy follows UCM's own EAB requirement (**EAB credentials** view), which the proxy directory advertises as `externalAccountRequired`.

> **Important:** Proxy mode requires at least one DNS provider configured in UCM for challenge resolution.

#### Pruning replaced certificates (v2.206)

Renewals through the proxy import a new certificate on every cycle, so the inventory accumulates superseded copies. The opt-in setting `acme.proxy.prune_replaced_certificates` (UI toggle in the ACME Proxy section) changes that: when a proxy order finalizes, certificates previously imported by proxy orders for the **exact same set of domains** are deleted.

- **Revoked** certificates are always kept
- Certificates **not issued through the proxy** are never touched
- **Off by default**

(The proxy never stores the client's private key in the first place: keys stay client-side by design of ACME CSRs.)

#### Proxy API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v2/acme/client/proxy/register` | Register proxy account with upstream CA |
| POST | `/api/v2/acme/client/proxy/unregister` | Unregister proxy account |
| GET | `/acme/proxy/directory` | Proxy ACME directory |
| GET/HEAD | `/acme/proxy/new-nonce` | Get new nonce from upstream |
| POST | `/acme/proxy/new-account` | Create account via proxy |
| POST | `/acme/proxy/new-order` | Create order via proxy |

---

### Orders held for approval (3.0)

When a policy that requires approval covers the order's CA or names, finalize answers 200 with the order in `processing` and a `Retry-After` of 300 seconds (RFC 8555 §7.4). The order stays `processing` while the request waits in **Approvals** (see [Approval Workflows](Approval-Workflows)); a second finalize gets `orderNotReady`. Once approved the order becomes `valid` with its certificate; once rejected or expired it becomes `invalid` with an `unauthorized` error. A renewal can be let through: see [Renewals without approval](#renewals-without-approval-312). In 2.x such a policy did not hold ACME orders: before upgrading, review its scope and check that your clients poll the order.

### Renewals without approval (3.12)

A policy that requires approval holds every order, renewals included, so a client that renews by itself waits for an approver each time. Since 3.12 ([#514](https://github.com/NeySlim/ultimate-ca-manager/issues/514)) **Don't require approval for ACME renewals**, under **Require approval before issuance** in the policy form, lets a renewal near its end through. It is off by default and on existing policies.

An order passes when the newest certificate the local ACME server issued to the **same account**, for the **same names**, under the **same issuing CA and ACME profile** (with the same template), meets all of these:

- the account is active, and the certificate is valid, not revoked and not on hold;
- it is in the last third of its lifetime or in the renewal window UCM announces for it ([ARI](#renewal-information-ari-rfc-9773-v2170)), whichever starts first: from about 32 days before the end of a 90-day certificate;
- neither its order nor the new one asks for dates (`notBefore`, `notAfter`), as cert-manager does with a `duration`;
- the CSR asks for the same subject as the previous one, the common name (CN) aside, and for no added key usage, extended key usage, TLS feature or `ocspNoCheck`. The key may change;
- it has not let another order through yet: one certificate exempts one renewal.

Everything else still waits: a first certificate, a changed list of names, a client that renews too early, a renewal after the certificate expired, or an order whose previous certificate UCM can no longer verify because it or its order was deleted.

- Every matching policy that holds issuance must have the option. A policy that also governs **Renewal** always holds the order, and the form then disables the option.
- The rules of the policies (validity, key types, names) still apply.
- Requests already waiting are not released: decide them in **Approvals**.
- Backups do not carry the orders of the ACME server: on a server rebuilt from a backup, the first renewal of each certificate waits.
- The option covers the local ACME server only. EST, SCEP and WSTEP requests are held as before, and so is every order of an [attested device](#apple-device-attestation-312).

**Why an order still waits.** The application log says it: search for `not exempt from approval as a renewal`. The line names the order, the previous certificate when there is one and, for a renewal that comes too early, the date from which it is exempt. Each certificate issued this way is audited as `acme.order.approval_waived`, with the policy, the previous certificate and the new one.

**Traefik** does not read the lifetime of the certificate to choose when to renew: it assumes 90 days and renews 30 days before the end. For certificates of another lifetime, set `certificatesDuration` (in hours) on the resolver. For 30 days:

```yaml
certificatesResolvers:
  ucm:
    acme:
      caServer: "https://your-ucm-server:8443/acme/directory"
      certificatesDuration: 720
```

Traefik then renews 10 days before the end, inside the window. At its default it orders a new 30-day certificate at every daily check, and each order placed before the window waits for approval.

### Failed finalize (3.0)

Finalize follows RFC 8555 §7.1.6 and §7.4:

- **A failure on the server** once the order is `processing` (issuing CA offline or outside its signing window, signing key unavailable, CAA lookup error) leaves the order `invalid` with a `serverInternal` error. The client places a new order, which reuses its valid authorizations. 2.x put the order back to `ready`
- **A CSR refused for itself** (identifiers, policy, subject already taken) answers `badCSR` and leaves the order `ready`, so the client can finalize again with an amended CSR
- **A requested window longer than a policy allows** answers `malformed`, a profile withdrawn since the order `invalidProfile`, and a template or policy refusing the identifier types or their number `rejectedIdentifier`; these leave the order `invalid`. A DNS name carried by the CN alone counts in that number
- **An issuing CA without a private key** (a domain mapping or the default issuing CA) refuses the order as a server error, and nothing is issued; UCM no longer falls back to another CA

### Revocation at the client's CA (3.0)

Revoking a certificate obtained by the ACME client (in the interface or the API, alone, in bulk, after an approval, as a user certificate, with its mTLS enrolment or user, or as the related member of a pair) also revokes it at the ACME CA that issued it (RFC 8555 §7.6), with reason 1, 3, 4, 5 or 9 when the local reason is one of these. A revocation the CA does not confirm is sent again by the scheduler until it does, and the answer says when it stayed local (`acme_local_only`); a hold stays in UCM, ACME having none. 2.x revoked such a certificate in UCM only: keep the network access and the ACME account the certificate was ordered with.

## Multi-CA Support

### Overview

UCM supports issuing certificates from **multiple CAs** based on the requested domain. This allows you to use different CAs (root or intermediate) for different parts of your infrastructure.

### CA Resolution Order

When a certificate is requested, UCM determines which CA signs it:

1. **Local Domain Mapping**: check `acme_local_domains` for a domain → CA mapping
2. **DNS Domain Mapping**: check `acme_domains` for a domain-specific `issuing_ca_id`
3. **Global Default**: use the default CA configured in ACME server settings
4. **First Available**: fall back to the first CA with a private key

### Configuring Local Domain Mappings

1. Navigate to **ACME** → **Domains** (local ACME group)
2. Click **Add Domain** in the page head
3. Enter the domain (e.g., `example.com`): subdomains are matched automatically
4. Select the **Issuing CA**: only CAs with private keys are shown
5. Optionally enable **Auto-Approve** for automatic certificate issuance

> **Note:** Both root CAs and intermediate CAs can sign certificates, as long as they have a private key.

A domain can be registered as `example.com` or `*.example.com`; both spellings name the same zone at every level, the most specific entry decides, and registering the second spelling of a zone that already has one is refused (since v2.230). A mapping is refused for a CA that cannot sign (offline, revoked, without key...).

When a client reuses a valid authorization of the same account, the new authorization records only the challenges the client really completed, with their original date, and keeps the original expiry (since v2.224). The account's **Orders** tab names the validated challenge per identifier, the attempted one when validation failed, and N/A for an order never answered.

### Example Setup

| Domain | Issuing CA | Notes |
|--------|-----------|-------|
| `internal.corp.com` | Corp Root CA | Internal services |
| `dev.corp.com` | Dev Intermediate CA | Development environment |
| `iot.corp.com` | IoT Root CA | IoT devices |
| `local` | Lab Root CA | Bare private TLD (since v2.212), covers all `*.local` subdomains |

> Bare private TLDs (e.g. `local`, `internal`, `lan`) can be registered directly (since v2.212); they cover all their subdomains through the existing parent matching.

---

## Apple Device Attestation (3.12)

**ACME → Devices** issues certificates to Apple devices that prove, by an attestation of Apple, which device holds the key ([#515](https://github.com/NeySlim/ultimate-ca-manager/issues/515)). It uses the `device-attest-01` challenge of [draft-ietf-acme-device-attest](https://datatracker.ietf.org/doc/draft-ietf-acme-device-attest/), still an IETF draft. Only Apple attestations are accepted. The service is off by default.

### Set it up

1. In **ACME → Devices**, open **Settings** and choose the **Issuing CA**. A CA in CA/Browser Forum mode is refused, since it issues TLS server certificates only. If the CA later becomes unable to sign, device orders are refused: no other CA takes over.
2. Choose an **ACME profile** if 90 days of client authentication do not suit. The template of the profile must allow client authentication. The **Default profile** of the ACME server does not apply to devices.
3. Add the devices with **Add a device**, or **Import a CSV**:
   - **Serial number or UDID**, exactly as the device shows it, case included. It cannot be changed afterwards.
   - **Name**: the common name (CN) of its certificates, whatever its request says. 64 bytes at most in UTF-8, where an accented letter takes two.
   - **DNS names (SAN)** and **Email addresses (SAN)**, optional, 20 of each at most.
4. Tick **Enroll Apple devices by attestation** and save. The local ACME server must be enabled too.
5. Put the values below in the MDM profile and deploy it.

The CSV file is UTF-8, 1 MB and 5000 devices at most. Its first line names the columns; several names in a cell are separated by spaces. A device already listed is left as it is.

```csv
identifier,name,san_email,san_dns
C02EXAMPLE01,jane-macbook,jane@example.com,
C02EXAMPLE02,front-desk-ipad,,desk1.example.com desk2.example.com
```

### Values for the MDM profile

The ACME certificate payload (`com.apple.security.acme`) takes these values, also shown under **Values for the Apple profile** in the settings:

| Key | Value |
|-----|-------|
| `DirectoryURL` | The **Device directory URL** shown in the tab: `https://your-ucm-server:8443/acme/device/directory` (https is required) |
| `ClientIdentifier` | The serial number or UDID of the device, as in the list |
| `KeyType` | `ECSECPrimeRandom` |
| `KeySize` | `256` or `384` |
| `HardwareBound` | `true` |
| `Attest` | `true` |
| `Subject` | Required by Apple, ignored by UCM, which uses the name of the list |
| `SubjectAltName` | Leave it out |

The device must reach that address and trust the TLS certificate of UCM: put its root CA in the same profile. If the ACME server is reached under another name, set the public URL of ACME.

### A directory of its own

Apple's payload cannot send an external account binding, so devices use their own address, `/acme/device/directory`, which asks for none. The ordinary directory keeps its EAB requirement.

- An account opened there orders device certificates only: no DNS name, no IP address, no pre-authorization, no use of the ACME proxy. An account of the ordinary directory never orders a device certificate.
- An account holds 10 open orders at most (`rateLimited` beyond). The ACME purge, every 6 hours, deletes the expired orders that issued nothing, then the device accounts older than a day left without any order.
- While the service is off, the device directory answers `503`. In [High Availability](High-Availability#updating-a-cluster-to-312) it cannot be turned on, and answers `503`, while a running node is older than 3.12.

### What is checked, and what is issued

- The attestation chains to the Apple Enterprise Attestation Root CA, embedded in UCM, answers the challenge of this order, and names the serial number or UDID ordered.
- The device is on the list and enabled, once its attestation is verified and again when the certificate is issued. A device missing from the list learns it only after its attestation; the refusal and its number are in the audit log.
- The certificate carries the attested key and the names of the list, nothing else of the request. A name the request asks for that is neither the identifier of the device nor a name of its entry refuses it.
- A device whose attestation holds neither serial number nor UDID, which Apple omits under User Enrollment, is refused.
- Approval policies apply, renewals included. The approver sees the **Names set by UCM**. If the entry changes between the request and its approval, the order is refused and the device orders again.

### Remove or disable a device

**Disable** or **Remove the device** refuses its new orders and the ones still open. Its certificates stay valid: the removal lists them and offers **Revoke these certificates too**. A device may hold several certificates at once, so **Revoke old certificate after renewal** does not apply to them.

A backup carries the list and the settings. A restore puts the devices back as the archive holds them, one disabled or removed since included: check the list after restoring an older archive.

### What UCM keeps

- Of the attestation: the SHA-256 fingerprint of the attested key and the format, with the order. The rest is neither stored nor logged.
- The serial number or UDID stays in the order and its authorization (purged after the order expires, 7 days, when nothing was issued; otherwise until the order or its account is deleted), in the approval request if any, and in the audit log for its [retention](Audit-Logs#log-retention), without limit by default. Removing the device erases none of them.
- It stays out of the certificate unless **Put the serial number or UDID in the certificate** is ticked: every server the device signs in to can then read it.

API: see [Attested devices](API-Reference#attested-devices-since-312).

---

## Configuration

### Enable ACME Server

1. **Navigate to ACME** → **Server settings**, section **Local ACME Server**
2. **Enable ACME**
   ```
   ☑ Enable Local ACME Server
   Directory URL: https://your-ucm:8443/acme/directory
   ```
3. **Configure Defaults**
   - **Default Issuing CA** for ACME certificates (it must be able to sign: certificate present, private key present, online, not revoked). Deleting the CA this setting names is refused (409) until another CA, or none, is chosen

Orders and authorizations expire 7 days after creation. Apart from the issuance limits of an [EAB credential](#external-account-binding-eab) (since 3.8) and the 10 open orders of a [device account](#apple-device-attestation-312) (3.12), there is no ACME-specific rate limit: the global per-IP limiter allows 250 requests per minute on `/acme/` by default (`RATE_LIMIT_PROTOCOL_RPM` / 2), and private, loopback and link-local client addresses are exempt unless `RATE_LIMIT_TRUST_LAN=false`.

While the ACME server is switched off, every endpoint of the local server under `/acme` answers **503** (the ACME proxy under `/acme/proxy` is not affected) (since v2.230; before, the switch changed nothing at the endpoints). The TLS certificate selector of the public ACME endpoint lists every certificate (since v2.233).

### Auto-Supersede on Renewal (v2.110)

When enabled, UCM automatically revokes previous certificates with reason `superseded` when a new certificate is issued for the same ACME account and identifiers (domains). This keeps your certificate inventory clean during automated renewals.

- **Setting**: **Revoke old certificate after renewal**, in the **Renewal Policy** section of **ACME → Server settings**
- **Behavior**: After a new certificate is finalized, UCM finds all previous orders for the same account + domains and revokes their certificates
- **Revocation reason**: `superseded` (RFC 5280)
- **Attested devices** (3.12): their certificates are never revoked this way, since a device may hold several at once
- **Non-blocking**: Errors during supersede are logged as warnings and never fail the new certificate issuance

The same setting (`revoke_on_renewal`) applies to [ACME client renewals](#order-renewal-v2249), which also revoke the replaced certificate at its CA. Since v2.251 that CA is told the local reason of a certificate revoked here when it is keyCompromise, affiliationChanged, superseded or cessationOfOperation, superseded for a certificate simply renewed, and no reason otherwise. A revocation the CA refuses or never receives is retried by the renewal task until the certificate expires, each failure emitting the `acme_order.revocation_failed` webhook event.

### Certificate Profiles

UCM implements the [ACME Profiles Extension](https://datatracker.ietf.org/doc/draft-ietf-acme-profiles/) (`draft-ietf-acme-profiles`, also deployed by Let's Encrypt). A **profile** is a named issuance policy: the server advertises the profiles it offers, and a client picks one when placing an order.

**Configure** in **ACME → Server settings → Certificate profiles**. Each profile has:

| Field | Meaning |
|-------|---------|
| **Name** | The identifier a client sends in `profile` (letters, digits, dot, dash, underscore) |
| **Description** | Human-readable text shown to clients in the directory |
| **Validity (days)** | Lifetime of certificates issued under this profile: at least one day, ending before 9999-12-31T23:59:59Z (at most 3650 days before 3.9); since v2.252 also the longest window an order may request with `notBefore`/`notAfter` |
| **Digest** | Signature digest: `sha256`, `sha384` or `sha512` |
| **Template** | Optional certificate template whose key usage and extended key usage govern certificates issued under the profile (since v2.221); a template without expiry cannot be chosen (3.9) |

Since v2.217 a **default signing digest** (same section) applies to orders that select no profile, and to profiles that omit their own digest; the default stays `sha256`.

**Opt-in.** With no profiles configured, the directory advertises none and issuance keeps its previous defaults (90 days, SHA-256): existing clients are unaffected.

Once configured, the directory advertises them:

```json
{
  "meta": {
    "profiles": {
      "default": "90-day server certificate",
      "shortlived": "7-day certificate"
    }
  }
}
```

A client selects one in newOrder:

```json
{
  "identifiers": [{"type": "dns", "value": "www.example.com"}],
  "profile": "shortlived"
}
```

The chosen profile is echoed on the order object and drives the issued certificate's validity, digest and, when a template is bound, key usage and extended key usage.

**Requested dates (v2.252).** An order may carry `notBefore` and `notAfter` (cert-manager with a `duration`, lego `--not-after`). The certificate is issued with exactly those dates, or the newOrder is refused as `malformed`: a window longer than the profile's validity (15 minutes of clock skew aside), outside the issuing CA's validity, already past or unreadable. A window a policy forbids is refused at finalize as `badCSR`. Without them the profile's validity applies. Every order object (newOrder, read, finalize) carries `replaces`, `profile` and the requested dates (RFC 9773 §5). Requesting a profile the server does not advertise is rejected with `urn:ietf:params:acme:error:invalidProfile`; omitting `profile` keeps the default behaviour.

**Default profile (since v2.236).** Most clients (certbot, acme.sh, Traefik, cert-manager) request no profile. Pick one in **Default profile** (same section) and those orders get it: the server assigns it when the order is created and shows it in the order object, so a later change of default does not move orders already placed. With no default, they keep the historical 90 days and the default digest. Removing a profile also clears it as the default. An order whose profile was withdrawn before finalize is refused with `invalidProfile` rather than issued with the historical defaults.

**Binding a template.** An ACME order carries no template of its own, so without a binding an ACME client always gets the server certificate defaults (`digitalSignature` plus `keyEncipherment` on RSA keys, `serverAuth`). Binding a template to a profile, as a SCEP profile does, makes the template's key usage and extended key usage govern every certificate issued under that profile: a client-authentication template yields `clientAuth` only, a stricter TLS template can drop `keyEncipherment` even for RSA keys. Validity and digest stay those of the profile, the client still generates its own key, and the issued certificate records the template link and its divergences from the template defaults. CA templates and templates carrying OCSP signing, timestamping, any-purpose or smartcard logon EKUs cannot be bound. Since v2.221, `keyEncipherment` is in any case never asserted on an EC key, template or not.

> **Note:** the extension is an IETF draft, not yet a published RFC. It is supported by Boulder/Pebble and by clients including Certbot, Lego, Caddy and acme.sh.

### ACME Directory URL

```
https://your-ucm-server:8443/acme/directory
```

This is the URL you'll use with ACME clients.

---

## Usage with Certbot

### Initial Setup

```bash
# Install certbot
sudo apt install certbot  # Debian/Ubuntu
sudo dnf install certbot  # RHEL/Rocky/Alma

# Set your UCM ACME directory
export ACME_DIR="https://ucm.example.com:8443/acme/directory"
```

### HTTP-01 Challenge

```bash
# Request a certificate (RSA key, default)
sudo certbot certonly \
  --standalone \
  --server $ACME_DIR \
  --preferred-challenges http \
  -d example.com \
  -d www.example.com \
  --email admin@example.com \
  --agree-tos \
  --no-eff-email

# Request with ECDSA key
sudo certbot certonly \
  --standalone \
  --server $ACME_DIR \
  --preferred-challenges http \
  --key-type ecdsa \
  --elliptic-curve secp256r1 \
  -d example.com \
  --email admin@example.com \
  --agree-tos
```

### DNS-01 Challenge (Wildcard)

```bash
# For wildcard certificates
sudo certbot certonly \
  --manual \
  --server $ACME_DIR \
  --preferred-challenges dns \
  -d "*.example.com" \
  -d example.com \
  --email admin@example.com \
  --agree-tos
```

### Using a Custom CA with EAB

```bash
# Register with ZeroSSL (requires EAB)
certbot register \
  --server 'https://acme.zerossl.com/v2/DV90' \
  --eab-kid 'your-key-id' \
  --eab-hmac-key 'your-hmac-key' \
  --agree-tos --email admin@example.com

# Register with HARICA (requires EAB)
certbot register \
  --server 'https://acme-v02.harica.gr/acme/TOKEN/directory' \
  --eab-kid 'your-key-id' \
  --eab-hmac-key 'your-hmac-key' \
  --agree-tos --email admin@example.com

# Then request certificate with ECDSA
certbot certonly \
  --server 'https://acme.zerossl.com/v2/DV90' \
  --standalone --key-type ecdsa \
  -d example.com
```

### Auto-Renewal

```bash
# Test renewal
sudo certbot renew --dry-run --server $ACME_DIR

# Setup cron for auto-renewal
sudo crontab -e
# Add: 0 2 * * * /usr/bin/certbot renew --quiet --server https://ucm.example.com:8443/acme/directory
```

---

## Usage with acme.sh

### Installation

```bash
curl https://get.acme.sh | sh
source ~/.bashrc
```

### Request Certificate

```bash
# Set ACME server
export ACME_SERVER="https://ucm.example.com:8443/acme/directory"

# HTTP-01 validation (RSA key)
acme.sh --issue \
  --server $ACME_SERVER \
  -d example.com \
  -w /var/www/html

# HTTP-01 with ECDSA P-256 key
acme.sh --issue \
  --server $ACME_SERVER \
  --keylength ec-256 \
  -d example.com \
  -w /var/www/html

# DNS-01 validation (example with Cloudflare)
export CF_Token="your-cloudflare-token"
export CF_Account_ID="your-account-id"

acme.sh --issue \
  --server $ACME_SERVER \
  --dns dns_cf \
  -d example.com \
  -d "*.example.com"
```

### Using a Custom CA with EAB

```bash
# Register with HARICA using EAB + ECDSA
acme.sh --issue \
  --server 'https://acme-v02.harica.gr/acme/TOKEN/directory' \
  --eab-kid 'your-key-id' \
  --eab-hmac-key 'your-hmac-key' \
  --keylength ec-256 \
  -d example.com --standalone

# Register with ZeroSSL using EAB
acme.sh --issue \
  --server 'https://acme.zerossl.com/v2/DV90' \
  --eab-kid 'your-key-id' \
  --eab-hmac-key 'your-hmac-key' \
  -d example.com --standalone
```

### Auto-Renewal

```bash
# acme.sh sets up auto-renewal automatically
# Check with:
acme.sh --cron --server $ACME_SERVER
```

---

## Account Management

### View ACME Accounts

Navigate to: **ACME** → **Accounts** (the view the page opens on)

The list shows chips by state, then for each account its contact, creation date, state and number of orders; it sorts from its headers and is paged by the server (`page`, `per_page`, `sort_by`, total in `meta`, 100 accounts per page by default). An account opens in the inspector on **Account**, **Orders** and **Challenges**, with **Disable the account…** (final, RFC 8555 §7.3.6) and **Delete**.

A local account is refused only for an e-mail another account already uses, compared whole and ignoring case.

### Deactivate Account

```bash
# With certbot
certbot unregister --server $ACME_DIR

# Account remains in UCM but is marked inactive
```

---

## Certificate Orders

### View Orders

**ACME** → **Orders** shows:
- Domain(s) requested
- Status (pending, processing, valid, invalid)
- Challenge type
- Created/expires dates

An order past its expiry, or one whose valid authorization has expired, can no longer be finalized: finalize answers 403 `orderNotReady` and the order becomes invalid (v2.252).

**ACME** → **Client orders** lists the client's orders. Since v2.251 it shows each order's renewal failures and last error, and no longer stops at the 100 newest: the API pages the orders (`page`, `per_page`, 100 per page at most) and the page loads them all, four pages at a time, up to 5,000. A page answered 429 is retried after its `Retry-After`, and a page still missing leaves the orders already loaded with a notice saying the list is partial.

### Order Lifecycle

```
1. New Order     → Client requests certificate
2. Pending       → Awaiting challenge validation
3. Processing    → UCM validates challenges
4. Valid         → Certificate issued
5. (or Invalid)  → Challenge failed
```

---

## Troubleshooting

### Certificate Request Failed

**Check order status in UCM:**
- Go to **ACME** → **Orders** (or **Client orders** for the client)
- Find your order
- Check challenge status

**Common issues:**

1. **HTTP-01 challenge fails**
   ```
   - Ensure port 80 is accessible
   - Check firewall rules
   - Verify domain points to your server
   ```

2. **DNS-01 challenge fails**
   ```
   - Verify TXT record was created
   - Wait for DNS propagation (up to 5 minutes)
   - Check DNS with: dig _acme-challenge.example.com TXT
   ```

3. **Rate limiting (HTTP 429)**
   ```
   - The global per-IP limiter allows 250 requests/minute on /acme/ by default
   - LAN clients are exempt unless RATE_LIMIT_TRUST_LAN=false
   - Raise RATE_LIMIT_PROTOCOL_RPM in /etc/ucm/ucm.env if needed
   - A rateLimited problem naming the external account binding is an
     EAB issuance limit (since 3.8): see its use in ACME → EAB credentials
   ```

### Debug Mode

```bash
# Certbot verbose mode
sudo certbot certonly --server $ACME_DIR --verbose

# acme.sh debug mode
acme.sh --issue --server $ACME_SERVER -d example.com --debug 2
```

---

## Security Considerations

### HTTPS Required

- ACME server MUST use HTTPS
- Self-signed UCM certificates may need CA import:

```bash
# Import UCM CA certificate
sudo cp ucm-ca.pem /usr/local/share/ca-certificates/ucm-ca.crt
sudo update-ca-certificates

# Or with certbot --no-verify-ssl (NOT recommended for production)
```

### Account Authentication

- ACME accounts are authenticated via key pairs
- Private keys stored client-side
- UCM stores public keys only

### Challenge Security

- HTTP-01: Validates domain ownership via web server
- DNS-01: Validates domain ownership via DNS
- Both prevent unauthorized certificate issuance

### CSR Validation at Finalize (since v2.204)

The CSR submitted at finalize is checked against the identifiers the order actually validated: every SAN entry **and** the CSR subject:

- Each SAN `dNSName` / `iPAddress` must be a validated order identifier; any other general-name type (`rfc822Name`, `otherName`/UPN, URI, …) is refused outright, since no ACME challenge can prove control of those identities
- Every subject `commonName` (not just the first) must be a validated order identifier, and any `emailAddress` attribute in the subject is refused
- Violations answer `badCSR` and leave the order `ready` for an amended CSR (3.0; 2.x made the order `invalid`)

---

## API Endpoints

### ACME Directory (RFC 8555)

```
GET /acme/directory
```

Returns ACME directory with endpoints for:
- newAccount
- newOrder  
- newNonce
- revokeCert

`meta.caaIdentities` lists the CAA identifiers configured for the server, the same list finalize checks CAA against (v2.252). `newNonce` answers 200 to HEAD and 204 to GET, with `Link: rel="index"`; the 6-hourly ACME purge deletes expired and consumed nonces.

**revokeCert.** The account that ordered a certificate may revoke it, and since v2.252 so may an account that holds valid authorizations for all its identifiers, as RFC 8555 §7.6 requires; an authorization granted by auto-approval does not count. A request signed by the certificate's own key is accepted as well.

### Example Response

```json
{
  "newAccount": "https://ucm.example.com:8443/acme/new-account",
  "newOrder": "https://ucm.example.com:8443/acme/new-order",
  "newNonce": "https://ucm.example.com:8443/acme/new-nonce",
  "revokeCert": "https://ucm.example.com:8443/acme/revoke-cert"
}
```

### Management API (v2)

#### Local ACME Server Settings
```
GET    /api/v2/acme/settings          # Get server settings
PATCH  /api/v2/acme/settings          # Update server settings
```

#### ACME Client Settings
```
GET    /api/v2/acme/client/settings   # Get client settings (key type, EAB, custom server, proxy)
PATCH  /api/v2/acme/client/settings   # Update client settings
POST   /api/v2/acme/client/proxy/register    # Register proxy account
POST   /api/v2/acme/client/proxy/unregister  # Unregister proxy account
```

**Client Settings Fields:**
```json
{
  "environment": "staging",
  "email": "admin@example.com",
  "key_type": "EC-P256",
  "account_key_type": "ES256",
  "directory_url": "https://acme.zerossl.com/v2/DV90",
  "eab_kid": "key-id-from-ca",
  "eab_hmac_key_set": true,
  "renewal_enabled": true,
  "renewal_days": 30
}
```

`renewal_enabled` is the **Auto-Renewal** switch of **ACME → Client settings**; since 2.243 turning it off stops scheduled renewals. `renewal_days` (**Days before expiry**, 1 to 60, default 30) applies since 2.243 when the CA gives no ARI window. `proxy_eab_kid` and `proxy_eab_hmac_key` write the CA account selected for the proxy, and are refused when none is selected (since 2.243).

#### ACME Client Orders
```
GET    /api/v2/acme/client/orders              # List orders (page, per_page up to 100, v2.251+)
PATCH  /api/v2/acme/client/orders/:id          # {"renewal_enabled": true|false} (v2.251+) and/or {"dns_provider_id": id|null} (3.8+)
POST   /api/v2/acme/client/orders/bulk/dns-provider  # {"ids": [...], "dns_provider_id": id|null}, up to 100 orders (3.8+)
POST   /api/v2/acme/client/orders/:id/renew    # Renew now; 409 or 422 with the reason on failure (v2.251+)
DELETE /api/v2/acme/client/orders/:id          # Delete the order and its TXT records
```

#### ACME Accounts
```
GET    /api/v2/acme/accounts          # List accounts (page, per_page, sort_by; total in meta)
GET    /api/v2/acme/accounts/:id      # Get account details
POST   /api/v2/acme/accounts/:id/deactivate  # Deactivate account
DELETE /api/v2/acme/accounts/:id      # Delete account (removes its orders and authorizations)
```

#### Local ACME Orders
```
GET    /api/v2/acme/orders            # List the server's orders (paged, sort_by)
DELETE /api/v2/acme/orders/:id        # Delete an order
POST   /api/v2/acme/orders/purge      # Purge expired non-issued orders
```

#### EAB Credentials
```
GET    /api/v2/acme/eab-credentials       # List credentials (page, per_page, sort_by; total in meta)
POST   /api/v2/acme/eab-credentials       # Issue a kid and HMAC key (the key is shown once)
GET    /api/v2/acme/eab-credentials/:id   # One credential, with quota_usage
PATCH  /api/v2/acme/eab-credentials/:id   # Edit notes, allowed domains, restrictions and quotas
DELETE /api/v2/acme/eab-credentials/:id   # Revoke an active credential; delete a used or revoked one
GET    /api/v2/acme/eab-required          # Read the EAB requirement
PATCH  /api/v2/acme/eab-required          # Require EAB for new accounts
```

Since 3.8 `POST` and `PATCH` accept `allowed_validation_types` (`dv`, `ov`, `iv`, `ev`, `none`), `allowed_profiles` (up to 100 names) and `quotas` (up to 20 rules `{"count", "window_seconds", "validation_type"}`, `validation_type` null for every type); `null` lifts a restriction, `[]` allows no type or profile. The list, `GET /api/v2/acme/eab-credentials/:id` and the `PATCH` answer also carry `quota_usage`, its rules with `used`, the certificates counted in the window now. See [Restrictions and quotas](#external-account-binding-eab).

#### Attested Devices (3.12)
```
GET    /api/v2/acme/devices           # List the devices (search, enabled, page, per_page, sort_by)
POST   /api/v2/acme/devices           # Add a device
GET    /api/v2/acme/devices/:id       # One device, with its valid certificates
PATCH  /api/v2/acme/devices/:id       # Change its name, SANs or enabled
DELETE /api/v2/acme/devices/:id       # Remove it; its certificates stay valid
POST   /api/v2/acme/devices/import    # Import a CSV (multipart file)
GET    /api/v2/acme/devices/settings  # Read the service settings
PATCH  /api/v2/acme/devices/settings  # Change them
```

See [API Reference](API-Reference#attested-devices-since-312).

#### DNS Domains (ACME client)
```
GET    /api/v2/acme/domains           # List domain mappings
POST   /api/v2/acme/domains           # Create domain mapping
PUT    /api/v2/acme/domains/:id       # Update domain mapping
DELETE /api/v2/acme/domains/:id       # Delete domain mapping
GET    /api/v2/acme/domains/resolve?domain=  # Resolve domain provider
POST   /api/v2/acme/domains/test      # Test DNS access
```

#### Local Domains (Multi-CA)
```
GET    /api/v2/acme/local-domains     # List local domain mappings
POST   /api/v2/acme/local-domains     # Create local domain mapping
PUT    /api/v2/acme/local-domains/:id # Update local domain mapping
DELETE /api/v2/acme/local-domains/:id # Delete local domain mapping
```

**Create/Update Local Domain payload:**
```json
{
  "domain": "example.com",
  "issuing_ca_id": 1,
  "auto_approve": true
}
```

#### DNS Providers
```
GET    /api/v2/dns-providers          # List DNS providers
POST   /api/v2/dns-providers          # Create DNS provider
PATCH  /api/v2/dns-providers/:id      # Update DNS provider
DELETE /api/v2/dns-providers/:id      # Delete DNS provider
GET    /api/v2/dns-providers/types    # List supported provider types
```

Since v2.251 a provider name is unique: a name already in use answers 409, on creation and on rename (`PATCH`).

Since v2.205 the provider types include `custom_command` (see [Custom Command DNS provider](#custom-command-dns-provider-v2205)); its credential fields are `create_command` (required), `delete_command`, `timeout_seconds` and `working_directory`.

#### History
```
GET    /api/v2/acme/history           # Issued certificates (paged; sort_by common_name, source, valid_to, created_at)
```

---

## Use Cases

### Internal Services

```bash
# Automated certificates for internal services
acme.sh --issue --server $ACME_SERVER \
  -d gitlab.internal.example.com \
  -d jenkins.internal.example.com
```

### Development Environments

```bash
# Quick certificates for dev/staging
certbot certonly --server $ACME_DIR \
  -d dev.example.com --standalone
```

### Wildcard Certificates

```bash
# Cover all subdomains
certbot certonly --server $ACME_DIR \
  --manual --preferred-challenges dns \
  -d "*.example.com"
```

---

## Related Documentation

- [Certificate Operations](Certificate-Operations) - Manual certificate management
- [CA Management](CA-Management) - Configure CAs for ACME
- [API Reference](API-Reference) - ACME API details
- [Troubleshooting](Troubleshooting) - Common issues

---

## Standards Compliance

- ✅ **RFC 8555** - ACME Protocol
- ✅ **RFC 8738** - ACME IP Identifier Validation
- ✅ **RFC 7515** - JSON Web Signature (JWS): RS256, RS384, RS512, ES256, ES384, ES512 (the ACME client signs with RS256, ES256 or ES384)
- ✅ **RFC 7517** - JSON Web Key (JWK): RSA and EC key representation
- ✅ **RFC 7518** - JWA: ECDSA r‖s signature encoding (§3.4)
- ✅ **RFC 7638** - JWK Thumbprint: RSA and EC key thumbprints
- ✅ **RFC 8555 §7.3.4** - External Account Binding (EAB)
- ✅ **RFC 9773** - Renewal Information (ARI)
- 🚧 **draft-ietf-acme-profiles** - Certificate Profiles Extension (IETF draft)
- 🚧 **draft-ietf-acme-device-attest** - Device attestation, Apple format only (IETF draft, 3.12)
- ✅ **HTTP-01** - Web-based validation
- ✅ **DNS-01** - DNS-based validation

---

**Need Help?** See [Troubleshooting](Troubleshooting) or [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
