# CS-082 — Design Flipkart

> **Content status:** Educational reference design. This case proposes a Flipkart-like Indian e-commerce marketplace and does not claim to describe Flipkart's private infrastructure.
>
> **Source alignment:** The catalogue identifies this as Case 82 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-082 |
| System name | Indian multi-seller e-commerce marketplace |
| Real-world reference | Flipkart and other Indian marketplaces are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case time | 82 |
| Difficulty | Intermediate |
| Short description | A large-scale Indian marketplace covering catalog/search, seller offers, cart/pricing, flash sale capacity, inventory reservation, payment/COD, order/warehouse, pincode ETA, tracking, returns, and seller operations. |
| Primary users | Customers, sellers, warehouses, couriers, payment/fraud, operators |
| Key concepts | Marketplace, catalog, search, pin code, flash sale, inventory lease, COD, order, hub/spoke, ETA, return |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Platform supports Indian customers, sellers, pin codes, GST/tax, regional delivery, and COD/payment options.
- Flash sales require preallocation/queue/lease rather than ad hoc database polling.
- Seller offers and marketplace inventory differ from one canonical catalog.
- Fulfillment can use marketplace centers or seller/self-ship logistics.
- All values are illustrative.

---

## 01 — Story

A customer enters a pin code and searches for a product. Catalog/search service returns matching SKUs, seller offers, price/promo, delivery promise, stock, and seller serviceability. A pincode service validates address, service type, ETA, and cash-on-delivery availability.

Customer adds a seller/SKU/quantity to cart. Cart and pricing validate price/promo/tax/address and reprice at checkout. For flash sale, a demand gate, virtual queue, and inventory lease prevent oversell and database stampede.

Checkout creates an idempotent order intent. Inventory reserves quantity for the selected seller/warehouse. Payment or COD/fraud risk determines whether order is confirmed. Order service writes a durable ledger/outbox event.

Fulfillment routing allocates marketplace/seller nodes by pin code, stock, SLA, courier, and cost. WMS creates pick/pack tasks; carrier/hub receives packages and tracking updates. The customer sees pin-code ETA, movement, COD status, and partial/return state.

### Actors

1. **Customer:** Search/cart/checkout/order/track/return.
2. **Seller:** Listing/offer/inventory/ship/payout.
3. **Catalog:** Product/SKU/variant/offer/metadata.
4. **Search/ranking:** Query/filter/promo/sort/pincode.
5. **Cart/pricing:** Quote/promo/GST/address/COD.
6. **Flash sale:** Admission/queue/lease.
7. **Inventory:** Stock/reservation/warehouse.
8. **Payment/fraud:** UPI/card/wallet/COD/risk.
9. **Order:** Ledger/state/outbox/idempotency.
10. **Fulfillment/logistics:** WMS/hub/courier/ETA/tracking.
11. **Returns/settlement:** RMA/refund/restock/payout.

### Core journey

1. Pincode/catalog/search.
2. Offer/ETA/price/promo.
3. Cart quote and address.
4. Flash gate/queue or direct checkout.
5. Inventory reserve and payment/COD.
6. Order ledger/outbox.
7. Seller/warehouse allocation.
8. Carrier/hub movement/tracking.
9. Delivery/partial/return/refund.
10. Seller settlement/audit.

### Problem boundaries

