# CS-062 — YouTube-like Video Data Flows

## Upload and publish

```mermaid
sequenceDiagram
    participant C as Creator
    participant U as Upload Service
    participant O as Object Storage
    participant T as Transcode
    participant P as Catalog/Policy
    C->>U: Upload session
    U-->>C: Scoped upload URL
    C->>O: Upload source
    O-->>T: Upload complete event
    T->>T: Transcode/thumbnail/segment
    T->>P: Publish metadata/assets
    P-->>C: Published/video state
```

## Playback

```mermaid
sequenceDiagram
    participant V as Viewer
    participant API as Playback API
    participant E as Entitlement/DRM
    participant CD as CDN
    participant WH as Watch History
    V->>API: Request title/profile
    API->>E: Validate entitlement/region
    E-->>V: Manifest/license
    V->>CD: Fetch segments
    CD-->>V: ABR segments
    V->>WH: Periodic watch progress
```

## Live and Shorts

```mermaid
flowchart TD
    A[Live ingest] --> B[Transcode/edge/segment]
    B --> C[Live CDN/chat]
    D[Short upload] --> E[Transcode/thumbnail]
    E --> F[Shorts rank/feed]
    C --> G[Recording/VOD replay]
```
