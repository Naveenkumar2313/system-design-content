# CS-087 — Product Search Data Flows

## Catalog indexing

```mermaid
sequenceDiagram
    participant CAT as Catalog
    participant OUT as Outbox
    participant IDX as Index Worker
    participant SH as Search Shards
    participant C as Cache
    CAT->>OUT: Product/SKU/offer version
    OUT->>IDX: Ordered change
    IDX->>IDX: Transform/analyze/validate
    IDX->>SH: Upsert/delete by version
    IDX->>C: Freshness/cache invalidation
```

## Query execution

```mermaid
flowchart TD
    A[Query request] --> B[Parse/analyze/locale]
    B --> C[Autocomplete/spell/synonym]
    C --> D[Text/fuzzy/vector retrieval]
    D --> E[Region/rights/availability filter]
    E --> F[Ranker/merchandising]
    F --> G[Facet/filter/sort]
    G --> H[Stable page/result]
```

## Reindex rollout

```mermaid
flowchart TD
    A[Build shadow index] --> B[Catalog snapshot/events]
    B --> C[Document count/quality check]
    C --> D{Passed}
    D -->|Yes| E[Route replica generation]
    D -->|No| F[Keep old index]
    E --> G[Drain old generation]
```
