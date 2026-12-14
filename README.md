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

**Status:** Project 1 (Active Directory `corp.lab`) completed — moving into Module 3 (PowerShell IAM JML Automation)

A reproducible, isolated enterprise Active Directory & IAM laboratory built to practice identity administration, least-privilege governance, troubleshooting, and PowerShell automation.

### Lab Architecture (`iam-corp-net` — `10.10.10.0/24`)

| Hostname | OS | IP Address | Role & Verified State | Baseline Snapshot |
|---|---|---|---|---|
| `DC01` | Windows Server 2025 Standard Eval | `10.10.10.10/24` | **Domain Controller (`corp.lab` / `CORP`) + AD-Integrated DNS** — hardened to listen and register exclusively on `10.10.10.10` (single-homed DNS) | `post-dcpromo-clean` (cold) |
| `CLIENT01` | Windows 11 Enterprise Eval | `10.10.10.20/24` | **Joined to `corp.lab`** (`OU=Workstations`, `DomainAuthenticated`, Kerberos TGT validated via `klist`) | `post-domain-join-clean` |

### Verified Progress & Engineering Practices
- [x] **Base Infrastructure & Secret Hygiene:** Reproducible Vagrant/VirtualBox base image (Sysprep), isolated network (`10.10.10.0/24`), loopback WinRM (`:negotiate`), and runtime-only secret hygiene (`IAM_WINRM_PASSWORD`).
- [x] **AD DS Deployment & Domain Join:** `DC01` AD DS deployment (`corp.lab`), single-homed DNS hardening (`10.10.10.10`), `CLIENT01` domain join + UEFI `DXE_AP` troubleshooting, and Kerberos (`klist`) / secure channel (`nltest`) validation.
- [x] **Governance, AGDLP & Least-Privilege Delegation:** 10-OU hierarchy (`OU=Corp,DC=corp,DC=lab`), **AGDLP** RBAC for NTFS (`GG_Financeiro` -> `DL_Pasta_Financeiro_RW` -> `C:\Shares\Financeiro`), and Help Desk least-privilege `Reset Password` delegation (`GG_HelpDesk` on `OU=Users`, verified with positive test `frodo.baggins` and negative test `Administrator` -> `Access is denied`).
- [x] **Account Lockout & Security Auditing:** `Account Lockout Policy` (`5` attempts / `15m` / `15m`) validated with Security Event Log auditing (`4624`, `4625`, `4740`, `4768`, `4769`) and `Unlock-ADAccount`.

### Next Milestones
- [ ] Automate full Joiner/Mover/Leaver (JML) provisioning, offboarding, and scheduled access review reporting in PowerShell (Module 3).
- [ ] Implement hybrid identity & Microsoft Entra ID governance scenarios (MFA, Conditional Access, PIM — Module 4).

**Documentation & Artifacts:**
- **Docs:** [`architecture.md`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/docs/architecture.md) · [`winrm-setup.md`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/docs/winrm-setup.md) · [`ad-deployment.md`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/docs/ad-deployment.md) · [`ou-agdlp-delegation.md`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/docs/ou-agdlp-delegation.md)
- **Scripts:** [`demo-winrm.ps1`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/scripts/demo-winrm.ps1) · [`setup-ou-agdlp.ps1`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/scripts/setup-ou-agdlp.ps1) · [`audit-ad-security.ps1`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/scripts/audit-ad-security.ps1) · [`verify-domain-health.ps1`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/scripts/verify-domain-health.ps1)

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
| **M2 — Active Directory (`corp.lab`)** | `DC01` promotion & single-homed DNS, `CLIENT01` domain join, Kerberos/Event Log auditing, 10-OU hierarchy, AGDLP RBAC, Help Desk delegation & Account Lockout GPO | ![Completed](https://img.shields.io/badge/Completed-16A34A?style=flat-square) |
| **M3 — PowerShell IAM Automation** | Full Joiner/Mover/Leaver (JML) provisioning, offboarding, account auditing & scheduled access review reports | ![Up Next](https://img.shields.io/badge/Up%20Next-0284C7?style=flat-square) |
| **M4 — Hybrid Identity & Entra ID** | Directory sync concepts, MFA, Conditional Access, PIM & cloud identity governance | ![Planned](https://img.shields.io/badge/Planned-475569?style=flat-square) |

---

<div align="center">

**Identity • Access • Governance • Automation**

[LinkedIn](https://www.linkedin.com/in/jimmydsantos/) · [Enterprise IAM Lab](https://github.com/ak1ra94/enterprise-iam-lab) · [Versão em Português](https://github.com/ak1ra94/ak1ra94/blob/main/README.pt-BR.md)

<sub>All lab configurations and security tests are conducted exclusively in isolated personal environments.</sub>

</div>
