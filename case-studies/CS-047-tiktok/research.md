# CS-047 — Design TikTok

> **Content status:** Educational reference design. This document proposes a short-video social platform with personalized discovery, creator publishing and safety controls; it does not claim to describe TikTok's private production architecture. All workload, cost and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 47 in Category C: Social Media. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-047 |
| System name | TikTok |
| Real-world reference | TikTok (reference product, not an asserted architecture source) |
| Category | Social Media |
| Category number | C |
| Case number | 47 |
| Difficulty | Advanced (proposed) |
| Short description | Short-video publishing and personalized, policy-aware discovery |
| Primary users | Viewers, creators, moderators, operators |
| Key concepts | Resumable upload, transcoding, CDN, recommendation, event streaming, moderation |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-11 |

### Scope and assumptions

The core is the social product: creator profiles, following, For You discovery, publishing, playback, likes, comments and reports. Live streaming, commerce, advertising, direct messages and licensed music acquisition are excluded. Case 65 in the catalogue separately addresses the TikTok Video Platform; here video infrastructure supports the social discovery problem rather than replacing it. All service targets require measurement before deployment. Safety and privacy eligibility are hard constraints, not ranking features that can be traded for engagement.


## 01 — Story

A creator uploads a thirty-second cooking clip over an intermittent mobile connection. The client requests an upload session and transfers chunks directly to private object storage. The service verifies completion, queues processing and displays a processing status. Transcoding produces a small adaptive bitrate ladder. Automated checks and, when required, human review determine whether the clip is eligible for publication. Only after the publication transaction succeeds can discovery services return it.

A viewer opens the application. The For You feed retrieves candidates from several sources, filters them for current policy and visibility, and ranks the remaining candidates. The player fetches a manifest and segments from a CDN rather than passing video through the application server. The viewer can follow the creator, like the clip, report it or request fewer similar recommendations. A separate Following feed provides a predictable chronological alternative.

The creator may later delete the clip. Search results, cached recommendations and old feed cursors can still contain its identifier, but playback authorization must reject it. The physical cleanup process is asynchronous and must not be confused with immediate removal from discovery. The learning objective is to understand how durable publishing, fast delivery and personalized discovery interact without making every component synchronously dependent on every other component.

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR01 | Authenticate viewers and creators; manage profiles | Must |
| FR02 | Follow, unfollow and block accounts | Must |
| FR03 | Resume uploads and finalize verified media | Must |
| FR04 | Process renditions and review content before publication | Must |
| FR05 | Return policy-filtered For You and Following feeds | Must |
| FR06 | Deliver adaptive bitrate playback | Must |
| FR07 | Set like state and create paginated comments | Must |
| FR08 | Record deduplicated playback and feedback events | Must |
| FR09 | Report, restrict, appeal and delete content | Must |
| FR10 | Offer recommendation controls and reset personalization | Should |

### Non-functional requirements

| ID | Target (proposed) | Measurement |
|---|---|---|
| NFR01 | 99.95% feed API availability | Eligible successful requests / eligible requests |
| NFR02 | p95 feed response below 250 ms | API ingress to response, excluding media |
| NFR03 | p95 first frame below 2 s | Supported device/network test cohorts |
| NFR04 | p95 processing below 120 s | Supported clips, excluding human review |
| NFR05 | No publication without committed approval and ready manifest | State invariant |
| NFR06 | Deny new playback authorization after committed revocation | Authorization invariant |
| NFR07 | Recovery target 30 min; regional RPO 5 min for asynchronous replicas | Failover drills; acknowledged critical policy writes require stronger durability |
| NFR08 | p95 engagement projection lag below 10 s | Event commit to projection |

Availability and latency must be measured separately: a fast error is not a successful feed response. Playback startup depends on network and device conditions, so the test cohort must be documented. Human review is not subject to a two-minute promise. Existing buffered bytes cannot be remotely recalled; authorization controls future access rather than guaranteeing disappearance from a viewer's device.

