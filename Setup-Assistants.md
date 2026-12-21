# Setup Assistants

**Version:** 3.11

Since UCM 3.11 six assistants take the tasks that needed the most screens through one dialog each. They share one behaviour: each **Next** saves what its step set up, so what a step saved stays saved if you close the dialog, and reopening it in the same page resumes where it stood. A test that fails (a DNS provider, a CA, a connector, an identity provider) offers **Fix** or **Continue anyway**, with the reason in your language when UCM recognizes it, followed by the server's or the provider's own answer. Each assistant ends with the values, URLs or commands to copy to the other side.

| Assistant | Where | Steps | What you end with | Details |
|-----------|-------|-------|-------------------|---------|
| **Set up the proxy** | ACME, client views | DNS provider, Domains, Upstream CA account, Clients | The proxy directory URL and certbot, acme.sh and Traefik configurations | [ACME](ACME-Support#set-up-the-proxy-311) |
| **Set up a PKI** | Authorities, and the command palette (`Ctrl K`) | Address, Root, Issuing CA, Check | A root and an issuing CA, CRL, OCSP and AIA on, and the pointers the issuing CA's certificate actually carries | [CA Management](CA-Management#set-up-a-pki-311) |
| **SCEP setup** | SCEP, **Profiles** view | Client, Entra app registration (Intune), Profile, Values to report | The values to report in Intune, another MDM or a device, the trusted certificates to download | [SCEP](SCEP-Server#scep-setup-assistant-311) |
| **Deploy to a server** | A certificate's inspector; **Settings → Deployment** | Target, Access, Files, Delivery and renewal | The first delivery, and whether automatic renewal will renew and redeploy the certificate | [Deploy Hooks](Deploy-Hooks#deploy-to-a-server-311) |
| **Configure** (and **Resume setup**) | **Settings → SSO** | Type, Exchange, Trial, Roles, Activation | An OIDC, SAML or LDAP provider tried for real while disabled, role rules from the groups it sent, then enabled | [SSO](SSO-Authentication#setup-assistant-311) |
| **Add a forest** | **Settings → Windows Autoenrollment** | Settings, AD connector, Profile, Keytab, Stations | The domain controller commands, the uploaded keytab, the GPO to set and the commands that check a station | [Windows Autoenrollment](Windows-Autoenrollment#add-a-forest-311) |

## A first installation

A usual order after the [first login](First-Steps):

1. **Set up a PKI**: a root and an issuing CA with their revocation pointers.
2. Then, as needed: **SCEP setup** for Intune or network devices, **Set up the proxy** for internal ACME clients of a public CA, **Add a forest** for Windows autoenrollment.
3. **Deploy to a server** for each certificate a server cannot fetch by itself.
4. **Configure** an identity provider. With role sync, the last active administrator keeps the admin role whatever the rules say: create a second administrator first if the rules should apply to you.

## Permissions

| Assistant | Needs |
|-----------|-------|
| Set up the proxy | `write:acme` |
| Set up a PKI | `write:cas` and `read:settings`; changing the protocol address needs `write:settings` and `admin:settings`, and the first CRLs `write:crl` |
| SCEP setup | `write:scep` |
| Deploy to a server | `write:deploy`; turning automatic renewal on needs `write:settings` |
| Configure / Resume setup | `admin:system` for **Configure**, `write:sso` for **Resume setup** |
| Add a forest | `write:xcep`, `write:kerberos` and `read:kerberos` |

The full forms stay available for what the assistants leave out: a CA on an HSM or signed by an external CA, request signing and several Entra tenants in SSO, validity, policy CA and pinned fields of a Windows profile.
