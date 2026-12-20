# 01 · Start Your Cyber Security Journey

**Focus:** Threats, vulnerabilities and security objectives

## Visual quick sheet

### CIA triad

```mermaid
flowchart LR
  N0["Confidentiality<br/>Prevent disclosure"]
  N1["Integrity<br/>Prevent unauthorized change"]
  N2["Availability<br/>Maintain access"]
```

### Fast reference

| Concept / indicator | Meaning | Interpretation or control |
| --- | --- | --- |
| Unexpected disclosure | Confidentiality | Identify the intended audience and data sensitivity. |
| Incorrect record change | Integrity | Check write authorization and audit history. |
| Unavailable service | Availability | Compare normal uptime and dependency status. |
| Weakness reported | Risk | Separate weakness, likelihood and impact. |

### Tool and command reference

| Tool | Reference | Purpose |
| --- | --- | --- |
| Git | `git status` | Identify which personal notes would be included in a commit. |
| Evidence integrity | `sha256sum notes.txt` | Compare digests of your own saved evidence. |

### Worked example — synthetic data

```text
Scenario: A fictional public document contains restricted pricing. The asset owner confirms it was intended for staff only.
```

**Interpretation:** Primary impact: confidentiality. Evidence is the intended visibility versus actual visibility, not a severity guess.

**Quick self-check:** Can you name the affected CIA property, the asset, the weakness and a preventive control?

Commands are local inspection or offline analysis references. Complete practical training through the corresponding authorized TryHackMe rooms.

## Practical command workbench

- [**Linux: Print your current directory.**](../reference/command-workbench.md#linux-pwd) — `pwd`. Expected: A local filesystem path.
- [**Linux: Find matching lines in the included fictional log.**](../reference/command-workbench.md#grep-log) — `grep -in 'error' sample.log`. Expected: The line containing ERROR and its line number.
- [**Git: Review the current cloned repository state.**](../reference/command-workbench.md#git-status) — `git status`. Expected: Branch and tracked/untracked changes.

Use the [command workbench](../reference/command-workbench.md) for setup and troubleshooting and [study suggestions](../reference/study-suggestions.md) for revision priorities.

## Official pathway rooms

The room names below follow the [official learning path](https://tryhackme.com/path/outline/jrpenetrationtester); the focus notes are original revision prompts, not room solutions.

- **Offensive Security Intro** — Distinguish authorized security assessment from unauthorized activity and understand scope.
- **Defensive Security Intro** — Describe prevention, detection, response and the defensive value of testing.
- **Search Skills** — Find trustworthy documentation and evaluate its date, version and authority.

## Concepts

### CIA triad
Confidentiality prevents improper disclosure, integrity protects against unauthorized modification, and availability keeps services usable.

### Risk
A threat is a potential harmful event; a vulnerability is a weakness; impact is the consequence; controls reduce risk.

### Assessment types
Vulnerability assessments identify weaknesses; penetration tests evaluate their impact within authorization; red teams assess broader objectives.

## Practice prompt

A fictional organization reports a public document link. Establish expected visibility and data sensitivity before assigning a severity.

## Check your understanding

**Question:** Does a vulnerability automatically imply high risk?

<details><summary>Answer</summary>

No. Exposure, likelihood, business impact and existing controls matter.

</details>

[Back to handbook](../README.md) · [Official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)
