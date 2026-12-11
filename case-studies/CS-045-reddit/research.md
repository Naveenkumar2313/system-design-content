# CS-045 — Design Reddit

> **Content status:** Educational reference design. This document proposes a Reddit-like community discussion platform; it does not claim to describe Reddit's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 45 in Category C: Social Media. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-045 |
| System name | Reddit |
| Real-world reference | Reddit (reference product, not an asserted architecture source) |
| Category | Social Media |
| Category number | C |
| Case number | 45 |
| Difficulty | Advanced (proposed) |
| Short description | Community-based publishing, discussion, voting and discovery |
| Primary users | Readers, contributors, moderators, administrators |
| Key concepts | Community membership, comment trees, voting, ranking, outbox, caching, moderation |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

Support public and restricted communities, text and image posts, threaded comments, voting, subscriptions, home and community feeds, search and moderation. Private messaging, advertising, live video and actual Reddit ranking algorithms are outside scope. All rates, prices, retention periods and targets are proposed for teaching. The design uses synthetic content only.

---

## 01 — Story

A student joins a programming community and publishes a question. Other members reply, vote and discuss different solutions in nested threads. A moderator removes an off-topic reply. A reader opens the same discussion on another device and sees the updated thread, although aggregate vote totals may briefly lag. The removed reply must not reappear merely because a cached feed still contains its identifier.

Unlike a follower-centric social network, the principal discovery unit is a community. A person may subscribe to many communities without following individual authors. A popular discussion can attract readers who are not subscribers, making traffic highly uneven. The system must keep a discussion readable even when thousands of people vote simultaneously.

The key actors are contributors who create content, readers who browse and vote, moderators who enforce community rules, and platform administrators who handle platform-wide policy. A moderator's authority is scoped to their assigned community. Anonymous browsing, if enabled, is limited to public content. The authenticated user can change a vote, leave a community or delete their own post. Each action has different consistency requirements: a vote selection should reflect the user's committed choice, while the public aggregate can converge asynchronously.

A feed is a discovery view, not the source of truth for content. A thread is a hierarchy of comments, not a flat chronological chat. These two distinctions drive the storage and serving design.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR01 | Create communities and manage membership and roles | Must |
| FR02 | Create, edit and delete posts | Must |
| FR03 | Create nested comments and retrieve bounded thread pages | Must |
| FR04 | Set or remove one vote per user and target | Must |
| FR05 | Serve community and personalized home feeds | Must |
| FR06 | Rank by new, top and illustrative hot score | Must |
| FR07 | Report content and enforce moderator actions | Must |
| FR08 | Search authorized posts and communities | Should |
| FR09 | Upload and retrieve authorized media | Should |
| FR10 | Maintain derived reputation and activity notifications | Should |

### Non-functional requirements

| ID | Proposed target | Measurement boundary |
|---|---|---|
| NFR01 | 99.95% feed API availability | Eligible requests over rolling 30 days |
| NFR02 | p95 feed latency below 300 ms | Server response, excluding media download |
| NFR03 | p95 durable write acknowledgment below 250 ms | Regional post, comment or vote mutation |
| NFR04 | p95 vote projection lag below 5 s | Healthy capacity, commit to aggregate |
| NFR05 | p95 search indexing lag below 30 s | Healthy capacity |
| NFR06 | No acknowledged write lost on one replica failure | Quorum-backed regional commit |
| NFR07 | Current authorization on content hydration | Deny if required policy cannot be established |
| NFR08 | Bounded page and thread expansion | Maximum 100 returned objects per request |

The availability target permits about 21.6 minutes of unavailability in a 30-day window; it is not a promise that every dependency has the same target. Separate read and mutation SLOs so a search outage does not obscure a healthy discussion service. A successful mutation means durable authoritative state, not immediate propagation to every ranking cache. Public scores are approximate projections; the user's own vote is read from authoritative state. Moderation and access restrictions take precedence over freshness and availability. An expired cursor may require restarting a page rather than silently returning an inconsistent continuation.

---

