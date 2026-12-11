# CS-048 — Design Pinterest

> **Content status:** Educational reference design. This document proposes a Pinterest-like visual discovery and curation platform; it does not claim to describe Pinterest's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 48 in Category C: Social Media. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-048 |
| System name | Pinterest |
| Real-world reference | Pinterest (reference product; historical public engineering evidence in references.md) |
| Category | Social Media |
| Category number | C |
| Case number | 48 |
| Difficulty | Advanced (proposed) |
| Short description | Visual discovery, image search and collaborative idea curation |
| Primary users | Browsers, creators, board collaborators, moderators |
| Key concepts | Pin-board graph, embeddings, ANN, hybrid retrieval, CDN, outbox, authorization |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-11 |

### Scope and assumptions

Include image Pins, public and private boards, saves, collaborative editing, home discovery, keyword and image search, and reporting. Video, ads, merchant checkout and direct messaging are extensions. Public documentation confirms image-region search and historical multimodal retrieval approaches [R1–R3]; all architecture choices below are proposed. Use synthetic images and events in the learning simulation.


## 01 — Story

A student planning a science exhibition searches for display ideas, opens a Pin showing a model, selects a region of its image to find related designs, and saves a result to a private project board. A collaborator adds another Pin while the student is offline. When the student reconnects, both saves appear without duplicates. A creator later removes an image; it must disappear from discovery even if the search index has not yet caught up.

A Pin is a discoverable content record with an image, description, creator and optional source URL. A board is a curated collection, not a copy of every image. A save is an edge linking a board to a Pin. This separation allows one public Pin to appear in thousands of boards without multiplying image bytes. A private board does not make an otherwise public Pin private, but its membership and the fact that a person saved a Pin must remain private. Conversely, saving restricted content never grants access beyond its original policy.

The key distinction from a chronological social feed is intent: people may discover an old but relevant image through a query, a visual match or a collection. Recency is only one signal. The system must preserve useful long-lived content while allowing users to control personalization and remove their data.


## 02 — Requirements

| ID | Functional requirement | Priority |
|---|---|---|
| FR01 | Create and edit image Pins with validated media and source attribution | Must |
| FR02 | Create public/private boards and manage collaborator roles | Must |
| FR03 | Save, unsave and list Pins in a board without duplicate edges | Must |
| FR04 | Browse personalized home and related-Pin results | Must |
| FR05 | Search by keywords, image or selected image region | Must |
| FR06 | Deliver responsive image variants through a CDN | Must |
| FR07 | Report, restrict and delete content | Must |
| FR08 | Apply current visibility rules to all reads | Must |
| FR09 | Synchronize board changes across devices | Must |
| FR10 | Control personalization and reset interest history | Should |

| ID | Non-functional target (proposed) |
|---|---|
| NFR01 | 99.95% monthly board API availability |
| NFR02 | p95 board reads under 200 ms, excluding image transfer |
| NFR03 | p95 home/text search API under 350 ms |
| NFR04 | p95 visual search API under 800 ms after query upload |
| NFR05 | p95 eligible public Pin indexing within 60 seconds at healthy load |
| NFR06 | No duplicate active board-Pin edge under retries |
| NFR07 | Deny restricted content when current policy cannot be established |
| NFR08 | Regional recovery target RTO 15 minutes, RPO 60 seconds for asynchronously replicated metadata; validate by drills |

Availability is measured from valid requests, including errors caused by dependencies. Latency budgets are service-side and must not be represented as end-to-end mobile performance. A successful save means the authoritative edge transaction committed, not that every derived recommendation has updated. Search freshness begins after approval and media readiness, not at the start of upload. Privacy correctness is an invariant rather than a percentile target.


## 03 — Scale

Use decimal storage units (1 GB = 10^9 bytes), 86,400 seconds/day and a fivefold peak multiplier. Assume 20 million daily active accounts, 200 million home requests, 40 million keyword searches, 10 million visual searches, 2 million new Pins, 60 million saves and 1 billion image requests per day. These are planning assumptions, not company statistics.

