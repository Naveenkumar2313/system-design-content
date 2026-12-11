# CS-063 — Spotify-like Audio Data Flows

## Playback

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API/Playback
    participant E as Entitlement
    participant CDN as Audio CDN
    participant H as History
    C->>API: Play track
    API->>E: Validate plan/region/device
    E-->>C: Asset/license/cache state
    C->>CDN: Fetch audio/segments
    CDN-->>C: Audio
    C->>H: Position/event
```

## Upload/catalog

```mermaid
flowchart TD
    A[Artist upload] --> B[Object storage]
    B --> C[Transcode/audio process]
    C --> D[Catalog metadata]
    D --> E[Search index]
    E --> F[Rights/entitlement publish]
    F --> G[Playback availability]
```
