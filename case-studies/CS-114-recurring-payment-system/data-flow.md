# CS-114 — Data flow

All actors and funds are synthetic. Authority transactions are local; provider calls are outside them.

```mermaid
sequenceDiagram
 participant S as Scheduler
 participant A as Authority DB
 participant Q as Outbox relay / broker
 participant W as Dispatch worker
 participant P as Mock provider
 S->>A: Insert unique cycle and advance cursor atomically
 A-->>Q: Occurrence ready event
 Q->>W: Deliver occurrence
 W->>A: Check consent, notice, cancellation; create attempt and intent
 A-->>W: Stable attempt ID
 W->>P: Synthetic collection with same attempt ID
 P-->>W: Result or timeout
 W->>A: Apply evidence or retain pending
 A-->>Q: Unique success event if confirmed
```

```mermaid
sequenceDiagram
 participant C as Customer
 participant A as Authority
 participant R as Reconciliation
 participant P as Mock provider
 C->>A: Cancel schedule
 A-->>C: Cancellation committed; in-flight status
 R->>P: Query original unresolved attempt
 P-->>R: Definitive evidence
 R->>A: Apply evidence idempotently
 Note over A: No new authorization after cancellation
```

A duplicate cycle returns the existing occurrence. A timeout retains the original attempt. Only a definitive eligible failure permits a new ordinal, subject to current consent. Confirmed success emits one economic event; the ledger consumer deduplicates it independently. Conflicting evidence enters an exception queue.