## 03 — Scale

Use decimal storage units and a 5× peak-to-average factor. Assume 20 million daily active accounts, 1 million uploads/day, 10 million feed requests/day per million active accounts (200 million total), 400 million playback starts/day and 1.2 billion telemetry events/day. These are independent planning inputs, not measured TikTok statistics.

| Operation | Daily volume | Average/s | Peak/s (ceiling) |
|---|---:|---:|---:|
| Uploads | 1,000,000 | 11.57 | 58 |
| Feed requests | 200,000,000 | 2314.81 | 11575 |
| Playback starts | 400,000,000 | 4629.63 | 23149 |
| Telemetry events | 1,200,000,000 | 13888.89 | 69445 |

Average rate = daily volume / 86400. Peak = ceiling(average × 5). Assume 20 MB original and 30 MB total derived renditions per accepted upload, with all uploads accepted for conservative storage sizing. Daily ingest is 20 TB; derived storage is 30 TB/day. Thirty days of retained originals and renditions at two copies require 50 × 30 × 2 = 3000 TB (3 PB). This is a thirty-day cohort estimate, not a claim that published videos expire after thirty days. Older retained content adds storage; original retention can be shortened separately if policy permits.

Assume mean delivered bytes per playback start of 4 MB, including early abandonment. Daily delivery = 400M × 4 MB = 1.6 PB. Average bandwidth = 1.6 PB × 8 / 86400 ≈ 148.15 Gbps; peak ≈ 740.74 Gbps. With a hypothetical 95% byte cache hit ratio, origin delivery is 80 TB/day and peak origin bandwidth about 37.04 Gbps. This ratio must be measured by region and rendition, not inferred from request hit rate.

Processing simulation uses 58 new uploads/s, three rendition jobs/upload, 10% duplicate attempts rounded down per tick, and 24 workers at 10 attempts/s each. Unique jobs = 174; duplicates = 17; total = 191; capacity = 240; spare = 49 attempts/s. A job is a normalized teaching unit, not a claim that a physical transcoder completes ten videos per second. Production sizing uses measured codec-specific compute seconds, queue age and clip duration. For example, if a rendition consumes 15 compute-seconds on a benchmarked worker slot, 174 jobs/s needs 2610 busy slots before headroom. Do not confuse that estimate with simulation worker count.

Telemetry at 200 bytes/event is 240 GB/day raw; seven days at three copies is 5.04 TB before indexes. Events can be batched, but consent, deletion and retention rules still apply. A feed request returning twenty candidates yields up to 231500 returned references/s at peak, not twenty full video downloads. Prefetch should be bounded by network and user settings.

## 04 — Naive Architecture

![V1](architecture.png)

A single application handles upload bytes, synchronous transcoding, database writes, feed queries and playback. A relational database stores users, follows, posts and likes; local disk holds video files. The feed queries recent public videos and sorts by creation time. This is a useful first implementation because a learner can follow the entire request without distributed infrastructure.

The first bottleneck is not necessarily database CPU. A large upload occupies network and disk resources while a viewer requests a small JSON response. Transcoding consumes CPU for seconds or minutes and can exhaust the same worker pool. Serving media from the application means repeated copies of popular videos consume origin bandwidth. A crash may leave an incomplete file or a database row pointing to a missing object.

For a prototype, impose strict file size and duration limits, store uploads privately and publish only verified assets. Even a single server must enforce visibility and block rules. A naive architecture is not permission to omit authorization. Move expensive work out of the request path before adding more sophisticated recommendation models.

## 05 — Problems

| Bottleneck | Symptom | Root cause |
|---|---|---|
| Upload contention | Slow feed responses | Large bytes share API resources |
| Synchronous encoding | Timeouts and CPU exhaustion | Long work in request path |
| Viral playback | Origin overload | Repeated segment delivery |
| Unbounded discovery query | High tail latency | Scanning all posts per viewer |
| Duplicate events | Inflated counters | At-least-once transport |
| Stale policy | Restricted clip returned | Cached candidates treated as authoritative |
| Feedback loops | Narrow recommendations | Training data reflects prior exposure |
| Regional failure | Missing or stale state | Unfenced ownership or lagging replica |

