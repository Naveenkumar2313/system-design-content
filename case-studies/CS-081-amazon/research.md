# CS-081 — Design Amazon

> **Content status:** Educational reference design. This case proposes a global Amazon-like marketplace and does not claim to describe Amazon's private infrastructure.
>
> **Source alignment:** The catalogue identifies this as Case 81 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-081 |
| System name | Global e-commerce marketplace |
| Real-world reference | Amazon and other marketplace platforms are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 81 |
| Difficulty | Intermediate |
| Short description | A global marketplace covering accounts/sellers/catalog/search/cart, inventory reservation, checkout/payment, order fulfillment, warehouse/routing, delivery tracking, returns, reviews, recommendations, and fraud. |
| Primary users | Customers, sellers, operators, warehouse, couriers, payment/fraud |
| Key concepts | Catalog, search, cart, inventory, reservation, payment, order, fulfillment, logistics, tracking, returns |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Marketplace supports customers and independent sellers.
- Catalog includes product, SKU, offer, fulfillment center, delivery promise, and seller state.
- Inventory is reserved during checkout and reconciled through shipment/cancel/return.
- Payment authorization and capture are asynchronous but idempotent.
- Fulfillment, warehouse, courier, and return are separate durable workflows.
- All values are illustrative.

---

## 01 — Story

A customer browses or searches for products. Catalog/search service returns variants, sellers, price, delivery promise, review, and availability. A product detail page reads current offer/inventory state and recommendation service.

The customer adds an item to a cart. Cart service stores SKU/quantity/seller/offer and revalidates pricing, promo, inventory, and address when checkout starts.

Checkout creates an idempotent order intent. Inventory service atomically reserves quantities across chosen warehouses/sellers. Payment service authorizes a payment instrument. On success, order service creates a durable order and outbox event; on failure or timeout, inventory reservation is released.

Fulfillment service allocates the order to fulfillment nodes, assigns tasks, picks/packs, and publishes shipment events. Carrier service obtains labels/routes and tracking. Customer portal displays status, ETA, proof, cancellation/return, and refund.

Sellers maintain catalog offers, inventory, shipment, and payout. Fraud, return, pricing, recommendation, and analytics consume independent events.

### Actors

1. **Customer:** Browse/search/cart/wish/pay/order/track/return.
2. **Seller:** Listing/offer/inventory/ship/payout.
3. **Catalog:** Product/SKU/offer/variant/metadata.
4. **Search/recommendation:** Discovery/price/ranking/personalization.
5. **Cart/pricing/promo:** Price/quantity/address/promo.
6. **Inventory:** Stock/reservation/warehouse/reconcile.
7. **Payment/fraud:** Authorization/capture/refund/risk.
8. **Order:** State, outbox, idempotency, cancellation.
9. **Fulfillment/logistics:** Allocate/pick/pack/carrier/track.
10. **Returns/support:** RMA/refund/restock/claim.
11. **Analytics/audit:** Seller/customer/order/operations.

### Core journey

1. Catalog/search browsing.
2. Add/merge SKU in cart.
3. Checkout/price/promo/address validate.
4. Inventory reserve.
5. Payment authorize/risk.
6. Order create/outbox.
7. Fulfillment allocation/pick/pack.
8. Carrier shipment/ETA/tracking.
9. Delivery/cancel/return/refund.
10. Seller payout/analytics/audit.

### Problem boundaries

