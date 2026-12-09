# CS-054 — Follow/Followers Data Flows

## Public follow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant R as Relationship Service
    participant DB as Edge DB
    participant N as Notification
    C->>A: POST follow target
    A->>R: Auth + block/privacy check
    R->>DB: Insert unique active edge + outbox
    DB-->>R: ACTIVE
    R-->>C: Following state/count
    DB-->>N: Follow event
    N-->>Target: Follow notification
```

## Private follow request

```mermaid
sequenceDiagram
    participant A as Requester
    participant API as API
    participant R as Request Service
    participant DB as Follow Request DB
    participant T as Target
    A->>API: Request follow
    API->>R: Check privacy/blocks/duplicate
    R->>DB: Create PENDING request
    R-->>A: REQUESTED
    R-->>T: Follow-request notification
    alt Accept
        T->>R: Accept request
        R->>DB: CAS PENDING to ACCEPTED + active edge
    else Reject
        T->>R: Reject request
        R->>DB: CAS PENDING to REJECTED
    end
```

## Block relationship

```mermaid
flowchart TD
    A[Create block] --> B[Transaction/cas policy]
    B --> C[Remove inbound/outbound active edges]
    C --> D[Cancel pending requests]
    D --> E[Invalidate status/list/cache]
    E --> F[Deny future follow/request]
    F --> G{Unblock?}
    G -- Yes --> H[Allow future actions but do not restore old edges]
```
