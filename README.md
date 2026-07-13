# Iann Cuyun

**Data Center / Network / NOC Technician — Vacaville / Sacramento, CA**

![CompTIA A+](https://img.shields.io/badge/CompTIA-A%2B-E2231A?logo=comptia&logoColor=white)
![CompTIA Network+](https://img.shields.io/badge/CompTIA-Network%2B-E2231A?logo=comptia&logoColor=white)
![Server+ (Jul 2026)](https://img.shields.io/badge/CompTIA-Server%2B%20(Jul%202026)-9e9e9e)
![Security+ (in progress)](https://img.shields.io/badge/CompTIA-Security%2B%20(in%20progress)-9e9e9e)
![Linux](https://img.shields.io/badge/Linux-Arch%2FCachyOS-1793D1?logo=linux&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-VE-E57000?logo=proxmox&logoColor=white)

CompTIA A+ and Network+ certified. Server+ exam scheduled July 2026, Security+ in progress. Currently earning an A.S. in Computer Operations & Security at Asher College.

I'm an IT infrastructure technician moving out of gig work and into the data center and network field. The way I learn is by running real infrastructure instead of following tutorials, so I built a homelab that I run like a small data center, and I've grown it into something I'm genuinely proud of: a virtualization host carrying always-on workloads, tiered backups with off-site disaster recovery, a secrets manager, network-wide DNS, a mesh VPN, and a pfSense firewall that now routes my whole home network. When something breaks, I'm the one who diagnoses and fixes it.

Right now I work hands-on as a Network Technician, installing and troubleshooting cabling, routers, switches, and servers in the field. Bilingual, English and Spanish.

### The homelab

**[homelab-docs](https://github.com/IannCuyun/homelab-docs)** — Proxmox virtualization with 8 LXC containers and 2 VMs, two ~7.27 TB ZFS pools, restic and Backblaze B2 backup and recovery, HashiCorp Vault for secrets, Pi-hole for network-wide DNS, a Tailscale mesh VPN with a dedicated exit node, and a pfSense firewall running in production as the router for the house. Each piece is tied to the job skill it proves.

### AI systems I've built and run

I design, direct, and operate AI systems on my own infrastructure, with real permissions over real hardware and data, and I use them every day.

- **Lumen** — a self-hosted, LLM-powered certification study app (Python/Flask) I use daily to prep for my CompTIA exams. It runs adaptive practice exams that lengthen or shorten with my performance, scopes tutoring to one syllabus unit at a time so answers stay on topic, and breaks every result down by exam domain so I can see exactly where I'm weak. It has its own lightweight mobile companion for quick drills away from the desk.
- **A job-search pipeline** — a multi-agent workflow that runs my job search on a schedule. It sweeps job boards, filters every posting through hard rules for location, schedule, and role fit, verifies each one is genuinely live, and assembles tailored application packages. I stay in the loop for the final submit.
- **A two-agent architecture** — a desktop agent for deep work and an always-on home-server agent I reach from my phone, sharing one synchronized memory that syncs across machines every few minutes. A note I capture on my phone is available to the desktop agent minutes later.

I architect these systems, set the constraints they run under, and own what happens when they break. That has taught me more about least privilege, failure modes, and running software against real infrastructure than any course I've taken. The full writeups are in **[ai-directed-systems](https://github.com/IannCuyun/ai-directed-systems)**.

### Tools I work with

- **Networking:** TCP/IP, DNS, DHCP, VLANs, routers and switches, VPN and WireGuard, structured cabling, OSI-layer troubleshooting
- **Infrastructure:** Proxmox VE, LXC and KVM virtualization, ZFS, restic backups and DR, Docker
- **Systems:** Linux (Arch/CachyOS as my daily driver), Windows 10/11, Microsoft 365, AD/GPO fundamentals
- **Operations:** ServiceNow ticketing, triage, and escalation, monitoring, systemd automation, documentation and runbooks
- **Security:** pfSense, HashiCorp Vault, encryption at rest, endpoint hardening

### What I'm working on

Finishing Server+ and Security+ and building toward CCNA. On the lab side, I just moved my home network onto pfSense as the production router; VLAN segmentation is the next step.

### Contact

[LinkedIn](https://www.linkedin.com/in/iann-cuyun/) · iann.cuyun@pm.me
