# CS-050 — Design Social Media Feed

> **Content status:** Educational reference design. This document proposes a generic social media feed service; it does not claim to describe any vendor's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 50 in Category C: Social Media. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-050 |
| System name | Social Media Feed |
| Real-world reference | Generic following timelines and home feeds |
| Category | Social Media |
| Category number | C |
| Case number | 50 |
| Difficulty | Advanced (proposed) |
| Short description | Assemble authorized posts from followed accounts into a paginated timeline at scale. |
| Primary users | Readers, authors, moderators, operators |
| Key concepts | Hybrid fan-out, event delivery, caching, cursor pagination, partitioning, consistency |
| Related component IDs | CMP-001 (Load Balancer); others pending catalogue mapping |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-11 |

### Scope and assumptions

The core service owns feed references, not original media or the social graph. A chronological following feed is the correctness baseline. A lightweight ranking interface is optional; model training and feature engineering belong to CS-051. Private messages, advertisements and live video are excluded. Public posts and approved follower-only posts are supported. All examples use synthetic accounts and decimal storage units. A single region is the starting point; global deployment is an evolution, not a requirement for the prototype.

## 01 — Story

A reader follows several authors and expects a useful timeline without opening every profile individually. When an author publishes, the post should become discoverable promptly. The reader can scroll without seeing repeated entries, refresh for newer posts and hide unwanted content. The system must continue to respect blocks, unfollows and deletions even if a cached timeline is old.

Consider reader R following authors A and B. A publishes P1, then B publishes P2. A chronological feed returns P2 before P1. If B has millions of followers, copying P2 into every inbox before acknowledging publication would be expensive. Instead the reader's feed can combine materialized references for ordinary authors with recent posts fetched from high-fan-out authors. Both paths converge on a common authorization and deduplication stage.

The author receives confirmation after durable publication, not after all followers receive a reference. A moderator may remove P1 later; stale references can remain temporarily but must not grant access. An operator monitors the delay between publication and discoverability, rather than confusing successful API responses with successful fan-out.

## 02 — Requirements

| ID | Functional requirement |
|---|---|
| FR1 | Publish a post through the authoritative post service. |
| FR2 | Read a chronological following feed. |
| FR3 | Materialize eligible ordinary-author references asynchronously. |
| FR4 | Retrieve high-fan-out author posts on read. |
| FR5 | Merge and deduplicate candidates. |
| FR6 | Return opaque continuation cursors. |
| FR7 | Respect follow, block and visibility policies. |
| FR8 | Remove deleted or moderated posts from responses. |
| FR9 | Support refresh and read-your-own-post overlay. |
| FR10 | Rebuild derived timelines from authoritative sources. |

| ID | Non-functional requirement (proposed target) |
|---|---|
| NFR1 | Feed API p95 latency below 250 ms under planned load. |
| NFR2 | Publication API p95 below 300 ms excluding media upload. |
| NFR3 | 99.9% monthly feed API availability. |
| NFR4 | Ordinary fan-out freshness p95 below 10 seconds in steady state. |
| NFR5 | No unauthorized items in returned pages. |
| NFR6 | Duplicate event delivery has no duplicate logical effect. |
| NFR7 | Page size capped at 50, default 20. |
| NFR8 | Regional recovery target RTO 15 minutes, RPO 60 seconds for replicated authoritative data. |

Availability and latency are measured separately. A fast empty response during a dependency outage is not necessarily a successful feed response. Freshness targets exclude explicitly declared disaster recovery periods, but these periods must still be reported. Privacy is an invariant rather than a percentile target.

## 03 — Scale

| Input | Assumption |
|---|---:|
| Daily active readers | 20 million |
| Feed requests per reader per day | 10 |
| Posts per day | 4 million |
| Ordinary-author share of posts | 90% |
| Mean eligible recipients per ordinary post | 200 |
| Peak multiplier | 5 |
| Retry overhead | 10% of unique jobs |
| Feed reference size | 64 bytes |
| Reference retention | 7 days |
| Replication factor | 3 |

There are 200 million feed requests/day, or 2,315 average requests/s and 11,575 peak requests/s after rounding up. Publication averages 46.30/s and peaks at 232/s. The materialized path creates 4,000,000 × 0.9 × 200 = 720 million references/day. Average reference arrival is 8,333.33/s; peak unique arrival rounded up is 41,667/s. With 10% retry overhead rounded up, peak attempts are 45,834/s. Fifty workers at 1,200 normalized attempts/s provide 60,000/s, leaving 14,166/s spare. These are logical recipient operations, not broker message counts: batching changes transport overhead but not logical work.

