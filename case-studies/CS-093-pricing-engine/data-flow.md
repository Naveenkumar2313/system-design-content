# CS-093 — Pricing Engine Data Flows

## Quote calculation

```mermaid
sequenceDiagram
    participant C as Cart/Checkout
    participant P as Price Store
    participant R as Rule Engine
    participant CP as Coupon
    participant Q as Quote Store
    C->>P: SKU/offer/customer/region
    P-->>R: Base/member/seller prices
    R->>R: Candidate rule/precedence/stack
    R->>CP: Coupon eligibility/quota
    CP-->>R: Coupon reservation
    R->>Q: Totals/tax/fee/reasons
    Q-->>C: Immutable quote
```

## Rule publish

```mermaid
flowchart TD
    A[Draft rule] --> B[Schema/money/scope validate]
    B --> C[Canary]
    C --> D[Revenue/margin guardrail]
    D --> E{Passed}
    E -->|Yes| F[Publish version]
    E -->|No| G[Rollback]
    F --> H[Cache/index invalidate]
```

## Quote commit

```mermaid
sequenceDiagram
    participant C as Checkout
    participant Q as Quote
    participant CP as Coupon
    participant O as Order
    C->>Q: Quote ID/input hash
    Q->>CP: Commit reservation
    CP-->>Q: Committed redemption
    Q-->>O: Quote snapshot/payment basis
```
