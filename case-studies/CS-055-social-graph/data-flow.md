# CS-055 — Social Graph Data Flows

## Create/remove relationship

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Graph Service
    participant P as Privacy
    participant E as Edge Store
    participant K as Cache/Projection
    C->>G: Create/remove directed edge
    G->>P: Validate block/privacy/account
    P-->>G: Allow/deny
    G->>E: Unique edge transition + outbox
    E-->>K: Graph event
    K-->>G: Invalidate/update neighbors
```

## Mutual/friends-of-friends

```mermaid
flowchart TD
    A[Source user] --> B[Load outgoing/incoming neighbors]
    B --> C[Apply block/privacy/type filter]
    C --> D{Mutual or FoF?}
    D -- Mutual --> E[Intersect user sets]
    D -- FoF --> F[One bounded extra hop]
    F --> G[Deduplicate and remove existing]
    E --> H[Rank/cursor/limit]
    G --> H
```

## Shortest path

```mermaid
flowchart TD
    A[Source/target query] --> B[Validate depth/type/privacy]
    B --> C[Bi-directional/BFS traversal]
    C --> D{Node found?}
    D -- Yes --> E[Return bounded path]
    D -- No --> F[No accessible path]
    C --> G{Limit reached?}
    G -- Yes --> H[Timeout/partial/no result]
```
