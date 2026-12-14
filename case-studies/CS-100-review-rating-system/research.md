# CS-100 — Design Review & Rating System

> **Content status:** Educational reference design. This document proposes a generic e-commerce review and rating service; it does not claim to describe any vendor's private production architecture. Numerical workload, performance and cost values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 100 in Category E: E-Commerce. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-100 |
| System name | Review & Rating System |
| Real-world reference | Amazon-style product reviews (product reference only) |
| Category | E-Commerce |
| Category number | E |
| Case number | 100 |
| Difficulty | Advanced (proposed) |
| Short description | Publish trustworthy product reviews and maintain correct rating summaries at scale. |
| Primary users | Shoppers, purchasers, moderators, support staff |
| Key concepts | Idempotency, verified purchases, moderation, versioned projections, reconciliation |
| Related component IDs | CMP-001 (Load Balancer); additional IDs pending catalogue mapping |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

Product-level reviews for ordinary merchandise, integer ratings from one to five, optional text, one review per account and product, and one helpful vote per account and review. The purchase service supplies verified purchase evidence. Seller ratings, media uploads and external review imports are excluded. A rating is counted only when its review is published. All examples use synthetic accounts and products.
## 01 — Story

A shopper buys a desk lamp and submits four stars with a short explanation. The review service checks the purchase entitlement, creates a pending record and returns its identifier. The moderation service approves the content. A published review becomes visible, and a background projector updates the product's rating histogram. The shopper later changes the rating to five stars. The projector must subtract the old four-star contribution and add the new five-star contribution, rather than count a second review.

A second shopper reads the product page. The summary says that 120 customers rated the product, and the shopper can inspect recent reviews or filter by star value. A helpfulness vote changes the ordering signal but must not change the star average. The product page may display a slightly stale summary while the underlying review is already published. The system explicitly distinguishes these two consistency contracts.

A moderator can hide abusive content; a reviewer can appeal. The original review is not silently rewritten by a seller. Moderation decisions have an actor, reason, policy version and timestamp. A rejected edit does not need to erase a previously approved revision. This design keeps the last approved revision visible unless a separate hide decision removes it. The interface explains pending status to the author without exposing private purchase identifiers or moderation evidence to other shoppers.

## 02 — Requirements

| ID | Functional requirement | Acceptance criterion |
|---|---|---|
| FR1 | Create review | Validate identity, product and rating; enforce unique account/product |
| FR2 | Verify purchase | Derive badge from trusted order evidence, never client input |
| FR3 | Edit review | Use expected revision and preserve approved revision until decision |
| FR4 | Delete review | Remove public visibility and eventually remove rating contribution |
| FR5 | Moderate | Approve, reject, hide or restore with audited decisions |
| FR6 | Read reviews | Filter by stars and paginate using stable cursor |
| FR7 | Read rating summary | Return count, histogram, average and freshness |
| FR8 | Helpful vote | One active vote per eligible account/review |
| FR9 | Report review | Deduplicate reports and route to moderation |
| FR10 | Reconcile | Repair projections against authoritative state |

| ID | Non-functional requirement | Proposed target |
|---|---|---|
| NFR1 | Summary availability | 99.95% monthly |
| NFR2 | Review list latency | p95 below 250 ms |
| NFR3 | Write latency | p95 below 400 ms excluding asynchronous moderation |
| NFR4 | Projection freshness | p99 below 60 seconds during normal operation |
| NFR5 | Durability | No acknowledged review lost under single-node failure |
| NFR6 | Integrity | No duplicate active review or negative histogram bucket |
| NFR7 | Privacy | Hidden reviews excluded from public retrieval |
| NFR8 | Recovery | Regional RTO 30 minutes; RPO target 5 minutes, subject to validation |

Availability and latency targets are objectives, not benchmarks. Measure read latency at the API boundary and distinguish errors from successful stale responses. Moderation turnaround is a separate service objective because human review time is not controlled by the synchronous API. A product with no ratings returns count zero and average null, not a misleading zero-star score. A purchase verification outage must not result in a false verified badge; accept pending verification or reject temporarily according to policy.

