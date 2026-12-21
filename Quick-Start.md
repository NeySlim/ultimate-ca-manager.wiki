# Quick Start
Quick start guide to get operational in 10 minutes.

---

## Quick Installation (5 minutes)

### Option 1: Debian/Ubuntu (Recommended)

```bash
# Download latest from https://github.com/NeySlim/ultimate-ca-manager/releases/latest
UCM_VERSION=3.10
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v${UCM_VERSION}/ucm_${UCM_VERSION}_all.deb

# Install dependencies
sudo apt install -y python3-venv python3-pip

# Install UCM
sudo dpkg -i ucm_${UCM_VERSION}_all.deb

# Check status
sudo systemctl status ucm
```

**Access**: https://localhost:8443 or https://your-server-fqdn:8443

### Option 2: Fedora, RHEL/Rocky/Alma 9 or 10

```bash
# Download latest from https://github.com/NeySlim/ultimate-ca-manager/releases/latest
UCM_VERSION=3.10
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v${UCM_VERSION}/ucm-${UCM_VERSION}-1.fc43.noarch.rpm

# Install
sudo dnf install ./ucm-${UCM_VERSION}-1.fc43.noarch.rpm

# RHEL, AlmaLinux and Rocky Linux 9: download and install ucm-el9-${UCM_VERSION}-1.el9.noarch.rpm instead
# RHEL, AlmaLinux and Rocky Linux 10: ucm-el10-${UCM_VERSION}-1.el10.noarch.rpm

# Check status
sudo systemctl status ucm
```

**Access**: https://localhost:8443 or https://your-server-fqdn:8443

### Option 3: Docker

```bash
# Run UCM
docker run -d --name ucm -p 8443:8443 -p 8080:8080 \
  -v ucm-data:/opt/ucm/data \
  -v ucm-config:/etc/ucm \
  ghcr.io/neyslim/ultimate-ca-manager:3
```

Use the tag `3` to follow the 3.x releases only. On Kubernetes, the Helm chart is published at `oci://ghcr.io/neyslim/charts/ucm` (see the [Installation Guide](Installation-Guide#method-4-kubernetes-helm-chart)).

> ⚠️ Both volumes are required: `/etc/ucm` holds `master.key`, which UCM creates at its first start when `/etc/ucm` is a named volume or a host directory, and which encrypts every private key. Recreating the container without it makes all encrypted keys **unrecoverable**. Without such a volume no key is created, and the keys stay unencrypted.

**Access**: https://localhost:8443 or https://your-server-fqdn:8443

> Upgrading an existing 2.x installation? UCM 3.0 upgrades from 2.254 only: read [Upgrading from Previous Versions](Installation-Guide#upgrading-from-previous-versions) first.

---

## First Login (2 minutes)

1. **Open browser**
   ```
   https://localhost:8443
   # Or for remote access: https://your-server-fqdn:8443
   ```

2. **Accept self-signed certificate**
   - Click "Advanced" → "Continue to site"

3. **Read the initial password**

   UCM has no default password. Unless you provided one at installation, the first start generates it into a file on the host:
   ```bash
   sudo cat /opt/ucm/data/initial-admin-password            # DEB or RPM
   docker exec ucm cat /opt/ucm/data/initial-admin-password  # Docker
   ```

4. **Login**
   ```
   Username: admin
   Password: the content of initial-admin-password
   ```

5. **⚠️ Change password**
   - A generated password must be changed at first login; the change deletes the file
   - A password you provided yourself (`INITIAL_ADMIN_PASSWORD_FILE` or `INITIAL_ADMIN_PASSWORD`) is not forced to change

See [First Access](Installation-Guide#first-access) to provide your own password.

---

## Create Your PKI (3 minutes)

### Step 1: Create a Root CA

```
Authorities (top bar) → Create CA

Configuration:
├─ Type: Root CA (Self-signed)
├─ Common Name: My Company Root CA
├─ Key Algorithm: RSA, Key Size: 4096
├─ Signature Algorithm: SHA-384
└─ Validity Period: 20 years

Click "Create CA"
```

### Step 2: Create an Intermediate CA

```
Authorities → Create CA

Configuration:
├─ Type: Intermediate CA (Signed by parent)
├─ Parent CA: My Company Root CA
├─ Common Name: My Company Issuing CA
├─ Key Algorithm: RSA, Key Size: 4096
├─ Signature Algorithm: SHA-256
└─ Validity Period: 10 years

Click "Create CA"
```

✅ **Your PKI is ready!**

---

## Issue Your First Certificate

### Server Certificate

```
Certificates (top bar) → Issue

Configure:
├─ Template: Web Server (TLS/SSL) (or No template)
├─ Authority: My Company Issuing CA
├─ Common name: www.example.com
├─ Key source: Generate the key in UCM
├─ Key algorithm: RSA 2048 (or Server default)
├─ Validity in days: 365
│
└─ Alternative names (SAN):
   ├─ www.example.com
   └─ example.com

Click "Review the request", check it, then "Issue the certificate"
```

The certificate type, extended key usages and full subject (Organization, OU...) are under **Advanced**.

### Download Certificate

```
1. Click the certificate in the list: it opens in the inspector
2. Click Export
3. Format: PKCS#12 (.p12)
4. Password: ******** (choose strong password)
5. Download
```

✅ **You have your first certificate!**

---

## Configure SCEP (Optional)

For automatic enrollment (iOS, Android, etc.)

```
Modules → Protocols → SCEP, Configuration view

├─ Enable SCEP Server: ✅
├─ Issuing CA: My Company Issuing CA
└─ Save

"Challenges of the authorities" view: open the CA, then Regenerate (a CA has no challenge until
then), then Show or Copy the challenge password
```

**SCEP URL** (global endpoint):
```
https://<your-server>:8443/scep/pkiclient.exe
```

To serve several device types with their own CA, template (validity, key usages) and challenge, create a profile in the **Profiles** view: its URL is `https://<your-server>:8443/scep/<profile>/pkiclient.exe`. See [SCEP Server](SCEP-Server).

---

## Check the Overview

Return to **Overview** in the top bar to see:

- ✅ Certificates issued, items to handle, certificates expiring within 30 days and today's protocol failures
- ✅ Automation health per protocol (ACME, SCEP, EST)
- ✅ The CA hierarchy and the revocation coverage
- ✅ Issuances by source

See [Overview (Dashboard)](Dashboard).

---

## Next Steps

Now that your PKI is operational:

1. **[Read User Manual](User-Manual)** - Complete documentation
2. **[Configure CRL/OCSP](CRL-CDP)** - Certificate revocation
3. **[Create users](User-Management)** - Delegate tasks
4. **[Configure backups](System-Config#backup)** - Secure your data
5. **[Deploy to production](Security#security-checklist)** - Best practices

---

## Need Help?

- **[Troubleshooting](Troubleshooting)** - Common problems
- **[FAQ](FAQ)** - Frequently asked questions
- **[GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)** - Community support

---

## Quick Start Checklist

- [ ] UCM installed and accessible
- [ ] Admin password changed
- [ ] Root CA created
- [ ] Intermediate CA created
- [ ] First certificate issued
- [ ] Certificate downloaded and tested
- [ ] SCEP configured (if needed)
- [ ] Overview checked

**Congratulations! You're ready to use UCM!**

---

**Total time**: ~10 minutes  
**Level**: Beginner  
**Prerequisites**: None

[← Back to Home](Home) | [User Manual →](User-Manual)
