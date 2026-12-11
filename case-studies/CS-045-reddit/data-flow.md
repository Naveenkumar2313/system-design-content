# CS-045 — Data Flow

All flows describe the proposed educational design. Durable writes precede acknowledgment; derived views may lag.

## 1. Post creation
```mermaid
sequenceDiagram
 participant U as Client
 participant A as API
 participant P as Community policy
 participant D as Content DB + outbox
 participant B as Broker
 participant W as Projection workers
 U->>A: POST /posts + idempotency key
 A->>P: Check current posting permission
 P-->>A: Allowed
 A->>D: Atomic post and event commit
 D-->>A: ID and version
 A-->>U: 201 Created
 D->>B: Relay committed event
 B->>W: Update candidate list and search
```

## 2. Vote mutation
```mermaid
sequenceDiagram
 participant U as Client
 participant V as Vote service
 participant D as Vote DB + outbox
 participant B as Broker
 participant W as Score worker
 participant S as Score store
 U->>V: PUT /votes/post/id desired=-1
 V->>D: Authorize and commit desired state + delta
 D-->>V: Version and current vote
 V-->>U: 200 OK
 D->>B: Publish event (delta=-2 if previous=+1)
 B->>W: At-least-once delivery
 W->>S: Atomic processed-ID insert + delta
 S-->>W: Committed or duplicate
 W-->>B: Acknowledge
```
A repeated desired state produces no event. Duplicate broker delivery does not apply a second delta. Deduplication retention must cover replay horizon.

## 3. Feed and search
```mermaid
sequenceDiagram
 participant U as Client
 participant F as Feed API
 participant C as Candidate cache
 participant R as Ranker
 participant D as Content and policy
 U->>F: GET /feed?cursor=opaque
 F->>C: Bounded community lists
 C-->>F: Candidate IDs
 F->>R: Merge and rank
 R-->>F: Ordered IDs
 F->>D: Hydrate and authorize current versions
 D-->>F: Permitted content only
 F-->>U: Page + cursor
```
Search replaces candidate cache with search index; policy remains mandatory. Ranker failure uses chronological ordering. Policy failure denies uncertain content.

## 4. Thread retrieval
```mermaid
sequenceDiagram
 participant U as Client
 participant T as Thread service
 participant D as Content and policy
 U->>T: GET /posts/id/comments?parent=p&cursor=c
 T->>D: Check root and subtree access
 T->>D: Indexed bounded child page
 D-->>T: Authorized objects and tombstones
 T-->>U: Up to 100 objects + continuation
```
Parent links are immutable and must belong to the same root. A removed parent may retain a body-free tombstone if descendants remain visible.

## 5. Moderation
```mermaid
sequenceDiagram
 participant M as Moderator
 participant A as Moderation service
 participant D as Content DB + audit + outbox
 participant B as Broker
 participant C as Cache and search
 M->>A: Remove target with reason
 A->>D: Verify role and commit versioned removal
 D-->>A: Committed
 A-->>M: Success
 D->>B: Publish invalidation
 B->>C: Remove stale candidates
```
Current policy is enforced even before invalidation completes. Restore is a new versioned action. Restricted media requires authorized URL issuance.

## 6. Consistency and recovery
| Entity | Authority | Derived view |
|---|---|---|
| Membership | Community store | Subscription cache |
| Post/comment | Content store | Feed and search |
| Vote | Unique user/target row | Bucketed score and reputation |
| Moderation | Versioned content state and audit | Cache invalidation |

Reconcile scores using a consistent snapshot and replay watermark. Fence old regional owners before promotion. Asynchronous regional replication has a nonzero potential RPO. See research.md sections 7–10 for schema and capacity.
