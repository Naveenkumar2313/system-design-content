# CS-086 — Design Product Catalog

> **Content status:** Educational reference design. This case proposes a scalable product catalog/PIM and does not claim to describe the private infrastructure of a named provider.
>
> **Source alignment:** The catalogue identifies this as Case 86 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-086 |
| System name | Global product catalog and PIM |
| Real-world reference | Retail and marketplace catalog systems are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 86 |
| Difficulty | Intermediate |
| Short description | A scalable PIM/catalog platform for canonical products, categories, dynamic attributes, variants, SKUs, seller listings, media, bulk ingestion, localization, search indexing, and fast retrieval. |
| Primary users | Merchandisers, sellers, catalog operators, search, storefront, operations |
| Key concepts | Canonical product, SKU, variant, attribute schema, taxonomy, seller listing, PIM, bulk ingest, search index, cache |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Catalog supports direct-retail and marketplace seller listings.
- Canonical product describes shared brand/category/identity; SKU represents a purchasable variant.
- Dynamic attributes vary by category and are validated by category schemas.
- Seller listing is a seller-specific offer/data record over canonical product/SKU.
- Bulk ingestion and search updates use versioned asynchronous pipelines.
- All values are illustrative.

---

## 01 — Story

A merchandiser creates a canonical product such as a running shoe. Catalog service validates category-specific attributes: brand, gender, sport, material, care, and fit. Product/sku service creates parent product and variants by size/color/width. Each variant receives a stable SKU and locale/region media/description.

A seller associates or creates an offer listing: seller SKU, price, stock, shipping, title, bullet points, condition, and region. Seller-specific content can differ from canonical product but must map to canonical identity or be quarantined for classification.

Bulk ingestion receives CSV/API/feed data. Import worker validates schema, resolves category/brand/barcode/GTIN, deduplicates records, computes diffs, creates versioned changes, and emits catalog/search events. Rejection records go to a validation report.

Search pipeline indexes canonical product/SKU/seller offer fields: title, category, attributes, barcode, media, region, availability, price, and seller quality. Search reads a regional denormalized view rather than the source catalog.

Storefront retrieves product detail from cache/catalog store. Variant/attribute endpoints resolve current locale/region/seller data. Catalog updates publish immutable version IDs, invalidate cache, and refresh search with replay/idempotency.

### Actors

1. **Merchandiser/catalog manager:** Product/category/attribute/locale.
2. **Seller:** Listing/price/SKU/stock/media/region.
3. **Catalog/PIM:** Canonical product/SKU/version/validation.
4. **Taxonomy:** Category/attribute/schema hierarchy.
5. **Bulk ingestion:** CSV/API/feed validation/diff.
6. **Media:** Image/document/proxy/derivative.
7. **Search index:** Search/filter/facet/ranking.
8. **Catalog cache/API:** Fast product/detail retrieval.
9. **Identity/rights:** Tenant/seller/brand/region.
10. **Ops/audit:** Job, report, replay, version.

### Core journey

1. Validate category/attribute schema.
2. Create canonical product/variants/SKUs.
3. Seller creates/updates listing/offer.
4. Bulk importer diffs and stages records.
5. Source catalog commits versioned update.
6. Search/media consumers process outbox.
7. Regional cache/catalog serving reflects version.
8. Product detail returns locale/region/seller.
9. Retire/archive version under lifecycle policy.
10. Replay failed search/media jobs.

### Problem boundaries