A cache can improve latency while making correctness harder. A cached candidate list is safe only as a set of identifiers; each response must apply current eligibility. A cached media segment is safe to serve only after authorization at the edge or equivalent protected delivery. An unguessable URL alone is not an authorization system.

Ranking quality and infrastructure health are separate problems. A model may respond quickly yet recommend repetitive or unsuitable content. Conversely, a model outage should not prevent an eligible chronological feed. Explicit user controls, diversity and age-appropriate defaults must survive fallback paths. A telemetry outage should not stop playback or publishing; it should degrade personalization and make freshness visible to operators.

## 06 — Architecture Evolution

### V1 — Single application

Use the prototype described above. Keep one metadata transaction and private media paths. Establish baseline measurements for upload throughput, first frame and feed latency.

### V2 — Separate media delivery

![V2](architecture-v2.png)

A load balancer distributes API traffic. Clients upload directly to private object storage using scoped upload sessions. A CDN delivers authorized media; metadata remains in a shared database and frequently read public metadata is cached. API replicas are stateless. The upload completion endpoint checks object identity, size and checksum before accepting it. This removes video bytes from the API path but processing can still be slow.

### V3 — Durable processing pipeline

![V3](architecture-v3.png)

Finalize upload and create an outbox record atomically. A relay publishes jobs to a durable broker. Transcode workers write immutable rendition objects, and a review service records moderation decisions. A publication coordinator checks that required renditions and approval refer to the same asset version. It commits PUBLISHED plus a publication outbox event. Retries use stable job keys; a crash after writing an object can be repaired by checking its checksum and metadata rather than publishing duplicate videos.

### V4 — Personalized social discovery

![V4](architecture-evolved.png)

Candidate retrieval combines followed creators, eligible recent videos and topic-based retrieval. The ranker receives bounded candidates and features; it does not query every video. A policy service filters candidates before ranking and checks current visibility again before returning results. Playback authorization is a separate boundary. Telemetry flows through a broker into deduplicated aggregates and feature stores. Comments and likes have independent write paths; counts are projections, not the authoritative user state. If ranking fails, return eligible recent or Following content. Never bypass policy to preserve availability.

### V5 — Global deployment

![V5](architecture-global.png)

Regional APIs and CDN edges serve nearby viewers. Metadata writes route to an owning region for each video or account; replicas support permitted reads. Critical policy changes use a strongly consistent authority or deny access when freshness cannot be established. Failover requires a new ownership epoch and fencing of the old writer. Regional event consumers rebuild derived features from durable logs. Video objects replicate according to residency and availability requirements. A region outage may reduce personalization or temporarily block new writes; it must not silently resurrect deleted content.

## 07 — Components

| Component | Responsibility | Consistency / scaling |
|---|---|---|
| Load balancer (CMP-001) | Route API requests | Health checks, regional replicas |
| Identity and graph | Accounts, follows, blocks | Conditional relationship updates |
| Upload service | Scoped sessions and finalize | Idempotent completion |
| Object store | Originals and immutable renditions | Versioned keys, replication |
| Broker and outbox relay | Durable asynchronous work | At-least-once delivery |
| Transcode workers | Encode and validate renditions | Job key per asset version and rendition |
| Review service | Moderation and appeals | Audited versioned decisions |
| Publication coordinator | Enforce readiness invariant | Transactional state transition |
| Feed retrieval and ranker | Bounded candidate retrieval and ordering | Derived, rebuildable indexes |
| Policy service | Visibility, age eligibility, blocks | Authoritative checks |
| Playback gateway and CDN | Authorize and deliver segments | Short-lived scoped grants |
| Engagement service | Likes, comments and reports | Conditional mutations |
| Telemetry and feature pipeline | Deduplicate events and aggregate | Eventual consistency |
| Cleanup service | Remove expired uploads and deleted assets | Retriable audited jobs |