## 03 — Scale

Assume 10 million daily active readers, 100 million summary requests, 20 million review-list requests, 1 million review mutations and 5 million helpful-vote mutations per day. Assume 10 million products and a fivefold peak-to-average ratio. Decimal storage units are used throughout. A mutation includes creation, edit, deletion or moderation transition; the baseline conservatively budgets one projection event per mutation.

| Operation | Daily volume | Peak requests/s (rounded up) |
|---|---:|---:|
| Summary reads | 100,000,000 | 5,788 |
| Review lists | 20,000,000 | 1,158 |
| Review mutations | 1,000,000 | 58 |
| Helpful votes | 5,000,000 | 290 |

Peak = ceil(daily volume × 5 / 86,400). With 10% extra projection attempts, ceil(58 × 1.1) = 64 attempts/s. Four normalized workers at 25 attempts/s provide 100 attempts/s and 36 attempts/s spare. A 30-second worker outage accumulates 1,920 attempts; ideal recovery is ceil(1,920 / 36) = 54 seconds. This model assumes constant arrival rate, independent workers and no partition bottleneck; actual recovery includes rebalances and storage latency.

Assume each review mutation retains a 2 KB revision/event budget and each helpful vote mutation retains 200 bytes. Daily logical growth is 2 GB + 1 GB = 3 GB. Thirty days at replication factor three require 270 GB, excluding indexes, backups and long-lived current records. A separate 100 million current review corpus at 2 KB per record requires 200 GB logical or 600 GB replicated. Ten million summary records at 128 bytes require 1.28 GB logical or 3.84 GB replicated. These are capacity envelopes, not exact database disk sizes.

At 1 KB per summary and 20 KB per review-list response, daily transfer is 100 GB + 400 GB = 500 GB. Peak response bandwidth is approximately 500 GB × 8 × 5 / 86,400 = 0.2315 Gbps. TLS, request traffic and protocol overhead are excluded. A 95% summary cache hit rate leaves about 290 peak summary origin reads/s. Review-list cache hit rates vary substantially by filter and product popularity; do not apply the summary hit rate to them.

## 04 — Naive Architecture

![V1](architecture.png)

A single application stores products, reviews and helpful votes in one relational database. A unique constraint on account_id and product_id prevents duplicate reviews. The summary endpoint computes COUNT, SUM and grouped star counts directly over published rows. Review lists use an index on product_id, publication time and review_id. Purchase verification is a synchronous call to the order service.

This is a reasonable first implementation for a small catalogue: transactions are easy to understand and the aggregate is derived directly from the source of truth. The design should first measure actual query plans and cache performance rather than immediately introducing a distributed event pipeline. A composite index on product and visibility helps the summary query, but the query still touches many entries for popular products.

A transaction can update a stored aggregate row alongside a review, avoiding repeated scans. However, every mutation for a popular product then competes for the same aggregate row. The naive design also couples moderator work, read traffic and writes to one deployment. A slow order service can occupy application connections, and a database outage stops both reading and writing. These constraints motivate staged evolution rather than an assumption that relational databases cannot scale.

## 05 — Problems

| Problem | Consequence | Design response |
|---|---|---|
| Repeated aggregate scans | Expensive hot-product reads | Materialized histogram and cache |
| Concurrent edits | Lost updates | Expected revision and transaction |
| Retried writes | Duplicate reviews or events | Unique key and idempotency record |
| Out-of-order events | Incorrect star counts | Full contribution snapshot and version gate |
| Stale search index | Hidden review exposed | Authoritative visibility check |
| Hot product | Partition or aggregate contention | Sharded contributions and bounded merge |
| Fraudulent reviews | Misleading product reputation | Purchase evidence and moderation |
| Dependency timeout | Ambiguous verification | Pending state and retry |