## 03 — Scale

### Workload model

| Assumption | Value |
|---|---:|
| Daily active accounts | 20 million |
| Feed requests/day | 200 million |
| Thread requests/day | 100 million |
| Posts/day | 2 million |
| Comments/day | 20 million |
| Vote mutations/day | 100 million |
| Peak multiplier | 5 |
| Average post metadata | 1 KB |
| Average comment metadata and text | 512 bytes |
| Average vote mutation event | 128 bytes |
| Image-bearing posts | 20% |
| Average image payload | 500 KB |

Use decimal units and 86,400 seconds/day. Peak requests are rounded upward independently: feeds = ceil(200M / 86400 × 5) = 11,575/s; threads = 5,788/s; posts = 116/s; comments = 1,158/s; votes = 5,788/s. The total peak of these rounded request classes is 24,425/s, excluding search, membership, media and retries. This is not a measured simultaneous peak; the model deliberately assumes the same peak multiplier for all classes.

Daily post metadata = 2 GB; comments = 10.24 GB; vote event log = 12.8 GB. Combined = 25.04 GB/day, or 751.2 GB for 30 days and 2,253.6 GB with three copies. The vote event log is not the same as the current vote table: repeated changes by one user may update one row while producing several events. Current state, indexes, backups and longer retention need separate sizing. Image ingress = 2M × 0.2 × 500 KB = 200 GB/day. A year of retained images is 73 TB raw or 219 TB with three copies, before thumbnails and deletion. At 100 candidate inspections per feed request, peak feed inspection workload is 1,157,500 candidates/s. This does not imply that many database calls; batching and cache reuse are essential.

### Projection capacity

The simulation uses 5,788 vote mutations/s and 10% duplicate deliveries, rounded down to 578 duplicates/s. Total attempts = 6,366/s. Eight workers at 1,000 attempts/s provide 8,000/s, leaving 1,634/s spare. During a 30-second complete worker outage, 190,980 attempts accumulate. With continued arrivals, ideal recovery is ceil(190980 / 1634) = 117 seconds. Correlated failures and hot partitions may reduce effective capacity. The model assumes a uniform worker pool and does not predict actual latency.

Traffic skew matters more than averages: if one thread receives 10% of peak votes, roughly 579 mutations/s target one discussion. Avoid serializing every aggregate update on a single post row. Measure partition-level rates and queue age rather than assuming an even hash distribution.

---

## 04 — Naive Architecture

![V1 — Single server](architecture.png)

A single application accepts HTTP requests, checks membership, stores posts, comments and votes in a relational database and calculates feeds by sorting matching posts. A relational schema with foreign keys and unique vote constraints is a reasonable first implementation. A comment references its parent and root post. The application reads the user's subscriptions and queries posts from those communities.

For a small deployment, a transaction can update the vote row and score together. A database index on community and creation time supports recent posts. The application can use a bounded recursive query to retrieve a thread. Media can be stored on local disk only in a disposable prototype; it must not be treated as durable across application replacement.

This design is useful because it exposes the basic correctness rules without distributed coordination. Its weaknesses appear as traffic grows: sorting a large candidate set competes with writes, recursive queries become expensive and a popular post becomes a lock hotspot. A single server failure interrupts all journeys. The next versions preserve the core data model while separating workloads.

---

## 05 — Problems

| Bottleneck | Consequence | Evidence to measure |
|---|---|---|
| Hot score row | Lock contention and vote timeouts | Lock wait and per-target writes |
| Unbounded comment traversal | Large responses and memory pressure | Nodes visited per request |
| Feed sorting on every request | CPU and database saturation | Candidate scans and query latency |
| Synchronous indexing | Slow or failed post creation | Index dependency latency |
| Duplicate event delivery | Incorrect aggregate scores | Duplicate suppression count |
| Stale cached content | Removed or private content exposed | Authorization denial and cache age |
| Viral community | Noisy neighbor affects other communities | Per-community queue age |
| Single failure domain | Entire service unavailable | Recovery drill results |

