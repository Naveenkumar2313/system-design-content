# CS-119 — Data flow

All records are fictional and nonredeemable. No external financial connections.

```mermaid
sequenceDiagram
 participant F as Fixed fixture
 participant J as Journal authority
 participant B as Broker
 participant P as Projection
 participant U as Classroom UI
 F->>J: Next fixture event
 J->>J: Atomic balanced journal and outbox
 J->>B: Committed event via relay
 B->>P: At-least-once delivery
 P->>P: Deduplicate and advance watermark
 U->>P: Read versioned view
 P-->>U: Snapshot and watermark
```

```mermaid
flowchart LR
 J[Journal snapshot] --> C[Compare same cutoff]
 E[Static evidence fixture] --> C
 C --> R[Review discrepancy]
 R --> A[Append review evidence]
```

A duplicate event leaves the projection unchanged. A gap marks it incomplete. A review never overwrites the journal. Quorum loss prevents authoritative acceptance.
