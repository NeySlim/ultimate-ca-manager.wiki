# Quick Start
Quick start guide to get operational in 10 minutes.

---

## Quick Installation (5 minutes)

### Option 1: Debian/Ubuntu (Recommended)

```bash
# Download latest from https://github.com/NeySlim/ultimate-ca-manager/releases/latest
UCM_VERSION=2.254.1
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v${UCM_VERSION}/ucm_${UCM_VERSION}_all.deb

# Install dependencies
sudo apt install -y python3-venv python3-pip

# Install UCM
sudo dpkg -i ucm_${UCM_VERSION}_all.deb

# Check status
sudo systemctl status ucm
```

**Access**: https://localhost:8443 or https://your-server-fqdn:8443

### Option 2: Fedora, RHEL/Rocky/Alma 9

```bash
# Download latest from https://github.com/NeySlim/ultimate-ca-manager/releases/latest
UCM_VERSION=2.254.1
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v${UCM_VERSION}/ucm-${UCM_VERSION}-1.fc43.noarch.rpm

# Install
sudo dnf install ./ucm-${UCM_VERSION}-1.fc43.noarch.rpm

# RHEL, AlmaLinux and Rocky Linux 9: download and install ucm-el9-${UCM_VERSION}-1.el9.noarch.rpm instead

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
  ghcr.io/neyslim/ultimate-ca-manager:2.254.1
```

> ⚠️ Both volumes are required: `/etc/ucm` holds `master.key`, which UCM creates at its first start when `/etc/ucm` is a named volume or a host directory, and which encrypts every private key. Recreating the container without it makes all encrypted keys **unrecoverable**. Without such a volume no key is created, and the keys stay unencrypted.

**Access**: https://localhost:8443 or https://your-server-fqdn:8443

---

## First Login (2 minutes)

1. **Open browser**
   ```
   https://localhost:8443
   # Or for remote access: https://your-server-fqdn:8443
   ```

2. **Accept self-signed certificate**
   - Click "Advanced" → "Continue to site"

3. **Login**
   ```
   Username: admin
   Password: changeme123
   ```

4. **⚠️ Change password**
   - You will be forced to change your password on first login

---

## Create Your PKI (3 minutes)

### Step 1: Create a Root CA

```
Menu → Certificate Authorities → Create New CA

Configuration:
├─ CA Type: Root CA
├─ Key Type: RSA 4096 bits
├─ Hash: SHA-384
├─ Validity: 7300 days (20 years)
└─ Common Name: My Company Root CA

Click "Create CA"
```

### Step 2: Create an Intermediate CA

```
Create New CA

Configuration:
├─ CA Type: Intermediate CA
├─ Parent CA: My Company Root CA
├─ Key Type: RSA 4096 bits
├─ Hash: SHA-256
├─ Validity: 3650 days (10 years)
└─ Common Name: My Company Issuing CA

Click "Create CA"
```

✅ **Your PKI is ready!**

---

## Issue Your First Certificate

### Server Certificate

```
Menu → Certificates → Issue New Certificate

Configuration:
├─ Issuing CA: My Company Issuing CA
├─ Certificate Type: Server (TLS)
├─ Common Name: www.example.com
├─ Organization: My Company Inc.
├─ Key Type: RSA 2048
├─ Validity: 365 days
│
└─ Subject Alternative Names (SANs):
   ├─ www.example.com
   └─ example.com

Click "Issue Certificate"
```

### Download Certificate

```
1. Certificate appears in list
2. Click Actions → Export
3. Format: PKCS#12 (.pfx)
4. Password: ******** (choose strong password)
5. Download
```

✅ **You have your first certificate!**

---

## Configure SCEP (Optional)

For automatic enrollment (iOS, Android, etc.)

```
Protocols → SCEP → Config tab

├─ Enable SCEP Server: ✅
├─ Issuing CA: My Company Issuing CA
└─ Save

Challenges tab: copy the challenge password of that CA
```

**SCEP URL** (global endpoint):
```
https://<your-server>:8443/scep/pkiclient.exe
```

To serve several device types with their own CA, template (validity, key usages) and challenge, create a profile on the **Profiles** tab: its URL is `https://<your-server>:8443/scep/<profile>/pkiclient.exe`. See [SCEP Server](SCEP-Server).

---

## Check Dashboard

Return to Dashboard to see:

- ✅ Number of CAs created
- ✅ Certificates issued
- ✅ Active SCEP endpoints
- ✅ Activity charts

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
- [ ] Dashboard verified

**Congratulations! You're ready to use UCM! **

---

**Total time**: ~10 minutes  
**Level**: Beginner  
**Prerequisites**: None

[← Back to Home](Home) | [User Manual →](User-Manual)