A vote change from +1 to -1 contributes a delta of -2, not -1. Replaying a delta without deduplication corrupts the score. A retry of the same desired vote must be a no-op. Similarly, deleting a parent comment must not accidentally erase unrelated replies; a tombstone can preserve the tree structure while hiding the removed body.

A ranking cache may contain a post that was visible when cached but has since been removed. Invalidation is helpful but insufficient as the only authorization mechanism. The serving path must recheck current policy before returning content. Large discussion trees should use pagination and explicit continuation markers rather than sending every descendant. These problems are distinct from feed fan-out: community discovery can reuse ranked community lists without creating a personalized copy for every subscriber.

---

## 06 — Architecture Evolution

### V1 — Monolith

The first version uses one application and relational database as described in section 04. Establish constraints, tests and basic metrics before splitting services.

### V2 — Replicated API and cache

![V2 — Replicated API](architecture-v2.png)

Introduce a health-aware load balancer, stateless API replicas, read replicas and a cache for public community lists. Move media into object storage behind a CDN. Read replicas may lag, so a recently committed mutation is read from the primary or a replica known to have reached its version. Cache keys include community, sort mode and page boundary; private content is not placed in a shared public cache.

### V3 — Durable asynchronous projections

![V3 — Event-driven projections](architecture-v3.png)

Commit authoritative mutations and outbox records in one transaction. A relay publishes events at least once. Projection workers update score aggregates, ranking lists and search indexes. A worker records its processed event ID atomically with the projection update. A crash after commit but before broker acknowledgment causes redelivery, not a second delta. Search and ranking failures no longer block the core write path.

### V4 — Community-aware serving

![V4 — Evolved architecture](architecture-evolved.png)

Separate community membership, content, vote state, thread retrieval, ranking, search and moderation responsibilities. Build home feed candidates by merging bounded ranked lists from subscribed communities. A ranking service may apply freshness and diversity; chronological fallback remains available. Hydrate candidate IDs from authoritative content and enforce current policy before returning results. Store comments by root post and partition large trees by subtree or bucket while maintaining parent references. Separate hot vote aggregation from the post metadata row.

### V5 — Regional deployment

![V5 — Global architecture](architecture-global.png)

Regional gateways route writes to the authoritative home shard. Replicate durable state and projections across regions. Use a fenced ownership epoch for failover; the former writer cannot continue committing after promotion. Remote reads can use replicas when their version satisfies the request's consistency boundary. If current restricted-content policy is unavailable, fail closed. Regional recovery targets depend on replication mode: asynchronous replication can lose recent acknowledged writes during a complete region loss, even though single-replica failure is tolerated. Do not promise zero regional RPO without synchronous cross-region durability.

---

## 07 — Components

| Component | ID | Responsibility |
|---|---|---|
| Load balancer | CMP-001 | Route to healthy API instances |
| API gateway | TBD | Authentication, request limits, routing |
| Community service | TBD | Membership, roles, visibility and subscriptions |
| Content service | TBD | Post and comment authoritative writes |
| Vote service | TBD | Unique desired vote state and version |
| Outbox relay and broker | TBD | Durable asynchronous event transport |
| Projection workers | TBD | Score and ranking updates with deduplication |
| Feed service | TBD | Candidate merge, ranking, hydration |
| Thread service | TBD | Bounded parent/child retrieval |
| Moderation service | TBD | Reports, decisions and audit trail |
| Search index | TBD | Asynchronous candidate discovery |
| Object storage/CDN | TBD | Media storage and authorized delivery |

### Logical schema

| Entity | Key and important fields |
|---|---|
| Community | community_id; visibility, policy_version |
| Membership | community_id, user_id; role, status |
| Post | post_id; community_id, author_id, version, state, created_at |
| Comment | comment_id; post_id, parent_id, author_id, state, created_at |
| Vote | user_id, target_type, target_id; value (-1,0,+1), version |
| Outbox | event_id; entity_id, version, delta, published_at |
| Score projection | target_type, target_id, bucket; total |
| Processed event | consumer_id, event_id |
| Moderation action | action_id; actor_id, community_id, target_id, reason, version |

