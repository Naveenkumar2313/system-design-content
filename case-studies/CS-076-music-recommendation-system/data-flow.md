# CS-076 — Music Recommendation System Data Flows

## Next-track recommendation

```mermaid
sequenceDiagram
    participant L as Listener
    participant API as Recommendation API
    participant P as Profile/Rights
    participant C as Candidate Sources
    participant F as Feature Store
    participant R as Sequence Ranker
    L->>API: Session/queue/context
    API->>P: Profile/region/plan/rights
    API->>C: Collaborative/audio/playlist/fresh
    C-->>API: Merged candidates
    API->>F: Listener/track/artist/session
    F-->>R: Enriched sequence
    R-->>L: Next track/queue
```

## Listening feedback

```mermaid
flowchart TD
    A[Play/skip/replay/save/complete] --> B[Listening event pipeline]
    B --> C[Nearline session store]
    B --> D[Batch training data]
    C --> E[Next-track ranker]
    D --> F[Collaborative/audio model]
    F --> G[Embedding/ranker registry]
    G --> E
```

## Playlist generation

```mermaid
flowchart TD
    A[Seed/mood/activity] --> B[Candidate pool]
    B --> C[Rights/content/audio filter]
    C --> D[Sequence ranker]
    D --> E[Artist/track/genre caps]
    E --> F[Ordered playlist]
    F --> G[Listener feedback]
    G --> C
```
