# CS-078 — Music Streaming Platform Data Flows

## Artist publish

```mermaid
sequenceDiagram
    participant A as Artist
    participant I as Ingestion
    participant P as Audio Processing
    participant CAT as Catalog/Rights
    participant C as CDN/Origin
    A->>I: Upload source/metadata
    I->>P: Validate/rights/processing
    P->>C: Audio variants/features/previews
    P->>CAT: Publish/hold state
    CAT-->>A: Published track state
```

## Playback and sync

```mermaid
sequenceDiagram
    participant L as Listener
    participant API as Playback API
    participant E as Entitlement
    participant CDN as CDN/Cache
    participant Q as Queue/State
    L->>API: Track/playlist/device
    API->>E: Plan/region/device/rights
    E-->>L: Scoped audio asset
    L->>CDN: Stream/cache
    CDN-->>L: Audio
    L->>Q: Position/queue/state
    Q-->>L: Cross-device reconciliation
```

## Offline and analytics

```mermaid
flowchart TD
    A[Offline download request] --> B[Entitlement/rights]
    B --> C[Signed asset/lease]
    C --> D[Device encrypted audio]
    E[Listening events] --> F[Dedup/session pipeline]
    F --> G[History/recommendation]
    F --> H[Ads/creator analytics]
```
