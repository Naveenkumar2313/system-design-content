# CS-118 — Data flow

## Synthetic command and execution

```mermaid
sequenceDiagram
 participant L as Learner scenario
 participant O as Order manager
 participant R as Resource store
 participant V as Fictional venue
 participant B as Broker
 participant P as Portfolio projector
 L->>O: Advance prerecorded command
 O->>R: Atomic reservation and outbox
 R-->>O: Durable acceptance
 O-->>L: Accepted, not executed
 O->>V: Durable synthetic instruction
 V->>V: Commit next sequence
 V->>B: Publish committed result
 B->>O: Apply result once
 B->>P: Apply execution once
 P->>P: Atomic effect and deduplication
```

The O to V arrow abstracts a durable relay. Unknown results retain reservations. Duplicate command identities return original outcomes; changed payloads are rejected.

## Snapshot recovery

```mermaid
sequenceDiagram
 participant G as Quote gateway
 participant C as Classroom client
 G-->>C: Snapshot sequence 10
 G-->>C: Delta 12
 C->>G: Request fresh snapshot
 G-->>C: Snapshot sequence 12
 G-->>C: Delta 13
```

## Settlement

Committed execution -> durable broker -> settlement simulator -> balanced journal -> portfolio projection. Unique execution identity prevents duplicate journals. Four fictional units and forty fictional currency counters move in opposite directions; totals remain unchanged. No live funds or securities exist.