A common incorrect implementation increments a five-star bucket for every delivered event. If a review changes from four to five stars, both buckets remain incremented; a duplicate event increases the error again. Event deduplication by event ID alone does not solve reordering when a newer edit arrives before an older approval. The projector needs the latest applied public-state version per review and the previous contribution. It must update both the contribution record and the relevant histogram atomically.

A second problem is treating a cached review list as an authorization decision. A deleted or hidden review may remain in a cache or search index after its public visibility changes. Candidate retrieval can be stale, but final hydration must check current visibility. When the visibility authority is unavailable, return fewer reviews or a temporary error rather than expose uncertain content. Aggregate counts may remain briefly stale because they contain no review text; their freshness must be disclosed.

## 06 — Architecture Evolution

### V1 — Transactional prototype

Use a relational database and direct aggregation. Establish uniqueness, ownership and moderation state transitions before adding asynchronous infrastructure.

### V2 — Replicated read path

![V2](architecture-v2.png)

A load balancer distributes stateless API requests. Read replicas serve non-authoritative list queries; a cache serves rating summaries. Writes and final visibility decisions use the authoritative store. Cache entries carry a projection version and a short TTL. Invalidation is best effort; version checks prevent a delayed cache fill from replacing a newer entry.

### V3 — Asynchronous projections

![V3](architecture-v3.png)

Write the review revision and outbox event in one transaction. A relay publishes committed events to a durable broker. Moderation and rating projection run independently. The projector stores the latest applied public version and contribution per review. Broker acknowledgment occurs only after the projection transaction commits. Replays are safe because stale versions have no effect.

### V4 — Evolved architecture

![V4](architecture-evolved.png)

Separate review authority, purchase verification, moderation, vote authority, rating projection, list retrieval and cache. Search indexes contain candidate IDs and sortable metadata, not the final visibility decision. Product histograms can be split into deterministic shards; each review always maps to the same shard. A summary merger combines shard snapshots and publishes a versioned result. A reconciler compares source contributions with projected counts and repairs drift using a controlled rebuild.

### V5 — Global architecture

![V5](architecture-global.png)

Assign each product a home region for review mutations and authoritative visibility. Regional read caches serve summary and candidate retrieval. Final visibility checks route to the authority or a strongly consistent authorized replica. Failover requires a new ownership epoch and fencing of the former writer. Asynchronous cross-region replication implies possible loss within the stated RPO; do not claim zero regional data loss. During uncertain ownership, pause writes rather than accept conflicting revisions. Rebuild projections from the recovered authoritative history before marking summaries fresh.

## 07 — Components

| Component | Responsibility | Component ID |
|---|---|---|
| Load balancer | Route API traffic | CMP-001 |
| Review authority | Validate and commit review state | Pending mapping |
| Purchase verifier | Obtain trusted order evidence | Pending mapping |
| Moderation service | Decide publication and appeals | Pending mapping |
| Vote authority | Enforce unique helpful votes | Pending mapping |
| Outbox relay/broker | Deliver committed changes | Pending mapping |
| Rating projector | Maintain contribution and histogram | Pending mapping |
| Summary merger/cache | Serve compact aggregates | Pending mapping |
| Search/list service | Retrieve candidate review IDs | Pending mapping |
| Reconciler | Audit and rebuild projections | Pending mapping |

### Data model

| Entity | Key and important fields |
|---|---|
| Review | review_id; unique(account_id, product_id); current_revision; public_revision; public_version; visibility |
| Revision | (review_id, revision); stars; text; moderation_state; created_at |
| Purchase evidence | review_id; verified flag; evidence reference; checked_at |
| Outbox | event_id; review_id; public_version; contribution snapshot; published_at |
| Contribution | review_id; applied_version; product_id; shard; stars or null |
| Histogram | (product_id, shard); c1..c5; version |
| Vote | (review_id, voter_id); active; version |
| Idempotency | (account_id, operation, key); request hash; result; expiry |

