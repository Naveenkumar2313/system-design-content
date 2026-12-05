# CS-022 — Data Flow Specification

## Flow 1: Send message
```mermaid
sequenceDiagram
 participant C as Client
 participant G as Gateway
 participant M as Message Service
 participant D as Message Store
 C->>G: Send(client_message_id, conversation_id, body)
 G->>M: Authenticated request
 M->>M: Validate membership
 M->>D: Atomic dedup, sequence, message and outbox commit
 D-->>M: Committed message ID and sequence
 M-->>G: Ack
 G-->>C: Sent
```
## Flow 2: Delivery and offline sync
```mermaid
sequenceDiagram
 participant D as Outbox Relay
 participant Q as Broker
 participant W as Delivery Worker
 participant P as Connection Directory
 participant G as Gateway
 participant C as Recipient
 participant S as Sync API
 D->>Q: Publish committed event
 Q->>W: Deliver event
 W->>P: Locate online devices
 alt Online
 W->>G: Push update
 G-->>C: Message sequence
 else Offline
 W->>W: Optional notification; history remains durable
 end
 C->>S: Fetch after last applied sequence
 S-->>C: Authorized ordered history
```
## Flow 3: Media
```mermaid
flowchart LR
 C[Client] --> M[Media API]
 M --> O[Object Storage]
 C -->|Authorized upload| O
 M -->|Validated object ID| C
 C -->|Send media reference| S[Message Service]
 R[Recipient] -->|Authorized download| M
 M -->|Scoped URL| R
 R --> CDN[CDN]
 CDN --> O
```
## Error and edge-case paths
- Unauthorized conversation: reject without exposing history.
- Duplicate send: return original committed ID and sequence.
- Store unavailable: retryable error, no success acknowledgement.
- Broker unavailable: retain durable outbox.
- Out-of-order delivery: buffer or fetch missing sequences.
- Large channels: notify or pull history rather than mandatory per-subscriber push.
- Deleted message: synchronize tombstone/version subject to retention policy.
