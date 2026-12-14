# CS-085 — Design E-Commerce Platform

> **Content status:** Educational reference design. This case proposes a modular direct-retail and multi-seller e-commerce platform and does not claim to describe the private infrastructure of any named provider.
>
> **Source alignment:** The catalogue identifies this as Case 85 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-085 |
| System name | Modular global e-commerce platform |
| Real-world reference | Direct-retail and marketplace platforms are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 85 |
| Difficulty | Intermediate |
| Short description | A scalable retail/marketplace platform for catalog/search, pricing/promo, cart/wishlist, inventory, checkout/payment, order, fulfillment, delivery, seller operations, returns, fraud, and recommendations. |
| Primary users | Customers, sellers, merchants, administrators, operators, couriers |
| Key concepts | Catalog/SKU, offer, search, cart, quote, inventory reserve, payment, order ledger, fulfillment, seller, return |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Platform supports direct merchant inventory and optional multi-seller offers.
- Product/SKU/offer/inventory are separate entities.
- Cart is mutable; checkout creates a server-verified immutable quote and order intent.
- Inventory is reserved during checkout and reconciled through shipment/cancel/return.
- Payments, shipping, tax, and fraud use provider integrations.
- All values are illustrative.

---

## 01 — Story

A customer browses a category or searches. Catalog/search service returns product/SKU variants, seller/direct offers, price/promo, availability, and delivery promise. Recommendation service adds related, frequent, and recently viewed items.

Customer adds a product to cart or wishlist. Cart service stores SKU/offer/quantity and address/currency/session. Pricing/promotion service recomputes tax/discount/shipping on quote.

At checkout, platform validates account/address/fraud/payment, creates an idempotent checkout intent, and reserves inventory. Inventory reservation is short-lived and atomic at SKU/warehouse/seller scope. Payment service authorizes and optionally captures. If all dependencies succeed, order service creates a durable order and outbox event; on timeout or failure, it reconciles and releases inventory.

Fulfillment routing chooses warehouse/seller carrier and creates pick/pack/label tasks. Courier events update ETA/shipment/delivery. Customer returns or cancels after policy checks; refund and restock/replenishment update ledgers.

Seller center manages listings/offers/stock/ship/payout; direct retail operator manages catalog/pricing/warehouse. Fraud/moderation/review/analytics consume event streams.

### Actors

1. **Customer:** Browse/cart/wishlist/checkout/track/return.
2. **Seller/merchant:** Listing/offer/inventory/ship/payout.
3. **Catalog:** Product/SKU/variant/category/attribute.
4. **Search/recommend:** Query/filter/rank/recommend.
5. **Cart/pricing/promo:** Quote/cart/discount/tax/address.
6. **Inventory:** Stock/reservation/warehouse.
7. **Payment/fraud:** Risk/auth/capture/refund.
8. **Order:** State/idempotency/outbox/ledger.
9. **Fulfillment:** Allocation/pick/pack/label.
10. **Carrier/returns:** Tracking/delivery/RMA/restock/refund.

### Core journey

1. Browse/search/catalog.
2. Cart/wishlist/quote.
3. Inventory reserve.
4. Tax/promo/payment/fraud.
5. Durable order/outbox.
6. Fulfillment allocation.
7. Carrier shipment/tracking.
8. Delivery/cancel/return/refund.
9. Seller payout/analytics.
10. Audit/reconciliation.

### Problem boundaries

This case covers direct and multi-seller e-commerce, catalog/search/cart/pricing/inventory/checkout/payment/order/fulfillment/logistics/returns/seller/fraud/recommendation. It does not claim proprietary provider architecture or complete tax/warehouse law.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Customer/auth/profile/address/account | Must |
| FR-02 | Product/SKU/variant/category/catalog | Must |
| FR-03 | Seller/merchant/offer/listing | Must |
| FR-04 | Search/filter/recommendation | Must |
| FR-05 | Cart/wishlist/promo/price/tax | Must |
| FR-06 | Inventory availability/reservation | Must |
| FR-07 | Checkout/payment/fraud/refund | Must |
| FR-08 | Order state/idempotency/cancel | Must |
| FR-09 | Fulfillment/pick/pack/ship | Must |
| FR-10 | Carrier/ETA/tracking | Must |
| FR-11 | Return/exchange/refund/restock | Must |
| FR-12 | Reviews/ratings/moderation | Should |
| FR-13 | Seller payout/performance | Must |
| FR-14 | Notifications/analytics/audit | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Search | p95 below 300 ms |
| NFR-02 | Checkout | p95 below 2 s |
| NFR-03 | Availability | 99.95% storefront/order |
| NFR-04 | Consistency | strong order/payment/reservation |
| NFR-05 | Catalog scale | billions SKUs/offers |
| NFR-06 | Inventory | atomic per SKU/warehouse/seller |
| NFR-07 | Durability | order/payment/shipment/return |
| NFR-08 | Security | account/payment/address/seller |
| NFR-09 | Regionality | tax/currency/address/regulation |
| NFR-10 | Observability | cart/checkout/fulfillment/refund |

