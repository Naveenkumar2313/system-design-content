# CS-109 — Data flow

## Posting

```mermaid
sequenceDiagram
 participant S as Approved source
 participant A as Accounting API
 participant D as Posting authority
 participant B as Broker
 participant R as Reporting worker
 S->>A: Journal + economic key
 A->>D: Begin transaction; check key and hash
 D->>D: Guard period; validate lines; lock accounts
 D->>D: Commit journal, totals, sequence, outbox
 D-->>A: Journal ID
 A-->>S: Committed result
 D->>B: Outbox relay publishes event
 B->>R: At-least-once delivery
 R->>R: Atomic deduplication and totals update
```

Matching retry returns original ID even after period closes; changed payload conflicts. No acknowledgment before commit. Failed validation rolls back all changes.

## Period close

```mermaid
sequenceDiagram
 participant C as Controller
 participant J as Close coordinator
 participant D as Posting authority
 participant R as Reporting
 C->>J: Approved close request
 J->>D: Exclusive period guard
 D->>D: OPEN to CLOSING; record cutoff
 J->>R: Wait for contiguous watermark through cutoff
 R-->>J: Snapshot and totals
 J->>J: Reconcile and verify trial balance
 J->>D: Commit manifest and CLOSED state
 D-->>C: Report version
```

If checks fail, remain CLOSING. Reopening requires independent approval and a new report version. Corrections preserve original journals. Reports use book, cutoff and mapping version. A projection outage never authorizes a financial write.
