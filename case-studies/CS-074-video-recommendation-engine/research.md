# CS-074 — Design Video Recommendation Engine

> **Content status:** Educational reference design. This case proposes a video recommendation engine and does not claim to describe the private infrastructure or ranking models of YouTube, Netflix, TikTok, Instagram, or another named platform.
>
> **Source alignment:** The catalogue identifies this as Case 74 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-074 |
| System name | Large-scale personalized video recommendation engine |
| Real-world reference | YouTube, Netflix, TikTok, Instagram are illustrative comparisons |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 74 |
| Difficulty | Intermediate |
| Short description | A low-latency recommendation system combining candidate retrieval, embeddings, feature enrichment, ranking, policy filtering, diversity/repetition control, training, nearline feedback, experimentation, and monitoring. |
| Primary users | Viewers, creators, catalog editors, ML/platform operators |
| Key concepts | Candidate generation, retrieval, embeddings, ranker, watch history, features, online feedback, diversity, safety, experimentation |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- User interactions include watch, completion, replay, skip, like, dislike, share, save, hide, follow, and search.
- Video catalog provides title, topic, language, creator, duration, quality, age, freshness, region, license, and safety state.
- The serving path separates candidate retrieval from deep ranking and policy filtering.
- Offline training, streaming feature updates, and nearline ranker updates are distinct.
- All scale and latency values are illustrative.

---

## 01 — Story

A viewer opens a video home or Shorts/Reels feed. The recommendation gateway receives account, profile, device, region, session, context, and a requested page size. A feed policy service verifies privacy, age, license, region, safety, and blocked or muted creators.

A candidate-generation stage retrieves broad but relevant items from follow/subscription sources, collaborative and content embeddings, trending/fresh sources, search/history neighbors, and exploration. Candidate counts often range from hundreds to thousands; each source contributes a bounded and de-duplicated set.

A feature service enriches candidates with user, video, creator, cross-feature, freshness, and context features. A lightweight ranker removes obvious low-quality candidates, and a deep ranker scores watch likelihood, watch time, engagement, satisfaction, and negative-action risks. A final policy, diversity, novelty, repetition, and constraint pass produces the page.

Watch, skip, completion, like/share, hide/report, and search events enter a durable event stream. Batch pipelines update historical features and training examples, streaming pipelines update session/recent features, and offline jobs train or validate ranking models. Experimentation controls expose model variants and measure outcome quality.

### Actors

1. **Viewer/profile:** Context, feed, interactions, preferences.
2. **Catalog:** Video metadata/topic/creator/audio/quality.
3. **Policy/safety:** Age/license/region/moderation/privacy.
4. **Candidate retrieval:** Follow, embeddings, trending, fresh, search.
5. **Feature store:** User/video/creator/context/session features.
6. **Ranker:** Lightweight/deep multi-objective score.
7. **Post-ranker:** Diversity, novelty, repetition, constraints.
8. **Event pipeline:** Watch/engagement/search/negative feedback.
9. **Training:** Offline batch/feature examples/model validation.
10. **Experimentation:** Allocation, metrics, rollback.
11. **Monitoring:** Quality, latency, bias, drift, abuse.

### Core journey

1. Request page with identity/context.
2. Apply mandatory policy state.
3. Retrieve candidates from multiple sources.
4. Deduplicate and filter blocked/expired/unavailable videos.
5. Enrich with feature stores/session context.
6. Lightweight ranker and deep ranker score.
7. Post-rank for diversity/noversity/constraints.
8. Return IDs/cursor/cache hints.
9. Record impressions and interactions.
10. Update features, training, experiment metrics.

### Problem boundaries

