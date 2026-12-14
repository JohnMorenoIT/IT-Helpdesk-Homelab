# IT Help Desk Home Lab Portfolio

**John Moreno** — CompTIA A+ Certified | Seymour, TN  
[LinkedIn](https://www.linkedin.com/in/johnmorenotn) | [GitHub Portfolio](https://github.com/JohnMorenoIT/IT-Helpdesk-Homelab)

Hands-on Tier 1 IT Help Desk home lab built in **Oracle VirtualBox 7.2.22** to practice real-world Windows Server administration, Active Directory workflows, IT ticketing, Knowledge Base documentation, Windows 11 OS recovery, and Microsoft Entra ID cloud identity administration.

---

## Lab Architecture Overview

| System | Role | OS / Platform | Network / IP |
| :--- | :--- | :--- | :--- |
| **`DC01`** | Domain Controller (AD DS, DNS, DHCP) | Windows Server 2025 Standard Evaluation | `LabNet` (`192.168.50.10/24`) |
| **`WIN11-01`** | Domain-Joined Client Workstation | Windows 11 Enterprise Evaluation (`lab.local`) | DHCP (`192.168.50.0/24`) |
| **Spiceworks Cloud** | Help Desk Ticketing & Knowledge Base | `moreno-it-lab.on.spiceworks.com` | Cloud SaaS |
| **Microsoft Entra ID** | Cloud Identity & Access Management | Microsoft Entra admin center (Free Tenant) | Cloud SaaS |

---

## Labs Index

| # | Lab | Focus Areas | Status |
| :--- | :--- | :--- | :--- |
| **1** | [Active Directory Domain, DNS & DHCP](./lab-01-active-directory-domain/) | AD DS promotion, DNS forward/reverse zones, DHCP scope, domain join | **Complete** |
| **2** | [AD OUs, User Lifecycle & Group Policy](./lab-02-ad-users-gpo/) | `_Corp` OU hierarchy, security groups, account lockout/unlock, mapped-drive GPO (`S:`) | **Complete** |
| **3** | [IT Ticketing Queue & Knowledge Base SOPs](./lab-03-ticketing-knowledge-base/) | Ticket triage, SLA/priority routing, escalation notes, Tier 1 KB SOPs | **Complete** |
| **4** | [Windows 11 OS Troubleshooting & WinRE Recovery](./lab-04-win11-os-troubleshooting/) | WinRE offline `SAM` admin recovery, Event Viewer filtering, `DISM`, `sfc /scannow`, Safe Mode | **Complete** |
| **5** | [Cloud Identity & Access Management (Microsoft Entra ID)](./lab-05-entra-id-user-management/) | Cloud user provisioning, security groups, MFA triage, least-privilege RBAC | **Complete** |

---

## Core Skills Demonstrated
* **Identity & Access Management:** Active Directory Users and Computers (ADUC), Organizational Units, security groups, password resets, account unlocks, Group Policy (`gpmc.msc`, `gpupdate`, `gpresult`), and Microsoft Entra ID (user provisioning, security groups, MFA re-registration, RBAC).
* **Networking Fundamentals:** Isolated VirtualBox `LabNet` subnetting, static IPv4 configuration, Windows DNS, and DHCP lease management.
* **Service Desk Operations:** End-to-end ticket lifecycle in Spiceworks Cloud, Tier 2 escalation documentation, and reusable Tier 1 Knowledge Base SOPs.
* **OS Triage & Recovery:** WinRE Command Prompt, offline `SAM` registry recovery, Event Viewer (`eventvwr.msc`, `eventcreate`), `DISM`, `sfc /scannow`, `services.msc`, and Safe Mode diagnostics.

---

## Repository Structure

```text
IT-Helpdesk-Homelab/
├── README.md
├── lab-01-active-directory-domain/
│   ├── README.md
│   └── screenshots/
├── lab-02-ad-users-gpo/
│   ├── README.md
│   └── screenshots/
├── lab-03-ticketing-knowledge-base/
│   ├── README.md
│   └── screenshots/
├── lab-04-win11-os-troubleshooting/
│   ├── README.md
│   └── screenshots/
└── lab-05-entra-id-user-management/
    ├── README.md
    └── screenshots/
