# CS-095 — Design Product Recommendation System

> **Content status:** Educational reference design. This case proposes a product recommendation system and does not claim to describe the private infrastructure or ranking models of a named commerce provider.
>
> **Source alignment:** The catalogue identifies this as Case 95 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-095 |
| System name | Personalized product recommendation system |
| Real-world reference | Amazon, Flipkart, eBay, and other commerce platforms are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 95 |
| Difficulty | Intermediate |
| Short description | A large-scale commerce recommendation platform for candidate retrieval, collaborative/content models, product features, inventory/price/eligibility, ranking, diversity, personalization, training, and experiments. |
| Primary users | Shoppers, catalog/merchandising, ranking/ML, operators |
| Key concepts | Collaborative filtering, content similarity, candidate retrieval, feature store, ranker, cold start, diversity, eligibility, feedback |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Recommendations include home, frequently bought, similar, recently viewed, cart/wishlist, category, and cross-sell/upsell.
- Catalog eligibility includes stock, region, seller, price, rights, and customer policy.
- Interactions include view, search, cart, wishlist, purchase, return, not interested, and repeat.
- Candidate generation, ranking, policy, shelf-building, and training are separate stages.
- All values are illustrative.

---

## 01 — Story

A shopper opens a home/category/product page or cart. Recommendation API receives profile/session/context/page/catalog region and requests a bounded shelf. Policy service verifies account/region/privacy and eligible catalog.

Candidate sources retrieve similar products, collaborative neighbors, category/brand affinity, recently viewed, wishlist/cart, frequently bought, trending, and fresh products. Each source contributes a bounded set.

Feature service retrieves user/session/product/seller/price/inventory signals. Lightweight ranking prunes candidates and a deep ranker predicts purchase, cart, add/wishlist, margin, and return-risk objectives. Post-ranking enforces availability, diversity, seller/category caps, duplicate, cross-sell, and inventory.

Events include view, click, add cart, purchase, wishlist, remove, return, and not interested. Offline/batch and streaming pipelines update features and models. Experiment service canary-ranks and holdouts.

### Actors

1. **Shopper/profile:** Browse/view/cart/wishlist/purchase.
2. **Catalog/offer:** Product/SKU/category/brand/region.
3. **Inventory/price:** Availability/eligibility/quote.
4. **Candidate orchestrator:** Similar/CF/trending/cart/history.
5. **Feature store:** User/product/session/seller/context.
6. **Ranker:** Multi-objective score.
7. **Post-ranker:** Diversity, cap, duplicate, safety.
8. **Event pipeline:** Click/cart/purchase/return.
9. **Training/experiment:** Dataset/model/guardrail/rollback.
10. **Monitoring:** Quality, latency, drift, fairness.

### Core journey

1. Request recommendation/context.
2. Policy/region/eligibility.
3. Candidate sources.
4. Merge/dedup/filter.
5. Feature/store.
6. Light/deep rank.
7. Post-rank shelf constraints.
8. Return IDs/impressions.
9. Events update features/training.
10. Experiment/monitoring.

### Problem boundaries

This case covers commerce recommendation candidate/rank/features/eligibility/diversity/training/experiment/cold start. It does not claim named-provider models or a complete catalog/search/pricing system.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Home/category/product/cart recommendations | Must |
| FR-02 | Collaborative filtering | Must |
| FR-03 | Content-based similarity | Must |
| FR-04 | Recently viewed/wishlist/cart/frequent | Must |
| FR-05 | Trending/fresh/cross-sell/upsell | Must |
| FR-06 | Catalog/stock/region/price eligibility | Must |
| FR-07 | Multi-stage ranking | Must |
| FR-08 | Diversity/category/seller/duplicate caps | Must |
| FR-09 | Cold-start user/product | Must |
| FR-10 | View/cart/purchase/return feedback | Must |
| FR-11 | Experiment/ranking rollout | Must |
| FR-12 | Negative feedback/hidden product | Must |
| FR-13 | Personalized and anonymous mode | Must |
| FR-14 | Observability/model/audit | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Recommendation latency | p95 below 300 ms |
| NFR-02 | Availability | 99.95% recommendation |
| NFR-03 | Catalog scale | billions SKUs/offers |
| NFR-04 | Consistency | strong eligibility; eventual rank/features |
| NFR-05 | Freshness | nearline minutes/batch |
| NFR-06 | Privacy | profile/session/minimize |
| NFR-07 | Diversity | shelf/brand/category caps |
| NFR-08 | Cold start | fresh/popular/content fallback |
| NFR-09 | Cost | candidate/ranker bounded |
| NFR-10 | Observability | impressions/quality/drift |

