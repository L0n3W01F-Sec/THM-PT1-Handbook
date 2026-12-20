# 05 · Web Application Security Fundamentals

**Focus:** HTTP, browser behavior and modern stacks

## Visual quick sheet

### Application trust boundaries

```mermaid
flowchart LR
  N0["Browser<br/>Untrusted input"]
  N1["API / backend<br/>Validate and authorize"]
  N2["Data store<br/>Enforce data access"]
  N0 --> N1
  N1 --> N2
```

### Fast reference

| Concept / indicator | Meaning | Interpretation or control |
| --- | --- | --- |
| 200 | Success | Does not itself establish proper authorization. |
| 401 | Authentication required/invalid | Identity context missing or invalid. |
| 403 | Forbidden | Server refused the action. |
| 404 | Not found | Resource unavailable or intentionally concealed. |
| 429 | Rate limit | Back off and respect scope. |
| 5xx | Server error | Collect evidence; do not assume a security flaw. |

### Tool and command reference

| Tool | Reference | Purpose |
| --- | --- | --- |
| curl (own local demo) | `curl -I http://localhost:8000` | Inspect response headers from your own running demo server. |
| Browser DevTools | Network tab | Inspect requests, methods, status and headers for your own demo page. |
| Browser DevTools | Application tab | Review cookies and local storage without exporting secrets. |

### Worked example — synthetic data

```text
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store
```

**Interpretation:** The response succeeded, uses JSON, and requests that caches not store it. These headers are observations, not proof of business authorization.

**Quick self-check:** Given an HTTP message, can you point to method, path, status, headers and body?

Commands are local inspection or offline analysis references. Complete practical training through the corresponding authorized TryHackMe rooms.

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
