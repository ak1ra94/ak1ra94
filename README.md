<div align="right">
  <img src="https://img.shields.io/badge/English-Active-0F4C81?style=for-the-badge" alt="English (Active)" />
  <a href="https://github.com/ak1ra94/ak1ra94/blob/main/README.pt-BR.md">
    <img src="https://img.shields.io/badge/Portugu%C3%AAs%20(BR)-Switch-1F2937?style=for-the-badge" alt="Switch to Portuguese (BR)" />
  </a>
</div>

<br />

<div align="center">
  <img src="./iam-banner.svg" alt="Jimmy Santos — Identity & Access Management" width="100%" />

  <br /><br />

  <a href="https://www.linkedin.com/in/jimmydsantos/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/ak1ra94/enterprise-iam-lab">
    <img src="https://img.shields.io/badge/Featured%20Lab-enterprise--iam--lab-0F766E?style=for-the-badge&logo=github&logoColor=white" alt="Enterprise IAM Lab" />
  </a>
  <img src="https://img.shields.io/badge/Focus-IAM%20%26%20Active%20Directory-183153?style=for-the-badge" alt="Focus: IAM & Active Directory" />
</div>

---

## About Me

I'm **Jimmy Santos**, an IT Support Technician in the public sector and Cybersecurity undergraduate focused on transitioning into **Identity & Access Management (IAM)**.

My background combines **Windows infrastructure support**, **operational risk & fraud analysis**, and **software development** — a mix that helps me approach identity security with both administrative rigor and automation mindset.

> **Philosophy:** *Build it. Understand it. Secure it. Document it.*
> I clearly separate **verified hands-on work** from **planned roadmap topics** across my repositories.

---

## Featured Project — [Enterprise IAM Lab](https://github.com/ak1ra94/enterprise-iam-lab)

**Status:** Active — Module 2 in progress (`corp.lab` Domain Controller live & validated)

A reproducible, isolated enterprise Active Directory & IAM laboratory built to practice identity administration, least-privilege governance, troubleshooting, and PowerShell automation.

### Lab Architecture (`iam-corp-net` — `10.10.10.0/24`)

| Hostname | OS | IP Address | Role & Verified State | Baseline Snapshot |
|---|---|---|---|---|
| `DC01` | Windows Server 2025 Standard Eval | `10.10.10.10/24` | **Domain Controller (`corp.lab` / `CORP`) + Integrated DNS** — `NTDS`, `DNS`, `Netlogon`, `kdc` & SRV records (`_ldap`, `_kerberos`) validated | `post-dcpromo-clean` (cold) |
| `CLIENT01` | Windows 11 Enterprise Eval | `10.10.10.20/24` | Workstation (`WORKGROUP`, DNS `10.10.10.10`) — WinRM reachability verified, ready for domain join | `clean-pre-domain` |

### Verified Progress & Engineering Practices
- [x] **Reproducible Base Image:** Custom Windows Server 2025 Vagrant base box packaged with Sysprep to prevent Machine SID conflicts.
- [x] **Secure Remote Management:** WinRM configured over localhost NAT (`127.0.0.1:55985 -> 5985`) using `:negotiate` authentication, keeping admin ports off external networks.
- [x] **Secret Hygiene:** Runtime-only credential injection via local environment variables (`IAM_WINRM_PASSWORD`), never committed to version control.
- [x] **Active Directory Deployment:** `DC01` promoted to `corp.lab` with AD-integrated DNS, verified SRV records, and cold snapshot (`post-dcpromo-clean`) to avoid `NTDS.dit` USN rollback.

### Next Milestones
- [ ] Join `CLIENT01` to `corp.lab`, inspect Kerberos tickets (`klist`), and audit Windows logon events (`4624`, `4768`, `4769`).
- [ ] Design OU hierarchy, Help Desk least-privilege delegation, and **AGDLP** role-based access control.
- [ ] Automate Joiner/Mover/Leaver (JML) provisioning and access auditing with PowerShell.

**Documentation & Artifacts:**
[`architecture.md`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/docs/architecture.md) · [`winrm-setup.md`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/docs/winrm-setup.md) · [`ad-deployment.md`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/docs/ad-deployment.md) · [`demo-winrm.ps1`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/scripts/demo-winrm.ps1)

---

## Core Technical Stack & Focus

### IAM & Lab Environment
![Windows Server](https://img.shields.io/badge/Windows%20Server%202025-0078D4?style=flat-square&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-0F4C81?style=flat-square&logo=microsoft&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=flat-square&logo=virtualbox&logoColor=white)
![Vagrant](https://img.shields.io/badge/Vagrant-1868F2?style=flat-square&logo=vagrant&logoColor=white)
![Microsoft Entra ID](https://img.shields.io/badge/Entra%20ID%20(Roadmap)-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

### Professional & Engineering Background
![Windows Support](https://img.shields.io/badge/Windows%20Support%20%26%20ITSM-1E293B?style=flat-square)
![Networking](https://img.shields.io/badge/TCP%2FIP%20%E2%80%A2%20DNS%20%E2%80%A2%20DHCP-1E293B?style=flat-square)
![Risk & Fraud](https://img.shields.io/badge/Risk%20%26%20Fraud%20Analysis-1E293B?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## IAM Lab Roadmap

| Module | Focus Area | Status |
|---|---|---|
| **M0 — Base Infrastructure** | Isolated lab network (`10.10.10.0/24`), Vagrant/VirtualBox automation, WinRM & secret hygiene | ![Completed](https://img.shields.io/badge/Completed-16A34A?style=flat-square) |
| **M1 — IAM Foundations** | AuthN/AuthZ/Accounting, JML lifecycle, RBAC, least privilege & access governance | ![Completed](https://img.shields.io/badge/Completed-16A34A?style=flat-square) |
| **M2 — Active Directory (`corp.lab`)** | `DC01` promotion (done), `CLIENT01` domain join, Kerberos auditing, OUs, AGDLP & GPOs | ![In Progress](https://img.shields.io/badge/In%20Progress-0284C7?style=flat-square) |
| **M3 — PowerShell IAM Automation** | Provisioning/deprovisioning scripts, account auditing & access review reports | ![Planned](https://img.shields.io/badge/Planned-475569?style=flat-square) |
| **M4 — Hybrid Identity & Entra ID** | Directory sync concepts, MFA, Conditional Access & cloud identity governance | ![Planned](https://img.shields.io/badge/Planned-475569?style=flat-square) |

---

<div align="center">

**Identity • Access • Governance • Automation**

[LinkedIn](https://www.linkedin.com/in/jimmydsantos/) · [Enterprise IAM Lab](https://github.com/ak1ra94/enterprise-iam-lab) · [Versão em Português](https://github.com/ak1ra94/ak1ra94/blob/main/README.pt-BR.md)

<sub>All lab configurations and security tests are conducted exclusively in isolated personal environments.</sub>

</div>