### Data model

| Entity | Key | Important fields |
|---|---|---|
| Account | account_id | status, privacy_version |
| Follow | follower_id, creator_id | state, version |
| Video | video_id | creator_id, asset_version, state, policy_version, published_at |
| Upload | upload_id | owner, object_key, checksum, expiry |
| Rendition | video_id, asset_version, profile | object_key, checksum, ready |
| Review | video_id, asset_version, decision_version | decision, reason, reviewer |
| Like | viewer_id, video_id | active, version |
| Comment | video_id, comment_id | author, parent_id, state |
| Event | event_id | type, viewer pseudonym, video_id, timestamp |
| Outbox | event_id | aggregate_id, version, payload, published_at |

Use a unique constraint for each like relationship. A repeated set-like request returns the current state without incrementing the count twice. Counts can be sharded and projected from versioned transitions. Store raw playback events separately from public metadata; access to raw behavioral data is restricted. A deletion tombstone carries a higher version than the published record so delayed events cannot recreate visibility.

## 08 — Data Flow

### Publishing

1. Client requests an upload session with an idempotency key; service checks identity and quota.
2. Client uploads chunks directly to private storage and calls finalize. The service validates the committed object and writes PROCESSING plus outbox in one transaction.
3. Relay publishes rendition jobs. Workers write immutable outputs and commit ready markers. Review records an approval, rejection or pending decision for the same version.
4. Coordinator verifies all required outputs and current approval, commits PUBLISHED and emits a publication event. Indexers consume it asynchronously.

### Discovery and playback

The feed API retrieves a bounded candidate pool, removes ineligible candidates, ranks remaining items and rechecks policy before response. A cursor contains an opaque snapshot/session identifier and position, bound to the viewer. It expires; if invalid, restart rather than returning another viewer's candidates. New videos appear on refresh. Deleted items are skipped even in an existing snapshot. The client requests playback authorization for each video; the gateway checks current policy and returns a short-lived grant. CDN validates the grant and serves cached or origin segments. A manifest references immutable rendition versions. Adaptive bitrate selection occurs on the client based on throughput and buffer state.

### Engagement and deletion

A like uses a desired boolean state, not a toggle. The transaction updates the relationship and writes an event only on a real transition. Projection consumers apply each version once. Playback events include stable IDs and are accepted in batches; late events may update a bounded aggregation window but cannot restore deleted videos. Deletion commits a tombstone and revokes new playback grants, emits index removal and cleanup events, and schedules object deletion subject to legitimate retention obligations. See data-flow.md for API and state details.

## 09 — Failure Scenarios

| Failure | Response | Verification |
|---|---|---|
| Interrupted upload | Resume verified parts; expire abandoned session | No incomplete publication |
| Worker crash | Retry stable rendition job | One ready marker per version/profile |
| Broker unavailable | Retain transactional outbox | No lost accepted finalize |
| Review delayed | Remain pending | No discovery before approval |
| Ranking unavailable | Eligible chronological fallback | Policy still enforced |
| Policy unavailable | Deny uncertain access | No unauthorized grants |
| CDN origin failure | Serve authorized cached segments; retry misses | Track startup failures |
| Duplicate telemetry | Deduplicate event IDs | No double projection |
| Delete cleanup failure | Keep tombstone, retry cleanup | No new playback grants |
| Region outage | Fence old writer, promote eligible replica | No split-brain publication |

A processing backlog is not a reason to drop committed uploads. Admission control can reject new sessions before acceptance, while existing jobs remain durable. When review is unavailable, processing may complete but publication remains blocked. A stale approval for version 1 cannot authorize version 2. If a worker finishes after deletion, its completion must not transition the tombstoned video back to READY.

During a regional partition, prefer temporary denial for uncertain private or restricted content. Recovery must verify ownership epoch, replication watermark and policy freshness before reopening writes. Replaying outbox events is safe only if consumers enforce monotonic versions and idempotent side effects. Operational drills should deliberately interrupt the relay after broker acknowledgement but before marking the outbox sent.

