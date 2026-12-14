# CS-106 — Data Flow

All flows use synthetic accounts. The posting authority owns financial state; projections are derived.

## Internal transfer

```mermaid
sequenceDiagram
 participant C as Client
 participant A as API
 participant L as Posting authority
 participant D as Ledger DB
 participant O as Outbox relay
 C->>A: Transfer with operation key
 A->>L: Authorized request
 L->>D: Begin; lock accounts in stable order
 D-->>L: Current balances and restrictions
 alt Eligible and sufficient funds
 L->>D: Commit operation, balanced journal, balances, outbox
 D-->>L: Durable commit
 L-->>A: Committed operation ID
 A-->>C: Success
 O->>D: Read committed outbox
 else Rejected
 L->>D: Roll back financial changes
 L-->>A: Rejection
 A-->>C: Rejected
 end
```

## External withdrawal

```mermaid
sequenceDiagram
 participant A as API
 participant L as Posting authority
 participant W as External worker
 participant R as Simulated rail
 A->>L: Reserve funds and persist operation
 L-->>A: Pending
 W->>L: Read durable operation
 W->>R: Submit stable operation reference
 alt Confirmed success
 R-->>W: Confirmed debit outcome
 W->>L: Consume hold and post balanced journal
 else Definitive failure
 R-->>W: Confirmed failure
 W->>L: Release hold
 else Unknown
 W->>L: Keep hold and mark pending reconciliation
 W->>R: Query original reference
 end
```

## Interest and statements

Scheduler calculates accrual from eligible balance and versioned rule, persists unique account/period record, submits idempotent posting on configured date. Posting authority commits interest expense debit and deposit liability credit. Outbox publishes journal ID; statement consumer deduplicates and advances contiguous watermark. Statement opening balance plus signed entries equals closing balance. A projection gap must be repaired before claiming a complete watermark.

## Invariants

Every journal balances per currency; one logical posting per operation; available = posted minus active holds; no negative available balance for this no-overdraft model. Unknown external outcomes retain reservations. Reconciliation compares rail evidence with operations and clearing ledger; corrections are linked journals with approval.
