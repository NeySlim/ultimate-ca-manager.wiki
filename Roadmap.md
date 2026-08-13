# Roadmap

Planned and proposed features for Ultimate Certificate Manager. Items here are
**not commitments or dates** — they capture direction and accepted enhancement
requests. Shipped features move to the [Release Notes](Home#-whats-new).

## Under consideration

### Integrations
- **Microsoft Intune SCEP** — support for Intune's third‑party CA SCEP flow
  ([Intune docs](https://learn.microsoft.com/en-us/intune/fundamentals/certificates/third-party-ca-scep)),
  so UCM can act as the SCEP CA for Intune-managed device certificate deployment.
  Requires the Intune SCEP challenge‑validation callback and the device CSR
  validation contract on top of the existing SCEP server. (from #130)
  *Prerequisite shipped in v2.204: SCEP profiles — multiple named enrollment
  endpoints with per-profile encrypted challenges, the groundwork for Intune
  dynamic challenge validation.*

## Recently shipped

- **Native Windows autoenrollment (MS-XCEP + MS-WSTEP)** — shipped in
  **v2.207** (completed in v2.208 with pinned subject fields and KB5014754
  strong certificate mapping). See [Windows Autoenrollment](Windows-Autoenrollment)
  and [What's New](Home#-whats-new).

---

*Want to influence the roadmap? Open an [enhancement issue](https://github.com/NeySlim/ultimate-ca-manager/issues/new).*
