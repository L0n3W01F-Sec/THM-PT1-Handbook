# Optional Python practice

These 15 small synthetic exercises are supplementary local examples, not TryHackMe room commands or actual lab records. They are kept separate from the room cheat sheets.

## Recruit

```mermaid
flowchart LR
 A[Candidate fields] --> B[Public allowlist] --> C[Role only]
```

Count candidate fields allowed in a public summary. Run this in a Python 3.8+ console using fictional data.

```python
print(len({'name','email','role'} & {'role','vacancies'}))
```

**Expected output**

```text
1
```

Only role occurs in both sets.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

## Support

```mermaid
flowchart LR
 A[Ticket fields] --> B[Export policy] --> C[Ticket ID]
```

Remove private ticket fields before export. Run this in a Python 3.8+ console using fictional data.

```python
print([k for k in ['ticket','body','email'] if k in {'ticket','status'}])
```

**Expected output**

```text
['ticket']
```

An allowlist also excludes new fields by default.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

## Checkmate

```mermaid
flowchart LR
 A[Sign-in events] --> B[Count failures] --> C[Two events]
```

Count failed outcomes in a fictional sign-in log. Run this in a Python 3.8+ console using fictional data.

```python
print(['failed','ok','failed'].count('failed'))
```

**Expected output**

```text
2
```

Two events can belong to one account.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

## Metasploit: Payload Generation

```mermaid
flowchart LR
 A[Register] --> B[Compare due day] --> C[A overdue]
```

Check a fictional artifact register for overdue cleanup. Run this in a Python 3.8+ console using fictional data.

```python
print([k for k,d in [('A',1),('B',4)] if d < 3])
```

**Expected output**

```text
['A']
```

Day 3 is the review date. Only A is overdue.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

## Jump

```mermaid
flowchart LR
 A[Mode string] --> B[Group bits] --> C[Read and execute]
```

Read the group permissions in a sample mode string. Run this in a Python 3.8+ console using fictional data.

```python
print('-rwxr-x---'[4:7])
```

**Expected output**

```text
r-x
```

The group has read and execute rights, with no write permission.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

## Windows Jump

```mermaid
flowchart LR
 A[Grants] --> B[Exclude inherited] --> C[Direct editor]
```

Separate direct grants from inherited grants. Run this in a Python 3.8+ console using fictional data.

```python
print([k for k,v in [('reader',True),('editor',False)] if not v])
```

**Expected output**

```text
['editor']
```

False marks a direct grant in this sample.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

## Proxy

```mermaid
flowchart LR
 A[Decisions] --> B[Group by outcome] --> C[Two denied]
```

Summarize fictional proxy decisions. Run this in a Python 3.8+ console using fictional data.

```python
print(dict(__import__('collections').Counter(['deny','allow','deny'])))
```

**Expected output**

```text
{'deny': 2, 'allow': 1}
```

Counts omit the reasons behind each decision.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

## Forward

```mermaid
flowchart LR
 A[Expiry date] --> B[Compare dates] --> C[Expired]
```

Check whether a temporary approval has expired. Run this in a Python 3.8+ console using fictional data.

```python
print('2026-01-15' < '2026-02-01')
```

**Expected output**

```text
True
```

Fixed-width ISO calendar dates sort in chronological order.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

## Domino

```mermaid
flowchart LR
 A[Evidence IDs] --> B[Subtract cited IDs] --> C[Missing E2]
```

Find evidence references missing from a report. Run this in a Python 3.8+ console using fictional data.

```python
print(sorted({'E1','E2','E3'} - {'E1','E3'}))
```

**Expected output**

```text
['E2']
```

The difference identifies the omitted reference.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

## Silent Monitor

```mermaid
flowchart LR
 A[Heartbeat times] --> B[Longest gap] --> C[15 minutes]
```

Calculate the longest interval between heartbeats in minutes. Run this in a Python 3.8+ console using fictional data.

```python
print(max(b-a for a,b in zip([0,5,10],[5,10,25])))
```

**Expected output**

```text
15
```

The delay alone cannot distinguish an outage from a collection gap.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

## Dead Drop

```mermaid
flowchart LR
 A[Sample bytes] --> B[SHA-256] --> C[Digest preview]
```

Check a fictional artifact against its manifest. Run this in a Python 3.8+ console using fictional data.

```python
print(__import__('hashlib').sha256(b'abc').hexdigest()[:8])
```

**Expected output**

```text
ba7816bf
```

The preview is for recognition. Compare full digests for integrity.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

## Operation Promotion

```mermaid
flowchart LR
 A[New roles] --> B[Subtract old roles] --> C[Editor added]
```

Compare approved role sets before and after a change. Run this in a Python 3.8+ console using fictional data.

```python
print(sorted({'reader','editor'} - {'reader'}))
```

**Expected output**

```text
['editor']
```

The difference lists added roles only.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

## Operation Coldstart

```mermaid
flowchart LR
 A[75 seconds] --> B[Subtract target] --> C[15 seconds over]
```

Compare recovery duration with a 60-second objective. Run this in a Python 3.8+ console using fictional data.

```python
print(75-60)
```

**Expected output**

```text
15
```

The sample exceeds the objective by 15 seconds.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

## Net Sec Challenge

```mermaid
flowchart LR
 A[Port states] --> B[Count filtered] --> C[Two uncertain]
```

Keep uncertain observations separate. Run this in a Python 3.8+ console using fictional data.

```python
print(['closed','filtered','filtered'].count('filtered'))
```

**Expected output**

```text
2
```

Do not combine uncertain states with closed results.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

## Interceptor

```mermaid
flowchart LR
 A[Local time] --> B[Subtract offset] --> C[UTC time]
```

Normalize a sample timestamp to UTC. Run this in a Python 3.8+ console using fictional data.

```python
print(__import__('datetime').datetime.fromisoformat('2026-01-01T10:00:00+05:30').astimezone(__import__('datetime').timezone.utc).isoformat())
```

**Expected output**

```text
2026-01-01T04:30:00+00:00
```

Both timestamps represent the same instant.

[Source credit and changes](../room-cards/README.md#credit) · © 2026 V4L1K4HN · CC BY 4.0

[Back to handbook](../README.md)