Daily reference storage is 46.08 GB; seven days replicated three times is 967.68 GB. This excludes indexes, compaction overhead and backups. A 20-item page with 1 KB of hydrated metadata per item transfers roughly 4 TB/day of API response bodies, excluding protocol overhead and media. At five times average, that is about 1.85 Gbps. Media is served separately by a CDN and must not be counted as feed reference storage.

The average follower count is insufficient for capacity planning: a small set of authors can dominate write amplification. Measure the distribution of eligible active followers, posting rate, reader activity and candidate fetch costs. The 90% assumption is a workload split, not a universal celebrity threshold. Peak estimates assume correlated peaks for simplicity; production sizing should use observed time series and per-shard distributions.

## 04 — Naive Architecture

![V1](architecture.png)

Start with one API and a relational database containing posts, follows and blocks. A feed query joins the reader's followed authors with posts, applies visibility rules and sorts by publication time and post ID. Index posts on `(author_id, created_at, post_id)` and follows on `(reader_id, author_id)`. A bounded query returns the newest twenty eligible items. This architecture is easy to test because a single database can evaluate the graph and post state within one consistent transaction.

Use keyset pagination rather than offset pagination even in the prototype. A cursor containing the last returned timestamp and ID allows a strict less-than tuple predicate for descending order. Offset pagination becomes increasingly expensive and can skip or repeat entries when new posts arrive. The first implementation should include authorization tests before introducing caches; these tests become regression tests for later versions.

## 05 — Problems

Read-time joins become expensive for readers following many active authors. A single database must handle publication writes, graph updates and timeline reads simultaneously. A popular author creates concentrated read traffic, while a highly active reader creates a large merge workload. Unbounded queries can exhaust connection pools and increase tail latency for unrelated readers.

A naive materialization alternative copies every post into every follower inbox synchronously. It shifts the bottleneck to publication and creates large bursts for popular authors. It also creates derived copies that must be invalidated when a post becomes private. Neither approach alone handles a skewed social graph well.

Caching entire hydrated responses introduces another problem: a cached body may contain a post that has since been deleted or restricted. Cache references instead and recheck current policy before hydration. A cache miss must not trigger unlimited parallel database requests; use bounded concurrency, request coalescing and admission control. A queue backlog can make feeds stale even when API latency remains excellent, so freshness needs its own monitoring.

## 06 — Architecture Evolution

### V2 — Replicated read path

![V2](architecture-v2.png)

Introduce a load balancer, stateless API replicas, read replicas and a cache for recent author references. Keep writes on the authoritative primary. Read replicas may lag; do not use a stale replica as the sole authority for revocations. Cache author timelines with bounded TTL and versioned invalidation. This reduces repeated queries but still requires merging followed-author streams at read time.

### V3 — Asynchronous materialization

![V3](architecture-v3.png)

Commit each post and its outbox record atomically. A relay publishes the event to a durable broker; fan-out workers enumerate eligible followers in bounded pages and insert references into recipient timelines. The unique key `(reader_id, post_id)` makes repeated delivery harmless. Checkpoint enumeration only after the corresponding batch is durable. A crash between insertion and checkpoint causes replay, not loss. The author receives a response after the transaction commits.

### V4 — Hybrid feed

![V4](architecture-evolved.png)

A classifier chooses materialized or pull delivery based on expected work and recent activity. The read service retrieves materialized references and recent pull-author posts, merges by stable ordering, deduplicates and checks policy. It hydrates only authorized candidates. A ranking interface may reorder an explicitly bounded snapshot, but chronological ordering remains the fallback. A mode transition uses a versioned effective time and overlapping candidate windows; deduplication removes overlap while preventing gaps.

### V5 — Global deployment

![V5](architecture-global.png)

Assign authoritative writes to a home region for each author and graph owner. Replicate post events and derived references asynchronously to reader regions. Use ownership epochs and fencing to prevent simultaneous conflicting writers during failover. Derived timelines can be rebuilt; authoritative post and policy records require stronger durability. If a region cannot establish current authorization, exclude uncertain content rather than serving a stale private post. Regional lag is exposed as freshness degradation, not hidden behind a global availability average.

## 07 — Components