This case covers candidate retrieval, embeddings/features/ranking, serving, feedback, training, safety/diversity, experimentation, and drift. It does not claim the proprietary recommendation model or data of any named platform.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Personalized home/feed recommendations | Must |
| FR-02 | Subscription/follow candidate source | Must |
| FR-03 | Similar-item and embedding retrieval | Must |
| FR-04 | Trending/fresh/local candidate source | Must |
| FR-05 | Watch/search/engagement feature updates | Must |
| FR-06 | Multi-stage ranking | Must |
| FR-07 | Safety/age/region/license filtering | Must |
| FR-08 | Diversity/novelty/creator/topic caps | Must |
| FR-09 | Dedupe and hidden/blocked filtering | Must |
| FR-10 | Batch and nearline model updates | Must |
| FR-11 | Experiment/variant allocation | Must |
| FR-12 | Monitoring and quality review | Must |
| FR-13 | Cold-start creator/user handling | Must |
| FR-14 | Negative feedback and reporting | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Recommendation latency | p95 below 300 ms warm |
| NFR-02 | Availability | 99.95% candidate/rank API |
| NFR-03 | Freshness | nearline minutes; batch daily/hourly |
| NFR-04 | Scale | hundreds millions users; billions candidates |
| NFR-05 | Consistency | eventual features/rank; strong policy |
| NFR-06 | Privacy | profile/child/data minimization |
| NFR-07 | Safety | policy/abuse/filter at retrieval and output |
| NFR-08 | Cost | candidate/ranker compute bounded |
| NFR-09 | Diversity | measurable novelty/topic/creator |
| NFR-10 | Observability | impressions/click/quality/latency/drift |

### Out of scope

Exact proprietary ranking, personalization definitions, ad auction, full model training framework, and confidential platform data.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| DAU | 500 million |
| Peak recommendation RPS | 5 million |
| Video catalog | 10 billion |
| Candidate sources | 8–12 |
| Candidates retrieved/request | 2,000 |
| Ranked/page | 20–100 |
| Interaction events/s | 5 million |
| Feature snapshots | billions |

### Back-of-envelope calculations

- 5 million RPS × 2,000 candidates = potentially 10 billion candidate evaluations/request? Candidate retrieval and rank processing must be staged and cached.
- Catalog 10 billion × feature/embedding storage requires shard, ANN index, tiered storage, and lifecycle.
- 5 million events/s require partitioned streaming, feature aggregation, and bounded training examples.
- A deep ranker over 2,000 candidates is too costly; stage count is 2,000→200→50→page.

### Capacity implications

ANN and key-value stores are regional. Candidate retrieval is cacheable but policy and session-sensitive. Ranker services scale horizontally with model batching. Feature stores use low-latency reads and streaming/batch writes.

---

## 04 — Naive Architecture

One database stores every user's watch history. A feed server loads all videos and sorts them with a formula or database query.

**Problems**

- Catalog table scan.
- No candidate retrieval or ANN.
- Cold-start and sparse history fail.
- Safety/policy becomes inconsistent.
- Deep ranker cannot scale.
- Popularity dominates and ignores diversity.

### Naive architecture diagram

See `architecture.png`.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Catalog scan | latency | ANN/key/candidate store |
| Cold user | poor rec | follow/popular/fresh/explore |
| Cold video | invisible | fresh/explore/content source |
| Filter after rank | waste/unsafe | mandatory pre/post filter |
| Popularity bias | low discovery | exploration/topic balance |
| Feedback loop | homogenization | diversity/negative/holdout |
| Feature lag | stale | streaming + batch features |
| Hot user | feature overload | partition/cache |
| Impression bias | bad label | exposure-aware training |
| Duplicate | poor page | stable dedup |
| Negative content | safety risk | policy score gate |
| Ranker overload | latency/cost | cascade/ranker batching |

---

## 06 — Architecture Evolution

### V1 — Popularity and chronology

Trending/following SQL or cache.

### V2 — Candidate sources

Follow, collaborative, content, search, fresh, trending.

### V3 — Two-stage ranking

Candidate retrieval plus lightweight/deep rank.

### V4 — Feature store/session

User/video/creator/context features and nearline updates.

### V5 — Policy/diversity/experiment

Safety, region, maturity, caps, novelty, holdouts.

### V6 — Online and batch learning

Training, validation, model serving, feedback, drift, rollback.

### Proposed architecture

1. Feed service loads policy/session/account state.
2. Candidate services query follow/embedding/trending/fresh/search stores.
3. Candidate merger deduplicates and applies hard filters.
4. Feature service returns low-latency user/video/context features.
5. Lightweight ranker narrows candidates.
6. Deep ranker predicts objectives.
7. Post-ranker applies diversity/novelty/repetition constraints.
8. Serving returns page and impression IDs.
9. Event pipeline trains and updates features.
10. Experiment/monitoring controls model rollout.

