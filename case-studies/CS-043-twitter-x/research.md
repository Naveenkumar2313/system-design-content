# CS-043 — Design Twitter/X

> **Content status:** Educational reference design. This document proposes a Twitter/X-like microblogging platform supporting public and protected posts, asymmetric following, timelines, replies, reposts, search and trends; it does not claim to describe X’s private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 43 in Category C: Social Media. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-043 |
| System name | Twitter/X |
| Real-world reference | Twitter/X (product inspiration) |
| Category | Social Media |
| Category number | C |
| Case number | 43 |
| Difficulty | Advanced (proposed) |
| Short description | Real-time microblogging and personalized public conversation |
| Primary users | Readers, authors, moderators, operators |
| Key concepts | Directed social graph, hybrid fan-out, ranking, search, trends, outbox, CDN |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

Support short text posts, images, directed follows, protected accounts, replies, reposts, likes, following and ranked home timelines, search and public hashtag trends. Exclude direct messages, advertising, live audio/video, subscriptions and model training. A configurable text limit is a design choice, not a claim about current X subscription tiers. All numerical targets are proposed. Public product behavior and generic protocol documentation motivate the design; neither establishes private infrastructure.

---

## 01 — Story

A student follows a university account without requiring the university to follow back. The university posts an announcement; followers see it in their following timeline. A reader replies, another reposts it, and a third searches its hashtag. A popular news account publishes simultaneously, creating a much larger audience than an ordinary author. The platform must accept both posts without making publication wait for millions of timeline writes.

A reader who disconnects during a live update can recover by requesting a fresh timeline. A protected author approves a follower before that follower can see protected posts. If the author revokes access, cached candidate IDs must not grant access. A repost references the original rather than copying its visibility rights. Deleting the original makes dependent references unavailable even while background cleanup is pending.

The learning goal is to distinguish authoritative content from derived timelines, search indexes, trends and engagement counters. A fast timeline is useful only when it respects current authorization. A trending hashtag is an aggregate signal, not proof of truth or endorsement.

| Actor | Journey | Success condition |
|---|---|---|
| Author | Publish and delete a post | Durable acceptance and effective deletion |
| Reader | Follow and browse | Authorized, paginated timeline |
| Participant | Reply, like or repost | Idempotent interaction and correct references |
| Moderator | Review reports | Auditable policy decision |
| Operator | Recover a failed consumer | No lost committed event intent |

---

## 02 — Requirements

| ID | Functional requirement | Priority |
|---|---|---|
| FR01 | Authenticate and manage account profile | Must |
| FR02 | Follow, unfollow, approve protected follows, block | Must |
| FR03 | Create text/image posts and delete owned posts | Must |
| FR04 | Read author, following and ranked home timelines | Must |
| FR05 | Reply, like, unlike and repost with stable IDs | Must |
| FR06 | Search authorized posts and hashtags | Must |
| FR07 | Aggregate public hashtag trends by time window | Should |
| FR08 | Report content and apply moderation decisions | Must |
| FR09 | Send best-effort live refresh hints | Should |

| ID | Non-functional requirement | Proposed target |
|---|---|---|
| NFR01 | Timeline API availability | 99.95% monthly |
| NFR02 | Timeline latency | p95 below 250 ms under healthy load |
| NFR03 | Durable post acceptance | p95 below 300 ms excluding media upload |
| NFR04 | Ordinary-author fan-out | p95 below 5 seconds at healthy capacity |
| NFR05 | Search freshness | p95 below 15 seconds at healthy capacity |
| NFR06 | Durability | No acknowledged post lost on one replica failure |
| NFR07 | Privacy | Deny content when current authorization cannot be established |

Measure availability using eligible requests and document exclusions; a 30-day month at 99.95% permits 21.6 minutes of unavailability under a time-based interpretation. Request-based SLOs need a separate denominator. Latency targets exclude client network and media upload but include service dependencies. Search freshness measures time from commit to searchable visibility, not request latency. A successful post response does not promise immediate appearance in every follower timeline. A privacy change is effective after authoritative policy commit; stale caches must not override it. Public trends exclude protected and deleted content according to the aggregation policy. No global total ordering is required.

