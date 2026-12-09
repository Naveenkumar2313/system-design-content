# CS-053 — Comment System Data Flows

## Comment creation

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Gateway
    participant M as Comment Service
    participant DB as Comment DB
    participant O as Outbox
    participant B as Broker
    participant RT as Realtime
    C->>A: Comment + parent + idempotency key
    A->>M: Authenticated request
    M->>M: Validate/Spam/Moderation
    M->>DB: Insert comment + outbox
    DB-->>M: Commit
    M-->>C: Visible/pending/rejected
    O-->>B: Comment event
    B-->>RT: Broadcast visible comment
```

## Reply thread

```mermaid
flowchart TD
    A[Create reply] --> B[Validate parent belongs to target]
    B --> C[Assign root and depth]
    C --> D{Depth limit reached?}
    D -- Yes --> E[Flatten UI or reject deeper nesting]
    D -- No --> F[Store parent-child reply]
    F --> G[Update root/reply counts]
    G --> H[Notify parent/mentions]
```

## Retrieval and pagination

```mermaid
flowchart TD
    A[Comment page request] --> B[Sort + content ID]
    B --> C[Read cache/page model]
    C --> D{Cache hit?}
    D -- Yes --> E[Return bounded page]
    D -- No --> F[Query DB cursor]
    F --> G[Filter status/authorization]
    G --> H[Update cache and return cursor]
```
