# CS-030 — Data Flow

## 1. Durable submission
```mermaid
sequenceDiagram
 participant A as Tenant application
 participant G as Gateway API
 participant C as Consent registry
 participant D as Message store and outbox
 A->>G: POST /messages + idempotency key
 G->>C: Validate eligibility
 G->>D: Atomic message and outbox commit
 D-->>G: Durable commit
 G-->>A: 202 + message ID
```

## 2. Asynchronous dispatch
```mermaid
sequenceDiagram
 participant O as Outbox relay
 participant Q as Durable queue
 participant W as Worker
 participant C as Consent and quota service
 participant P as Provider adapter
 participant S as Status store
 O->>Q: Publish job
 Q->>W: Lease job
 W->>C: Recheck consent, expiry and quota
 alt Eligible
 W->>P: Submit authorized SMS
 P-->>W: Accepted + provider ID
 W->>S: Persist provider acceptance
 else Ineligible
 W->>S: Suppressed or expired
 end
 W->>Q: Acknowledge after persistence
```

## 3. Delivery receipts
```mermaid
sequenceDiagram
 participant P as Provider
 participant R as Receipt processor
 participant S as Status store
 participant A as Tenant application
 P->>R: Authenticated status callback
 R->>S: Deduplicate and reconcile segment state
 R-->>P: Acknowledge
 A->>S: Authorized status query via API
 S-->>A: Accepted / delivered / failed / unknown
```

## 4. Opt-out
```mermaid
sequenceDiagram
 participant U as Recipient
 participant P as Provider
 participant I as Inbound processor
 participant C as Consent registry
 participant W as Worker
 U->>P: Opt-out request
 P->>I: Authenticated inbound event
 I->>C: Persist revocation
 W->>C: Check before dispatch
 C-->>W: Denied
```

## Edge cases
- Same idempotency key and payload returns existing ID; different payload returns conflict.
- Definite transient rejection schedules bounded retry; ambiguous submission stays unknown until reconciliation.
- Receipt arriving before provider-ID mapping is buffered and reconciled later.
- Duplicate callbacks do not increment delivery counters; late events cannot regress terminal states without explicit reconciliation.
- Multipart messages can be partially delivered; aggregate status must reflect segment outcomes.
- Expired or revoked pending work is suppressed; submitted messages cannot be recalled.
