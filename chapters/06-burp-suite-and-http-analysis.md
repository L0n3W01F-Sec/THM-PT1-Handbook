# 06 · Burp Suite and HTTP analysis

**Focus:** Message inspection and evidence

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