Use unique constraints for membership and vote identity. Validate that a comment's parent belongs to the same root post; parent links are immutable, preventing cycles through edits. Store an index on (post_id,parent_id,created_at,comment_id) for child pages. A community index on (community_id,created_at,post_id) supports recent posts. Use a stable tie-breaker for every sort order. Score buckets reduce hot-row contention but require a merge to obtain totals. Keep a durable zero vote or version tombstone as needed to prevent stale replay from resurrecting a removed vote. Retention of processed IDs must cover the supported replay horizon; rebuilding from authoritative state is safer than replaying beyond that horizon without deduplication.

---

## 08 — Data Flow

See [data-flow.md](data-flow.md) for sequence diagrams and invariants.

**Post creation:** Authenticate the author, validate community membership and posting permissions, validate media references, then commit the post and outbox event together. Return the post ID and version. The relay publishes the event; consumers index the post and update community candidate lists. A newly created post can be fetched directly even if discovery has not caught up.

**Voting:** PUT /votes/{type}/{id} accepts a desired value and optional expected version. Authorize access to the target. In a transaction, read the existing vote, compare the expected version if supplied, compute delta = desired − previous, update the vote and write an event only when state changes. A repeated desired value produces no new delta. The aggregate worker applies each event once within the supported deduplication horizon. If two devices submit conflicting desired values, the server serializes them or rejects a stale expected version; the latest committed version wins.

**Feed:** Retrieve subscriptions, fetch bounded candidate lists, merge and deduplicate IDs, rank, hydrate and authorize. Return a page and opaque cursor tied to user, sort and snapshot boundary. If too many candidates are filtered, return a shorter page or fetch a bounded additional batch. Do not reveal hidden IDs or counts in error messages. Search uses the same hydration policy.

**Thread:** Fetch a root post and its permitted top-level comments, then expand children on demand. A removed parent can be represented as a body-free tombstone when policy permits descendants. A restricted subtree is not traversed for unauthorized readers. Limit total objects and depth per response. New comments are available through a fresh page or continuation; ranking changes can move comments between pages unless a snapshot is maintained.

**Moderation:** Check the actor's current role, commit a visibility change and audit record, then publish invalidation events. Feed and search caches may temporarily contain stale identifiers, but content hydration rejects removed content. Restoring content requires a new authorized action and version, not replaying an old event. Media access must follow the same policy; public copies already downloaded cannot be recalled.

---

## 09 — Failure Scenarios

| Failure | Response | Verification |
|---|---|---|
| API replica crash | Health check removes replica; retry safe mutations | No duplicate post for same idempotency key |
| Broker outage | Outbox retains committed events | Queue drains after restoration |
| Projection worker crash | Redelivery deduplicated | Score delta applied once |
| Cache outage | Bounded database fallback and load shedding | Core writes remain available |
| Ranking outage | Chronological candidate order | Authorization unchanged |
| Search outage | Direct browsing remains available | Replay index changes |
| Policy dependency outage | Fail closed for uncertain access | No unauthorized content returned |
| Hot thread | Partition and throttle projection work | Other communities remain responsive |
| Region outage | Fence old writer and promote eligible replica | No concurrent authoritative owners |

A database commit followed by a lost response is ambiguous to the client. Use an idempotency key for post creation and a desired-state operation for voting. A client should retry with the same key, not create a new one. If an outbox grows without bound, admission control must protect durable storage; rejecting new writes is preferable to acknowledging writes that cannot be retained.

Projection repair compares aggregate scores with the authoritative vote table at a consistent snapshot and replays later events. Simply overwriting the total while new votes arrive can lose deltas. Record a watermark or use versioned replacement. During region recovery, verify replication position and ownership before reopening writes. A stale regional replica must not override a newer moderation decision. Test these conditions using synthetic data and controlled failure drills.

---

## 10 — Scaling