| Operation | Daily | Average/s | Peak/s (rounded up) |
|---|---:|---:|---:|
| Home requests | 200,000,000 | 2314.81 | 11,575 |
| Text search | 40,000,000 | 462.96 | 2,315 |
| Visual search | 10,000,000 | 115.74 | 579 |
| Pin creation | 2,000,000 | 23.15 | 116 |
| Saves | 60,000,000 | 694.44 | 3,473 |
| Image requests | 1,000,000,000 | 11574.07 | 57,871 |

Assume one original of 1 MB and three variants totaling 0.5 MB per new Pin. Daily media is 3 TB; 365 days of retained uploads with two physical copies gives 2,190 TB, excluding deletion, backups and object-store overhead. At 1 KB metadata per Pin, daily metadata is 2 GB. At 100 bytes per save edge, daily edge storage is 6 GB before indexes. One year of both with three copies is 8.76 TB. The actual active edge count may be lower after unsaves.

For 500 million searchable images, a 256-dimensional float32 embedding needs 1,024 bytes, so raw vectors occupy 512 GB. Two index copies require at least 1.024 TB of vector payload, excluding graph links, identifiers and allocator overhead. A complete scan would read 512 GB per query; approximate nearest-neighbor retrieval (ANN) is therefore a central design requirement. Quantization can reduce bytes but must be evaluated against recall on representative queries.

At 150 KB average delivered image size, daily CDN delivery is 150 TB; peak bandwidth is about 69.44 Gbps (150e12 × 8 × 5 / 86400). A 95% byte hit ratio leaves 7.5 TB/day of origin delivery, or 3.47 Gbps at the same peak factor. Request hit ratio and byte hit ratio are separate measures. A viral large image can change one without changing the other proportionally.

At peak 116 new Pins/s, three variant jobs plus one embedding job produce 464 unique jobs/s. A synthetic 10% retry overhead gives ceil(464 × 1.1) = 511 attempts/s. Twelve normalized workers at 50 attempts/s give 600 attempts/s and 89 spare. These are simulation units, not a measured CPU/GPU encoding benchmark.


## 04 — Naive Architecture

![V1 — Single application](architecture.png)

A single application authenticates users, writes Pin and board records into one relational database, stores images locally, computes thumbnails synchronously and searches descriptions with SQL. Related Pins are selected by matching tags. This version is useful for teaching entity relationships and basic transactions. A unique constraint on (board_id, pin_id) already prevents duplicate saves. The application checks board membership before returning a collection.

For a small class project this architecture is reasonable: there is one deployment, one database backup and no event-delivery ambiguity. It becomes unsuitable when image transfer competes with metadata queries, search scans grow and expensive feature extraction blocks user requests. A disk failure can make images unavailable even if metadata survives. The initial system should still keep separate logical media and Pin identifiers so migration does not require rewriting every board.


## 05 — Problems

| Bottleneck | Consequence | Design response |
|---|---|---|
| Synchronous image work | Upload timeouts | Durable processing jobs |
| Local media | Disk exhaustion and slow remote access | Object storage and CDN |
| SQL similarity scans | Query latency grows with corpus | Sharded ANN index |
| Popular boards | Hot partitions | Paged edges and cached public summaries |
| Duplicate save retries | Incorrect counts | Unique edge and idempotent transaction |
| Stale search results | Removed content exposed | Current policy gate before hydration |
| Private board signals | Inference of personal interests | Exclude private edges from public graph |
| Model rollout | Incompatible vectors | Versioned index and atomic alias switch |

Consider two collaborators saving the same Pin simultaneously. A read-before-write check alone is insufficient because both may observe absence. The database must arbitrate the unique edge. Similarly, a cached public search result cannot be trusted after a moderation change. Candidate generation is allowed to be stale, but the response path must check current authorization before returning titles, thumbnails or links. The architecture separates correctness-critical state from performance-oriented projections.


## 06 — Architecture Evolution

### V1 — Single application

Start with the previous architecture to establish the API and invariants.

### V2 — Replicated serving

![V2 — Replicated serving](architecture-v2.png)

Add a load balancer, stateless API replicas, shared database, cache, object storage and CDN. Clients upload directly using short-lived scoped grants. Metadata records store object keys rather than server paths. Public immutable variants use versioned cache keys; private variants require authorized delivery. Read replicas may serve public browsing but not decisions requiring fresh membership state.

