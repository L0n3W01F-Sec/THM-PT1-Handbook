# PT1 command workbench

54 copy-ready command or filter references, grouped by purpose, with expected output and troubleshooting. Use only your own systems, the included fictional sample files and instructor-authorized captures. This workbench is a local study companion, not a generalized exploitation playbook.

## Before running the examples

Download the repository or clone it. Open a terminal in `examples/` for local sample-file commands. Git commands require a cloned repository.

The HTTP demo serves **only** the included `examples/demo/` folder and binds to your own computer's loopback interface. In one terminal, run the local server command for your OS, then use a separate terminal for the local HTTP and single-port verification commands. Stop the server with Ctrl+C when finished.

Linux or Kali:

```bash
cd examples
python3 -m http.server 8000 --bind 127.0.0.1 --directory demo
```

Windows PowerShell (Python Launcher must be installed):

```powershell
cd examples
py -m http.server 8000 --bind 127.0.0.1 --directory demo
```

If your working directory is already `examples/`, omit the change-directory command. For Windows HTTP examples, use `curl.exe`. Packet-analysis examples require an existing authorized capture called `sample.pcapng`, which is not bundled. The commands here are local system inspection, local demonstration, data processing and reference documentation; assigned TryHackMe rooms provide their practical lab-specific material.


## Local command line and parsing

### linux pwd

**Environment:** Linux · **PT1 modules:** 01, 02

```text
pwd
```

- **Purpose:** Print your current directory.
- **Expected output:** A local filesystem path.
- **Suggestion:** If you are not in the extracted project, change to its examples directory.

### sort count

**Environment:** Linux · **PT1 modules:** 16, 17

```text
sort sample.txt | uniq -c
```

- **Purpose:** Summarize repeated severity labels in a local sample.
- **Expected output:** 2 High, 1 Low, 1 Medium; order by label.
- **Suggestion:** sort groups identical lines so uniq counts them correctly.

### python json

**Environment:** Python · **PT1 modules:** 16

```text
python3 -m json.tool sample.json
```

- **Purpose:** Validate and pretty-print included fictional JSON.
- **Expected output:** A formatted findings object.
- **Suggestion:** Parsing errors indicate invalid JSON; inspect line and column.

### python win json

**Environment:** PowerShell · **PT1 modules:** 16

```text
py -m json.tool sample.json
```

- **Purpose:** Pretty-print the same local JSON on Windows.
- **Expected output:** Formatted findings object.
- **Suggestion:** Python Launcher must be installed.

### jq count

**Environment:** jq · **PT1 modules:** 16, 17

```text
jq '.findings | length' sample.json
```

- **Purpose:** Count entries in the fictional JSON findings array.
- **Expected output:** 3
- **Suggestion:** jq must be installed; input must be valid JSON.

### python summary

**Environment:** Python · **PT1 modules:** 16, 17

```text
python3 -c "import json,collections; print(collections.Counter(x['severity'] for x in json.load(open('sample.json'))['findings']))"
```

- **Purpose:** Summarize the included fictional finding records by severity.
- **Expected output:** Counter({'High': 2, 'Low': 1})
- **Suggestion:** Use only local synthetic input; validate the schema when processing other files.

### openssl version

**Environment:** OpenSSL · **PT1 modules:** 09, 10, 11

```text
openssl version
```

- **Purpose:** Check installed cryptographic tool version.
- **Expected output:** OpenSSL release information.
- **Suggestion:** Do not infer vulnerability status without vendor details.

### sqlite local

**Environment:** SQLite · **PT1 modules:** 07, 16

```text
sqlite3 :memory: "SELECT 'PT1 demo' AS message, 42 AS value;"
```

- **Purpose:** Run a harmless literal query in a temporary in-memory database.
- **Expected output:** PT1 demo|42
- **Suggestion:** SQLite must be installed; this demonstrates query syntax without external access.

## Network and loopback diagnostics

### linux interfaces

**Environment:** Linux · **PT1 modules:** 03, 04

```text
ip -br addr
```

- **Purpose:** Show local interface names and addresses in short format.
- **Expected output:** Interface state and configured IP addresses.
- **Suggestion:** A link marked UP does not prove internet reachability.

### linux route

**Environment:** Linux · **PT1 modules:** 03

```text
ip route
```

- **Purpose:** Display the local IPv4 routing table.
- **Expected output:** Network prefixes and gateways.
- **Suggestion:** Do not infer remote service availability from a route.

### linux listen

**Environment:** Linux · **PT1 modules:** 03, 04, 13

```text
ss -ltn
```

