# 17 · Pentesting Methodologies and Reporting

**Focus:** Professional evidence, severity and remediation

## Visual quick sheet

### Finding anatomy

```mermaid
flowchart LR
  N0["Observation<br/>Verified evidence"]
  N1["Impact<br/>Business risk"]
  N2["Fix<br/>Root-cause change"]
  N3["Retest<br/>Verified result"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
```

### Fast reference

| Concept / indicator | Meaning | Interpretation or control |
| --- | --- | --- |
| Title | Concise weakness | Avoid unsupported severity claims. |
| Affected asset | Approved alias | Avoid private identifiers. |
| Evidence | Verified observation | Separate facts from assumptions. |
| Risk | Likelihood and impact | Explain rationale and limitations. |
| Remediation | Root-cause control | Include a specific verification criterion. |
| Retest | Fixed / partial / open | Record supporting evidence and conditions. |

### Tool and command reference

| Tool | Reference | Purpose |
| --- | --- | --- |
| Markdown | templates/finding.md | Use the repository's finding template. |
| File integrity | `Get-FileHash .; otes.txt -Algorithm SHA256` | Calculate an integrity digest of your own evidence. |
| Git | `git diff` | Review notes before sharing publicly. |

### Worked example — synthetic data

```text
Title: Missing object-level access control. Evidence: fictional user accessed another invoice contrary to intended entitlement. Fix: enforce resource-level authorization.
```

**Interpretation:** The report connects a verified policy violation to the control and retest criterion. Do not claim broader impact than evidence supports.

**Quick self-check:** Could a remediation owner understand and verify the proposed fix without asking for missing context?

Commands are local inspection or offline analysis references. Complete practical training through the corresponding authorized TryHackMe rooms.

## Practical command workbench

- [**Linux: Inspect metadata of the included fictional notes file.**](../reference/command-workbench.md#linux-stat) — `stat notes.txt`. Expected: Size, ownership, mode and modified time.
- [**Linux: Hash the included notes file for integrity comparison.**](../reference/command-workbench.md#linux-digest) — `sha256sum notes.txt`. Expected: SHA-256 digest followed by filename.
- [**Linux: Find matching lines in the included fictional log.**](../reference/command-workbench.md#grep-log) — `grep -in 'error' sample.log`. Expected: The line containing ERROR and its line number.
- [**Linux: Count the fictional failed-login lines.**](../reference/command-workbench.md#grep-count) — `grep -ic 'failed' sample.log`. Expected: 2
- [**Linux: Summarize repeated severity labels in a local sample.**](../reference/command-workbench.md#sort-count) — `sort sample.txt \| uniq -c`. Expected: 2 High, 1 Low, 1 Medium; order by label.
- [**jq: Count entries in the fictional JSON findings array.**](../reference/command-workbench.md#jq-count) — `jq '.findings \| length' sample.json`. Expected: 3
- [**Python: Summarize the included fictional finding records by severity.**](../reference/command-workbench.md#python-summary) — `python3 -c "import json,collections; print(collections.Counter(x['severity'] for x in json.load(open('sample.json'))['findings']))"`. Expected: Counter({'High': 2, 'Low': 1})
- [**PowerShell: Compute integrity digest of the included sample notes.**](../reference/command-workbench.md#windows-hash) — `Get-FileHash .\notes.txt -Algorithm SHA256`. Expected: Algorithm, hash and path.
- [**PowerShell: Analyze included fictional failed authentication lines.**](../reference/command-workbench.md#windows-log) — `Select-String -Path .\sample.log -Pattern 'FAILED'`. Expected: Two matching records.
- [**PowerShell: View a few local system events on your own Windows system.**](../reference/command-workbench.md#windows-systemlog) — `Get-WinEvent -LogName System -MaxEvents 5 \| Select-Object TimeCreated,Id,LevelDisplayName`. Expected: Timestamps, event IDs and levels.
- [**Git: Review the current cloned repository state.**](../reference/command-workbench.md#git-status) — `git status`. Expected: Branch and tracked/untracked changes.
- [**Git: Summarize currently modified tracked files in your own clone.**](../reference/command-workbench.md#git-diff) — `git diff --stat`. Expected: File paths and change counts.
- [**Git: Review the latest five commits of your own clone.**](../reference/command-workbench.md#git-history) — `git log --oneline -5`. Expected: Commit IDs and messages.
- [**Git: Read your own uncommitted tracked changes.**](../reference/command-workbench.md#git-review) — `git diff`. Expected: Context and changed lines.
- [**OpenSSL: Calculate the SHA-256 digest of the included local file.**](../reference/command-workbench.md#openssl-local-hash) — `openssl dgst -sha256 notes.txt`. Expected: SHA2-256 or SHA256 digest output.

Use the [command workbench](../reference/command-workbench.md) for setup and troubleshooting and [study suggestions](../reference/study-suggestions.md) for revision priorities.

## Official pathway rooms

The room names below follow the [official learning path](https://tryhackme.com/path/outline/jrpenetrationtester); the focus notes are original revision prompts, not room solutions.

- **Threat Modeling for Pentesters** — Describe assets, trust boundaries, threat scenarios and mitigations.
- **Planning and Scoping** — Document authorized systems, methods, limits and communications.
- **Writing Pentest Reports** — Write clear, reproducible evidence, risk rationale and practical remediation.
- **Re-Testing** — Define verification criteria and document corrected or remaining issues.

## Concepts

### Finding fields
Title, asset alias, severity rationale, description, evidence, impact, remediation, references and retest status.

### Evidence handling
Keep facts and interpretations separate. Redact tokens, cookies, client identifiers and unrelated data.

### Remediation
Address the root cause and state a verification criterion.

### Retest
Record fixed, partially fixed, not fixed or not retested with supporting rationale.

## Practice prompt

Use the report template to write a fictional object authorization finding.

## Check your understanding

**Question:** When is a finding fixed?

<details><summary>Answer</summary>

When agreed retest evidence demonstrates that the relevant behavior is corrected.

</details>

[Back to handbook](../README.md) · [Official pathway](https://tryhackme.com/path/outline/jrpenetrationtester)
