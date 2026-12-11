# CS-067 — YouTube Shorts Data Flows

## Upload and publish

```mermaid
sequenceDiagram
    participant C as Creator
    participant G as API Gateway
    participant U as Upload Service
    participant S as Object Storage
    participant M as Media Pipeline
    participant P as Rights/Moderation
    participant CAT as Catalog/Search
    C->>G: Create upload/draft
    G->>U: Authenticate channel/quota
    U->>S: Signed resumable session
    C->>S: Upload source chunks
    S->>U: Final object/checksum
    U->>M: Transcode/analyze
    M->>S: Renditions/manifest/thumbnail/captions
    M->>P: Copyright/moderation/region/monetization
    P-->>CAT: Published or held state
    CAT-->>C: Short ID/result
```

## Personalized Shorts feed

```mermaid
flowchart TD
    A[Viewer feed request] --> B[Identity/channel/history]
    B --> C[Candidate sources]
    C --> D[Subscriptions]
    C --> E[Interest/topic]
    C --> F[Fresh]
    C --> G[Trending/re-engagement]
    D --> H[Privacy/copyright/moderation filter]
    E --> H
    F --> H
    G --> H
    H --> I[Feature enrichment]
    I --> J[Ranker/diversity/dedup]
    J --> K[Bounded Short page]
    K --> L[CDN manifest/thumbnail prefetch]
```

## Playback and engagement

```mermaid
sequenceDiagram
    participant C as Client
    participant CDN as CDN/Origin
    participant E as Engagement/History
    participant R as Rank/Analytics
    C->>CDN: Manifest/segment/thumbnail
    CDN-->>C: Adaptive playback
    C->>CDN: Prefetch next Shorts
    C->>E: Reaction/comment/watch/history events
    E->>R: Idempotent event stream
    R-->>C: Updated Shorts features
```