- **Purpose:** Show local listening TCP sockets.
- **Expected output:** Listening addresses and ports.
- **Suggestion:** A listener on 127.0.0.1 is loopback-only.

### linux udp

**Environment:** Linux · **PT1 modules:** 03, 04

```text
ss -lun
```

- **Purpose:** Show local UDP sockets bound for listening.
- **Expected output:** Local UDP addresses and ports.
- **Suggestion:** UDP socket state differs from TCP connection state.

### local hostname

**Environment:** Linux · **PT1 modules:** 03

```text
getent hosts localhost
```

- **Purpose:** Resolve your own localhost using system name resolution.
- **Expected output:** A loopback address such as ::1 or 127.0.0.1.
- **Suggestion:** System configuration determines IPv4 versus IPv6 ordering.

### dns public example

**Environment:** DNS · **PT1 modules:** 03

```text
nslookup example.com
```

- **Purpose:** Perform a simple public DNS lookup of the reserved example domain.
- **Expected output:** Address records and resolver information; values may vary.
- **Suggestion:** DNS resolution does not establish security posture.

### dns dig example

**Environment:** DNS · **PT1 modules:** 03

```text
dig example.com A +short
```

- **Purpose:** Read A records for the public example domain.
- **Expected output:** A list of IPv4 addresses, if available.
- **Suggestion:** Requires dig and network access; use nslookup if dig is unavailable.

### nmap version

**Environment:** Nmap · **PT1 modules:** 04

```text
nmap --version
```

- **Purpose:** Check the installed Nmap release.
- **Expected output:** Version, platform and build information.
- **Suggestion:** Use matching official documentation.

### nmap loopback

**Environment:** Nmap · **PT1 modules:** 04

```text
nmap -sT -p 8000 127.0.0.1
```

- **Purpose:** Verify a single known listener on your own running loopback demo.
- **Expected output:** 8000/tcp open if the demo is running; otherwise closed.
- **Suggestion:** This example is intentionally limited to one local demo port.

### nmap help

**Environment:** Nmap · **PT1 modules:** 04

```text
nmap --help
```

- **Purpose:** Read installed command-line reference.
- **Expected output:** Option summaries.
- **Suggestion:** Check version before applying guidance from your assigned room.

### windows inet

**Environment:** PowerShell · **PT1 modules:** 03, 04

```text
Get-NetIPAddress | Select-Object InterfaceAlias,IPAddress,PrefixLength
```

- **Purpose:** Review your own configured interface addresses.
- **Expected output:** Interface alias, IP address and prefix length.
- **Suggestion:** A local address is not a public exposure claim.

### windows listen

**Environment:** PowerShell · **PT1 modules:** 03, 04, 13

```text
Get-NetTCPConnection -State Listen | Select-Object LocalAddress,LocalPort
```

- **Purpose:** Review local TCP listeners.
- **Expected output:** Address and numeric port columns.
- **Suggestion:** Loopback listener is not externally reachable by default.

### tshark dns

**Environment:** TShark · **PT1 modules:** 03, 15

```text
tshark -r sample.pcapng -Y 'dns'
```

- **Purpose:** Inspect DNS messages within an existing authorized packet capture.
- **Expected output:** DNS packets matching the filter.
- **Suggestion:** Supply your own permitted capture file; it is not included.

### tshark http

**Environment:** TShark · **PT1 modules:** 03, 05, 15

```text
tshark -r sample.pcapng -Y 'http.response.code == 200'
```

- **Purpose:** Read decoded successful HTTP responses from an existing capture.
- **Expected output:** Packets matching the response-code filter.
- **Suggestion:** Encrypted traffic may not be visible without appropriate authorized decoding.

### wireshark port

**Environment:** Wireshark display filter · **PT1 modules:** 03, 04

```text
tcp.port == 8000
```

- **Purpose:** Display port 8000 traffic within your existing local demo capture.
- **Expected output:** TCP packets involving that port.
- **Suggestion:** This is a display filter, not a command to capture third-party traffic.

### wireshark dns

**Environment:** Wireshark display filter · **PT1 modules:** 03

```text
dns
```

- **Purpose:** Display decoded DNS packets in your existing capture.
- **Expected output:** DNS query and response rows.
- **Suggestion:** Supply an approved capture; no capture is included.

## Local HTTP and browser concepts

### demo server

**Environment:** Python · **PT1 modules:** 05, 06

```text
python3 -m http.server 8000 --bind 127.0.0.1 --directory demo
```

- **Purpose:** Serve the included harmless demo directory on loopback only.
- **Expected output:** Serving HTTP on 127.0.0.1 port 8000.
- **Suggestion:** Run from examples/ in a separate terminal; stop with Ctrl+C.

