# CS-095 — Product Recommendation System Data Flows

## Shelf recommendation

```mermaid
sequenceDiagram
    participant U as User
    participant API as Recommendation API
    participant C as Candidate Sources
    participant E as Eligibility
    participant F as Feature Store
    participant R as Ranker
    U->>API: Profile/session/page
    API->>C: Parallel candidate retrieval
    C-->>E: Merged candidates
    E-->>F: Eligible candidates
    F-->>R: Enriched features
    R-->>U: Ranked diverse shelf
```

## Event and training

```mermaid
flowchart TD
    A[View/cart/purchase/return] --> B[Event pipeline]
    B --> C[Nearline feature store]
    B --> D[Batch training data]
    D --> E[Model training]
    E --> F[Validation/experiment]
    F --> G[Ranker deployment]
    C --> H[Next recommendation]
```

## Candidate ranking cascade

```mermaid
flowchart TD
    A[Collaborative] --> E[Merge/dedup]
    B[Content/ANN] --> E
    C[Cart/wishlist/history] --> E
    D[Trending/fresh] --> E
    E --> F[Stock/region/price eligibility]
    F --> G[Light ranker]
    G --> H[Deep ranker]
    H --> I[Diversity/seller/category]
    I --> J[Shelf/impressions]
```