Shard content by community and post identifiers; avoid routing every operation for a viral community to one machine. Comment storage may use a root-post partition for ordinary threads and subtree buckets for exceptionally large ones. Keep a directory mapping root posts to buckets. Child queries use parent indexes rather than scanning an entire discussion. A thread page can be cached by immutable version or short TTL, but authorization is evaluated at serving time.

Partition vote state by user and target hash. Aggregate events into target buckets to distribute hot writes. A single logical score can be computed by summing buckets; periodic materialization makes reads cheaper. Ordering is needed for a user's desired state, not for every vote globally. Delta events commute when each is applied once; versioned absolute-state events need stale-version protection instead.

Home feeds merge community lists rather than copying every post to every subscriber. Cache shared public candidate lists, cap candidates per community and use a bounded heap merge. For a user subscribed to hundreds of communities, fetch a limited candidate budget and rotate coverage across requests. A materialized personal feed can be introduced for frequently active users if read cost justifies write amplification. A viral community should have its own concurrency budget so it cannot starve small communities.

Scale projection workers using oldest event age and partition throughput. At the modeled 6,366 attempts/s, eight workers provide 25.7% capacity above arrivals. Losing two workers leaves 6,000/s, so backlog grows by 366/s; autoscaling or load shedding is required. Adding workers cannot fix a single hot partition unless the partitioning strategy allows parallel processing. Media uploads use direct authorized object-store upload URLs, avoiding large request bodies on API servers. CDN delivery reduces origin bandwidth but does not eliminate access-control requirements.

---

## 11 — Trade-offs

| Choice | Benefit | Cost or limitation |
|---|---|---|
| Community list merge | Reuse shared candidates | More read-time work |
| Personal materialization | Fast repeated reads | Storage and invalidation amplification |
| Asynchronous scores | High vote throughput | Temporary score lag |
| Synchronous score update | Immediate aggregate | Hot-row contention |
| Adjacency-list comments | Simple writes | Multiple reads for deep trees |
| Materialized paths | Efficient subtree queries | More storage and path maintenance |
| Snapshot pagination | Stable ordering | Snapshot state and expiry |
| Live cursor pagination | Lower state overhead | Possible duplicates or omissions after reranking |

Choose community-list merge for the baseline, asynchronous score projections and adjacency-list comments with bounded expansion. A simple illustrative hot score may be defined as score / (1 + age_hours)^1.5, with a stable ID tie-breaker; it is not Reddit's formula and is only one possible teaching example. New sorts by creation time; top sorts by score within a specified time window. Ranking must not override visibility rules. Reputation (karma-like) is a separate derived projection with its own policy, not necessarily equal to raw vote totals. Avoid claiming the real product's private formula.

Strong consistency is justified for membership changes, vote identity and moderation decisions. Eventual consistency is acceptable for aggregate ranking and search if the interface communicates freshness and enforces current authorization. Cross-region synchronous writes improve regional durability but add network latency and reduce availability during partitions. The proposed home-region model chooses simpler ownership and explicitly accepts a regional replication risk unless configured otherwise.

---

## 12 — Cost

### Illustrative monthly model

| Item | Calculation | USD/month |
|---|---|---:|
| Replicated 30-day metadata/event window | 2253.6 GB × $0.10 | 225.36 |
| Year-end replicated media footprint | 219000 GB × $0.02 | 4380.00 |
| Projection workers | 8 × $100 | 800.00 |
| API instances | 40 × $150 | 6000.00 |
| Broker and cache allowance | Assumed budget | 2000.00 |
| CDN traffic | 300000 GB × $0.05 | 15000.00 |
| **Partial subtotal** | | **28405.36** |

The CDN assumption is 10 TB/day for 30 days, independent of upload volume. The API count is an illustrative budget, not a benchmark-derived requirement. At 24,425 peak modeled requests/s, forty instances would average about 611 requests/s each before unmodeled endpoints; validate using representative payloads and latency tests. The media line is a year-end monthly run rate, not the average first-year bill. Actual storage services may already include redundancy in their price; this model treats the unit price as per modeled physical GB and must not be used as a vendor quote.

