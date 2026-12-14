# CS-104 — Data Flow

All interfaces are fictional and use synthetic data. See research sections 07–09 for state ownership.

## Successful transfer
```mermaid
sequenceDiagram
 participant A as Payment app
 participant D as Alias directory
 participant S as Switch coordinator
 participant T as Transaction DB
 participant P as Payer bank
 participant B as Beneficiary bank
 A->>D: Resolve synthetic VPA
 D-->>A: Recipient reference and version
 A->>S: Authorized transfer and idempotency key
 S->>T: Persist DEBIT_PENDING and operation
 S->>P: Debit with stable operation ID
 P-->>S: Confirmed debit
 S->>T: Persist debit confirmation and credit intent
 S->>B: Credit with stable operation ID
 B-->>S: Confirmed credit
 S->>T: Commit SUCCEEDED and outbox
 S-->>A: Success or status reference
```

## Unknown credit outcome
```mermaid
sequenceDiagram
 participant S as Coordinator
 participant B as Beneficiary bank
 participant T as Transaction DB
 S->>B: Credit operation C1
 Note over S,B: Response lost
 S->>T: Retain CREDIT_PENDING
 S->>B: Query C1
 alt Confirmed credit
 B-->>S: Committed
 S->>T: SUCCEEDED and outbox
 else Definitive non-credit with no future commit
 B-->>S: Rejected permanently
 S->>T: REVERSAL_PENDING and reversal intent
 else Still unknown
 S->>T: Keep pending and record exception
 end
```

## Reversal and notification
```mermaid
sequenceDiagram
 participant S as Coordinator
 participant P as Payer bank
 participant T as Transaction DB
 participant Q as Broker
 participant N as Notification worker
 S->>P: Reverse confirmed debit with stable ID
 P-->>S: Confirmed reversal
 S->>T: REVERSED and outbox atomically
 T->>Q: Outbox relay publishes event
 Q->>N: Versioned event
 N->>N: Deduplicate delivery
```

Reconciliation independently compares bank reports against operation records. Unknown is not failure. A notification never determines financial truth. Settlement is outside the customer posting sequence and clears interbank obligations separately.