### curl version

**Environment:** curl · **PT1 modules:** 05, 06

```text
curl --version
```

- **Purpose:** Check installed HTTP client features.
- **Expected output:** Version and supported protocols.
- **Suggestion:** On Windows PowerShell use curl.exe if curl resolves to a PowerShell alias.

### curl headers

**Environment:** curl · **PT1 modules:** 05, 06, 08

```text
curl -I http://127.0.0.1:8000/hello.txt
```

- **Purpose:** Retrieve headers from your own local demo file.
- **Expected output:** HTTP 200 and response headers when demo is active.
- **Suggestion:** Connection refused means the local server may not be running.

### curl response

**Environment:** curl · **PT1 modules:** 05, 06, 07

```text
curl -i http://127.0.0.1:8000/hello.txt
```

- **Purpose:** Display response headers and body of the local sample file.
- **Expected output:** HTTP status and Hello, PT1 learner!
- **Suggestion:** Compare header fields with the response body.

### curl status

**Environment:** curl (Bash) · **PT1 modules:** 05, 06

```text
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/hello.txt
```

- **Purpose:** Print only the HTTP status code for the local file.
- **Expected output:** 200 when the demo is running and the file exists.
- **Suggestion:** Run in Kali/Linux; /dev/null is a Linux path.

### curl missing demo

**Environment:** curl · **PT1 modules:** 05

```text
curl -I http://127.0.0.1:8000/not-present.txt
```

- **Purpose:** Observe a harmless missing-file response on your own demo.
- **Expected output:** 404 File not found.
- **Suggestion:** 404 alone is not evidence of a security vulnerability.

### curl win headers

**Environment:** PowerShell · **PT1 modules:** 05, 06

```text
curl.exe -I http://127.0.0.1:8000/hello.txt
```

- **Purpose:** Read headers using the Windows curl executable.
- **Expected output:** HTTP status and headers.
- **Suggestion:** Start the local demo server on Windows if using this example there.

### python win demo

**Environment:** PowerShell · **PT1 modules:** 05

```text
py -m http.server 8000 --bind 127.0.0.1 --directory demo
```

- **Purpose:** Serve the included local demo on Windows if Python Launcher is installed.
- **Expected output:** Loopback listening announcement.
- **Suggestion:** Run inside examples/; stop server with Ctrl+C.

## Operating system and access review

### linux ls

**Environment:** Linux · **PT1 modules:** 13

```text
ls -lah
```

- **Purpose:** List local files and permissions with readable sizes.
- **Expected output:** File modes, ownership, dates and sizes.
- **Suggestion:** A file's mode describes permissions, not a vulnerability by itself.

### linux id

**Environment:** Linux · **PT1 modules:** 13, 14

```text
id
```

- **Purpose:** Display the identity and groups of your current local account.
- **Expected output:** UID, GID and supplementary groups.
- **Suggestion:** Run on your own VM; compare with expected local permissions.

### linux os

**Environment:** Linux · **PT1 modules:** 09, 13

```text
cat /etc/os-release
```

- **Purpose:** Identify your own Linux distribution.
- **Expected output:** NAME and VERSION fields.
- **Suggestion:** Distribution version alone does not establish CVE applicability.

### linux kernel

**Environment:** Linux · **PT1 modules:** 09, 13

```text
uname -r
```

- **Purpose:** Read your own kernel release.
- **Expected output:** Kernel release string.
- **Suggestion:** Compare actual vendor package and patch guidance.

### linux stat

**Environment:** Linux · **PT1 modules:** 13, 17

```text
stat notes.txt
```

- **Purpose:** Inspect metadata of the included fictional notes file.
- **Expected output:** Size, ownership, mode and modified time.
- **Suggestion:** Run in examples/; metadata varies by filesystem.

### windows loc

**Environment:** PowerShell · **PT1 modules:** 13

```text
Get-Location
```

- **Purpose:** Display current PowerShell directory.
- **Expected output:** Path value.
- **Suggestion:** Use the extracted examples folder for sample-file exercises.

### windows identity

**Environment:** PowerShell · **PT1 modules:** 13, 14

```text
whoami
```

- **Purpose:** Display your current identity on your own Windows computer.
- **Expected output:** Computer or domain prefix and account name.
- **Suggestion:** Do not publish local identity output.

### windows acl

**Environment:** PowerShell · **PT1 modules:** 13, 14

```text
Get-Acl .\notes.txt | Format-List Owner,AccessToString
```