Exclude search infrastructure, current vote state beyond the modeled log, backups, cross-region traffic, moderation staffing, security, observability and taxes. A real estimate should separate fixed capacity, usage-based fees and operational staffing. Compare cost per thousand feed reads and cost per million vote mutations under representative traffic. CDN cache hit ratio and media viewing behavior may dominate the bill. Retention and thumbnail policies reduce cost only when consistent with product and deletion requirements.

---

## 13 — Security

Authenticate users and service identities; authorize every mutation against current community roles and target visibility. Use scoped moderator permissions and audit all privileged changes. Protect sessions with secure cookies or scoped tokens, TLS and appropriate CSRF defenses. Rate-limit abusive traffic by account and community while allowing legitimate bursts. Validate input size, comment depth, media type and link rendering. Store untrusted content as data and sanitize rendered markup to prevent script injection.

Restricted community content must not leak through search snippets, cached feeds, media URLs, notification previews or aggregate metadata. Use short-lived authorized media URLs for restricted objects and recheck access before issuance. Public content can be cached more broadly, but deletion requires invalidation and documented cache expiry. No design can revoke copies already downloaded by users.

Moderation requires report intake, review queues, scoped actions, appeal support and auditable reasons. Automated signals can prioritize review but should not be treated as infallible decisions. Vote manipulation defenses should monitor suspicious aggregate patterns and apply proportionate rate limits; avoid exposing private detection details. Store only necessary personal data and restrict access to logs. Deletion workflows propagate tombstones to search, ranking and media stores, with backup retention explicitly documented. For age-sensitive content, enforce applicable access policies and default to safe presentation. The educational simulation uses no real user identities or sensitive content.

---

## 14 — Observability

| Signal | Interpretation |
|---|---|
| Feed and thread p50/p95/p99 | User-facing serving performance |
| Durable mutation success and latency | Authoritative write health |
| Oldest outbox and broker event age | Projection freshness risk |
| Duplicate suppression rate | Replay and retry behavior |
| Score reconciliation discrepancy | Projection correctness |
| Candidate cache hit rate | Read amplification |
| Per-community and partition load | Viral hotspots |
| Policy denials and dependency errors | Access-control health |
| Search index lag | Discovery freshness |
| Replication lag and ownership epoch | Regional recovery readiness |

Use structured logs with request ID, event ID and anonymized partition identifiers; avoid raw private content, tokens and unnecessary user identifiers. Trace submission through commit, relay and projection. A feed trace records candidate counts, cache misses, authorization checks and response size. Distinguish logical candidate inspections from physical storage requests. Alert on sustained SLO violations rather than individual slow requests. For example, a projection age above five seconds over several windows indicates freshness degradation; correlate it with worker saturation and hot partitions. A policy outage is a security-sensitive dependency failure, not a reason to bypass checks.

Run synthetic journeys that create a post, vote twice with the same desired value, change the vote, remove a comment and verify that stale feed candidates cannot reveal it. Track error budgets separately for feed reads and mutations. Conduct restore drills and compare reconstructed score projections against authoritative state.

---

## 15 — Simulation

The deterministic model in [simulation-spec.md](simulation-spec.md) teaches vote projection, duplicate suppression, queue recovery and authorization-safe feed serving. It uses one-second ticks, synthetic events and a FIFO batch abstraction. Default arrivals are 5,788 unique mutations/s plus 578 duplicate attempts/s. Eight workers process 8,000 attempts/s. The model distinguishes committed vote mutations from projection attempts; it does not simulate actual vote identities, score values or Reddit ranking algorithms.

Learners can change arrival rate, duplicate percentage, worker count, failed workers, worker capacity, feed request rate, candidate count, cache hit rate, denied percentage and dependency availability. The interface shows outbox, queue, applied and suppressed counters, spare capacity, candidate inspections and ranking mode. A broker outage retains batches in the outbox; a worker outage grows the FIFO; a policy outage returns zero allowed candidates. The conservation invariant is generated attempts = applied + suppressed + queued + outbox. A ranker outage changes order mode, not authorization. A cache outage increases logical misses, not a fabricated latency value.

