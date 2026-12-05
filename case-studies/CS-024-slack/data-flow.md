# CS-024 — Data Flow

## A. Send and live delivery
```mermaid
sequenceDiagram
 participant C as Sender
 participant G as Gateway
 participant A as Authorization
 participant M as Message service
 participant D as Message store + outbox
 participant B as Broker
 participant W as Delivery worker
 participant R as Recipient gateway
 C->>G: Send with client_message_id
 G->>A: Check membership
 A-->>G: Allow
 G->>M: Validated request
 M->>D: Atomic message + sequence + outbox
 D-->>M: Commit
 M-->>C: Durable ACK via gateway
 D->>B: Outbox relay publishes event
 B->>W: MessageCreated
 W->>A: Check current subscription access
 W->>R: Route authorized event
 R-->>R: Push to connected clients
```
## B. Reconnect and history
```mermaid
sequenceDiagram
 participant C as Client
 participant G as Gateway
 participant A as Authorization
 participant D as Message store
 C->>G: Reconnect with last cursor
 G->>A: Check current access
 G->>D: Read authorized history after cursor
 D-->>G: Page + next cursor
 G-->>C: History and buffered live events
 C->>C: Deduplicate by message ID/version
```
Subscribe and buffer live events before taking history high-water mark; merge by sequence and deduplicate. Expired cursor triggers paginated snapshot. Revoked membership returns denial, not history.

## C. Search and notifications
```mermaid
sequenceDiagram
 participant B as Broker
 participant I as Index worker
 participant S as Search index
 participant N as Notification worker
 participant C as Client
 participant A as Authorization
 B->>I: Versioned message event
 I->>S: Idempotent upsert/delete
 B->>N: Message event
 N->>A: Check access and preferences
 N-->>C: Eligible notification
 C->>S: Query via search service
 S->>A: Recheck candidate permissions via service
 S-->>C: Authorized results only
```
Search service owns access enforcement; clients never query the index directly. Filter snippets and counts as well as results.

## D. File sharing
```mermaid
sequenceDiagram
 participant C as Client
 participant F as File service
 participant O as Private object storage
 participant M as Message service
 C->>F: Request upload authorization
 F-->>C: Scoped upload URL
 C->>O: Upload bytes
 O->>F: Upload completion
 F->>F: Validate and scan
 F-->>C: Ready file ID
 C->>M: Send message referencing file ID
```
Downloads require current conversation access and a short-lived URL. Reject cross-tenant file IDs; clean abandoned uploads.

## Edge cases
- Duplicate send: return existing message ID; reject mismatched payload for reused key.
- Broker down: committed outbox remains pending; relay retries with backoff.
- Out-of-order edits: apply only newer version; retain deletion tombstone through replay window.
- Slow client: disconnect after bounded buffer fills; recover via cursor.
- Revocation: stop future delivery and deny history/search; previously downloaded content cannot be recalled.
- Thread parent deleted: preserve authorized thread context using a tombstone according to policy.
