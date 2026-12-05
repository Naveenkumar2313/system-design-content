# CS-034 — Group Chat Data Flows

## Send and receive

```mermaid
sequenceDiagram
    participant C as Sender
    participant G as Gateway
    participant M as Message Service
    participant D as Message DB / Outbox
    participant Q as Queue
    participant F as Fan-out
    participant R as Recipient Devices
    C->>G: Message ID + content
    G->>M: Authenticate + validate membership
    M->>D: Allocate sequence + persist + outbox
    D-->>M: Accepted
    M->>Q: Publish group event
    Q-->>F: Consume event
    F->>R: Online push or durable sync task
    R-->>G: Accepted/delivered/read ack
    G-->>C: Server/recipient status
```

## Fan-out on write

```mermaid
flowchart TD
    A[Persist group message] --> B[Load membership snapshot]
    B --> C[Create recipient-device tasks]
    C --> D[Online gateway push]
    C --> E[Offline pending/sync state]
    D --> F[Device ack]
    E --> G[Cursor sync on reconnect]
```

## Fan-out on read

```mermaid
flowchart TD
    A[Persist one group message] --> B[Recipient opens group]
    B --> C[Send cursor/last sequence]
    C --> D[History service reads missing messages]
    D --> E[Return ordered page]
    E --> F[Recipient updates cursor]
```

## Offline synchronization

```mermaid
sequenceDiagram
    participant C as Client
    participant H as History/Sync Service
    participant DB as Message DB
    C->>H: Group ID + last synchronized sequence
    H->>DB: Query sequences greater than cursor
    DB-->>H: Ordered message page
    H-->>C: Messages + next cursor
    C->>C: Deduplicate and apply
    C->>H: Update last-read/cursor
```
