# CS-105 — Data Flow

All values and participants are synthetic. The wallet authority is the only financial writer.

## Internal transfer

```mermaid
sequenceDiagram
 participant C as Client
 participant A as API
 participant W as Wallet authority
 participant D as Ledger database
 participant R as Outbox relay
 participant B as Broker
 C->>A: Transfer with operation key
 A->>W: Authorized command
 W->>D: Atomic key check, locks, balance check, journal, balances, outbox
 D-->>W: Commit or decline
 W-->>A: Stored result
 A-->>C: Operation status
 R->>D: Read committed outbox
 R->>B: Publish event
```

Duplicate keys with identical payload return the original result; mismatched payloads conflict. Journal debit equals credit per currency. Notification failure does not undo commit.

## Withdrawal

```mermaid
sequenceDiagram
 participant C as Client
 participant W as Wallet authority
 participant F as Funding orchestrator
 participant P as Synthetic provider
 participant R as Reconciliation
 C->>W: Withdrawal request
 W->>W: Reserve funds and persist operation
 W-->>C: Pending reference
 F->>P: Submit original operation
 alt Definitive success
 P-->>F: Confirmed
 F->>W: Consume hold and post journal
 else Definitive failure
 P-->>F: Rejected
 F->>W: Release hold
 else Unknown outcome
 F->>R: Schedule status check
 R->>P: Query original reference
 R->>W: Apply only definitive outcome
 end
```

## State transitions

| Object | Transition | Financial effect |
|---|---|---|
| Hold | ACTIVE → CAPTURED | Consume reservation and post journal |
| Hold | ACTIVE → RELEASED/EXPIRED | Release only |
| Top-up | PENDING → CONFIRMED | Credit once |
| Withdrawal | PENDING → CONFIRMED | Consume hold and debit once |
| Withdrawal | PENDING → FAILED | Release only |
| Withdrawal | PENDING → UNKNOWN | Keep reservation |

Unknown can transition to confirmed or failed only on authoritative evidence. Terminal states cannot regress. External withdrawal holds do not expire automatically while the outcome is unknown.
