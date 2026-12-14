# CS-087 — Design Product Search

> **Content status:** Educational reference design. This case proposes a product search platform and does not claim to describe the private infrastructure or ranking models of a named provider.
>
> **Source alignment:** The catalogue identifies this as Case 87 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-087 |
| System name | Large-scale e-commerce product search |
| Real-world reference | Amazon, Flipkart, eBay, and other catalog-search platforms are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 87 |
| Difficulty | Intermediate |
| Short description | A low-latency product search platform for keyword, autocomplete, typo tolerance, filters/facets, sorting, synonyms, personalization, ranking, and near-real-time catalog updates. |
| Primary users | Buyers, merchandisers, search operators, catalog/seller systems |
| Key concepts | Inverted index, analyzers, fuzzy search, autocomplete, facets, ranking, personalization, freshness, index rebuild |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Search spans canonical products, variants/SKUs, seller offers, availability, and region.
- Results require low-latency text, filters, facets, sorting, and personalization.
- Catalog writes are indexed near real-time; search can serve stale snapshots with bounded freshness.
- Typos, synonyms, stop words, language, and category intent require query processing.
- All values are illustrative.

---

## 01 — Story

A shopper types a query. Search gateway normalizes text, detects locale/category/intent, applies typo/tokens/synonyms, validates filters, and creates a request ID. Query service loads catalog/search configuration and executes against regional search shards.

Retrieval stage combines exact title/brand/GTIN/attribute/description matches with fuzzy, prefix, semantic, and category candidates. Ranking stage uses relevance features, availability, seller/offer quality, region/price, freshness, popularity, and optional user context.

Facet engine computes category/brand/color/size/range values while respecting current filters and region. Sorting can be relevance, price, rating, popularity, or distance/promise. Personalized candidates are bounded and policy/eligibility filtered.

Catalog updates enter an event pipeline. Indexing workers transform product/SKU/offer version into search documents. Reindex/snapshot/rollout keeps old and new index generations available. Typo/synonym/boost/blacklist configuration is versioned and cacheable.

Autocomplete uses prefix/trie/edge n-gram/cached popular terms and retrieves category/brand/query suggestions. Typing updates are low-latency and quota-bounded.

### Actors

1. **Shopper/client:** Query/filter/sort/autocomplete/page.
2. **Query gateway:** Auth, locale, quota, tracing, caching.
3. **Query parser:** Tokenize/analyze/normalize/intent.
4. **Autocomplete:** Prefix/trending/category/brand.
5. **Catalog/index:** Product/SKU/offer/search document.
6. **Retrieval:** Text/fuzzy/semantic/category candidate.
7. **Ranker:** Text/relevance/business/personalized.
8. **Facet engine:** Filters/counts/ranges.
9. **Indexer:** Catalog event/transform/rollout.
10. **Ops:** Index health, reindex, config, quality.

### Core journey

1. Query enters gateway.
2. Normalize/parse/typo/synonym/intent.
3. Check cache and autocomplete.
4. Retrieve candidates by text/filters.
5. Fetch availability/offer/price.
6. Rank/personalize/deny/boost.
7. Compute facets and sort.
8. Return IDs/page/cursor/diagnostics.
9. Catalog event updates index.
10. Click/search/zero-result feedback improves ranking.

### Problem boundaries

This case covers product search ingestion, query processing, autocomplete, typo/fuzzy/synonym, filters/facets, ranking, personalization, freshness, and operations. It does not cover general Web search or catalog authoring in full.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Keyword and exact/partial product search | Must |
| FR-02 | Prefix autocomplete and popular terms | Must |
| FR-03 | Typo tolerance/fuzzy matching | Must |
| FR-04 | Synonym/stop word/tokenizer/locale | Must |
| FR-05 | Filters/facets/range/OR/AND | Must |
| FR-06 | Relevance/price/rating/popularity sorting | Must |
| FR-07 | Category/brand/GTIN/SKU/attribute search | Must |
| FR-08 | Personalization and session context | Should |
| FR-09 | Near-real-time catalog updates | Must |
| FR-10 | Regional/tenant/availability eligibility | Must |
| FR-11 | Spell correction/did-you-mean | Must |
| FR-12 | Search analytics/zero-result | Must |
| FR-13 | Merchandising boost/bury/blacklist/pin | Must |
| FR-14 | Pagination/cursor/stable sorting | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Search | p95 below 300 ms |
| NFR-02 | Autocomplete | p95 below 100 ms |
| NFR-03 | Availability | 99.95% query/index |
| NFR-04 | Freshness | minutes/seconds for priority |
| NFR-05 | Scale | millions catalog/search RPS |
| NFR-06 | Consistency | eventual index; strong eligibility |
| NFR-07 | Typo | bounded edit/dictionary |
| NFR-08 | Security | tenant/region/seller/policy |
| NFR-09 | Cost | shard/cache/facet/rank bounded |
| NFR-10 | Observability | latency/index/rank/zero |

