# CS-115 — Data flow

All flows use synthetic data. Authority writes are tenant-scoped; asynchronous delivery is at least once.

## 1. Contract and usage
```mermaid
sequenceDiagram
 participant C as Client
 participant A as Contract authority
 participant M as Metering
 participant D as Durable store
 C->>A: Create or change contract with version and key
 A->>D: Commit effective segment and outbox
 A-->>C: Contract identity and version
 C->>M: Usage event with source identity
 M->>D: Insert unique event and payload hash
 M-->>C: Durable acknowledgement
 M->>D: Deduplicated aggregate and watermark
```
A conflicting payload for an existing event identity is quarantined. Event time selects the half-open period; ingestion time determines lateness.

## 2. Invoice finalization
```mermaid
sequenceDiagram
 participant S as Scheduler
 participant R as Rating
 participant M as Metering
 participant I as Invoice authority
 participant D as Authority DB
 S->>R: Claim unique cycle
 R->>M: Request sealed snapshot
 M-->>R: Snapshot identity and quantities
 R->>R: Apply price versions, proration, discount, tax quote
 R->>I: Draft and input versions
 I->>D: Lock cycle, validate versions
 alt Valid and not finalized
 D->>D: Commit invoice, lines, cycle and outbox
 else Existing invoice or stale draft
 D-->>I: Existing identity or recompute
 end
```
Missing evidence blocks finalization. Late events after sealing require an adjustment if the invoice is finalized. Finalized lines never change.

## 3. Collection and reconciliation
```mermaid
sequenceDiagram
 participant B as Broker
 participant W as Collection worker
 participant P as Simulated processor
 participant I as Invoice authority
 participant L as Ledger
 B->>W: Invoice finalized event
 W->>I: Persist intent and stable attempt
 W->>P: Synthetic collection with stable identity
 alt Confirmed success
 P-->>W: Confirmed transaction identity
 W->>I: Apply unique allocation and outbox
 I->>L: Replayable accounting event
 else Unknown outcome
 W->>I: Mark UNKNOWN
 W->>P: Query same identity
 else Definitive failure
 W->>I: Record failure and evaluate dunning
 end
```
No new attempt while the previous outcome is unknown. Reconciliation compares independent processor evidence, invoice allocations and ledger events. Cancellation blocks new unauthorized attempts, not already dispatched requests.

## 4. State and invariants

Subscription: ACTIVE, PAUSED, CANCELLED (effective time recorded). Cycle: OPEN, ELIGIBLE, FINALIZED or BLOCKED. Invoice: DRAFT, FINALIZED; collection status is separate (UNPAID, PARTIAL, PAID). Attempt: CREATED, DISPATCHED, UNKNOWN, SUCCEEDED, FAILED. A definitive failure may permit a new attempt; success cannot be overwritten by a late failure event. Unique regular invoice per cycle, immutable finalized lines, unique economic allocation, no mixed currency, and no stale-epoch authority mutation.