| Component | Responsibility | Storage / interface |
|---|---|---|
| Load balancer (CMP-001) | Route healthy API traffic | HTTP |
| Post service | Authoritative publication and deletion | Transactional database |
| Graph service | Follow and block state | Indexed adjacency lists |
| Policy service | Current visibility decision | Versioned authoritative policy |
| Outbox relay | Publish committed events | Durable outbox and broker |
| Fan-out workers | Enumerate recipients and upsert references | Partitioned queue |
| Timeline store | Recent references by reader | Ordered wide-column or key-value store |
| Author stream | Recent posts by author | Ordered index and cache |
| Feed assembler | Merge, filter, paginate and hydrate | Stateless API |
| Ranking interface | Optional bounded candidate ordering | Versioned scoring contract |
| Media service | Authorized media delivery | Object storage and CDN |

### Data model

`Post(post_id, author_id, created_at, visibility, status, version, media_id)` is authoritative. `Follow(reader_id, author_id, status, version)` and `Block(actor_id, target_id, version)` define relationship policy. `TimelineRef(reader_id, time_bucket, created_at, post_id, author_id, event_version)` is derived. The logical uniqueness key is reader plus post; a physical bucket must be deterministically derived from immutable publication time so retries cannot insert the same reference into different buckets. `Outbox(event_id, aggregate_id, version, payload, state)` records committed changes. `FanoutProgress(event_id, follower_cursor, state)` tracks resumable enumeration.

Partition timelines by reader and time bucket. Store a limited recent window and rebuild from author streams if needed. A large reader can span multiple buckets, but a page query should touch only a bounded number. Partition author streams by author and time; replicate hot immutable pages in cache. Store policy versions separately from feed references because visibility changes must not depend on completion of a large fan-out cleanup.

### API contracts

| Endpoint | Contract |
|---|---|
| POST /posts | Idempotency key; returns committed post ID |
| GET /feed?limit=20&cursor=... | Authorized items, next cursor, freshness status |
| GET /authors/{id}/posts | Bounded authorized author stream |
| DELETE /posts/{id} | Owner or moderator authorization; durable tombstone |
| POST /follows | Versioned relationship mutation |

Return 429 with retry guidance for rate limits, 503 for unavailable mandatory dependencies and 400 for invalid cursors. Do not return a raw storage offset or accept an arbitrary reader ID from the client as proof of identity. Idempotency keys are scoped to the authenticated author and operation, with a request hash to detect conflicting reuse.

## 08 — Data Flow

Publication begins with authentication and validation. The post service commits the post and outbox event together, then returns the post ID. The relay may publish twice if acknowledgement is lost; consumers use the stable event ID and reference key. Ordinary-author events enumerate followers and write references; pull-mode events update the author stream without generating a full follower inbox copy.

On read, the assembler validates the cursor and retrieves bounded candidate windows from the timeline store and pull-author streams. It merges using `(created_at, post_id)` descending, removes duplicates, batches policy checks and hydrates authorized items. If filtering leaves fewer than twenty items, it can scan additional candidates within a fixed budget. The continuation cursor advances past the last scanned candidate, not merely the last returned item, to avoid repeatedly scanning denied items. Do not advance past unexamined eligible candidates. A cursor contains a signed reader binding, snapshot upper bound, last scanned tuple, mode/version and expiry.

New posts after the snapshot upper bound appear on refresh, not mid-scroll. Late materialization of older posts may be missed in a live cursor session; this is a documented best-effort snapshot rather than a database-wide historical snapshot. A strict snapshot would require storing candidate membership or a versioned read view. Deletion and block decisions always override snapshot membership. The author's own newly committed post can be overlaid on refresh until the normal timeline catches up.

See `data-flow.md` for sequence diagrams and edge cases.

## 09 — Failure Scenarios

| Failure | Response | Recovery |
|---|---|---|
| API replica fails | Load balancer removes unhealthy instance | Replace replica |
| Broker unavailable | Committed outbox accumulates | Relay retries with backoff |
| Worker crash | Unacknowledged jobs replay | Idempotent upsert and checkpoint |
| Timeline store unavailable | Bounded authorized pull fallback or 503 | Rebuild derived references |
| Cache unavailable | Limited origin traffic, shed excess | Warm gradually |
| Policy service unavailable | Exclude uncertain items or fail request | Restore authority |
| Ranking unavailable | Chronological fallback | Restore ranking version |
| Region unavailable | Route to healthy region if safe | Fenced ownership transfer |

A 30-second complete worker outage at 45,834 attempts/s creates 1,375,020 attempt-equivalent backlog units. With normal traffic continuing and 14,166/s spare, ideal drain time is 97.06 seconds, rounded up to 98. This is a fluid approximation: retry scheduling, partition imbalance and storage limits may extend recovery. The broker must retain events beyond the expected outage and replay window. Poison events are quarantined with an alert and repair workflow rather than retried indefinitely.

