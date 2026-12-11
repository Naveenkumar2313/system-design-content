# CS-065 — TikTok-like Short Video Data Flows

## Upload and publish

```mermaid
sequenceDiagram
    participant C as Creator
    participant G as API Gateway
    participant U as Upload Service
    participant S as Object Storage
    participant T as Transcode
    participant M as Moderation/Rights
    participant CAT as Catalog/Search
    C->>G: Start/resume upload
    G->>U: Authenticated session
    U->>S: Signed multipart session
    C->>S: Upload source chunks
    S->>U: Final object/hash
    U->>T: Transcode job
    T->>S: Renditions/segments/thumbnails
    T->>M: Metadata/media checks
    M-->>CAT: Publish/hold/remove state
    CAT-->>C: Published video ID
```

## Personalized feed

```mermaid
flowchart TD
    A[Client feed request] --> B[Feed service]
    B --> C[Candidate retrieval]
    C --> D[Recent/fresh candidates]
    C --> E[Following candidates]
    C --> F[Discovery candidates]
    C --> G[Local/trending candidates]
    D --> H[Privacy/rights/safety filter]
    E --> H
    F --> H
    G --> H
    H --> I[Feature enrichment]
    I --> J[Ranker/diversity]
    J --> K[Bounded feed page]
    K --> L[Client prefetch]
```

## Playback and engagement

```mermaid
sequenceDiagram
    participant C as Client
    participant CDN as CDN/Origin Shield
    participant E as Engagement Service
    participant R as Event/Rank Pipeline
    C->>CDN: Manifest/segment
    CDN-->>C: Adaptive media
    C->>CDN: Prefetch next candidates
    C->>E: Like/share/comment/watch events
    E->>R: Idempotent event stream
    R-->>C: Updated ranking features
```