See `architecture-evolved.png`.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Recommendation API and ranker traffic |
| TBD | Recommendation API | Request/context/page/cursor |
| TBD | Policy/Safety | Age/region/license/privacy/safety |
| TBD | Candidate Orchestrator | Parallel source retrieval |
| TBD | Follow Source | Subscription/follow/friend candidates |
| TBD | ANN/Embedding Source | Similarity/user-video neighbors |
| TBD | Trending/Fresh | Popularity/fresh/local |
| TBD | Search/History | Query/session/recent neighbors |
| TBD | Feature Store | Batch/stream/nearline features |
| TBD | Lightweight Ranker | Candidate pruning |
| TBD | Deep Ranker | Multi-objective ranking |
| TBD | Post-Ranker | Diversity/caps/novelty/dedup |
| TBD | Event Pipeline | Impression/watch/engagement |
| TBD | Training Platform | Dataset/model validation |
| TBD | Experiment Service | Variant/metrics/holdout |
| TBD | Monitoring/Drift | Quality/bias/latency/errors |

### Candidate stages

| Stage | Candidate count | Purpose |
|---|---:|---|
| Follow/subscription | 100–500 | Explicit relevance |
| Embedding/ANN | 500–2,000 | Semantic/behavioral similarity |
| Trending/fresh | 200–1,000 | Popularity/freshness |
| Search/history | 100–500 | Session/query relevance |
| Merged/policy | 500–2,000 | Dedup/filter |
| Light rank | 100–300 | Cheap score |
| Deep rank | 20–100 | Final objective |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/recommendations/feed` | Retrieve ranked page |
| POST | `/v1/recommendations/candidates` | Debug/internal candidate merge |
| POST | `/v1/recommendations/impressions` | Record exposure/position |
| POST | `/v1/recommendations/events` | Watch/engage/skip/negative |
| POST | `/v1/recommendations/feedback` | Hide/report/not interested |
| GET | `/v1/recommendations/status/{request}` | Serving version/diagnostics |

### Illustrative feature schema

**user_features**

| Field | Type | Purpose |
|---|---|---|
| user/profile_id | ID | Profile scope |
| recent_topics | vector/set | Session/interests |
| watch_history | bounded list | Recent views |
| skip/negative | counters/sets | Avoidance |
| region/age | policy fields | Mandatory context |
| embedding_version | ID | Model compatibility |

**video_features**

| Field | Type | Purpose |
|---|---|---|
| video_id | ID | Primary key |
| embedding | vector | Similarity |
| topic/creator/lang | fields | Retrieval/ranking |
| freshness | timestamp | Freshness |
| quality/safety | fields | Policy/ranking |
| popularity/watch | aggregates | Trending/context |

**interaction_events**

| Field | Type | Purpose |
|---|---|---|
| event_id | UUID | Idempotency |
| request/impression | ID | Attribution |
| user/profile/video | IDs | Training scope |
| position/context | fields | Impression bias |
| action/watch_ms | fields | Label |
| occurred_at | timestamp | Event time |

---

## 08 — Data Flow

### Feed request

1. API loads profile/region/age/privacy/session.
2. Policy service returns mandatory eligibility.
3. Candidate sources run concurrently with deadlines.
4. Orchestrator merges/dedupes/canonicalizes candidates.
5. Hard filters remove unavailable/unsafe/blocked/expired items.
6. Feature store enriches candidate and user features.
7. Light/deep rankers score.
8. Post-ranker applies caps/diversity and page size.
9. Serving records impression IDs and returns cursor.

### Event feedback

1. Client sends impression and interaction event IDs.
2. Event pipeline validates account/profile/video/position.
3. Streaming features update session/recent aggregates.
4. Batch pipeline creates training examples with exposure.
5. Negative feedback removes/block-candidate constraints.
6. Data-quality and model monitoring consume reports.

### Training

1. Example builder joins impression, outcome, features, position.
2. Training removes label leakage and handles exposure bias.
3. Model validation uses time splits and experiment constraints.
4. Model registry stores artifacts, features, and rollout.
5. Serving deploys versioned model and fallback.
6. Quality and safety holdout gates prevent rollout.

### Retrieval

1. Precomputed user/video embeddings are versioned.
2. ANN returns nearest similar candidates.
3. Author/creator/topic indexes add explicit candidates.
4. Candidate cache is scoped for session/privacy.
5. Retrieval timeout falls back to safe cached sources.

See `data-flow.md`.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Candidate source outage | timeout/health | omit/source fallback |
| ANN index stale | freshness/recall | fallback key/index |
| Feature store outage | latency/miss | default/last-known |
| Ranker timeout | p95/error | lightweight/cache fallback |
| Policy service outage | timeout | fail closed |
| Event pipeline lag | consumer lag | buffered/replay |
| Streaming feature stale | freshness | batch fallback |
| Model artifact corrupt | validation/load | prior model |
| Experiment assignment lost | assignment metric | deterministic fallback |
| Feedback loop bias | drift/quality | exploration/holdout |
| Cold-start | sparse store | popularity/fresh/filter |
| Hot catalog key | latency | shard/cache |

---

## 10 — Scaling

### Retrieval

Candidate sources run concurrently and are independently bounded. ANN indexes are sharded and replicated. Fresh/trending stores use TTL and streaming updates. Feed caches contain policy-neutral candidates only or are user/session scoped.

### Ranking cascade

Lightweight model prunes thousands to hundreds. Deep model scores fewer candidates. Feature lookup batches by video and user. Post-ranking is low-complexity to preserve latency.

### Feature store

Batch features are durable and large. Nearline/streaming features are low-latency bounded aggregates. Feature versions prevent ranker/model mismatch.

### Event pipeline

Impressions and outcomes are partitioned by user/video/request. Duplicate event IDs are ignored. Training examples are sampled and retention bounded.

### Model serving

Models deploy by region/version. Model replicas autoscale from RPS/latency. Warm model/artifact/embedding cache reduces startup.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Deep ranker | relevance | cost/latency |
| Cached feed | low latency | stale/policy risk |
| Session feedback | responsive | overfitting/loop |
| Batch features | stable | freshness |
| Streaming features | fresh | complexity/cost |
| Broad candidates | discovery | compute/filter |
| Narrow candidates | latency | diversity |
| Exact popularity | accuracy | popularity bias |
| Exploration | novelty | short-term risk |
| Central model | consistency | cold start/region |

---

## 12 — Cost

### Cost drivers

- Candidate retrieval and ANN serving.
- Feature store reads/writes/replicas.
- Ranker CPU/GPU and feature enrichment.
- Event ingestion, storage, training datasets.
- Model training/inference experiments.
- Batch/stream jobs and monitoring.
- Catalog/embedding storage.

### Estimation worksheet

Let `R` = recommendation RPS, `C` = candidates/request, `F` = feature lookups/candidate, `E` = events/s.

- Candidate work ≈ `R × C`.
- Feature work ≈ `R × C × F`.
- Ranker work ≈ `R × final_candidates`.
- Event cost ≈ `E × retention × partition cost`.
- Training cost = jobs × feature volume × model compute.

Use provider model/ANN/stream/storage prices.

---

## 13 — Security

- Authenticate profile/user and prevent cross-profile candidate leakage.
- Enforce region/age/license/privacy/safety before and after ranking.
- Minimize watch-history PII and provide deletion/export controls.
- Sign inter-service recommendation and model requests.
- Encrypt feature/event/model storage.
- Prevent experiment/model/service abuse.
- Rate-limit event/impression endpoints.
- Audit model/policy/feature/experiment changes.
- Detect data poisoning, bot labels, fake feedback, and scraping.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Serving | RPS, latency, timeout, fallback |
| Candidate | source count, miss, dedup, filter |
| Feature | hit/miss/freshness/drift |
| Ranker | stage count, model/version, score |
| Page | diversity, repetition, novelty |
| Safety | filter, block, false/true result |
| Event | impression, watch, duplicate, lag |
| Experiment | variant, sample, quality, guardrail |
| Training | label quality, drift, offline/online gap |

Propagate recommendation request, impression, candidate, model, policy, and experiment IDs. Redact watch-history PII. Alert on fallback spike, feature misses, safety denial outage, ranker latency, diversity drop, exposure bias, event lag, model drift, and quality regression.

---

## 15 — Simulation

### Learning objective

Demonstrate candidate retrieval, feature serving, ranking cascade, policy/diversity, event feedback, training, experiment, cold start, and failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 500000000 | 10000 | 2000000000 |
| recommendation_rps | Recommendation RPS | Slider | 5000000 | 1 | 50000000 |
| candidates_per_request | Candidates/request | Slider | 2000 | 100 | 100000 |
| catalog_videos | Catalog videos | Slider | 10000000000 | 10000 | 100000000000 |
| interaction_events_per_second | Interaction events/s | Slider | 5000000 | 1 | 100000000 |
| feature_miss_ratio | Feature miss ratio | Slider | 0.01 | 0 | 1 |
| ranker_timeout_probability | Ranker timeout | Slider | 0 | 0 | 1 |
| diversity_weight | Diversity weight | Slider | 0.2 | 0 | 1 |

### Required scenarios

1. Cold user/feed fallback.
2. Cold video/fresh candidate.
3. Follow/ANN/trending merge.
4. Policy/age/license/region filter.
5. Deep ranker timeout.
6. Feature store miss.
7. Impression bias/duplicate event.
8. Negative feedback/hidden creator.
9. Diversity/creator/topic cap.
10. Nearline session feedback.
11. Model drift/experiment rollback.
12. ANN index stale.
13. Event pipeline lag/replay.
14. Safety outage/fail closed.

### Acceptance checks

- Candidate counts and stage count are measurable.
- Policy is enforced before and after ranking.
- No stale private/blocked/rights candidate.
- Duplicate impressions/actions are suppressed.
- Cold-start fallback remains useful.
- Diversity and repetition are measurable.
- Values are estimates.

See `simulation-spec.md`.

---

## 16 — Design Challenge

Design a recommendation engine for 500 million DAU, 5 million RPS, 10 billion videos, 2,000 candidates/request, and 5 million interactions/s.

**Learner deliverables**

1. Requirements/capacity.
2. Candidate source architecture.
3. Feature store/ranking cascade.
4. Policy/diversity/safety.
5. Feedback/training.
6. Experiment/rollout.
7. Cold start/drift.
8. Cost/latency/failover.
9. Privacy/security.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | What is candidate retrieval? | Broad low-cost source of relevant items |
| Q02 | Beginner | Retrieval vs ranking? | Recall breadth versus precision score |
| Q03 | Intermediate | How are cold users handled? | Popular/fresh/follow/explore and context |
| Q04 | Intermediate | How are cold videos handled? | Fresh/topic/creator exploration and quality |
| Q05 | Intermediate | How does ANN differ from ranking? | Vector nearest neighbor versus model score |
| Q06 | Intermediate | Where is policy applied? | Before ranking and as final gate |
| Q07 | Advanced | How does feature freshness work? | Batch plus streaming/nearline |
| Q08 | Advanced | How are impression biases controlled? | Exposure-aware labels and position features |
| Q09 | Advanced | How is diversity enforced? | Topic/creator/repetition caps and re-ranking |
| Q10 | Advanced | How does feedback loop fail? | Popularity/filter bubble and drift |
| Q11 | Advanced | How is ranker cascade cost controlled? | Stage count, batches, timeout, cache |
| Q12 | Advanced | How does model rollout work? | Experiment, holdout, guardrails, rollback |
| Q13 | Advanced | How is event lag handled? | Replay, snapshot, batch reconcile |
| Q14 | Advanced | How is privacy maintained? | Profile scope/minimize/encrypt/delete |
| Q15 | Advanced | Which consistency differs? | Policy strong; features/ranking/metrics eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | DAU/RPS/catalog/events |
| Architecture/data flow | 15 | Candidate/rank/feedback |
| Retrieval/features | 20 | ANN/follow/fresh/feature store |
| Ranking/diversity/safety | 20 | Cascade/policy/caps |
| Training/experiments | 15 | Offline/streaming/holdout |
| Privacy/security/reliability | 10 | Policy/audit/failover |
| Observability/cost | 10 | Metrics/latency/cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
