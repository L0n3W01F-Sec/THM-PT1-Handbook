# 06 · Burp Suite

**Focus:** Message inspection and evidence

## Visual quick sheet

### HTTP message review

```mermaid
flowchart LR
  N0["Client<br/>HTTP request"]
  N1["Proxy<br/>Observe evidence"]
  N2["Server<br/>HTTP response"]
  N0 --> N1
  N1 --> N2
```

### Fast reference

| Concept / indicator | Meaning | Interpretation or control |
| --- | --- | --- |
| Proxy / HTTP history | Observed browser traffic | Find request-response pairs. |
| Repeater | Individual message review | Compare responses in your assigned lab. |
| Decoder | Encoding conversion | Do not confuse encoding with encryption. |
| Comparer | Difference view | Separate meaningful changes from noise. |
| Extensions | Tool capabilities | Check publisher trust and compatibility. |

### Tool and command reference

| Tool | Reference | Purpose |
| --- | --- | --- |
| Burp Suite | Proxy → HTTP history | Review traffic from your own browser. |
| Burp Suite | Comparer | Compare two fictional response messages. |
| Burp Suite | Decoder | Try benign text encodings such as hello → Base64. |

### Worked example — synthetic data

```text
Two fictional responses have status 200. Response A includes Cache-Control: no-store; Response B does not.
```

**Interpretation:** Record the header difference. It is a potential cache-policy concern only if sensitive content and actual caching behavior support it.

**Quick self-check:** Can you identify a request-response pair, redact cookies and write a precise observation?

Commands are local inspection or offline analysis references. Complete practical training through the corresponding authorized TryHackMe rooms.

## Official pathway rooms

The room names below follow the [official learning path](https://tryhackme.com/path/outline/jrpenetrationtester); the focus notes are original revision prompts, not room solutions.

- **Burp Suite: The Basics** — Understand proxy setup concepts, history and safe project handling.
- **Burp Suite: Repeater** — Explain individual request inspection and response comparison in an approved lab.
- **Burp Suite: Intruder** — Understand automated request variation conceptually, authorization and rate-limit implications.
- **Burp Suite: Other Modules** — Distinguish Decoder, Comparer and other analysis features.
- **Burp Suite: Extensions** — Review extension provenance, permissions and compatibility.

## Concepts

### Proxy and history
Inspect traffic from a browser you control and correlate requests and responses.

### Repeater
Review individual HTTP messages and distinguish request variation from unrelated server-side state changes in a designated lab.

### Decoder and Comparer
Decoder translates supported encodings; Comparer highlights message differences. Encoding is not encryption.

### Session hygiene
Keep personal credentials and session tokens out of shared evidence.

## Practice prompt

Compare fictional response headers with and without Cache-Control: no-store and explain the difference.

## Check your understanding

**Question:** Does a response-length difference alone prove a vulnerability?

<details><summary>Answer</summary>

No. Dynamic content, caching, and errors may all change response size.

</details>

[Back to handbook](../README.md) · [Official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)
