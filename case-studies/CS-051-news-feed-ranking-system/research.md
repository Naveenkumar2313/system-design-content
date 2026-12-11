# CS-051 — Design News Feed Ranking System

> **Content status:** Educational reference design. This document proposes a generic personalized feed ranker; it does not describe any vendor's private production architecture. Numerical workload, model weights and prices are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 51 in Category C: Social Media. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-051 |
| System name | News Feed Ranking System |
| Real-world reference | Facebook Feed and Instagram Explore (public engineering references only) |
| Category | Social Media |
| Category number | C |
| Case number | 51 |
| Difficulty | Advanced (proposed) |
| Short description | Retrieve eligible posts, predict relevance, apply contextual constraints and return an ordered feed. |
| Primary users | Readers, creators, ML engineers, moderators, operators |
| Key concepts | Retrieval, feature stores, inference, calibration, re-ranking, experimentation, feedback |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-11 |

### Scope and assumptions
CS-050 supplies candidate inventory and post distribution. This case owns ordering, not publication, media delivery or the social graph. Ads auctions, model training implementation and moderation classification are outside the core scope. The system consumes policy decisions and supports chronological ordering as a user choice. It does not optimize for compulsive use or infer sensitive personal attributes. Public engineering articles [R1–R3] motivate staged ranking and model operations; all concrete design choices below are proposed.

## 01 — Story
A reader follows hundreds of authors. A chronological list may bury a useful update among repetitive posts. The ranking service receives a bounded inventory of potentially relevant posts, excludes inaccessible content, estimates usefulness and assembles a diverse page. A reader can choose chronological ordering, hide a topic or reset personalization. A creator benefits from relevant discovery rather than guaranteed exposure. Moderators can remove a post independently of its score. Operators must preserve a safe feed when models or features fail.

Consider a reader interested in gardening and programming. Five candidates include two posts from the same gardening author, a programming tutorial, a local community announcement and a deleted post. The deleted post is excluded before scoring. The remaining items are scored using synthetic relevance signals, then arranged to avoid consecutive posts from one author where alternatives exist. The user can still request a chronological feed. A high predicted relevance is never a substitute for permission to view a post.

The service distinguishes a candidate from an impression: a candidate may never be displayed, while an impression is recorded only after the client reports that the item was actually rendered under a documented visibility rule. This distinction is essential when constructing training labels. A missing interaction is not necessarily a negative preference; the reader may never have seen the item or may have found it useful without reacting.

## 02 — Requirements
| ID | Functional requirement |
|---|---|
| FR1 | Retrieve bounded connected and optional discovery candidates. |
| FR2 | Deduplicate post IDs and filter deleted, blocked or unauthorized items. |
| FR3 | Batch-fetch versioned user, item and context features. |
| FR4 | Run lightweight selection and main relevance inference. |
| FR5 | Combine calibrated predictions into a transparent utility score. |
| FR6 | Re-rank for author diversity and explicit user preferences. |
| FR7 | Return stable cursor-based pages with final authorization. |
| FR8 | Record impressions and explicit feedback with unique event IDs. |
| FR9 | Train, evaluate, version and safely deploy models. |
| FR10 | Support chronological fallback, personalization reset and opt-out. |

| ID | Non-functional requirement | Proposed target |
|---|---|---|
| NFR1 | Availability | 99.9% authorized feed response monthly |
| NFR2 | Latency | p95 <= 250 ms server-side first page |
| NFR3 | Capacity | 11,575 peak requests/s |
| NFR4 | Feature freshness | p95 <= 60 s for streaming aggregates |
| NFR5 | Privacy | No known unauthorized item returned; uncertain access denied |
| NFR6 | Reproducibility | Model and feature schema versions logged per request |
| NFR7 | Recovery | Restore last known good model within 5 min target |
| NFR8 | Quality | No rollout if predefined safety or satisfaction guardrails regress |

