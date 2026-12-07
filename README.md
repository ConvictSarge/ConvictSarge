<h1>Hi, I'm Mike</h1>

**Systems and network administrator.** I design, build and run a two-node Proxmox cluster and about 50 self-hosted services, and I automate the boring parts. I write up what I build, including what broke.

### 🖧 What I run

- **Virtualization:** Proxmox VE cluster (VMs and LXC containers), Unraid NAS for storage and backups
- **Networking:** managed PoE switching, TP-Link Omada Wi-Fi, VLAN segmentation, Pi-hole DNS, WireGuard and Tailscale for remote access, Cloudflare Tunnels and a Caddy reverse proxy for anything exposed
- **Monitoring:** Prometheus, Grafana, Uptime Kuma, centralized rsyslog, change-only alerting
- **Automation:** OpenTofu/Terraform, Ansible, cloud-init, n8n, PowerShell, Bash, Python
- **Services:** PostgreSQL, Docker, Nextcloud, Vaultwarden, Home Assistant

### 🛠️ Projects

[**Homelab and Automation Projects**](https://github.com/ConvictSarge/Projects): redacted write-ups of systems I designed, built and run. A few to start with:

**Networking and infrastructure**
- [Network modernization for IP video](https://github.com/ConvictSarge/Projects/tree/main/network-modernization): an offline, mixed-vendor network reconciled from evidence with a read-only collector; multi-phase, in progress
- [Infrastructure as code for a Proxmox lab](https://github.com/ConvictSarge/Projects/tree/main/infrastructure-as-code): OpenTofu, Ansible, least-privilege API tokens, CI with secret scanning
- [Homelab architecture](https://github.com/ConvictSarge/Projects/tree/main/homelab-architecture): VLANs, cluster, DNS, reverse proxy, monitoring, backups
- [Router firewall control script](https://github.com/ConvictSarge/Projects/tree/main/router-firewall-control): Bash, iptables and conntrack with idempotent rules and a file lock

**Reliability and security**
- [Incident write-ups](https://github.com/ConvictSarge/Projects/tree/main/incidents): postmortems, including a self-red-team exercise that found and closed a VLAN hop
- [Automated backup restore test](https://github.com/ConvictSarge/Projects/tree/main/restore-test): restore, boot and check in an isolated copy
- [Monitoring as code](https://github.com/ConvictSarge/Projects/tree/main/monitoring-as-code): Prometheus, Loki, provisioned Grafana, validated with promtool
- [Windows Server and Active Directory lab](https://github.com/ConvictSarge/Projects/tree/main/windows-ad-lab): unattended install, GPOs, onboarding and offboarding in PowerShell

**Automation**
- [Approval-gated Proxmox fixes in n8n](https://github.com/ConvictSarge/Projects/tree/main/proxmox-approve-and-apply): signed approvals, re-check before change, snapshots, read-back verification
- [A team of scoped AI agents, isolated at the database](https://github.com/ConvictSarge/Projects/tree/main/scoped-ai-agent-team): per-agent database roles and verified orders
- [Small-business back office on n8n](https://github.com/ConvictSarge/Projects/tree/main/small-business-automation): PostgreSQL, payments sandbox, e-signature, test-first change control

**Smaller repos**
- [Pi-hole network DNS](https://github.com/ConvictSarge/Pi-Hole)
- [WireGuard through PIA](https://github.com/ConvictSarge/Wireguard-PIA)
- [Active Directory with PowerShell](https://github.com/ConvictSarge/Active-Directory.PowerShell)
- [Failed RDP logins to GeoIP map (PowerShell)](https://github.com/ConvictSarge/Failed-RDP-Map)

### 📋 How I work

Test in a sandbox first, keep a rollback, make the smallest change, verify it on the live system, and write down what changed and how to undo it.

### 🎓 Certifications

<p>
<a href="https://www.credly.com/badges/f2f351d4-1c54-4b71-9a56-b2a4ae3228b5/public_url"><img src="https://images.credly.com/size/110x110/images/80d8a06a-c384-42bf-ad36-db81bce5adce/blob" alt="CompTIA Security+ ce Certification" width="110" height="110"></a>
<a href="https://www.credly.com/badges/dfd20b3e-3633-4445-9a11-fc11a0a497da/public_url"><img src="https://images.credly.com/size/110x110/images/2030e43f-8003-4d4b-9630-847add403c87/image.png" alt="ISC2 Certified in Cybersecurity" width="110" height="110"></a>
<a href="https://www.credly.com/badges/c7b78720-503c-475d-821d-a658e19b53e7/public_url"><img src="https://images.credly.com/size/110x110/images/0bf0f2da-a699-4c82-82e2-56dcf1f2e1c7/image.png" alt="Google Cybersecurity Certificate" width="110" height="110"></a>
</p>

### 🤝 Connect

[LinkedIn](https://www.linkedin.com/in/mike-maiolo/)
