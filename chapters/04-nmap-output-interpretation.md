# 04 · Nmap output interpretation

**Focus:** Service states and evidence quality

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
