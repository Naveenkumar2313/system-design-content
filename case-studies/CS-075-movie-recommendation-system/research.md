# CS-075 — Design Movie Recommendation System

> **Content status:** Educational reference design. This case proposes a movie/TV recommendation system and does not claim to describe the proprietary infrastructure or ranking models of Netflix, Prime Video, Disney+, or another named platform.
>
> **Source alignment:** The catalogue identifies this as Case 75 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-075 |
| System name | Movie and TV recommendation system |
| Real-world reference | Netflix, Prime Video, Disney+, and other streaming catalogs are illustrative comparisons |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 75 |
| Difficulty | Intermediate |
| Short description | A profile-specific hybrid recommendation system combining collaborative filtering, content metadata, explicit ratings, implicit watch behavior, candidate retrieval, ranking, licensing/age filters, row diversity, and continue-watching state. |
| Primary users | Subscribers/profiles, catalog editors, recommendation operators |
| Key concepts | Collaborative filtering, content-based filtering, matrix factorization, embeddings, explicit ratings, implicit feedback, hybrid ranker, catalog eligibility |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Recommendations operate for separate profiles under one account.
- Catalog items include movies and series/episodes, genre, cast, year, language, region, maturity, ratings, franchise, and availability.
- Engagement includes watches, completion, rating, replay, add-to-list, preview, search, pause, skip, and dislike/not interested.
- Regional licensing, subscription, age, and parental controls are mandatory eligibility constraints.
- All scale figures are illustrative.

---

## 01 — Story

A subscriber chooses a profile. The recommendation service loads profile preferences, watch/rating/add-list history, language, maturity, region, subscription, and recent context. It does not mix profiles' history unless a product explicitly offers account-level discovery.

Candidate services retrieve titles through personalized content/behavioral embeddings, collaborative neighbors, genre/topic clusters, actor/director/creator affinity, trending/popular catalog, fresh releases, search history, and continue-watching. Series candidates represent a season/episode or next-episode item according to catalog policy.

Feature and eligibility services enrich each title and remove unavailable/license-expired, age-ineligible, blocked, completed, or already-downlisted items. A lightweight ranker and deep ranker optimize predicted rating, watch completion, retention, novelty, and session relevance. A row-building/post-ranking stage creates shelves such as Because You Watched, Trending, New Releases, and Continue Watching.

The result is exposed with titles and asset IDs. Preview/play/list/rating events enter a durable event pipeline. Batch and nearline jobs update embeddings and profile/catalog features. Catalog, licensing, maturity, and experiment changes trigger re-ranking or cache invalidation.

### Actors

1. **Subscriber/profile:** Watch/rate/list/search/preview/hide.
2. **Catalog/licensing:** Title, episode, genre, region, maturity, window.
3. **Recommendation API:** Profile/context/request/cursor/row.
4. **Collaborative filtering:** User/item co-rating/embedding.
5. **Content filtering:** Genre/cast/topic/language/catalog similarity.
6. **Candidate orchestrator:** Merge/dedup/source limits.
7. **Feature/ranker:** Profile/title/context/series features.
8. **Eligibility/shelf builder:** License/age/row/variety/diversity.
9. **Event pipeline:** Playback/rating/list/search outcomes.
10. **Training/experiment:** Offline model, validation, rollout.

### Core journey

1. Select profile/account/region.
2. Load profile preferences/history/parental state.
3. Retrieve candidates from multiple sources.
4. Apply mandatory catalog/license/maturity filters.
5. Feature and rank candidate titles/episodes.
6. Post-rank into varied shelves.
7. Return title IDs and row metadata.
8. Record impressions/actions.
9. Update profile/session/interaction features.
10. Retrain or refresh embeddings/models.

### Problem boundaries