### Out of scope

Named-provider architecture, exact tax jurisdiction, proprietary recommendation, full warehouse robotics, and provider-specific payment.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 1 billion |
| DAU | 300 million |
| Catalog SKUs/offers | 5 billion |
| Sellers | 50 million |
| Orders/day | 100 million |
| Search RPS | 5 million |
| Checkout RPS | 500,000 |
| Packages/day | 150 million |

### Back-of-envelope calculations

- Average orders/s = `100 million/86,400 ≈1,157`; peak 10× ≈11,570.
- 500,000 checkout RPS requires stateless checkout plus low-latency inventory/payment.
- 150 million packages/day ≈1,736/s average; peak much higher.
- 5 billion SKU/offer records require sharded catalog/index.
- Seller, warehouse, region multiply inventory state.

### Capacity implications

Catalog/search cache/index are regional. Cart and inventory partition. Checkout uses durable intent/order/payment ledgers. Fulfillment and carrier scale independently.

---

## 04 — Naive Architecture

One app server, database, cart, inventory, and payment call creates every order.

**Problems**

- Oversell.
- Payment duplicate.
- Search table scan.
- Fulfillment bottleneck.
- No return/fraud/seller isolation.
- No regional delivery/tax.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Oversell | bad order | atomic reserve |
| Checkout timeout | uncertain | intent/reconcile |
| Payment duplicate | charge | idempotency/outbox |
| Cart stale | wrong price | server reprice |
| Catalog stale | wrong state | outbox/index |
| Warehouse outage | delay | alternate allocation |
| Carrier outage | no tracking | provider pool |
| Fraud loss | abuse | risk/hold/review |
| Cancel race | shipped paid | state machine |
| Return abuse | loss | RMA/evidence |
| Seller hot key | load | shard/cache |
| Region mismatch | tax/fulfill | region policy |

---

## 06 — Architecture Evolution

### V1 — Catalog/cart/order

Database, catalog, cart, payment.

### V2 — Search/inventory

Index, SKU/offer, stock/reserve.

### V3 — Durable checkout/order

Intent, payment state, inventory lease, outbox.

### V4 — Fulfillment/logistics

Warehouse, pick/pack, carrier/tracking.

### V5 — Seller/return/fraud

Seller center, RMA/refund/restock/risk.

### V6 — Regional resilient

Regional catalog/cart/checkout/order/fulfillment and reconciliation.

### Proposed architecture

