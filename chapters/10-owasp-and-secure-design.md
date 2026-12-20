# 10 · OWASP Top 10 (2025)

**Focus:** Risk categories and controls

## Visual quick sheet

### Security control map

```mermaid
flowchart LR
  N0["Identity<br/>Enforce access"]
  N1["Design<br/>Define boundaries"]
  N2["Data<br/>Protect and validate"]
  N3["Operations<br/>Maintain and monitor"]
```

### Fast reference

| Concept / indicator | Meaning | Interpretation or control |
| --- | --- | --- |
| Access control | Unauthorized resource access | Policy checks on each request. |
| Configuration | Unsafe defaults | Remove unused features and harden settings. |
| Injection | Untrusted input interpretation | Safe APIs, parameterization, encoding. |
| Cryptography | Sensitive information exposure | Appropriate encryption and key management. |
| Supply chain | Untrusted dependencies | Provenance, maintenance and dependency review. |

### Tool and command reference

| Tool | Reference | Purpose |
| --- | --- | --- |
| OWASP | OWASP Top 10 (2025) | Use the official category list for exact naming. |
| Report template | CWE / OWASP category | Record weakness and relevant control. |

### Worked example — synthetic data

```text
A demo API trusts a UI role selector but lacks server-side entitlement checks.
```

**Interpretation:** Identify access control as the weakness and propose server-side authorization, then document verification criteria.

**Quick self-check:** Can you distinguish a category, observable issue and preventive control?

Commands are local inspection or offline analysis references. Complete practical training through the corresponding authorized TryHackMe rooms.

## Practical command workbench

- [**OpenSSL: Check installed cryptographic tool version.**](../reference/command-workbench.md#openssl-version) — `openssl version`. Expected: OpenSSL release information.

Use the [command workbench](../reference/command-workbench.md) for setup and troubleshooting and [study suggestions](../reference/study-suggestions.md) for revision priorities.

## Official pathway rooms

The room names below follow the [official learning path](https://tryhackme.com/path/outline/jrpenetrationtester); the focus notes are original revision prompts, not room solutions.

- **OWASP Top 10 2025: IAAA Failures** — Connect identity, authentication, authorization and accountability to access risk.
- **OWASP Top 10 2025: Application Design Flaws** — Explain threat modeling, secure defaults and trust boundary design.
- **OWASP Top 10 2025: Insecure Data Handling** — Review confidentiality, integrity, data validation and cryptographic controls.

## Concepts

### Identity and access
Enforce intended permissions across users, roles, objects and actions.

### Secure design
Define trust boundaries, least privilege and safe default configuration.

### Data handling
Protect sensitive data, validate input and manage cryptographic keys.

### Supply chain and operations
Review dependency provenance, updates, logging and response processes; consult official OWASP for current categories.

## Practice prompt

Map a fictional access control failure to a relevant OWASP category and write a preventive control.

## Check your understanding

**Question:** Does passing an OWASP checklist prove security?

<details><summary>Answer</summary>

No. Checklists improve coverage but cannot establish absence of every weakness.

</details>

[Back to handbook](../README.md) · [Official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)
