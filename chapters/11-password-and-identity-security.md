# 11 · Password Attacks

**Focus:** Password storage and abuse resistance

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