Availability includes a valid fallback but is reported separately from personalized success. An empty authorized page is preferable to leaking a private post. Latency targets are budgets, not measured benchmarks. The client must distinguish a short page from a failed request and must not silently replace an explicit chronological preference with personalization.

## 03 — Scale
Assume 20 million daily active readers, 10 feed requests per reader per day, 20 returned items per request, 500 retrieved candidates and 100 main-model candidates. Peak multiplier is five. Use decimal storage units and round required throughput upward. A page request is treated as a fresh ranking request for conservative sizing; cached snapshot continuation may reduce actual work.

| Quantity | Calculation | Result |
|---|---|---:|
| Requests/day | 20M × 10 | 200M |
| Peak requests/s | ceil(200M / 86400 × 5) | 11,575 |
| Lightweight scores/s | 11,575 × 500 | 5,787,500 |
| Main scores/s | 11,575 × 100 | 1,157,500 |
| Returned slots/day | 200M × 20 | 4B |
| Observed impressions/day | 4B × 0.5 | 2B |
| Other feedback/day | assumption | 100M |
| Event bytes/day | 2.1B × 200 | 420 GB |
| 30-day replicated event storage | 420 GB × 30 × 3 | 37.8 TB |
| Online feature raw bytes | 20M × 1024 | 20.48 GB |
| Replicated feature bytes | 20.48 GB × 3 | 61.44 GB |

The impression fraction is an assumption, not a conversion rate. At peak, event ingress is ceil(2.1B / 86400 × 5) = 121,528 events/s. Feature storage covers one compact user vector only; item features, indexes, allocator overhead and historical data require separate sizing. If each main-model worker sustains 20,000 candidate scores/s at the target latency, 80 workers provide 1.6M scores/s, leaving 442,500 scores/s of headroom. This is a normalized benchmark assumption, not a GPU specification. A real benchmark must measure batch size, feature shape, accelerator memory and tail latency together.

A 20 KB response produces 4 TB/day of API transfer and about 1.85 Gbps at five times average load. Media bytes are excluded. Peak request rate is rounded before multiplying by candidate count; the small conservative difference from rounding only at the end is intentional. Candidate counts are upper bounds, not a requirement to pad with irrelevant content.

## 04 — Naive Architecture
![V1](architecture.png)

A single application reads recent posts from SQL, checks visibility, computes a simple weighted relevance score and returns the top 20. Feedback is written to the same database. This is useful for teaching because each step is visible and the result is deterministic. A composite index on author and creation time limits scans; a unique feedback event key prevents duplicate inserts. Start with explicit topic preferences and recency instead of a trained model.

The naive system can serve a small community, but scanning hundreds of posts and joining interaction history per request causes contention. A slow query blocks unrelated requests. The same database handles post reads, feedback writes and analytical scans. The design has no independent model rollout, no durable streaming aggregation and no isolation between expensive and inexpensive requests. It should not be deployed at the scale in section 03.

## 05 — Problems
| Bottleneck | Consequence | Mitigation |
|---|---|---|
| Unbounded inventory | High latency and memory | Retrieval caps and source quotas |
| Per-item feature RPC | Network amplification | Batch multi-get with deadlines |
| Heavy model on every item | Excess compute | Two-stage selection |
| Stale permissions | Private content exposure | Authoritative final check |
| Feedback duplication | Biased counts | Event identity and idempotent aggregation |
| Training-serving skew | Unreliable predictions | Shared transforms and schema validation |
| Popularity feedback loop | Narrow exposure | Diversity, quality and explicit feedback |
| Model outage | Missing scores | Last good model or chronological fallback |

A particularly subtle failure is an apparently healthy model returning identical scores for every item after a feature schema change. HTTP success metrics alone cannot detect this. Monitor score variance, missing-feature rates and quality metrics by model version. Another failure occurs when a cached ranked page contains a post that was made private after ranking. Cache invalidation is helpful but not sufficient: final policy evaluation must happen at response time.

