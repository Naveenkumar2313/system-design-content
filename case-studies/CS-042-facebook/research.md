# CS-042 — Design Facebook

> **Content status:** Educational reference design. This document proposes a Facebook-like social networking platform supporting friendships, posts, personalized feeds, media, reactions, comments and privacy controls; it does not claim to describe Meta's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 42 in Category C: Social Media. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-042 |
| System name | Facebook |
| Real-world reference | Facebook (reference product, not an asserted architecture source) |
| Category | Social Media |
| Category number | C |
| Case number | 42 |
| Difficulty | Advanced (proposed) |
| Short description | Personalized social networking with privacy-aware content distribution |
| Primary users | Account holders, content creators, moderators, administrators |
| Key concepts | Social graph, feed fan-out, ranking, caching, sharding, CDN, outbox, authorization |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

The core system supports profiles, mutual friendships, public following, text and image posts, comments, reactions, feed retrieval, and in-app notification hints. A user can restrict a post to friends, the public, or themselves. Blocking overrides other visibility rules. Video streaming, advertising auctions, Marketplace, groups, messaging, and model training are outside scope. The design uses an illustrative single-region baseline and evolves toward regional ownership. All targets and costs are hypothetical; the public product is inspiration, not evidence of implementation.

## 01 — Story

A student publishes a photo from a project exhibition to friends. The application uploads the image, waits for validation, and creates a post with a friends-only audience. Friends see the post in their feeds and can react or comment. A friend who was offline retrieves the feed later. The author changes the audience to private; even if a feed candidate remains cached, the service must stop returning the content after the authorization change becomes effective. A blocked account cannot use an old feed cursor to retrieve it.

The important distinction is between storing a post and distributing references to it. The post is authoritative; feed entries are derived candidates. A popular public creator may have millions of followers, so copying every post to every inbox synchronously would make publishing slow and expensive. The proposed hybrid feed handles ordinary authors with asynchronous fan-out and large audiences with read-time merging. Ranking orders only candidates that pass access checks.

### Actors and journeys

| Actor | Journey | Success condition |
|---|---|---|
| Author | Upload, publish, edit, delete | Durable post ID and clear processing status |
| Friend | Accept request, browse feed, react | Authorized content and stable pagination |
| Follower | Follow public creator | Public posts eligible for retrieval |
| Moderator | Review reported content | Audited decision and enforceable visibility |
| Operator | Recover a failed dependency | No silent loss of acknowledged writes within stated fault model |

## 02 — Requirements

| ID | Functional requirement | Priority |
|---|---|---|
| FR01 | Authenticate and manage profile | Must |
| FR02 | Request, accept, remove friendship; follow and block | Must |
| FR03 | Publish, edit and delete text/image posts | Must |
| FR04 | Enforce audience and block policy on every content access | Must |
| FR05 | Retrieve ranked personalized feed with opaque cursor | Must |
| FR06 | Add comments and set/remove reactions idempotently | Must |
| FR07 | Process media asynchronously and serve authorized variants | Must |
| FR08 | Report content and support audited moderation | Must |
| FR09 | Send in-app notification hints | Should |

| ID | Non-functional requirement | Proposed target |
|---|---|---|
| NFR01 | Feed API availability | 99.95% monthly |
| NFR02 | Feed response latency | p95 under 300 ms, excluding media download |
| NFR03 | Post acceptance | p95 under 250 ms after media ready |
| NFR04 | Ordinary fan-out freshness | p95 under 5 seconds at healthy load |
| NFR05 | Durability | No acknowledged post loss on one storage replica failure |
| NFR06 | Authorization | Fail closed when current policy cannot be established |
| NFR07 | Recovery | Proposed regional RTO 15 minutes; asynchronous replication RPO target 60 seconds, not a guarantee |

Availability and latency must be measured separately. A feed returning an error quickly is not a successful feed response. Freshness is measured from committed post to candidate availability; it is not a promise that ranking displays every post. Privacy is a correctness constraint rather than a latency optimization. A degraded feed may omit content but must not expose unauthorized content.

## 03 — Scale

| Assumption | Value |
|---|---:|
| Daily active accounts | 50 million |
| Feed requests/account/day | 10 |
| Posts/day | 10 million |
| Reactions/day | 100 million |
| Comments/day | 20 million |
| Peak multiplier | 5 |
| Ordinary posts fraction | 90% |
| Eligible recipients/ordinary post | 200 |
| Post metadata size | 1 KB |
| Feed reference size | 64 bytes |
| Image posts fraction | 40% |
| Average stored image variants total | 500 KB/image post |
| Feed retention | 7 days |

