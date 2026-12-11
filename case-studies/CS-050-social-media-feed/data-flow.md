# CS-050 — Data Flow

## Publication and asynchronous delivery
```mermaid
sequenceDiagram
 participant A as Author
 participant P as Post service
 participant D as Post DB and outbox
 participant R as Relay
 participant B as Broker
 participant W as Fan-out worker
 participant G as Graph service
 participant T as Timeline store
 A->>P: Publish with idempotency key
 P->>D: Commit post and outbox atomically
 D-->>P: Committed
 P-->>A: Post ID
 R->>D: Read pending event
 R->>B: Publish stable event ID
 B-->>R: Durable acknowledgement
 R->>D: Mark sent
 B->>W: Deliver event
 W->>G: Read bounded follower page
 W->>T: Upsert reader and post references
 W->>W: Persist checkpoint
 W-->>B: Acknowledge after durable work
```
Pull-mode authors update the authoritative author stream without full recipient enumeration. Replay after a crash is safe because the reference key is stable.

## Feed read
```mermaid
sequenceDiagram
 participant C as Reader
 participant F as Feed assembler
 participant T as Timeline store
 participant S as Author streams
 participant P as Policy service
 participant H as Post service
 C->>F: Feed with signed cursor
 par Materialized candidates
 F->>T: Bounded reference window
 and Pull candidates
 F->>S: Bounded recent author posts
 end
 F->>F: Merge and deduplicate
 F->>P: Batch current authorization
 P-->>F: Allowed IDs only
 F->>H: Hydrate authorized posts
 H-->>F: Current post metadata
 F-->>C: Page and next cursor
```
The policy and hydration boundary must reject newer revocations; use version checks or a final policy decision at response assembly. No absolute instantaneous revocation of already delivered data is promised.

## Deletion and mode change
Commit a versioned tombstone, invalidate policy caches, then publish cleanup events. Older events cannot resurrect deleted content. For delivery-mode changes, retain overlapping source windows with a versioned effective time; merge by immutable post ID. Cursor advances over scanned candidates only, with a snapshot upper bound. Late arrivals may require refresh.