---

## 03 — Scale

### Workload model

| Input | Assumption |
|---|---:|
| Daily active accounts | 40 million |
| Timeline requests/day | 400 million |
| Original posts/day | 8 million |
| Replies/day | 12 million |
| Reposts/day | 16 million |
| Likes/day | 80 million |
| Peak multiplier | 5 |
| Ordinary share of distributable posts/reposts | 90% |
| Eligible followers per ordinary distribution | 150 |
| Feed reference size | 64 bytes |
| Media share of original posts | 20% |
| Mean media object size | 500 KB |

Replies are stored and indexed but excluded from the home fan-out model; they are retrieved in conversation views. Original posts and reposts total 24 million distributable events/day. These are synthetic workload assumptions, not public company metrics.

| Calculation | Result |
|---|---:|
| Timeline average = 400M / 86400 | 4629.63/s |
| Timeline peak, rounded up | 23,149/s |
| Distribution peak = ceil(24M / 86400 × 5) | 1,389/s |
| Materialized references/day = 24M × 0.9 × 150 | 3.24 billion |
| Mean-derived peak unique fan-out = 3.24B / 86400 × 5 | 187,500/s |
| Simulation unique jobs = floor(1389 × 0.9 × 150) | 187,515/s |
| Simulation duplicate attempts at 10% | 18,751/s |
| Total simulated attempts | 206,266/s |
| Raw feed references/day | 207.36 GB |
| Seven-day feed references, three copies | 4,354.56 GB |
| Raw media/day = 8M × 0.2 × 500 KB | 800 GB |
| Annual media, three copies | 876 TB |

Decimal units are used. The simulation uses rounded event input, so its peak differs slightly from the aggregate daily estimate. At 100 candidates per timeline request, the peak candidate inspection rate is 2,314,900/s. With a 90% cache hit assumption, 231,490 inspections miss. These are logical lookups, not necessarily individual database calls; batch hydration and cache multi-get reduce network overhead.

Assuming 1 KB per original or reply, 20 million content records require 20 GB/day before indexes, versions and replication. Reposts and likes have separate compact relationship records and are not included in that figure. Media bandwidth depends on views and cache hit ratio, not upload volume alone. The retention window for materialized feeds is seven days; older content can be retrieved from author timelines. Real distributions are skewed: an average of 150 followers cannot describe celebrity accounts. The high-follower path therefore needs separate capacity tests.

---

## 04 — Naive Architecture

![V1 naive architecture](architecture.png)

A single application accepts posts, updates follows, queries a relational database and builds timelines on demand. Media is kept in the same storage boundary. A timeline query joins follow edges with recent posts, sorts by time and returns a page. This is a reasonable prototype when the graph is small and queries are indexed.

Use a unique directed edge `(follower_id, followee_id)` and an index on `(author_id, created_at, post_id)`. The application checks visibility before returning content. A transaction can atomically insert a post and its local metadata. Avoid introducing a broker until the synchronous design has a measurable bottleneck.

The weakness is repeated work: each reader reconstructs overlapping timelines. A user following thousands of accounts generates expensive queries, and a popular post can concentrate traffic on a single database. A process failure interrupts both publishing and reading. Media transfers compete with metadata requests. Search and trend aggregation add scans to the same storage engine. This architecture teaches the baseline before introducing distributed failure modes.

---

## 05 — Problems

| Bottleneck | Consequence | Evidence to collect |
|---|---|---|
| Read-time joins | Slow home timeline | Query plans, scanned rows, p95 latency |
| Synchronous fan-out | Celebrity post blocks publish | Recipient count, request duration |
| Hot post counters | Write contention | Lock waits, partition skew |
| Duplicate events | Duplicate candidates | Unique-key conflict rate |
| Stale policy cache | Unauthorized content exposure | Revocation tests |
| Search scans | Interference with post writes | Database CPU and I/O |
| Single failure domain | Broad outage | Recovery drills |