## 06 — Architecture Evolution
### V1 — Single application
The baseline combines SQL, feature computation and ordering. Use it for correctness tests and small datasets.

### V2 — Replicated serving
![V2](architecture-v2.png)
A load balancer routes to stateless ranking APIs. Candidate and feature caches reduce repeated reads; SQL read replicas serve non-authoritative data. A policy service remains authoritative. Cache keys include viewer identity and schema version; shared item features may be cached separately. A replica cannot decide access from stale membership data.

### V3 — Asynchronous feedback
![V3](architecture-v3.png)
Feedback enters a durable broker through an authenticated collector. Stream workers deduplicate and update online aggregates. A historical event store supplies training examples using event-time joins. The registry publishes immutable model artifacts and metadata. Training is isolated from serving so an expensive training run cannot exhaust online inference capacity.

### V4 — Multi-stage ranking
![V4](architecture-evolved.png)
The orchestrator obtains up to 500 candidates from connected inventory and optional discovery retrieval, deduplicates and checks policy. Lightweight scoring selects at most 100 items. Batched main inference predicts relevance and negative feedback probabilities. A contextual re-ranker applies diversity and user controls. Final policy checks precede response. Model versions are pinned for the request; incompatible features trigger fallback. Public descriptions of staged ranking and contextual diversity motivate this pattern [R1, R2], not the exact limits or weights.

### V5 — Global architecture
![V5](architecture-global.png)
Regional serving stacks use local feature replicas and signed model artifacts. The user's authoritative preference and policy state is resolved through the policy service; if freshness cannot be established, uncertain items are excluded. Feedback is accepted regionally with globally unique IDs and merged idempotently. A regional failure routes traffic only to capacity-tested regions. Model rollout and rollback are regional and independently observable. Data residency constraints determine which features may cross borders.

## 07 — Components
| Component | Responsibility | State / boundary |
|---|---|---|
| Load balancer (CMP-001) | Health-aware routing | Stateless |
| Ranking API | Authentication, deadline, cursor | Request context |
| Candidate retrieval | Connected inventory and optional discovery | Post IDs, source tags |
| Policy service | Access, blocks, deletion, age-appropriate eligibility | Authoritative policy versions |
| Feature store | Batch user/item/context reads | Versioned values, timestamps |
| Lightweight ranker | Cheap candidate selection | Immutable model |
| Main ranker | Calibrated relevance predictions | Immutable model |
| Re-ranker | Diversity and preference constraints | Page context |
| Snapshot store | Ordered IDs and cursor state | Short TTL, viewer scoped |
| Feedback collector | Validate and accept events | Durable broker |
| Stream processor | Deduplicate and aggregate | Checkpoints and event IDs |
| Training pipeline | Point-in-time examples and evaluation | Historical data |
| Model registry | Artifact versions and approvals | Immutable manifests |

### Data model
| Record | Key | Important fields |
|---|---|---|
| Candidate | post_id | author_id, created_at, source, policy_version |
| UserFeature | user_id, schema_version | values, as_of, consent_version |
| ItemFeature | post_id, schema_version | topic, quality, as_of |
| Impression | impression_id | request_id, viewer_id, post_id, position, model_version, event_time |
| Feedback | event_id | impression_id, action, event_time |
| ModelManifest | model_version | schema_version, artifact_hash, approval, metrics |
| FeedSnapshot | snapshot_id | viewer_id, ordered_ids, expiry, model_version |

Use opaque IDs and bounded retention. An impression is unique per actual display event; repeated legitimate displays receive new IDs. A feedback event retry reuses its original ID. The stream processor commits the deduplication marker and aggregate update atomically where possible, or uses a replay-safe versioned projection. Broker delivery alone does not guarantee exactly-once effects. Deduplication retention must cover the replay horizon; older replays require reconciliation rather than blind application.

