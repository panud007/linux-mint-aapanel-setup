# Linux Mint + aaPanel Setup Guide

Complete guide for setting up Linux Mint in VirtualBox and installing aaPanel for web application deployment.

![Linux Mint](https://img.shields.io/badge/Linux_Mint-21.3-87CF3E?style=flat-square&logo=linux-mint)
![VirtualBox](https://img.shields.io/badge/VirtualBox-7.0-183A61?style=flat-square&logo=virtualbox)
![aaPanel](https://img.shields.io/badge/aaPanel-Latest-0066FF?style=flat-square)

## 📋 What This Guide Covers

- Installing Linux Mint 21.3 in VirtualBox
- Configuring VM for optimal performance
- Setting up SSH access from Windows
- Installing and configuring aaPanel
- Installing Node.js for web applications
- Port forwarding for local development
- Basic server security

## 🎯 Who Is This For?

- Developers learning server administration
- Students practicing Linux deployment
- Anyone wanting to test deployments locally before going to production
- Portfolio projects requiring server setup documentation

## 💻 Requirements

### Hardware
- Windows 10/11 PC
- Minimum 8GB RAM (16GB recommended)
- 50GB free disk space
- CPU with virtualization support (Intel VT-x or AMD-V)

### Software to Download
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads) - Free virtualization software
- [Linux Mint 21.3 ISO](https://linuxmint.com/download.php) - Cinnamon Edition (64-bit)

## 📚 Documentation

### Quick Start
1. [VirtualBox Installation](docs/01-virtualbox-setup.md)
2. [Linux Mint Installation](docs/02-linux-mint-install.md)
3. [Initial Configuration](docs/03-initial-config.md)
4. [SSH Setup](docs/04-ssh-setup.md)
5. [aaPanel Installation](docs/05-aapanel-install.md)
6. [Node.js Setup](docs/06-nodejs-setup.md)
7. [Deploying Applications](docs/07-deploy-apps.md)

### Advanced Topics
- [Port Forwarding Guide](docs/advanced/port-forwarding.md)
- [Security Hardening](docs/advanced/security.md)
- [Backup & Snapshots](docs/advanced/backup.md)

## 🚀 Quick Reference

### VM Specifications Used in This Guide
- **OS**: Linux Mint 21.3 Cinnamon
- **CPUs**: 4 cores
- **RAM**: 4GB
- **Storage**: 40GB (dynamically allocated)
- **Network**: NAT with port forwarding

### Default Port Forwarding
| Service | Host Port | Guest Port |
|---------|-----------|------------|
| SSH     | 2222      | 22         |
| HTTP    | 8080      | 80         |
| HTTPS   | 8443      | 443        |
| aaPanel | 7800      | 7800       |
| Node.js | 3000      | 3000       |

### Common Commands

**Connect via SSH from Windows:**
```bash
ssh -p 2222 username@localhost
```

**Access aaPanel:**
```
http://localhost:7800/your-panel-path
```

**Check aaPanel status:**
```bash
sudo systemctl status bt
```

## 📸 Screenshots

Screenshots are available in the [screenshots](screenshots/) directory showing each step of the installation process.

## 🤝 Use Cases

This setup is perfect for:
- **Local Development**: Test server configurations before deploying to production
- **Learning**: Practice Linux administration and server management
- **Portfolio Projects**: Document your deployment skills
- **Cost-Effective Testing**: No need to pay for VPS during development

## ⚠️ Important Notes

- This setup is for **local development and learning**
- For production deployments, use a proper VPS/cloud server
- VM performance depends on your host machine specs
- Keep VirtualBox and Guest Additions updated

## 🔗 Related Projects

- [NGNTD Store](https://github.com/panud007/ngntd-store) - Example Next.js deployment using this setup

## 📄 License

MIT License - See [LICENSE](LICENSE) file for details

## 👤 Author

**Panud007**
- GitHub: [@panud007](https://github.com/panud007)

---

**Note**: This guide assumes you're running Windows as the host OS. Linux and macOS users can follow similar steps with minor adjustments.
