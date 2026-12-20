# 16 · Python Scripting Basics

**Focus:** Local parsing and reproducible reports

## Visual quick sheet

### Local data transformation

```mermaid
flowchart LR
  N0["Input<br/>Fictional JSON"]
  N1["Validate<br/>Check schema"]
  N2["Aggregate<br/>Count categories"]
  N3["Output<br/>Summary"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
```

### Fast reference

| Concept / indicator | Meaning | Interpretation or control |
| --- | --- | --- |
| List | Ordered collection | Use for a set of finding records. |
| Dictionary | Key/value mapping | Model fields or count values. |
| Function | Reusable behavior | Separate parsing and reporting. |
| JSON | Structured data | Validate types and required fields. |
| Exception | Unexpected condition | Handle invalid input with clear errors. |

### Tool and command reference

| Tool | Reference | Purpose |
| --- | --- | --- |
| Python | `python --version` | Check your installed interpreter. |
| Python | `python -m json.tool sample.json` | Validate and pretty-print your local sample. |
| Python example | `from collections import Counter; print(Counter(['High', 'Low', 'High']))` | Count fictional severity labels locally. |

### Worked example — synthetic data

```text
Input: ['High', 'Low', 'High']
Output: Counter({'High': 2, 'Low': 1})
```

**Interpretation:** Two high and one low; aggregation is reproducible and contains no live assessment data.

**Quick self-check:** Can you validate a sample, count its severities and explain the result?

Commands are local inspection or offline analysis references. Complete practical training through the corresponding authorized TryHackMe rooms.

## Official pathway rooms

The room names below follow the [official learning path](https://tryhackme.com/path/outline/jrpenetrationtester); the focus notes are original revision prompts, not room solutions.

- **Python: Simple Demo** — Read and run a small local educational script.
- **Python: Core Concepts** — Understand variables, data structures, conditionals and loops.
- **Python: Building Scripts** — Use functions, input validation, error handling and local file processing.
- **Python: Pentesting Scripts** — Practice local analysis of fictional security data and reproducible reporting.

## Concepts

### Data types
Strings, lists, dictionaries, numbers and booleans represent common data.

### Control flow
Conditionals choose behavior, loops process items, and functions separate logic.

### Parsing
Use JSON and CSV, validate fields, and handle errors explicitly.

### Local automation
Transform fictional finding records into summaries with no embedded secrets.

## Practice prompt

Count severity labels in a fictional findings list and check the total.

## Check your understanding

**Question:** Why separate parsing from reporting?

<details><summary>Answer</summary>

It improves testability, reuse and validation.

</details>

[Back to handbook](../README.md) · [Official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)
