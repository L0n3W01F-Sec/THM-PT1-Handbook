# 13 · Privilege Escalation

**Focus:** Linux and Windows permissions

## Visual quick sheet

### Identity and permissions

```mermaid
flowchart LR
  N0["Account<br/>Identity"]
  N1["Group / token<br/>Effective context"]
  N2["ACL / mode<br/>Access policy"]
  N3["File or service<br/>Resource"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
```

### Fast reference

| Concept / indicator | Meaning | Interpretation or control |
| --- | --- | --- |
| Linux -rw-r----- | Owner RW, group R | Others have no access. |
| Linux uid/gid | Identity/group | Check effective local permissions. |
| Windows access token | Current identity and privileges | Group membership alone is not elevation. |
| ACL | Object access rules | Review owner, allow/deny and inheritance. |
| Service identity | Execution context | Separate service and administrative accounts. |

### Tool and command reference

| Tool | Reference | Purpose |
| --- | --- | --- |
| Linux | `id` | Display your own current identity and groups. |
| Linux | `ls -la` | Inspect permissions of local files. |
| Linux | `stat notes.txt` | Review metadata on your own file. |
| PowerShell | `Get-Acl .; otes.txt` | Inspect your own file's access rules. |
| PowerShell | `Get-Service` | Review local service names and states. |

### Worked example — synthetic data

```text
Local sample file: -rw-r-----  owner=student  group=reviewers  notes.txt
```

**Interpretation:** Owner may read/write, reviewers may read, and other users have no access.

**Quick self-check:** Can you explain ownership and effective access rather than merely recognizing a permission string?

Commands are local inspection or offline analysis references. Complete practical training through the corresponding authorized TryHackMe rooms.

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
