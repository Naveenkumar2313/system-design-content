# CS-103 — Data Flow

## Order and payment
```mermaid
sequenceDiagram
 participant M as Merchant
 participant A as Merchant API
 participant O as Orchestrator
 participant D as Financial store
 participant P as Simulated provider
 M->>A: Create order with idempotency key
 A->>D: Commit immutable order
 A-->>M: Order ID
 M->>O: Start synthetic attempt
 O->>D: Persist operation and provider reference
 O->>P: Submit through selected rail
 alt Confirmed capture
 P-->>O: Authenticated success evidence
 O->>D: Atomic state, journal and outbox commit
 else Ambiguous result
 O->>D: Mark UNKNOWN
 O->>P: Query original reference during reconciliation
 end
```
## Webhook delivery
```mermaid
sequenceDiagram
 participant D as Financial store
 participant R as Outbox relay
 participant B as Broker
 participant W as Webhook worker
 participant M as Merchant
 D->>R: Committed event
 R->>B: Publish stable event ID
 B->>W: Deliver event
 W->>M: Signed notification
 M-->>W: Acknowledge
 W->>B: Acknowledge job
```
## Refund and settlement
```mermaid
sequenceDiagram
 participant A as Merchant API
 participant D as Financial store
 participant P as Simulated provider
 A->>D: Reserve refund under capture lock
 D-->>A: Pending refund ID
 A->>P: Dispatch durable refund operation
 P-->>A: Confirmed result or unknown
 A->>D: Commit refund journal or retain reservation
 Note over D: Settlement reserves reconciled eligible payable
```
A provider timeout never authorizes a second charge. Duplicate callbacks preserve journal uniqueness. A late conflicting result is quarantined. Settlement uses its own durable operation and reconciled evidence. All diagrams are educational; no live payment connection is required.
