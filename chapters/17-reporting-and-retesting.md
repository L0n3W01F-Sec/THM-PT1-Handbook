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
