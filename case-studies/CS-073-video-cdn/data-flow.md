# CS-073 — Video CDN Data Flows

## VOD delivery

```mermaid
sequenceDiagram
    participant V as Viewer
    participant R as DNS/Edge Router
    participant E as Edge Cache
    participant S as Origin Shield
    participant O as VOD Origin
    V->>R: Resolve manifest/edge
    R-->>V: Healthy PoP
    V->>E: Manifest/segment/range
    alt Edge hit
        E-->>V: Cached object
    else Edge miss
        E->>S: Fetch object
        S->>O: Coalesced origin request
        O-->>S: Immutable object
        S-->>E: Object
        E-->>V: Object
    end
```

## Live delivery

```mermaid
flowchart TD
    A[Live origin] --> B[Rolling manifest]
    A --> C[Live segment]
    B --> D[Short-TTL edge cache]
    C --> D
    D --> E[Viewer manifest/segment]
    E --> F[ABR/player]
    F --> G[Health/QoE telemetry]
    G --> H[Route/edge control]
```

## Purge and failover

```mermaid
sequenceDiagram
    participant P as Publisher
    participant C as CDN Control
    participant E as Edge Sites
    participant S as Origin Shield
    P->>C: Purge/takedown/policy
    C->>E: Scoped purge fan-out
    E-->>C: Propagation state
    C->>S: Failover origin update
    S-->>C: Health/route state
```