A pure write-fan-out design is not sufficient either. A hypothetical author with 10 million eligible followers would create 640 MB of raw references for one post, before replication and indexing. Even at 240,000 writes/s, that one post consumes over 41 seconds of the entire nominal fleet if no other work competes. The system must avoid treating this as ordinary traffic.

Engagement counters are another distinct workload. Repeated likes on one popular post should not lock the authoritative post row for every update. Store unique user/post relationships and aggregate counters asynchronously. A displayed count can lag while the viewer's own like state remains correct. Search results and trends must not become alternative paths around privacy checks. A deleted post may remain in an index until cleanup, but retrieval must deny it immediately after effective deletion.

---

## 06 — Architecture Evolution

### V2 — Replicated APIs and cache

![V2 replicated architecture](architecture-v2.png)

Introduce a health-aware load balancer, stateless API replicas, replicated metadata storage, cache and object storage/CDN. Separate media uploads from post creation. Cache author timelines and post metadata, but enforce authorization before returning cached content. Replica lag is visible; use the authoritative writer or a version-aware read for read-your-write behavior. This version still assembles home timelines on read.

### V3 — Durable asynchronous fan-out

![V3 asynchronous architecture](architecture-v3.png)

Commit a post and outbox event in one transaction. A relay publishes the event to a durable broker; fan-out workers paginate eligible followers and insert candidate references into recipient timeline partitions. A unique `(recipient_id, distribution_id)` key makes repeated delivery harmless. Publishing no longer waits for the full audience. A separate index consumer builds search documents. Queue age becomes a primary freshness metric.

### V4 — Hybrid timelines and ranking

![V4 hybrid architecture](architecture-evolved.png)

Ordinary authors use write fan-out. High-follower or high-frequency authors use read-time merging of recent author streams. A feed service merges both candidate sources, deduplicates distribution IDs, checks current policy and ranks eligible candidates. Following mode orders by timestamp and stable ID; ranked mode uses bounded candidate retrieval and a deterministic fallback. Search and trends are independent projections. A policy service handles protected follows, blocks, deletion and moderation decisions. A high-follower threshold is tunable using active audience, posting rate, queue pressure and read demand, not a fixed universal number.

### V5 — Regional ownership

![V5 regional architecture](architecture-global.png)

Regional edges terminate client connections and route mutations to the account or object owner region. Replicated authoritative data supports recovery; derived timelines can be rebuilt from durable events. A failover coordinator grants a new ownership epoch only after fencing the old writer. Policy checks must consult sufficiently current authoritative state; during partitions, deny restricted reads if that state is unavailable. Public media can be served through a CDN, while protected media requires authorization at access time. Cross-region event replication can lag, so the design does not promise zero regional RPO unless synchronous cross-region durability is explicitly chosen and tested.

---

## 07 — Components

| Component | Responsibility | ID |
|---|---|---|
| Load balancer | Health-aware request routing | CMP-001 |
| API gateway | Identity, quotas, routing | TBD |
| Graph service | Directed follows, approval, blocks | TBD |
| Post service | Authoritative content and deletion | TBD |
| Media service | Upload validation and access | TBD |
| Outbox and broker | Durable event propagation | TBD |
| Fan-out workers | Paginated idempotent distribution | TBD |
| Timeline store | Recipient candidate references | TBD |
| Feed service and ranker | Merge, authorize, order, paginate | TBD |
| Engagement service | Unique likes and aggregate counts | TBD |
| Search and trends | Authorized search and public aggregates | TBD |
| Policy service | Visibility and moderation decisions | TBD |

### Data model

| Entity | Key and important fields |
|---|---|
| Account | account_id, protected, policy_version |
| Follow | follower_id, followee_id, state, version |
| Block | blocker_id, blocked_id, version |
| Post | post_id, author_id, body, media_ids, parent_id, root_id, created_at, deleted |
| Distribution | distribution_id, actor_id, original_post_id, kind, created_at |
| TimelineCandidate | recipient_id, distribution_id, sort_key |
| Like | post_id, actor_id, created_at |
| Outbox | event_id, aggregate_id, version, payload_ref |
| TrendBucket | region, hashtag, window_start, eligible_count |