Use decimal storage units and 86,400 seconds/day. Feed requests = 500 million/day, average 5,787/s and peak ceil(500M × 5 / 86,400) = 28,936/s. Posts peak = 579/s; reactions peak = 5,788/s; comments peak = 1,158/s. These are independently rounded planning rates, not a measured simultaneous traffic trace.

Ordinary fan-out = 10M × 0.9 × 200 = 1.8 billion references/day, average 20,833/s and peak 104,167/s. This is much larger than the post write rate. The remaining 10% of posts use read-time retrieval and are excluded from this materialized reference estimate. Actual audience distribution is skewed; a mean alone cannot predict the largest fan-out job.

Post metadata = 10 GB/day, 3.65 TB/year raw, 10.95 TB at three copies. Feed references = 115.2 GB/day; seven days = 806.4 GB raw or 2.4192 TB at three copies. Media = 4M × 500 KB = 2 TB/day; 365 days = 730 TB raw or 2.19 PB at three copies. The media estimate includes assumed variants but excludes temporary uploads, video, backups and storage overhead. Retention is a modeling window, not an automatic deletion promise for posts.

Assume a feed page returns 20 items and 100 candidate IDs are inspected before ranking. At peak, candidate inspection is about 2.894 million IDs/s. Batch authorization and hydration are therefore essential; 100 independent remote calls per request would create excessive network overhead. At 20 KB per response, feed metadata egress is about 579 MB/s peak, excluding images. CDN media traffic must be modeled separately using actual view counts and image sizes.

## 04 — Naive Architecture

![V1 single application](architecture.png)

A client sends requests to one application server that stores profiles, friendship edges, posts, comments and reactions in one relational database. Images are stored separately in an object store. Feed reads join friendships with recent posts, sort by time, and return a page. This is a reasonable starting point for a small community: transactions are straightforward, operational complexity is low and the data model can be inspected directly.

A feed query needs an index on author and creation time. Even with indexes, merging many authors repeatedly becomes expensive as the graph grows. Uploading image bytes through the application also competes with ordinary API traffic. The single application and database are failure domains. A slow feed query may consume the same connection pool used for publishing and privacy changes. The naive design should be benchmarked before adding infrastructure, but it cannot meet the illustrative large-scale workload without substantial changes.

## 05 — Problems

| Problem | Mechanism | User impact |
|---|---|---|
| Read amplification | Repeated graph joins and post sorting | Slow feed |
| Write amplification | Large follower audience | Queue backlog or slow publishing |
| Hot author | Many concurrent reads of same content | Uneven shard load |
| Duplicate event | At-least-once broker replay | Repeated feed entries or counts |
| Stale policy | Cached candidate outlives friendship or audience | Privacy exposure unless rechecked |
| Media bottleneck | Large files share API bandwidth | Slow uploads and browsing |
| Regional failure | Single write location unavailable | Failed mutations or stale reads |

A feed cache is not an authorization database. Removing an edge from the graph cannot rely solely on eventual cache invalidation. Similarly, deleting a post must create an authoritative tombstone before background removal of feed references. Ranking is another independent failure domain: if a model or feature service is unavailable, a chronological fallback can preserve basic usability without relaxing privacy.

## 06 — Architecture Evolution

### V1 — Single application

Use the naive architecture to validate the product and relational invariants. Keep the post and friendship schema explicit. Do not add a distributed graph system until measured graph query pressure justifies it.

### V2 — Replicated API and cache

![V2 replicated API](architecture-v2.png)

A load balancer distributes traffic across stateless API replicas. Shared cache stores hot post metadata and short-lived feed candidates; a relational primary and read replica separate some read traffic. Read replicas are not authoritative for newly changed privacy rules. Media upload uses short-lived scoped upload authorization; CDN serves public or appropriately protected media. The load balancer removes unhealthy replicas, while clients retry safe reads and use idempotency keys for mutations.

### V3 — Durable events and fan-out

![V3 asynchronous feed](architecture-v3.png)