For a deletion, commit the tombstone first, then invalidate caches and schedule reference cleanup. An older publication event arriving after deletion must not resurrect content. Compare aggregate versions or consult current authoritative state before materialization; the read policy check remains mandatory even if cleanup is delayed. A regional failover must preserve the same ordering rules and prevent stale ownership epochs from writing.

## 10 — Scaling

Scale API replicas by request rate, concurrency and tail latency. Scale workers by oldest event age and sustainable downstream write capacity, not queue length alone. Adding workers when the timeline database is saturated increases contention rather than throughput. Apply per-author and per-shard limits, batch writes and spread large follower enumerations over bounded tasks.

Choose delivery mode using an estimated cost comparison: materialization cost is eligible recipients times publication rate times reference write cost; pull cost is active reader fetches times candidate lookup cost. Include cache reuse, freshness and latency constraints. An author with many inactive followers may still be expensive to materialize, while a frequently read author benefits from a shared cached stream. Use hysteresis and a minimum residence time to avoid mode oscillation. Keep an overlap window during transitions and measure missing references against an authoritative sample.

For readers following thousands of authors, cap concurrent pull lookups and use a shared recent-author cache. A heap merge of k sorted streams costs approximately O(log k) per emitted candidate after initialization; candidate retrieval often dominates CPU. Limit k and total scanned candidates, and report partial results rather than allowing a single request to monopolize resources. A background refresh can precompute candidates for active readers without promising exact snapshot semantics.

## 11 — Trade-offs

| Decision | Benefit | Cost / mitigation |
|---|---|---|
| Fan-out on write | Fast common reads | Write amplification; use bounded active recipients |
| Fan-out on read | Avoid massive celebrity writes | Read amplification; cache author streams |
| Hybrid | Handles skew | Mode transition complexity; overlap and dedup |
| Reference-only cache | Lower stale-content exposure | Hydration cost; batch authorized lookups |
| Eventual timeline consistency | Fast publication | Freshness lag; own-post overlay |
| Keyset cursor | Stable traversal under new writes | Late arrivals may be missed; refresh |
| Home-region ownership | Simpler conflict policy | Cross-region latency; local derived reads |

A purely chronological feed is easier to explain and test than a learned ranking system. It is also a useful fallback when ranking is unavailable. If ranking is introduced, freeze a bounded candidate ordering for a cursor session or explicitly document reorder semantics. Do not mix a score-based cursor with a timestamp-based merge without defining how continuation works.

## 12 — Cost

Use a transparent hypothetical monthly model, not a vendor quotation. At 30 days, 200 million feed requests/day equals 6 billion requests. Assume API processing at $0.20 per million requests, reference writes at $0.50 per million logical writes, replicated reference storage at $0.10/GB-month, response transfer at $0.02/GB, and 50 normalized worker instances at $100/month. These rates are illustrative and may overlap in real managed services.

| Item | Monthly calculation | USD |
|---|---|---:|
| API requests | 6,000 × 0.20 | 1,200 |
| Reference writes | 21,600 × 0.50 | 10,800 |
| Reference storage | 967.68 × 0.10 | 96.77 |
| API response transfer | 120,000 × 0.02 | 2,400 |
| Worker compute | 50 × 100 | 5,000 |
| Partial total | Sum | 19,496.77 |

This excludes authoritative databases, broker, graph storage, caches, media CDN, replication transfer, observability, backups, taxes and personnel. It also excludes retry writes if deduplication occurs before billable storage operations; otherwise add them. A 10% increase in ordinary recipient count raises reference writes and retained reference storage by 10%, holding all other inputs fixed. Cost per thousand feed reads and cost per published post should be tracked separately because write amplification is not proportional to read traffic.

## 13 — Security

Authenticate requests and derive reader identity from verified credentials. Authorize every post at response time using current post status, visibility, follow approval and block policy. Never treat possession of a timeline reference or cursor as permission. Bind cursors to the reader and query mode, sign them and expire them. Use short-lived media grants and enforce visibility at the media delivery boundary; already downloaded copies cannot be recalled.

Protect internal service calls with scoped identities, encryption in transit and least privilege. Rate-limit publication, refresh and graph mutation operations independently. Validate text and media metadata, enforce payload limits and provide reporting and moderation workflows. Do not log private post bodies or raw access tokens. Audit privileged moderation actions and policy changes. A block or deletion must invalidate relevant policy caches; if freshness cannot be established, fail closed for affected content. Retention and deletion procedures must cover derived indexes, caches, backups and replay logs with documented exceptions and timelines.