### V3 — Asynchronous processing

![V3 — Durable media pipeline](architecture-v3.png)

The Pin service commits a draft and outbox event in one transaction. A relay publishes committed events to a durable broker. Workers validate image content, generate variants and compute embeddings. Each job has a unique identity consisting of Pin version and job type. A coordinator publishes only when required variants and review approval exist. Index updates are replayable derived events. A worker crash after object creation but before acknowledgment must not create a second visible Pin.

### V4 — Visual discovery

![V4 — Visual discovery](architecture-evolved.png)

Split board writes, media processing and discovery serving into independently scalable paths. The discovery service retrieves candidates from text, ANN and public curation graph indexes, merges and ranks them, and checks policy before hydration. The graph contains public board-Pin edges only; private boards are handled through a separately authorized path. A user may opt out of personalization and receive query-relevant or editorial results instead. A model registry tracks embedding versions and rollout status. This is a proposed architecture inspired by historical public descriptions of visual and hybrid search [R2–R3], not a reconstruction of current Pinterest systems.

### V5 — Global deployment

![V5 — Regional ownership](architecture-global.png)

Route reads to nearby regional serving stacks. Assign each board a home write region and maintain a fenced ownership epoch. Replicate metadata and rebuildable projections asynchronously. Public images may be cached globally; policy checks for restricted data must use current authoritative state. During uncertain failover, pause affected writes rather than allow conflicting owners. The stated RPO is a target, not a guarantee of zero lost acknowledged writes. Reconcile events and object manifests after recovery.


## 07 — Components

| Component | Responsibility | Component ID |
|---|---|---|
| Load balancer | Route healthy API instances | CMP-001 |
| Pin service | Metadata and publication state | TBD |
| Board service | Membership, edges and versions | TBD |
| Policy service | Current visibility and moderation decisions | TBD |
| Object storage/CDN | Originals and variants | TBD |
| Outbox relay/broker | Durable asynchronous work | TBD |
| Media workers | Validation and variants | TBD |
| Embedding workers | Versioned vectors | TBD |
| Text/ANN/graph indexes | Candidate retrieval | TBD |
| Discovery service | Merge, rank, filter and paginate | TBD |
| Model registry | Version and rollout metadata | TBD |
| Reconciler | Repair missing projections and orphan objects | TBD |

### Data model

| Entity | Key and important fields |
|---|---|
| Pin | pin_id, creator_id, media_id, description, source_url, state, version |
| Media | media_id, owner_scope, object_key, checksum, variant_manifest, state |
| Board | board_id, owner_id, visibility, version, home_epoch |
| Membership | board_id + user_id, role, version |
| Save | board_id + pin_id, created_at, edge_version, active |
| Outbox | event_id, aggregate_id, version, type, published_at |
| Embedding | pin_id + model_version, vector, pin_version |
| Report | report_id, reporter_id, pin_id, status |

The Pin and board services own their authoritative records. Search documents contain only eligible public fields and source versions. They cannot grant access. Save counters are projections, not a substitute for the edge table. Use tombstones with monotonic versions so an older replay cannot resurrect a deleted edge. Exact media deduplication uses a checksum within an authorized scope; perceptual similarity is a retrieval hint, not proof of ownership or permission. Cross-user deduplication must not expose whether a private image already exists.


## 08 — Data Flow

### Create and publish

The client requests an upload grant, transfers bytes to staging storage, then finalizes with the checksum and idempotency key. The Pin service verifies ownership and creates a draft with an outbox event. Workers consume jobs, write immutable variants and report completion. The coordinator checks required variants and moderation state, commits publication and emits an index event. Text and ANN consumers apply only newer versions. Embedding availability is not required for text discovery if the public Pin is otherwise ready.

### Save and collaborate

`PUT /boards/{board_id}/pins/{pin_id}` authenticates the actor and checks current editor membership and Pin access. In the board transaction, insert or reactivate the unique edge, increment board version only on a real change, and append an outbox event. Return the committed version. `DELETE` marks the edge inactive; repeated deletes are no-ops. An offline device submits its intended operation with an idempotency key; a revoked collaborator receives a denial rather than an automatic merge. Use an expected version for conflicting board metadata edits. Read-your-writes is achieved by routing to the owner or waiting for the returned version.

