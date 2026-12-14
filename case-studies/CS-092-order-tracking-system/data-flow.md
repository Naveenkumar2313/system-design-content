# CS-092 — Order Tracking System Data Flows

## Shipment registration and event ingest

```mermaid
sequenceDiagram
    participant OMS as Order/OMS
    participant T as Tracking
    participant C as Carrier Adapter
    participant R as Raw Event
    participant N as Timeline/ETA
    OMS->>T: Shipment/carrier/tracking
    T->>C: Register webhook/poll
    C->>R: Provider event/payload
    R->>N: Normalize/dedup/sequence
    N-->>T: Milestone/ETA update
```

## Timeline and notification

```mermaid
flowchart TD
    A[Raw carrier events] --> B[Provider normalize]
    B --> C[Effective timestamp/sequence]
    C --> D[Canonical timeline]
    D --> E[ETA update]
    E --> F{Meaningful transition}
    F -->|Yes| G[Notification dedup]
    F -->|No| H[No notification]
    D --> I[Customer/seller/support]
```

## Reconciliation

```mermaid
flowchart TD
    A[Heartbeat/stale shipment] --> B[Carrier poll/snapshot]
    B --> C[Compare provider/timeline]
    C --> D{Missing/late/duplicate}
    D -->|Missing| E[Re-fetch/event replay]
    D -->|Late| F[Effective sequence/correction]
    D -->|Duplicate| G[Dedup no-op]
    D -->|None| H[Close reconcile]
```
