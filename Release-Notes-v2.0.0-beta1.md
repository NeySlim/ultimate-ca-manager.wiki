# Release Notes v2.0.0-beta1

**Release Date:** February 6, 2026

> ⚠️ **Beta Release** - This is a major release with significant changes. Please report any issues on [GitHub](https://github.com/NeySlim/ultimate-ca-manager/issues).

## 🎨 Complete UI Redesign

UCM v2.0.0 features a completely redesigned user interface built with modern technologies:

- **React 18** with Vite for fast development and optimized builds
- **Radix UI** for accessible, high-quality components
- **Tailwind CSS** for consistent styling
- **Split-View Layout** with sidebar, explorer panel, and detail views
- **Responsive Design** that works on mobile, tablet, and desktop

### Screenshots

| Dashboard (Light) | Dashboard (Dark) |
|-------------------|------------------|
| ![Dashboard](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/dev/v2.0.0/docs/screenshots/dashboard.png) | ![Dashboard Dark](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/dev/v2.0.0/docs/screenshots/dashboard-dark.png) |

## ✨ New Features

### 12 Theme Variants
- 6 color themes: Gray, Blue Ocean, Purple Night, Green Forest, Orange Sunset, Cyber Pink
- Light and Dark modes for each
- "Follow System" option for automatic switching

### Certificate Groups
- Organize certificates into custom groups
- Bulk operations on grouped certificates
- Visual grouping in the certificate list

### Enhanced ACME Management
- Full ACME account tracking
- Order history with status
- Certificate issuance history

### Improved Dashboard
- Real-time statistics with charts
- Certificate activity trend (7 days)
- Status distribution pie chart
- Recent activity feed with live updates
- System health monitoring

### Audit Trail
- Complete action logging
- Filterable by action type, user, date
- Hash chain verification for integrity
- Export capabilities

### REST API v2
- All endpoints under `/api/v2/`
- JSON responses
- OpenAPI documentation
- CSRF protection with tokens

## 📦 Installation

### Debian/Ubuntu
```bash
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v2.0.0-beta1/ucm_2.0.0.beta1_all.deb
sudo apt install -y python3-venv python3-pip
sudo dpkg -i ucm_2.0.0.beta1_all.deb
```

### RHEL/Rocky/Fedora
```bash
wget https://github.com/NeySlim/ultimate-ca-manager/releases/download/v2.0.0-beta1/ucm-2.0.0.beta1-1.fc43.noarch.rpm
sudo dnf install ./ucm-2.0.0.beta1-1.fc43.noarch.rpm
```

### Docker (Coming Soon)
```bash
docker run -d --name ucm -p 8443:8443 ghcr.io/neyslim/ultimate-ca-manager:2.0.0-beta1
```

## ⬆️ Upgrading from v1.8.x

Upgrades are **automatic**! When you install the new package:

1. Existing data is backed up to `/opt/ucm/data/backups/`
2. Database schema is migrated automatically
3. Configuration is preserved
4. Service restarts with new version

### What Gets Migrated
- ✅ All certificates and CAs
- ✅ User accounts and settings
- ✅ ACME accounts and orders
- ✅ Audit logs
- ✅ System configuration

## 🔧 Path Changes

v2.0.0 harmonizes installation paths across DEB and RPM:

| Component | v1.8.x | v2.0.0 |
|-----------|--------|--------|
| Application | Various | `/opt/ucm/` |
| Data | `/opt/ucm/backend/data/` | `/opt/ucm/data/` |
| Config | `/etc/ucm/config.json` | `/etc/ucm/ucm.env` |
| Logs | `/var/log/ucm/` | `/var/log/ucm/` |

## 🐛 Known Issues

- Docker image not yet published to GHCR (coming soon)
- Some theme transitions may flicker on slow devices

## 📚 Documentation

- [Installation Guide](Installation-Guide)
- [Quick Start](Quick-Start)
- [API Documentation](API-Documentation)
- [Screenshots Gallery](https://github.com/NeySlim/ultimate-ca-manager/blob/dev/v2.0.0/docs/SCREENSHOTS.md)

## 🙏 Feedback

This is a beta release. We appreciate your feedback!

- **Issues:** [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
- **Discussions:** [GitHub Discussions](https://github.com/NeySlim/ultimate-ca-manager/discussions)
