# CS-068 — Video Streaming Platform Data Flows

## Ingest and publish

```mermaid
sequenceDiagram
    participant C as Content Team
    participant I as Ingestion
    participant T as Transcode/Package
    participant O as Origin/Object
    participant L as License/Catalog
    participant CD as CDN
    C->>I: Upload master/checksum
    I->>T: Validate/transcode/package
    T->>O: Renditions/segments/manifests/subtitles
    T->>L: Metadata/license/DRM state
    L->>CD: Publish availability/prewarm
    L-->>C: Published/held/removed state
```

## Playback

```mermaid
sequenceDiagram
    participant V as Viewer
    participant API as Playback API
    participant E as Entitlement
    participant DRM as DRM License
    participant CD as CDN
    participant H as Watch History
    V->>API: Account/profile/title/device
    API->>E: Subscription/region/license/concurrency
    E-->>API: Authorized
    API->>DRM: Create license
    DRM-->>V: Device/session license
    V->>CD: Manifest/segments/subtitles
    CD-->>V: ABR media
    V->>H: Periodic progress
```

## Recommendation and history

```mermaid
flowchart TD
    A[Allowed watch/search events] --> B[Feature pipeline]
    B --> C[Candidate retrieval]
    C --> D[Ranker]
    D --> E[Entitlement/region/maturity filter]
    E --> F[Personalized shelves]
    G[Progress events] --> H[Watch-history reconcile]
    H --> I[Continue watching]
```
