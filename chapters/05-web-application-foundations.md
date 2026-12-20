# 05 · Web application foundations

**Focus:** HTTP, browser behavior and modern stacks

## Concepts

### HTTP
Requests contain a method, path, headers and possibly a body; responses contain status, headers and content.

### Status codes
200 success; 301/302 redirect; 401 authentication required or invalid; 403 forbidden; 404 missing; 429 rate limiting; 5xx server failure.

### Origins and CORS
An origin is scheme, host and port. CORS governs browser access to cross-origin responses and does not replace authorization.

### Architecture
Separate browser frontend, APIs, identity providers, data stores and third-party services. Map trust boundaries.

## Practice prompt

Review a synthetic response: Content-Type: application/json; Cache-Control: no-store. Explain the role of each header.

## Check your understanding

**Question:** Does hiding a button enforce access control?

<details><summary>Answer</summary>

No. The server must make the authorization decision.

</details>

[Back to handbook](../README.md) · [Official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)