### Out of scope

Proprietary recommendation formulas, exact provider models, ad auction, pricing/catalog internals.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| DAU | 300 million |
| Catalog SKUs/offers | 5 billion |
| Recommendation RPS | 5 million |
| Candidates/request | 2,000 |
| Interaction events/s | 5 million |
| Feature lookups/candidate | 10–50 |
| Cold anonymous ratio | 30% |
| Regions | 50 |

### Back-of-envelope calculations

- 5 million RPS ×2,000 candidates = broad 10 billion candidate references/request stage and requires merge limits.
- Deep rank 2,000 candidates is too expensive; stages narrow 2,000→200→50.
- 5 million events/s needs partitioned stream/batch feature.
- 5 billion catalog × embedding/feature storage requires ANN shard/tier.

### Capacity implications

Candidate stores/ANN regional. Feature/ranker cache. Batch/stream feature. Shelf eligibility inventory/region/price.

---

## 04 — Naive Architecture

One database loads all products and sorts by popularity/rating.

**Problems**

- Catalog scan.
- No user/session.
- Cold user/item.
- No inventory/region.
- Popularity bias.
- Deep rank cannot scale.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Catalog scan | latency | candidate/ANN |
| Cold user | weak | popular/fresh/category |
| Cold product | invisible | content/explore |
| Out-of-stock | bad | eligibility first/last |
| Seller bias | trust | seller/quality cap |
| Popularity bias | low diversity | exploration |
| Feedback loop | homogenize | holdout/diversity |
| Feature miss | wrong rank | defaults/last known |
| Hot SKU | overload | shard/cache |
| Privacy | misuse | profile/minimize |
| Duplicate | poor shelf | dedup |
| Rank timeout | delay | cascade/fallback |

---

## 06 — Architecture Evolution

### V1 — Popularity/rating

Global/trending shelves.

### V2 — Candidate sources

CF/content/cart/wishlist/category.

### V3 — Feature/rank cascade

Light/deep ranking.

### V4 — Eligibility/post-rank

Inventory/price/region/seller/diversity.

### V5 — Training/nearline

Interaction/feature/model.

### V6 — Experiment/monitoring

Canary/guardrail/rollback/drift.

### Proposed architecture

1. Request loads profile/session/region.
2. Candidate sources run concurrently.
3. Merge/dedup/eligibility.
4. Feature enrichment.
5. Light/deep rank.
6. Post-rank diversity/constraints.
7. Return shelf/impressions.
8. Event/feature/training.
9. Experiment/guardrail.
10. Rollback/fallback.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Recommendation API/ranker |
| TBD | Recommendation API | Shelf/context/page |
| TBD | Candidate Orchestrator | Source merge/dedup |
| TBD | Collaborative Source | Co-purchase/behavior |
| TBD | Content/ANN Source | Similar/category/brand |
| TBD | Trending/Fresh | Popularity/new |
| TBD | Session/Cart/Wishlist | Personal/intent |
| TBD | Eligibility | Region/stock/price/seller |
| TBD | Feature Store | User/item/context |
| TBD | Light/Deep Ranker | Candidate rank |
| TBD | Post-Ranker | Diversity/caps/dupe |
| TBD | Event Pipeline | View/cart/purchase/return |
| TBD | Training/Registry | Dataset/model |
| TBD | Experiment | Variant/guardrail/rollback |
| TBD | Monitoring | Quality/drift/privacy |

### Candidate stages

| Source | Candidates | Purpose |
|---|---:|---|
| Collaborative | 500–2,000 | Purchase/behavior |
| Content/ANN | 500–2,000 | Similar/category |
| Cart/wishlist/history | 100–1,000 | Intent |
| Trending/fresh | 200–1,000 | Popular/new |
| Merged/eligible | 500–3,000 | Dedup/filter |
| Light rank | 100–300 | Cheap prune |
| Deep rank | 20–100 | Shelf |