This case covers a large Indian multi-seller marketplace, sale spikes, pincode/serviceability, inventory, COD/digital payment, WMS/logistics/returns, seller operations, fraud, GST/tax, and observability. It does not claim proprietary Flipkart architecture or exact warehouse algorithms.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | User/auth/address/pincode/account | Must |
| FR-02 | Seller listing/offer/inventory/payout | Must |
| FR-03 | Product/SKU/variant/category catalog | Must |
| FR-04 | Search/filter/offer/ETA/ranking | Must |
| FR-05 | Cart/wishlist/promo/GST/COD | Must |
| FR-06 | Flash sale admission/queue/lease | Must |
| FR-07 | Inventory reservation and oversell prevention | Must |
| FR-08 | UPI/card/wallet/netbanking/COD | Must |
| FR-09 | Order state/cancel/partial order | Must |
| FR-10 | Warehouse allocation/pick/pack/ship | Must |
| FR-11 | Pincode/courier/hub/ETA/tracking | Must |
| FR-12 | Return/replacement/refund/restock | Must |
| FR-13 | Review/report/moderation/fraud | Must |
| FR-14 | Seller/settlement/analytics | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Search | p95 below 300 ms |
| NFR-02 | Checkout | p95 below 2 s; atomic inventory |
| NFR-03 | Sale spike | queue/admission 10×+ normal |
| NFR-04 | Availability | 99.95% storefront/order |
| NFR-05 | Consistency | strong order/payment/reservation |
| NFR-06 | Pincode service | regional/cache/authoritative ETA |
| NFR-07 | Durability | order/payment/shipment/return ledger |
| NFR-08 | Security | account/payment/seller/address |
| NFR-09 | Fraud | real-time + review |
| NFR-10 | Observability | sale/checkout/fulfillment/tracking |

### Out of scope

Exact proprietary Flipkart implementation, tax jurisdiction completeness, carrier internals, or warehouse optimization.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 500 million |
| DAU | 100 million |
| Catalog SKUs/offers | 500 million |
| Sellers | 20 million |
| Orders/day | 50 million |
| Flash sale peak RPS | 5 million |
| Normal checkout RPS | 300,000 |
| Pincodes | 250,000 |
| Warehouses/hubs | 20,000 |

### Back-of-envelope calculations

- Normal orders/s = `50 million/86,400 ≈579`; flash/peak 10–100×.
- 5 million sale RPS requires virtual queue/admission and cached catalog.
- 300,000 checkout RPS requires inventory/payment lease capacity.
- 500 million offer/SKU records require sharded catalog/search.
- 250,000 pincode × carriers/sellers/service types need regional cache/index.

### Capacity implications

Catalog/search cache absorbs sale spikes. Virtual queue gates hot SKU. Inventory partition prevents oversell. Payment/COD/fraud isolate provider. Fulfillment/logistics scale by region/hub.

---

## 04 — Naive Architecture

One app server, database, cart, inventory, payment, and shipping create all orders.

**Problems**

- Flash sale database stampede.
- Oversell.
- Payment duplicate.
- Pincode/ETA query bottleneck.
- Fulfillment/carrier single path.
- Seller/catalog hot key.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Flash sale stampede | outage | queue/admission/preallocation |
| Oversell | canceled order | atomic reservation |
| Pincode stale | wrong ETA | regional cache/version |
| COD abuse | loss | risk/COD limit |
| Cart stale | wrong price/tax | reprice/quote |
| Payment timeout | uncertain | idempotent reconcile |
| Warehouse outage | delay | alternate allocation |
| Carrier outage | no tracking | provider pool |
| Seller hot offer | DB load | shard/cache |
| Cancel race | paid/shipped | state machine |
| Return abuse | loss | RMA/evidence/inspect |
| GST mismatch | compliance | server tax snapshot |

---

## 06 — Architecture Evolution

### V1 — Catalog/cart/order

Database, source, cart, payment.

### V2 — Search/pincode inventory

Search index, offer/cache, serviceability/ETA.

### V3 — Flash admission/reservation

Queue, preallocation, inventory lease.

### V4 — Durable checkout/payment

Intent, payment/outbox, reconciliation.

### V5 — Fulfillment/logistics/returns

WMS/hub/carrier/tracking/RMA/refund.

### V6 — Regional resilient marketplace

Regional catalog/cart/checkout/fulfillment and cross-region settlement.

### Proposed architecture

