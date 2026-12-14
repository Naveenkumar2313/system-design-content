# CS-112 — Data Flow

## Acceptance and freeze

```mermaid
sequenceDiagram
 participant S as Synthetic source
 participant A as API
 participant D as Authority database
 participant C as Cycle scheduler
 S->>A: Obligation with stable source ID
 A->>D: Validate and atomically insert obligation + outbox
 D-->>A: Durable acceptance sequence
 A-->>S: Accepted or original record
 C->>D: Freeze committed watermark and membership
 D-->>C: Immutable manifest and version
```

## Net settlement

```mermaid
sequenceDiagram
 participant N as Netting worker
 participant D as Authority database
 participant P as Settlement authority
 participant R as Reporting worker
 N->>D: Stage immutable positions and digest
 P->>D: Verify manifest and vector
 P->>D: Begin, lock batch and balances, check version
 alt Insufficient liquidity
 D-->>P: No financial mutation; waiting state
 else Funded
 P->>D: Journal + balances + final batch + outbox
 D-->>P: Durable commit
 P-->>R: Outbox event via broker
 end
```

Gross mode uses the same sequence with a single member. Final status is derived from the batch, not the reporting projection. A lost response is resolved by querying the stable batch ID; never create a second journal. The outbox is relayed asynchronously, not a direct synchronous call. Corrections require new linked evidence. All data is synthetic.
