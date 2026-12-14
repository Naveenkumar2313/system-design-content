# CS-107 — Data flow

All participants and amounts are synthetic. The posting authority owns the local transaction boundary.

## Authorization and capture

```mermaid
sequenceDiagram
 participant M as Merchant
 participant A as API
 participant D as Posting authority
 participant W as Orchestrator
 participant P as Simulated partner
 M->>A: Authorize (idempotency key)
 A->>D: Persist operation and outbox atomically
 D-->>A: Operation ID
 A-->>M: Accepted / pending
 D-->>W: Durable command via relay and broker
 W->>P: Authorize using stable reference
 P-->>W: Confirmed approval
 W->>D: Commit authorization state
 M->>A: Capture
 A->>D: Claim capture slot and persist command
 D-->>W: Durable capture command
 W->>P: Capture using stable reference
 alt Confirmed success
 P-->>W: Confirmation
 W->>D: Commit state, balanced journal and outbox
 else Response lost
 W->>D: Mark unknown; retain capture slot
 W->>P: Query original reference
 end
```

## Refund and clearing

```mermaid
sequenceDiagram
 participant M as Merchant
 participant D as Posting authority
 participant W as Orchestrator
 participant P as Simulated partner
 participant R as Reconciliation
 M->>D: Refund request via API
 D->>D: Reserve amount atomically
 D-->>W: Durable refund command
 W->>P: Refund with stable reference
 P-->>W: Confirmed result
 W->>D: Post refund or release reservation on definitive failure
 P->>R: Clearing file and settlement evidence
 R->>R: Validate import identity, reference, amount, currency
 R->>D: Request unique settlement allocation
 D->>D: Commit allocation and balanced journal
```

Unknown results retain reservations. A repeated import or event cannot create a second journal. Notification consumers receive committed events via the outbox and broker; their delivery status does not change financial state. Regional mutations require a valid ownership epoch.
