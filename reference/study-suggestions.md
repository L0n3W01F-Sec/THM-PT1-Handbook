# PT1 revision and practical study suggestions

## Priority for an experienced web and network security learner

| Priority | Learning focus | Suggested work |
| --- | --- | --- |
| 1 | Active Directory and Windows | Revise domains, Kerberos vs NTLM, LDAP, group membership, ACLs and Windows identities. Work through official AD rooms independently. |
| 2 | Infrastructure and Nmap | Interpret open, closed and filtered states; compare the single-port loopback example with local listener output. |
| 3 | Web authentication and authorization | Diagram sessions, cookie attributes and object-level access policies; review your official web labs. |
| 4 | Reporting | Write one fictional finding daily, explain business impact, and define retest criteria. |
| 5 | Python and local data analysis | Summarize the included JSON findings and interpret fictional logs. |

## Troubleshooting quick sheet

| Symptom | What to check |
| --- | --- |
| Command not recognized | Confirm installation, PATH and the operating system; use the correct tool's version check. |
| Local HTTP connection refused | Is the local demo server running on loopback port 8000 in its separate terminal? |
| Local HTTP 404 | Confirm the demo directory and requested filename. |
| Nmap reports closed on the local demo | Check the local listener, correct port and running server. |
| File not found | Change to the repository's examples folder; inspect local files. |
| TShark can't open capture | Supply an existing permitted local capture; the project intentionally does not include captured third-party traffic. |
| Unexpected scanner finding | Corroborate vendor advisories, deployment conditions and evidence before assigning severity. |
| Finding lacks impact | Explain the violated policy, relevant data or business function and uncertainty. |

## Recommended revision routine

- Start with one module's visual sheet and review its command links.
- Execute the local examples and explain the output in your own words.
- Complete the corresponding official TryHackMe practice room independently.
- Record what you understood, what remains uncertain and a next action.
- Confirm current PT1 exam-resource rules before deciding which notes to consult during your assessment; never share actual exam materials.

Use the [command workbench](command-workbench.md), [study log](../templates/study-log.md), and [finding template](../templates/finding.md).
