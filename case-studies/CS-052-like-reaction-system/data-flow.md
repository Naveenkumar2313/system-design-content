# CS-052 — Like/Reaction System Data Flows

## Add/change/remove reaction

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Reaction API
    participant R as Reaction DB
    participant O as Outbox
    participant G as Aggregator
    participant RT as Realtime
    C->>A: Idempotent add/change/remove
    A->>R: Compare active reaction + authorize
    alt State unchanged
        R-->>A: Existing state
        A-->>C: Existing state/no event
    else State changed
        R->>O: Update state + insert event transaction
        R-->>A: New state
        O-->>G: Reaction state-change event
        G-->>RT: Counter delta/by-type update
        RT-->>C: Realtime count update
    end
```

## Sharded counter

```mermaid
flowchart TD
    A[Old/new reaction event] --> B{Old reaction?}
    B -- Yes --> C[Decrement old type shard]
    B -- No --> D[No decrement]
    C --> E[Increment new type shard if present]
    D --> E
    E --> F[Read all shards]
    F --> G[Sum total/by type]
    G --> H[Cache aggregate]
```

## Retry and reconciliation

```mermaid
flowchart TD
    A[Client retry with idempotency key] --> B[Lookup original mutation]
    B --> C{Completed?}
    C -- Yes --> D[Return stored state/no event]
    C -- No --> E[Retry transaction]
    E --> F[Compare state row]
    F --> G[Publish at most one outbox event]
    H[Reconciler] --> I[Sum authoritative active state]
    I --> J[Compare/correct counter shards/cache]
```