### Out of scope

Named-provider ranking, proprietary vector stack, full catalog PIM, checkout/payment.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Catalog SKUs | 5 billion |
| Daily new/updated docs | 500 million |
| Search RPS | 5 million |
| Autocomplete RPS | 10 million |
| Average query terms | 3 |
| Filter/facet count | 10–30 |
| Regions | 50 |
| Index replicas | 2–3 |

### Back-of-envelope calculations

- 500 million daily updates ≈5,787/s average, peak 10×.
- 5 million search RPS × 10–30 facet fields requires distributed shard merges.
- 10 million autocomplete RPS needs trie/cache/prefix cache.
- 5 billion docs × replicas create multi-PiB index before compression.
- Regional index reduces cross-region latency but multiplies storage.

### Capacity implications

Index shards partition by category/region/SKU. Search replicas handle query fanout. Facet caches and range indexes reduce merge cost. Autocomplete uses prefix/trie/cache.

---

## 04 — Naive Architecture

One database table stores title/description/category/attributes and executes LIKE queries.

**Problems**

- Full table scan.
- No typo/fuzzy/synonym.
- Facet/filter expensive.
- Product updates block search.
- No ranking/autocomplete.
- Region/policy inconsistency.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Full scan | latency | inverted index |
| Typos | zero | fuzzy/prefix/dictionary |
| Synonym overload | miss | controlled synonyms |
| Too many facets | cost | cache/limit/denormalize |
| Index stale | wrong | outbox/sequence/replay |
| Hot category | shard load | split/replica/cache |
| Personalization bias | bad | bounded optional/context |
| Zero result | UX | relaxation/did-you-mean |
| Filter mismatch | unavailable | eligibility filter |
| Search injection | abuse | query AST/limit |
| Reindex outage | old index | dual index/rollout |
| Vector drift | bad | model/version/fallback |

---

## 06 — Architecture Evolution

### V1 — Database LIKE search

Simple text query.

### V2 — Inverted index

Analyzers/token/phrase/fuzzy.

### V3 — Facets/autocomplete

Denormalized fields and prefix.

### V4 — Ranking/merchandising

Text/business/personalized score, boost.

### V5 — Near-real-time indexing

Catalog outbox, sequence, partial/dual index.

### V6 — Regional/ML resilience

Regional indexes, vector/semantic, fallback, rollout.

### Proposed architecture

