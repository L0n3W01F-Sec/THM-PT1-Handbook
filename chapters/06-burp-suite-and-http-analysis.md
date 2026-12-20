# 06 · Burp Suite

**Focus:** Message inspection and evidence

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