### API contracts
`POST /v1/feed/rank` accepts a page size capped at 20, optional opaque cursor and requested mode. Viewer identity comes from authentication, never a trusted body field. Response contains request ID, ordered items, next cursor, mode and a coarse explanation where appropriate. `POST /v1/feed/events` accepts bounded event batches and returns accepted event IDs after durable acknowledgement. `PUT /v1/feed/preferences` changes explicit preferences with a version precondition. Invalid cursors return a restart instruction; expired snapshots are not silently reused.

## 08 — Data Flow
A request starts with a deadline and authenticated viewer. Retrieval obtains candidate IDs, source and creation time. The orchestrator deduplicates and checks policy before feature hydration. Batch reads return values with timestamps and missingness indicators. The lightweight model selects the best 100 eligible candidates; the main model predicts usefulness and unwanted-content feedback. The re-ranker applies hard constraints and soft diversity. A final policy check removes newly inaccessible items. The snapshot stores ordered IDs and a short-lived cursor; response hydration only includes authorized fields.

A synthetic score is `S = 0.6 × usefulness + 0.2 × freshness + 0.2 × quality - 0.5 × unwanted_probability`. Inputs are in [0,1]; the score is not itself a probability. Example A: 0.8, 0.5, 0.9, 0.1 gives 0.71. B: 0.7, 0.9, 0.6, 0.05 gives 0.695. C: 0.9, 0.4, 0.8, 0.4 gives 0.58. A ranks ahead of B before diversity. If A and B share an author and C is eligible, the contextual pass may choose A,C,B. Hard exclusions always take precedence over score and diversity. This is an educational formula, not a vendor algorithm.

For subsequent pages, use a signed cursor containing snapshot ID and offset. Recheck access on each page and advance over removed items. Do not insert newly published posts into the existing snapshot; refresh creates a new snapshot. If the snapshot expires, request a refresh rather than promising stable ordering across independent rankings.

Feedback flows from actual client impressions to the collector, broker, stream aggregation and historical storage. Training joins features as they existed at impression time, not their latest values. Delayed labels use a documented observation window. Model evaluation precedes registration and staged deployment. See data-flow.md for sequence diagrams and contracts.

## 09 — Failure Scenarios
| Failure | Detection | Response |
|---|---|---|
| Candidate source timeout | Source latency | Use remaining authorized sources |
| Feature store outage | Missingness spike | Default-safe features or chronological mode |
| Main ranker outage | Deadline / error rate | Lightweight or chronological fallback |
| Policy outage | Unknown access | Exclude uncertain candidates |
| Broker outage | Publish failure | Return retryable event error; bounded client retry |
| Duplicate event | Repeated ID | Suppress duplicate effect |
| Bad model rollout | Quality guardrail | Roll back immutable version |
| Regional outage | Health probes | Capacity-aware routing, policy recheck |

For a 30-second feedback consumer outage at peak 121,528 events/s, backlog grows by 3,645,840 events if ingress remains available. With 160,000 events/s processing capacity, spare throughput is 38,472 events/s and ideal drain time is ceil(3,645,840 / 38,472) = 95 seconds. This excludes retries and startup delay. If capacity is below ingress, recovery is impossible without scaling or reduced load. Online features may be stale during recovery; their age is exposed to the ranker. No access decision depends on these aggregates.

## 10 — Scaling
Partition user features by viewer ID and item features by post ID. Batch requests by shard and use bounded parallelism. A hot item can be replicated in cache because its non-sensitive feature values are shared; viewer-specific policy remains separate. Scale inference on candidate scores per second, not merely request count. Dynamic batching improves utilization but must stop waiting before the request deadline. Use separate pools for lightweight and main inference so overload in one stage does not starve the other.

