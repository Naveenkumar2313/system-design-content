# CS-036 — Collaborative Document Editing Data Flows

## Join and edit

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API / Load Balancer
    participant D as Document Service
    participant L as Collaboration Service
    participant DB as Document DB
    participant R as Room Peers
    C->>G: Open document + authenticate
    G->>D: Check role and load snapshot
    D-->>C: Snapshot + revision
    C->>L: Join room
    C->>L: Operation ID + base revision + delta
    L->>L: Validate, transform/merge, assign revision
    L->>DB: Persist operation/outbox
    L-->>C: Acknowledged revision
    L-->>R: Broadcast revision update
```

## OT versus CRDT conflict example

```mermaid
flowchart TD
    A[Base document: empty] --> B[User A inserts Hello at position 0]
    A --> C[User B inserts World at position 0]
    B --> D{Conflict strategy}
    C --> D
    D -- OT --> E[Transform concurrent operations against each other]
    D -- CRDT --> F[Unique IDs and deterministic merge positions]
    E --> G[Server order defines HelloWorld or WorldHello]
    F --> G
```

## Offline reconnection

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Sync Service
    participant L as Collaboration Service
    participant DB as Snapshot / Operations
    C->>C: Edit locally and queue operations
    C->>S: Reconnect with base revision
    S->>DB: Load snapshot and missing revisions
    DB-->>S: Latest snapshot/tail
    S-->>C: Server state
    C->>L: Merge queued update with server state
    L-->>C: Final merged revision and ack
```
