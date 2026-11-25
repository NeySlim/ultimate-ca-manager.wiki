# Roadmap

Planned features for Ultimate Certificate Manager. Items here are **not
commitments and carry no dates**: they show the direction of the project and
may change. Shipped features are listed in the
[CHANGELOG](https://github.com/NeySlim/ultimate-ca-manager/blob/main/CHANGELOG.md)
and the [GitHub Releases](https://github.com/NeySlim/ultimate-ca-manager/releases).

## Planned

- **Post-Quantum Cryptography, next steps**: ML-KEM (FIPS 203) and SLH-DSA
  (FIPS 205) key types, requested in
  [#396](https://github.com/NeySlim/ultimate-ca-manager/issues/396). ML-DSA
  (FIPS 204) ships since v2.248.
- **Central management console**: a separate console, outside UCM itself,
  that registers, monitors and administers several UCM instances (Docker or
  DEB/RPM): status, version, database settings, start and stop, while each
  instance keeps its own keys and database, requested in
  [#403](https://github.com/NeySlim/ultimate-ca-manager/issues/403).

## Recently shipped

- **UCM 3.0 Phare**: a console rebuilt from the ground up (top bar with the
  modules in four groups, Overview home page, inspector on every list,
  detached windows, comparison of two to four certificates, search with
  Ctrl K, session lock, Atelier and Aurore themes, Russian interface, help in
  five languages); high availability on two or more nodes sharing one
  PostgreSQL database ([High Availability](High-Availability)); approvals
  on ACME, EST, SCEP and WSTEP; Windows enrollment profiles per realm and
  several Active Directory connectors; no default administrator password;
  the `-fips` image on the OpenSSL FIPS Provider 3.5.9 (CMVP #5586); SQLite
  in WAL mode; streamed backups, restores with a report and background jobs;
  a CycloneDX SBOM per deliverable; the Helm chart published at
  `oci://ghcr.io/neyslim/charts/ucm` and the image tags `3` and `3-fips`.
  It upgrades an installation running 2.254: read the
  [release notes](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/releases/3.0.md)
  and [UPGRADE.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/UPGRADE.md#upgrading-to-v30)
  first.
- **v2.254.1 and later**: UCM 2.254 is the last 2.x version and receives
  security fixes only, published as 2.254.N. From 2.254.2 the update check
  stays within 2.x and offers 3.0 as a separate, explicit upgrade.

The 2.x versions up to 2.254 are summarized in the
[Release Notes Archive](Release-Notes-Archive#highlights-v2233-to-v2254).

---

*Want to influence the roadmap? Open an [enhancement issue](https://github.com/NeySlim/ultimate-ca-manager/issues/new).*
