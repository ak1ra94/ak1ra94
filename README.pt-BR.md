<div align="right">
  <a href="https://github.com/ak1ra94">
    <img src="https://img.shields.io/badge/English-Mudar-1F2937?style=for-the-badge" alt="Mudar para Inglês" />
  </a>
  <img src="https://img.shields.io/badge/Portugu%C3%AAs%20(BR)-Ativo-0F4C81?style=for-the-badge" alt="Português (BR) Ativo" />
</div>

<br />

<div align="center">
  <img src="./iam-banner.svg" alt="Jimmy Santos — Identity & Access Management" width="100%" />

  <br /><br />

  <a href="https://www.linkedin.com/in/jimmydsantos/">
    <img src="https://img.shields.io/badge/LinkedIn-Conectar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/ak1ra94/enterprise-iam-lab">
    <img src="https://img.shields.io/badge/Lab%20em%20Destaque-enterprise--iam--lab-0F766E?style=for-the-badge&logo=github&logoColor=white" alt="Enterprise IAM Lab" />
  </a>
  <img src="https://img.shields.io/badge/Foco-IAM%20%26%20Active%20Directory-183153?style=for-the-badge" alt="Foco: IAM & Active Directory" />
</div>

---

## Sobre Mim

Sou **Jimmy Santos**, Técnico de Suporte de TI no setor público e graduando em Cibersegurança, focado na transição de carreira para **Identity & Access Management (IAM)**.

Minha experiência reúne **suporte e infraestrutura Windows**, **análise de risco e prevenção a fraudes** e **desenvolvimento de software** — combinação que me permite atuar em segurança de identidades com rigor operacional e mentalidade de automação.

> **Filosofia:** *Construir. Entender. Proteger. Documentar.*
> Em todos os meus repositórios, separo de forma clara o **progresso prático validado** do que está no **roadmap planejado**.

---

## Projeto em Destaque — [Enterprise IAM Lab](https://github.com/ak1ra94/enterprise-iam-lab)

**Status:** Projeto 1 (Active Directory `corp.lab`) concluído — avançando para o Módulo 3 (Automação IAM JML com PowerShell)

Laboratório corporativo isolado e reproduzível de Active Directory e IAM, criado para praticar administração de identidades, governança de menor privilégio, troubleshooting e automação com PowerShell.

### Arquitetura do Laboratório (`iam-corp-net` — `10.10.10.0/24`)

| Hostname | Sistema Operacional | Endereço IP | Função e Estado Validado | Snapshot Baseline |
|---|---|---|---|---|
| `DC01` | Windows Server 2025 Standard Eval | `10.10.10.10/24` | **Domain Controller (`corp.lab` / `CORP`) + DNS integrado ao AD** — endurecido para escutar e registrar exclusivamente em `10.10.10.10` (DNS single-homed) | `post-dcpromo-clean` (a frio) |
| `CLIENT01` | Windows 11 Enterprise Eval | `10.10.10.20/24` | **Ingressado em `corp.lab`** (`OU=Workstations`, `DomainAuthenticated`, TGT Kerberos validado via `klist`) | `post-domain-join-clean` |

### Progresso Validado e Boas Práticas
- [x] **Infraestrutura Base e Higiene de Segredos:** Imagem base reproduzível Vagrant/VirtualBox (Sysprep), rede isolada (`10.10.10.0/24`), WinRM em loopback (`:negotiate`) e injeção de segredos apenas em tempo de execução (`IAM_WINRM_PASSWORD`).
- [x] **Implantação do AD DS e Ingresso no Domínio:** Implantação do AD DS no `DC01` (`corp.lab`), hardening de DNS single-homed (`10.10.10.10`), ingresso do `CLIENT01` no domínio + troubleshooting UEFI `DXE_AP`, e validação de Kerberos (`klist`) e canal seguro (`nltest`).
- [x] **Governança, AGDLP e Delegação de Menor Privilégio:** Hierarquia de 10 OUs (`OU=Corp,DC=corp,DC=lab`), RBAC **AGDLP** para NTFS (`GG_Financeiro` -> `DL_Pasta_Financeiro_RW` -> `C:\Shares\Financeiro`) e delegação de menor privilégio de `Reset Password` para o Help Desk (`GG_HelpDesk` em `OU=Users`, validada com teste positivo `frodo.baggins` e teste negativo `Administrator` -> `Access is denied`).
- [x] **Bloqueio de Conta e Auditoria de Segurança:** `Account Lockout Policy` (`5` tentativas / `15m` / `15m`) validada com auditoria no Security Event Log (`4624`, `4625`, `4740`, `4768`, `4769`) e `Unlock-ADAccount`.

