# CS-033 — Online/Offline Status Data Flows

## Connect and heartbeat

```mermaid
sequenceDiagram
    participant C as Client
    participant G as WebSocket Gateway
    participant S as Status Service
    participant R as Redis
    participant B as Broker
    C->>G: Authenticate + connect
    G->>R: Register session/epoch + TTL
    G->>S: Recompute account state
    S-->>B: Online transition
    loop Heartbeat
        C->>G: Heartbeat
        G->>R: Refresh session TTL
    end
```

## Graceful versus unexpected disconnect

```mermaid
flowchart TD
    A[Disconnect signal or lease expiry] --> B[Remove session/epoch]
    B --> C{Other active session?}
    C -- Yes --> D[Keep account online]
    C -- No --> E[Set offline + last-seen]
    D --> F[No aggregate transition]
    E --> G[Publish privacy-filtered offline]
```

## Status fan-out

```mermaid
sequenceDiagram
    participant S as Status Service
    participant B as Broker
    participant P as Privacy Service
    participant F as Fan-out
    participant V as Viewer
    S->>B: Versioned status transition
    B->>P: Resolve authorized subscribers
    P->>P: Apply visibility/last-seen
    P-->>F: Viewer-specific delivery set
    F-->>V: Status update
```