Publishing commits a post and outbox record atomically. An outbox relay publishes events at least once. Fan-out workers page through eligible recipients and insert unique candidate references. Publishing no longer waits for every recipient. A queue absorbs bursts but cannot fix sustained overload; oldest job age and processing capacity determine when to throttle. The graph and post store remain authoritative.

### V4 — Hybrid feed and separated services

![V4 hybrid feed](architecture-evolved.png)

Ordinary authors use fan-out on write. High-fan-out authors use read-time retrieval from recent author timelines. The feed service merges both candidate sources, deduplicates post IDs, checks current policy, ranks, and hydrates a bounded page. Interaction service stores individual reactions and comments; aggregate counts may lag. Media processing and notification workers consume durable events independently. Ranking failure falls back to recency. This is the recommended educational baseline for the stated workload.

### V5 — Regional architecture

![V5 regional architecture](architecture-global.png)

Regional ingress routes writes to the owning shard region. Replicated post and graph state supports recovery, but a replica may lag. A fenced ownership epoch prevents two regions from accepting conflicting writes for the same shard. Regional feed caches and CDN reduce latency; policy checks route to an authoritative owner or fail closed. Cross-region events are replayable and deduplicated. This design increases availability options but adds replication cost, failover complexity and potential data loss under a full-region disaster when replication is asynchronous.

## 07 — Components

| Component | Responsibility | Component ID |
|---|---|---|
| Load balancer | Health-aware API routing | CMP-001 |
| API service | Authentication, request validation, orchestration | TBD |
| Graph service | Friendships, follows, blocks | TBD |
| Post service | Durable content metadata, audience, versions | TBD |
| Outbox and broker | Reliable asynchronous event publication | TBD |
| Fan-out workers | Paginated candidate creation | TBD |
| Feed store/cache | Per-viewer candidate references | TBD |
| Feed service/ranker | Merge, authorize, rank, hydrate | TBD |
| Interaction service | Reactions, comments, aggregate events | TBD |
| Media service/CDN | Validate, transform, store and serve media | TBD |
| Notification worker | Best-effort hints after durable events | TBD |
| Policy/moderation service | Current visibility and moderation state | TBD |

### Data model

| Entity | Key and important fields |
|---|---|
| Account | user_id, profile_version, status |
| Friendship | canonical pair(min_user,max_user), state, version |
| Follow | follower_id, author_id, created_at |
| Block | blocker_id, blocked_id, version |
| Post | post_id, author_id, audience, body_ref, created_at, version, deleted_at |
| Media | media_id, owner_id, object_key, state, variants |
| FeedCandidate | viewer_id, post_id, created_at; unique(viewer_id,post_id) |
| Reaction | post_id, user_id, type, version; unique(post_id,user_id) |
| Comment | post_id, comment_id, author_id, body, state, created_at |
| Outbox | event_id, aggregate_id, version, payload_ref, published_at |

Friendship is mutual only after acceptance; following is directed. A canonical pair prevents two competing friendship records. Adjacency indexes in both directions can be derived from the authoritative edge and repaired after replay. Blocking is directed but the proposed visibility policy denies interactions in either direction. Post IDs are opaque globally unique identifiers; timestamps are not assumed to be unique. Feed candidates contain no private body text. A reaction uses set semantics: replacing a like with another reaction updates the same record rather than incrementing twice.

### API contract

| Endpoint | Semantics |
|---|---|
| POST /v1/friend-requests | Create pending request idempotently |
| POST /v1/friend-requests/{id}/accept | Conditional pending-to-accepted transition |
| POST /v1/posts | Create post using tenant/account-scoped idempotency key |
| PATCH /v1/posts/{id} | Edit with expected version |
| DELETE /v1/posts/{id} | Commit tombstone |
| GET /v1/feed?cursor=... | Authorized ranked page |
| PUT /v1/posts/{id}/reaction | Set reaction |
| DELETE /v1/posts/{id}/reaction | Remove reaction |
| POST /v1/posts/{id}/comments | Create comment with idempotency key |

Return 201 for a committed new post, 409 for a conflicting version or reused key with different payload, 429 for rate limits, and 503 when a required dependency is unavailable. A successful post response means durable publication intent, not completion of fan-out. Opaque cursors bind viewer, feed session, expiry and position; a cursor is never permission to view a post.

## 08 — Data Flow

### Publish and distribute

