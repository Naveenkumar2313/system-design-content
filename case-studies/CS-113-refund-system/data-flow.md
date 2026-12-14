# CS-113 — Data flow

All operations are synthetic. The payment authority owns capacity; the ledger owns journals.

```mermaid
sequenceDiagram
 participant M as Merchant
 participant A as Refund authority
 participant D as Payment DB
 participant W as Worker
 participant P as Simulated partner
 M->>A: Request with stable key
 A->>D: Atomic reservation + refund + outbox
 D-->>A: Commit
 A-->>M: 202 + refund ID
 D-->>W: Outbox via relay and broker
 W->>P: Stable operation ID
 P-->>W: Confirmed or uncertain outcome
 W->>A: Evidence
 A->>D: Guarded transition + ledger outbox on success
```

```mermaid
sequenceDiagram
 participant R as Reconciliation
 participant P as Simulated partner
 participant A as Refund authority
 participant L as Ledger
 R->>P: Obtain independent evidence
 R->>A: Matched outcome or exception
 alt Confirmed success
 A->>A: Convert reserved to refunded atomically
 A->>L: Durable stable ledger event via outbox
 L-->>A: Posting receipt
 else Definitive non-execution
 A->>A: Release reservation atomically
 else Uncertain
 A->>A: Retain reservation and review
 end
```

Example: captured 10000; reserve 3000 then 5000; available 2000. Success of first leaves reserved 5000 and refunded 3000. Unknown second leaves counters unchanged. Definitive failure releases 5000. Ledger posting and customer credit observation are separate from refund success. Duplicate evidence cannot repeat a terminal transition.
