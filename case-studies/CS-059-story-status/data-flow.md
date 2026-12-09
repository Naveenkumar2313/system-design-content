# CS-059 — Story/Status Data Flows

## Upload and publish

```mermaid
sequenceDiagram
    participant C as Client
    participant U as Upload Service
    participant O as Object Storage
    participant W as Media Worker
    participant S as Story Service
    C->>U: Request upload session
    U-->>C: Scoped URL/session
    C->>O: Upload media
    O-->>W: Completion event
    W->>W: Scan/transcode/thumbnail
    W->>S: Publish active story item
    S-->>C: Story item/expiry
```

## Story tray and view

```mermaid
flowchart TD
    A[Viewer opens tray] --> B[Resolve follow/privacy/hide]
    B --> C[Load active story sessions/items]
    C --> D[Exclude expired/hidden]
    D --> E[Return ordered tray]
    E --> F[Viewer opens item]
    F --> G[Check expiry/privacy]
    G --> H[Deliver CDN media]
    H --> I[Deduplicate/aggregate view]
```

## Expiration

```mermaid
flowchart TD
    A[TTL reached] --> B[Mark story item EXPIRED]
    B --> C[Remove tray/feed index]
    C --> D[Revoke/short-lived media path]
    D --> E{Highlight retained?}
    E -- Yes --> F[Keep/copy permitted highlight]
    E -- No --> G[Lifecycle delete originals/derivatives]
```
