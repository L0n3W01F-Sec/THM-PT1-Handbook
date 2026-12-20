# 03 · Network Reconnaissance

**Focus:** DNS, protocols, addressing and service records

## Visual quick sheet

### Network layers

```mermaid
flowchart TD
  N0["Application<br/>HTTP, DNS, SSH"]
  N1["Transport<br/>TCP, UDP"]
  N2["Network<br/>IPv4, IPv6, routing"]
  N3["Link<br/>Network interfaces"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
```

### Fast reference

| Concept / indicator | Meaning | Interpretation or control |
| --- | --- | --- |
| A / AAAA | DNS address records | IPv4 / IPv6 mapping. |
| MX | Mail exchange record | Where mail is routed. |
| TCP | Connection-oriented | Reliable ordered byte stream. |
| UDP | Connectionless | Datagrams without delivery guarantees. |
| CIDR | Prefix notation | For example, /24 has 256 IPv4 addresses. |

### Tool and command reference

| Tool | Reference | Purpose |
| --- | --- | --- |
| Linux | `ip addr` | Inspect your own interface addresses. |
| Linux | `ip route` | Inspect your own routing table. |
| PowerShell | `Get-NetIPAddress` | Review configured local addresses. |
| Wireshark display filter | dns | Review DNS packets in an existing authorized capture. |

### Worked example — synthetic data

```text
Local interface output (fictional): inet 192.0.2.10/24; default via 192.0.2.1.
```

**Interpretation:** The first is an illustrative local IPv4/prefix entry; the second identifies a default next hop. These documentation addresses are not an actual test target.

**Quick self-check:** Can you distinguish a host address, a subnet prefix, a gateway and an application protocol?

Commands are local inspection or offline analysis references. Complete practical training through the corresponding authorized TryHackMe rooms.

## Practical command workbench

- [**Linux: Show local interface names and addresses in short format.**](../reference/command-workbench.md#linux-interfaces) — `ip -br addr`. Expected: Interface state and configured IP addresses.
- [**Linux: Display the local IPv4 routing table.**](../reference/command-workbench.md#linux-route) — `ip route`. Expected: Network prefixes and gateways.
- [**Linux: Show local listening TCP sockets.**](../reference/command-workbench.md#linux-listen) — `ss -ltn`. Expected: Listening addresses and ports.
- [**Linux: Show local UDP sockets bound for listening.**](../reference/command-workbench.md#linux-udp) — `ss -lun`. Expected: Local UDP addresses and ports.
- [**Linux: Resolve your own localhost using system name resolution.**](../reference/command-workbench.md#local-hostname) — `getent hosts localhost`. Expected: A loopback address such as ::1 or 127.0.0.1.
- [**DNS: Perform a simple public DNS lookup of the reserved example domain.**](../reference/command-workbench.md#dns-public-example) — `nslookup example.com`. Expected: Address records and resolver information; values may vary.
- [**DNS: Read A records for the public example domain.**](../reference/command-workbench.md#dns-dig-example) — `dig example.com A +short`. Expected: A list of IPv4 addresses, if available.
- [**PowerShell: Review your own configured interface addresses.**](../reference/command-workbench.md#windows-inet) — `Get-NetIPAddress \| Select-Object InterfaceAlias,IPAddress,PrefixLength`. Expected: Interface alias, IP address and prefix length.
- [**PowerShell: Review local TCP listeners.**](../reference/command-workbench.md#windows-listen) — `Get-NetTCPConnection -State Listen \| Select-Object LocalAddress,LocalPort`. Expected: Address and numeric port columns.
- [**TShark: Inspect DNS messages within an existing authorized packet capture.**](../reference/command-workbench.md#tshark-dns) — `tshark -r sample.pcapng -Y 'dns'`. Expected: DNS packets matching the filter.
- [**TShark: Read decoded successful HTTP responses from an existing capture.**](../reference/command-workbench.md#tshark-http) — `tshark -r sample.pcapng -Y 'http.response.code == 200'`. Expected: Packets matching the response-code filter.
- [**Wireshark display filter: Display port 8000 traffic within your existing local demo capture.**](../reference/command-workbench.md#wireshark-port) — `tcp.port == 8000`. Expected: TCP packets involving that port.
- [**Wireshark display filter: Display decoded DNS packets in your existing capture.**](../reference/command-workbench.md#wireshark-dns) — `dns`. Expected: DNS query and response rows.

Use the [command workbench](../reference/command-workbench.md) for setup and troubleshooting and [study suggestions](../reference/study-suggestions.md) for revision priorities.

## Official pathway rooms

The room names below follow the [official learning path](https://tryhackme.com/path/outline/jrpenetrationtester); the focus notes are original revision prompts, not room solutions.

- **Passive Reconnaissance** — Explain publicly available network context and provenance.
- **Active Reconnaissance** — Distinguish active observations from passive research and understand authorization requirements.
- **Protocols and Servers** — Recognize common service roles, transport protocols and conventional ports.
- **Protocols and Servers 2** — Explain how secure protocol configurations, authentication and encryption reduce risk.

## Concepts

### CIDR
A prefix expresses network size. A /24 IPv4 subnet has 256 addresses before reserved and network-specific exclusions.

### DNS
A and AAAA map names to IPv4 and IPv6; CNAME aliases names; MX lists mail exchangers; TXT carries text; PTR provides reverse mapping.

### TCP and UDP
TCP is connection-oriented and provides reliable delivery; UDP sends datagrams without delivery guarantees.

### Service identity
A port or banner is a clue, not conclusive evidence of application identity or version.

## Practice prompt

Review a synthetic asset inventory and label observed facts versus assumptions.

## Check your understanding

**Question:** Does port 443 prove HTTPS is running?

<details><summary>Answer</summary>

No. Protocols and ports are conventions, so corroborate identity.

</details>

[Back to handbook](../README.md) · [Official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)