1. Authenticate author and validate audience and media ownership. Media must be ready before attaching it to a visible post.
2. Commit post and outbox in one transaction. Return post ID after durable commit.
3. Relay publishes event; worker resolves recipient pages for ordinary authors. Each candidate insert uses a unique viewer/post key.
4. High-fan-out authors update their author timeline instead of copying to every follower. Notification hints are optional and contain no sensitive content.
5. Acknowledge queue work only after durable candidate writes or durable progress checkpoint.

### Read feed

The feed service retrieves a bounded set of materialized candidates and recent posts from followed high-fan-out authors. It merges by post ID, removes tombstones, checks current audience, graph, blocks and moderation state, then ranks authorized candidates. A simple educational ranker may use recency and relationship affinity; it is not Facebook's ranking algorithm. A deterministic tie-breaker uses post ID. Hydration batches post and interaction reads. The service rechecks authorization at content retrieval; media access is separately authorized. Pagination uses a short-lived candidate snapshot and opaque position. New posts appear on refresh rather than shifting existing pages. Revoked items are removed even within a snapshot; pages may contain fewer items.

### Interactions and deletion

Reaction updates conditionally change the authoritative per-user record and emit an aggregate event. Consumers deduplicate event IDs and reconcile counts periodically. Comment creation verifies current access before committing. Deletion or audience restriction updates the authoritative post version first; cleanup events remove stale candidates and invalidate caches. Existing downloaded copies cannot be recalled. Protected media URLs must have short lifetimes or use an authorization gateway when immediate revocation is required.

See `data-flow.md` for matching sequence diagrams and edge cases.

## 09 — Failure Scenarios

| Failure | Response | Correctness boundary |
|---|---|---|
| API crashes after commit | Retry same idempotency key | Same post ID |
| Broker unavailable | Outbox accumulates, alert and throttle | Committed post retained |
| Worker crashes after candidate insert | Replay unique key | No duplicate candidate |
| Feed cache unavailable | Bounded store fallback | Avoid cascading overload |
| Ranker unavailable | Chronological fallback | Authorization unchanged |
| Policy unavailable | Omit unverifiable content or return error | Fail closed |
| Media processing fails | Mark failed, allow retry | No unvalidated attachment published |
| Region lost | Fence former owner, promote eligible replica | RPO depends on replication lag |

For example, if a worker inserts 500 candidates and crashes before acknowledging the page, replay can attempt all 500 again. Unique keys prevent duplicate stored rows. The checkpoint must not advance before the writes commit. A dead-letter queue stores bounded retry failures for investigation, not as a substitute for recovery. Operators need a replay procedure that preserves event IDs and versions.

A regional outage is different from one replica failure. The latter can be tolerated by a synchronous quorum within a region. Asynchronous cross-region replication can lose recent acknowledged writes if the entire owning region is destroyed. Failover requires a durable ownership decision, a checked replication position and fencing at the storage layer. If safe promotion cannot be established, temporarily reject writes rather than permit split brain.

## 10 — Scaling

Shard post metadata by author or post ID with an author timeline index; shard feed candidates by viewer ID. Graph adjacency lists are paginated and large lists split into bounded buckets. Avoid global ordering: per-aggregate versions are sufficient for post edits and edge transitions. A hot public post can be cached, but its policy version must be checked independently. Use request coalescing and bounded cache fallback to prevent a cache outage from flooding storage.

At 104,167 peak candidate writes/s, a worker capable of 2,000 writes/s needs ceil(104167/2000) = 53 workers before headroom. A proposed 70 workers provide 140,000 writes/s, assuming the database and broker sustain that throughput. Spare capacity is 35,833 writes/s. A 60-second worker outage at peak accumulates 6,250,020 candidate jobs; ideal recovery at continued peak traffic takes ceil(6250020/35833) = 175 seconds. This ignores retries, skew and startup delay. The simulation uses the same capacity and a simplified one-second queue.

Use per-author and per-tenant fairness so a large fan-out cannot monopolize workers. Choose the hybrid threshold using measured audience size, posting frequency, active follower fraction and read cost rather than a fixed vendor number. For example, a creator with one million followers generates one million writes per post under push fan-out; if only 10% read the feed during the freshness window, pull may be cheaper, although each reader must merge candidates. The threshold is a design choice, not a universal constant.

