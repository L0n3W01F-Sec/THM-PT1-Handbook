# 13 · Privilege Escalation

**Focus:** Linux and Windows permissions

## Official pathway rooms

The room names below follow the [official learning path](https://tryhackme.com/path/outline/jrpenetrationtester); the focus notes are original revision prompts, not room solutions.

- **Host-Server Configuration Reviews** — Assess configuration ownership, permissions and secure defaults.
- **Linux Privilege Escalation: Enumeration** — Understand Linux identities, permissions and local configuration evidence.
- **Linux Privilege Escalation: Basics** — Describe effective privileges and defensive least privilege controls.
- **Linux Privilege Escalation: Automation** — Understand automated review output, limitations and false positives.
- **Windows Privilege Escalation** — Explain Windows tokens, groups, ACLs and service identities.
- **Jump** — Use official practice and retain only an original high-level review.
- **Windows Jump** — Use official practice and focus on Windows access-control reasoning.

## Concepts

### Linux ownership
Files have owner, group and permission bits. Review intended access and least privilege.

### Windows identities
Local and domain accounts, groups, access tokens and ACLs determine effective permissions.

### Services and tasks
Background processes execute under particular identities; protect their files and configuration.

### Reducing privilege risk
Patch hosts, review ACLs, restrict administrative access, isolate service accounts and retain audit records.

## Practice prompt

Interpret -rw-r-----: owner read/write, group read, other users no access.

## Check your understanding

**Question:** Does membership in an administrator group always mean a process is elevated?

<details><summary>Answer</summary>

No. The current token and OS controls determine effective access.

</details>

[Back to handbook](../README.md) · [Official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)