This case covers marketplace product/catalog/search/cart, inventory/order/payment/fulfillment/logistics/returns/sellers/recommendations. It does not claim proprietary Amazon architecture or a complete tax/law system.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | User/auth/profile/address/account | Must |
| FR-02 | Seller listing/offer/inventory | Must |
| FR-03 | Product/SKU/variant/brand/category catalog | Must |
| FR-04 | Search/filter/recommendation/price | Must |
| FR-05 | Cart/wishlist/promo/price | Must |
| FR-06 | Inventory availability/reservation | Must |
| FR-07 | Checkout/payment authorization/capture | Must |
| FR-08 | Order state/idempotency/cancel | Must |
| FR-09 | Fulfillment/warehouse/pick/pack/ship | Must |
| FR-10 | Carrier/ETA/tracking/proof | Must |
| FR-11 | Return/refund/replacement/restock | Must |
| FR-12 | Reviews/ratings/reports/moderation | Should |
| FR-13 | Seller payout/performance/analytics | Must |
| FR-14 | Fraud/risk/audit/notifications | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Search | p95 below 300 ms |
| NFR-02 | Checkout | p95 below 2 s; atomic inventory |
| NFR-03 | Availability | 99.95% storefront/order |
| NFR-04 | Consistency | strong order/payment/reservation; eventual catalog |
| NFR-05 | Scale | millions orders/day; billions catalog |
| NFR-06 | Fraud | real-time risk plus human review |
| NFR-07 | Durability | order/payment/shipment/return ledger |
| NFR-08 | Security | account/payment/seller/PII |
| NFR-09 | Regionality | tax/currency/address/regulation |
| NFR-10 | Observability | cart/checkout/fulfillment/carrier |

### Out of scope

Proprietary Amazon architecture, exact warehouse algorithms, tax jurisdiction completeness, and payment-provider internals.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 1 billion |
| DAU | 300 million |
| Catalog SKUs | 2 billion |
| Sellers | 50 million |
| Orders/day | 100 million |
| Search RPS | 5 million peak |
| Checkout RPS | 500,000 peak |
| Warehouses | 10,000 |
| Packages/day | 150 million |

### Back-of-envelope calculations

- Average orders/s = `100 million /86,400 ≈1,157`; peak 10× ≈11,570.
- 500,000 checkout RPS peak requires stateless checkout and low-latency inventory/payment.
- 150 million packages/day is nearly 1,736 packages/s average and peak several times.
- 2 billion SKU catalog × offers/sellers/region requires sharded/search-indexed catalog.
- 10,000 warehouses × inventory levels require partitioned stock and reservation.

### Capacity implications

Catalog/search cache/index are regional. Cart and inventory use low-latency stores. Checkout/fulfillment use durable ledgers. Payment and carrier integrate asynchronous. Seller/catalog ingestion is queued.

---

## 04 — Naive Architecture

One app server, database, inventory table, and payment call create and fulfill all orders.

**Problems**

- Inventory oversell.
- Payment retry duplicate.
- Search table scan.
- Catalog/fulfillment bottleneck.
- No warehouse/carrier state.
- No seller isolation/fraud.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Oversell | bad order | atomic reservation |
| Payment duplicate | charge | idempotency/outbox |
| Checkout timeout | uncertain | state machine/reconcile |
| Cart stale | wrong price | reprice/quote |
| Seller hot offer | write load | shard/cache |
| Search stale | missing | outbox/index |
| Warehouse spike | delay | allocation partition |
| Carrier outage | no label/ETA | alternate/provider |
| Fraud | loss | risk/hold/review |
| Cancel race | paid/shipped | workflow state |
| Return abuse | loss | evidence/rules |
| Region mismatch | tax/fulfillment | regional catalog/policy |

---

## 06 — Architecture Evolution

### V1 — Catalog/cart/order

Database, source, cart, payment.

### V2 — Search/inventory

Index, SKU/offer, reservation.

### V3 — Durable checkout/order

Payment state, inventory lease, outbox.

### V4 — Fulfillment/logistics

Warehouse allocation, pick/pack/label, carrier tracking.

### V5 — Seller/fraud/return

Seller center, risk, RMA/refund/restock.

### V6 — Regional resilient marketplace

Regional catalog/cart/checkout/order, replicated search, logistics and reconciliation.

### Proposed architecture

