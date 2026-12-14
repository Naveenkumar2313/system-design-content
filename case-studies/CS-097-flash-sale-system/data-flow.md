# CS-097 — Flash Sale System Data Flows

## Queue and reservation

```mermaid
sequenceDiagram
    participant C as Customer
    participant Q as Queue
    participant R as Risk
    participant S as Sale Counter
    participant O as Checkout
    C->>Q: Join sale
    Q->>R: Bot/account/velocity
    R-->>Q: Admit/reject
    Q-->>C: Signed sale token
    C->>S: Reserve SKU/token
    S-->>C: Reservation/lease
    C->>O: Checkout/intent
```

## Confirm and release

```mermaid
flowchart TD
    A[Reservation lease] --> B{Checkout/payment}
    B -->|Success| C[Confirm reservation]
    C --> D[Create order/sold ledger]
    B -->|Timeout/cancel| E[Release stock]
    B -->|Payment fail| F[Release/retry/reconcile]
```

## Reconcile and rollback

```mermaid
flowchart TD
    A[Counter snapshot] --> B[Lease/order ledger]
    B --> C[Compare stock]
    C --> D{Mismatch}
    D -->|Yes| E[Hold/approved adjustment]
    D -->|No| F[Close reconcile]
    G[Operator stop] --> H[Disable admission]
    H --> I[Release/cancel policy]
```