This case covers PIM/catalog creation, taxonomy, dynamic attributes, variants/SKUs, seller listings, localization, bulk ingestion, media, search synchronization, cache, versioning, and operations. It does not cover cart/inventory/payment in full.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Canonical product/category/attribute creation | Must |
| FR-02 | Variants/SKU/barcode/GTIN/option management | Must |
| FR-03 | Dynamic category-specific attribute schemas | Must |
| FR-04 | Seller listing/offer/condition/SKU mapping | Must |
| FR-05 | Locale/region/currency/title/description/media | Must |
| FR-06 | Media asset/thumbnail/video/document attachment | Must |
| FR-07 | Bulk CSV/API/feed ingestion | Must |
| FR-08 | Validation/diff/preview/import report | Must |
| FR-09 | Version/history/compare/rollback | Must |
| FR-10 | Search indexing/facets/synonyms/autocomplete | Must |
| FR-11 | Publish/hold/archive/retire lifecycle | Must |
| FR-12 | Bulk update/cache/search invalidation | Must |
| FR-13 | Seller/brand/tenant ownership rights | Must |
| FR-14 | Audit/lineage/replay/moderation | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Product detail | p95 below 100 ms cache; 300 ms source |
| NFR-02 | Search | p95 below 300 ms |
| NFR-03 | Catalog scale | billions SKUs/seller listings |
| NFR-04 | Consistency | strong source/version; eventual search/cache |
| NFR-05 | Bulk ingest | millions records/hour |
| NFR-06 | Availability | 99.95% read/write |
| NFR-07 | Version durability | all published versions |
| NFR-08 | Regionality | locale/category/media/rights |
| NFR-09 | Security | tenant/seller/brand/field |
| NFR-10 | Observability | ingest/search/cache/version |

### Out of scope

Inventory/reservation/payment/fulfillment, complete PIM vendor internals, and proprietary search ranking.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Canonical products | 500 million |
| SKUs/variants | 5 billion |
| Seller listings/offers | 50 billion |
| Categories | 100,000 |
| Attribute schemas | 100,000 |
| Product detail RPS | 10 million |
| Search RPS | 5 million |
| Bulk records/hour | 100 million |

### Back-of-envelope calculations

- 5 billion SKUs × average 2 KiB index metadata = tens TiB indexes before replicas/denormalization.
- 50 billion seller listings require seller/SKU/region partition and offer-level cache.
- 100 million bulk records/hour ≈27,778/s, plus peak 10×.
- 10 million detail RPS requires regional cache/catalog stores.
- Search updates are fanout-heavy for shared canonical product and 50 billion offers.

### Capacity implications

Canonical source partitions by product/brand/category. Offer listings partition seller/SKU/region. Search index shards category/region. Bulk jobs partition feed/batch/tenant. Cache stores product/SKU/seller/locale.

---

## 04 — Naive Architecture

One relational table stores product fields. One JSON column stores attributes. Sellers update rows directly. Search queries the table.

**Problems**

- Dynamic attributes/schema inconsistent.
- Variant/SKU explosion.
- Seller content overwrites canonical.
- Bulk update lock/table scan.
- Search and cache stale.
- Locale/region media conflict.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Schema drift | invalid attributes | category attribute schema |
| SKU vs product confusion | wrong inventory | separate entities |
| Seller overwrite | canonical risk | listing/offer overlay |
| Bulk hot key | import conflict | batch/version/diff |
| Search stale | missing/old | outbox/index replay |
| Media wrong | broken product | asset registry/version |
| Locale leak | wrong content | locale/region view |
| Duplicate GTIN | conflict | canonical resolution |
| Cache stampede | source overload | cache/shield/coalesce |
| Attribute type mismatch | filter fail | typed/effective schema |
| Retire inconsistency | stale sale | lifecycle tombstone |
| Update fanout | heavy index | derived index/version |

---

## 06 — Architecture Evolution

### V1 — Relational product table

Basic CRUD and attributes.

### V2 — Canonical/variant/SKU

Separate product, variant, SKU, offer.

### V3 — Category schemas/locales

Typed attributes and regional content.

### V4 — Bulk import/outbox

Feed, validation, diff, version, event.

### V5 — Search/cache/derived view

Regional indexes and product/SKU cache.

### V6 — Seller/rights/lifecycle

Seller mapping, approval, archive, replay, lineage.

### Proposed architecture

