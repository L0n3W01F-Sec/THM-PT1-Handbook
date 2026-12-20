# Original revision questions

Practice questions, not actual certification questions.

## 01. Security foundations

**Q:** Does a vulnerability automatically imply high risk?

<details><summary>Answer</summary>

No. Exposure, likelihood, business impact and existing controls matter.

</details>

## 02. Assessment planning

**Q:** What if a production dependency is unexpectedly discovered?

<details><summary>Answer</summary>

Stop testing that dependency and request explicit approval.

</details>

## 03. Network context

**Q:** Does port 443 prove HTTPS is running?

<details><summary>Answer</summary>

No. Protocols and ports are conventions, so corroborate identity.

</details>

## 04. Nmap output interpretation

**Q:** Why is filtered not proof of a secure host?

<details><summary>Answer</summary>

It only describes visibility from the observation point.

</details>

## 05. Web application foundations

**Q:** Does hiding a button enforce access control?

<details><summary>Answer</summary>

No. The server must make the authorization decision.

</details>

## 06. Burp Suite and HTTP analysis

**Q:** Does a response-length difference alone prove a vulnerability?

<details><summary>Answer</summary>

No. Dynamic content, caching, and errors may all change response size.

</details>

## 07. Web vulnerability concepts I

**Q:** What distinguishes IDOR from authentication failure?

<details><summary>Answer</summary>

IDOR concerns authorization to an object; a caller might already be authenticated.

</details>

## 08. Web vulnerability concepts II

**Q:** What belongs on every object retrieval API?

<details><summary>Answer</summary>

Server-side authorization for the caller and requested object.

</details>

## 09. Vulnerability knowledge

**Q:** Is CVSS the same as business risk?

<details><summary>Answer</summary>

No. CVSS is technical severity; business context also affects prioritization.

</details>

## 10. OWASP and secure design

**Q:** Does passing an OWASP checklist prove security?

<details><summary>Answer</summary>

No. Checklists improve coverage but cannot establish absence of every weakness.

</details>

## 11. Password and identity security

**Q:** Why is a fast general-purpose hash inappropriate on its own for password storage?

<details><summary>Answer</summary>

It permits inexpensive candidate comparison; a salted password KDF increases comparison cost.

</details>

## 12. Exploitability and impact

**Q:** Why not infer exploit success from version alone?

<details><summary>Answer</summary>

Configuration, prerequisites and controls may prevent the weakness from being reached.

</details>

## 13. Host and privilege boundaries

**Q:** Does membership in an administrator group always mean a process is elevated?

<details><summary>Answer</summary>

No. The current token and OS controls determine effective access.

</details>

## 14. Active Directory security

**Q:** What is the difference between an SPN and a service account?

<details><summary>Answer</summary>

An SPN identifies a service instance; a service account is a principal under which a service can operate.

</details>

## 15. Specialized security domains

**Q:** Does provider certification establish security of customer configurations?

<details><summary>Answer</summary>

No. Customer-controlled identity and configuration remain separate responsibilities.

</details>

## 16. Python scripting foundations

**Q:** Why separate parsing from reporting?

<details><summary>Answer</summary>

It improves testability, reuse and validation.

</details>

## 17. Reporting and retesting

**Q:** When is a finding fixed?

<details><summary>Answer</summary>

When agreed retest evidence demonstrates that the relevant behavior is corrected.

</details>

## 18. Capstone and revision

**Q:** What makes a useful practice note?

<details><summary>Answer</summary>

A concept, your reasoning, verified observations, lessons and source references.

</details>
