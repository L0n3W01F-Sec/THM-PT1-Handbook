# 14 · Active Directory Security Testing Basics

**Focus:** Directory objects, authentication and trust

## Visual quick sheet

### Directory security relationships

```mermaid
flowchart LR
  N0["Domain user<br/>Principal"]
  N1["Group<br/>Membership"]
  N2["Access rule<br/>Permission"]
  N3["Resource<br/>Allowed action"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
```

### Fast reference

| Concept / indicator | Meaning | Interpretation or control |
| --- | --- | --- |
| Domain | Identity and resource boundary | Directory administration and policies. |
| OU | Administrative grouping | Policy/delegation organization. |
| Kerberos | Ticket-based authentication | TGT and service ticket concepts. |
| NTLM | Challenge-response authentication | Legacy authentication risk and protections. |
| LDAP | Directory access protocol | Search/read access governed by permissions. |
| SPN | Service instance identifier | Maps service identity for authentication. |
| ACL / delegation | Effective authorization | Review intended permission and least privilege. |

### Tool and command reference

| Tool | Reference | Purpose |
| --- | --- | --- |
| Microsoft AD concepts | Domain, OU, trust | Review official directory architecture. |
| BloodHound | Relationship graph view | Interpret a fictional relationship graph; a path is not proof of compromise. |
| Windows PowerShell | `whoami` | Identify the current local session account. |

### Worked example — synthetic data

```text
Fictional graph: User A → MemberOf → Reviewers → ReadPermission → Document B.
```

**Interpretation:** The shown relationship indicates read entitlement, not write permission or administrative access.

**Quick self-check:** Can you distinguish authentication protocols, directory queries and ACL decisions?

Commands are local inspection or offline analysis references. Complete practical training through the corresponding authorized TryHackMe rooms.

## Practical command workbench

- [**Linux: Display the identity and groups of your current local account.**](../reference/command-workbench.md#linux-id) — `id`. Expected: UID, GID and supplementary groups.
- [**PowerShell: Display your current identity on your own Windows computer.**](../reference/command-workbench.md#windows-identity) — `whoami`. Expected: Computer or domain prefix and account name.
- [**PowerShell: Review owner and permissions of the included local notes file.**](../reference/command-workbench.md#windows-acl) — `Get-Acl .\notes.txt \| Format-List Owner,AccessToString`. Expected: Owner and access rules.

Use the [command workbench](../reference/command-workbench.md) for setup and troubleshooting and [study suggestions](../reference/study-suggestions.md) for revision priorities.

## Official pathway rooms

The room names below follow the [official learning path](https://tryhackme.com/path/outline/jrpenetrationtester); the focus notes are original revision prompts, not room solutions.

- **Active Directory Basics** — Explain domains, forests, organizational units and directory objects.
- **Intro to AD Authentication** — Distinguish Kerberos, NTLM and LDAP and their purposes.
- **Intro to AD Breaching** — Understand initial access risk and preventive identity controls conceptually.
- **[AD: Basic Enumeration](../room-cards/14-04.md)** — Detailed room cheat sheet (Tasks 1–6), command references, port chart, output interpretation, troubleshooting and review questions.
- **AD: Authenticated Enumeration** — Understand permissions and role-based visibility in directory data.
- **Intro to Credential Harvesting** — Explain why credential exposure matters and controls that reduce it.
- **Intro to AD Lateral Movement** — Explain trust relationships, segmentation and identity protections conceptually.
- **Proxy** — Complete the assigned challenge independently; review the underlying networking and trust concepts.
- **Forward** — Complete the assigned challenge independently; reflect on permission boundaries and lessons.

## Concepts

### Structure
Domains organize identities and resources; organizational units support administration; forests define a broader trust and schema boundary.

### Kerberos
A ticket-based authentication protocol. A ticket-granting ticket supports requesting service tickets; SPNs identify service instances.

### NTLM and LDAP
NTLM is a challenge-response authentication family; LDAP is a protocol for directory access.

### Relationships
Groups, ACLs, delegation and trusts influence effective access. BloodHound displays directory relationships as a graph; a path is a hypothesis, not proof.

### Defensive priorities
Protect privileged identities, review delegation and permissions, use managed service accounts and monitor anomalous authentication.

## Practice prompt

Interpret the fictional graph User → MemberOf → Group → ReadPermission → Document. It does not establish write access.

## Check your understanding

**Question:** What is the difference between an SPN and a service account?

<details><summary>Answer</summary>

An SPN identifies a service instance; a service account is a principal under which a service can operate.

</details>

[Back to handbook](../README.md) · [Official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)