### Illustrative API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/recommendations/shelves` | Ranked products |
| POST | `/v1/recommendations/similar/{sku}` | Similar |
| POST | `/v1/recommendations/impressions` | Exposure |
| POST | `/v1/recommendations/events` | View/cart/purchase |
| POST | `/v1/recommendations/feedback` | Hide/not interested |

### Illustrative data model

**user_features**

| Field | Type | Purpose |
|---|---|---|
| account/anonymous | ID | Scope |
| recent/category/brand | fields | Intent |
| cart/wishlist | lists | Candidate |
| purchase/return | aggregate | Rank |
| region/segment/privacy | fields | Eligibility |

**product_features**

| Field | Type | Purpose |
|---|---|---|
| sku/product/seller | IDs | Identity |
| embedding/category/brand | fields | Retrieval |
| price/stock/region | fields | Eligibility |
| popularity/rating/return | fields | Rank |

**interaction_events**

| Field | Type | Purpose |
|---|---|---|
| event_id | UUID | Idempotency |
| request/impression | IDs | Attribution |
| account/sku/context | fields | Training |
| action/position | fields | Label |
| occurred_at | timestamp | Time |

---

## 08 — Data Flow

### Shelf

1. Request loads profile/session/region.
2. Candidate sources run concurrently.
3. Merge/dedup removes invalid.
4. Eligibility/stock/price/region filter.
5. Feature store enriches.
6. Light/deep rank.
7. Post-rank diversity/caps.
8. Return impressions.

### Feedback/training

1. View/cart/purchase/return event.
2. Event pipeline validates exposure/action.
3. Nearline session features.
4. Batch training examples.
5. Model validate/canary.
6. Rollout/rollback.

### Cold start

1. Anonymous or sparse user.
2. Session/cart/query/category source.
3. Popular/fresh/brand fallbacks.
4. Cold SKU content/trending source.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Candidate outage | timeout/health | source omit/fallback |
| ANN stale | freshness/recall | key/fallback |
| Inventory stale | mismatch | fail eligible/recheck |
| Feature miss | miss metric | default/last-known |
| Rank timeout | p95/error | light/cache |
| Eligibility outage | timeout | fail closed |
| Event lag | lag | replay/batch |
| Model corrupt | load/validation | prior model |
| Cold user | sparse | fallback |
| Cold SKU | no behavior | content/fresh |
| Diversity fail | metric | post rank |
| Experiment lost | assignment | deterministic |

---

## 10 — Scaling

### Candidate

Sources run concurrently, bounded, and partitioned. ANN and catalog indexes regional. Eligibility cache includes region/stock/seller.

### Ranking cascade

Light rank prunes; deep rank scores fewer. Feature lookup batches. Post-rank low cost.

### Feature/event

Batch/stream feature stores. Event partition and idempotency. Training sampling.

### Region

Candidate/ranker/feature regional. Model/embedding version. Global/region fallback.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Collaborative | behavior | cold/sparse |
| Content | cold/explain | filter |
| Deep rank | relevance | cost |
| Cached shelf | latency | stale |
| Session feedback | fresh | loop |
| Exploration | diversity | risk |
| Batch feature | stable | delay |
| Strong eligibility | compliance | cache call |
| Wide candidate | recall | compute |
| Central model | consistency | region |

---

## 12 — Cost

### Cost drivers

- Candidate/ANN/catalog reads.
- Feature store/ranker.
- Event/training.
- Model serving.
- Inventory/price eligibility.
- Experiment/monitoring.

### Estimation worksheet

Let `R` = recommendation RPS, `C` = candidates/request, `E` = interaction events/s.

- Candidate work = `R × C`.
- Feature work = `R × C × F`.
- Ranker = `R × ranked`.
- Event = `E × retention`.
- Training = features × model compute.

Use provider ANN/feature/model/storage pricing.

---

## 13 — Security