The public version increments only when the public contribution or visibility changes. A pending edit increments the revision but not necessarily the public version. A hide decision sets public visibility false and emits a null contribution. A restore decision references an approved revision and emits its stars with a newer public version. Deletion retains a minimal tombstone and version for the replay horizon; retention and erasure rules must be coordinated with legal requirements.

### API contracts

| Method and path | Contract |
|---|---|
| POST /products/{id}/reviews | Idempotency-Key; stars, text; returns pending review |
| PATCH /reviews/{id} | Expected revision; returns conflict on stale revision |
| DELETE /reviews/{id} | Owner or authorized moderator; idempotent |
| GET /products/{id}/ratings | count, histogram, average, as_of |
| GET /products/{id}/reviews | star filter, sort, cursor, limit |
| PUT /reviews/{id}/helpful | Set active true or false |
| POST /reviews/{id}/reports | Reason and idempotency key |
| POST /moderation/reviews/{id}/decisions | Restricted actor, expected revision, decision |

Use 409 for conflicting revisions or reused idempotency keys with different payloads, 429 for rate limits, and 503 for unavailable dependencies. Do not expose another user's purchase evidence or pending review text. A successful write response identifies the committed revision and its moderation status; it does not promise immediate aggregate visibility.

## 08 — Data Flow

The companion `data-flow.md` contains sequence diagrams. The authoritative transaction creates the review and its revision after identity and entitlement checks. Approval commits a new public version and an outbox snapshot. The relay may deliver events more than once. A projector transaction locks the contribution record, ignores versions not greater than the stored version, subtracts any old star, adds any new star and commits the applied version. A null contribution means the review is not counted.

For a histogram H = [c1,c2,c3,c4,c5], N = sum(H), S = sum(i × ci), and average = S/N for N > 0. Keep integer counts and sums; round only for presentation. For H = [1,2,3,4,10], N = 20 and S = 80, giving average 4.0. Editing one four-star review to five produces [1,2,3,3,11], N = 20, S = 81, average 4.05. Hiding that review produces [1,2,3,3,10], N = 19, S = 76, average 4.0.

A version 3 hide event arriving before version 2 edit is safe because version 3 contains the full desired contribution, not a delta. The projector removes the previous contribution and records version 3. Version 2 is ignored. If no contribution existed, version 3 still records a null tombstone so the delayed version 2 cannot resurrect it. This is the key correctness distinction between a snapshot event and a delta event.

For list reads, use a stable cursor containing the sort key, review ID, filter and snapshot boundary. Recent ordering uses published_at and review_id as a tie-breaker. Helpful ordering can change as votes arrive; freeze a ranking snapshot for pagination or explicitly document that refresh may reorder results. Hydrate candidate IDs against current visibility and fetch additional candidates within a bounded scan budget if some are excluded.

## 09 — Failure Scenarios

| Failure | Expected behavior | Recovery |
|---|---|---|
| Write response lost | Retry with same key returns original result | Read idempotency record |
| Broker unavailable | Review commits with durable outbox | Relay retries; alert on age |
| Projector crashes after commit | Duplicate delivery ignored | Resume broker consumption |
| Older event arrives late | Version gate ignores it | No repair needed |
| Moderation dependency unavailable | Pending review stays private | Retry or human review |
| Cache unavailable | Bounded origin fallback | Restore cache gradually |
| Visibility authority unavailable | Omit uncertain reviews | Retry after recovery |
| Regional ownership uncertain | Pause mutations | Fence old owner and recover |

A poison event with an invalid star value must not be silently acknowledged as successful. Quarantine it with its identifier and reason, alert operators and preserve enough metadata to replay after correction. A dead-letter queue is not a substitute for reconciliation: a missing event can leave the public summary permanently wrong unless source state is compared with projected state.

