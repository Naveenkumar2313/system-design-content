# CS-041 — Instagram Data Flows

## Post upload and fan-out

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API / Post Service
    participant O as Object Storage
    participant W as Media Worker
    participant Q as Fan-out Queue
    participant F as Feed Service
    C->>A: Create post metadata/request upload
    A-->>C: Scoped upload grant
    C->>O: Upload original image/video
    O-->>W: Media event
    W->>W: Scan/transcode/resize
    W->>A: Processed assets and moderation status
    A->>Q: Publish post event/outbox
    Q-->>F: Precompute or mark hybrid candidate
    F-->>C: Post available according to policy
```

## Feed read

```mermaid
flowchart TD
    A[Feed request] --> B[Load user privacy/graph]
    B --> C[Read precomputed timeline]
    B --> D[Load celebrity/recent candidates]
    C --> E[Merge candidates]
    D --> E
    E --> F[Apply blocks/mute/private/moderation]
    F --> G[Rank and deduplicate]
    G --> H[Return post page and cursor]
```

## Story view

```mermaid
sequenceDiagram
    participant C as Viewer
    participant S as Story Service
    participant I as Active Story Index
    participant O as Object/CDN
    C->>S: Request active stories
    S->>I: Load active followed authors
    I-->>S: Story IDs and expiry
    S-->>C: Story metadata
    C->>O: Stream story media
    C->>S: Aggregated view event
```
