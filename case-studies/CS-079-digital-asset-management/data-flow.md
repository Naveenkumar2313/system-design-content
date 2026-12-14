# CS-079 — Digital Asset Management Data Flows

## Upload and ingest

```mermaid
sequenceDiagram
    participant U as User
    participant API as Upload API
    participant O as Tenant Object Storage
    participant I as Ingest Workers
    participant S as Metadata/Search
    U->>API: Create tenant asset upload
    API->>O: Signed multipart session
    U->>O: Upload chunks
    U->>API: Complete/checksum
    API->>I: Source-uploaded event
    I->>O: Preview/derivative artifacts
    I->>S: Metadata/index/provenance
```

## Version approval and share

```mermaid
flowchart TD
    A[New source version] --> B[Ingest/scan/metadata]
    B --> C[Review workflow]
    C --> D{Approved}
    D -->|Yes| E[Update current-version pointer]
    D -->|No| F[Keep/reject/draft version]
    E --> G[Authorized search/share]
    G --> H[Signed derivative/CDN]
    H --> I[Audit/provenance]
```

## Lifecycle and purge

```mermaid
flowchart TD
    A[Delete request] --> B[Soft delete/tombstone]
    B --> C{Legal hold}
    C -->|Yes| D[Block purge retain]
    C -->|No| E[Retention/archive]
    E --> F[Remove search/derivative]
    F --> G[Purge source/object]
    G --> H[Audit completion]
```
