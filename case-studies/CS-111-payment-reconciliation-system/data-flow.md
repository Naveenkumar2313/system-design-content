# CS-111 — Data flow

## Import and matching
```mermaid
sequenceDiagram
 participant S as Synthetic source
 participant I as Import API
 participant E as Evidence store
 participant N as Normalizer
 participant D as Allocation database
 participant M as Matcher
 S->>I: Manifest and file
 I->>E: Store versioned evidence
 I->>D: Register manifest
 N->>E: Read evidence
 N->>D: Commit rows and validated totals
 M->>D: Pin complete manifests and rule version
 M->>D: Propose and atomically commit allocations
 D-->>M: Decision and residual
```
## Exception and correction
```mermaid
sequenceDiagram
 participant R as Reviewer
 participant A as Approval workflow
 participant L as Ledger adapter
 participant F as Authoritative ledger
 R->>A: Evidence and expected case version
 A->>A: Independent approval
 A->>L: Approved operation ID
 L->>F: Submit correction request
 alt response unknown
 L->>F: Query same operation ID
 end
 F-->>L: Confirmed reference or pending
 L->>A: Record outcome
```
## Matching policy
1. Require complete validated manifests for final matching.
2. Scope identifiers by tenant, source, event type and currency.
3. Match exact identifiers first; amount discrepancies remain exceptions.
4. Allocate payout groups to explicitly associated bank rows; verify signed net totals.
5. Lock rows in stable order and enforce remaining allocation capacity atomically.
6. Preserve ambiguous candidates for review; never infer identity from amount alone.
7. Publish versioned reports with unresolved residuals and source watermarks.

Example: captures 35000, refunds 4000, fees 1000, expected deposit 30000 minor units. Actual 29900 yields residual 100. No automatic adjustment is authorized by the residual alone.
