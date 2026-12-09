# CS-058 — Social Notification Data Flows

## Event to notification

```mermaid
sequenceDiagram
    participant I as Interaction Service
    participant O as Outbox
    participant B as Broker
    participant N as Notification Processor
    participant P as Preference/Privacy
    participant S as Notification Store
    participant D as Delivery
    I->>O: Interaction state + notification event
    O-->>B: Publish event
    B-->>N: Consume event
    N->>P: Resolve recipient/preferences
    P-->>N: Allowed channels
    N->>S: Create/update aggregated notification
    S-->>D: Schedule channel jobs
```

## Channel delivery

```mermaid
flowchart TD
    A[Delivery job] --> B[Dedup delivery ID]
    B --> C{Channel}
    C -- In-app --> D[Store/WebSocket/SSE]
    C -- Push --> E[Push provider]
    C -- Email --> F[Email provider]
    C -- SMS --> G[SMS provider]
    D --> H[Update status]
    E --> H
    F --> H
    G --> H
    H --> I{Permanent failure?}
    I -- Yes --> J[DLQ/revoke token]
    I -- No --> K[Retry with jitter]
```