This case covers catalog-aware movie/TV recommendation, profiles, collaborative/content-based/hybrid ranking, continue watching, rating/implicit behavior, regional licensing, diversity, cold start, training, serving, and monitoring. It does not claim proprietary provider ranking or a complete catalog ingestion/ad system.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Profile-specific histories/preferences | Must |
| FR-02 | Movies/TV/episode catalog metadata | Must |
| FR-03 | Collaborative filtering | Must |
| FR-04 | Content-based filtering | Must |
| FR-05 | Hybrid candidate/ranking | Must |
| FR-06 | Explicit rating/implicit watch feedback | Must |
| FR-07 | Continue watching/resume/next episode | Must |
| FR-08 | Trending/popular/new release candidates | Must |
| FR-09 | Search and title/actor/director similarity | Must |
| FR-10 | Regional/license/subscription/age filter | Must |
| FR-11 | Not interested/blocked/parental controls | Must |
| FR-12 | Personalized shelves/row diversity | Must |
| FR-13 | Retraining/model rollout/experiments | Must |
| FR-14 | Cold-start user/title handling | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Recommendation latency | p95 below 500 ms warm |
| NFR-02 | Availability | 99.95% recommendation API |
| NFR-03 | Profile isolation | No cross-profile history leakage |
| NFR-04 | Catalog eligibility | Strong/authoritative license checks |
| NFR-05 | Scale | hundreds millions profiles/users |
| NFR-06 | Consistency | eventual features/ranking; strong policy |
| NFR-07 | Freshness | nearline hours/minutes for session |
| NFR-08 | Diversity | shelf/genre/franchise/episode constraints |
| NFR-09 | Privacy | profile data minimized/encrypted |
| NFR-10 | Observability | row, rank, feedback, license, drift |

### Out of scope

Named-provider ranking formulas, exact catalog scale, ad targeting, complete billing, codec/CDN delivery.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered accounts | 500 million |
| Profiles | 1 billion |
| Catalog titles/episodes | 100 million |
| Peak recommendation RPS | 2 million |
| Candidates/request | 1,000–5,000 |
| Rating/watch events/s | 2 million |
| Regional catalog regions | 50 |
| Row count/page | 10–30 |

### Back-of-envelope calculations

- 2 million RPS × 1,000 candidates = potentially 2 billion candidate records/request? Candidate retrieval/ranking is staged.
- 100 million catalog items × embeddings/metadata requires sharded retrieval and storage.
- 2 million events/s requires partitioned streams and bounded batch/nearline feature processing.
- 1 billion profiles requires profile-scoped cache/feature stores and sparse history.

### Capacity implications

Catalog/licensing indexes are regional. Candidate stores use cache/ANN/shards. Ranker services scale horizontally. Profile history and session features use low-latency stores. Training uses offline warehouse/feature data.

---

## 04 — Naive Architecture

One database stores profile ratings and a formula loads all catalog titles and sorts by popularity.

**Problems**

- Catalog scan.
- Profile/region/license mixed incorrectly.
- Ratings become sparse.
- No TV episode/series logic.
- No cold start or diversity.
- No continue-watching or session feedback.

### Naive architecture diagram

See `architecture.png`.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Catalog scan | latency | indexes/ANN/candidate |
| Sparse ratings | poor CF | hybrid/content/session |
| Cold profile | weak personalization | cold-start/profile defaults |
| Cold title | never found | content/fresh/trending |
| Profile mix | privacy/preference leak | profile key/isolation |
| License stale | unavailable title | authoritative eligibility |
| Series row issue | wrong episode | title/season/next episode |
| Franchise saturation | low variety | row/franchise caps |
| Continue stale | wrong resume | authoritative progress |
| Popularity bias | low discovery | exploration/diversity |
| Feedback bias | bad label | exposure/position features |
| Ranker overload | latency | cascade/timeout/cache |

---

## 06 — Architecture Evolution

### V1 — Catalog popularity

Trending/genre and profile-independent shelves.

### V2 — Collaborative/content candidates

User/item co-rating and catalog similarity.

### V3 — Hybrid candidate/ranking

Merged sources, feature store, deep ranker.

### V4 — Profile/series/license

Separate profile history, episodes, region, maturity.

### V5 — Row-building/diversity

Because/continue/trending/new shelves with caps.

### V6 — Online/offline learning

Batch/nearline feedback, experiments, drift, fallback.

### Proposed architecture