Feed APIs scale independently from fan-out. At 28,936 peak requests/s and an assumed 500 requests/s per instance, 58 healthy instances are the theoretical minimum; 75 provide 37,500 requests/s. Benchmark with realistic graph sizes, cache misses and authorization costs. Media processing scales by queued bytes and transformation time, not only file count. CDN offloads image delivery but does not replace access control.

## 11 — Trade-offs

| Decision | Benefit | Cost / limitation |
|---|---|---|
| Hybrid fan-out | Bounded large-author writes | More complex feed reads |
| Derived feed references | Fast personalized retrieval | Storage and eventual freshness |
| Current policy checks | Prevent stale-candidate leaks | Dependency latency and fail-closed omissions |
| Snapshot pagination | Stable pages | Short-lived snapshot storage and delayed new posts |
| Async reaction aggregates | High write throughput | Displayed count can lag |
| Regional ownership | Clear mutation authority | Remote write latency and failover complexity |
| CDN and object storage | Efficient media delivery | Revocation and cache policy complexity |

An alternative is pure fan-out on read, which avoids candidate storage but repeatedly merges timelines. It may be appropriate for a small graph or infrequent feed usage. Pure fan-out on write simplifies reads but makes large audiences expensive. The hybrid choice follows the assumed skew. A relational graph representation is adequate initially; specialized graph storage should be justified by query patterns and operational evidence, not by the product name.

## 12 — Cost

| Resource | Hypothetical unit price | Monthly estimate |
|---|---:|---:|
| Replicated year-end media (2,190,000 GB) | $0.02/GB-month | $43,800 |
| Replicated year-end post metadata (10,950 GB) | $0.10/GB-month | $1,095 |
| Replicated seven-day feed references (2,419.2 GB) | $0.10/GB-month | $241.92 |
| 70 fan-out workers | $0.08/hour × 730 | $4,088 |
| 75 feed API instances | $0.10/hour × 730 | $5,475 |
| **Partial subtotal** | | **$54,699.92** |

These are hypothetical rates and a year-end storage run rate, not actual Meta or cloud prices. The subtotal excludes graph storage, comments, reactions, cache, broker, media processing, CDN egress, replication traffic, backups, moderation, monitoring and taxes. For illustration, if 500M feed requests/day each transfer 20 KB metadata, that is 10 TB/day or 300 TB per 30 days. At an assumed $0.05/GB, metadata egress alone would add $15,000/month; media egress is separate. Avoid presenting the partial subtotal as total operating cost. Track cost per thousand feed reads and per million candidate writes, with actual utilization and retention.

## 13 — Security

Authenticate users, authorize each object by current viewer identity, use TLS and encrypted storage, and restrict service credentials to their required operations. Validate friendship transitions and block rules server-side. Never trust a client-supplied viewer ID or audience list without authorization. Rate-limit abusive posting, scraping and interaction spam; provide reporting and audited moderation. Validate media type and size, scan uploads, strip unnecessary metadata and isolate processing. Use safe text rendering and validated links to prevent injection.

Private media must not be served through a public cache key. Short-lived signed access can leave a bounded revocation window; if the requirement is immediate denial after a policy change, use a gateway that checks current authorization before serving protected content. Public content can use CDN caching with purge and versioning, but previously downloaded content cannot be recalled. Do not log private post bodies, access tokens or raw media URLs. Retention and deletion must include derived stores, backups under documented expiry and legal obligations. Moderation and account recovery require least privilege and audit trails. Ranking must not bypass privacy or moderation decisions.

## 14 — Observability

| Signal | Why it matters |
|---|---|
| Feed p50/p95/p99 and error rate | User-facing performance |
| Post commit latency and failures | Durable publishing |
| Oldest outbox and fan-out job age | Freshness and backlog |
| Candidate write throughput and duplicate rate | Capacity and replay |
| Policy check failures and denied candidates | Privacy enforcement and dependency health |
| Ranker fallback rate | Degraded personalization |
| Cache hit ratio and store saturation | Read amplification |
| Media processing lag and failure rate | Attachment readiness |
| Replication lag and ownership epoch | Regional recovery |

Use structured logs with request and event IDs, distributed traces across asynchronous boundaries and aggregate metrics without high-cardinality user IDs. Synthetic accounts can test friendship, posting, blocking and deletion end to end. Alert on sustained p95 feed latency above 300 ms, ordinary fan-out freshness above five seconds, or growing queue age. Any confirmed unauthorized disclosure requires incident handling independent of ordinary availability alerts. A 99.95% monthly availability target allows about 21.6 minutes of unavailability in a 30-day month; define eligible requests and exclusions before measuring.

