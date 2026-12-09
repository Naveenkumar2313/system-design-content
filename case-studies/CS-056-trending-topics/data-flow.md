# CS-056 — Trending Topics Data Flows

## Event ingestion and extraction

```mermaid
sequenceDiagram
    participant C as Content Source
    participant I as Ingestion
    participant B as Broker
    participant E as Extraction
    participant N as Normalize
    participant S as Spam/Moderation
    participant P as Stream Processor
    C->>I: Post/search/share event
    I->>I: Validate event ID/time/source
    I->>B: Publish raw event
    B-->>E: Topic candidate event
    E->>N: Hashtags/entities/keywords
    N->>S: Canonical topic + language/category
    S-->>P: Trusted topic event
```

## Window scoring and ranking

```mermaid
flowchart TD
    A[Trusted topic event] --> B[Event-time key: topic/dimension/window]
    B --> C[Update sliding/tumbling window]
    C --> D[Compute current and baseline volume]
    D --> E[Compute popularity/velocity/acceleration]
    E --> F[Apply spam/trust/moderation]
    F --> G[Rank dimension Top-K]
    G --> H[Redis cache]
    H --> I[Trend query API]
```

## Replay and recovery

```mermaid
sequenceDiagram
    participant B as Broker
    participant P as Stream Processor
    participant C as Checkpoint
    participant R as Redis
    participant H as Historical Store
    B->>P: Reprocess from event offset
    P->>C: Restore window/checkpoint
    P->>P: Recompute canonical windows
    P->>R: Replace current Top-K
    P->>H: Commit snapshot
```
