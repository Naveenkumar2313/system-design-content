# CS-090 — Inventory Management System Data Flows

## Reservation

```mermaid
sequenceDiagram
    participant O as Checkout/Order
    participant I as Inventory
    participant B as Balance/Ledger
    participant W as WMS
    O->>I: Reserve SKU/location/quantity
    I->>B: Atomic available/reserved
    B-->>O: Reservation/lease
    O->>I: Confirm/cancel/timeout
    I->>B: Confirm/release ledger
    W-->>B: Pick/ship/return events
```

## WMS and reconciliation

```mermaid
flowchart TD
    A[Receipt/pick/ship/return] --> B[Event ID/dedup]
    B --> C[Ledger mutation]
    C --> D[Balance/state update]
    D --> E[Channel availability]
    F[Cycle/WMS snapshot] --> G[Reconciliation]
    G --> H{Mismatch}
    H -->|Yes| I[Hold/approved adjustment]
    H -->|No| J[Close reconcile]
```

## Transfer

```mermaid
sequenceDiagram
    participant S as Source
    participant I as Inventory
    participant T as Transit
    participant D as Destination
    S->>I: Transfer initiate
    I->>T: Source decrement/in-transit increment
    T->>D: Shipment event
    D->>I: Receipt event
    I->>I: In-transit decrement/on-hand increment
```