## 10 — Scaling

Partition video metadata by video ID and account relationships by account ID. Maintain a reverse follower index as a derived projection, not a second independent source of truth. Popular creators can have millions of followers, so avoid copying every publication to every viewer. Following feeds can merge recent creator lists, with optional materialization for bounded audiences. For You retrieval uses topic and freshness indexes rather than unbounded follower fan-out.

Bound each candidate source, for example 100 followed, 200 topic and 100 recent candidates, then deduplicate and rank at most 400. At 11575 peak feed requests/s this implies up to 4.63 million candidate evaluations/s before caching or batching. Measure model cost per candidate and use a cheap first-stage scorer before a more expensive ranker. These are proposed limits, not production values. Avoid returning raw model scores or private behavioral features to clients.

Scale processing by oldest job age and estimated compute-seconds, not just job count. A long high-resolution clip costs more than a short low-resolution clip. Separate queues by codec or workload class and apply fair creator quotas. Use a small rendition ladder initially; add profiles only when device/network evidence justifies their cost. Segment cache keys include asset version and rendition, allowing viral content to be served from many edges without rewriting metadata.

For telemetry, partition by a stable event routing key, batch writes and isolate late-event processing. A popular video must not force all likes or playback events into one hot partition. Shard aggregates by video and bucket, then combine them for display. Monitor skew and consumer lag. Maintain explicit deletion propagation to derived features and indexes. A recommendation reset must invalidate personalized caches and prevent old features from being silently reused.

## 11 — Trade-offs

| Decision | Benefit | Cost / alternative |
|---|---|---|
| Direct object upload | API isolation | More session validation and cleanup |
| Precomputed renditions | Predictable playback | Storage and encoding cost versus on-demand encoding |
| Hybrid candidate retrieval | Freshness and diversity | More orchestration than chronological feed |
| Eventual public counts | High write throughput | Temporary count lag |
| Strong policy checks | Prevent stale authorization | Added latency and fail-closed availability loss |
| Immutable media versions | Safe caching and retries | Cleanup of superseded objects |
| Regional ownership | Clear write ordering | Cross-region write latency |

Do not optimize solely for watch time. A proposed ranking function can combine explicit topic preferences, freshness, relevance and diversity, with negative feedback and user controls. Eligibility is evaluated before scoring. For a beginner demonstration use deterministic normalized features and explain each term; do not imply that the formula is TikTok's model. A chronological fallback is easier to debug and offers a meaningful user choice.

The design accepts eventual consistency for counts and search indexing, but not for publication readiness or authoritative access decisions. This distinction avoids paying the cost of global transactions for every telemetry event. The trade-off is that a newly published video may not immediately appear in search; the creator can still see the committed status through an authoritative endpoint.

## 12 — Cost

All prices below are hypothetical decimal-unit planning rates, not vendor quotes. Assume the thirty-day media cohort from Section 03 and 30 days/month.

| Item | Calculation | Monthly USD |
|---|---|---:|
| Media storage | 3,000,000 GB × $0.02 | 60,000 |
| CDN delivery | 48,000,000 GB × $0.01 | 480,000 |
| Origin delivery | 2,400,000 GB × $0.005 | 12,000 |
| Encoding | 30M uploads × $0.03 | 900,000 |
| Telemetry storage | 5040 GB × $0.10 | 504 |
| API, broker, metadata, ranking budget | Proposed allowance | 50,000 |
| **Partial total** | | **1,502,504** |

The encoding rate is per upload including its ladder; it is not derived from the normalized simulation workers. Origin delivery is a separate assumed charge; actual CDN contracts may bundle it. The estimate excludes human moderation, support, backups beyond the stated copies, taxes, licensing and older retained media. It is not a full operating budget.