### Discovery

`GET /discovery?cursor=...` retrieves bounded candidate sets from public graph, text and ANN indexes. Merge by Pin ID, rank by relevance, diversity and explicit preferences, then filter against current policy. Hydrate only allowed records. A cursor binds the viewer, query, ranking snapshot and position; it expires and cannot be used by another viewer. If a Pin becomes restricted between pages, omit it and fetch a bounded replacement set. Never fill a page by bypassing policy.

`POST /visual-search` accepts an authorized image reference or a temporary query image and optional normalized crop coordinates. Validate dimensions, compute a query vector with the active model, retrieve approximate neighbors, rerank by exact similarity on a bounded set, then apply the same policy gate. Temporary query images have a short retention policy and are not silently published or used for training. See data-flow.md for sequence diagrams and API contracts.


## 09 — Failure Scenarios

| Failure | Recovery and invariant |
|---|---|
| Broker outage | Keep committed outbox rows; retry with bounded backoff |
| Worker crash after output | Reuse deterministic object key and completion identity |
| Duplicate save | Unique edge; no second count or version increment |
| ANN unavailable | Text/graph fallback; mark visual-only results unavailable |
| Text index stale | Versioned replay and reconciliation |
| Policy unavailable | Fail closed for unverified candidates |
| CDN stale after removal | Revoke grants, purge keys, block new origin reads |
| Model version mismatch | Route query to matching index or fall back |
| Region outage | Fence old owner, promote replica, reconcile lag |

A deletion is a durable state change before it is a storage cleanup task. The system denies new authorized reads, emits a tombstone, removes search entries and requests cache purge. Previously downloaded public bytes cannot be recalled. Restricted delivery uses short-lived grants; if immediate revocation is required, the edge must validate policy on every request rather than relying on token expiry alone. Backup deletion follows documented retention and restoration must reapply tombstones.

For a 60-second processing outage at 511 attempts/s, the ideal backlog is 30,660 attempts. With restored capacity 600/s and continuing demand 511/s, drain time is ceil(30660/89) = 345 seconds. This ignores scheduling delays and assumes stable attempt cost. If demand reaches capacity, recovery cannot finish without more capacity or reduced intake. Operators must observe oldest-job age as well as queue length.


## 10 — Scaling

Partition board edges by board ID and, for exceptionally large boards, by stable edge bucket. The board owner coordinates version and membership changes. Avoid a global transaction for each public save count: use versioned per-edge events and asynchronous aggregation. A high-volume Pin may appear on many boards but should not force every board write through the Pin's partition. Use cached public summaries with bounded TTL and policy-aware invalidation.

ANN shards partition the vector corpus and return local top candidates. A coordinator merges the shard results. For example, 20 shards returning 100 candidates each produce at most 2,000 candidates before deduplication and reranking. The recall/latency trade-off depends on index algorithm and query distribution. Replicas improve availability and throughput; they do not reduce per-query fan-out unless routing narrows the shard set. Measure recall@K against exact search on a sampled corpus before reducing search effort.

An embedding upgrade builds a parallel index, backfills eligible public Pins, applies live changes and compares recall, latency and policy leakage. Query and candidate vectors must share a compatible model version. Switch an alias only after readiness checks; retain the previous index for rollback. Capacity planning must include temporary double storage and inference during migration.

Use bounded candidate pools, deadlines and partial results to prevent a slow shard from blocking all discovery. Cache only safe public candidate sets, not final personalized responses shared across users. Scale media workers using oldest job age and measured processing seconds by image size. Separate embedding GPU capacity from image variant CPU capacity in production even though the teaching simulation uses normalized jobs.


## 11 — Trade-offs

| Decision | Benefit | Cost / mitigation |
|---|---|---|
| Shared Pin references | Avoid repeated media bytes | Explicit source deletion semantics |
| ANN over exact scan | Lower query cost | Approximate recall; exact sampled evaluation |
| Asynchronous indexing | Fast authoritative writes | Temporary discovery lag |
| Hybrid retrieval | Covers text, appearance and intent | More dependencies and ranking complexity |
| Current policy checks | Prevent stale-index leaks | Additional latency; batch checks |
| Home-region board writes | Simple conflict control | Remote write latency and failover pause |
| Scoped deduplication | Reduce storage safely | Less global dedup savings |

