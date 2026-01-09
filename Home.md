# Ultimate CA Manager - Wiki

![Version](https://img.shields.io/badge/version-1.8.0--beta-blue.svg)
![License](https://img.shields.io/badge/license-BSD--3--Clause-green.svg)
![Docker](https://img.shields.io/badge/docker-multi--arch-blue.svg)
![CI/CD](https://img.shields.io/badge/CI%2FCD-automated-success.svg)

Welcome to the **Ultimate CA Manager (UCM)** documentation! This wiki provides comprehensive guides for all features.

---

## 📚 Table of Contents

### Getting Started
- [Installation Guide](Installation-Guide)
- [Quick Start](Quick-Start)
- [Docker Deployment](Docker-Deployment)
- [Configuration](Configuration)

### Core Features
- [Certificate Authority Management](CA-Management)
- [Certificate Operations](Certificate-Operations)
- [CRL & CDP Distribution](CRL-CDP)
- [SCEP Server](SCEP-Server)
- [OCSP Responder](OCSP-Responder)
- [ACME Protocol Support](ACME-Support) 🆕

### User Interface
- [Dashboard Overview](Dashboard)
- [Theme Customization](Themes)
- [User Settings](User-Settings)
- [API Access](API-Documentation)

### Advanced Topics
- [Import from OPNsense](Import-OPNsense)
- [Certificate Export](Certificate-Export)
- [mTLS Authentication](MTLS-Authentication) 🆕
- [WebAuthn/FIDO2](WebAuthn-Support) 🆕
- [Troubleshooting](Troubleshooting)
- [Security Best Practices](Security)

### Administration
- [User Management](User-Management)
- [System Configuration](System-Config)
- [Backup & Restore](Backup-Restore)
- [Monitoring](Monitoring)

### Development
- [Building from Source](Building)
- [Contributing](Contributing)
- [API Reference](API-Reference)
- [Architecture](Architecture)

---

## 🚀 Quick Links

### Installation
- **Docker**: `docker pull ghcr.io/neyslim/ultimate-ca-manager:v1.8.0-beta`
- **DEB**: Download from [releases](https://github.com/NeySlim/ultimate-ca-manager/releases/latest)
- **RPM**: Download from [releases](https://github.com/NeySlim/ultimate-ca-manager/releases/latest)

### Access
- **Web UI**: `https://your-server:8443`
- **Default Credentials**: `admin` / `changeme123` ⚠️ **Change immediately!**
- **GitHub**: [NeySlim/ultimate-ca-manager](https://github.com/NeySlim/ultimate-ca-manager)

---

## 📖 What's New

### v1.8.0-beta (Latest) 🎉
- 🤖 **Complete CI/CD Pipeline**
  - Automated DEB/RPM package builds
  - Multi-arch Docker images (AMD64 + ARM64)
  - Security scanning with Trivy
  - Automated release notes
- 🔐 **Hybrid mTLS Authentication**
  - Native Flask mTLS support
  - Reverse proxy compatibility
  - Client certificate management
- 🐳 **Enhanced Docker Infrastructure**
  - 30+ environment variables
  - Auto-configuration scripts
  - Production-ready examples (Nginx/Traefik)
  - Improved entrypoint with validation
- 📦 **Package Management**
  - RPM packages for RHEL/Rocky/Alma/Fedora
  - DEB packages for Debian/Ubuntu
  - Automated database initialization
  - Systemd service integration
- 🎨 **UI Improvements**
  - Event delegation pattern (CSP compliant)
  - JWT cookie authentication
  - Improved modals and forms
  - Better pagination
  - 8 polished themes

### v1.7.5
- 🔄 **Dependency Updates** (Python 3.13 compatible)
- 🔒 **Security**: cryptography 46.0.3, pyOpenSSL 25.3.0
- 🔑 **WebAuthn**: Updated to 2.7.0 with FIDO2 improvements
- 🐛 **Bug Fixes**: Certificate selector, Dockerfile improvements

### v1.7.0
- ✨ Collapsible sidebar submenus with smooth animations
- 🎯 My Account section relocated to bottom of sidebar
- 📏 Optimized sidebar width (220px uniform across all themes)
- 🖼️ 14×14px submenu icons for better visual hierarchy
- 💾 localStorage persistence for submenu states

### v1.6.2
- 🐛 Fixed OPNsense import JavaScript errors
- 📊 Fixed import statistics display
- 🔧 Improved toast notification system

### v1.6.0
- ✨ Complete Tailwind CSS removal (~827 classes)
- 🎨 Custom themed scrollbars
- 🔐 CRL Information pages (public & integrated)
- 🎭 Modal system improvements
- 📱 Full responsive design
- 🌈 8 beautiful themes

[See Full Changelog](https://github.com/NeySlim/ultimate-ca-manager/blob/main/CHANGELOG.md)

---

## 📊 System Information

| Property | Value |
|----------|-------|
| Version | 1.8.0-beta |
| Python | 3.11+ (3.13 compatible) |
| Platform | Linux, Docker (multi-arch) |
| License | BSD-3-Clause |
| Repository | [GitHub](https://github.com/NeySlim/ultimate-ca-manager) |
| Docker Registry | [GHCR](https://github.com/NeySlim/ultimate-ca-manager/pkgs/container/ultimate-ca-manager) |

---

## 🎯 Additional Resources

- **[Release Notes](https://github.com/NeySlim/ultimate-ca-manager/releases)** - All versions
- **[v1.8.0-beta Release](https://github.com/NeySlim/ultimate-ca-manager/releases/tag/v1.8.0-beta)** - Latest beta
- **[Docker Quick Start](https://github.com/NeySlim/ultimate-ca-manager/blob/main/DOCKER_QUICKSTART.md)** - 5-minute deployment
- **[Installation Guide](https://github.com/NeySlim/ultimate-ca-manager/blob/main/INSTALLATION.md)** - Detailed setup
- **[CI/CD Workflows](https://github.com/NeySlim/ultimate-ca-manager/actions)** - Build status

---

## 💡 Need Help?

- **Issues**: [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
- **Discussions**: [GitHub Discussions](https://github.com/NeySlim/ultimate-ca-manager/discussions)
- **Documentation**: This wiki

---

**Last Updated**: 2026-01-09  
**Maintained By**: NeySlim