1. Profile request loads profile-specific context.
2. Eligibility checks region/license/subscription/maturity.
3. Candidate sources run collaborative/content/trending/fresh/search/continue.
4. Candidate merger deduplicates and caps.
5. Feature store enriches profile/title/context/series.
6. Ranker predicts rating/watch/add/retention.
7. Shelf builder applies diversity/franchise/episode constraints.
8. API returns titles/row/continue state.
9. Events update watch/rating/list/profile features.
10. Training/experiments validate and deploy models.

See `architecture-evolved.png`.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Recommendation/catalog/ranker traffic |
| TBD | Recommendation API | Profile/context/row/cursor |
| TBD | Profile/Preference | Profile history/settings/parental |
| TBD | Catalog/Licensing | Title/episode/region/availability |
| TBD | Collaborative Engine | Matrix/user-item/embedding |
| TBD | Content Engine | Genre/cast/topic/language/vector |
| TBD | Candidate Orchestrator | Source merge/dedup/cap |
| TBD | Feature Store | Profile/title/context/series features |
| TBD | Ranker | Rating/watch/list/retention score |
| TBD | Continue-Watching | Resume/next episode/state |
| TBD | Shelf Builder | Row types/diversity/franchise |
| TBD | Event Pipeline | Rating/watch/list/search/preview |
| TBD | Training Platform | Dataset/model validation |
| TBD | Experiment Service | Model/row guardrails/rollback |
| TBD | Monitoring | Quality/drift/license/latency |

### Candidate stages

