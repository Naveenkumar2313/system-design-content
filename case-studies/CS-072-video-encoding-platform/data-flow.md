# CS-072 — Video Encoding Platform Data Flows

## Encoding request

```mermaid
sequenceDiagram
    participant A as Encoding API
    participant P as Probe/Policy
    participant S as Scheduler
    participant W as Encode Worker
    participant Q as Quality Gate
    participant M as Artifact Manifest
    A->>P: Source/profile/priority
    P->>P: Probe metadata/color/scene/audio
    P->>S: Expanded encoding ladder/tasks
    S->>W: Chunk/profile task
    W->>Q: Encoded artifact/report
    Q-->>M: Pass and publish manifest
```

## Parallel encode and merge

```mermaid
flowchart TD
    A[Source master] --> B[Probe/policy]
    B --> C[Chunk planner]
    C --> D[Profile 1 chunks]
    C --> E[Profile 2 chunks]
    C --> F[Profile N chunks]
    D --> G[Encode workers]
    E --> G
    F --> G
    G --> H[Checkpoint/artifact/report]
    H --> I[Merge/continuity]
    I --> J[Quality gate]
    J --> K[Immutable manifest]
```

## Retry and cache

```mermaid
flowchart TD
    A[Task request] --> B[Source/profile/library cache key]
    B --> C{Artifact cache hit}
    C -->|Yes| D[Reuse validated artifact]
    C -->|No| E[Encode task]
    E --> F{Worker success}
    F -->|Yes| G[Quality gate/cache]
    F -->|No| H[Retry/checkpoint]
    H --> I{GPU fallback/CPU]
    I --> J[Encode task]
```
