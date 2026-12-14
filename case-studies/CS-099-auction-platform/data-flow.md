# CS-099 — Data Flow

## Bid and publication
```mermaid
sequenceDiagram
 participant C as Bidder
 participant G as Gateway
 participant A as Bid authority
 participant D as Authority DB
 participant R as Outbox relay
 participant B as Broker
 participant P as Projection worker
 participant W as Realtime gateway
 C->>G: Bid maximum and idempotency key
 G->>A: Authenticated admitted request
 A->>D: Lock auction; check epoch and existing key
 A->>D: Check deadline; commit bid, state, response and outbox
 D-->>A: Commit confirmed
 A-->>C: Accepted version or rejection via gateway
 R->>D: Read committed outbox
 R->>B: Publish public versioned event
 B->>P: Deliver event
 P->>W: Updated public snapshot
 W-->>C: Public price and version
```
Private maxima remain in authority storage. Replayed events cannot regress projection versions. If the response is lost, the same authenticated key retrieves the stored result, even after closing.

## Close and settlement
```mermaid
sequenceDiagram
 participant S as Scheduler
 participant A as Bid authority
 participant D as Authority DB
 participant B as Broker
 participant O as Settlement
 participant P as Payment provider
 S->>A: Close due auction
 A->>D: Lock and check deadline, epoch, state
 A->>D: Commit unique result and outbox
 D-->>A: Terminal result
 Note over D,B: Outbox relay publishes committed result
 B->>O: Sold result only
 O->>O: Create unique order and stable payment key
 O->>P: Request payment
 P-->>O: Outcome or timeout
 O->>P: Reconcile ambiguous outcome
 O->>O: Confirm payment before fulfillment
```
Unsold results create no order. Repeated close attempts return the existing result. Failed payment does not change the winner.

## Reconnect and regional recovery
Client requests a versioned snapshot and discards older events. Gaps trigger resync. Regional gateways route mutations to the current owner; a consensus-backed directory grants a higher epoch before failover and storage rejects obsolete epochs. No quorum means no authoritative mutation.

## State transitions
OPEN -> CLOSED_SOLD or CLOSED_UNSOLD; terminal auction state is immutable. Order state: PENDING_PAYMENT -> PAID or FAILED; ambiguous outcomes remain PENDING_PAYMENT until reconciled. Fulfillment requires PAID. Bid acceptance and close share the same serialization lock.
