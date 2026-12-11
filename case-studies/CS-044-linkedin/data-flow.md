# CS-044 — Data Flow

Educational design; all endpoints are proposed. Canonical records govern authorization and business state.

## 1. Connection acceptance
```mermaid
sequenceDiagram
 participant U as Recipient
 participant G as Graph service
 participant D as Pair owner
 participant B as Broker
 U->>G: Accept request with version
 G->>D: Check recipient, pending state and block
 D->>D: Commit edge and outbox atomically
 D-->>G: Accepted version
 G-->>U: Success
 D->>B: Relay committed event
 B->>B: Update adjacency projections idempotently
```
Concurrent requests use a sorted pair key. A block overrides projected edges. Only the intended recipient can accept.

## 2. Post and feed
```mermaid
sequenceDiagram
 participant A as Author
 participant C as Content service
 participant B as Broker
 participant W as Fan-out worker
 participant F as Feed store
 A->>C: POST /posts with idempotency key
 C->>C: Commit post and outbox
 C-->>A: Post ID
 C->>B: Relay event
 B->>W: Ordinary author event
 W->>F: Insert unique viewer/post references
 F-->>W: Durable commit
 W-->>B: Acknowledge
```
High-audience authors skip materialized distribution and are merged at read time. A replay cannot add another reference for the same viewer/post.

```mermaid
sequenceDiagram
 participant U as Viewer
 participant F as Feed service
 participant S as Feed and content stores
 participant P as Policy service
 participant R as Ranker
 U->>F: GET /feed with cursor
 F->>S: Fetch references and high-audience posts
 S-->>F: Candidate IDs and current content
 F->>P: Batch current authorization
 P-->>F: Allowed candidates
 F->>R: Rank allowed candidates
 R-->>F: Ordered candidates
 F-->>U: Authorized page and opaque cursor
```
Policy failure denies uncertain candidates. Ranker failure uses chronological ordering. Cursor snapshots expire and may require refresh.

## 3. Member and job search
```mermaid
sequenceDiagram
 participant U as User
 participant S as Search service
 participant I as Index
 participant C as Canonical services
 U->>S: Search with bounded filters
 S->>I: Retrieve candidate IDs
 I-->>S: IDs and index versions
 S->>C: Hydrate current fields and check policy
 C-->>S: Authorized fields and open jobs
 S-->>U: Filtered results
```
Index consumers apply monotonically increasing versions and tombstones. Never return unfiltered index snippets.

## 4. Job application
```mermaid
sequenceDiagram
 participant U as Applicant
 participant J as Job owner
 participant D as Job database
 U->>J: Apply with selected resume version and key
 J->>D: Transaction checks open job and unique applicant
 D->>D: Commit application and outbox
 D-->>J: Application ID
 J-->>U: Durable acknowledgment
```
Closure serializes with application admission. If closure wins, reject; if application wins, retain the accepted record. Recruiter access is scoped to the job and organization.

## 5. Messaging
```mermaid
sequenceDiagram
 participant U as Sender
 participant M as Messaging service
 participant D as Conversation store
 participant R as Recipient
 U->>M: Send with client message ID
 M->>D: Check membership and append with sequence
 D-->>M: Durable sequence
 M-->>U: Accepted
 M-->>R: Best effort live hint
 R->>M: Fetch changes after sequence
 M-->>R: Authorized messages
```
A live hint is not a read receipt. Retry with same client message ID; membership is checked again on retrieval.

## 6. Consistency and failure contract
| Record | Authority | Replay rule |
|---|---|---|
| Connection | Pair owner | Conditional version transition |
| Feed reference | Viewer shard | Unique viewer/post |
| Search projection | Profile/job canonical record | Apply newer versions only |
| Application | Job owner | Unique job/applicant |
| Message | Conversation owner | Unique sender/client ID |

Regional failover requires fencing and replica position validation. Asynchronous regional replication can lose recent writes in a disaster. No exactly-once broker guarantee is assumed.
