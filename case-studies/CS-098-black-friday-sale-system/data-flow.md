# CS-098 — Data Flow

## 1. Browse and admission
```mermaid
sequenceDiagram
 participant U as Shopper
 participant E as CDN / Edge
 participant C as Catalog
 participant A as Admission
 U->>E: Browse campaign
 alt Cache miss
 E->>C: Fetch versioned catalog
 C-->>E: Advisory price and availability
 end
 E-->>U: Product page
 U->>A: Request checkout admission
 A-->>U: Waiting status or expiring grant
```
## 2. Checkout and reservation
```mermaid
sequenceDiagram
 participant U as Shopper
 participant O as Checkout orchestrator
 participant Q as Quote service
 participant I as Inventory
 participant P as Payment adapter
 participant R as Order service
 U->>O: Start checkout with grant and stable key
 O->>Q: Validate cart and campaign version
 Q-->>O: Immutable quote
 O-->>U: 202 and checkout ID after durable write
 loop Each distinct SKU line
 O->>I: Reserve with checkout and SKU key
 I-->>O: Held or unavailable
 end
 alt Any line unavailable
 O->>I: Release successful holds
 else All held
 O->>P: Authorize with stable operation ID
 alt Authorized and holds valid
 O->>I: Commit each hold
 alt All committed
 O->>R: Confirm order idempotently
 O->>P: Capture with separate stable ID
 else Partial commit failure
 O->>I: Compensate commitments and release holds
 O->>P: Void authorization
 end
 else Declined
 O->>I: Release holds
 else Unknown outcome
 O->>P: Reconcile original operation
 end
 end
```
## 3. Outbox and fulfillment
```mermaid
sequenceDiagram
 participant S as Order / payment store
 participant B as Outbox relay
 participant K as Broker
 participant F as Fulfillment
 S->>S: Commit captured state and outbox event atomically
 B->>S: Read unpublished event
 B->>K: Publish at least once
 K->>F: Captured order event
 F->>S: Validate confirmed and captured state
 F->>F: Deduplicate and create shipment operation
```
## 4. State and API contracts
Checkout: PENDING -> RESERVING -> HELD -> AUTH_PENDING -> COMMITTING -> CONFIRMED. Failure paths enter COMPENSATING before REJECTED or CANCELLED. Unknown payment remains AUTH_PENDING until resolved; expired holds prevent confirmation. Capture state is independent: NOT_STARTED -> PENDING -> CAPTURED or FAILED; unknown remains pending. Fulfillment starts only when confirmed and captured. Reservation: HELD -> COMMITTED or RELEASED; cancellation of a committed line is a separate audited transition before fulfillment.

| Endpoint | Contract |
|---|---|
| POST /v1/checkouts | Grant, cart version, idempotency key; 202 with durable ID |
| GET /v1/checkouts/{id} | Owner-only state and payment status |
| POST /v1/checkouts/{id}/cancel | Conditional cancellation; reconcile in-flight payment |
| POST /v1/payment-webhooks | Verify signature, deduplicate, reconcile contradictory events |

Stock invariant per fixed pool: available + held + committed = allocation; all nonnegative. No external provider call inside stock transaction. A late authorization after expiry is voided; unexpected capture is refunded. No fulfillment on missing stock commitment. All mutations use authoritative ownership epoch. See research.md sections 07–09 for details.
