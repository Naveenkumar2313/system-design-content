# CS-117 — Data flow

Synthetic offline model. No live card network integration.

```mermaid
sequenceDiagram
 participant M as Merchant
 participant A as Payment authority
 participant W as Outbox worker
 participant P as Simulated card ecosystem
 M->>A: Authorization intent
 A->>A: Commit operation and outbox
 A-->>M: Pending and operation ID
 A->>W: Durable event
 W->>P: Simulated authorization
 P-->>W: Evidence or unknown
 W->>A: Evidence
 A->>A: Apply confirmed approval once
 M->>A: Capture intent
 A->>A: Atomically reserve capacity and outbox
 A-->>M: Pending capture
 W->>P: Simulated capture
 P-->>W: Evidence or unknown
 W->>A: Evidence
 A->>A: Convert reservation on success or retain if unknown
```

```mermaid
sequenceDiagram
 participant P as Simulated institution
 participant R as Reconciliation
 participant A as Payment authority
 participant L as Ledger consumer
 P->>R: Independent clearing and settlement evidence
 R->>A: Matched evidence or exception
 A->>A: Record stage evidence without repeating capture
 A->>L: Stable accounting event via outbox
 L-->>A: Posting receipt
```

Capacity example: authorized 10000; reserve 7000; reject competing 4000; confirmed capture converts 7000; confirmed release 3000; available zero. Clearing and settlement do not change captured capacity. Unknown capture retains reservation. All evidence is versioned and deduplicated.