1. Catalog/search/offers return eligible product.
2. Cart/quote server-reprices/promo/tax.
3. Inventory reserves.
4. Fraud/payment state confirms.
5. Order ledger/outbox creates order.
6. Fulfillment allocates/pick/pack.
7. Carrier tracking/ETA.
8. Cancel/return/refund.
9. Seller payout/analytics.
10. Audit/reconcile/failover.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Storefront/API/checkout routing |
| TBD | Identity/Address | Account/profile/address |
| TBD | Seller/Offer | Listing/seller/offer/payout |
| TBD | Catalog/SKU | Product/variant/category |
| TBD | Search/Recommend | Query/filter/rank/merch |
| TBD | Cart/Pricing/Promo | Cart/quote/discount/tax |
| TBD | Inventory | Stock/reservation/warehouse |
| TBD | Checkout/Payment | Quote/auth/capture/refund |
| TBD | Fraud/Risk | Risk/hold/review |
| TBD | Order Ledger | State/outbox/idempotency |
| TBD | Fulfillment/WMS | Allocate/pick/pack |
| TBD | Carrier/Tracking | Label/ETA/tracking |
| TBD | Return/Settlement | RMA/refund/restock/payout |
| TBD | Analytics/Audit | Seller/customer/order/events |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/v1/search?q=&region=` | Search |
| GET | `/v1/products/{id}` | Product/SKU/offers |
| POST | `/v1/cart/items` | Add SKU/offer |
| PATCH | `/v1/cart/items/{id}` | Quantity/address |
| POST | `/v1/checkout/quotes` | Reprice/quote |
| POST | `/v1/orders` | Idempotent place |
| POST | `/v1/payments/{id}/capture` | Capture/refund |
| GET | `/v1/orders/{id}` | Order state |
| POST | `/v1/orders/{id}/cancel` | Cancel |
| GET | `/v1/orders/{id}/tracking` | Carrier/ETA |
| POST | `/v1/returns` | RMA/refund |
| POST | `/v1/sellers/{id}/offers` | Seller offer update |

### Illustrative data model

**catalog_skus**

| Field | Type | Purpose |
|---|---|---|
| product/SKU | IDs | Parent/variant |
| title/category/brand | fields | Catalog |
| attributes | JSON | Filter |
| seller/offer/price | fields | Marketplace |
| region/availability | fields | Eligibility |
| state | enum | Active/held/removed |

**inventory_reservations**

| Field | Type | Purpose |
|---|---|---|
| reservation_id | UUID | Idempotency |
| sku/warehouse/seller | IDs | Scope |
| quantity | integer | Reserve |
| order_intent | ID | Owner |
| expires_at | timestamp | Release |
| state | enum | Held/confirmed/released |

**orders**

| Field | Type | Purpose |
|---|---|---|
| order_id | UUID | Stable |
| customer/payment | IDs | Account |
| items/price/tax | JSON | Snapshot |
| reservation/payment | IDs | Dependencies |
| state | enum | Pending/paid/ship/cancel |
| outbox_id | UUID | Event |

**shipments/returns**

| Field | Type | Purpose |
|---|---|---|
| shipment_id | UUID | Package |
| order/item/warehouse | IDs | Allocation |
| carrier/tracking/ETA | fields | Logistics |
| state | enum | Pick/pack/transit/delivered |
| return/RMA/refund | fields | Return |

---

## 08 — Data Flow

### Search and catalog

1. Search loads region/currency/account.
2. Catalog/index filters offer/availability.
3. Ranker returns relevance/personalization.
4. Delivery/ETA is enriched.
5. Search returns SKU/offer.

### Cart and checkout

1. Cart writes SKU/offer/quantity.
2. Quote revalidates price/promo/tax/address.
3. Inventory atomically reserves.
4. Payment/fraud authorizes.
5. Order ledger commits/outbox.
6. Failure reconciles reservation/payment.

### Fulfillment

1. Order event allocates warehouse/seller.
2. WMS creates pick/pack tasks.
3. Carrier label/tracking.
4. Shipment updates order.
5. Cancel/return reconciles stock.

### Payment/refund

1. Payment ID/intent is idempotent.
2. Capture follows confirmable state.
3. Refund follows return/payment state.
4. Reconciliation handles provider delay.

### Seller/payout

1. Seller offer enters outbox.
2. Catalog/search/analytics consume.
3. Delivered/return/fee/refund forms payout.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Oversell | reservation conflict | reject/release |
| Checkout timeout | intent/provider state | reconcile/refund |
| Payment duplicate | payment ID | idempotent |
| Cart stale | quote mismatch | reprice |
| Catalog stale | index lag | reindex/fallback |
| Warehouse outage | task lag | alternate |
| Carrier outage | provider 5xx | alternate |
| Fraud outage | timeout | hold/fail closed |
| Cancel race | state mismatch | state machine |
| Return abuse | evidence/rules | hold/review |
| Region outage | health | regional failover |
| Payout mismatch | ledger reconcile | adjust/audit |

---

## 10 — Scaling

### Catalog/search

Shard by SKU/seller/category/region. Search index replicates. Popular product/detail is cached. Outbox updates search.

### Cart/inventory

Cart partitions by account/device. Inventory partitions by SKU/warehouse/seller. Reservation transaction is small and leased.

### Checkout/order

Checkout is stateless around durable intent/payment/inventory/order ledgers. Outbox drives fulfillment/refund.

### Fulfillment

Partition by warehouse/zone/seller. Provider/carrier pool. Tracking event normalizes.

### Region

Catalog/cart/checkout/fulfillment deploy regional. Settlement/payout reconciles regionally or centrally.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Reserve before pay | prevent oversell | timeout/release |
| Strong inventory | accurate | transaction latency |
| Eventual catalog | scale | stale |
| Central order | consistency | region latency |
| Multiple carrier | resilience | cost/routing |
| Cache price | latency | stale/promo |
| Strong fraud | loss control | false reject |
| Seller isolation | security | complexity |
| Read replica | scale | lag |
| Exact payout | accounting | reconciliation |

---

## 12 — Cost

### Cost drivers

- Catalog/search/storage.
- Checkout/inventory/order database.
- Payment/fraud.
- Warehouse/fulfillment/carrier.
- Return/refund/replenishment.
- CDN/recommendation/notification.
- Analytics/audit/seller payout.

### Estimation worksheet

Let `O` = orders/day, `A` = catalog items, `C` = checkout RPS, `P` = packages/day.

- Inventory records = SKU × warehouse/seller × region.
- Checkout cost = `C × quote/reserve/payment/risk`.
- Fulfillment = `P × warehouse/pack/carrier`.
- Return = return_rate × P × refund/restock.
- Catalog = index/storage/ingest.

Use provider/carrier/payment/tax costs.

---

## 13 — Security

- Authenticate customer/seller/admin and enforce MFA.
- Encrypt payment/address/PII; never store raw card.
- Scope seller listing/order/payout.
- Validate quote/order/cart server-side.
- Fraud/bot/account/refund controls.
- Sign payment/carrier/webhook events.
- Audit order/payment/inventory/return/admin.
- Data deletion/export/regional compliance.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Search | RPS/latency/zero/freshness |
| Cart | add/merge/reprice/promo |
| Checkout | quote/reserve/auth/order |
| Inventory | held/released/conflict |
| Payment | auth/capture/refund/reconcile |
| Fulfillment | allocate/pick/pack/ship |
| Carrier | label/ETA/tracking/delivery |
| Return | RMA/refund/restock |
| Fraud | hold/review/false/true |

Trace cart/intent/order/reservation/shipment IDs. Redact PII/payment. Alert on checkout failure, reservation leak, payment mismatch, warehouse lag, carrier outage, fraud spike, refund delay, and region outage.

---

## 15 — Simulation

### Learning objective

Demonstrate catalog/search/cart/pricing, inventory/checkout/payment, order, fulfillment/carrier/return, seller/fraud/recommendations, and region failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 300000000 | 10000 | 2000000000 |
| catalog_skus | Catalog SKUs/offers | Slider | 5000000000 | 10000 | 100000000000 |
| orders_per_day | Orders/day | Slider | 100000000 | 1000 | 1000000000 |
| checkout_rps | Checkout RPS | Slider | 500000 | 1 | 50000000 |
| search_rps | Search RPS | Slider | 5000000 | 1 | 50000000 |
| sellers | Sellers | Slider | 50000000 | 100 | 500000000 |
| warehouses | Warehouses | Slider | 10000 | 1 | 100000 |
| packages_per_day | Packages/day | Slider | 150000000 | 1000 | 1000000000 |

### Required scenarios

1. Search/catalog/offer.
2. Cart/reprice/promo.
3. Inventory reservation.
4. Payment/auth/capture/refund.
5. Timeout reconciliation.
6. Fulfillment/warehouse/carrier.
7. Cancel/partial cancel race.
8. Return/refund/restock.
9. Fraud hold/review.
10. Seller offer/payout.
11. Carrier outage/alternate.
12. Region outage/failover.

### Acceptance checks

- Oversell is prevented.
- Duplicate order/payment is suppressed.
- Reservation leaks are released.
- Quote/order is server-verified.
- Fulfillment/refund is idempotent.
- Return/restock reconciles.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design an e-commerce platform for 300 million DAU, 5 billion SKUs/offers, 100 million orders/day, 500,000 checkout RPS, 50 million sellers, and 150 million packages/day.

**Learner deliverables**

1. Requirements/capacity.
2. Catalog/search/seller.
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
| Q01 | Beginner | Catalog vs cart vs order? | Metadata vs mutable quote vs durable snapshot |
| Q02 | Beginner | Why reserve inventory? | Prevent oversell before payment |
| Q03 | Intermediate | How is duplicate payment prevented? | Idempotency/payment ID/outbox |
| Q04 | Intermediate | How is inventory reconciled? | Ledgers/reservation/ship/cancel/return |
| Q05 | Intermediate | How is checkout timeout handled? | Intent/provider reconcile/refund |
| Q06 | Intermediate | How is search refreshed? | Catalog/offer outbox/index |
| Q07 | Advanced | How are partial orders handled? | Line state/partial capture/refund |
| Q08 | Advanced | How is cancel race resolved? | State machine/warehouse/carrier |
| Q09 | Advanced | How are carriers selected? | Cost/ETA/capacity/region |
| Q10 | Advanced | How is fraud decided? | Risk/hold/review/appeal |
| Q11 | Advanced | How are promotions reconciled? | Server quote/order snapshot |
| Q12 | Advanced | How are seller offers isolated? | Seller/offer/RBAC/audit |
| Q13 | Advanced | How are returns restocked? | RMA/inspect/quarantine/restock |
| Q14 | Advanced | How are payouts accurate? | Delivered/return/fee/refund ledger |
| Q15 | Advanced | Which consistency differs? | Order/payment/inventory strong; catalog/search eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Users/SKU/orders/packages |
| Architecture/data flow | 15 | Catalog/cart/checkout/order |
| Inventory/payment/order | 20 | Reserve/auth/ledger/outbox |
| Fulfillment/logistics/return | 20 | WMS/carrier/tracking/RMA |
| Seller/search/fraud | 15 | Offer/index/risk/payout |
| Security/reliability/cost | 20 | PII/audit/failover/cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