Visual similarity is not identical to semantic relevance. A photograph of a wooden desk may match a wooden floor visually, but a user searching for study desks expects furniture. Combine text relevance and image similarity, and diversify near-identical candidates. For teaching, use score = 0.5 × text relevance + 0.3 × visual similarity + 0.2 × explicit interest match, with normalized inputs. This is a synthetic formula, not Pinterest's ranking algorithm. A candidate with (0.8, 0.9, 0.5) scores 0.77. Policy eligibility is a hard filter, never a weighted feature. Evaluate useful saves, search satisfaction, diversity and user controls rather than maximizing time spent.


## 12 — Cost

Use hypothetical unit prices, not provider quotes. The following is a partial steady-state monthly estimate after one year of retained uploads; physical storage copies are counted explicitly and should not be double-counted if a managed service already includes redundancy.

| Item | Calculation | USD/month |
|---|---|---:|
| Media storage | 2,190,000 GB × $0.02 | 43,800 |
| Metadata/edge storage | 8,760 GB × $0.10 | 876 |
| CDN delivery | 150,000 GB/day × 30 × $0.02 | 90,000 |
| Origin transfer | 7,500 GB/day × 30 × $0.01 | 2,250 |
| API fleet | 60 × $100 | 6,000 |
| Processing fleet | 12 × $200 | 2,400 |
| Search/index budget | assumed | 8,000 |
| Broker/monitoring budget | assumed | 3,000 |
| Total | partial estimate | 156,326 |

This excludes backup storage, request charges, moderation staff, training, taxes and realistic GPU benchmarking. The 12 processing instances are a placeholder budget, not validated sizing. Media delivery dominates this model: reducing average delivered bytes by 20% reduces CDN transfer cost by $18,000/month at unchanged traffic and price. It may also reduce image quality, so compare quality and accessibility before changing variants. Increasing cache hit ratio reduces origin transfer but not total CDN delivery charges under this pricing model.


## 13 — Security

Authenticate users and services; enforce board roles on every mutation and Pin policy on every read. A private board's name, membership, save edges and thumbnails must not enter public search documents or public graph features. Check both board and Pin access before rendering a board item. A collaborator cannot elevate their own role. Audit membership changes and provide a clear revoke operation.

Validate uploaded media using bounded decoders, content-type checks and size limits. Strip unnecessary metadata such as location coordinates. Store originals privately and issue narrowly scoped upload grants. Treat external source URLs as untrusted: validate schemes, avoid fetching internal network addresses and use an isolated fetch service if previews are supported. Sanitize descriptions and render links safely. Rate-limit abuse without treating popularity alone as wrongdoing.

Provide reporting, review and appeal paths. Keep moderation state versioned and enforce it independently of recommendation scores. Protect private query images with limited retention and access controls. Offer personalization opt-out, deletion and age-appropriate discovery safeguards. Avoid using sensitive inferred traits for ranking. Log IDs and decision codes rather than raw private images or query text. Encrypt data in transit and at rest; rotate credentials and test restoration with deletion tombstones.


## 14 — Observability

| Signal | Purpose |
|---|---|
| Board API p95/p99 and errors | User-facing SLO |
| Save conflicts and duplicate rate | Retry correctness |
| Oldest outbox/job age | Processing delay |
| Publication-to-index lag | Discovery freshness |
| ANN recall@K on labeled sample | Retrieval quality |
| Shard timeout and fallback rate | Search resilience |
| Policy denials and unavailable checks | Safety and reliability |
| CDN byte hit ratio and origin egress | Cost and performance |
| Deletion propagation age | Lifecycle compliance |
| Model version mismatch count | Rollout integrity |

Use correlation IDs across upload, Pin creation, jobs and index events. A trace must distinguish durable commit from later projection completion. Alert when p95 indexing lag exceeds 60 seconds for a sustained window, when oldest jobs grow despite stable demand, or when any unauthorized result is detected in synthetic tests. For availability, 99.95% over a 30-day month allows 21.6 minutes of unavailability under a time-based approximation; request-based SLOs should use actual request counts. Review error-budget burn before major index migrations. Measure search quality on representative categories and languages, not only aggregate averages.


