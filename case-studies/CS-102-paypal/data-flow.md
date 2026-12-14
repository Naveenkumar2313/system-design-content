# CS-102 — Data Flow

All amounts and accounts are synthetic. The wallet authority owns financial state.

## Internal transfer
```mermaid
sequenceDiagram
 participant U as Customer
 participant A as API
 participant L as Wallet authority
 participant D as Ledger DB
 U->>A: Transfer 20 with operation key
 A->>L: Authorized request
 L->>D: Lock accounts; validate; journal + outbox
 D-->>L: Commit
 L-->>U: Committed operation reference
```

## Checkout and capture
```mermaid
sequenceDiagram
 participant C as Checkout
 participant L as Wallet authority
 participant D as Ledger DB
 C->>L: Authorize after consent
 L->>D: Create active hold
 C->>L: Capture hold
 L->>D: Conditional capture + balanced journal + outbox
 D-->>C: Committed result
```
Expiry competes with capture using the same conditional ACTIVE transition. Refunds reserve remaining refundable amount before posting a compensating journal.

## External withdrawal
```mermaid
sequenceDiagram
 participant W as Withdrawal service
 participant L as Wallet authority
 participant P as Provider adapter
 participant R as Reconciliation
 W->>L: Reserve funds and record operation
 W->>P: Submit durable operation reference
 P-->>W: Unknown outcome
 W->>R: Pending reconciliation
 R->>P: Query original operation
 R->>L: Confirmed payout or definitive failure
```
Confirmed payout posts journal and consumes hold; definitive failure releases hold. Unknown retains hold.

## Events
```mermaid
flowchart LR
 D[Ledger and outbox] --> R[Relay] --> B[Broker] --> N[Notification workers]
 B --> H[History projection]
```
Consumers deduplicate event IDs. History projections never authorize spending. Financial state does not depend on notification success.
