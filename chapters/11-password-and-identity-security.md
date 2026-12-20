# 11 · Password and identity security

**Focus:** Password storage and abuse resistance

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
