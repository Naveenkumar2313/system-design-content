# CS-086 — Product Catalog Data Flows

## Product and seller listing

```mermaid
sequenceDiagram
    participant M as Merchandiser
    participant P as Catalog/PIM
    participant S as Seller
    participant O as Outbox
    participant I as Search/Cache
    M->>P: Canonical product/category/variant
    P->>P: Attribute schema/locale/asset
    S->>P: Seller listing/offer/SKU
    P->>O: Versioned catalog event
    O->>I: Search/cache/media update
```

## Bulk ingestion

```mermaid
flowchart TD
    A[CSV/API/feed] --> B[Staging import]
    B --> C[Schema/category/identity validate]
    C --> D[Diff/preview/reject report]
    D --> E{Commit approved}
    E -->|Yes| F[Versioned catalog commit]
    E -->|No| G[Correct/retry]
    F --> H[Outbox/search/cache]
```

## Retrieval and lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Catalog API
    participant CACHE as Catalog Cache
    participant SRC as Catalog Source
    participant IDX as Search
    C->>API: Product/SKU/locale
    API->>CACHE: Versioned lookup
    alt Cache hit
        CACHE-->>C: Catalog view
    else Cache miss
        API->>SRC: Source view
        SRC-->>CACHE: Cache/source view
        CACHE-->>C: Catalog view
    end
    C->>IDX: Search/filter/facet
```
