# 02 · Penetration Testing Foundations

**Focus:** Scoping, authorization and methodology

## Visual quick sheet

### Assessment lifecycle

```mermaid
flowchart LR
  N0["Authorize<br/>Define scope"]
  N1["Assess<br/>Collect evidence"]
  N2["Evaluate<br/>Confirm risk"]
  N3["Report<br/>Recommend fixes"]
  N4["Retest<br/>Verify changes"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
  N3 --> N4
```

### Fast reference

| Concept / indicator | Meaning | Interpretation or control |
| --- | --- | --- |
| In scope | Explicitly approved asset | Record the documented approval. |
| Out of scope | Unapproved asset/dependency | Stop and request authorization. |
| Finding candidate | Potential issue | Gather corroboration and record uncertainty. |
| Confirmed finding | Evidence supports issue | Explain impact and remediation. |
| Retest | Fix claimed applied | Compare against verification criteria. |

### Tool and command reference

| Tool | Reference | Purpose |
| --- | --- | --- |
| Local evidence | `Get-FileHash .; otes.txt -Algorithm SHA256` | Hash your own report evidence. |
| Local notes | `git diff` | Review changes before publication. |

### Worked example — synthetic data

```text
Scope: demo-app.example, staging only; production excluded. A staging link unexpectedly points at production.
```

**Interpretation:** Production remains out of scope. Record the dependency and seek authorization before interacting with it.

**Quick self-check:** Can you write scope, evidence, severity rationale, remediation and retest status without including private data?

Commands are local inspection or offline analysis references. Complete practical training through the corresponding authorized TryHackMe rooms.

## Practical command workbench

- [**Linux: Print your current directory.**](../reference/command-workbench.md#linux-pwd) — `pwd`. Expected: A local filesystem path.
- [**Linux: Hash the included notes file for integrity comparison.**](../reference/command-workbench.md#linux-digest) — `sha256sum notes.txt`. Expected: SHA-256 digest followed by filename.
- [**Git: Review the current cloned repository state.**](../reference/command-workbench.md#git-status) — `git status`. Expected: Branch and tracked/untracked changes.
- [**Git: Summarize currently modified tracked files in your own clone.**](../reference/command-workbench.md#git-diff) — `git diff --stat`. Expected: File paths and change counts.

Use the [command workbench](../reference/command-workbench.md) for setup and troubleshooting and [study suggestions](../reference/study-suggestions.md) for revision priorities.

## Official pathway rooms

The room names below follow the [official learning path](https://tryhackme.com/path/outline/jrpenetrationtester); the focus notes are original revision prompts, not room solutions.

- **Guided Pentest: Web** — Explain the structure and expected evidence of an authorized web assessment.
- **Guided Pentest: Infrastructure** — Distinguish infrastructure assets, services, scan evidence and risk.
- **Dive Into Pentesting** — Explain engagement types, scope and assessment lifecycle.
- **Cyber Kill Chain** — Identify the purpose and limitations of a lifecycle model.
- **Penetration Testing Frameworks** — Select appropriate methodology and record exclusions and stopping conditions.

## Concepts

### Scope
Record approved assets, exclusions, dates, permitted methods, escalation contacts and stopping conditions.

### Evidence
Separate observations, assumptions and confirmed findings. Redact private information.

### Lifecycle
Plan, gather context, evaluate findings, document impact, recommend controls and retest. A framework supports coverage but is not proof of security.

## Practice prompt

Draft an engagement scope for a fictional service, including one explicit exclusion.

## Check your understanding

**Question:** What if a production dependency is unexpectedly discovered?

<details><summary>Answer</summary>

Stop testing that dependency and request explicit approval.

</details>

[Back to handbook](../README.md) · [Official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)