Store outgoing and incoming graph indexes; update the authoritative edge first and reconcile reverse projections. A protected follow becomes active only after approval. Block checks override follow edges. Post IDs are globally unique using a coordinated ID generator or random identifiers; ordering uses timestamp plus ID, not an assumption of perfectly synchronized clocks. Replies retain parent and root references; a deleted parent may be represented by a tombstone without revealing its text. Reposts reference the original and have their own distribution ID. The viewer's access must satisfy both distribution and original content rules.

Use a relational or transactional key-value store for uniqueness and outbox commits. A wide-column or key-value timeline store can serve ordered recipient ranges. Object storage holds immutable media; a search engine stores derived inverted indexes. Technology choices are examples, not requirements. The authoritative write boundary must support the stated transaction guarantees. Keep cross-shard transactions off the common path by colocating post and outbox records, and use versioned events for downstream projections.

---

## 08 — Data Flow

See [data-flow.md](data-flow.md) for sequence diagrams and contracts.

### Publish and distribute

1. Client uploads media to a scoped staging location; the media service validates type, size and ownership before marking it ready.
2. POST /posts authenticates the author, checks limits and validates media references. An idempotency key is scoped to author and operation; reuse with a different body returns a conflict.
3. Post and outbox event commit together. Return 201 with post ID after durable commit. The author can read the authoritative post even before fan-out completes.
4. Relay publishes the event at least once. The fan-out consumer chooses ordinary or high-audience routing and checkpoints paginated work. Unique candidate keys prevent duplicate insertion.
5. Search consumer indexes eligible content; trend consumer counts eligible public hashtag events. Consumers ignore obsolete versions and process deletion events.

### Timeline retrieval

GET /timeline?mode=following&cursor=... retrieves a bounded page of materialized candidates and recent high-audience streams. Merge by stable distribution ID. Batch-fetch post metadata and check current policy, including original post visibility for reposts. Rank only authorized candidates. Following mode uses descending `(created_at, distribution_id)`; ranked mode uses a short-lived candidate snapshot or a stable ranking cursor. Bind cursors to viewer and mode. A cursor is not an authorization token. If a snapshot expires, restart pagination and allow client deduplication.

### Interactions and revocation

PUT /posts/{id}/like inserts a unique actor/post edge; DELETE removes it idempotently. Aggregate counts are updated asynchronously from committed changes. Reply creation checks access to the parent and stores its own post. Repost creation checks eligibility and references the original. Deletion or block commits authoritative policy state before acknowledgement; subsequent reads deny access even if old candidate rows remain. Cleanup events remove derived references, search documents and cached content. Previously downloaded public content cannot be recalled from third-party devices.

### Live updates

A gateway may send a lightweight refresh hint after a committed change. It does not carry protected post text. A disconnected client retrieves a fresh authorized timeline; lost hints do not imply lost posts. Rate-limit hints and coalesce bursts to avoid excessive refresh requests.

---

## 09 — Failure Scenarios

| Failure | Recovery and invariant |
|---|---|
| API crashes after commit | Retry same idempotency key returns original post |
| Broker unavailable | Durable outbox retains intent; alert on age |
| Worker crashes after candidate insert | Replay hits unique key; checkpoint safely |
| Cache outage | Bounded origin fallback; shed optional ranking work |
| Ranker unavailable | Chronological authorized candidates |
| Search outage | Publishing and timelines continue; replay index events |
| Policy unavailable | Fail closed for content without established current access |
| Trend consumer lag | Mark trends stale; do not block publishing |
| Regional writer loss | Fence old epoch, promote eligible replica, replay events |

A worker must acknowledge a broker message only after durable completion or durable checkpointing of remaining work. If a batch contains 1,000 followers and the worker stops after 600 inserts, replaying the batch is safe because the first 600 keys already exist. Checkpoints must not advance past uncommitted work. A broker outage can accumulate outbox rows; storage limits require admission control before durability is threatened.

