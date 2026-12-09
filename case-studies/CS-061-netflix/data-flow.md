# CS-061 — Netflix-like Video Streaming Data Flows

## Ingest and publish

```mermaid
sequenceDiagram
    participant C as Content Team
    participant I as Ingestion
    participant T as Transcode
    participant O as Origin/Object
    participant CA as Catalog
    participant CD as CDN
    C->>I: Upload master
    I->>T: Validate + encode renditions/segments
    T->>O: Store master/rendition/manifest/subtitles
    T->>CA: Publish metadata/license availability
    T->>CD: Prewarm popular assets
```

## Playback

```mermaid
sequenceDiagram
    participant V as Viewer
    participant API as Playback API
    participant E as Entitlement/DRM
    participant CD as CDN
    participant H as Watch History
    V->>API: Auth/profile/title
    API->>E: Validate subscription/region/device
    E-->>V: Manifest/license
    V->>CD: Fetch manifest/segments
    CD-->>V: Media segments
    V->>H: Periodic watch position
```

## Recommendation

```mermaid
flowchart TD
    A[Viewing/search/rating events] --> B[Feature pipeline]
    B --> C[Candidate retrieval]
    C --> D[Rank/re-rank]
    D --> E[Catalog/entitlement filter]
    E --> F[Personalized catalog]
```
