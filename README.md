<div align="center">

# Oludemi Joshua

**Cloud Security Engineer at Nexora · Lagos, Nigeria**

Cybersecurity Analyst · Cloud Security · Identity & Access Management · Security Automation

<a href="https://www.linkedin.com/in/oludemi-joshua-b6b59141b"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:youngfrezy16@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-16203A?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://www.instagram.com/oludemi_joshua/"><img src="https://img.shields.io/badge/Instagram-Follow-E4405F?style=flat-square&logo=instagram&logoColor=white" alt="Instagram"></a>

</div>

---

I build security systems as code and document how they behave under real conditions: **cloud honeypots that feed MITRE-mapped detections**, identity automation with safety gates, and an AI-assisted SOC platform. I document what works and where the limits are.

**Open to:** SOC Analyst · Cloud Security Analyst · IAM and Security Automation · Cloud Security Engineering

---

## Featured projects

| Project | Focus | Status |
|---|---|---|
| [**Azure Honeypot & SOC Lab (V2)**](https://github.com/Bigsnack7/Honeypot-SOC_Lab.V2) | Sentinel detections, SOAR, Bicep | Complete |
| [**ADAutoX: AD Automation Toolkit**](https://github.com/Bigsnack7/AD_PS-automation) | Guarded AD provisioning and auditing | Validated in lab |
| [**Terraform AWS Honeypot Lab**](https://github.com/Bigsnack7/Terraform-Honeypot_Lab) | CloudWatch investigations, Terraform | Dev deployed |
| [**HEX WATCH CIPHER**](https://github.com/Bigsnack7/hex-watch-cipher) | Browser-based encryption | Complete |

### Azure Honeypot & SOC Lab (V2)
`Azure` `Microsoft Sentinel` `Bicep` `KQL` `Logic Apps` `GitHub Actions`

A SOC lab defined entirely as code. Three internet-facing decoys (Windows RDP, Cowrie SSH, web) send telemetry to Microsoft Sentinel, which runs MITRE-mapped detections, threat-intelligence enrichment, and an automated SOAR playbook.

- **Containment:** isolated VNet with outbound internet denied, so a compromised decoy cannot attack other systems.
- **Reliability:** pipeline-health rules, added after a real three-day silent log outage went undetected.
- **Visibility:** Sentinel workbook with a MITRE ATT&CK heat map and an attack geo map.

### Active Directory Automation Toolkit (ADAutoX)
`PowerShell` `Active Directory` `Audit logging`

Guarded automation for AD provisioning, user lifecycle, and security reporting, packaged as the `ADAutoX` module. Built alongside my IAM work and validated in a Windows Server lab.

- **Staged bulk provisioning:** preflight, provision, verify, report.
- **Safety controls:** `-WhatIf` previews, destructive-operation gates, protected-account checks, and rollback.
- **Auditability:** JSONL audit trail, plus scans for locked-out, inactive, and password-never-expires accounts.
- **Quality:** offline test suite and manual evidence from the lab.

### Terraform AWS Honeypot Lab
`AWS` `Terraform` `CloudWatch` `GitHub Actions (OIDC)`

Isolated Linux (Cowrie), web (Flask), and Windows RDP honeypots deployed with Terraform, with CloudWatch and CloudTrail logging, Sysmon telemetry, and nine version-controlled Logs Insights investigation queries. Plan, apply, and destroy run as separate workflows with remote state protection.

> **Status:** dev environment deployed, with runtime evidence for Linux, web, and Windows telemetry. Detection-query and Windows event validation is ongoing.

### HEX WATCH CIPHER
`JavaScript` `Web Crypto API`

Browser-based file and message encryption with no backend and no uploads. Uses AES-256-GCM, RSA-OAEP hybrid encryption, PBKDF2 key derivation, and HMAC integrity checks.

<details>
<summary><b>Enterprise Network Security Lab</b> (Cisco Packet Tracer)</summary>
<br>

Enterprise network simulation covering VLANs and inter-VLAN routing, OSPF, HSRP redundancy, ACLs and segmentation, EtherChannel, Spanning Tree, DHCP relay, NAT, and wireless.

</details>

---

## Currently building

### HEX WATCH: AI-native SOC platform
`Python` `FastAPI` `React` `Redis` `Rust` `C++` `WebSockets` `LangGraph` `Redpanda`

A security operations platform covering the full investigation lifecycle. It handles event ingestion, alert correlation, incident management, investigation workflows, and AI-assisted analysis.

```mermaid
flowchart LR
    A[Ingestion] --> B[Detection] --> C[Correlation] --> D[Investigation] --> E[Automation] --> F[AI assistance]
```

> **Status:** active development.

---

## Open-source contributions

| Project | Stack | Contribution |
|---|---|---|
| **HashGuard** | Python, file integrity monitoring | Authentication hardening, scheduled integrity scans, event status tracking, automated tests, CI improvements |
| **SCOUT-X** | Python, FastAPI, authenticated telemetry | Telemetry authentication, replay protection, input and GPS consistency validation, dashboard authentication, adversarial testing, CI improvements |

---

## Skills

| Domain | Tools & concepts |
|---|---|
| **Security operations** | SOC operations, detection engineering, MITRE ATT&CK mapping, threat hunting |
| **Cloud security** | AWS, Azure, Microsoft Sentinel |
| **Detection & investigation** | KQL, CloudWatch Logs Insights |
| **Infrastructure as code** | Terraform, Bicep, GitHub Actions (OIDC) |
| **Identity & access** | Active Directory, IAM, PowerShell |
| **Networking** | TCP/IP, VLANs, OSPF, HSRP, ACLs, NAT |
| **Development** | Python, PowerShell, JavaScript, FastAPI |
| **Cryptography** | AES-GCM, RSA-OAEP, HMAC, PBKDF2 |

---

## Certifications & education

| | |
|---|---|
| **Earned** | Microsoft SC-900 · AWS Solutions Architect Associate · HashiCorp Certified: Terraform Associate (004) · Microsoft SC-500 |
| **In progress** | CompTIA Security+ (SY0-701) · Microsoft SC-200 |
| **Education** | BSc Cybersecurity, Airforce Institute of Science and Technology (2022 to 2026), Second Class Upper 4.34 |
| **Training** | Centri Blue Team Junior Analyst · Cisco Python Essentials 1 · Cisco Networking Basics · Ethical Hacking Essentials · Vulnerability Management · Threat Hunting · Digital Forensics · OSINT |

---

<div align="center">

Open to collaborating on practical security engineering and open-source security projects.

</div>