## 15 — Simulation

The simulator uses synthetic accounts and one-second ticks. It models ordinary fan-out, duplicate attempts, bounded write capacity, hybrid feed reads, cache pressure, policy filtering and ranker fallback. It does not implement a real social graph, ranking model or distributed database. Default peak post rate is 579/s, ordinary fraction 90%, recipients 200, producing 104,220 unique candidate jobs/s (slightly above the independently rounded planning estimate). With 70 workers at 2,000 attempts/s, capacity is 140,000/s. At 10% duplicate attempts, offered work is 114,642/s. The queue remains stable in the baseline.

Learners can switch to pure push by setting ordinary fraction to 100%, increase audience size, disable workers, reduce cache hit ratio, revoke visibility and disable ranking. The simulator tracks candidate backlog, successful unique writes, duplicate suppression, feed cache misses and denied candidates. Authorization is modeled as a deterministic count, not actual policy enforcement. See `simulation-spec.md` for exact equations, controls and tests. All reported latency and capacity values are model outputs, not measured production performance.

## 16 — Design Challenge

A public creator with one million followers publishes during peak traffic while ordinary fan-out is already consuming 104,167 writes/s. Compare pure push and hybrid retrieval. Pure push adds one million candidate writes; at 35,833 spare writes/s, ideal extra drain time is ceil(1000000/35833) = 28 seconds, ignoring duplicates and fairness. Hybrid avoids these materialized writes but adds read-time merging for active followers. Propose a threshold and explain the read cost, freshness, cache strategy and privacy behavior.

Next, assume the author changes the audience to private while candidates remain cached. Describe the authoritative update, policy checks, tombstone or version invalidation, and protected media behavior. Explain why simply clearing the feed cache is insufficient. Finally, simulate a 60-second fan-out outage and calculate recovery time. A strong answer states assumptions, preserves durable posts, isolates ordinary traffic and never trades authorization for latency.

## 17 — AI Interview

| Question | Expected answer |
|---|---|
| 1. Why separate posts from feed entries? | Posts are authoritative; candidates are derived and replayable. |
| 2. Why use hybrid fan-out? | Large audiences create disproportionate write amplification. |
| 3. How do you avoid duplicate candidates? | Unique viewer/post key and idempotent replay. |
| 4. What does post acceptance guarantee? | Durable post and outbox, not feed completion. |
| 5. How do you handle friendship acceptance races? | Canonical pair and conditional state transition. |
| 6. How do you prevent stale privacy leaks? | Current authorization on retrieval; fail closed. |
| 7. Why use opaque feed cursors? | Stable pagination bound to viewer and snapshot, not access rights. |
| 8. How do reactions avoid double counting? | Unique per-user record and deduplicated aggregate events. |
| 9. What happens if ranking fails? | Chronological fallback after authorization. |
| 10. How do you recover from broker failure? | Durable outbox, bounded replay and backlog monitoring. |
| 11. Why is regional failover not lossless by default? | Asynchronous replication can lag; fencing prevents split brain. |
| 12. What dominates cost? | Media storage/egress and feed amplification; measure actual usage. |

Follow-up evaluation: ask the learner to quantify one bottleneck, state one consistency invariant, and explain one failure recovery path. Reject answers that claim exactly-once broker delivery or rely on cached feed membership as permission. Reward explicit assumptions and a justified alternative architecture.

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | User journeys and constraints |
| Scalability | 15 | Traffic, fan-out, worker sizing |
| Reliability | 15 | Outbox, replay, fencing and recovery |
| Latency and performance | 10 | Bounded feed reads and caching |
| Data design and consistency | 15 | Graph transitions, unique keys, versions |
| Security | 10 | Current authorization and media protection |
| Cost efficiency | 10 | Explicit partial cost model |
| Trade-off justification | 10 | Push/pull, consistency and regional decisions |
| Observability and operations | 5 | Metrics, alerts and recovery signals |
| **Total** | **100** | |

Score each dimension 0–4: 0 missing or incorrect; 1 mentioned; 2 partially explained; 3 correct and justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(score / 4 × weight). Leave the final score to the reviewer after checking evidence, simulation behavior and diagrams. This rubric is an educational evaluation, not a measured Facebook benchmark.
