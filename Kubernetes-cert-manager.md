# Kubernetes & cert-manager Integration

UCM acts as a private ACME server (RFC 8555). Combined with
[cert-manager](https://cert-manager.io/), it issues, auto-renews and
rotates TLS certificates for any workload running in Kubernetes,
including wildcards, internal `.lan` / `.local` hosts, and RFC1918 IPs.

This guide walks through both challenge types and the EAB workflow.
Reference manifests live in
[`examples/kubernetes/cert-manager/`](https://github.com/NeySlim/ultimate-ca-manager/tree/main/examples/kubernetes/cert-manager).

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Quick Start: HTTP-01 (no EAB)](#quick-start-http-01-no-eab)
- [Quick Start: DNS-01 + EAB (wildcards / internal-only)](#quick-start-dns-01--eab-wildcards--internal-only)
- [External Account Binding (EAB)](#external-account-binding-eab)
- [Trusting UCM's TLS certificate](#trusting-ucms-tls-certificate)
- [Multi-SAN and wildcards](#multi-san-and-wildcards)
- [Renewals and account rotation](#renewals-and-account-rotation)
- [RBAC](#rbac)
- [Audit log](#audit-log)
- [Backup & restore](#backup--restore)
- [Troubleshooting](#troubleshooting)
- [References](#references)

---

## Overview

| Concept | UCM side | cert-manager side |
|---|---|---|
| ACME directory | `https://<ucm-host>:8443/acme/directory` | `spec.acme.server` on the Issuer |
| Account | `AcmeAccount` row, JWK-keyed | Secret holding the account private key |
| EAB credential | `AcmeEabCredential` (admin issues, single use) | `externalAccountBinding` block + Secret |
| Order / Authz / Challenge | RFC 8555 endpoints under `/acme/*` | Order / Challenge resources |
| Issued certificate | `Certificate` row + audit entry | TLS Secret in target namespace |

UCM is on-prem PKI by design. Internal domains (`*.lan`, `*.local`,
`*.corp`) and RFC1918 IPs are valid HTTP-01 / TLS-ALPN-01 targets by
default (**Allow private and internal addresses** under **ACME → Server settings → Challenge targets**, on by default; since 2.243).
Cloud metadata addresses are always refused, and an EAB credential can
restrict the domains its account may order (`allowed_domains`).

---

## Prerequisites

- Kubernetes cluster (any distribution: k3s, k3d, kind, EKS, AKS, ...).
- cert-manager **≥ 1.13** installed:
  ```bash
  helm repo add jetstack https://charts.jetstack.io
  helm install cert-manager jetstack/cert-manager \
    -n cert-manager --create-namespace \
    --set crds.enabled=true
  ```
- UCM 3.0 (this guide also holds for 2.x from **2.140**, which added the
  `delete:acme` operator permission and `acme.dns01_nameservers`).
- Network reachability from cluster pods to UCM's HTTPS port
  (default `8443`).
- If UCM itself runs in the cluster, install it from the published Helm
  chart, `oci://ghcr.io/neyslim/charts/ucm` (UCM 3.0 is chart `3.0.0`):
  the pod requests 512Mi of memory with a 1Gi limit, a startup probe on
  `/health/live` (360 s by default) covers a long first start, and
  `ha.enabled` runs several nodes on one PostgreSQL database (see
  [High Availability](High-Availability)). Backups and restores run in
  the pod's scheduler process: raise `resources.limits.memory` for a
  large inventory (see the comments of the chart's `values.yaml`).

For DNS-01 only:
- An authoritative DNS server accepting **RFC 2136** dynamic updates
  with **TSIG** (BIND9, Knot, PowerDNS, ...).
- Through the ACME proxy (a public CA reached via UCM), UCM itself can be
  the `rfc2136` target since v2.246: see
  [DNS UPDATE listener](ACME-Support#dns-update-listener-v2246).

---

## Quick Start: HTTP-01 (no EAB)

Use HTTP-01 when your workloads are exposed via an Ingress controller
that UCM can reach on TCP/80.

### 1. Create the ClusterIssuer

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: ucm-acme-http01
spec:
  acme:
    server: https://ucm.example.lan:8443/acme/directory
    email: pki-admin@example.lan
    privateKeySecretRef:
      name: ucm-acme-http01-account-key
    caBundle: <base64 PEM>  # see "Trusting UCM's TLS certificate"
    solvers:
      - http01:
          ingress:
            class: nginx
```

```bash
kubectl apply -f clusterissuer-ucm.yaml
kubectl wait --for=condition=Ready clusterissuer/ucm-acme-http01 --timeout=60s
```

### 2. Issue a certificate

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: app-tls
  namespace: default
spec:
  secretName: app-tls
  issuerRef:
    name: ucm-acme-http01
    kind: ClusterIssuer
  commonName: app.example.lan
  dnsNames: [app.example.lan]
  duration: 2160h      # 90 days
  renewBefore: 720h    # renew 30 days before expiry
```

```bash
kubectl apply -f certificate-example.yaml
kubectl wait --for=condition=Ready certificate/app-tls --timeout=300s
```

The TLS material lands in the `app-tls` Secret (`tls.crt`, `tls.key`,
`ca.crt`).

---

## Quick Start: DNS-01 + EAB (wildcards / internal-only)

Use DNS-01 when:

- You need wildcards (`*.example.lan`): only DNS-01 supports them.
- Workloads are not reachable on port 80 from UCM (Ingress-less,
  internal-only, mTLS, etc.).
- You want UCM admins to gate ACME account creation behind a
  one-shot credential (EAB).

### 1. Issue an EAB credential in UCM

1. Log in as **admin** → **ACME → EAB credentials** → tick **Require External Account Binding**.
2. Click **New EAB** in the page head (dialog **Generate EAB Credential**, with an optional label and expiry; the allowed domains are edited on the credential afterwards). UCM returns once:
   ```
   kid:  XPD3ZsFCbGrWWib9pWYIMw
   hmac: sVbRLYu-AHNZz52yq69Leld02zVMU68GIIkLjHbVzlM
   ```
3. The HMAC is shown **only at creation**. UCM keeps it encrypted at
   rest (it needs the key to verify bindings) but never displays it
   again. If you lose it, revoke and create a new one.

### 2. Create the EAB Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: ucm-acme-eab
  namespace: cert-manager
type: Opaque
stringData:
  hmac: sVbRLYu-AHNZz52yq69Leld02zVMU68GIIkLjHbVzlM
```

```bash
kubectl apply -f eab-secret.yaml
```

### 3. Create the TSIG Secret

```bash
kubectl create secret generic tsig-secret \
  --namespace cert-manager \
  --from-literal=tsig-secret-key='<base64-tsig-secret-from-your-DNS-server>'
```

### 4. Create the ClusterIssuer

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: ucm-acme-dns01
spec:
  acme:
    server: https://ucm.example.lan:8443/acme/directory
    email: pki-admin@example.lan
    privateKeySecretRef:
      name: ucm-acme-dns01-account-key
    caBundle: <base64 PEM>  # see "Trusting UCM's TLS certificate"
    externalAccountBinding:
      keyID: XPD3ZsFCbGrWWib9pWYIMw
      keySecretRef:
        name: ucm-acme-eab
        key: hmac
    solvers:
      - dns01:
          rfc2136:
            nameserver: 192.168.1.10:53
            tsigKeyName: cert-manager-key.
            tsigAlgorithm: HMACSHA256
            tsigSecretSecretRef:
              name: tsig-secret
              key: tsig-secret-key
```

```bash
kubectl apply -f clusterissuer-ucm-dns01.yaml
kubectl wait --for=condition=Ready clusterissuer/ucm-acme-dns01 --timeout=60s
```

### 5. Issue a wildcard

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: wildcard-example
  namespace: default
spec:
  secretName: wildcard-example-tls
  issuerRef:
    name: ucm-acme-dns01
    kind: ClusterIssuer
  commonName: example.lan
  dnsNames:
    - example.lan
    - "*.example.lan"
    - api.example.lan
    - admin.example.lan
```

cert-manager will create one Order, one Authorization per dnsName, and
one DNS-01 Challenge per dnsName, all validated in parallel.

---

## External Account Binding (EAB)

EAB (RFC 8555 §7.3.4) lets UCM admins **gate ACME account creation**.
A credential is a one-shot `(kid, hmac)` pair.

| Field | Where it lives | Notes |
|---|---|---|
| `kid` | `externalAccountBinding.keyID` on the Issuer | Plain text, safe to log |
| `hmac` | Secret referenced by `keySecretRef` | Sensitive: UCM stores it encrypted (reversible), you keep the original |
| Lifecycle | UCM `AcmeEabCredential.status` | `active → used` after first registration; or `revoked` |
| Reuse | Not allowed | One credential = one ACME account |
| Renewals | Don't need EAB | cert-manager reuses the existing account |

### Rotating an EAB

1. Create a fresh credential in UCM (admin or operator).
2. Update the secret `ucm-acme-eab` with the new HMAC.
3. Update `keyID` on the ClusterIssuer.
4. Delete the cert-manager account-key Secret to force re-registration:
   ```bash
   kubectl delete secret -n cert-manager ucm-acme-dns01-account-key
   ```
5. cert-manager will register a new ACME account with the new EAB on
   the next reconcile. The previous account stays in UCM (revoke it
   manually if you want to clean up).

---

## Trusting UCM's TLS certificate

The examples above pass UCM's CA in `caBundle`. Do not use
`skipTLSVerify: true` outside a lab: the ACME channel carries the account
key signature and the EAB binding.

Two options:

**Option A: UCM serves a publicly trusted certificate.** Omit both
`caBundle` and `skipTLSVerify`; cert-manager uses its system bundle.

**Option B: UCM serves a certificate from a private CA.** Export the CA
that issued UCM's HTTPS certificate (CAs page, export as PEM) and put it,
base64-encoded, in the Issuer's `spec.acme.caBundle`:

```bash
base64 -w0 ucm-tls-ca.pem
```

```yaml
spec:
  acme:
    server: https://ucm.example.lan:8443/acme/directory
    caBundle: <output of the command above>
```

`caBundle` and `skipTLSVerify` are mutually exclusive.

---

## Multi-SAN and wildcards

UCM honours arbitrary `dnsNames` lists. Each name produces its own
Authorization and Challenge. cert-manager processes them in parallel.

Verified scenarios:

- 3 separate non-wildcard SANs (`a.dns01.test`, `b.dns01.test`,
  `c.dns01.test`), issued with all 3 SANs in `X509v3 Subject Alternative Name`.
- Wildcard + apex + named hosts (`example.lan`, `*.example.lan`,
  `api.example.lan`).
- Mixed internal domains (`api.dev.lan`, `admin.staging.local`).

UCM does **not** require the DNS names to share a common suffix and
enforces no SAN count cap of its own. Since 2.243 an issuance policy with
**Max SANs** applies to ACME orders like to any other request: a policy
saved from the Policies page carries a 50-name maximum by default, and an
order with more names then fails at finalize with `rejectedIdentifier`
and turns invalid (3.0; `badCSR` in 2.x). A DNS name carried by the CN
alone counts too. A wildcard requires **Allow Wildcard Certificates** on
the domain (on by default).

A Certificate with a `duration` makes cert-manager send `notBefore` and
`notAfter` in the order: UCM issues the certificate with exactly those
dates, or refuses the order (`malformed`) when the window is longer than
the profile's validity or outside the issuing CA's (see
[Certificate Profiles](ACME-Support#certificate-profiles)).

When an issuance policy requires approval, the order stays `processing`
until an approver decides in **Approvals**; cert-manager keeps polling
it (see [Orders held for approval](ACME-Support#orders-held-for-approval-30)).
Since 3.12 a policy can let renewals near expiry through (see
[Renewals without approval](ACME-Support#renewals-without-approval-312)).
A Certificate whose order carries dates, as with a `duration`, never
benefits from it: each of its renewals waits for approval.

---

## Renewals and account rotation

| Trigger | UCM behaviour |
|---|---|
| `renewBefore` reached | cert-manager creates a new Order. Same ACME account. No EAB consumed. UCM issues a new certificate; the previous one is **not** revoked unless `revoke_on_renewal` is enabled in UCM under **ACME → Server settings → Renewal Policy** (**Revoke old certificate after renewal**). |
| Account key compromise | Issuer's `key-change` (RFC 8555 §7.3.5) is supported and audited. Or rotate the EAB and force re-registration (see above). |
| EAB revoked mid-life | Existing certs keep working. cert-manager renews fine (it doesn't re-present the EAB). New ACME account creation will fail until you issue a new EAB. |

UCM's global per-IP limiter applies to `/acme/` (250 requests per minute
by default, `RATE_LIMIT_PROTOCOL_RPM` / 2). Private, loopback and
link-local client addresses are exempt unless `RATE_LIMIT_TRUST_LAN=false`,
so in-cluster clients on a private network are normally not limited. A public client address is also capped at 200 requests per minute and 2,000 per hour per route.

---

## RBAC

Permissions touching the ACME machinery:

| Permission | Default roles | What it gates |
|---|---|---|
| `read:acme` | admin, operator, auditor | Read accounts/orders/EAB list (UI + API) |
| `write:acme` | admin, operator | Create/update EAB credentials, toggle settings |
| `delete:acme` | admin, operator | Revoke EAB credentials |

The public ACME RFC 8555 endpoints (`/acme/*`) are unauthenticated by
design: they're protected by the JWS signature + (optional) EAB. They
are exempt from the auth middleware, CSRF, and the SPA catch-all.

---

## Audit log

UCM writes audit entries (**Activity** in the top bar; protocol-side
entries carry the user `acme`) for every meaningful state transition:

| Action | When |
|---|---|
| `acme.account.register` | A new ACME account is registered over RFC 8555 (with or without EAB) |
| `acme.account.key_change` | RFC 8555 §7.3.5 key rotation |
| `acme.order.create` | A new Order is created |
| `acme.order.finalize` | CSR submitted (success or failure) |
| `acme.challenge.respond` | Challenge reaches `valid` or `invalid` (polls are not logged to avoid noise) |
| `acme.cert.revoke` | RFC 8555 revoke-cert |
| `acme.eab_credential.create`, `.update`, `.revoke`, `.deleted` | EAB credential management (UCM API, not RFC 8555) |
| `acme.eab_required.update` | EAB requirement switched on or off |

Filter by user `acme` to follow a cert-manager session end to end.

---

## Backup & restore

UCM's encrypted backup (`*.ucmbkp`, AES-256-GCM, key derived with Argon2id, or PBKDF2 in FIPS mode) includes:

- `acme_accounts`: JWK, thumbprint, contact, status, EAB binding
- `acme_eab_credentials`: kid + HMAC (plaintext inside the encrypted
  container) + lifecycle state

In-flight ACME orders, authorizations and challenges are not carried:
cert-manager opens a new order for a certificate it was still obtaining.
Since v2.251 a replacing restore removes those pointing at a row it removes
(see [Backup & Restore](Backup-Restore#replace-or-merge-v2251)), and since
3.0 it also removes the authorizations and challenges of an ACME account
the archive does not hold.

After restore on a fresh UCM instance, cert-manager keeps working with
the same account keys (no re-registration required) as long as the
ACME server URL stays the same.

> **Versions older than 2.140** had a bug where `acme_eab_credentials`
> was not exported and `acme_accounts` exported empty rows. Restoring
> such a backup silently dropped both. Re-export with 2.140+.

---

## Troubleshooting

```bash
# ClusterIssuer not Ready
kubectl describe clusterissuer ucm-acme-dns01

# Cert stuck pending
kubectl describe certificate <name> -n <ns>
kubectl describe order   -n <ns>
kubectl describe challenge -n <ns>
kubectl logs -n cert-manager deploy/cert-manager --tail=200 | grep -i <name>

# UCM side
sudo tail -200 /var/log/ucm/ucm.log   | grep -i acme
sudo tail -200 /var/log/ucm/error.log | grep -i acme   # python tracebacks land here
```

| Symptom | Likely cause |
|---|---|
| `externalAccountRequired` | UCM has EAB ON but the Issuer has no `externalAccountBinding` |
| `unauthorized` (during register) | Wrong `kid`/`hmac`, HMAC re-used, or HMAC base64 corrupted |
| `EAB credential not usable (status=used)` | Same EAB used twice: issue a new one |
| `EAB credential not usable (status=revoked)` | Admin revoked it: issue a new one |
| `x509: certificate signed by unknown authority` | UCM's TLS cert isn't trusted: put the issuing CA in the Issuer's `caBundle` |
| `TSIG: bad key` | Mismatch on TSIG name / algorithm / secret with the DNS server |
| `DNS-01 self-check failed` | Recursive resolver doesn't see the TXT record yet: set `--dns01-recursive-nameservers-only=192.168.1.10:53` on cert-manager |
| Cert stuck `pending` 4h+ | Old Challenge holds finalizers: force-delete and recreate the Certificate |
| `error cleaning up challenge: data entry with key "secret" not found` | Stale Challenge from a deleted TSIG secret: delete the Challenge, leave the new ones |

---

## References

- Reference manifests: [`examples/kubernetes/cert-manager/`](https://github.com/NeySlim/ultimate-ca-manager/tree/main/examples/kubernetes/cert-manager)
- [ACME Protocol Support](ACME-Support) (UCM-side ACME server documentation)
- [cert-manager docs: ACME issuer](https://cert-manager.io/docs/configuration/acme/)
- [cert-manager docs: RFC 2136 / TSIG solver](https://cert-manager.io/docs/configuration/acme/dns01/rfc2136/)
- [RFC 8555: ACME](https://datatracker.ietf.org/doc/html/rfc8555)
- [RFC 8555 §7.3.4: External Account Binding](https://datatracker.ietf.org/doc/html/rfc8555#section-7.3.4)
- [RFC 2136: DNS UPDATE](https://datatracker.ietf.org/doc/html/rfc2136)