## 14 — Observability

| Signal | Proposed alert / purpose |
|---|---|
| Feed p95 latency | Above 250 ms for 10 minutes |
| Feed success rate | Error-budget burn against 99.9% target |
| Fan-out oldest event age | Above 10 seconds sustained |
| Queue arrival and drain rates | Detect persistent overload |
| Outbox oldest pending age | Detect relay failure |
| Policy denial / unknown rate | Detect dependency degradation |
| Duplicate suppression count | Detect replay storms |
| Per-shard write latency | Detect hot partitions |
| Candidate scan-to-return ratio | Detect excessive filtering |
| Regional replication lag | Compare with recovery objectives |

Trace a publication using post ID, event ID and anonymized correlation IDs across outbox, broker and worker. Trace feed assembly by stage latency and candidate counts, not private content. Sample synthetic accounts with known expected posts to measure end-to-end freshness and verify absence after deletion. Track mode transition gaps and duplicate rates. A dashboard should separate authoritative publication availability from derived feed freshness and fallback use. Test alert routing and recovery runbooks through controlled failure exercises.

## 15 — Simulation

The simulation models logical recipient jobs, not a production broker or actual hardware. Default unique arrival is 41,667/s, retry overhead 10%, total attempts 45,834/s and capacity 60,000/s. Each one-second tick adds arrivals and drains up to capacity. During broker outage, arrivals accumulate in a durable outbox; after restoration the model releases the outbox at a bounded rate. During worker outage, capacity becomes zero. Track queue depth, outbox depth, oldest age approximation and processed attempts. A separate deterministic candidate fixture demonstrates deduplication, authorization and pagination; it does not infer privacy from queue metrics.

The UI should show the publication path and read path separately. Learners can change ordinary-author fraction, recipient count, traffic multiplier, retry rate and worker capacity to observe amplification. Display the cost of both fan-out modes without claiming a universal threshold. Use a synthetic fixture where one post appears in both streams, one is deleted and one is follower-only without approval. Only authorized unique items may appear. See `simulation-spec.md` for exact controls, equations and acceptance tests.

## 16 — Design Challenge

Design a feed for 20 million daily readers with a burst of posts from a high-fan-out author. Start with a single database, identify the first bottleneck, and evolve toward hybrid delivery. Provide a data model, publication and read sequence, capacity calculation, failure recovery plan and privacy invariant. Explain how to change an author's delivery mode without losing posts. Then simulate a 30-second worker outage and calculate recovery time. Finally, demonstrate cursor traversal with a concurrent publication and a deletion. Evaluate alternatives using the rubric below; do not award points merely for naming technologies.

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | What is a feed reference? | Pointer versus authoritative content |
| Q02 | Beginner | Why use keyset pagination? | Stable tuple ordering |
| Q03 | Beginner | What is fan-out? | Recipient amplification |
| Q04 | Intermediate | Why use an outbox? | Atomic commit and replay |
| Q05 | Intermediate | How are duplicate events handled? | Stable keys and idempotency |
| Q06 | Intermediate | How do celebrity posts enter a feed? | Pull path and merge |
| Q07 | Intermediate | What happens on deletion? | Tombstone and current policy |
| Q08 | Intermediate | How do you size workers? | Arrival, capacity, spare throughput |
| Q09 | Advanced | How do you switch delivery modes? | Versioned overlap and dedup |
| Q10 | Advanced | What does a cursor snapshot guarantee? | Upper bound, late arrivals, revocations |
| Q11 | Advanced | How does regional failover work? | Ownership fencing and replication |
| Q12 | Advanced | How do you measure cost and freshness? | Explicit assumptions and end-to-end signals |

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Publication and feed journeys |
| Scalability | 15 | Hybrid fan-out and capacity |
| Reliability | 15 | Outbox, replay, recovery |
| Latency and performance | 10 | Bounded merge and cache |
| Data design and consistency | 15 | Schema, cursors, versions |
| Security | 10 | Current authorization |
| Cost efficiency | 10 | Transparent cost model |
| Trade-off justification | 10 | Delivery alternatives |
| Observability and operations | 5 | Freshness and alerts |
| **Total** | **100** | |

Score each dimension from 0 (missing or incorrect), 1 (mentioned), 2 (partially explained), 3 (correct and justified), to 4 (detailed, measurable and handles edge cases). Weighted score = sum of (dimension score / 4 × weight). Record evidence and reviewer comments; no automatic score is asserted for this reference design.
