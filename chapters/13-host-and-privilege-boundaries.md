# 13 · Host and privilege boundaries

**Focus:** Linux and Windows permissions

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
