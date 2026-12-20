# 03 · Network context

**Focus:** DNS, protocols, addressing and service records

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