At the simulation default, total attempts are 206,266/s and capacity is 240,000/s. A 30-second complete worker outage creates 6,187,980 queued attempts. With arrivals unchanged, spare capacity is 33,734/s and ideal recovery takes ceil(6,187,980 / 33,734) = 184 seconds. This ignores broker limits, retries beyond modeled duplicates and partition skew. Recovery should be measured by oldest eligible job age, not only total depth. A cache failure may require limiting candidate hydration and rejecting excess requests rather than overloading authoritative storage. Privacy checks must never be disabled as a recovery shortcut.

---

## 10 — Scaling

Partition timeline rows by recipient hash and time bucket, with a bounded retention window. Partition author streams by author and time. The graph's incoming edge list may need subpartitions for popular accounts; enumerate pages without loading the full audience into memory. A checkpoint identifies the event, graph page and progress. Graph changes during enumeration are acceptable for derived candidates because current access is checked at retrieval; a newly approved follower may need a bounded backfill or read-time merge.

At 2,000 attempts/s per worker, ceil(206,266/2,000) = 104 workers is the theoretical minimum. Provision 120 for 240,000/s nominal capacity. Losing 17 workers leaves 206,000/s, slightly below demand; losing 16 leaves 208,000/s. These are idealized homogeneous worker assumptions, not measured throughput. Scale by queue age, partition utilization and actual storage capacity. Large campaigns or hot authors should not monopolize ordinary queues; use fair scheduling and bounded per-author concurrency.

For ranking, retrieve a bounded candidate pool, filter visibility, then score using recency, viewer interests and interaction signals. Do not equate engagement with quality; apply moderation and user controls independently. A chronological fallback avoids dependence on ranking infrastructure. Search uses time-partitioned inverted indexes and bounded queries. Trends aggregate normalized hashtags in short windows; compare recent activity with a historical baseline and suppress low-support or abusive signals. Exact global counts are unnecessary for trends, but deduplication and deletion policy matter.

Media uses direct uploads, asynchronous processing and CDN caching. Keep protected objects behind authorization; short-lived signed URLs alone leave a revocation window, so strict revocation requires an access gateway or equivalent current-policy enforcement. Regional read replicas improve latency but cannot override current policy. Load test skewed follower distributions, reconnect bursts, hot hashtags and storage compaction, not just uniform traffic.

---

## 11 — Trade-offs

| Choice | Benefit | Cost / mitigation |
|---|---|---|
| Write fan-out | Fast ordinary timeline reads | Storage amplification; bound retention |
| Read fan-out | Avoid celebrity write explosion | Merge cost; cache author streams |
| Hybrid | Balances both | Routing complexity; measure threshold |
| Strong policy reads | Prevent stale access | Dependency latency; fail closed |
| Async engagement counts | Lower contention | Temporary count lag |
| Ranked timeline | Relevance | Compute and pagination complexity |
| Chronological timeline | Predictability | Less personalization |
| Regional ownership | Clear mutation authority | Remote write latency |

Choose hybrid fan-out because the follower distribution is highly skewed. A threshold should be based on expected active readers and posting frequency, not just follower count. If an author has many inactive followers, copying every post is wasteful; if a small audience reads constantly, materialization is attractive. Changing routing must not produce duplicate results: merge using stable distribution IDs and retain both sources during transition until the old candidates expire.

Strong consistency is reserved for identity, access policy and unique mutations. Derived search, trends and aggregate counts can converge asynchronously. This separation keeps the publishing path short without weakening access control. A user should see their own successful like immediately from the authoritative edge even if the displayed total lags. Ranking snapshots improve pagination stability but consume memory and may become stale; recheck policy for every page. The design favors bounded degradation over an all-or-nothing service outage.

---

## 12 — Cost

### Illustrative monthly partial model

