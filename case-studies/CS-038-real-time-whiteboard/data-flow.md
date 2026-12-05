# CS-038 — Real-Time Whiteboard Data Flows

## Three-user collaboration

```mermaid
sequenceDiagram
    participant A as User A
    participant B as User B
    participant C as User C
    participant G as Realtime Gateway
    participant L as Canvas Sync
    participant DB as Board DB
    A->>G: Create rectangle
    B->>G: Add sticky note
    C->>G: Draw arrow
    A->>G: Move rectangle
    G->>L: Order and validate object operations
    L->>DB: Persist operation/outbox
    L-->>A: Acknowledged revision
    L-->>B: Broadcast object update
    L-->>C: Broadcast object update
```

## Stroke streaming

```mermaid
flowchart TD
    A[Pointer move] --> B[Local stroke points]
    B --> C[Batch points]
    C --> D[Stable stroke ID chunk operation]
    D --> E[Canvas Sync append]
    E --> F[Broadcast partial stroke]
    F --> G[Pointer up]
    G --> H[Final commit operation]
```

## Offline reconnect

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Sync Service
    participant L as Canvas Sync
    participant DB as Snapshot / Operations
    C->>C: Queue local object operations
    C->>S: Reconnect with base revision
    S->>DB: Load snapshot/missing operations
    DB-->>S: Latest state/tail
    S-->>C: Server state
    C->>L: Merge local CRDT/operation queue
    L-->>C: Final acknowledged state
```
