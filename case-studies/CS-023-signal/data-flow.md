# CS-023 — Data Flow Specification

## Flow 1: Create encrypted message

```mermaid
sequenceDiagram
 participant C as Sender device
 participant G as Gateway
 participant K as Public prekey service
 participant D as Inbox database
 C->>G: Request recipient device bundles
 G->>K: Fetch public bundles
 K-->>G: Bundles (atomic one-time prekey consumption)
 G-->>C: Public bundles and roster version
 C->>C: Encrypt locally per destination device
 C->>G: Submit ciphertext and idempotency IDs
 G->>D: Commit inbox and outbox atomically
 D-->>G: Durable commit
 G-->>C: Accepted
```

## Flow 2: Deliver message

```mermaid
sequenceDiagram
 participant D as Inbox and outbox
 participant Q as Broker
 participant W as Delivery worker
 participant G as Gateway
 participant R as Recipient device
 D->>Q: Publish pending notification via outbox relay
 Q->>W: Delivery notification
 W->>D: Read pending ciphertext
 alt Recipient online
 W->>G: Route ciphertext
 G->>R: Deliver envelope
 R->>R: Decrypt and persist locally; deduplicate
 R->>G: ACK envelope ID
 G->>D: Remove acknowledged envelope
 else Recipient offline
 W->>D: Keep pending until reconnect or expiry
 end
```

## Flow 3: Encrypted media

```mermaid
flowchart LR
 A[Sender encrypts locally] --> B[Encrypted object storage]
 A --> C[Encrypted message containing object reference and key]
 C --> D[Recipient decrypts message locally]
 B --> E[Recipient downloads ciphertext]
 D --> E
 E --> F[Recipient decrypts media locally]
```

## Error and edge-case paths
- Unknown or revoked device: reject and refresh roster.
- Duplicate envelope: return existing acceptance result within dedup retention.
- Database timeout: retry using same idempotency ID; do not claim success without commit.
- Broker unavailable: retain durable outbox and replay.
- Offline recipient: retain ciphertext until ACK or expiry.
- Invalid ciphertext: client rejects without exposing plaintext or keys in logs.
- Identity change: follow client verification policy before sending.
