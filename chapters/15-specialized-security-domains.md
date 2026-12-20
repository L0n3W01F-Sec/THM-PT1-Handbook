# 15 · Specialized Domains

**Focus:** Wireless, mobile, cloud, AI and development

## Visual quick sheet

### AI system trust boundary

```mermaid
flowchart LR
  N0["User<br/>Untrusted request"]
  N1["AI assistant<br/>Deliberate analysis"]
  N2["Policy gate<br/>Enforce permissions"]
  N3["Tool<br/>Approved action"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
```

### Fast reference

| Concept / indicator | Meaning | Interpretation or control |
| --- | --- | --- |
| Wireless | Authentication / encryption | Protect network access and isolate clients. |
| Mobile | Local storage / network trust | Review sensitive data and server-side enforcement. |
| Cloud | Shared responsibility | Identify customer vs provider control ownership. |
| AI | Trust and agency | Restrict permissions, protect data and apply approval. |
| DevSecOps | Secure development | Dependency, configuration and secret checks. |

### Tool and command reference

| Tool | Reference | Purpose |
| --- | --- | --- |
| Code repository | `git diff` | Review your own proposed changes before sharing. |
| OWASP | AI / LLM security resources | Study AI-specific risk categories. |
| Cloud provider docs | Shared responsibility | Check control ownership for the selected service. |

### Worked example — synthetic data

```text
A fictional AI assistant may suggest a configuration change, but a separate approval gate decides whether a privileged tool may execute it.
```

**Interpretation:** This separates advisory reasoning from authorization and execution; the policy gate is a distinct control.

**Quick self-check:** Can you draw a trust boundary and identify who owns the control at each boundary?

Commands are local inspection or offline analysis references. Complete practical training through the corresponding authorized TryHackMe rooms.

## Practical command workbench

- [**TShark: Inspect DNS messages within an existing authorized packet capture.**](../reference/command-workbench.md#tshark-dns) — `tshark -r sample.pcapng -Y 'dns'`. Expected: DNS packets matching the filter.
- [**TShark: Read decoded successful HTTP responses from an existing capture.**](../reference/command-workbench.md#tshark-http) — `tshark -r sample.pcapng -Y 'http.response.code == 200'`. Expected: Packets matching the response-code filter.
- [**Git: Summarize currently modified tracked files in your own clone.**](../reference/command-workbench.md#git-diff) — `git diff --stat`. Expected: File paths and change counts.

Use the [command workbench](../reference/command-workbench.md) for setup and troubleshooting and [study suggestions](../reference/study-suggestions.md) for revision priorities.

## Official pathway rooms

The room names below follow the [official learning path](https://tryhackme.com/path/outline/jrpenetrationtester); the focus notes are original revision prompts, not room solutions.

- **Wireless Security** — Review authentication, encryption and network isolation.
- **Mobile Application Security** — Understand app permissions, local data and server-side security.
- **Cloud Security Fundamentals** — Explain shared responsibility, identity and configuration risk.
- **LLM Pentesting** — Recognize AI trust boundaries, prompt injection, sensitive data exposure and governance controls.
- **The Blue Team Perspective** — Understand detection, incident response and evidence preservation.
- **DevSecOps Basics** — Describe secure development, dependency checks and secret management.

## Concepts

### Wireless and mobile
Understand authentication, encryption, isolation, permission boundaries and application data storage.

### Cloud
Shared responsibility separates provider duties from customer identity, data and configuration responsibilities.

### AI security
Trust boundaries, prompt injection, excessive agency and sensitive data disclosure are relevant; constrain privileges and use approval for sensitive actions.

### DevSecOps
Integrate dependency checks, secret detection, secure code review and configuration validation into development.

## Practice prompt

Draw a fictional AI assistant trust boundary with human approval for sensitive operations.

## Check your understanding

**Question:** Does provider certification establish security of customer configurations?

<details><summary>Answer</summary>

No. Customer-controlled identity and configuration remain separate responsibilities.

</details>

[Back to handbook](../README.md) · [Official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)