A proposed latency allocation is 20 ms gateway, 40 ms retrieval, 30 ms initial policy and features, 25 ms lightweight scoring, 75 ms main scoring, 20 ms re-ranking and final policy, 20 ms response assembly, 20 ms reserve = 250 ms. These are engineering budgets, not a mathematical sum of measured p95s. Trace end-to-end latency under realistic correlated failures. Load shed discovery first, reduce candidate count second, and fall back to chronological mode if inference cannot meet its deadline. Never shed authorization.

Training can use partitioned historical data and incremental aggregates. Maintain separate online and offline compute quotas. Model manifests specify feature schema, artifact checksum and compatible serving runtime. A shadow deployment compares scores without affecting user results; a canary receives a small stable cohort only after offline validation. Rollback restores the previous manifest and compatible features. Keep both versions warm during rollout to avoid a cold-start latency spike.

## 11 — Trade-offs
| Decision | Alternative | Rationale |
|---|---|---|
| Multi-stage scoring | Heavy model on all candidates | Lower compute; may lose relevant items early |
| Batch features | Per-item RPC | Lower network overhead; bounded batch size needed |
| Short-lived snapshots | Re-rank every page | Stable ordering; storage and freshness cost |
| Explicit feedback and quality | Click-only objective | Better reflects user intent; labels sparse |
| Streaming aggregates | Nightly batch only | Fresher signals; operational complexity |
| Hard policy gate | Score penalty | Privacy is non-negotiable |
| Chronological fallback | Fail entire feed | Availability with reduced personalization |

Evaluate retrieval recall independently from main ranking. A perfect main model cannot recover a candidate dropped by the first stage. Increasing candidate count improves potential recall but increases feature traffic and compute. A diversity constraint can lower immediate predicted utility while improving breadth; measure user satisfaction and avoid assuming every user wants the same mix. Explicit preferences override soft inferred interests. Do not use sensitive traits as shortcuts for relevance.

## 12 — Cost
Illustrative monthly rates, not provider quotes: 80 main workers × 730 h × $0.50/h = $29,200; 40 lightweight workers × 730 × $0.20 = $5,840; 37,800 GB event storage × $0.025 = $945; 120,000 GB API transfer × $0.02 = $2,400; 20 stream workers × 730 × $0.20 = $2,920. Partial total = $41,305/month. The worker prices are normalized placeholders, not accelerator rental claims. Lightweight workers must each sustain at least 144,688 scores/s at peak; a proposed 160,000 benchmark gives 6.4M aggregate capacity. Stream workers at 8,000 events/s each provide 160,000 events/s.

Excluded costs include training accelerators, candidate retrieval, feature storage overhead, policy services, backups, observability, cross-region traffic, staff and taxes. Do not present the subtotal as a production bill. Compare cost per thousand authorized pages and per million candidate scores; a cheaper model that substantially reduces quality is not automatically preferable. Benchmark candidate caps and cache hit ratios before purchasing capacity.

## 13 — Security
Authenticate all viewer requests and enforce service-to-service identity. Candidate indexes are not authorization sources. Apply current block, visibility, deletion and age-appropriate eligibility decisions before scoring and immediately before response. Scope caches and snapshots to viewer and policy context; signed cursors prevent tampering but do not replace authorization. Avoid logging raw private content or unnecessary personal features. Encrypt transport and storage, restrict training dataset access, audit model promotion and verify artifact checksums.

Feedback ingestion validates event shape, viewer binding and rate limits. Treat client signals as untrusted; reject impossible references and quarantine suspicious aggregate patterns. Do not let popularity alone override quality or safety. Honor personalization opt-out and reset; remove associated online features and propagate deletion to training datasets according to documented retention and legal obligations. Existing trained models may require retraining or other validated removal procedures; deleting a row does not prove model unlearning. Provide user-facing explanations that are accurate at a coarse level without exposing other users' private behavior.

