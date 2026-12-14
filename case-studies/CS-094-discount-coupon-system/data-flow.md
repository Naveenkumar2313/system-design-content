# CS-094 — Discount/Coupon System Data Flows

## Coupon validate and reserve

```mermaid
sequenceDiagram
    participant C as Cart/Checkout
    participant V as Coupon Validation
    participant R as Rule Engine
    participant Q as Quota/Counter
    participant QS as Quote Store
    C->>V: Code/account/cart/region
    V->>R: Eligibility/stack/conflict
    R-->>V: Discount/reasons
    V->>Q: Reserve global/account quota
    Q-->>QS: Reservation/redemption ID
    QS-->>C: Quote with coupon
```

## Redemption commit/release

```mermaid
sequenceDiagram
    participant O as Order
    participant QS as Quote
    participant CP as Coupon
    O->>QS: Quote ID/input hash
    QS->>CP: Commit reservation
    CP-->>O: Committed redemption
    O->>CP: Cancel/return/refund
    CP-->>O: Release/refund state
```

## Campaign rollback

```mermaid
flowchart TD
    A[Campaign/coupon version] --> B[Canary]
    B --> C[Margin/revenue/abuse guardrail]
    C --> D{Passed}
    D -->|Yes| E[Publish]
    D -->|No| F[Rollback]
    E --> G[Index/cache update]
    F --> G
```