- Profile/account/session authorization.
- Region/stock/price/seller eligibility.
- Minimize purchase/view PII.
- Signed inter-service and model requests.
- Encrypt feature/event/model.
- Bot/fake interaction/ranking abuse.
- Audit model/feature/experiment.
- Support privacy delete/export.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Serving | RPS/latency/fallback |
| Candidate | source/count/dedup/filter |
| Feature | hit/miss/freshness |
| Ranker | stage/model/score |
| Shelf | diversity/duplicate/seller |
| Eligibility | stock/region/price/seller |
| Event | view/cart/purchase/return/lag |
| Experiment | variant/guardrail/drift |

Propagate request/impression/model/feature/experiment IDs. Redact PII. Alert fallback, feature miss, eligibility outage, rank latency, diversity drop, event lag, model drift.

---

## 15 — Simulation

### Learning objective

Demonstrate candidate, eligibility, ranking, cold start, diversity, interaction feedback, training, experiment, and failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 300000000 | 10000 | 2000000000 |
| recommendation_rps | Recommendation RPS | Slider | 5000000 | 1 | 50000000 |
| catalog_skus | Catalog SKUs/offers | Slider | 5000000000 | 10000 | 100000000000 |
| candidates_per_request | Candidates/request | Slider | 2000 | 100 | 100000 |
| interaction_events_per_second | Interaction events/s | Slider | 5000000 | 1 | 100000000 |
| cold_anonymous_ratio | Anonymous ratio | Slider | 0.3 | 0 | 1 |
| ranker_timeout_probability | Ranker timeout | Slider | 0 | 0 | 1 |
| diversity_weight | Diversity weight | Slider | 0.2 | 0 | 1 |

### Required scenarios

1. Anonymous cold start.
2. Cold SKU/content.
3. CF/content/cart merge.
4. Stock/region/price filter.
5. Ranker timeout.
6. Feature miss.
7. Duplicate/seller/category cap.
8. Not interested/hidden.
9. Purchase/return feedback.
10. Event lag/replay.
11. Model drift/rollback.
12. Region failover.

### Acceptance checks

- Eligibility is enforced.
- Cold start produces useful list.
- Duplicate/seller/category caps work.
- Return/not interested prevents repeats.
- Event exposure/label is deduped.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design product recommendations for 300 million DAU, 5 billion SKUs/offers, 5 million RPS, 2,000 candidates/request, and 5 million interaction events/s.

**Learner deliverables**

1. Requirements/capacity.
2. Candidate sources.
3. Feature/ranking.
4. Eligibility/diversity.
5. Cold start.
6. Event/training.
7. Experiment/rollout.
8. Privacy/security.
9. Cost/failover.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Collaborative vs content-based? | Behavior vs metadata/similarity |
| Q02 | Beginner | Candidate vs ranker? | Recall vs precision |
| Q03 | Intermediate | How is cold user handled? | Session/trending/category/content |
| Q04 | Intermediate | How is cold SKU handled? | Content/fresh/explore |
| Q05 | Intermediate | How is stock handled? | Eligibility before/after rank |
| Q06 | Intermediate | How is price handled? | Feature/eligibility/quote |
| Q07 | Advanced | How are cart/wishlist used? | Intent candidates/session feature |
| Q08 | Advanced | How is return handled? | Negative label/downrank |
| Q09 | Advanced | How is diversity enforced? | Category/seller/caps/post-rank |
| Q10 | Advanced | How is exposure bias controlled? | Position/context/negative labels |
| Q11 | Advanced | How is model rollout done? | Canary/guardrail/holdout |
| Q12 | Advanced | How is ranker timeout handled? | Light/cache fallback |
| Q13 | Advanced | How is privacy maintained? | Profile scope/minimize/delete |
| Q14 | Advanced | How is event lag reconciled? | Replay/batch watermark |
| Q15 | Advanced | Which consistency differs? | Eligibility strong; features/ranking eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | DAU/catalog/RPS/events |
| Architecture/data flow | 15 | Candidate/rank/feedback |
| Retrieval/features | 20 | CF/content/feature store |
| Eligibility/ranking/diversity | 20 | Stock/price/caps/rank |
| Training/experiments | 15 | Offline/stream/guardrail |
| Privacy/security/reliability | 10 | Eligibility/audit/fallback |
| Observability/cost | 10 | Metrics/cost/drift |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