## 14 — Observability
| Metric | Proposed alert / interpretation |
|---|---|
| End-to-end p95 | >250 ms for sustained window |
| Personalized success | Track separately from fallback |
| Candidate recall | Offline evaluation against held-out relevant items |
| Feature age | p95 >60 s for streaming aggregates |
| Missing feature rate | Compare by schema and model version |
| Score variance | Detect collapsed or constant outputs |
| Feedback lag | Alert when backlog threatens freshness |
| Policy uncertainty | Track exclusions; never bypass |
| Diversity | Unique authors and topics per page |
| Satisfaction and unwanted feedback | Guardrails by experiment cohort |

Use request IDs to connect traces across retrieval, feature fetch, inference and policy. Sample logs with privacy controls. Report quality by meaningful cohorts without exposing small groups. Offline NDCG@K measures position-weighted relevance: DCG sums `(2^rel-1)/log2(position+1)` and NDCG divides by ideal DCG when nonzero. For relevance grades [3,1,2], DCG@3 is about 9.131 and ideal [3,2,1] gives 9.393, NDCG about 0.972. Offline labels are imperfect; online experiments need predefined guardrails, stable assignment and uncertainty estimates. Never interpret increased time spent alone as improved wellbeing or relevance.

## 15 — Simulation
The companion specification models bounded candidate scoring and feedback queues with synthetic data. Default peak requests 11,575/s, 500 lightweight candidates, 100 main candidates, 80 main workers at 20,000 scores/s and 20 feedback workers at 8,000 events/s. The learner changes candidate limits, worker availability and feedback ingress, observes capacity and fallback, and inspects a small deterministic ranking example. The model is fluid throughput, not a real neural network or latency benchmark. It treats overloaded main inference as request-level fallback rather than accumulating an unbounded online queue. Feedback is asynchronous and may accumulate a backlog. Policy failures always exclude uncertain content. See simulation-spec.md for equations and tests.

## 16 — Design Challenge
Design a ranking service for the workload in section 03. First explain how CS-050 supplies candidate inventory. Draw a request path with two scoring stages and final policy checks. Then size both inference pools and the feedback pipeline. Demonstrate a 30-second consumer outage and compute drain time. Explain how a model schema mismatch triggers fallback and how a deleted post is excluded from an existing snapshot. Finally propose a quality experiment that measures satisfaction, diversity and unwanted feedback rather than time spent alone. Deliver API contracts, schema, capacity arithmetic, failure table and a justified cost subtotal. Extension: compare 50 versus 100 main candidates and explain how to measure the recall loss before rollout.

## 17 — AI Interview
| ID | Difficulty | Question | Expected evidence |
|---|---|---|---|
| Q01 | Beginner | What is a candidate? | Inventory versus impression |
| Q02 | Beginner | Why rank in stages? | Recall and compute |
| Q03 | Intermediate | How do you fetch features? | Batch, timestamps, schema |
| Q04 | Intermediate | Size main inference. | Candidate scores/s |
| Q05 | Intermediate | How do you handle duplicate feedback? | Idempotent projection |
| Q06 | Intermediate | How does pagination stay stable? | Snapshot and policy recheck |
| Q07 | Advanced | What is training-serving skew? | Point-in-time transforms |
| Q08 | Advanced | How do you roll back a model? | Manifest and compatibility |
| Q09 | Advanced | How do you handle policy outage? | Fail closed |
| Q10 | Advanced | How do you measure quality? | NDCG, satisfaction, guardrails |
| Q11 | Advanced | How do you recover feedback backlog? | Spare capacity and drain |
| Q12 | Advanced | How do you reduce cost safely? | Candidate caps, benchmarks, quality |

## 18 — Architecture Score


### Proposed evaluation rubric

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Required user journeys and constraints |
| Scalability | 15 | Traffic estimates, bottleneck analysis, scaling plan |
| Reliability | 15 | Failure handling, redundancy, recovery |
| Latency and performance | 10 | Ranking stages, feature batching, deadline budgets |
| Data design and consistency | 15 | Feature versions, event identity, snapshots and policy |
| Security | 10 | Authorization, privacy, feedback validation |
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
