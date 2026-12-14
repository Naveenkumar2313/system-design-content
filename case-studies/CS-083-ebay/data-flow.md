# CS-083 — eBay-like Marketplace Data Flows

## Bid and proxy update

```mermaid
sequenceDiagram
    participant B as Bidder
    participant API as Bid API
    participant A as Auction State
    participant L as Bid Ledger
    participant R as Realtime
    B->>API: Proxy max/bid ID
    API->>A: Serialized auction transaction
    A->>A: Deadline/increment/proxy
    A->>L: Append accepted/outbid
    A->>R: Winner/price/outbid events
    R-->>B: Realtime update
```

## Auction close

```mermaid
flowchart TD
    A[Deadline scheduler] --> B[Lease auction]
    B --> C[CAS open to closing]
    C --> D[Reserve/minimum eligibility]
    D --> E{Eligible winner}
    E -->|Yes| F[Write closed outcome]
    E -->|No| G[Write unsold outcome]
    F --> H[Create invoice/order]
    G --> I[Notify/relist]
    H --> J[Payment/shipping]
```

## Fixed price and dispute

```mermaid
sequenceDiagram
    participant B as Buyer
    participant O as Order/Payment
    participant S as Seller/Shipping
    participant P as Protection
    B->>O: Buy-It-Now/fixed checkout
    O-->>S: Paid order
    S->>P: Shipment/tracking
    P-->>B: Confirmation/protection
    B->>P: Return/dispute if needed
```
