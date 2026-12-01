# Infrastructure of Small Business — System Administration Capstone Project

Hands-on enterprise IT infrastructure built end-to-end on real physical rack hardware as the final graduation project for the **120-Hour System Administration Course** (`3/7/2026 – 3/10/2026`) at **Portegy IT Solutions**, supervised by **Eng. Muhammad Elmasry**.

![Small Business Infrastructure Blueprint](docs/architecture-blueprint.png)

---

## Project Overview

The goal of this capstone project was to design, deploy, secure, and test a complete small-business IT environment from bare-metal hardware up to perimeter firewalls and verified disaster recovery. Rather than running purely isolated local simulations, the team deployed services across **three physical rack servers** (`HP ProLiant DL360`, `HP ProLiant DL380p Gen8`, and a `Dell` rack server) interconnected through an enterprise network switch.

---

## Implemented Architecture (8 Core Milestones)

| # | Domain | Technologies & Practical Implementation |
|---|--------|---------------------------------------|
| **01** | **Physical Rack Server Setup** | Installed and configured physical HP & Dell rack servers, configured **RAID**, installed base OS, and performed initial system hardening. |
| **02** | **Virtualization** | Deployed **VMware ESXi 7** and **vCenter**, configured VMFS datastores, segmented virtual networking (`vSwitch0`, `LAN`, `WAN`), and provisioned multi-server VMs. |
| **03** | **Active Directory** | Built an **Active Directory Domain** on **Windows Server 2019** including structured Organizational Units (OUs), user accounts, and workstation domain joins. |
| **04** | **Policy & Storage Control** | Enforced security policies and user restrictions via **Group Policy Objects (GPOs)**, configured **FSRM** quotas/screening, and deployed **FTP** services. |
| **05** | **Network & Workplace Roles** | Designed and configured **DNS**, **DHCP** scopes & IP addressing, **WDS** (remote OS deployment), **IIS** (internal web server), and **RDS** (Remote Desktop Services). |
| **06** | **Backup & Disaster Recovery** | Integrated **Veeam Backup & Replication v12** with VMware ESXi, ran scheduled incremental VM backups with CBT, and tested both **Full VM Restore** and **File-Level Restore**. |
| **07** | **FortiGate Firewall** | Configured firewall policies, **NAT**, **VLAN** segmentation, **SSL VPN**, and **Site-to-Site VPN** tunnels on **FortiGate**. |
| **08** | **Sophos XG Firewall** | Deployed **Sophos XG Firewall** inside the virtualized stack with network security rules, **Web Filtering**, and **VPN** connectivity. |

---

## Physical Lab Topology & Role Distribution

During the lab integration phase, workloads were distributed across the three physical hosts and verified end-to-end:
- **Srv1 (`HP DL360`)**: FTP Server file-transfer deployment & verification via FileZilla Client
- **Srv2 (`Dell Rack Server`)**: Internal Website hosting via **IIS**
- **Srv3 (`HP DL380`)**: **Remote Desktop Services (RDS)** delivering centralized workplace applications
- **Hypervisor & Virtual Security Stack**: **VMware ESXi** hosting `Windows Server 2019`, `Sophos XG`, and client endpoints connected across dedicated `WAN` and `LAN` virtual switches

![Security & Disaster Recovery Overview](docs/security-dr-overview.png)

---

## Hands-On Lab Gallery

### 1. Physical Rack Servers & VMware ESXi Host
![3 Physical Rack Servers and ESXi Host](images/01-rack-servers-esxi-host.jpeg)

| Bare-Metal ESXi DCUI Console | Switch & Fiber/Cat6 Physical Cabling |
|---|---|
| ![ESXi DCUI](images/02-esxi-dcui-console.jpeg) | ![Switch Cabling](images/06-network-switch-cabling.jpeg) |

### 2. Multi-Server Architecture & Live FTP Testing
| Whiteboard Topology & FileZilla Client | Live FTP Server Listing on Lab Display |
|---|---|
| ![Whiteboard & FTP Setup](images/03-whiteboard-topology-ftp.jpeg) | ![FileZilla Live Test](images/04-filezilla-ftp-live-test.jpeg) |

### 3. Hands-On Administration & Veeam Backup on ESXi
| Individual Lab Configuration | Veeam Backup & Replication v12 Job |
|---|---|
| ![Omar Working](images/05-hands-on-server-config.jpeg) | ![Veeam Backup Job](images/07-veeam-esxi-backup-job.png) |

---

## Certifications & Team

| Project Distinction Certificate | 120-Hour Course Completion Certificate |
|---|---|
| ![Project Achievement Certificate](certificates/certificate-project-achievement.jpg) | ![Course Completion Certificate](certificates/certificate-120h-completion.jpg) |

![Project Team](images/08-project-team-photo.jpeg)

---

## Companion Lab Repositories

Individual System Administration labs and related technical documentation on this profile:
- [`wds-remote-os-deployment`](https://github.com/omar1123677/wds-remote-os-deployment)
- [`windows-server-rdp-domain-config`](https://github.com/omar1123677/windows-server-rdp-domain-config)
- [`iis-and-ftp-server-setup`](https://github.com/omar1123677/iis-and-ftp-server-setup)
- [`windows-server-dns-dhcp-failover`](https://github.com/omar1123677/windows-server-dns-dhcp-failover)
- [`rds-citrix-alternatives-report`](https://github.com/omar1123677/rds-citrix-alternatives-report)
- [`windows-server-2016-vmware-lab`](https://github.com/omar1123677/windows-server-2016-vmware-lab)
- [`vmware-esxi-vm-creation-guide`](https://github.com/omar1123677/vmware-esxi-vm-creation-guide)
- [`windows-server-gpo-lab`](https://github.com/omar1123677/windows-server-gpo-lab)
- [`windows-server-file-server-lab`](https://github.com/omar1123677/windows-server-file-server-lab)

---

**Author:** Omar Salah El-Din Mohamed  
**Training Provider:** Portegy IT Solutions (`Muhammad Elmasry` — Program Trainer | `Naima Hassan` — Training Director)
