# CS-089 — Wishlist Data Flows

## Save and remove

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Wishlist API
    participant M as Membership Store
    participant O as Outbox
    C->>API: Save/remove/restore
    API->>M: Mutation ID/list/SKU/sequence
    M-->>C: Membership state/version
    M->>O: Save/remove event
```

## Guest merge

```mermaid
flowchart TD
    A[Guest wishlist] --> C[Merge request]
    B[Account wishlist] --> C
    C --> D[Merge ID/dedup]
    D --> E[Line conflict policy]
    E --> F[Account result]
    F --> G[Tombstone guest]
```

## Price/stock notification

```mermaid
flowchart TD
    A[Price/stock event] --> B[SKU/offer watch partition]
    B --> C[Active watch reverse index]
    C --> D[Preference/rate/last-seen]
    D --> E[Dedup notification]
    E --> F[Push/email/in-app]
```