1. Catalog/search returns eligible offers.
2. Cart stores SKU/offer/quantity/promo.
3. Checkout validates/price/quote.
4. Inventory reservation transaction.
5. Payment risk/auth.
6. Order ledger/outbox creates durable state.
7. Fulfillment warehouse allocation.
8. Carrier shipment/tracking.
9. Cancellation/return/refund events.
10. Seller payout/analytics/audit.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Storefront/API/checkout routing |
| TBD | Customer/Identity | Account/address/session/profile |
| TBD | Seller/Offer | Listing/seller/offer/payout |
| TBD | Catalog/SKU | Product/variant/brand/category |
| TBD | Search/Recommend | Query/filter/rank/merch |
| TBD | Cart/Promo/Pricing | Quantity/price/promo/address |
| TBD | Inventory | Stock/reservation/warehouse |
| TBD | Checkout | Quote/order intent/payment/risk |
| TBD | Payment/Fraud | Auth/capture/refund/hold |
| TBD | Order Ledger | State/outbox/idempotency |
| TBD | Fulfillment | Allocate/pick/pack |
| TBD | Carrier/Tracking | Label/ETA/event/proof |
| TBD | Return/Refund | RMA/restock/replacement |
| TBD | Notification/Analytics | Customer/seller/operator |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/v1/search?q=&category=` | Product search |
| GET | `/v1/products/{id}` | Product/variant/offers |
| POST | `/v1/cart/items` | Add SKU/offer |
| PATCH | `/v1/cart/items/{id}` | Quantity/address |
| POST | `/v1/checkout/quotes` | Reprice/quote/reserve preview |
| POST | `/v1/orders` | Idempotent place order |
| POST | `/v1/payments/{id}/capture` | Capture/refund |
| GET | `/v1/orders/{id}` | Order state |
| POST | `/v1/orders/{id}/cancel` | Cancel |
| GET | `/v1/orders/{id}/tracking` | Shipment/ETA |
| POST | `/v1/returns` | RMA/refund |
| POST | `/v1/sellers/{id}/offers` | Seller offer update |

### Illustrative data model

**products/skus**

| Field | Type | Purpose |
|---|---|---|
| product_id/SKU | IDs | Parent/variant |
| title/category/brand | fields | Catalog/search |
| attributes | JSON | Filters |
| offer/seller/price | fields | Marketplace |
| region/availability | fields | Eligibility |
| state | enum | Active/held/removed |

**inventory_reservations**

| Field | Type | Purpose |
|---|---|---|
| reservation_id | UUID | Idempotency |
| sku/warehouse/seller | IDs | Scope |
| quantity | integer | Reserve |
| order_intent_id | ID | Owner |
| expires_at | timestamp | Release |
| state | enum | Held/confirmed/released |

**orders**

| Field | Type | Purpose |
|---|---|---|
| order_id | UUID | Stable |
| customer/payment | IDs | Account |
| items/price/tax | JSON | Snapshot |
| reservation/payment | IDs | Dependencies |
| state | enum | Pending/paid/fulfilled/canceled |
| outbox_id | UUID | Event |

**shipments/returns**

| Field | Type | Purpose |
|---|---|---|
| shipment_id | UUID | Package |
| order/item/warehouse | IDs | Allocation |
| carrier/tracking/ETA | fields | Logistics |
| state | enum | Pick/pack/transit/delivered |
| return_id/RMA/refund | fields | Return |

---

## 08 — Data Flow

### Search and catalog

1. Search request loads region/account/merchant.
2. Catalog/index filters availability/offer/price.
3. Ranker applies relevance/personalization.
4. Delivery promise/ETA is enriched.
5. Search returns SKU/offer/seller.

### Cart and checkout

1. Add item writes cart under account/device.
2. Cart revalidates quantity/offer/address.
3. Checkout creates quote/intent ID.
4. Inventory atomically reserves.
5. Payment/fraud authorizes.
6. Order ledger commits and emits outbox.
7. On failure, reservation/payment reconcile.

### Fulfillment

1. Order event allocates warehouse/fulfillment.
2. WMS creates pick/pack tasks.
3. Carrier label/route generated.
4. Shipment event updates order/customer.
5. Return/cancel/partial cancel reconciles inventory.

### Payment/refund

1. Authorization uses idempotency/payment ID.
2. Capture follows confirmable shipment/payment state.
3. Refund uses original capture/return state.
4. Reconciliation handles provider delay/retry.

### Seller/payout

1. Seller offer/catalog update enters outbox.
2. Search/catalog/analytics ingest.
3. Fulfillment updates seller performance.
4. Payout aggregates delivered/fee/refund.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Oversell | reservation conflict | reject/release |
| Payment duplicate | payment ID | idempotent |
| Payment timeout | provider state | reconcile/refund |
| Inventory timeout | lease | release/recheck |
| Catalog stale | index lag | search fallback/reindex |
| Warehouse outage | health/task lag | alternate node |
| Carrier outage | provider 5xx | alternate carrier |
| Cancel race | state mismatch | paid/shipped policy |
| Return abuse | evidence/rules | hold/review |
| Fraud outage | risk timeout | hold/fail closed |
| Promo wrong | quote mismatch | reprice/invalidate |
| Region outage | health | regional failover |

---

## 10 — Scaling

### Catalog/search

Catalog and offer data shard by seller/category/SKU/region. Search index partitions and replicates. Popular product/detail is cached. Catalog outbox updates search.

### Cart and inventory

Cart partitions by account/device. Inventory partitions by SKU/warehouse/seller. Reservation transactions use short leases and atomic decrement.

### Checkout/order

Checkout is stateless around durable intent/order/payment/inventory ledgers. Outbox sends fulfillment/refund/notification events.

### Fulfillment

Warehouse services partition geography/node. Allocation uses capacity/routing/promise. Carriers use provider pool/retry.

### Regional

Catalog/order/tax/payment/fulfillment deploy regional. Cross-region data only for account/global catalog as permitted.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Reserve before pay | prevent oversell | timeout/release |
| Strong inventory | accuracy | latency/transaction |
| Eventual catalog | scale | stale offer |
| Exact payment | reconciliation | latency/provider |
| Single carrier | simple | outage/rate |
| Multi carrier | resilience | routing/label |
| Cache price | latency | stale/promo |
| Central order | consistency | regional latency |
| Deep seller isolation | security | complexity |
| Read replica | scale | cross-region consistency |

---

## 12 — Cost

### Cost drivers

- Catalog/search/offer storage.
- Checkout/inventory/order database.
- Payment/fraud provider.
- Warehouse/fulfillment labor/automation.
- Carrier/packaging/last mile.
- Return/restock/refund.
- CDN/recommendation/notification.
- Analytics/audit/seller payout.

### Estimation worksheet

Let `O` = orders/day, `A` = SKU catalog, `C` = checkout RPS, `P` = packages/day.

- Inventory records = SKU × warehouse/seller × region.
- Checkout cost = `C × quote/reservation/payment/risk`.
- Fulfillment cost = `P × warehouse/carrier/packing`.
- Return cost = return_rate × P × restock/refund.
- Catalog cost = index/storage/ingest.

Use provider/carrier/tax/pricing data.

---

## 13 — Security

- Authenticate customer/seller/admin and enforce MFA.
- Encrypt payment tokens/PII; never store raw card data.
- Scope seller catalog/fulfillment/payout.
- Validate cart/quote/order/seller/price server-side.
- Fraud/risk controls, velocity, account, bot, refund abuse.
- Sign webhook/provider events and verify idempotency.
- Audit order/payment/inventory/return/admin.
- Encrypt PII/address/payment and support deletion/regulatory.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Search | RPS, latency, zero, catalog freshness |
| Cart | add/merge/price/promo |
| Checkout | quote/reserve/auth/order success |
| Inventory | reservation/release/conflict |
| Payment | auth/capture/refund/reconcile |
| Fulfillment | allocate/pick/pack/shipped |
| Carrier | label/ETA/tracking/proof |
| Return | RMA/refund/restock |
| Fraud | hold/review/false/true |

Trace customer/cart/order/payment/reservation/shipment IDs. Redact address/payment/PII. Alert on checkout failure, reservation leak, payment mismatch, warehouse lag, carrier outage, fulfillment delay, fraud spike, refund delay, and region outage.

---

## 15 — Simulation

### Learning objective

Demonstrate catalog/search/cart/inventory/checkout/payment/order/fulfillment/tracking/returns/fraud/sellers.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 300000000 | 10000 | 2000000000 |
| catalog_skus | Catalog SKUs | Slider | 2000000000 | 10000 | 100000000000 |
| orders_per_day | Orders/day | Slider | 100000000 | 1000 | 1000000000 |
| checkout_rps | Checkout RPS | Slider | 500000 | 1 | 50000000 |
| search_rps | Search RPS | Slider | 5000000 | 1 | 50000000 |
| sellers | Sellers | Slider | 50000000 | 100 | 500000000 |
| warehouses | Warehouses | Slider | 10000 | 1 | 100000 |
| packages_per_day | Packages/day | Slider | 150000000 | 1000 | 1000000000 |

### Required scenarios

1. Search/catalog/offer.
2. Add cart/reprice/promo.
3. Inventory reservation success/failure.
4. Payment auth/capture/refund.
5. Payment timeout reconciliation.
6. Fulfillment/warehouse/carrier.
7. Cancel race/partial cancel.
8. Return/RMA/restock.
9. Fraud hold/false/true.
10. Seller offer/catalog update.
11. Carrier outage/alternate.
12. Region outage/failover.

### Acceptance checks

- Oversell is prevented.
- Duplicate payment/order is suppressed.
- Reservation leaks are detected/released.
- Cart/checkout are server-repriced.
- Fulfillment and tracking reconcile.
- Return/refund/restock is idempotent.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design an Amazon-like marketplace for 300 million DAU, 2 billion SKUs, 100 million orders/day, 500,000 checkout RPS, 50 million sellers, and 10,000 warehouses.

**Learner deliverables**

1. Requirements/capacity.
2. Catalog/search/sellers.
3. Cart/pricing/promo.
4. Inventory/reservation.
5. Checkout/payment/fraud.
6. Order/outbox.
7. Fulfillment/carrier.
8. Return/refund/payout.
9. Regional/cost/security.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | How does cart differ from order? | Mutable quote vs durable snapshot |
| Q02 | Beginner | Why reserve inventory? | Prevent oversell before payment |
| Q03 | Intermediate | How is duplicate checkout prevented? | Idempotency/intent/payment/order |
| Q04 | Intermediate | How is inventory reconciled? | Ledgers/reservation/ship/cancel/return |
| Q05 | Intermediate | How is payment retried? | Provider ID/outbox/reconcile |
| Q06 | Intermediate | How is search kept fresh? | Catalog/offer outbox/index |
| Q07 | Advanced | How are partial shipments handled? | Order line/fulfillment state and partial refund |
| Q08 | Advanced | How is cancel race resolved? | State machine/warehouse/carrier |
| Q09 | Advanced | How are carrier failures handled? | Provider pool/retry/alternate/ETA |
| Q10 | Advanced | How is fraud decided? | Risk score/hold/review/appeal |
| Q11 | Advanced | How are promo totals reconciled? | Server quote/order snapshot |
| Q12 | Advanced | How are seller offers isolated? | Seller/offer/RBAC/audit |
| Q13 | Advanced | How are returns restocked? | RMA/inspect/restock/quarantine |
| Q14 | Advanced | How are payouts accurate? | Delivered/return/fee/refund ledger |
| Q15 | Advanced | Which consistency differs? | Order/payment/inventory strong; catalog/search eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Users/SKU/orders/warehouses |
| Architecture/data flow | 15 | Catalog/cart/checkout/order |
| Inventory/payment/order | 20 | Reserve/auth/ledger/outbox |
| Fulfillment/logistics | 20 | Allocate/ship/track/return |
| Seller/search/fraud | 15 | Offer/index/risk/payout |
| Security/reliability/cost | 20 | PII/audit/failover/cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