- **Purpose:** Review owner and permissions of the included local notes file.
- **Expected output:** Owner and access rules.
- **Suggestion:** File ACLs are different from web application object authorization.

### windows services

**Environment:** PowerShell · **PT1 modules:** 13

```text
Get-Service | Select-Object -First 10 Name,Status
```

- **Purpose:** Review a small sample of local service status information.
- **Expected output:** Name and Running/Stopped columns.
- **Suggestion:** Service state is not a vulnerability finding.

### windows systemlog

**Environment:** PowerShell · **PT1 modules:** 13, 17

```text
Get-WinEvent -LogName System -MaxEvents 5 | Select-Object TimeCreated,Id,LevelDisplayName
```

- **Purpose:** View a few local system events on your own Windows system.
- **Expected output:** Timestamps, event IDs and levels.
- **Suggestion:** May require appropriate local permissions; keep actual events private.

## Identity and password-security tool references

### hashcat version

**Environment:** Hashcat · **PT1 modules:** 11

```text
hashcat --version
```

- **Purpose:** Check installed password-audit tool version.
- **Expected output:** Tool version.
- **Suggestion:** Learn password security concepts and use designated training rooms for practical tasks.

## Assessment tool version checks

### msf version

**Environment:** Metasploit · **PT1 modules:** 12

```text
msfconsole --version
```

- **Purpose:** Check the installed framework version without selecting or running modules.
- **Expected output:** Framework version if installed.
- **Suggestion:** Use the assigned TryHackMe material for its lab-specific practical exercises.

## Evidence analysis and documentation

### linux digest

**Environment:** Linux · **PT1 modules:** 02, 17

```text
sha256sum notes.txt
```

- **Purpose:** Hash the included notes file for integrity comparison.
- **Expected output:** SHA-256 digest followed by filename.
- **Suggestion:** Same content should yield the same digest; record timestamp separately.

### grep log

**Environment:** Linux · **PT1 modules:** 01, 11, 17

```text
grep -in 'error' sample.log
```

- **Purpose:** Find matching lines in the included fictional log.
- **Expected output:** The line containing ERROR and its line number.
- **Suggestion:** A matching event is an observation, not proof of malicious activity.

### grep count

**Environment:** Linux · **PT1 modules:** 11, 17

```text
grep -ic 'failed' sample.log
```

- **Purpose:** Count the fictional failed-login lines.
- **Expected output:** 2
- **Suggestion:** Check sample context; counts alone are not proof of compromise.

### windows hash

**Environment:** PowerShell · **PT1 modules:** 17

```text
Get-FileHash .\notes.txt -Algorithm SHA256
```

- **Purpose:** Compute integrity digest of the included sample notes.
- **Expected output:** Algorithm, hash and path.
- **Suggestion:** Digest should match across tools for identical bytes.

### windows log

**Environment:** PowerShell · **PT1 modules:** 11, 17

```text
Select-String -Path .\sample.log -Pattern 'FAILED'
```

- **Purpose:** Analyze included fictional failed authentication lines.
- **Expected output:** Two matching records.
- **Suggestion:** Do not share actual authentication logs in public notes.

### git status

**Environment:** Git · **PT1 modules:** 01, 02, 17, 18

```text
git status
```

- **Purpose:** Review the current cloned repository state.
- **Expected output:** Branch and tracked/untracked changes.
- **Suggestion:** Requires a Git clone, not just an extracted ZIP.

### git diff

**Environment:** Git · **PT1 modules:** 02, 15, 17

```text
git diff --stat
```

- **Purpose:** Summarize currently modified tracked files in your own clone.
- **Expected output:** File paths and change counts.
- **Suggestion:** Review full diff for accidental private data before sharing.

### git history

**Environment:** Git · **PT1 modules:** 17, 18

```text
git log --oneline -5
```

- **Purpose:** Review the latest five commits of your own clone.
- **Expected output:** Commit IDs and messages.
- **Suggestion:** Use Git history as a record of study improvements.

### git review

**Environment:** Git · **PT1 modules:** 17, 18

```text
git diff
```

- **Purpose:** Read your own uncommitted tracked changes.
- **Expected output:** Context and changed lines.
- **Suggestion:** Redact sensitive information before committing.

### openssl local hash

**Environment:** OpenSSL · **PT1 modules:** 17

```text
openssl dgst -sha256 notes.txt
```

- **Purpose:** Calculate the SHA-256 digest of the included local file.
- **Expected output:** SHA2-256 or SHA256 digest output.
- **Suggestion:** Compare with sha256sum and Get-FileHash for identical file bytes.


[Back to handbook](../README.md)
