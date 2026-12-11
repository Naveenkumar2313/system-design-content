# CS-071 — Video Transcoding Pipeline Data Flows

## Job and DAG

```mermaid
sequenceDiagram
    participant API as Media Job API
    participant O as Orchestrator
    participant P as Probe
    participant Q as Job Queue
    participant W as Worker
    participant L as Job Ledger
    API->>O: Source/config/priority
    O->>P: Probe master
    P-->>O: Duration/codec/tracks
    O->>L: Create DAG/checkpoints
    O->>Q: Partition stages
    Q->>W: Lease stage
    W->>L: Artifact/checkpoint
```

## Encoding and packaging

```mermaid
flowchart TD
    A[Source master] --> B[Probe/analyze]
    B --> C[Split planning]
    C --> D[Video encode branches]
    C --> E[Audio branches]
    C --> F[Thumbnail/caption branches]
    D --> G[Segment/merge]
    E --> G
    F --> H[QC and manifest]
    G --> H
    H --> I{QC passed}
    I -->|Yes| J[Catalog/CDN publish]
    I -->|No| K[Hold/DLQ/review]
```

## Retry/replay

```mermaid
flowchart TD
    A[Stage failure/lease timeout] --> B[Retry with checkpoint]
    B --> C{Succeeded}
    C -->|Yes| D[Continue DAG]
    C -->|No| E[Attempt limit]
    E --> F[DLQ]
    F --> G[Operator replay]
    G --> H[Required downstream stages]
    H --> D
```