1. Catalog outbox creates search documents.
2. Indexing workers transform/validate/version.
3. Regional index shards receive updates.
4. Query parser normalizes/intent/synonym/fuzzy.
5. Retrieval returns candidates.
6. Eligibility/availability filters.
7. Ranker scores and merch policy.
8. Facet engine merges counts.
9. Autocomplete prefix service answers.
10. Analytics and reindex improve quality.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Search/autocomplete/API routing |
| TBD | Query Gateway | Auth/locale/quota/trace/cache |
| TBD | Query Parser | Tokenize/analyze/intent/spell |
| TBD | Autocomplete | Prefix/trending/category/brand |
| TBD | Indexing Pipeline | Catalog event/document/index |
| TBD | Search Index | Text/fuzzy/facet/filter |
| TBD | Retrieval | Candidate query/semantic/vector |
| TBD | Ranker | Relevance/business/personal |
| TBD | Merchandising | Boost/pin/bury/blacklist |
| TBD | Eligibility | Region/rights/availability |
| TBD | Facet Engine | Filter counts/ranges |
| TBD | Search Analytics | Query/click/zero-result |
| TBD | Config/Reindex | Synonym/boost/index rollout |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/v1/search?q=&filters=&sort=` | Product search |
| GET | `/v1/search/autocomplete?q=` | Suggestions |
| GET | `/v1/search/facets?q=` | Facet counts |
| POST | `/v1/search/events` | Search/click/zero-result |
| POST | `/v1/search/boosts` | Merch config |
| POST | `/v1/search/reindex` | Rebuild/index rollout |
| GET | `/v1/search/diagnostics?query=` | Version/debug |

### Illustrative search document

```json
{
  "skuId": "sku-123",
  "productId": "prod-123",
  "title": "Wireless Noise Cancelling Headphones",
  "brand": "Example",
  "categoryPath": ["electronics","audio","headphones"],
  "attributes": {"color":"black","wireless":true,"batteryHours":30},
  "barcode": ["012345678901"],
  "region": ["us","in"],
  "available": true,
  "price": {"usd":99,"inr":7999},
  "rating": 4.6,
  "popularity": 98210,
  "searchVersion": 42
}
```

### Illustrative data model

**search_documents**

| Field | Type | Purpose |
|---|---|---|
| skuId/productId | IDs | Result identity |
| title/brand/description | text | Relevance |
| category/attributes | fields | Filter/facet |
| locale/region | fields | Eligibility |
| availability/price/rating | fields | Rank/filter |
| popularity/vector | fields | Ranking/semantic |
| searchVersion | integer | Reindex consistency |

**synonyms/boosts**

| Field | Type | Purpose |
|---|---|---|
| config_id/version | ID | Version |
| locale/category | fields | Scope |
| synonyms/stopwords | JSON | Query |
| boost/bury/pin/blacklist | JSON | Merch |
| effective_at | timestamp | Rollout |

---

## 08 — Data Flow

### Indexing

1. Catalog outbox emits product/SKU/offer change.
2. Index worker validates region/tenant/version.
3. Search document transforms text/attribute/price.
4. Shard update applies ordered version.
5. Freshness/checkpoint commits.
6. Dual index rollout serves new generation.

### Search

1. Gateway normalizes/limits/locale.
2. Query parser applies typo/synonym/intent.
3. Retrieval executes text/fuzzy/vector.
4. Eligibility filter removes unavailable/region/policy.
5. Ranker/merchandising scores.
6. Facet engine merges filter counts.
7. Stable sort/pagination returns.

### Autocomplete

1. Prefix/trie/edge n-gram receives query.
2. Popular/trending/category/brand candidates.
3. Typo/synonym config applies.
4. Regional/cache/policy filter.
5. Suggestions return in milliseconds.

### Feedback

1. Search/click/add/cart/purchase events.
2. Analytics joins result/position/query.
3. Quality pipeline detects zero/click/loss.
4. Ranking/boost/synonym config changes are versioned.
5. Experiments validate offline/online.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Index lag | version lag | replay/priority |
| Shard outage | health/5xx | replica/reroute |
| Autocomplete lag | p95/cache | cached suggestions |
| Typo service fail | timeout | exact-only fallback |
| Synonym config stale | config health | last-known/fail-safe |
| Facet overload | latency | cap/cache/skip |
| Ranker timeout | p95/error | static rank fallback |
| Merch config bad | quality guardrail | rollback |
| Zero/low result | query event | relaxation/did-you-mean |
| Search injection | AST/quota | reject/sanitize |
| Reindex failure | rollout health | dual old/new |
| Region mismatch | policy check | region denial |

---

## 10 — Scaling

### Index

Shard search documents by category/region/tenant or hash. Replicas handle query RPS. Replicas and leader roles maintain freshness. Segment merge is controlled.

### Query

Stateless query nodes cache parse and result pages. Search fanout is bounded; hot shards replicate. Fuzzy/vector work is capped.

### Autocomplete

Prefix/trie or edge index resides in memory/edge. Popular/trending terms update nearline. Cache by locale/prefix/category.

### Facets

Preaggregate or compute facets across filters. Low cardinality facet fields cache; high-cardinality fields use distributed merge limits.

### Reindex

Build from source/canonical snapshot in shadow index. Swap only after document count and quality check. Updates overlap old/new generation.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Inverted index | fast text/facet | index storage/update |
| Fuzzy | typo UX | cost/false result |
| Semantic/vector | intent | recall/drift/inference |
| Facet preaggregate | speed | storage/update |
| Personalization | relevance | bias/privacy |
| Real-time index | freshness | segment/CPU |
| Cached query | latency | stale/filter |
| Dual index | safe rollout | cost/storage |
| Deep ranker | quality | latency/cost |
| Static rank fallback | resilience | weaker relevance |

---

## 12 — Cost

### Cost drivers

- Index storage/replicas/segments.
- Indexing CPU/near-real-time updates.
- Search query CPU/facet fanout.
- Autocomplete cache/trie.
- Vector/semantic ranking.
- Analytics/experiment.
- Reindex/rebuild/regional.

### Estimation worksheet

Let `D` = catalog docs, `U` = updates/day, `R` = search RPS, `A` = autocomplete RPS.

- Index storage ≈ `D × doc size × replicas`.
- Index update = `U × transform/index cost`.
- Search compute = `R × shard/facet/rank cost`.
- Autocomplete compute = `A × prefix/cache cost`.
- Reindex cost = `D × full transform/segment cost`.

Use provider search/cache/vector pricing.

---

## 13 — Security

- Tenant/region/seller/rights filter in retrieval and facet.
- Sandbox/limit query AST, regex, wildcard, booleans.
- Authentication and quota protect autocomplete/search.
- Sign inter-service indexing/config.
- Audit merchandising/boost/synonym/reindex.
- Redact personalized query and PII.
- Detect bots, scraping, search injection, and abusive result calls.
- Encrypt index/config/analytics and control access.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Query | RPS, latency, parse, zero, retry |
| Index | lag, docs, shard, segment, error |
| Autocomplete | latency, cache, suggestion |
| Facet | count/latency/limit/cardinality |
| Rank | stage, model, score, fallback |
| Merch | boost/pin/bury/deny |
| Eligibility | region/rights/availability reject |
| Analytics | click/cart/purchase/zero |

Propagate query/request/locale/index/config/ranker IDs. Redact personal query/PII. Alert on index lag, shard outage, zero spike, autocomplete latency, facet overload, ranking fallback, stale region, reindex failure, and query abuse.

---

## 15 — Simulation

### Learning objective

Demonstrate indexing, query parsing, autocomplete, typo/synonym, facets, sort/ranking, personalization, freshness, reindex, and region failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| catalog_skus | Catalog SKUs | Slider | 5000000000 | 10000 | 100000000000 |
| updates_per_day | Index updates/day | Slider | 500000000 | 1000 | 10000000000 |
| search_rps | Search RPS | Slider | 5000000 | 1 | 50000000 |
| autocomplete_rps | Autocomplete RPS | Slider | 10000000 | 1 | 100000000 |
| query_term_count | Average terms/query | Slider | 3 | 1 | 20 |
| facets_per_query | Facets/query | Slider | 20 | 0 | 100 |
| region_count | Regions | Slider | 50 | 1 | 100 |
| index_replica_count | Index replicas | Slider | 3 | 1 | 10 |

### Required scenarios

1. Exact/phrase/prefix/fuzzy search.
2. Synonym/stopword/locale.
3. Typo/did-you-mean.
4. Facet/filter/sort/pagination.
5. Catalog update/index lag.
6. Shard/replica outage.
7. Autocomplete cache/cold.
8. Merch boost/pin/bury/blacklist.
9. Personalization filter/fallback.
10. Zero-result relaxation.
11. Reindex dual-index rollout.
12. Region/rights/availability stale.

### Acceptance checks

- Query AST is bounded.
- Exact/fuzzy/semantic results are measurable.
- Facet counts respect filters.
- Stale/outdated docs are version-filtered.
- Reindex does not disrupt search.
- Autocomplete respects locale/region.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design product search for 5 billion SKUs, 500 million updates/day, 5 million search RPS, 10 million autocomplete RPS, 20 facets/query, and 50 regions.

**Learner deliverables**

1. Requirements/capacity.
2. Index/data model.
3. Catalog ingestion.
4. Query parser/autocomplete.
5. Retrieval/ranking.
6. Facets/sort/pagination.
7. Personalization/merch.
8. Freshness/reindex.
9. Region/security/cost.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Inverted index vs relational query? | Posting lists/term/facet/rank versus scan |
| Q02 | Beginner | How does autocomplete scale? | Prefix cache/trie/edge n-gram |
| Q03 | Intermediate | How does typo tolerance work? | Fuzzy/prefix/dictionary bounded |
| Q04 | Intermediate | How are synonyms handled? | Analyzer/config/locale/version |
| Q05 | Intermediate | How are facets computed? | Aggregations against filtered/sharded index |
| Q06 | Intermediate | How is freshness maintained? | Outbox/sequence/shard/index checkpoint |
| Q07 | Advanced | How is ranking combined? | Text/business/personal/merch score |
| Q08 | Advanced | How are zero results handled? | Relax/alternate/synonym/did-you-mean |
| Q09 | Advanced | How is stale catalog prevented? | Document version/eligibility recheck |
| Q10 | Advanced | How is reindex safely rolled out? | Shadow/dual index/quality swap |
| Q11 | Advanced | How are hot shards handled? | Replica/split/cache/route |
| Q12 | Advanced | How is personalization controlled? | Bounded/context/privacy/fallback |
| Q13 | Advanced | How are query injections prevented? | AST/limit/escape/quota |
| Q14 | Advanced | How are search impressions measured? | Query/result/position/event ID |
| Q15 | Advanced | Which consistency differs? | Eligibility strong; index/ranking/analytics eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Docs/RPS/freshness/regions |
| Architecture/data flow | 15 | Ingest/query/index/feedback |
| Retrieval/text/fuzzy | 20 | Analyzer/fuzzy/synonym/vector |
| Autocomplete/facet/filter | 15 | Prefix/count/range/sort |
| Ranking/personalization/merch | 20 | Relevance/business/config |
| Freshness/reliability/security | 20 | Reindex/shards/fallback/audit |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
