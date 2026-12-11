# CS-070 — Video Upload Platform Data Flows

## Resumable upload

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant U as Upload Control
    participant S as Object Storage
    participant P as Processing
    C->>G: Create upload/session
    G->>U: Authenticate/quota/metadata
    U->>S: Create multipart object
    U-->>C: Signed parts/session
    C->>S: Upload chunks
    C->>U: Resume/part status
    C->>U: Complete multipart
    U->>S: Verify size/checksum
    U->>P: Source-uploaded event
```

## Processing DAG

```mermaid
flowchart TD
    A[Source uploaded] --> B[Validation/checksum/malware]
    B --> C[Dedup/fingerprint]
    C --> D[Transcode/variant DAG]
    C --> E[Moderation/rights]
    D --> F[Thumbnail/caption/package]
    E --> G[Policy state]
    F --> H[Job ledger checkpoints]
    G --> H
    H --> I[All stages approved]
    I --> J[Catalog publish/outbox]
    J --> K[CDN priming/downstream]
```

## Failure replay

```mermaid
flowchart TD
    A[Worker failure/lease timeout] --> B[Retry stage]
    B --> C{Recovered}
    C -->|Yes| D[Checkpoint and continue]
    C -->|No| E[Bounded attempt limit]
    E --> F[DLQ/review]
    F --> G[Fix operator input/worker]
    G --> H[Replay from checkpoint]
    H --> D
```
