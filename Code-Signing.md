# Code Signing

UCM issues and manages **code-signing certificates** for Windows Authenticode, Java JARs and macOS. UCM is the CA/lifecycle side: it issues the certificate (with the right key usages and EKUs), exports it as PKCS#12, and can **timestamp** signatures via its built-in RFC 3161 TSA. The actual artifact signing is done by the standard platform tools (`osslsigncode`, `jarsigner`, `codesign`), which consume the certificate UCM issues.

## 1. Issue a code-signing certificate

**Option A: built-in template.** Open **Certificates** in the top bar, click **Issue** and pick the **Code Signing** template (or sign a CSR with it). This sets:
- Key Usage: `digitalSignature`
- Extended Key Usage: `codeSigning` (`1.3.6.1.5.5.7.3.3`)

**Option B: add platform-specific EKUs.** In the advanced part of the issue form (**Extended key usages (EKU)**), or when signing a CSR (**Extended Key Usages (EKU)**, **Add a well-known EKU…**), add purpose OIDs on top of `codeSigning` (RFC 5280 §4.2.1.12). UCM ships these well-known code-signing EKUs in the picker:

| Name | OID | Use |
|------|-----|-----|
| `codeSigning` | `1.3.6.1.5.5.7.3.3` | Base: Authenticode, JAR, generic |
| `msIndividualCodeSigning` | `1.3.6.1.4.1.311.2.1.21` | Authenticode (individual) |
| `msCommercialCodeSigning` | `1.3.6.1.4.1.311.2.1.22` | Authenticode (commercial) |
| `msLifetimeSigning` | `1.3.6.1.4.1.311.10.3.13` | Binds signature validity to the cert lifetime |
| `msKernelModeCodeSigning` | `1.3.6.1.4.1.311.61.1.1` | Windows kernel-mode drivers |
| `appleCodeSigning` | `1.2.840.113635.100.4.1` | macOS code signing |
| `appleDeveloperIDApplication` | `1.2.840.113635.100.4.13` | macOS Developer ID Application |

> Up to 16 EKUs per certificate. `anyExtendedKeyUsage` (`2.5.29.37.0`) is rejected.

**Export** the issued certificate as **PKCS#12** (`.p12`/`.pfx`) from its inspector (**Export**): it bundles the leaf, private key and chain, which all three signing tools accept. Exporting the private key needs `read:private_keys` (administrators); other roles go through [Key Recovery](Key-Recovery). Tick **Compatibility mode (3DES/SHA-1)** only for a tool that cannot read the modern encryption.

## 2. Sign with it

### Windows: Authenticode (`osslsigncode`)

```bash
osslsigncode sign \
  -pkcs12 codesign.p12 -pass '<p12-password>' \
  -n "My App" -i https://example.com \
  -ts https://your-ucm-host:8443/tsa \
  -in app.exe -out app-signed.exe
```

`-ts` points at UCM's RFC 3161 timestamp authority so the signature stays valid after the certificate expires. `/tsa` is served over HTTPS only (port 8443), so the signing host must trust the CA that issued UCM's HTTPS certificate.

### Java: JAR (`jarsigner`)

`jarsigner` needs a keystore. Convert the PKCS#12 (it *is* a PKCS#12 keystore) and sign:

```bash
jarsigner -keystore codesign.p12 -storetype PKCS12 \
  -storepass '<p12-password>' \
  -tsa https://your-ucm-host:8443/tsa \
  app.jar "<alias>"   # the certificate name; `keytool -list -keystore codesign.p12` shows it
# verify
jarsigner -verify -verbose -certs app.jar
```

### macOS (`codesign`)

Import the PKCS#12 into the login keychain, then sign:

```bash
security import codesign.p12 -k ~/Library/Keychains/login.keychain-db -P '<p12-password>'
codesign --sign "<common-name>" --timestamp=https://your-ucm-host:8443/tsa app.bundle
codesign --verify --verbose app.bundle
```

> macOS Gatekeeper only trusts certificates chaining to Apple's roots. A UCM-issued certificate works for **internal distribution** (enterprise machines that trust your CA), not for public notarized distribution.

## 3. Timestamping (TSA)

The examples above use UCM's own **RFC 3161 Time-Stamp Authority** at `https://<host>:8443/tsa`. The plain HTTP protocol port (8080) does not serve `/tsa`. A bare `codesign --timestamp` uses Apple's timestamp service, not UCM's. jarsigner (and `openssl ts -verify`) refuse a token signed by the CA certificate ("Certificate is not valid for timestamping"): since 3.0 the TSA requires a dedicated signing certificate by default (**Require a dedicated TSA certificate**), so set one up on the TSA page first (**Generate a signing certificate**). An installation upgraded from 2.x whose TSA signed with its CA keeps doing so, flagged as a warning on the Overview, until you turn that setting on. Timestamping is what keeps a signature valid after the signing certificate expires. See [TSA: Timestamp Authority](TSA-Timestamp-Authority).

## Scope

UCM **issues, tracks, renews and revokes** code-signing certificates and **timestamps** signatures. It does not itself run `osslsigncode`/`jarsigner`/`codesign` against your artifacts: that stays in your build pipeline, consuming the certificate UCM provides.
