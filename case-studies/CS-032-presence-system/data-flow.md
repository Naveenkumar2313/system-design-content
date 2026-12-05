# CS-032 — Presence System Data Flows

## Presence connect and heartbeat

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Connection Gateway
    participant S as Session Manager
    participant P as Presence Service
    participant R as Redis
    participant F as Fan-out
    C->>G: Authenticate + WebSocket connect
    G->>S: Register session/device/epoch
    S->>R: Set session lease with TTL
    S->>P: Recompute account state
    P->>R: Read/write account state
    P->>F: Emit online transition
    loop Every 30 seconds
        C->>G: Heartbeat
        G->>R: Refresh session lease
    end
```

## Multi-device disconnect

```mermaid
flowchart TD
    A[Session disconnect or lease expires] --> B[Remove session key]
    B --> C{Other active session?}
    C -- Yes --> D[Keep account online or idle]
    C -- No --> E[Set offline + last-seen]
    D --> F[No aggregate transition]
    E --> G[Emit privacy-filtered update]
```

## Subscription fan-out

```mermaid
sequenceDiagram
    participant P as Presence Service
    participant B as Broker
    participant U as Subscription Manager
    participant F as Fan-out
    participant V as Viewer
    P->>B: Versioned presence transition
    B->>U: Resolve authorized subscribers
    U->>U: Apply privacy/last-seen policy
    U-->>F: Viewer-specific delivery set
    F-->>V: Coalesced state update
```

## Gateway failure and reconciliation

```mermaid
flowchart TD
    A[Gateway stops heartbeats] --> B[Session lease remains until TTL]
    B --> C[Expiry worker removes session]
    C --> D{Old epoch event arrives?}
    D -- Yes --> E[Drop stale event]
    D -- No --> F[Recompute account state]
    F --> G{Other device active?}
    G -- Yes --> H[Remain online]
    G -- No --> I[Publish offline + last-seen]
```