## 15 — Simulation

The simulation models the asynchronous media pipeline and discovery safety gates, not actual image inference. Default peak input is 116 Pins/s, four jobs per Pin, 10% retry overhead, 12 workers and 50 attempts/s per worker. Use one-second ticks and a FIFO queue with deterministic arrivals. The default 511 attempts/s fits 600 attempts/s capacity. A 60-second worker outage accumulates 30,660 attempts and takes 345 ideal seconds to drain after recovery.

Show a Pin state machine (DRAFT → PROCESSING → READY → PUBLISHED or REJECTED; DELETED is terminal), a queue chart, unique job completion counter, board edge table, candidate ranking table and policy gate. Distinguish processing attempts from unique completions. The simulation can use a deterministic list of job identities, including duplicate attempts; only the first successful completion of each identity advances publication readiness. An index projection may lag, but a deleted or private candidate must never appear in the final response. Use synthetic vectors and images only. Full controls, scenarios and acceptance tests are in simulation-spec.md.


## 16 — Design Challenge

A popular design collection receives ten times its usual saves while a new embedding model is being rolled out. The board owner changes visibility to private, and a regional replica is behind. Design a response that preserves board access rules, keeps ordinary search available and avoids losing committed saves.

A strong solution separates authoritative board state from public graph projections, fences ownership, invalidates the public graph edge set, checks current policy before hydration and pauses uncertain reads. It also isolates backfill capacity from live indexing, uses a matching model/index pair, and provides text fallback. Quantify the queue recovery using the simulation defaults, explain why tenfold save traffic is not the same as tenfold image processing traffic, and identify which metrics prove recovery. Evaluate privacy invariants before latency optimizations. An alternative design may use a globally consistent board database if its latency and cost are justified.


## 17 — AI Interview

| Question | Expected reasoning |
|---|---|
| 1. Why separate Pins from saves? | Shared media and independent board membership |
| 2. How prevent duplicate saves? | Unique edge, transaction and idempotency |
| 3. Why use ANN? | Avoid full corpus scan; measure recall trade-off |
| 4. How combine text and image search? | Bounded candidate merge and relevance reranking |
| 5. How handle private boards? | Current ACL and exclusion from public graph |
| 6. What if a deleted Pin remains indexed? | Tombstone and final policy gate |
| 7. How roll out embeddings? | Parallel versioned indexes and rollback |
| 8. How handle worker retries? | Deterministic job keys and idempotent completion |
| 9. How scale a popular board? | Paged/bucketed edges and independent projections |
| 10. What happens during region failure? | Fencing, replication lag and reconciliation |
| 11. How reduce delivery cost? | Right-sized variants and measured cache behavior |
| 12. How evaluate discovery responsibly? | Relevance, diversity, satisfaction and privacy controls |

Ask the learner to explain one failure sequence and calculate recovery rather than merely name components. Accept alternative technologies when the same invariants and measurable targets are met.


## 18 — Architecture Score

| Dimension | Weight | Evidence expected |
|---|---:|---|
| Requirements completeness | 10 | Scope and measurable targets |
| Scalability | 15 | Partitioning, ANN and capacity math |
| Reliability | 15 | Outbox, retries, failover and recovery |
| Latency and performance | 10 | Budgets, CDN and bounded retrieval |
| Data design and consistency | 15 | Unique edges, versions and ownership |
| Security | 10 | Current policy, private data and deletion |
| Cost efficiency | 10 | Transparent units and alternatives |
| Trade-off justification | 10 | Reasoned choices and limitations |
| Observability and operations | 5 | SLOs, metrics and alerts |
| Total | 100 | |

Score each dimension 0–4: 0 missing/incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(weight × score / 4). For example, scalability at level 3 earns 11.25 of 15. Do not assign a production readiness score without evidence from implementation and testing. Any demonstrated unauthorized disclosure requires correction regardless of numerical score. The rubric evaluates learner reasoning, not Pinterest's real infrastructure.

