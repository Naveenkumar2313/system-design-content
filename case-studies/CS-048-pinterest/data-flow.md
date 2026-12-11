# CS-048 — Data flow

## 1. Upload and publication

```mermaid
sequenceDiagram
 participant C as Client
 participant P as Pin service
 participant O as Object storage
 participant D as Metadata and outbox
 participant B as Broker
 participant W as Workers
 participant I as Index
 C->>P: Request scoped upload grant
 P-->>C: Grant and draft ID
 C->>O: Upload image
 C->>P: Finalize checksum and idempotency key
 P->>D: Commit draft and outbox
 D-->>B: Relay committed event
 B->>W: Variant and embedding jobs
 W->>O: Write deterministic variants
 W->>P: Report unique completion
 P->>D: Publish after required variants and approval
 D-->>B: Publication event via relay
 B->>I: Apply newer public version
```

## 2. Board save

```mermaid
sequenceDiagram
 participant C as Client
 participant S as Board service
 participant A as Policy service
 participant D as Board store
 C->>S: PUT board/pin with idempotency key
 S->>A: Check current editor and Pin access
 A-->>S: Allow or deny
 S->>D: Conditional edge mutation and outbox
 D-->>S: Committed board version
 S-->>C: Version and edge state
```

Authorization must be fenced against membership changes at commit; board membership is checked within the board transaction. Pin access is rechecked on reads even if it changes immediately after a save.

## 3. Discovery

```mermaid
sequenceDiagram
 participant C as Client
 participant S as Discovery
 participant I as Text ANN graph indexes
 participant A as Policy
 participant P as Pin store
 C->>S: Query or image crop and cursor
 S->>I: Retrieve bounded candidates
 I-->>S: IDs and scores
 S->>S: Merge and rerank
 S->>A: Batch current eligibility
 A-->>S: Allowed IDs only
 S->>P: Hydrate allowed IDs with version checks
 S-->>C: Results and bound cursor
```

## 4. Contracts and invariants

| Endpoint | Success | Failure |
|---|---|---|
| POST /pins/uploads | Scoped grant | Invalid size or identity |
| POST /pins/{id}/finalize | Draft version | Invalid checksum or grant |
| PUT /boards/{id}/pins/{pin} | Committed edge/version | Denied or conflict |
| DELETE /boards/{id}/pins/{pin} | Inactive edge | Denied |
| GET /boards/{id}/pins | Authorized page | Denied or expired cursor |
| GET /discovery | Filtered page | Safe fallback or unavailable |
| POST /visual-search | Filtered similar Pins | Invalid image or unavailable |

Use stable event IDs, monotonic aggregate versions and tombstones. Broker delivery is at least once. Exactly-once logical effects require idempotent consumers. A duplicate save must not increment the board version. Private board edges never enter public graph indexes. Deletion denies new grants before asynchronous cleanup. Regional failover requires a new fenced epoch; asynchronous replication may lose recent writes within the stated RPO target.
