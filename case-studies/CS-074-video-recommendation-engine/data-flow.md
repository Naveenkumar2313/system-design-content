# CS-074 — Video Recommendation Engine Data Flows

## Feed recommendation

```mermaid
sequenceDiagram
    participant V as Viewer
    participant API as Recommendation API
    participant P as Policy
    participant C as Candidate Sources
    participant F as Feature Store
    participant R as Ranker
    V->>API: Profile/context/page
    API->>P: Mandatory eligibility
    API->>C: Parallel candidate retrieval
    C-->>API: Merged candidates
    API->>F: User/video/context features
    F-->>R: Enriched candidates
    R-->>V: Ranked/diverse page
```

## Event and training pipeline

```mermaid
flowchart TD
    A[Impressions/outcomes] --> B[Event pipeline]
    B --> C[Nearline feature store]
    B --> D[Batch data warehouse]
    D --> E[Dataset builder]
    E --> F[Model training]
    F --> G[Validation/experiment]
    G --> H[Ranker deployment]
    C --> I[Serving session features]
    I --> R[Next recommendation]
```

## Candidate ranking cascade

```mermaid
flowchart TD
    A[Follow candidates] --> E[Merge/dedup/filter]
    B[ANN candidates] --> E
    C[Trending/fresh] --> E
    D[Search/history] --> E
    E --> F[Feature enrichment]
    F --> G[Light ranker]
    G --> H[Deep ranker]
    H --> I[Policy/diversity/post-rank]
    I --> J[Page/cursor/impression]
```