| Item | Calculation | USD/month |
|---|---|---:|
| Fan-out workers | 120 × $100 | 12,000 |
| Feed reference storage | 4,354.56 GB × $0.10 | 435.46 |
| Year-end replicated media storage | 876,000 GB × $0.02 | 17,520 |
| API and cache allowance | Assumed budget | 8,000 |
| Search and trends allowance | Assumed budget | 5,000 |
| CDN egress example | 300,000 GB × $0.05 | 15,000 |
| Partial total | Sum | 57,955.46 |

All unit prices are hypothetical, not vendor quotes. The media line is an end-of-year run rate under one-year retention, not the average first-year monthly bill. Feed storage covers references only; indexes, compaction, backups and metadata add overhead. The CDN example assumes 300 TB monthly billable egress independently of upload volume; actual delivery depends on view counts, object sizes, geography and caching. The API and search allowances are placeholders, not capacity-derived quotes.

If the materialized retention window doubles to 14 days, raw reference storage and its modeled cost double, assuming unchanged traffic and replication. Increasing the high-audience share reduces write fan-out but may increase read-time merge and cache costs. Evaluate cost per thousand timeline requests and per million successful candidate writes. Measure actual CPU, memory, storage I/O and network use before selecting instances. Include moderation operations, observability, disaster recovery, taxes and cross-region replication in a real budget. This partial model is useful for comparing alternatives, not estimating X's spending.

---

## 13 — Security

Authenticate users and services, enforce scoped tokens and rate limits, and authorize every object access. Directed follow relationships do not automatically confer mutual access. Protected content requires an approved follower or the author; blocks and moderation restrictions override that rule. Search, replies, reposts and media must apply the same policy as timelines. Use tenant or account identity from verified credentials, never a caller-supplied viewer ID alone.

Use TLS, encryption at rest, managed secrets and least-privilege service roles. Validate text, links and media; sanitize rendering to prevent script injection. Limit upload sizes and validate content types independently of file extensions. Protect against automated spam and coordinated manipulation with quotas, anomaly detection, reporting and human review. Avoid publishing private information in trend aggregates; exclude protected content and apply minimum support thresholds. Provide clear reporting and appeal paths for moderation decisions.

Deletion removes authoritative visibility first, then propagates tombstones to projections. Retention and backup expiration need documented policies; do not promise instantaneous physical deletion from every backup. Audit sensitive administrative actions without logging private post bodies or credentials. Test blocked-user access through direct URLs, stale cursors, search results and cached media. For restricted content, a policy outage must not silently turn into public access. Publicly copied content outside the service cannot be reliably recalled.

---

## 14 — Observability

| Metric | Interpretation |
|---|---|
| Post acceptance p95 and error rate | Authoritative write health |
| Oldest outbox and fan-out age | Distribution freshness |
| Duplicate suppression rate | Replay and retry behavior |
| Timeline p95 by mode | User-facing read performance |
| Candidate hydration miss rate | Cache and storage pressure |
| Policy denial and dependency errors | Access enforcement and availability |
| Search indexing lag | Projection freshness |
| Trend window lag | Aggregate freshness |
| Replica lag and ownership epoch | Recovery readiness |

Trace a synthetic post using event ID, distribution ID and redacted account identifiers. Correlate API commit, relay publication, fan-out completion and search indexing. Avoid raw content, tokens and unbounded account labels in metrics. Alert when oldest eligible job age remains above five seconds, when error budgets burn rapidly, or when replication lag exceeds the documented recovery objective. These are proposed alert conditions requiring tuning.

A queue can be large yet healthy during a planned burst if it drains quickly; age and growth rate reveal whether the system is falling behind. Track per-partition skew to identify hot authors. Use synthetic protected accounts to test that unauthorized search and timeline requests fail. During incidents, disable optional ranking or trend refresh before compromising authoritative writes or access checks. Document runbooks, rollback criteria and ownership of each alert.

---

## 15 — Simulation

See [simulation-spec.md](simulation-spec.md) for the deterministic one-second model, controls and acceptance checks. The simulation represents ordinary fan-out, high-audience read merging, duplicate attempts, broker outages, cache pressure and policy/ranking degradation. It is not a real distributed deployment.

