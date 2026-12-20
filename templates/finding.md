# Finding template

- Finding ID:
- Title:
- Asset alias:
- Severity and rationale:
- Status:

## Description
Separate verified observations from assumptions.

## Evidence
Timestamp, approved scope, redacted or synthetic evidence and observations. No private identifiers or secret values.

## Impact
Explain business and confidentiality, integrity or availability consequences. State uncertainty.

## Remediation
Identify a root-cause control, owner and verification criteria.

## Retest
Date, evidence, result (fixed / partially fixed / not fixed / not retested), limitations.

## Example (fictional)
**Title:** Missing object-level authorization for invoice records.

**Evidence:** A synthetic Viewer role was allowed to access an invoice assigned to another user despite an explicit entitlement rule.

**Impact:** Potential unauthorized disclosure of invoice data.

**Remediation:** Enforce object-level authorization server-side and add negative authorization tests covering cross-user access.

**Retest criterion:** Users can retrieve only invoices they are entitled to view.
