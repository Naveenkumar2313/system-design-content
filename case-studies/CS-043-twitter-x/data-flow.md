# CS-043 — Data Flow

## 1. Durable publication
```mermaid
sequenceDiagram
 participant C as Client
 participant A as Post API
 participant S as Post store + outbox
 participant B as Broker
 participant F as Fan-out
 participant T as Timeline store
 C->>A: POST /posts + idempotency key
 A->>S: Commit post and event atomically
 S-->>A: Durable commit
 A-->>C: 201 + post ID
 S->>B: Relay committed event
 B->>F: At-least-once delivery
 F->>T: Unique recipient/distribution insert
 F-->>B: Ack after durable completion/checkpoint
```
Media must be ready and owned by author before commit. High-audience distributions bypass materialized fan-out and remain in author streams. Search and trend consumers independently consume versioned events.

## 2. Timeline retrieval
```mermaid
sequenceDiagram
 participant C as Client
 participant F as Feed service
 participant T as Timeline store
 participant A as Author streams
 participant P as Policy service
 participant R as Ranker
 C->>F: GET /timeline + cursor
 F->>T: Bounded candidate range
 F->>A: Recent high-audience distributions
 F->>P: Hydrate and authorize merged candidates
 P-->>F: Allowed candidates only
 F->>R: Rank allowed candidates
 R-->>F: Ordered candidates
 F-->>C: Page + viewer-bound cursor
```
If ranker unavailable, order by time and stable ID. If policy unavailable, deny candidates lacking established current access. Recheck original post policy for reposts. A cursor is not permission.

## 3. Follow and interaction contracts
| Operation | Durable invariant |
|---|---|
| POST /follows | Unique directed edge; protected follow pending until approved |
| PUT /posts/{id}/like | Unique actor/post edge; aggregate asynchronous |
| DELETE /posts/{id}/like | Idempotent removal |
| POST /posts/{id}/repost | Stable distribution ID referencing original |
| DELETE /posts/{id} | Authoritative tombstone and outbox event |
| GET /search | Candidate IDs reauthorized before response |

## 4. Revocation and projections
```mermaid
sequenceDiagram
 participant U as Author
 participant P as Policy and post store
 participant B as Broker
 participant D as Derived stores
 U->>P: Delete or change access
 P->>P: Commit policy version and outbox
 P-->>U: Success
 P->>B: Versioned invalidation event
 B->>D: Remove stale candidates and index entries
```
Reads enforce current policy even before cleanup. Protected media requires current authorization. Public trends exclude protected content; deletion triggers correction under retention policy. Consumers ignore older versions. A live gateway sends refresh hints only; clients recover with fresh timeline requests.

## 5. Recovery and ordering
Outbox relay may publish twice. Unique candidate key (recipient_id, distribution_id) prevents repeated rows. Checkpoint only committed pages. No global ordering guarantee; author stream uses timestamp plus stable ID. Regional mutation ownership uses fenced epochs; asynchronous replication can lose recent writes during regional disaster unless stronger durability is configured. See research.md sections 7–10 for schema and recovery assumptions.
