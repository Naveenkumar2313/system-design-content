# CS-075 — Movie Recommendation System Data Flows

## Home recommendation

```mermaid
sequenceDiagram
    participant V as Viewer
    participant API as Recommendation API
    participant P as Profile/Policy
    participant C as Candidate Sources
    participant F as Feature Store
    participant R as Ranker/Shelf
    V->>API: Profile/context/home
    API->>P: Profile/maturity/region/license
    API->>C: Collaborative/content/trending/continue
    C-->>API: Merged candidates
    API->>F: Profile/title/episode features
    F-->>R: Enriched candidates
    R-->>V: Personalized shelves
```

## Interaction and training

```mermaid
flowchart TD
    A[Watch/rating/list/skip/preview] --> B[Profile event pipeline]
    B --> C[Nearline profile features]
    B --> D[Batch training data]
    D --> E[Collaborative/content/hybrid model]
    E --> F[Validation/experiment]
    F --> G[Ranker/embedding deployment]
    C --> H[Continue/next episode]
    G --> I[Next recommendation]
```

## Candidate and shelf ranking

```mermaid
flowchart TD
    A[Collaborative] --> E[Merge/dedup]
    B[Content] --> E
    C[Trending/fresh] --> E
    D[Continue/search] --> E
    E --> F[License/maturity/region filter]
    F --> G[Feature/rank]
    G --> H[Genre/franchise/episode caps]
    H --> I[Personalized shelves]
```