At default inputs, 1,389 distributable events/s produce 187,515 unique jobs and 18,751 duplicates. The 120-worker fleet processes up to 240,000 attempts/s. The baseline backlog is zero and spare capacity is 33,734/s. At 23,149 timeline reads/s and 100 candidates/read, there are 2,314,900 candidate inspections. A 90% cache hit ratio gives 231,490 misses; a 5% policy denial gives 115,745 denied candidates. These counts do not imply page size or measured latency.

Learners compare pure write fan-out against hybrid routing, stop workers, restore the broker, disable the cache and switch ranking to chronological fallback. The simulation deliberately fails closed when policy is unavailable. It counts high-audience events separately but does not simulate individual follower graphs or ranking scores. Queue conservation and duplicate suppression are explicit acceptance checks. The interface should show assumptions beside controls and explain why the same throughput can produce different queue ages under bursty traffic.

---

## 16 — Design Challenge

A breaking-news author with ten million eligible followers publishes while ordinary traffic is at peak. The ranker fails and fan-out workers are unavailable for 30 seconds. Design a response that preserves durable publishing, protects ordinary timelines and prevents unauthorized content from appearing.

Deliver a diagram and explain the authoritative write boundary, high-audience routing, chronological fallback, policy enforcement, recovery capacity and queue-age monitoring. Calculate the 6,187,980-attempt backlog and ideal 184-second drain under default simulation assumptions. Explain why forcing the celebrity post into ordinary fan-out adds ten million unique jobs and worsens recovery. Discuss how a protected author or deleted original affects repost visibility.

A strong answer distinguishes committed posts from derived candidates, does not claim exactly-once broker delivery, and states which features may degrade. It also describes a load test with skewed follower counts and a privacy regression test. Evaluate the design against the rubric below rather than rewarding the number of services alone.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer should cover |
|---|---|---|---|
| Q01 | Beginner | What makes following asymmetric? | Directed edge, approval for protected accounts |
| Q02 | Beginner | What is a timeline candidate? | Derived reference, not authoritative content |
| Q03 | Beginner | Why separate media storage? | Large objects, CDN, validation |
| Q04 | Intermediate | Why use hybrid fan-out? | Skewed audiences, read/write trade-off |
| Q05 | Intermediate | How do retries avoid duplicate rows? | Outbox, unique keys, checkpoints |
| Q06 | Intermediate | How do reposts respect deletion? | Original reference, current policy |
| Q07 | Intermediate | How do you paginate a ranked feed? | Snapshot or stable cursor, reauthorization |
| Q08 | Intermediate | How do likes scale? | Unique edges, asynchronous aggregates |
| Q09 | Advanced | How do you recover a worker outage? | Backlog, spare capacity, queue age |
| Q10 | Advanced | How do you protect search and trends? | Policy checks, public aggregates, deletion |
| Q11 | Advanced | How does regional failover work? | Ownership epochs, fencing, replication RPO |
| Q12 | Advanced | How do you estimate costs? | Explicit assumptions, storage, egress, sensitivity |

Follow-up evaluation: clarify workload assumptions, justify technology choices, distinguish strong and eventual consistency, quantify failure recovery, and avoid unsupported claims about private company architecture.

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | User journeys and constraints |
| Scalability | 15 | Fan-out, skew and capacity |
| Reliability | 15 | Outbox, replay and recovery |
| Latency and performance | 10 | Bounded candidate retrieval and cache |
| Data design and consistency | 15 | Unique edges, policy and projections |
| Security | 10 | Access control and abuse prevention |
| Cost efficiency | 10 | Transparent partial cost model |
| Trade-off justification | 10 | Hybrid routing and degradation |
| Observability and operations | 5 | Metrics, alerts and runbooks |
| **Total** | **100** | |

Score each dimension from 0 to 4: 0 missing or incorrect; 1 mentioned; 2 partially explained; 3 correct and justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(score / 4 × weight). For example, a score of 3 on scalability contributes 11.25 points. No production benchmark or reviewer score is asserted. A reviewer should record evidence and gaps, particularly load tests, privacy revocation tests and regional recovery drills.
