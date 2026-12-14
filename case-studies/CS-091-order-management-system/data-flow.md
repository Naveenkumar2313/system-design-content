# CS-091 — Order Management System Data Flows

## Place and confirm order

```mermaid
sequenceDiagram
    participant C as Checkout
    participant I as Inventory
    participant P as Payment/Fraud
    participant O as Order Ledger
    participant F as Fulfillment
    C->>I: Reserve quote lines
    C->>P: Risk/auth/capture
    C->>O: Intent/order snapshot
    O->>O: State/outbox transaction
    O->>F: Fulfillment event
    O-->>C: Confirmed order
```

## Split shipment

```mermaid
flowchart TD
    A[Confirmed order] --> B[Line allocation]
    B --> C[Warehouse A]
    B --> D[Warehouse B]
    C --> E[Shipment A]
    D --> F[Shipment B]
    E --> G[Tracking/delivery]
    F --> G
    G --> H[Aggregate order state]
```

## Cancel/return/refund

```mermaid
sequenceDiagram
    participant C as Customer
    participant O as Order
    participant I as Inventory
    participant P as Payment
    participant R as Return
    C->>O: Cancel/return request
    O->>I: Release/restock
    O->>P: Refund/capture reconcile
    R->>I: Inspect/quarantine/restock
    R-->>C: Return/refund state
```
