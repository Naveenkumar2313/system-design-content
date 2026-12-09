# CS-011 — Static Website Hosting Data Flows

## Git deployment

```mermaid
sequenceDiagram
    participant G as Git Provider
    participant I as Git Integration
    participant O as Orchestrator
    participant Q as Build Queue
    participant W as Build Worker
    participant A as Artifact Store
    participant P as Publish Service
    G->>I: Verified commit webhook
    I->>O: Create deployment
    O->>Q: Queue isolated build
    Q-->>W: Source/job configuration
    W->>W: Checkout/build/validate
    W->>A: Upload files + manifest
    W-->>O: Build result/checksum
    O->>P: Publish preview or production
    P-->>O: Atomic route update
```

## Static visitor request

```mermaid
sequenceDiagram
    participant V as Visitor
    participant D as DNS
    participant E as CDN Edge
    participant R as Route Service
    participant O as Artifact Origin
    V->>D: Resolve hostname
    D-->>V: CDN edge
    V->>E: HTTPS GET /asset
    E->>R: Resolve deployment route
    R-->>E: Deployment ID/rules
    alt Cache hit
        E-->>V: Immutable cached asset
    else Cache miss
        E->>O: Fetch deployment object
        O-->>E: Object
        E-->>V: Cache + response
    end
```

## Rollback

```mermaid
flowchart TD
    A[Choose prior deployment] --> B[Verify project/tenant/auth]
    B --> C[Verify deployment manifest exists]
    C --> D[Atomically change route pointer]
    D --> E[CDN receives route update]
    E --> F[Production serves prior immutable deployment]
```
