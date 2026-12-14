# CS-108 — Data Flow

## Atomic posting

```mermaid
sequenceDiagram
 participant S as Trusted payment service
 participant A as Posting authority
 participant D as Ledger database
 S->>A: Confirmed economic event + durable key
 A->>D: Begin; claim unique key
 alt Existing committed key
 D-->>A: Journal ID and payload hash
 A-->>S: Same ID or conflict
 else New event
 A->>D: Lock accounts in sorted order
 A->>D: Validate currency, balance and equal totals
 A->>D: Insert journal, entries, balances and outbox
 A->>D: Commit
 D-->>A: Committed journal ID
 A-->>S: Success
 end
```

Validation failure rolls back all writes. A lost response is resolved using the same economic key. No external call occurs inside the posting transaction.

## Projection

```mermaid
sequenceDiagram
 participant D as Ledger database
 participant R as Outbox relay
 participant B as Broker
 participant W as Projection worker
 participant P as Projection store
 R->>D: Read committed outbox
 R->>B: Publish journal ID and entries
 B-->>R: Durable acknowledgment
 R->>D: Mark published
 B->>W: Deliver event
 W->>P: Atomic receipt and projection update
 P-->>W: Commit or already applied
 W-->>B: Acknowledge
```

Relay and consumer retries are expected. A reporting view is never the authority for spending. Projection rebuild uses a consistent snapshot and a corresponding replay boundary.

## Reconciliation and correction

```mermaid
flowchart LR
 E[Independent processor and bank records] --> R[Reconciliation]
 J[Committed journals] --> R
 R --> M[Matched records]
 R --> X[Exception with evidence]
 X --> C[Independent approval]
 C --> A[Posting authority]
 A --> N[New linked correction journal]
```

A mismatch does not automatically create a cash posting. Corrections preserve original records. For the synthetic 100-unit example, capture debits receivable 100 and credits payable 97 plus revenue 3; settlement debits cash 100 and credits receivable 100; payout debits payable 97 and credits cash 97.