### Próximas Etapas
- [ ] Automatizar o ciclo completo Joiner/Mover/Leaver (JML) — provisionamento, offboarding e relatórios agendados de revisão de acessos em PowerShell (Módulo 3).
- [ ] Implementar cenários de identidade híbrida e governança no Microsoft Entra ID (MFA, Conditional Access, PIM — Módulo 4).

**Documentação e Artefatos:**
- **Docs:** [`architecture.md`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/docs/architecture.md) · [`winrm-setup.md`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/docs/winrm-setup.md) · [`ad-deployment.md`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/docs/ad-deployment.md) · [`ou-agdlp-delegation.md`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/docs/ou-agdlp-delegation.md)
- **Scripts:** [`demo-winrm.ps1`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/scripts/demo-winrm.ps1) · [`setup-ou-agdlp.ps1`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/scripts/setup-ou-agdlp.ps1) · [`audit-ad-security.ps1`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/scripts/audit-ad-security.ps1) · [`verify-domain-health.ps1`](https://github.com/ak1ra94/enterprise-iam-lab/blob/main/scripts/verify-domain-health.ps1)

---

## Stack Técnica e Foco

### IAM e Ambiente de Laboratório
![Windows Server](https://img.shields.io/badge/Windows%20Server%202025-0078D4?style=flat-square&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-0F4C81?style=flat-square&logo=microsoft&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=flat-square&logo=virtualbox&logoColor=white)
![Vagrant](https://img.shields.io/badge/Vagrant-1868F2?style=flat-square&logo=vagrant&logoColor=white)
![Microsoft Entra ID](https://img.shields.io/badge/Entra%20ID%20(Roadmap)-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

### Experiência Profissional e Engenharia
![Suporte Windows](https://img.shields.io/badge/Suporte%20Windows%20%26%20ITSM-1E293B?style=flat-square)
![Redes](https://img.shields.io/badge/TCP%2FIP%20%E2%80%A2%20DNS%20%E2%80%A2%20DHCP-1E293B?style=flat-square)
![Risco e Fraude](https://img.shields.io/badge/Risco%20%26%20Preven%C3%A7%C3%A3o%20a%20Fraudes-1E293B?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## Roadmap do Laboratório IAM

| Módulo | Foco Técnico | Status |
|---|---|---|
| **M0 — Infraestrutura Base** | Rede isolada (`10.10.10.0/24`), automação Vagrant/VirtualBox, WinRM e higiene de segredos | ![Concluído](https://img.shields.io/badge/Conclu%C3%ADdo-16A34A?style=flat-square) |
| **M1 — Fundamentos IAM** | AuthN/AuthZ/Accounting, ciclo JML, RBAC, menor privilégio e governança de acessos | ![Concluído](https://img.shields.io/badge/Conclu%C3%ADdo-16A34A?style=flat-square) |
| **M2 — Active Directory (`corp.lab`)** | Promoção do `DC01` e DNS single-homed, ingresso do `CLIENT01`, auditoria Kerberos/Event Log, 10 OUs, RBAC AGDLP, delegação Help Desk e GPO de Account Lockout | ![Concluído](https://img.shields.io/badge/Conclu%C3%ADdo-16A34A?style=flat-square) |
| **M3 — Automação IAM com PowerShell** | Provisionamento completo Joiner/Mover/Leaver (JML), offboarding, auditoria de contas e relatórios agendados de revisão de acessos | ![Próximo](https://img.shields.io/badge/Pr%C3%B3ximo-0284C7?style=flat-square) |
| **M4 — Identidade Híbrida e Entra ID** | Conceitos de sincronização de diretórios, MFA, Conditional Access, PIM e governança de identidade em nuvem | ![Planejado](https://img.shields.io/badge/Planejado-475569?style=flat-square) |

---

<div align="center">

**Identidade • Acesso • Governança • Automação**

[LinkedIn](https://www.linkedin.com/in/jimmydsantos/) · [Enterprise IAM Lab](https://github.com/ak1ra94/enterprise-iam-lab) · [English Version](https://github.com/ak1ra94)

<sub>Todas as configurações de laboratório e testes de segurança são realizados exclusivamente em ambientes pessoais isolados.</sub>

</div>