The simulation deliberately excludes comment-tree traversal, real moderation decisions, network latency and regional replication. These remain design discussion topics. Use pause, step and reset to compare identical inputs and confirm deterministic results. The specification is not an implemented runtime.

---

## 16 — Design Challenge

A viral discussion increases vote mutations to 12,000/s while duplicate deliveries remain 10%. Eight workers at 1,000 attempts/s are available. Calculate arrivals = 13,200 attempts/s and backlog growth = 5,200/s. After 60 seconds, backlog is 312,000 attempts if no expiry or loss occurs. If arrivals return to baseline 6,366/s, ideal drain time is ceil(312000/1634) = 191 seconds. To keep up during the spike, at least 14 workers are needed under the uniform capacity assumption; 17 workers provide additional headroom. Explain why a hot partition may still prevent this throughput.

The learner must also design a bounded thread page for a discussion with one million comments, prevent a removed reply from appearing in a stale search result, and explain how a changed vote from +1 to -1 updates the score. Deliver a diagram, schema, queue calculation, failure policy and measurable acceptance tests. Compare a synchronous score design with asynchronous projection. A strong solution keeps authoritative votes available while allowing ranking to lag, isolates the viral community and never weakens access checks to improve throughput. State assumptions about worker capacity, deduplication retention and regional recovery explicitly.

---

## 17 — AI Interview

### Interviewer question bank

| ID | Difficulty | Question | What a strong answer should cover |
|---|---|---|---|
| Q01 | Beginner | Why organize discovery by community? | Subscriptions, shared candidate lists and visibility |
| Q02 | Beginner | How represent a comment tree? | Root and parent IDs, indexes, bounded expansion |
| Q03 | Beginner | How store a vote? | Unique user/target key and desired state |
| Q04 | Intermediate | What is the delta from +1 to -1? | -2; atomic mutation and event |
| Q05 | Intermediate | Why use an outbox? | Atomic durable intent and at-least-once relay |
| Q06 | Intermediate | How suppress duplicate projection events? | Processed ID and atomic projection update |
| Q07 | Intermediate | How serve a viral thread? | Subtree pages, caching and hot partition isolation |
| Q08 | Intermediate | How build home feeds? | Bounded merge, ranking, hydration and policy |
| Q09 | Advanced | How repair score drift? | Snapshot, watermark and replay |
| Q10 | Advanced | How enforce removal with stale caches? | Current authorization and invalidation |
| Q11 | Advanced | How recover a region? | Fencing, replication position and explicit RPO |
| Q12 | Advanced | How size projection capacity? | Arrival attempts, spare capacity and backlog drain |

Evaluate whether the learner separates authoritative state from derived views, identifies concurrency boundaries, quantifies capacity, explains recovery and respects current authorization. Ask for an alternative design and its trade-offs. Do not award credit for naming technologies without explaining their role.

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Community, voting, thread and moderation journeys |
| Scalability | 15 | Hot partitions, bounded reads and capacity calculations |
| Reliability | 15 | Durable outbox, replay and regional recovery |
| Latency and performance | 10 | Candidate caching, pagination and SLOs |
| Data design and consistency | 15 | Vote uniqueness, delta correctness and policy versions |
| Security | 10 | Current authorization, scoped roles and safe rendering |
| Cost efficiency | 10 | Transparent partial cost model |
| Trade-off justification | 10 | Community merge, projection and replication alternatives |
| Observability and operations | 5 | Metrics, alerts and repair drills |
| **Total** | **100** | |

Score each dimension from 0 to 4: 0 missing or incorrect; 1 mentioned; 2 partially explained; 3 correct and justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(score / 4 × weight). For example, scores of 3 in every dimension yield 75/100. This is a rubric demonstration, not a measured architecture result. Reviewers should attach evidence and comments; runtime benchmarks and security review remain necessary.
