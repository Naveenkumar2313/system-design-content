# CS-081 — Amazon-like Marketplace Data Flows

## Search and checkout

```mermaid
sequenceDiagram
    participant C as Customer
    participant CAT as Catalog/Search
    participant CART as Cart/Pricing
    participant INV as Inventory
    participant PAY as Payment/Fraud
    participant O as Order
    C->>CAT: Search/browse
    C->>CART: Add SKU/cart
    C->>CART: Checkout quote
    CART->>INV: Reserve inventory
    INV-->>CART: Reservation/lease
    CART->>PAY: Risk/auth
    PAY-->>O: Authorized/payment ID
    O-->>C: Confirmed order
```

## Fulfillment and tracking

```mermaid
flowchart TD
    A[Paid order] --> B[Fulfillment allocation]
    B --> C[Warehouse pick]
    C --> D[Pack/label]
    D --> E[Carrier handoff]
    E --> F[Tracking events]
    F --> G[Customer ETA]
    G --> H[Delivered/cancel/return]
```

## Return and refund

```mermaid
sequenceDiagram
    participant C as Customer
    participant R as Return
    participant O as Order
    participant P as Payment
    participant I as Inventory
    C->>R: Create RMA
    R->>O: Validate item/state
    R->>P: Refund/capture reconcile
    R->>I: Inspect/restock/quarantine
    R-->>C: Return/refund state
```
