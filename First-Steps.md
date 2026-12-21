# First Steps
Getting started with Ultimate Certificate Manager after installation.

> Since 3.11 the [setup assistants](Setup-Assistants) cover most of these steps in one dialog each: **Set up a PKI** creates the root and the issuing CA with their CRL, OCSP and AIA pointers, and others set up SCEP, the ACME proxy, deployment to a server, SSO and Windows autoenrollment.

---

## Initial Configuration

### 1. First Login

Access the web interface at: `https://your-server:8443`

**Credentials:**
- Username: `admin` (or the `INITIAL_ADMIN_USERNAME` you set)
- Password: the one you provided at installation (`INITIAL_ADMIN_PASSWORD_FILE` or `INITIAL_ADMIN_PASSWORD`), or the one UCM generated at its first start:
  ```bash
  sudo cat /opt/ucm/data/initial-admin-password            # DEB or RPM
  docker exec ucm cat /opt/ucm/data/initial-admin-password  # Docker
  ```

UCM has no default password. ⚠️ **A generated password must be changed at the first login.** Until then the server refuses every other request of that session, API and WebSocket included. See [First Access](Installation-Guide#first-access).

---

### 2. Change Admin Password

After logging in with a generated password:

1. You'll be prompted to change your password
2. Enter a strong password that meets the password policy (**Settings** > **Security**)
3. Confirm the new password and save: the `initial-admin-password` file is deleted

To change it later, open **My Account** from the account menu (your initials, right end of the top bar), **Security** tab.

---

### 3. Configure Basic Settings

Open **Modules** > **Administration** > **Settings**: its sections (General, HTTPS, SMTP and the others) sit on one page, listed in a table of contents

#### HTTPS Certificate
- By default, UCM uses a self-signed certificate
- Apply a certificate issued by UCM, or import your own, in the **HTTPS** section; the binding follows renewals
- Or configure Let's Encrypt/ACME for automatic certificates

#### SMTP Configuration (Email Notifications)
- Configure SMTP server for certificate expiry notifications
- Test email delivery
- Set notification thresholds

#### Base URLs
- Set the **Base URL** and the **Protocol Base URL** in the **General** section
- Used for the web interface and for the SCEP, OCSP, CRL and AIA URLs
- Example: `https://ucm.example.com:8443` and `http://ucm.example.com:8080`

---

### 4. Create Your First Certificate Authority

Open **Authorities** in the top bar → **Create CA**

**Basic Options:**
- **Type**: Root CA (Self-signed)
- **Common Name**: Internal Root CA
- **Organization**, **Country**: Your Organization, US
- **Key Algorithm** and **Key Size**: RSA 4096 or ECDSA P-384
- **Validity Period**: 10 years or more for a root CA

**Advanced Options:**
- **Advanced Constraints (RFC 5280)**: path length, name constraints
- **Certificate Profile (RFC 5280)**: signature digest, key usage and extended key usage
- **Compliance profile** (ANSSI, BSI or EU) and **Key Storage** (local or HSM)

Click **Create CA** to generate your root certificate authority. CRL distribution and OCSP are set up per CA on the **CRL / OCSP** page (**Modules** > **Protocols**).

Or click **Set up a PKI** on the same page: it creates a root and an issuing CA under it, turns on CRL, OCSP and AIA on the root before the issuing CA is signed, and shows what the issuing CA's certificate carries. See [CA Management](CA-Management#set-up-a-pki-311).

---

### 5. Issue Your First Certificate

Open **Certificates** in the top bar → **Issue**

**Configure:**
- **Template**: Web Server (TLS/SSL), or No template
- **Authority**: the CA that signs it
- **Common name**: server.example.com
- **Alternative names (SAN)**: DNS server.example.com
- **Key algorithm**: RSA 2048 or ECDSA P-256
- **Validity in days**: 365

**Advanced:**
- **Certificate type** sets the key usages and the base extended key usages (Server Authentication, Client Authentication, etc.)
- Add any other extended key usages needed

Click **Review the request**, check it, then **Issue the certificate**. When a policy requires approval, the request waits in **Approvals** instead.

---

### 6. Download and Use Your Certificate

After issuance, click the certificate in the list: it opens in the inspector. **Export** offers:

1. **Download formats:**
   - PEM, with the certification chain and the private key as options
   - DER
   - PKCS#7 (certificates only)
   - PKCS#12 (.p12) or JKS, with a password

2. **Install on your server:**
   ```bash
   # Example for Nginx
   ssl_certificate /etc/ssl/certs/server.crt;
   ssl_certificate_key /etc/ssl/private/server.key;
   ```

---

## Next Steps

### Enable Protocol Services

- **[SCEP Server](SCEP-Server)** - Automated certificate enrollment
- **[OCSP Responder](OCSP-Responder)** - Real-time certificate status
- **[CRL Distribution](CRL-CDP)** - Certificate revocation lists
- **[ACME Server](ACME-Support)** - Let's Encrypt-compatible protocol

### Advanced Features

- **[mTLS Authentication](MTLS-Authentication)** - Client certificate login
- **[WebAuthn/FIDO2](WebAuthn-Support)** - Hardware key authentication
- **[User Management](User-Management)** - Create additional users
- **[Backup & Restore](Backup-Restore)** - Protect your CA data

### User Interface

- **[Themes](Themes)** - Seven families (Atelier, Aurore, Sunset, Métal, Verre, Encre, Phosphore), each dark, light or following the system, and an instance theme for accounts that have not chosen one
- **[Overview (Dashboard)](Dashboard)** - Monitor your PKI

---

## Security Best Practices

1. **Offline Root CA**: Consider keeping root CA offline in production
2. **Strong Passwords**: Use unique, complex passwords
3. **Regular Backups**: Backup CA data and database regularly
4. **Certificate Revocation**: Monitor and revoke compromised certificates
5. **Access Control**: Use role-based access control (RBAC)
6. **mTLS**: Enable mutual TLS for enhanced security
7. **2FA/WebAuthn**: Use hardware keys for admin accounts

---

## Quick Reference

| Task | Location |
|------|----------|
| Create CA | Authorities → Create CA |
| Issue Certificate | Certificates → Issue |
| Revoke Certificate | Certificates → [Certificate] → ⋯ → Revoke the certificate… |
| Compare Certificates | Certificates → tick 2 to 4 rows → Compare |
| View CRL | Modules → Protocols → CRL / OCSP |
| SCEP URL | Modules → Protocols → SCEP → Configuration |
| OCSP URL | Modules → Protocols → CRL / OCSP |
| Change Password | My Account (account menu) → Security |
| Lock the session | Account menu → Lock (Alt+Shift+L) |
| Add User | Modules → Administration → Users |
| System Logs | Modules → Administration → System Logs |
| Audit Log | Activity |

---

## Common Issues

### Can't Access Web Interface

```bash
# Check if service is running
sudo systemctl status ucm

# Check firewall
sudo ufw status

# View logs
sudo journalctl -u ucm -n 50
```

### Certificate Won't Download

- Clear browser cache
- Try different export format
- Check certificate is issued (not pending/revoked)

### SCEP Not Working

- Verify SCEP is enabled in Modules → Protocols → SCEP, Configuration view
- Check SCEP URL is accessible
- Review SCEP server logs

---

## Tips & Tricks

- Press **Ctrl K** to search pages, actions and objects, and **?** for the help of the current page
- **Pin** up to three modules in the top bar from the **Modules** menu
- Use **filters** to find certificates quickly
- Set up **email notifications** for expiring certificates
- Use **certificate templates** for common certificate types
- Export certificates in **bulk** using API

---

**Need Help?** Check [Troubleshooting](Troubleshooting) or [FAQ](FAQ)

**Last Updated**: 2026-11-25  
**Version**: 3.0
