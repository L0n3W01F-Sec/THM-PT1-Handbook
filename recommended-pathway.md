# Official pathway map and study checklist

**Verified:** 20 December 2026. This list follows the public 2026 [Jr Penetration Tester learning path](https://tryhackme.com/path/outline/jrpenetrationtester) with **18 sections and 98 named rooms**. The recurring section recap activities are not included in the room count. Room and module names identify the official training resources; the revision prompts are independently written.

TryHackMe's published prerequisite guidance points learners who need basic computing or cybersecurity preparation to its Pre-Security and Cyber Security 101 pathways. Use the official pathway for the actual room content, labs and recaps.

## 01 · Start Your Cyber Security Journey

[Chapter notes](chapters/01-security-foundations.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Offensive Security Intro** — Distinguish authorized security assessment from unauthorized activity and understand scope.
- [ ] **Defensive Security Intro** — Describe prevention, detection, response and the defensive value of testing.
- [ ] **Search Skills** — Find trustworthy documentation and evaluate its date, version and authority.

- [ ] Review the section recap on TryHackMe.

## 02 · Penetration Testing Foundations

[Chapter notes](chapters/02-assessment-planning.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Guided Pentest: Web** — Explain the structure and expected evidence of an authorized web assessment.
- [ ] **Guided Pentest: Infrastructure** — Distinguish infrastructure assets, services, scan evidence and risk.
- [ ] **Dive Into Pentesting** — Explain engagement types, scope and assessment lifecycle.
- [ ] **Cyber Kill Chain** — Identify the purpose and limitations of a lifecycle model.
- [ ] **Penetration Testing Frameworks** — Select appropriate methodology and record exclusions and stopping conditions.

- [ ] Review the section recap on TryHackMe.

## 03 · Network Reconnaissance

[Chapter notes](chapters/03-network-context.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Passive Reconnaissance** — Explain publicly available network context and provenance.
- [ ] **Active Reconnaissance** — Distinguish active observations from passive research and understand authorization requirements.
- [ ] **Protocols and Servers** — Recognize common service roles, transport protocols and conventional ports.
- [ ] **Protocols and Servers 2** — Explain how secure protocol configurations, authentication and encryption reduce risk.

- [ ] Review the section recap on TryHackMe.

## 04 · Nmap

[Chapter notes](chapters/04-nmap-output-interpretation.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Nmap Live Host Discovery** — Interpret host availability and distinguish non-response from confirmed absence.
- [ ] **Nmap Basic Port Scans** — Interpret conventional port states and service labels.
- [ ] **Nmap Advanced Port Scans** — Understand scan-state ambiguity, filtering and observation-point limitations.
- [ ] **Nmap Post Port Scans** — Understand service metadata, output formats and evidence quality.

- [ ] Review the section recap on TryHackMe.

## 05 · Web Application Security Fundamentals

[Chapter notes](chapters/05-web-application-foundations.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Walking An Application** — Identify screens, roles, requests and application trust boundaries.
- [ ] **Content Discovery** — Understand exposed versus intended resources and inventory completeness.
- [ ] **Modern Web Stacks** — Differentiate browser, backend, API, identity and storage layers.
- [ ] **Web Server Attacks - I** — Understand common web server configuration weaknesses and hardening.
- [ ] **Web Server Attacks - II** — Relate server exposure, patching and permissions to security risk.

- [ ] Review the section recap on TryHackMe.

## 06 · Burp Suite

[Chapter notes](chapters/06-burp-suite-and-http-analysis.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Burp Suite: The Basics** — Understand proxy setup concepts, history and safe project handling.
- [ ] **Burp Suite: Repeater** — Explain individual request inspection and response comparison in an approved lab.
- [ ] **Burp Suite: Intruder** — Understand automated request variation conceptually, authorization and rate-limit implications.
- [ ] **Burp Suite: Other Modules** — Distinguish Decoder, Comparer and other analysis features.
- [ ] **Burp Suite: Extensions** — Review extension provenance, permissions and compatibility.

- [ ] Review the section recap on TryHackMe.

## 07 · Web Application Vulnerabilities I

[Chapter notes](chapters/07-web-vulnerability-concepts-i.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **SQL Injection Introduction** — Explain query structure, unsafe concatenation and parameterization.
- [ ] **CSRF Introduction** — Explain browser authentication context and anti-CSRF controls.
- [ ] **XSS Introduction** — Distinguish script injection contexts and contextual encoding.
- [ ] **Intro to SSRF** — Explain server-side request trust boundaries and outbound restrictions.
- [ ] **IDOR** — Differentiate authentication from object-level authorization.
- [ ] **Recruit** — Practice independently; retain only an original topic-level reflection.

- [ ] Review the section recap on TryHackMe.

## 08 · Web Application Vulnerabilities II

[Chapter notes](chapters/08-web-vulnerability-concepts-ii.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Session Management** — Recognize token lifecycle, rotation, invalidation and cookie protection.
- [ ] **Broken Authentication** — Review identity assurance, credential protection and recovery controls.
- [ ] **File Inclusion** — Explain path boundary enforcement and safe file handling.
- [ ] **Command Injection** — Describe injection risk at command execution boundaries and safer API design.
- [ ] **API Pentesting** — Understand API object and function authorization, schemas, resource limits and inventory.
- [ ] **Support** — Practice independently; record high-level learning and remediation concepts.

- [ ] Review the section recap on TryHackMe.

## 09 · Vulnerability Knowledge

[Chapter notes](chapters/09-vulnerability-knowledge.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Understanding Vulnerability Databases** — Distinguish CVE, CWE, vendor advisories and version applicability.
- [ ] **Vulnerability Scanning Tools** — Interpret scanner findings and false positives.
- [ ] **Basic Vulnerability Identification Techniques** — Understand evidence corroboration and confidence.
- [ ] **NoScope: Finding RCE** — Explain the impact of unintended execution and importance of authorized validation.
- [ ] **n8n: CVE-2025-68613** — Consult the official room and vendor guidance; record affected versions, impact and fix.
- [ ] **AD: BadSuccessor** — Understand directory permission and delegated identity risk using the assigned room and vendor guidance.
- [ ] **CVE-2026-46300: Fragnesia** — Consult assigned materials for applicability, patch status and risk.
- [ ] **CVE-2026-42945: Nginx Rift** — Review the room and vendor advisory for affected deployment conditions and mitigation.

- [ ] Review the section recap on TryHackMe.

## 10 · OWASP Top 10 (2025)

[Chapter notes](chapters/10-owasp-and-secure-design.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **OWASP Top 10 2025: IAAA Failures** — Connect identity, authentication, authorization and accountability to access risk.
- [ ] **OWASP Top 10 2025: Application Design Flaws** — Explain threat modeling, secure defaults and trust boundary design.
- [ ] **OWASP Top 10 2025: Insecure Data Handling** — Review confidentiality, integrity, data validation and cryptographic controls.

- [ ] Review the section recap on TryHackMe.

## 11 · Password Attacks

[Chapter notes](chapters/11-password-and-identity-security.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Phishing Basics** — Recognize social engineering indicators and reporting procedures.
- [ ] **Hydra** — Understand online credential-guessing risk, scope and authentication defenses.
- [ ] **Introduction to Wordlists** — Explain candidate-list concepts and the risks of weak or reused credentials.
- [ ] **Password Cracking** — Explain password hashes, salts, KDFs and offline guessing resistance.
- [ ] **Checkmate** — Complete the assigned exercise independently and write a conceptual reflection.

- [ ] Review the section recap on TryHackMe.

## 12 · Metasploit and Exploitation

[Chapter notes](chapters/12-exploitability-and-impact.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Metasploit: The Basics** — Distinguish framework module types, versions and prerequisites.
- [ ] **Metasploit: Scanning and Exploitation** — Understand assessment evidence versus proven impact and controlled validation.
- [ ] **Metasploit: Post-Exploitation** — Discuss impact, least privilege, containment and evidence integrity.
- [ ] **Metasploit: Payload Generation** — Describe payloads at a conceptual level and relevant endpoint controls.
- [ ] **Exploitation and Weaponisation** — Understand the relationship between underlying weakness, prerequisites and impact.
- [ ] **Shells & Listeners Fundamentals** — Explain process interfaces, communication directions and authorization boundaries.
- [ ] **Shell Payload Generation & Delivery** — Understand execution boundaries, network policy and endpoint defenses; use the assigned room for practical training.

- [ ] Review the section recap on TryHackMe.

## 13 · Privilege Escalation

[Chapter notes](chapters/13-host-and-privilege-boundaries.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Host-Server Configuration Reviews** — Assess configuration ownership, permissions and secure defaults.
- [ ] **Linux Privilege Escalation: Enumeration** — Understand Linux identities, permissions and local configuration evidence.
- [ ] **Linux Privilege Escalation: Basics** — Describe effective privileges and defensive least privilege controls.
- [ ] **Linux Privilege Escalation: Automation** — Understand automated review output, limitations and false positives.
- [ ] **Windows Privilege Escalation** — Explain Windows tokens, groups, ACLs and service identities.
- [ ] **Jump** — Use official practice and retain only an original high-level review.
- [ ] **Windows Jump** — Use official practice and focus on Windows access-control reasoning.

- [ ] Review the section recap on TryHackMe.

## 14 · Active Directory Security Testing Basics

[Chapter notes](chapters/14-active-directory-security.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Active Directory Basics** — Explain domains, forests, organizational units and directory objects.
- [ ] **Intro to AD Authentication** — Distinguish Kerberos, NTLM and LDAP and their purposes.
- [ ] **Intro to AD Breaching** — Understand initial access risk and preventive identity controls conceptually.
- [ ] **AD: Basic Enumeration** — Recognize directory object types and legitimate directory access boundaries.
- [ ] **AD: Authenticated Enumeration** — Understand permissions and role-based visibility in directory data.
- [ ] **Intro to Credential Harvesting** — Explain why credential exposure matters and controls that reduce it.
- [ ] **Intro to AD Lateral Movement** — Explain trust relationships, segmentation and identity protections conceptually.
- [ ] **Proxy** — Complete the assigned challenge independently; review the underlying networking and trust concepts.
- [ ] **Forward** — Complete the assigned challenge independently; reflect on permission boundaries and lessons.

- [ ] Review the section recap on TryHackMe.

## 15 · Specialized Domains

[Chapter notes](chapters/15-specialized-security-domains.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Wireless Security** — Review authentication, encryption and network isolation.
- [ ] **Mobile Application Security** — Understand app permissions, local data and server-side security.
- [ ] **Cloud Security Fundamentals** — Explain shared responsibility, identity and configuration risk.
- [ ] **LLM Pentesting** — Recognize AI trust boundaries, prompt injection, sensitive data exposure and governance controls.
- [ ] **The Blue Team Perspective** — Understand detection, incident response and evidence preservation.
- [ ] **DevSecOps Basics** — Describe secure development, dependency checks and secret management.

- [ ] Review the section recap on TryHackMe.

## 16 · Python Scripting Basics

[Chapter notes](chapters/16-python-scripting-foundations.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Python: Simple Demo** — Read and run a small local educational script.
- [ ] **Python: Core Concepts** — Understand variables, data structures, conditionals and loops.
- [ ] **Python: Building Scripts** — Use functions, input validation, error handling and local file processing.
- [ ] **Python: Pentesting Scripts** — Practice local analysis of fictional security data and reproducible reporting.

- [ ] Review the section recap on TryHackMe.

## 17 · Pentesting Methodologies and Reporting

[Chapter notes](chapters/17-reporting-and-retesting.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Threat Modeling for Pentesters** — Describe assets, trust boundaries, threat scenarios and mitigations.
- [ ] **Planning and Scoping** — Document authorized systems, methods, limits and communications.
- [ ] **Writing Pentest Reports** — Write clear, reproducible evidence, risk rationale and practical remediation.
- [ ] **Re-Testing** — Define verification criteria and document corrected or remaining issues.

- [ ] Review the section recap on TryHackMe.

## 18 · Jr Pentester Challenges

[Chapter notes](chapters/18-capstone-and-revision.md) · [Open official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)

- [ ] **Domino** — Complete the official practice challenge; record original lessons.
- [ ] **Silent Monitor** — Complete the official practice challenge; reflect on evidence quality.
- [ ] **Dead Drop** — Complete the official practice challenge; document learning gaps without results.
- [ ] **Operation Promotion** — Complete the official practice challenge; focus your review on security boundaries.
- [ ] **Operation Coldstart** — Complete the official practice challenge; review reasoning and reporting.
- [ ] **Net Sec Challenge** — Complete the official practice challenge; review network fundamentals and interpretation.
- [ ] **Interceptor** — Complete the official practice challenge; summarize concepts and corrective learning.

- [ ] Review the section recap on TryHackMe.


## Exam coverage cross-reference

The separate [PT1 exam training objectives](https://help.tryhackme.com/en/articles/11172303-pt1-training-content) are the exam coverage reference; the table below is this project's study map rather than a guarantee of exam coverage.

| Exam knowledge area | Related study sections |
| --- | --- |
| Information gathering and service identification | 03, 04, 05, 09 |
| Web application assessment | 05–10 |
| Infrastructure security | 03, 04, 09, 11, 12, 13 |
| Active Directory concepts and security | 14 |
| Vulnerability impact and host access boundaries | 09, 12, 13, 14 |
| Evidence, reporting and time planning | 02, 17, 18 |

No exam material, flags, proprietary room content or attack recipes are included. Practice each assigned lab independently and check current certification rules before using your notes during the examination.
