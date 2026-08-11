# Hi there, I'm Gabriel Bonifacio 👋
**Enterprise Junior IT Support Engineer | Infrastructure Technician | Systems Administration**

- 🛠️ **Core Expertise:** Enterprise Windows/macOS support, Active Directory, Azure VMs, and Tier 1/2 ticket resolution.
- 🚀 **Automation Focus:** Developing PowerShell and Bash workflows to streamline user onboarding and patch management.
- 🎓 **Credentials:** ITIL Level 4 Essentials & Advanced Level 3 IT Infrastructure Technician Certified.

# 🏠 Self‑Hosted Cloud & Media Server on a Home Lab VM

A fully containerised, self‑hosted Nextcloud and Jellyfin platform running inside an **Ubuntu virtual machine** on my laptop.  
The project demonstrates practical Linux system administration, Docker, networking, SSL, and media server configuration – all built with security as a priority.

---

## 🖥️ Environment

- **Host:** Windows laptop running VMware Workstation  
- **VM:** Ubuntu 24.04 LTS (minimal install)  
- **Container runtime:** Docker Engine 27 + Docker Compose v2  
- **Reverse proxy:** Nginx (bare‑metal on the VM) with Let’s Encrypt TLS  
- **Database:** MariaDB (containerised) for Nextcloud  
- **VPN:** Tailscale for secure remote access – no ports exposed to the internet  
- **Storage:** VM virtual disk, data backed up to the laptop’s physical drive

---

## 🛠️ Skills & Technologies Demonstrated

### Linux Administration & Virtualisation
- Set up and hardened an Ubuntu 24.04 VM on VMware, allocating CPU/memory resources efficiently.
- Configured and managed `ufw` firewall with strict rules: only allow local LAN traffic and Tailscale VPN (no inbound from WAN).
- Used `rsync` in a shell script to perform incremental backups of Nextcloud data to the host laptop’s hard drive.
- All administration via command line (SSH from the host).

### Docker & Container Orchestration
- Wrote `docker-compose.yml` files for Nextcloud (with MariaDB) and Jellyfin, using official images and best practices.
- Container networking: custom bridge networks to isolate services, mapping only necessary ports to the VM’s localhost.
- Persistent volumes: bind mounts to the VM filesystem so data survives container recreation.
- Resource limits (CPU/memory) set to prevent the VM from over‑consuming host resources.

### Web Server & SSL
- Installed and configured **Nginx** directly on the VM as a reverse proxy for Nextcloud.
- Used **Let’s Encrypt (certbot)** to obtain a trusted TLS certificate for `nextcloud.local` (DNS resolved via `/etc/hosts` or local DNS).
- Enforced HTTPS redirects and added security headers (HSTS, X‑Frame‑Options) to the Nginx config.
- Access to Nextcloud restricted to local IP range (`192.168.x.0/24`) and the Tailscale subnet – no external exposure.

### Media Server (Jellyfin)
- Deployed Jellyfin in Docker with hardware‑accelerated transcoding support.
- Passed the necessary codec packages to enable **HEVC/H.265, AV1, Opus, and AAC** playback without CPU thrashing.
- Mounted media library from the VM’s filesystem, accessible read‑only by Jellyfin.
- Remote access to Jellyfin only via Tailscale VPN – all traffic encrypted.

### Networking & VPN
- Firewall rules (`ufw`) block all incoming connections except from `192.168.0.0/16` (LAN) and `100.64.0.0/10` (Tailscale).
- Tailscale installed directly on the Ubuntu VM, providing a secure WireGuard tunnel to my laptop and phone when away from home.
- No port forwarding on the router – the server is invisible to the public internet.

### Backup & Recovery
- A `backup.sh` script run by cron every night:
  ```bash
  rsync -avz --delete /data/nextcloud /mnt/laptop_backup/nextcloud

---
📬 **Let's Connect:** [LinkedIn](https://www.linkedin.com/in/gabriel-b-9aa50b138/)| [Email](mailto:gab.bonifacio1@gmail.com)
