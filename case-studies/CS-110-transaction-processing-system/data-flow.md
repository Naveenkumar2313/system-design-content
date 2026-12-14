# CS-110 — Data flow

## Local execution
```mermaid
sequenceDiagram
 participant C as Caller
 participant A as API
 participant S as Shard authority
 C->>A: Submit operation ID and payload
 A->>S: Execute serializable transaction
 S->>S: Validate identity, constraints, writes, outcome and outbox
 S-->>A: Durable commit or abort
 A-->>C: Outcome and transaction ID
```

## Distributed execution
```mermaid
sequenceDiagram
 participant A as API
 participant T as Replicated coordinator
 participant X as Shard A
 participant Y as Shard B
 A->>T: Register operation and participant set
 T->>X: Prepare
 T->>Y: Prepare
 X-->>T: Durable yes
 Y-->>T: Durable yes
 T->>T: Persist commit decision by quorum
 T->>X: Apply commit
 T->>Y: Apply commit
 X-->>T: Applied
 Y-->>T: Applied
 T->>T: Finalize outcome and outbox atomically
 T-->>A: Committed
```
A no vote leads to durable abort and release of prepared state. An unreachable decision authority leaves prepared participants blocked. A lost response is resolved using the original operation ID. Conflicting reads wait; independent replica reads are not a cross-shard snapshot.

## Event delivery
```mermaid
flowchart LR
 O[Committed outbox] --> R[Relay] --> B[Broker] --> W[Projection worker] --> P[Projection and receipt]
```
The consumer commits its receipt and projection together. Duplicate delivery is expected. No event is emitted for a merely prepared operation.