1. Category schema/tenant/locale validate.
2. Canonical product/variant/SKU commits version.
3. Seller listing/offer overlays canonical.
4. Bulk importer stages/diffs/validates.
5. Source outbox emits change.
6. Search/media/cache consumers derive views.
7. Regional storefront reads denormalized version.
8. Asset/media lifecycle attaches.
9. Publish/hold/retire applies tombstone.
10. Replay resolves stale derived systems.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Catalog/PIM/API/control routing |
| TBD | Canonical Catalog | Product/category/locale |
| TBD | SKU/Variant | Option/SKU/barcode |
| TBD | Seller Listing | Seller/SKU/offer/region |
| TBD | Taxonomy/Schema | Category/attribute rules |
| TBD | Bulk Ingestion | CSV/feed/API/diff/import |
| TBD | Media/Asset | Image/document/derivative |
| TBD | Search/Index | Search/facet/autocomplete |
| TBD | Catalog Cache | Product/SKU/offer cache |
| TBD | Version/Outbox | Commit/diff/change event |
| TBD | Lifecycle/Moderation | Publish/hold/archive/retire |
| TBD | Audit/Lineage | Actor/source/version/history |

### Entity model

| Entity | Identity | Relationship |
|---|---|---|
| Category | category ID | parent/category schema |
| Canonical product | product ID | category/brand/locale |
| Variant | variant ID | parent/option values |
| SKU | SKU/GTIN | variant/seller/region |
| Seller listing | listing ID | seller/product/SKU |
| Offer | offer ID | listing/price/condition |
| Asset | asset ID | product/SKU/version |
| Attribute value | typed field | product/SKU/category |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/categories/{id}/products` | Create canonical product |
| GET | `/v1/products/{id}?locale=` | Product detail |
| POST | `/v1/products/{id}/variants` | Create variant |
| POST | `/v1/skus` | Create SKU/barcode |
| POST | `/v1/sellers/{id}/listings` | Seller listing |
| POST | `/v1/catalog/imports` | Bulk import session |
| GET | `/v1/catalog/imports/{id}/report` | Validation/rejection |
| POST | `/v1/catalog/imports/{id}/commit` | Commit staged diff |
| GET | `/v1/search?q=&category=` | Catalog search |
| POST | `/v1/products/{id}/publish` | Publish version |

### Illustrative data model

**canonical_products**

| Field | Type | Purpose |
|---|---|---|
| product_id | UUID/ULID | Stable |
| category/schema | IDs | Typed fields |
| brand/identity | fields | Canonical |
| locale/content | JSON | Localized |
| current_version | ID | Source |
| state | enum | Draft/held/published/retired |

**variants_skus**

| Field | Type | Purpose |
|---|---|---|
| variant_id/SKU | IDs | Variant/purchase |
| product_id | ID | Parent |
| option values | JSON | Size/color |
| GTIN/barcode | text | Identity |
| region/asset | fields | View |
| state | enum | Active/retired |

**attribute_values**

| Field | Type | Purpose |
|---|---|---|
| entity_id | ID | Product/SKU |
| attribute_id | ID | Schema |
| typed_value | JSON | Type-safe |
| locale/region | fields | Scope |
| version | ID | Change |

**seller_listings**

| Field | Type | Purpose |
|---|---|---|
| listing_id | UUID | Stable |
| seller/SKU | IDs | Seller/item |
| seller_title/content | fields | Overlay |
| condition/region | fields | Eligibility |
| source/version | fields | Audit |
| state | enum | Draft/published/rejected |

---

## 08 — Data Flow

### Product creation

1. Category schema selects attributes/types.
2. Canonical product validation resolves identity.
3. Variants/SKUs create option combinations.
4. Asset/media metadata attach.
5. Publish creates version/outbox.

### Seller listing

1. Seller mapping resolves canonical product/SKU.
2. Listing validates seller/region/content.
3. Offer metadata stores seller-specific fields.
4. Publish creates seller/SKU search candidate.
5. Source/catalog cache/search update.

### Bulk ingestion

1. Import session validates file/API/feed.
2. Records resolve category/brand/barcode/SKU.
3. Staging computes add/update/delete diff.
4. Validation report lists reject/ambiguity.
5. Commit creates version/outbox/change set.
6. Search/media/cache derive updates.

### Retrieval

1. Catalog API loads product/SKU version.
2. Locale/region/tenant view resolves content.
3. Seller listings optionally merge.
4. Cache returns/refreshes on version.
5. Search uses denormalized regional view.

### Failure/replay

1. Derived consumer detects missed/outdated outbox.
2. Replay fetches version/change set.
3. Idempotent apply updates index/cache.
4. Tombstone removes retired content.
5. Import report and audit record recovery.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Schema mismatch | validation/type | reject/report |
| GTIN collision | identity rule | review/canonical |
| Seller wrong map | mapping/brand | hold/reject |
| Bulk partial | batch/report | rollback/retry |
| Outbox lag | consumer lag | replay/checkpoint |
| Search stale | version mismatch | reindex |
| Cache stampede | miss burst | shield/coalesce |
| Media missing | asset check | hold/replace |
| Locale wrong | region policy | fallback/deny |
| Retire inconsistency | tombstone lag | purge/deny |
| Hot SKU | source load | shard/cache |
| Search reindex loss | checkpoint | rebuild/sequence |

---

## 10 — Scaling

### Source catalog

Partition canonical product/SKU/seller listing. Attribute values use category typed or separate documents. Source reads use cache and regional replicas.

### Bulk ingest

Partition by tenant/import/category/SKU. Stage diff before commit. Large jobs use checkpoints and bounded transactions.

### Search

Index shards by category/region/offer. Denormalize popular fields. Search updates via versioned outbox and reindex.

### Cache

Cache product/SKU/seller/locale with version key. Cache stampede uses coalescing/origin. TTL varies by publish/stability.

### Lifecycle

Publish/hold/retire are versioned and tombstoned. Cache/search consumers apply removal and replay.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Canonical product | reuse/governance | mapping ambiguity |
| Separate SKU | inventory/variant | complexity |
| Seller overlay | flexibility | conflict |
| Typed schema | validation/filter | migration |
| JSON attributes | flexibility | index/query cost |
| Strong source | consistency | write scale |
| Eventual search | throughput | lag |
| Precompute view | speed | storage/fanout |
| Central taxonomy | governance | regional exception |
| Soft archive | restore | storage/index |

---

## 12 — Cost

### Cost drivers

- Canonical/SKU/listing storage.
- Attribute/media/locale replicas.
- Search index and ingestion.
- Bulk compute/validation.
- Cache/CDN/catalog API.
- Outbox/audit/replay.
- Moderation/identity/lineage.

### Estimation worksheet

Let `P` = canonical products, `V` = variants/SKU, `L` = seller listings, `I` = bulk records/hour.

- Source storage = P/V/L × average record × replicas.
- Search storage = indexes × L/available offer.
- Bulk cost = I × validate/diff/media/search.
- Cache cost = hot P/V/L × locale/region.
- Read cost = detail/search RPS × cache hit.

Use provider database/search/object/cache pricing.

---

## 13 — Security

- Tenant/seller/brand/role field authorization.
- Signed media and catalog bulk ingest.
- Validate GTIN/barcode/category/owner identity.
- Prevent cross-tenant attribute/listing/search.
- Audit create/edit/delete/publish/rollback/import.
- Protect canonical product from seller overwrite.
- Quarantine invalid/brand/counterfeit data.
- Encrypt source/content/PII and retain lineage.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Source | write/latency/version/conflict |
| Bulk | record/job/reject/diff/commit |
| Schema | invalid/type/missing/ambiguity |
| Seller | mapping/reject/offer/region |
| Search | index lag/zero/facet/error |
| Cache | hit/miss/stampede/freshness |
| Media | missing/transform/delivery |
| Lifecycle | publish/hold/archive/retire |

Propagate tenant/seller/product/variant/SKU/import/outbox/search IDs. Redact private/supplier PII. Alert on bulk reject, search lag, stale cache, canonical conflict, GTIN collision, seller overwrite, media missing, and retire inconsistency.

---

## 15 — Simulation

### Learning objective

Demonstrate canonical/variant/SKU, schemas, seller listing, bulk ingest, media, search/cache, locale/region, lifecycle, replay, and tenant isolation.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| canonical_products | Canonical products | Slider | 500000000 | 10000 | 10000000000 |
| skus | SKUs/variants | Slider | 5000000000 | 10000 | 100000000000 |
| seller_listings | Seller listings | Slider | 50000000000 | 10000 | 1000000000000 |
| bulk_records_per_hour | Bulk records/hour | Slider | 100000000 | 1000 | 1000000000 |
| detail_rps | Product detail RPS | Slider | 10000000 | 1 | 500000000 |
| search_rps | Search RPS | Slider | 5000000 | 1 | 50000000 |
| region_count | Regions | Slider | 20 | 1 | 100 |
| cache_hit_ratio | Cache hit | Slider | 0.95 | 0 | 1 |

### Required scenarios

1. Canonical product/category/schema.
2. Variant/SKU/barcode creation.
3. Seller listing mapping.
4. Bulk CSV/API validation/diff.
5. Locale/region media.
6. Search index lag/replay.
7. Cache stampede/version.
8. GTIN collision.
9. Seller overwrite/hold.
10. Retire/tombstone.
11. Bulk partial/rollback.
12. Tenant/cross-region isolation.

### Acceptance checks

- SKU/variant/product identity is distinct.
- Seller cannot overwrite canonical.
- Bulk commit is staged/idempotent.
- Search/tombstone is versioned.
- Locale/region is enforced.
- Cache uses source version.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design a product catalog for 500 million canonical products, 5 billion SKUs, 50 billion seller listings, 100 million bulk records/hour, 10 million detail RPS, and 5 million search RPS.

**Learner deliverables**

1. Requirements/capacity.
2. Canonical/variant/SKU.
3. Category/dynamic schema.
4. Seller listing/rights.
5. Bulk ingest/version/outbox.
6. Locale/media.
7. Search/cache.
8. Lifecycle/replay.
9. Security/region/cost.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Product vs SKU vs listing? | Canonical vs purchasable vs seller offer |
| Q02 | Beginner | Why dynamic attributes? | Category-specific type and validation |
| Q03 | Intermediate | How is a variant modeled? | Parent + option values + SKU |
| Q04 | Intermediate | How are seller and canonical content separated? | Canonical source + listing overlay |
| Q05 | Intermediate | How is bulk import atomic? | Stage/diff/checkpoint/commit/outbox |
| Q06 | Intermediate | How is search refreshed? | Versioned outbox/index/reindex |
| Q07 | Advanced | How are GTIN collisions resolved? | Identity/region/source/review |
| Q08 | Advanced | How are cache stampedes handled? | Version, coalesce, shield, TTL |
| Q09 | Advanced | How are locales modeled? | Locale/region typed content/asset |
| Q10 | Advanced | How is a seller listing retired? | Tombstone/lifecycle/search purge |
| Q11 | Advanced | How is search replay bounded? | Sequence/checkpoint/change set |
| Q12 | Advanced | How are schema migrations handled? | Version schema/backfill/compat |
| Q13 | Advanced | How is cross-region data isolated? | Region/tenant/store/index/policy |
| Q14 | Advanced | How is seller overwrite prevented? | Ownership/RBAC/field lineage |
| Q15 | Advanced | Which consistency differs? | Source/version strong; search/cache eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Product/SKU/listing/search |
| Architecture/data flow | 15 | PIM/import/outbox/search |
| Entity/schema/variant | 25 | Canonical/variant/SKU/dynamic |
| Bulk/search/cache | 20 | Stage/diff/index/version |
| Seller/media/locale | 15 | Overlay/assets/region |
| Security/lifecycle/observability | 15 | Rights/audit/archive/alerts |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
