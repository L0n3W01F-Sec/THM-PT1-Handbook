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

## Practical command workbench

- [**Linux: Show local interface names and addresses in short format.**](../reference/command-workbench.md#linux-interfaces) — `ip -br addr`. Expected: Interface state and configured IP addresses.
- [**Linux: Show local listening TCP sockets.**](../reference/command-workbench.md#linux-listen) — `ss -ltn`. Expected: Listening addresses and ports.
- [**Linux: Show local UDP sockets bound for listening.**](../reference/command-workbench.md#linux-udp) — `ss -lun`. Expected: Local UDP addresses and ports.
- [**Nmap: Check the installed Nmap release.**](../reference/command-workbench.md#nmap-version) — `nmap --version`. Expected: Version, platform and build information.
- [**Nmap: Verify a single known listener on your own running loopback demo.**](../reference/command-workbench.md#nmap-loopback) — `nmap -sT -p 8000 127.0.0.1`. Expected: 8000/tcp open if the demo is running; otherwise closed.
- [**Nmap: Read installed command-line reference.**](../reference/command-workbench.md#nmap-help) — `nmap --help`. Expected: Option summaries.
- [**PowerShell: Review your own configured interface addresses.**](../reference/command-workbench.md#windows-inet) — `Get-NetIPAddress \| Select-Object InterfaceAlias,IPAddress,PrefixLength`. Expected: Interface alias, IP address and prefix length.
- [**PowerShell: Review local TCP listeners.**](../reference/command-workbench.md#windows-listen) — `Get-NetTCPConnection -State Listen \| Select-Object LocalAddress,LocalPort`. Expected: Address and numeric port columns.
- [**Wireshark display filter: Display port 8000 traffic within your existing local demo capture.**](../reference/command-workbench.md#wireshark-port) — `tcp.port == 8000`. Expected: TCP packets involving that port.

Use the [command workbench](../reference/command-workbench.md) for setup and troubleshooting and [study suggestions](../reference/study-suggestions.md) for revision priorities.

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
