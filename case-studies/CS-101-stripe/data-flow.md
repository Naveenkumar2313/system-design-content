# CS-101 — Data Flow

## Capture and reconciliation
```mermaid
sequenceDiagram
 participant M as Merchant
 participant A as API
 participant D as Financial store
 participant P as Processor
 participant W as Reconciler
 M->>A: Capture with stable key
 A->>D: Reserve and persist operation
 A->>P: Submit stable operation reference
 alt Confirmed
 P-->>A: Success evidence
 A->>D: Atomic state + journal + outbox
 else Unknown outcome
 A-->>M: Pending
 W->>P: Query original reference
 P-->>W: Confirmed evidence
 W->>D: Post once + outbox
 end
 M->>A: Retrieve authoritative state
```
## Refund and payout
Reserve amount transactionally before dispatch. On confirmed success post one balanced journal; on definitive failure release reservation; on ambiguity retain reservation and reconcile. Never retry with a new external reference solely due to timeout.
## Webhook
```mermaid
sequenceDiagram
 participant D as Financial store
 participant R as Outbox relay
 participant B as Broker
 participant W as Delivery worker
 participant M as Merchant endpoint
 D->>R: Committed event
 R->>B: Publish stable event ID
 B->>W: At-least-once delivery
 W->>M: Signed event
 M-->>W: Acknowledge
```
Receiver deduplicates event IDs and retrieves current state if versions arrive out of order. Financial state is independent of delivery acknowledgement.
