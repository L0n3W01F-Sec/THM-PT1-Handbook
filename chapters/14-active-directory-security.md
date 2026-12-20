# 14 · Active Directory Security Testing Basics

**Focus:** Directory objects, authentication and trust

## Official pathway rooms

The room names below follow the [official learning path](https://tryhackme.com/path/outline/jrpenetrationtester); the focus notes are original revision prompts, not room solutions.

- **Active Directory Basics** — Explain domains, forests, organizational units and directory objects.
- **Intro to AD Authentication** — Distinguish Kerberos, NTLM and LDAP and their purposes.
- **Intro to AD Breaching** — Understand initial access risk and preventive identity controls conceptually.
- **AD: Basic Enumeration** — Recognize directory object types and legitimate directory access boundaries.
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
