# 14 · Active Directory security

**Focus:** Directory objects, authentication and trust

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
