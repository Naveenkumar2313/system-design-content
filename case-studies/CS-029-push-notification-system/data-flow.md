# CS-029 — Data Flow

## 1. Device registration
```mermaid
sequenceDiagram
 participant D as Device
 participant P as Push provider
 participant A as Registry API
 participant R as Token registry
 D->>P: Obtain endpoint token
 P-->>D: Token
 D->>A: Authenticated registration and consent
 A->>R: Upsert endpoint and token version
 R-->>A: Commit
 A-->>D: Registered
```

## 2. Submission and fan-out
```mermaid
sequenceDiagram
 participant C as App backend
 participant A as Notification API
 participant S as Job store and outbox
 participant F as Scheduler and fan-out
 participant R as Registry
 participant Q as Durable queue
 C->>A: POST notification + idempotency key
 A->>S: Commit request and outbox atomically
 S-->>A: Durable commit
 A-->>C: 202 + request ID
 S->>F: Dispatch due request
 F->>R: Page eligible endpoints
 F->>S: Upsert unique device jobs and outbox
 S->>Q: Publish job IDs
```

## 3. Delivery and retry
```mermaid
sequenceDiagram
 participant Q as Queue
 participant W as Worker
 participant R as Registry and preferences
 participant P as Provider
 participant S as Status store
 participant D as Device
 Q->>W: Lease job
 W->>R: Check consent and token version
 W->>W: Check expiry and quota
 W->>P: Send notification
 alt Accepted
 P-->>W: Provider accepted
 W->>S: Persist acceptance
 P-->>D: Best-effort delivery
 opt Client receipt supported
 D->>S: Authenticated receipt API
 end
 else Temporary failure
 P-->>W: Retryable error
 W->>S: Persist delayed retry and next attempt
 else Invalid token
 P-->>W: Permanent token error
 W->>R: Invalidate matching version only
 W->>S: Persist terminal failure
 end
 W->>Q: Ack after durable state update
```

## 4. Edge cases
| Case | Expected behavior |
|---|---|
| Duplicate submission | Return original request ID; reject conflicting payload under same key |
| Offline device | Provider may retain until expiry; no receipt guarantee |
| Cancellation | Stop unattempted jobs; in-flight pushes may still arrive |
| Quiet hours | Defer until allowed time if TTL permits |
| Ambiguous timeout | Retry with bounded policy; possible duplicate display |
| Region failover | Fence prior owner, replay durable jobs and deduplicate locally |

State transitions: scheduled → queued → attempting → provider accepted / retry waiting / failed / expired / cancelled. Optional receipt is a separate event. Expiry is checked before every attempt. Queue acknowledgment follows durable state persistence.
