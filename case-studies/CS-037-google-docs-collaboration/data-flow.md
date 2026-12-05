# CS-037 — Google Docs-like Collaboration Data Flows

## Three-user collaboration sequence

```mermaid
sequenceDiagram
    participant A as User A
    participant B as User B
    participant C as User C
    participant G as API / Realtime Gateway
    participant P as Permission
    participant L as Collaboration
    participant DB as Document DB
    A->>G: Create/share document
    G->>P: Validate roles
    B->>G: Open as editor
    C->>G: Open as commenter
    G-->>A,B,C: Snapshot + revision + room
    A->>L: Paragraph edit
    B->>L: Concurrent insert
    C->>L: Suggest deletion/comment
    L->>L: Validate, merge, assign revisions
    L->>DB: Persist operation/outbox
    L-->>A,B,C: Broadcast acknowledged updates
```

## Conflict merge

```mermaid
flowchart TD
    A[Base document] --> B[User A insert Hello]
    A --> C[User B insert World]
    B --> D{OT or CRDT}
    C --> D
    D -- OT --> E[Transform against server order]
    D -- CRDT --> F[Unique deterministic positions]
    E --> G[Convergent ordered document]
    F --> G
```

## Offline reconnect

```mermaid
sequenceDiagram
    participant C as Offline Client
    participant S as Sync Service
    participant L as Collaboration
    participant DB as Snapshot / Operations
    C->>C: Edit locally and queue operation
    C->>S: Reconnect with base revision
    S->>DB: Load snapshot/missing revisions
    DB-->>S: Current state/tail
    S-->>C: Server state
    C->>L: Merge local queue
    L-->>C: Merged acknowledged revision
```
