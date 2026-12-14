# CS-082 — Flipkart-like Marketplace Data Flows

## Search and checkout

```mermaid
sequenceDiagram
    participant C as Customer
    participant S as Search/Pincode
    participant CART as Cart/Pricing
    participant INV as Inventory
    participant PAY as Payment/Fraud
    participant O as Order
    C->>S: Search/pincode
    C->>CART: Add SKU/checkout
    CART->>INV: Reserve stock
    INV-->>CART: Reservation/lease
    CART->>PAY: Payment/COD/risk
    PAY-->>O: Authorized/payment state
    O-->>C: Confirmed order
```

## Fulfillment and tracking

```mermaid
flowchart TD
    A[Paid/COD order] --> B[Warehouse/seller allocation]
    B --> C[Pick/pack]
    C --> D[Carrier/hub handoff]
    D --> E[Tracking events]
    E --> F[Pincode ETA]
    F --> G[Delivered/cancel/return]
```

## Flash sale

```mermaid
flowchart TD
    A[Sale request] --> B[Virtual queue/admission]
    B --> C{Admitted}
    C -->|No| D[Wait/reject]
    C -->|Yes| E[Sale slot/inventory lease]
    E --> F[Cart/checkout]
    F --> G{Pay/COD success}
    G -->|Yes| H[Confirm order]
    G -->|No| I[Release lease]
```
