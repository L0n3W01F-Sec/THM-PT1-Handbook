# 04 · Nmap

**Focus:** Service states and evidence quality

## Visual quick sheet

### Nmap state comparison

```mermaid
flowchart LR
  N0["Open<br/>Listener observed"]
  N1["Closed<br/>No listener observed"]
  N2["Filtered<br/>Result inconclusive"]
```

### Fast reference

| Concept / indicator | Meaning | Interpretation or control |
| --- | --- | --- |
| open | Listener observed | Record protocol and observation point. |
| closed | No listener observed | Not proof that every service is absent. |
| filtered | Classification blocked | Record visibility limitation. |
| open\|filtered | Ambiguous state | Do not treat as definitely open. |
| Service label | Identification hint | Cross-check with authoritative asset data. |

### Tool and command reference

| Tool | Reference | Purpose |
| --- | --- | --- |
| Nmap | `nmap --version` | Check which installed release you use. |
| Nmap | `nmap --help` | Read supported option documentation. |
| Linux | `ss -tuln` | Compare listening ports on your own machine with your local asset notes. |

### Worked example — synthetic data

```text
Synthetic output:
22/tcp   open       ssh
443/tcp  open       https
3389/tcp filtered   ms-wbt-server
```

**Interpretation:** Only the first two are observed as open from this viewpoint. The service names are hints; 3389 remains uncertain.

**Quick self-check:** Can you explain every state without treating an open port as a vulnerability?

Commands are local inspection or offline analysis references. Complete practical training through the corresponding authorized TryHackMe rooms.

## Official pathway rooms

The room names below follow the [official learning path](https://tryhackme.com/path/outline/jrpenetrationtester); the focus notes are original revision prompts, not room solutions.

- **Nmap Live Host Discovery** — Interpret host availability and distinguish non-response from confirmed absence.
- **Nmap Basic Port Scans** — Interpret conventional port states and service labels.
- **Nmap Advanced Port Scans** — Understand scan-state ambiguity, filtering and observation-point limitations.
- **Nmap Post Port Scans** — Understand service metadata, output formats and evidence quality.

## Concepts

### States
Open means a listener responded; closed means no listener was observed; filtered means network behavior or filtering prevented classification.

### Ambiguity
Open|filtered does not mean definitely open. Document limitations rather than assuming absence from a timeout.

### Service labels
Scanner guesses can be inaccurate behind proxies and firewalls. Compare against authoritative asset records.

### Output
Human-readable data supports review; structured formats support inventory comparison.

## Practice prompt

Synthetic results: 22/tcp open ssh; 443/tcp open https; 3389/tcp filtered. The first two are observed listeners; the third is inconclusive.

## Check your understanding

**Question:** Why is filtered not proof of a secure host?

<details><summary>Answer</summary>

It only describes visibility from the observation point.

</details>

[Back to handbook](../README.md) · [Official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)