A one percentage point improvement in byte cache hit ratio reduces origin delivery by 16 TB/day, or 480 TB/month; at the assumed origin rate this saves $2400/month. It does not reduce viewer delivery bytes. Reducing mean delivered bytes from 4 MB to 3 MB reduces CDN delivery by 12 PB/month, saving $120000 at the assumed rate, but quality and accessibility must be measured. Avoid aggressive prefetch that consumes data for clips never viewed. Storage lifecycle rules must respect creator expectations and lawful retention rather than deleting published content solely to meet a budget.

## 13 — Security

Authenticate all mutations and scope upload sessions to a specific owner, object key, maximum size and expiry. Validate media format from actual bytes rather than trusting filename or content type. Run decoders in isolated workers with CPU, memory and time limits. Store originals and renditions privately; never expose unrestricted origin URLs. Use short-lived playback grants scoped to asset version and viewer or authorized session. Edge authorization must check revocation freshness; token expiry alone leaves a bounded stale-access window.

Apply visibility, blocks, age eligibility and moderation decisions at discovery and playback boundaries. Treat unknown policy as denial. Reports and appeals require audited access, least privilege and reason codes. Separate reviewer permissions from infrastructure administration. Provide clear reporting, blocking, recommendation reset and chronological alternatives. Do not infer sensitive attributes for targeting; minimize behavioral collection and use age-appropriate defaults.

Encrypt transport and stored data, rotate keys, restrict service identities and redact tokens and private content from logs. Rate-limit uploads, comments and likes by account and risk signals without penalizing ordinary retries. Protect against replay with idempotency keys and version checks. Deletion workflows remove discoverability immediately after authoritative commit, then propagate tombstones and cleanup. Existing downloaded bytes cannot be recalled; backups and lawful holds require documented retention and restricted access.

## 14 — Observability

| Signal | Example alert / action |
|---|---|
| Feed p95 latency | Above 250 ms for sustained window; inspect retrieval and ranker spans |
| Feed success ratio | Error-budget burn; isolate failing dependency |
| Oldest processing job | Rising age; scale measured compute capacity |
| Outbox age | Relay lag; inspect broker and retry errors |
| Publication invariant violation | Any occurrence; stop affected publication path |
| First-frame latency | Cohort regression; inspect CDN, manifest and device |
| Rebuffer ratio | Compare rendition and region; adjust ladder |
| Byte cache hit ratio | Origin load increase; inspect version churn |
| Policy denial and freshness | Unexpected spikes; investigate without bypassing checks |
| Projection lag | Above 10 s; inspect consumer skew |
| Cleanup age | Track outstanding tombstones and failed object deletion |

Use correlation IDs across upload, rendition and publication; avoid logging video contents or raw viewer histories. Trace a sample of feed requests through retrieval, filtering and ranking. Separate user-facing availability from internal component health. Track recommendation diversity and explicit negative feedback in aggregate with privacy safeguards. Test alerts with controlled failures and maintain runbooks for broker outage, regional promotion and deletion reconciliation. A dashboard should distinguish queue depth from oldest age: a large queue may be healthy if capacity is high, while a small stuck queue may violate freshness.

## 15 — Simulation

The deterministic simulation in simulation-spec.md separates aggregate rendition attempt throughput from a sample publication state machine. One tick equals one second. Default arrival rate is 191 attempts/s and capacity is 240 attempts/s. Duplicate attempts consume modeled capacity but cannot create additional ready markers. The sample state machine is illustrative and does not infer exact unique completions from aggregate attempt totals.

During a 60-second worker outage with broker available, backlog becomes 191 × 60 = 11460 attempts. After recovery, continued arrivals leave 49 attempts/s spare; ideal drain time is ceiling(11460/49) = 234 seconds. A broker outage instead accumulates attempts in the outbox, which transfers to the queue on recovery. Doubling upload rate to 116 produces 348 unique jobs and 34 duplicate attempts, total 382; backlog grows by 142 attempts/s at default capacity.

