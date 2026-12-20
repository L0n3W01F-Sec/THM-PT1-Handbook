# 11 · Password Attacks

**Focus:** Password storage and abuse resistance

## Visual quick sheet

### Password storage and verification

```mermaid
flowchart LR
  N0["Password<br/>Input"]
  N1["Salt + KDF<br/>Slow derivation"]
  N2["Digest<br/>Protected storage"]
  N3["Compare<br/>Verify identity"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
```

### Fast reference

| Concept / indicator | Meaning | Interpretation or control |
| --- | --- | --- |
| Hash | One-way digest concept | Do not call it encryption. |
| Salt | Per-secret random value | Reduces precomputed/reused digest benefit. |
| KDF | Costed derivation | Use suitable password-specific schemes. |
| MFA | Additional factor | Reduces reliance on password alone. |
| Failed sign-ins | Monitoring signal | Review pattern, context and business impact. |

### Tool and command reference

| Tool | Reference | Purpose |
| --- | --- | --- |
| Identity provider | Authentication logs | Review fictional failures, lockouts and event context. |
| Password manager | Unique credentials | Use a different strong password for each account. |

### Worked example — synthetic data

```text
Synthetic log summary: 18 failed sign-ins across 12 accounts in a short window; successful sign-ins not established.
```

**Interpretation:** This is an investigation indicator, not proof of a specific actor or compromise. Check monitoring, MFA and recovery controls.

**Quick self-check:** Can you explain hashing, salting, KDFs, MFA and abuse detection without confusing them?

Commands are local inspection or offline analysis references. Complete practical training through the corresponding authorized TryHackMe rooms.

## Practical command workbench

- [**Linux: Find matching lines in the included fictional log.**](../reference/command-workbench.md#grep-log) — `grep -in 'error' sample.log`. Expected: The line containing ERROR and its line number.
- [**Linux: Count the fictional failed-login lines.**](../reference/command-workbench.md#grep-count) — `grep -ic 'failed' sample.log`. Expected: 2
- [**PowerShell: Analyze included fictional failed authentication lines.**](../reference/command-workbench.md#windows-log) — `Select-String -Path .\sample.log -Pattern 'FAILED'`. Expected: Two matching records.
- [**OpenSSL: Check installed cryptographic tool version.**](../reference/command-workbench.md#openssl-version) — `openssl version`. Expected: OpenSSL release information.
- [**Hashcat: Check installed password-audit tool version.**](../reference/command-workbench.md#hashcat-version) — `hashcat --version`. Expected: Tool version.

Use the [command workbench](../reference/command-workbench.md) for setup and troubleshooting and [study suggestions](../reference/study-suggestions.md) for revision priorities.

## Official pathway rooms

The room names below follow the [official learning path](https://tryhackme.com/path/outline/jrpenetrationtester); the focus notes are original revision prompts, not room solutions.

- **Phishing Basics** — Recognize social engineering indicators and reporting procedures.
- **Hydra** — Understand online credential-guessing risk, scope and authentication defenses.
- **Introduction to Wordlists** — Explain candidate-list concepts and the risks of weak or reused credentials.
- **Password Cracking** — Explain password hashes, salts, KDFs and offline guessing resistance.
- **Checkmate** — Complete the assigned exercise independently and write a conceptual reflection.

## Concepts

### Hashing versus encryption
Hashes are one-way digests; encryption is reversible with a key. Password storage requires dedicated salted password KDFs.

### Password policy
Favor adequate length, unique passwords, breached-password screening and MFA.

### Authentication abuse
Brute force uses many candidates; spraying spreads limited guesses across accounts; credential stuffing reuses known leaked pairs. Understand indicators and defenses.

### Defenses
Apply MFA, rate limits, secure recovery, monitoring and safe secret storage.

## Practice prompt

Review a fictional log summary showing failed sign-ins across multiple accounts. Explain why the pattern deserves investigation.

## Check your understanding

**Question:** Why is a fast general-purpose hash inappropriate on its own for password storage?

<details><summary>Answer</summary>

It permits inexpensive candidate comparison; a salted password KDF increases comparison cost.

</details>

[Back to handbook](../README.md) · [Official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)