For rebuilding a product, take a consistent source snapshot with a known watermark, construct a shadow projection, then replay subsequent public-state events. Validate histogram counts and compare sample contribution versions before switching the active projection pointer. Do not overwrite a live aggregate with an old snapshot while new events continue arriving. The rebuild must preserve null tombstones or an equivalent version fence.

A moderator hiding a review during an index outage still commits the visibility change. Public list retrieval checks authority, so stale candidates cannot leak the review. The rating summary may temporarily include its contribution until the projector catches up. Report that lag separately from privacy correctness. If a cache is overloaded, prioritize product summary reads and authoritative writes over expensive optional sort variants.

## 10 — Scaling

Partition authoritative review records by product and a stable hash of account ID where the database supports enforcing uniqueness on the chosen key. A product-only partition is simple for list queries but concentrates writes on viral products. A product-plus-bucket partition spreads writes; list retrieval then merges bounded sorted streams or uses a search projection. Choose shard counts based on measured skew and avoid unbounded scatter-gather.

The rating projector uses a stable hash of review ID to select a histogram shard. Contribution and histogram updates must share a transactional boundary, for example by storing both in the same shard database. A merger reads each shard's histogram and adds counts. Because shard snapshots can represent different instants, the merged summary is eventually consistent rather than a globally atomic snapshot. Expose the oldest relevant shard watermark and monitor lag. Do not sum overlapping shard generations during resharding.

Helpful votes have their own uniqueness constraint and projection. A user toggling a vote should set desired state rather than increment blindly. Vote counts can be eventually consistent and should not influence the rating histogram. Hot review vote counters can use similar sharding, with a separate contribution record keyed by voter and review. Rate-limit repeated toggles to protect storage and moderation queues.

Autoscale read APIs using latency, request rate and saturation. Scale consumers using oldest-event age and partition lag, not CPU alone. Adding workers beyond available broker partitions may provide no throughput gain. A single hot shard may need repartitioning even when fleet-wide utilization is low. Use backpressure, bounded retries with jitter, circuit breakers and admission limits for expensive list filters. Load tests should include a highly skewed product distribution and concurrent edits, not only uniform traffic.

## 11 — Trade-offs

| Decision | Alternative | Rationale and cost |
|---|---|---|
| Asynchronous histogram | Synchronous aggregate transaction | Reduces hot-row contention; introduces lag |
| Snapshot events | Delta events | Handles reordering; larger payload and state |
| Last approved revision visible | Hide on every edit | Preserves useful content; requires separate revisions |
| Verified badge from order service | Client assertion | Trustworthy provenance; dependency cost |
| Stable cursor | Offset pagination | Avoids many duplicate/skip cases; more state |
| Final visibility check | Trust index | Prevents stale exposure; additional latency |
| Home-region writes | Uncoordinated multi-writer | Clear ordering; cross-region write latency |

A star average is easy to understand but can be misleading for a product with only one rating. Display count and histogram alongside the average. A separate discovery ranking may use a documented confidence-adjusted score, but it must not silently replace the displayed arithmetic average. Helpful votes may improve review ordering, yet popularity alone is not evidence of accuracy. Offer recent and star-filtered views, and avoid suppressing legitimate negative reviews.

A verified purchase badge indicates evidence of a purchase, not proof that every statement is true. Returns, gifts and shared accounts require a policy decision. This design keeps purchase evidence private and allows badge status to change if evidence is invalidated. It does not automatically delete a negative review merely because a product was returned. Moderation policy should be consistent across sellers and ratings.

## 12 — Cost

The following is a hypothetical monthly infrastructure model, not a vendor quotation. Assume 30 days, 730 compute hours and decimal GB. Provision 270 GB of retained mutation data, 600 GB current records and 3.84 GB summaries, rounded to 874 GB. Additional indexes, replicas beyond the stated factor, backups and broker retention require separate sizing.