The sample video cannot publish until all three rendition markers and current approval exist. A rejected or deleted sample cannot publish even if a delayed job completes. The feed panel shows eligible candidates and a deterministic ranking; ranker failure switches to chronological ordering, while policy failure returns no uncertain candidates. Playback grant issuance uses the same current policy check. Learners can compare queue pressure, publication state and discovery availability without confusing these separate concerns. See simulation-spec.md for exact controls, equations and acceptance tests.

## 16 — Design Challenge

A creator publishes a clip that suddenly becomes popular while a regional processing cluster loses half its capacity. Design a response that preserves playback for already published eligible content, accepts only work that can be durably recorded and prevents pending uploads from appearing prematurely. Quantify the processing backlog with 12 workers at 10 attempts/s and normal arrivals: 191 − 120 = 71 attempts/s growth, or 4260 attempts over a minute. At restored capacity the ideal drain takes ceiling(4260/49) = 87 seconds.

Explain how immutable CDN segments absorb viral playback without sending every request to the metadata database. Describe how authorization remains current even when the segment cache is warm. Propose fair queue scheduling so one creator cannot monopolize encoding. Explain how a deletion during the incident invalidates discovery and new playback grants, and how delayed processing cannot resurrect it. Include a fallback when ranking is unavailable and a plan for measuring recovery.

Deliverables: a revised diagram, queue calculations, state transition table, two failure tests and a cost trade-off. Evaluation rewards correct units, explicit assumptions, policy invariants and justified alternatives, not the number of services drawn.

## 17 — AI Interview

| Question | Expected answer |
|---|---|
| 1. Why upload directly to object storage? | Isolate large byte transfers from API traffic; validate scoped sessions. |
| 2. Why use an outbox? | Commit metadata and work intent atomically; relay can retry. |
| 3. What prevents duplicate renditions? | Stable version/profile key and conditional ready marker. |
| 4. When may a video publish? | Required outputs ready and current approval in one guarded transition. |
| 5. Why separate feed from playback? | Metadata retrieval and media delivery have different scaling and authorization needs. |
| 6. How does adaptive bitrate work? | Client chooses rendition based on throughput and buffer. |
| 7. How do you handle viral videos? | Immutable segments, CDN caching, sharded counters and bounded origin load. |
| 8. What if ranking fails? | Eligible chronological fallback; never skip policy. |
| 9. Why is a like not a toggle? | Desired state is retry-safe; toggles can reverse on replay. |
| 10. How does deletion affect caches? | Tombstone and current authorization deny new access; cleanup follows. |
| 11. How do you estimate processing capacity? | Measured compute-seconds and workload mix, not simulation worker labels. |
| 12. How do you fail over safely? | Ownership epoch, fencing, replication watermark and policy freshness. |

A strong answer explains the source of truth, distinguishes synchronous invariants from asynchronous projections, quantifies bottlenecks and acknowledges limitations. Follow-up questions should ask what changes when traffic doubles, when a review decision arrives late or when a viewer resets personalization.

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Publishing, discovery, playback, engagement and safety journeys |
| Scalability | 15 | Capacity calculations, CDN, partitioning and bounded retrieval |
| Reliability | 15 | Outbox, retries, fencing and recovery drills |
| Latency and performance | 10 | Feed and first-frame targets, adaptive bitrate |
| Data design and consistency | 15 | Versioned publication, idempotency, tombstones |
| Security | 10 | Current authorization, private media, privacy controls |
| Cost efficiency | 10 | Transparent storage, delivery and encoding estimates |
| Trade-off justification | 10 | Alternatives and explicit consistency boundaries |
| Observability and operations | 5 | Metrics, traces, alerts and runbooks |
| **Total** | **100** | |

Scoring: 0 = missing or incorrect; 1 = mentioned without explanation; 2 = partially explained; 3 = correct and reasonably justified; 4 = detailed, measurable and handles edge cases. Weighted score = sum of (dimension score / 4 × weight). A reviewer should attach evidence and comments. No production benchmark or implementation score is claimed by this document.
