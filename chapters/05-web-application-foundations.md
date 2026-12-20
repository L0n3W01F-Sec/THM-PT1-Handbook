# 05 · Web Application Security Fundamentals

**Focus:** HTTP, browser behavior and modern stacks

## Official pathway rooms

The room names below follow the [official learning path](https://tryhackme.com/path/outline/jrpenetrationtester); the focus notes are original revision prompts, not room solutions.

- **Walking An Application** — Identify screens, roles, requests and application trust boundaries.
- **Content Discovery** — Understand exposed versus intended resources and inventory completeness.
- **Modern Web Stacks** — Differentiate browser, backend, API, identity and storage layers.
- **Web Server Attacks - I** — Understand common web server configuration weaknesses and hardening.
- **Web Server Attacks - II** — Relate server exposure, patching and permissions to security risk.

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
