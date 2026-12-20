# Tool reference

For executable examples with expected output and troubleshooting, see the [54-entry command workbench](command-workbench.md).

Examples use your own machine, local sample files or existing authorized packet captures. Follow official lab material for training exercises.

## Glossary

| Tool | Area | Purpose |
| --- | --- | --- |
| Nmap | Network | Service discovery and network mapping; review states and uncertainty. |
| Nessus / OpenVAS | Assessment | Vulnerability assessment and configuration review. |
| Burp Suite / ZAP / Caido | Web | HTTP interception, inspection and application security assessment. |
| Wireshark | Network | Offline packet and protocol analysis. |
| curl | Web | HTTP client for understanding response headers and formats. |
| Hydra / John / Hashcat | Identity | Password security training; study indicators and defensive controls through designated labs. |
| Metasploit | Assessment | Research framework; study module categories and prerequisites. |
| BloodHound | Identity | Directory relationship and permission graph review. |
| PowerShell / Bash | Host | Local system administration and inspection. |
| Git / Python | Foundations | Version control, local parsing and documentation. |

## Commands and filters

| Environment | Reference | Purpose | Interpretation |
| --- | --- | --- | --- |
| Linux | `pwd` | Current working directory | Current local path. |
| Linux | `ls -la` | List local files with details | Type, permissions, owner, size, timestamp. |
| Linux | `id` | Show current local identity | UID, GID and groups. |
| Linux | `ip addr` | Display local interfaces | Interface, state and address. |
| Linux | `ip route` | Show local routing table | Destination, gateway and interface. |
| Linux | `ss -tuln` | List listening local TCP/UDP sockets | Local port; not proof of external reachability. |
| Linux | `stat notes.txt` | Inspect local file metadata | Size, permission and timestamps. |
| Linux | `sha256sum notes.txt` | Hash a local file | Digest for integrity comparison. |
| Linux | `grep -in 'error' sample.log` | Find text in a fictional local log | Line numbers and matches. |
| Linux | `sort sample.txt \| uniq -c` | Count unique lines in a local sample | Count per distinct value. |
| PowerShell | `Get-Location` | Current directory | Current path. |
| PowerShell | `Get-NetIPAddress` | Show local IP addresses | Interface, IP and prefix. |
| PowerShell | `Get-NetTCPConnection -State Listen` | Review local TCP listeners | Local address, port and process ID. |
| PowerShell | `Get-Acl .\notes.txt` | Inspect a local file ACL | Owner and access rules. |
| PowerShell | `Get-FileHash .\notes.txt -Algorithm SHA256` | Hash a local file | Algorithm, digest and path. |
| PowerShell | `Get-Service` | Review local services | Names and states. |
| Nmap | `nmap --version` | Installed version | Version and platform. |
| Nmap | `nmap --help` | Tool help | Option documentation. |
| curl | `curl -I http://localhost:8000` | Read headers from your own local demo server | Status and headers. |
| Wireshark | `dns` | Display filter for an existing authorized capture | DNS queries and responses. |
| Wireshark | `tcp` | Display TCP from an existing authorized capture | TCP packets and flags. |
| Wireshark | `http.response.code == 200` | Display successful HTTP responses in existing capture | Decoded HTTP responses. |
| Python | `python -m json.tool sample.json` | Validate and format local JSON | Formatted JSON or parsing error. |
| Git | `git status` | Review local repository state | Tracked, modified and untracked files. |
| Git | `git diff` | Review uncommitted tracked changes | Diff lines; redact sensitive information before sharing. |

## Documentation
- [Jr Penetration Tester pathway](https://tryhackme.com/path/outline/jrpenetrationtester)
- [PT1 certification overview](https://tryhackme.com/certification/junior-penetration-tester)
- [PT1 exam training objectives](https://help.tryhackme.com/en/articles/11172303-pt1-training-content)
- [TryHackMe exam integrity](https://help.tryhackme.com/en/articles/10625074-cheating)
- [OWASP Top 10](https://owasp.org/Top10/)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
- [MITRE CWE](https://cwe.mitre.org/)
- [FIRST CVSS](https://www.first.org/cvss/)
- [Microsoft Learn](https://learn.microsoft.com/)
- [Python Documentation](https://docs.python.org/3/)
