# CS-080 — Image Processing Pipeline Data Flows

## Upload and ingest

```mermaid
sequenceDiagram
    participant C as Client
    participant U as Upload Control
    participant S as Object Storage
    participant I as Ingest Worker
    participant J as Preset/Job Queue
    C->>U: Create upload session
    U->>S: Signed source object
    C->>S: Upload source
    S->>I: Source-uploaded event
    I->>I: Validate/sandbox/metadata
    I->>J: Preset derivative jobs
```

## Transform and delivery

```mermaid
flowchart TD
    A[Transform request] --> B[Signature/preset/policy]
    B --> C[CDN cache]
    C -->|Hit| D[Deliver derivative]
    C -->|Miss| E[Origin shield]
    E --> F[Request coalesce]
    F --> G[Transform worker]
    G --> H[Source fetch]
    H --> I[Resize/crop/format/quality]
    I --> J[Checksum/store/cache]
    J --> D
```

## Failure and replay

```mermaid
flowchart TD
    A[Worker failure/lease timeout] --> B[Retry same source/preset]
    B --> C{Succeeded}
    C -->|Yes| D[Publish derivative]
    C -->|No| E[Attempt limit]
    E --> F[DLQ/quarantine]
    F --> G[Operator replay]
    G --> D
```
