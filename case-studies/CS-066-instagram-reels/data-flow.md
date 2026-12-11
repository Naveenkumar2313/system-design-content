# CS-066 — Instagram Reels Data Flows

## Upload and publish

```mermaid
sequenceDiagram
    participant C as Creator
    participant G as API Gateway
    participant U as Upload Service
    participant S as Object Storage
    participant M as Media Pipeline
    participant P as Policy/Rights
    participant CAT as Catalog/Search
    C->>G: Create Reel draft/upload session
    G->>U: Authenticate and validate
    U->>S: Signed multipart session
    C->>S: Upload source chunks
    S->>U: Final object/checksum
    U->>M: Transcode/analyze
    M->>S: Renditions/manifest/thumbnail/captions
    M->>P: Safety/audio/age/region checks
    P-->>CAT: Published or held state
    CAT-->>C: Reel ID/result
```

## Personalized feed

```mermaid
flowchart TD
    A[Client feed request] --> B[Identity and graph]
    B --> C[Candidate sources]
    C --> D[Followed]
    C --> E[Interest]
    C --> F[Fresh]
    C --> G[Trending]
    D --> H[Privacy/rights/safety filter]
    E --> H
    F --> H
    G --> H
    H --> I[Feature enrichment]
    I --> J[Ranker/diversity/dedup]
    J --> K[Bounded Reel page]
    K --> L[CDN manifest/thumbnail prefetch]
```

## Playback and engagement

```mermaid
sequenceDiagram
    participant C as Client
    participant CDN as CDN/Origin
    participant E as Engagement
    participant R as Rank/Analytics
    C->>CDN: Manifest/segment/thumbnail
    CDN-->>C: Adaptive playback
    C->>CDN: Prefetch next Reels
    C->>E: Like/comment/share/watch events
    E->>R: Idempotent event stream
    R-->>C: Updated feed features
```