| Source | Example candidate count | Purpose |
|---|---:|---|
| Collaborative | 500–2,000 | Similar profile behavior |
| Content | 500–2,000 | Genre/cast/topic/vector |
| Continue watching | 20–100 | Resume/next episode |
| Search/history | 100–500 | Explicit/session |
| Trending/fresh | 200–1,000 | Popularity/releases |
| Merged/eligible | 500–3,000 | Policy/dedup |
| Ranked/page | 20–100 | Shelf output |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/v1/recommendations/home?profile=` | Personalized shelves |
| GET | `/v1/recommendations/rows/{row}` | Row page |
| GET | `/v1/recommendations/similar/{title}` | Similar title |
| POST | `/v1/recommendations/events` | Watch/rating/list/preview |
| POST | `/v1/recommendations/feedback` | Hide/not interested |
| GET | `/v1/profiles/{id}/continue` | Resume/next episode |

### Illustrative data model

**profile_preferences**

| Field | Type | Purpose |
|---|---|---|
| profile_id | ID | Profile key |
| genres/languages | sets | Preference |
| maturity | enum | Parental policy |
| disliked/blocked | sets | Negative |
| embedding_version | ID | Model compatibility |
| updated_at | timestamp | Feature freshness |

**catalog_titles**

| Field | Type | Purpose |
|---|---|---|
| title_id | ID | Movie/series |
| type | enum | Movie/series/episode |
| genres/cast/topic | fields | Content features |
| maturity/language/year | fields | Filter |
| franchise/series | IDs | Diversity |
| embedding | vector | Content similarity |

**title_availability**

| Field | Type | Purpose |
|---|---|---|
| title_id | ID | Title |
| region | ISO | Region |
| plan_entitlement | enum/set | Subscription |
| available_from/until | timestamp | Window |
| episode/asset state | enum | Eligible |

**profile_interactions**

| Field | Type | Purpose |
|---|---|---|
| event_id | UUID | Idempotent |
| profile/title/episode | IDs | Scope |
| action | enum | Play/complete/rate/list/skip |
| rating/watch_ms | fields | Label |
| position/context | fields | Bias |
| occurred_at | timestamp | Event |

---

## 08 — Data Flow

### Home recommendation

1. Profile API loads profile/region/maturity/history.
2. Catalog/licensing returns eligible title/episode set.
3. Collaborative/content/trending/fresh/continue sources run.
4. Candidate merger deduplicates and applies hard filters.
5. Feature store enriches profile/title/series/context.
6. Ranker predicts rating/watch/list/retention.
7. Shelf builder adds row types/diversity/franchise caps.
8. API returns title IDs, continue state, and cursor.

### Rating and watch feedback

1. Profile event includes profile/title/episode/action/idempotency.
2. Event pipeline validates profile/account and policy.
3. Rating/watch/list updates profile features.
4. Batch pipelines retrain/user/item factors.
5. Continue-watching and next episode update authoritatively.
6. Negative feedback removes/block candidates.

### Training

1. Interaction datasets join user/profile/item/features/exposure.
2. Matrix/user/item/content models train offline.
3. Time and region splits validate generalization.
4. Ranker/shelf model validates guardrails.
5. Registry deploys versioned model/feature policy.
6. Experiment/monitoring determines rollout/rollback.

### Search and similar

1. Query/title event retrieves semantic/content candidates.
2. Collaborative users/items add alternate candidates.
3. Eligibility/series/episode constraints filter.
4. Ranker combines intent, freshness, and profile.

See `data-flow.md`.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Profile store outage | latency/miss | safe profile cache/fail closed |
| Licensing stale | mismatch | authoritative recheck/deny |
| Catalog stale | freshness | regional fallback/reindex |
| Candidate outage | timeout | source omit/cache |
| Ranker timeout | p95/error | light rank/cache |
| Feature miss | miss metric | defaults/last-known |
| Continue stale | progress mismatch | authoritative position |
| Rating pipeline lag | lag metric | replay/batch |
| Model drift | quality guardrail | fallback/rollback |
| Cold profile | sparse history | profile defaults/popular |
| Cold title | no interactions | content/fresh source |
| Cross-profile leak | audit/test | isolate/cache key |

---

## 10 — Scaling

### Candidate retrieval

Collaborative, content, continue, search, and trending sources run concurrently. Candidate stores are sharded by profile/title/region. ANN indexes are replicated regionally.

### Ranker cascade

Light rankers prune to hundreds. Deep rankers score fewer items. Feature lookup batches profile/title/episode. Shelf builder applies low-cost row constraints.

### Catalog and licensing

Regional catalog indexes partition by region/title/plan/maturity. Playback entitlement and recommendation eligibility share versioned availability state.

### Training

Matrix/content models train offline. Nearline profile features update after watch/rating/list. Batch retraining uses time and region splits. Sparse features are compressed/partitioned.

### Profile isolation

Profile IDs are cache/store keys. Account-level features are never mixed into profile history unless explicitly allowed.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Collaborative | behavior discovery | cold/sparse |
| Content-based | explainable/cold | filter bubble |
| Matrix factorization | dense patterns | stale retraining |
| Deep ranker | precision | cost/latency |
| Strong licensing | compliance | cache/availability complexity |
| Session feedback | freshness | overfit |
| Explicit ratings | clear label | sparse |
| Implicit watch | scale | noisy |
| Dense row | variety | weaker relevance |
| Account cache | reuse | profile leakage risk |

---

## 12 — Cost

### Cost drivers

- Candidate/ANN/catalog/rank services.
- Feature and profile stores.
- Training data, matrix/content/deep models.
- Rating/watch/event pipelines.
- Regional catalog/licensing replicas.
- Shelf/ranker caching and monitoring.

### Estimation worksheet

Let `R` = recommendation RPS, `C` = candidates/request, `P` = profiles, `E` = interaction events/s.

- Candidate cost ≈ `R × C`.
- Feature cost ≈ `R × C × profile/title lookups`.
- Ranker cost ≈ `R × ranked_candidates`.
- Event cost ≈ `E × retention × partition`.
- Training cost = events/features × model passes.

Use provider ANN/feature/model/storage pricing.

---

## 13 — Security

- Profile isolation and account authorization.
- Encrypt profile/watch/rating/PII.
- Region/license/maturity/parental controls before and after rank.
- Rate-limit event/rating/search APIs.
- Detect rating bots/fake watch labels/account abuse.
- Audit model/catalog/license/parental changes.
- Support profile history deletion/export.
- Do not cache private profile candidate responses under account key.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Serving | RPS, latency, timeout, fallback |
| Candidate | source count/dedup/filter |
| Eligibility | license/maturity/region deny |
| Ranker | stage, model, score, output |
| Shelf | diversity/franchise/repetition |
| Continue | resume/next episode freshness |
| Feedback | rating/watch/list/preview/skip |
| Training | label quality/model drift |
| Privacy | cross-profile/cache/audit |

Propagate profile/request/title/row/model/experiment IDs. Redact PII and watch history. Alert on license mismatch, cross-profile cache, rank fallback, candidate miss, continue stale, row diversity drop, event lag, model drift, and latency.

---

## 15 — Simulation

### Learning objective

Demonstrate collaborative/content/hybrid candidates, profile isolation, continue watching, rating/watch feedback, licensing/maturity, row diversity, training, cold start, and drift.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 500000000 | 10000 | 2000000000 |
| recommendation_rps | Recommendation RPS | Slider | 2000000 | 1 | 50000000 |
| catalog_titles | Catalog titles/episodes | Slider | 100000000 | 10000 | 1000000000 |
| candidates_per_request | Candidates/request | Slider | 3000 | 100 | 100000 |
| interaction_events_per_second | Interaction events/s | Slider | 2000000 | 1 | 100000000 |
| region_count | Regions | Slider | 50 | 1 | 100 |
| cold_profile_ratio | Cold profile ratio | Slider | 0.2 | 0 | 1 |
| diversity_weight | Diversity weight | Slider | 0.2 | 0 | 1 |

### Required scenarios

1. Cold profile/genre defaults.
2. Cold title/content candidate.
3. Collaborative candidate/user similarity.
4. Region/license/maturity deny.
5. Continue watching/next episode.
6. Cross-profile isolation.
7. Rating and implicit watch feedback.
8. Franchise/genre row saturation.
9. Search/similar title.
10. Ranker/feature/eligibility failure.
11. Expired license/purge.
12. Model drift/experiment rollback.

### Acceptance checks

- Profile history is isolated.
- License/maturity/plan filter before playback and rank.
- Series/episode continue state is correct.
- Rating and watch events produce separate labels.
- No duplicate franchise/genre row.
- Cold-start fallback is useful.
- Values are estimates.

See `simulation-spec.md`.

---

## 16 — Design Challenge

Design a movie/TV recommendation system for 500 million accounts, 1 billion profiles, 100 million titles/episodes, 2 million recommendation RPS, and 50 regions.

**Learner deliverables**

1. Requirements/capacity.
2. Profile/catalog/license.
3. Collaborative/content/hybrid.
4. Candidate/ranking.
5. Continue/next episode.
6. Row diversity/parental.
7. Training/experiment.
8. Cold start/drift.
9. Privacy/security.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Collaborative vs content-based? | Similar behavior vs metadata |
| Q02 | Beginner | Why profiles are separate? | Preferences/privacy/parental isolation |
| Q03 | Intermediate | How is continue watching ranked? | Authoritative progress/episode/availability |
| Q04 | Intermediate | How are ratings used? | Explicit sparse labels/features |
| Q05 | Intermediate | How are watch events used? | Dense implicit completion/skip |
| Q06 | Intermediate | How is cold start handled? | Profile defaults/fresh/popular/content |
| Q07 | Advanced | How does matrix factorization work? | Low-rank profile/title embeddings |
| Q08 | Advanced | How is hybrid ranking performed? | Candidate merge plus multi-objective score |
| Q09 | Advanced | How are licenses enforced? | Region/title/plan/window before rank/play |
| Q10 | Advanced | How are row shelves diversified? | Genre/franchise/episode/cap/re-ranking |
| Q11 | Advanced | How are exposure biases handled? | Position/context and watch-completion labels |
| Q12 | Advanced | How is episode continuity handled? | Next episode/season/watched state |
| Q13 | Advanced | How is model drift detected? | Offline/online guardrails and holdouts |
| Q14 | Advanced | How is cross-profile leakage prevented? | Profile keys/auth/cache/store isolation |
| Q15 | Advanced | Which consistency differs? | Entitlement strong; features/ranking eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Profiles/catalog/RPS/events |
| Architecture/data flow | 15 | Profile/catalog/candidates/rank |
| Collaborative/content/hybrid | 20 | CF/content/embedding/ranker |
| Catalog/licensing/profile | 20 | Region/maturity/plan/episode |
| Continue/shelf/diversity | 15 | Resume/next/rows/franchise |
| Training/security/reliability | 10 | Training/experiment/audit/failover |
| Observability/cost | 10 | Metrics/latency/cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
