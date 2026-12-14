# CS-088 — Shopping Cart Data Flows

## Cart mutation

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Cart API
    participant S as Cart Store
    participant OUT as Cart Outbox
    C->>API: Add/remove/save/quantity
    API->>S: Mutation ID/state sequence
    S-->>C: Updated cart line/version
    S->>OUT: Mutation event
```

## Guest merge

```mermaid
flowchart TD
    A[Guest cart] --> C[Merge request]
    B[Account cart] --> C
    C --> D[Merge ID/idempotency]
    D --> E[Line conflict policy]
    E --> F[Account cart result]
    F --> G[Tombstone guest]
```

## Quote and checkout

```mermaid
sequenceDiagram
    participant C as Cart
    participant Q as Quote
    participant P as Price/Promo
    participant I as Inventory
    participant O as Order
    C->>Q: Cart snapshot/version
    Q->>P: Revalidate price/promo/tax
    Q->>I: Check/reserve availability
    I-->>Q: Reservation/quote
    Q-->>O: Immutable quote/intent
```