1. Pincode/catalog/search returns offers/ETA.
2. Cart/quote reprice/promo/GST/COD.
3. Sale gate/admission/lease for hot SKU.
4. Inventory reserve and payment/fraud.
5. Order ledger/outbox.
6. Fulfillment allocation/WMS.
7. Carrier/hub/tracking.
8. Cancellation/return/refund.
9. Seller settlement/analytics.
10. Regional failover/reconciliation.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Storefront/API/checkout routing |
| TBD | Customer/Address | Account/profile/pincode |
| TBD | Seller/Offer | Seller/listing/offer/payout |
| TBD | Catalog/SKU | Product/variant/category |
| TBD | Search/Recommend | Query/filter/rank/merch |
| TBD | Pincode/ETA | Serviceability/courier/hub/ETA |
| TBD | Cart/Pricing/Promo | Cart/price/GST/COD |
| TBD | Flash Sale Gateway | Queue/admission/preallocation |
| TBD | Inventory | Stock/reservation/lease |
| TBD | Payment/Fraud | UPI/card/wallet/COD/risk |
| TBD | Order Ledger | State/outbox/idempotency |
| TBD | Fulfillment/WMS | Allocate/pick/pack |
| TBD | Carrier/Tracking | Label/hub/ETA/proof |
| TBD | Return/Settlement | RMA/refund/restock/payout |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/v1/search?q=&pincode=` | Search local offers |
| GET | `/v1/products/{id}/offers?pincode=` | Pincode seller offers |
| POST | `/v1/cart/items` | Add SKU/offer |
| POST | `/v1/checkout/quotes` | Reprice/GST/COD/quote |
| POST | `/v1/sales/{sku}/admit` | Flash sale admission |
| POST | `/v1/orders` | Idempotent place order |
| POST | `/v1/payments/{id}/capture` | Capture/refund |
| GET | `/v1/orders/{id}/tracking` | Pincode/ship/ETA |
| POST | `/v1/orders/{id}/cancel` | Cancel |
| POST | `/v1/returns` | RMA/refund |
| POST | `/v1/sellers/{id}/offers` | Seller offer update |

### Illustrative data model

**seller_offers**

| Field | Type | Purpose |
|---|---|---|
| seller_offer_id | UUID | Offer |
| sku/product | IDs | Catalog |
| price/promo/GST | fields | Quote |
| region/pincode | fields | Service |
| stock/fulfillment | fields | Availability |
| state | enum | Active/held/removed |

**inventory_reservations**

| Field | Type | Purpose |
|---|---|---|
| reservation_id | UUID | Idempotency |
| offer/sku/warehouse | IDs | Scope |
| quantity | integer | Stock |
| order_intent | ID | Owner |
| expires_at | timestamp | Release |
| state | enum | Held/confirmed/released |

**orders**

| Field | Type | Purpose |
|---|---|---|
| order_id | UUID | Stable |
| customer/payment | IDs | Account |
| items/price/GST | JSON | Snapshot |
| address/pincode | fields | Fulfillment |
| payment/COD | enum | Method |
| state | enum | Pending/paid/ship/cancel |
| outbox_id | UUID | Event |

**shipments**

| Field | Type | Purpose |
|---|---|---|
| shipment_id | UUID | Package |
| order/line/warehouse | IDs | Allocation |
| hub/carrier/tracking | fields | Route |
| ETA/actual | timestamps | Promise |
| state | enum | Pick/pack/transit/delivered |

---

## 08 — Data Flow

### Search and offer

1. Pincode/customer query reaches search.
2. Catalog/index filters SKU/seller/availability.
3. Pincode service returns serviceability/ETA/COD.
4. Ranking applies relevance/price/promo.
5. Search returns offers.

### Flash sale and cart

1. Sale gateway checks user/SKU and virtual queue.
2. Admission creates short lease/token.
3. Cart/checkout validates SKU/offer/quantity/pincode.
4. Quote calculates price/promo/GST/COD.
5. Inventory atomically reserves.

### Checkout and order

1. Payment/fraud or COD/risk decides.
2. Order ledger creates confirmed/cancel state.
3. Outbox sends fulfillment/payment/notification.
4. Timeout reconciles provider/reservation.

### Fulfillment

1. Fulfillment allocates warehouse/seller/hub.
2. WMS creates pick/pack/label tasks.
3. Carrier/hub publishes tracking.
4. Pincode ETA and actual updates reconcile.

### Return and settlement

1. RMA validates order/eligibility.
2. Carrier receives/inspects return.
3. Restock/quarantine/refund/payout events.
4. Seller settlement reconciles fee/return.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Sale stampede | queue/admission | rate/preallocate/cache |
| Oversell | reservation conflict | reject/release |
| Pincode stale | service mismatch | authoritative recheck |
| COD fraud | risk score | COD hold/restrict |
| Payment timeout | provider state | reconcile/refund |
| Warehouse outage | task lag | alternate node/seller |
| Carrier outage | provider 5xx | alternate carrier |
| Search stale | index lag | reindex/fallback |
| Cancel race | state mismatch | state machine |
| Return abuse | evidence/rules | hold/review |
| GST mismatch | quote snapshot | reject/recompute |
| Region outage | health | regional failover |

---

## 10 — Scaling

### Catalog/search

Shard catalog/offer by category/SKU/seller/region. Search index replicates. Pincode/delivery promise cache is separately partitioned.

### Flash sale

Virtual queue/admission limits. Preallocate SKU inventory and short leases. Read-only catalog/product cache survives rush.

### Inventory/checkout

SKU/warehouse/seller shards prevent hot lock. Inventory reserve transaction is small. Payment/COD/fraud isolate provider.

### Fulfillment

WMS partitions hub/warehouse/zone. Carrier pool and route service scale independently. Tracking event pipeline normalizes provider schemas.

### Regional

Pin codes, tax, warehouse, carrier, payment deploy regional. Settlement can reconcile centrally or through regional ledgers.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Virtual queue | sale protect | wait UX |
| Preallocate stock | speed | stranded inventory |
| Reserve before pay | oversell control | timeout/release |
| COD | reach | return/fraud |
| Exact GST | compliance | recompute/latency |
| Cache ETA | speed | stale |
| Multi carrier | resilience | cost/routing |
| Central order | consistency | regional latency |
| Seller self-ship | reach | variability |
| Strong fraud | loss control | false reject |

---

## 12 — Cost

### Cost drivers

- Catalog/search/CDN.
- Sale queue/admission/caches.
- Checkout/inventory/order/payment/fraud.
- Warehouse/WMS/pick/pack.
- Carrier/hub/last-mile/returns.
- GST/tax/payout/compliance.
- Notifications/analytics/support.

### Estimation worksheet

Let `O` = orders/day, `Q` = sale RPS, `P` = packages/day, `R` = return rate.

- Inventory records = SKU × warehouse/seller.
- Sale queue cost = `Q × queue/admission/lease`.
- Fulfillment cost = `P × warehouse/pack/carrier`.
- Return cost = `P × R × inspect/refund/restock`.
- Payment cost = transactions × provider/tender.

Use carrier/payment/tax/provider pricing.

---

## 13 — Security

- Authenticate customer/seller/admin and enforce MFA.
- Encrypt address/payment/PII; never store raw credentials.
- Scope seller catalog/order/payout.
- Server-recompute price/GST/promo/address.
- Risk/COD/fraud controls.
- Sign provider/webhook events and idempotency.
- Audit order/payment/inventory/return/admin.
- Prevent sale queue/account abuse and bot checkout.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Search | RPS, latency, zero, offer freshness |
| Pincode | cache/ETA/COD/serviceability |
| Sale | queue/admit/reject/lease |
| Checkout | quote/reserve/auth/order |
| Inventory | held/released/conflict |
| Payment | UPI/card/COD/auth/refund |
| Fulfillment | allocate/pick/pack/ship |
| Carrier | label/hub/ETA/delivery |
| Return | RMA/refund/restock |

Trace customer/cart/intent/order/reservation/shipment IDs. Redact PII/payment/address. Alert on sale queue, oversell, pincode stale, checkout failure, reservation leak, payment mismatch, warehouse lag, carrier outage, COD fraud, and region outage.

---

## 15 — Simulation

### Learning objective

Demonstrate search/pincode, flash sale, cart/pricing, inventory/payment, fulfillment, carrier tracking, returns, seller, fraud, and regional failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 100000000 | 10000 | 1000000000 |
| catalog_skus | Catalog SKUs/offers | Slider | 500000000 | 10000 | 10000000000 |
| orders_per_day | Orders/day | Slider | 50000000 | 1000 | 1000000000 |
| flash_sale_rps | Flash sale RPS | Slider | 5000000 | 1 | 50000000 |
| checkout_rps | Checkout RPS | Slider | 300000 | 1 | 50000000 |
| sellers | Sellers | Slider | 20000000 | 100 | 500000000 |
| pincodes | Pincodes | Slider | 250000 | 1 | 1000000 |
| warehouses | Warehouses/hubs | Slider | 20000 | 1 | 100000 |

### Required scenarios

1. Search/pincode/offer/ETA.
2. Flash sale queue/admission.
3. Cart/promo/GST/COD.
4. Inventory reserve success/failure.
5. UPI/card/wallet/COD risk.
6. Payment timeout reconciliation.
7. Warehouse/alternate/seller allocation.
8. Carrier/hub/ETA/tracking.
9. Cancel/partial cancel race.
10. Return/refund/restock.
11. Seller update/payout.
12. Region/outage/fraud spike.

### Acceptance checks

- Flash sale oversell is prevented.
- Pincode/search/CDT is consistent.
- Cart/checkout server-reprices.
- Payment and COD reconcile.
- Warehouse/carrier cancellation race is safe.
- Refund/restock is idempotent.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design Flipkart-like marketplace for 100 million DAU, 500 million SKUs/offers, 50 million orders/day, 5 million flash-sale RPS, 300,000 normal checkout RPS, 250,000 pincodes, and 20,000 warehouses/hubs.

**Learner deliverables**

1. Requirements/capacity.
2. Catalog/search/pincode.
3. Flash sale/queue.
4. Cart/pricing/GST/COD.
5. Inventory/reservation.
6. Payment/fraud/order.
7. Warehouse/carrier/tracking.
8. Return/seller/payout.
9. Regional/cost/security.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Catalog vs seller offer? | Canonical product vs seller price/stock |
| Q02 | Beginner | Why queue flash sale? | Protect checkout/inventory/payment |
| Q03 | Intermediate | How is oversell prevented? | Atomic warehouse/SKU reservation |
| Q04 | Intermediate | How is pincode ETA calculated? | Region/courier/hub/sla/service/cache |
| Q05 | Intermediate | How is COD risk decided? | Account/pincode/order/device/risk |
| Q06 | Intermediate | How is payment retried? | Idempotency/provider state/outbox |
| Q07 | Advanced | How are preallocated sale slots released? | Lease expiry/order/cancel |
| Q08 | Advanced | How are GST totals reconciled? | Server quote/order/return snapshot |
| Q09 | Advanced | How are carrier failures handled? | Provider pool/hub/alternate/ETA |
| Q10 | Advanced | How is cancel race resolved? | State machine/warehouse/carrier |
| Q11 | Advanced | How are returns restocked? | RMA/inspect/quarantine/restock |
| Q12 | Advanced | How is seller payout accurate? | Delivered/return/fee/refund ledger |
| Q13 | Advanced | How are hot offers scaled? | Shard/cache/lease/queue |
| Q14 | Advanced | How is search freshness maintained? | Offer/catalog outbox/index |
| Q15 | Advanced | Which consistency differs? | Order/payment/inventory strong; catalog/search ETA eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Users/SKU/orders/sale |
| Architecture/data flow | 15 | Catalog/cart/checkout/order |
| Flash/inventory/payment | 20 | Queue/reserve/COD/fraud |
| Fulfillment/logistics | 20 | WMS/hub/carrier/ETA |
| Seller/search/pincode | 15 | Offer/index/tax/service |
| Security/reliability/cost | 20 | PII/audit/failover/cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