| Resource | Assumption | Monthly USD |
|---|---|---:|
| API compute | 20 instances × 730 h × $0.10 | 1,460 |
| Projection workers | 4 × 730 h × $0.10 | 292 |
| Database storage | 874 GB × $0.12 | 104.88 |
| Cache and search | Illustrative fixed allocation | 2,000 |
| Broker and database compute | Illustrative fixed allocation | 3,000 |
| Response transfer | 15,000 GB × $0.05 | 750 |
| Monitoring and moderation tooling | Illustrative fixed allocation | 1,000 |
| **Partial total** | | **8,606.88** |

This excludes human moderation labor, order service costs, cross-region transfer, backup storage, taxes, support and development. The transfer assumption treats all modeled response bytes as billable; actual CDN and network pricing varies. Instance counts are placeholders pending benchmarks, not derived from request rate alone. A cost review should measure bytes per response, database IOPS, cache hit rates, broker retention and moderation workload. Reduce unnecessary list payloads and cache stable summaries before sacrificing durability or visibility checks.

## 13 — Security

Authenticate authors and voters; authorize review changes against ownership and moderator decisions against narrowly scoped roles. Use service authentication for purchase verification and never accept a verified badge from a client. Validate rating range, text length and product existence. Render review text as escaped text or sanitized markup to prevent stored cross-site scripting. Apply parameterized database queries and enforce bounded page sizes.

Abuse prevention combines rate limits, purchase evidence, duplicate-content signals and human review. Automated signals should flag suspicious activity for review rather than automatically infer guilt from a single feature. Provide appeals, audit decisions and monitor false positives. Sellers must not be able to delete unfavorable reviews directly. Separate seller responses from review author content and clearly label incentives or conflicts of interest where required.

Minimize personal data in events and logs. Public review responses should not include order IDs, shipping addresses, payment data or private moderation notes. Encrypt data in transit and at rest; restrict access to evidence records. Define retention and erasure workflows for revisions, backups, indexes and caches. A deletion request removes public access immediately at the authority, while physical cleanup follows documented retention obligations. Preserve only the minimum replay protection needed and review its retention with privacy specialists.

## 14 — Observability

| Signal | Proposed alert or diagnostic |
|---|---|
| API p95 latency | Above target for 10 minutes |
| Error rate | Above 1% for 5 minutes |
| Oldest outbox event | Above 60 seconds |
| Projection lag | p99 above 60 seconds |
| Negative bucket | Any occurrence; critical integrity alert |
| Reconciliation mismatch | Any persistent mismatch after watermark alignment |
| Moderation queue age | Track by policy and priority |
| Cache hit ratio | Investigate sustained decline |
| Visibility check failures | Alert on elevated failure rate |

Trace review_id, public_version and event_id across the write, relay and projection paths using restricted structured logs. Avoid putting review text or purchase details into telemetry. Measure duplicate and stale event counts separately; these can be normal during recovery but sudden increases may indicate relay instability. Monitor the fraction of list candidates removed by final visibility checks to identify stale indexes.

An incident runbook first distinguishes availability, freshness and integrity. For a histogram mismatch, stop publishing the affected summary if needed, retain source writes, identify the watermark and rebuild a shadow projection. For a visibility incident, prioritize disabling unsafe read paths. For a broker outage, track outbox disk growth and apply admission control before exhausting database storage. Define ownership for each alert and test recovery in a staging environment.

## 15 — Simulation

The companion `simulation-spec.md` defines twelve controls and nine scenarios. The simulation is a deterministic educational model, not a deployed service. It combines a queue model with a small versioned review state machine. Users can edit, hide and restore synthetic reviews, replay duplicate events and deliver events out of order. Show the authoritative histogram alongside the projected histogram so the learner can distinguish temporary lag from permanent corruption.

Default peak review mutation rate is 58/s, extra attempt fraction 0.10, worker count four and per-worker capacity 25/s. The queue update for each one-second tick is max(0, previous backlog + arrivals − available capacity). During outage capacity is zero. On recovery the queue drains only when capacity exceeds arrivals. The model treats retry attempts as independent work and does not simulate network or database latency.

The correctness panel displays the last applied version per review, previous and new contributions, histogram counts, average and invariant checks. A duplicate event should change neither counts nor version. A newer hide event must remove the contribution even when an intermediate edit was never delivered. A helpful vote changes only the vote state. A rejected edit preserves the last approved revision. These scenarios are more useful than a throughput chart alone because they demonstrate why asynchronous correctness requires explicit state.

## 16 — Design Challenge

Design a review system for a product receiving ten times the baseline peak mutation traffic while preserving rating integrity. Explain how to distribute histogram writes, how to merge shard snapshots, how to detect stale events and how to handle moderation during a broker outage. Calculate the required normalized worker count if peak mutation rate becomes 580/s and retries remain 10%. At 25 attempts/s per worker, 638 attempts/s requires at least 26 workers for nominal capacity; 32 workers provide 800/s and 162/s spare. This does not guarantee that one hot partition can use all workers.

Deliver an architecture sketch, data model, API contract, event schema, failure table and cost estimate. Demonstrate a three-event sequence where approval, edit and hide arrive out of order. Explain why a full snapshot and version gate converge to the correct final state. Include a test for concurrent helpful votes and a test for hidden reviews remaining in a stale search index. Evaluate the trade-off between synchronous aggregate consistency and asynchronous scalability. A strong answer identifies assumptions, preserves source-of-truth boundaries and avoids claiming that a cache or broker provides exactly-once business semantics.

## 17 — AI Interview

| Question | Expected discussion |
|---|---|
| 1. Why separate review authority from rating projection? | Write integrity versus scalable reads |
| 2. How do you prevent duplicate reviews? | Unique key and idempotency |
| 3. How does an edit change a histogram? | Remove old contribution and add new |
| 4. What if a hide event arrives before an edit? | Full snapshot and version gate |
| 5. How do you prevent stale hidden content exposure? | Final authoritative visibility check |
| 6. How do you verify purchases? | Trusted evidence and pending state |
| 7. How do you handle a viral product? | Stable sharding and bounded merging |
| 8. How do you paginate helpful ordering? | Snapshot or documented reordering |
| 9. How do you recover a corrupted aggregate? | Shadow rebuild and watermark replay |
| 10. How do you prevent duplicate helpful votes? | Unique desired-state mutation |
| 11. What happens during regional failover? | Ownership epoch, fencing, RPO/RTO |
| 12. How do you measure trust and freshness? | Moderation quality, lag and integrity metrics |

Interviewers should ask candidates to trace concrete state transitions rather than merely name technologies. A candidate should explain the difference between broker delivery guarantees and application-level idempotency, and distinguish a stale numerical summary from a privacy violation. Ask for a measurable recovery plan and a clear statement of what the proposed architecture does not guarantee.

## 18 — Architecture Score

### Proposed evaluation rubric

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Required user journeys and constraints |
| Scalability | 15 | Traffic estimates, bottleneck analysis, scaling plan |
| Reliability | 15 | Failure handling, redundancy, recovery |
| Latency and performance | 10 | Review retrieval, cache strategy, measured assumptions |
| Data design and consistency | 15 | Schema, uniqueness, versioned contributions, consistency |
| Security | 10 | Validation, abuse prevention, access control |
| Cost efficiency | 10 | Transparent cost model and assumptions |
| Trade-off justification | 10 | Alternatives and decision records |
| Observability and operations | 5 | Metrics, logs, traces, alerts |
| **Total** | **100** | |

### Scoring guidance

- 0: Missing or technically incorrect.
- 1: Mentioned without explanation.
- 2: Partially explained.
- 3: Correct and reasonably justified.
- 4: Detailed, measurable, and handles edge cases.

Weighted score = sum of (dimension score / 4 × dimension weight).

The score should be accompanied by evidence and reviewer comments; it should not be treated as an objective measure of architecture quality without human review.
