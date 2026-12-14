# CS-096 — Design Seller Marketplace

> **Content status:** Educational reference design. This case proposes a multi-vendor seller marketplace and does not claim to describe the private infrastructure of a named provider.
>
> **Source alignment:** The catalogue identifies this as Case 96 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-096 |
| System name | Multi-vendor seller marketplace |
| Real-world reference | Amazon/eBay/Flipkart-like marketplaces are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 96 |
| Difficulty | Intermediate |
| Short description | A multi-vendor platform for seller onboarding, KYC, catalog/offers, inventory, checkout split, order fulfillment, commission, payout, returns, reputation, moderation, and disputes. |
| Primary users | Buyers, sellers, marketplace operators, fulfillment, payment/payout |
| Key concepts | Seller onboarding, KYC, canonical product, offer, inventory, split order, commission, escrow/payout, rating, dispute |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Marketplace owns storefront/payment/identity/trust but sellers own offers, inventory, fulfillment, and policy.
- Canonical catalog and seller listing are separate.
- Buyer checkout can include multiple sellers and split shipment/payment.
- Platform commission, tax, refund, payout, fraud, and dispute are ledgered.
- All values are illustrative.

---

## 01 — Story

A seller registers and completes identity/KYC/tax/bank/region/compliance. Platform creates seller account and risk tier. A marketplace operator approves category/seller capabilities.

Seller creates/links catalog listing and offer, defines SKU/price/stock/fulfillment/shipping/return/region. Listing is validated, moderated, and indexed against canonical products.

Buyer searches and selects offers from multiple sellers. Cart/checkout creates seller-split order groups. Each seller inventory/reservation and fulfillment state is tracked independently. Payment may be authorized once and captured/refund/split by seller or order line.

Seller receives fulfillment request, picks/ships, and tracking is aggregated. Commission/fee/tax/refund/payout ledger settles after delivery/return window.

Moderation handles counterfeits, prohibited products, seller defects, buyer disputes, reviews, and performance.

### Actors

1. **Buyer:** Search/cart/checkout/order/return/dispute.
2. **Seller:** Onboard/list/inventory/ship/payout/return.
3. **Marketplace:** Catalog/search/payment/commission/trust.
4. **Seller onboarding:** KYC/tax/bank/compliance/risk.
5. **Offer/catalog:** Canonical/SKU/price/stock/listing.
6. **Checkout/order:** Split seller/payment/shipment.
7. **Fulfillment:** Seller/WMS/carrier/tracking.
8. **Payment/payout:** Capture/split/refund/settlement.
9. **Moderation/dispute:** Listing/seller/buyer/claim.
10. **Analytics/audit:** Seller/buyer/platform metrics.

### Core journey

1. Seller onboard/KYC/bank.
2. Create/list/offer/inventory.
3. Moderation/index/store.
4. Buyer search/cart/checkout.
5. Split offers/reservations/payment.
6. Seller fulfillment/shipment.
7. Delivery/return/dispute.
8. Commission/refund/fee ledger.
9. Payout seller.
10. Reputation/moderation/audit.

### Problem boundaries

This case covers multi-vendor onboarding/listing/offers, split checkout/inventory/payment/fulfillment, payout/commission/refunds, reputation/moderation/disputes, and analytics. It does not claim a named marketplace's internals or complete tax/financial operations.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Seller onboarding/KYC/tax/bank/compliance | Must |
| FR-02 | Seller identity/team/RBAC/region | Must |
| FR-03 | Canonical product/seller listing/offer | Must |
| FR-04 | Seller inventory/pricing/fulfillment/returns | Must |
| FR-05 | Buyer search/cart/multi-seller checkout | Must |
| FR-06 | Split inventory/order/payment/shipment | Must |
| FR-07 | Commission/fee/tax/payout ledger | Must |
| FR-08 | Seller dashboard/analytics/settlement | Must |
| FR-09 | Listing moderation/counterfeit/prohibited | Must |
| FR-10 | Buyer/seller review/rating/dispute | Must |
| FR-11 | Return/refund/replacement/restock | Must |
| FR-12 | Order tracking/cancellation/partial | Must |
| FR-13 | Fraud/seller abuse/payment risk | Must |
| FR-14 | Notifications/audit/support | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Checkout | p95 below 2 s |
| NFR-02 | Availability | 99.95% marketplace |
| NFR-03 | Consistency | strong order/payment/payout; eventual listing |
| NFR-04 | Scale | millions sellers/billions offers/orders |
| NFR-05 | Seller isolation | tenant/RBAC/data/payment |
| NFR-06 | Payout | reconciled/durable/hold |
| NFR-07 | Fraud/moderation | real-time + review |
| NFR-08 | Security | KYC/tax/bank/PII/audit |
| NFR-09 | Regionality | tax/currency/market policy |
| NFR-10 | Observability | listing/checkout/seller/ledger |

### Out of scope

Named-provider internals, exact tax law, banking/PCI implementation, and complete WMS.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Sellers | 50 million |
| Active listings/offers | 50 billion |
| DAU | 300 million |
| Orders/day | 100 million |
| Multi-seller orders | 20% |
| Checkout RPS | 500,000 |
| Payout/ledger events/s | 2 million |
| Regions | 50 |

### Back-of-envelope calculations

- 100 million orders/day ≈1,157/s average; peak 10–100×.
- 20% split orders create 20 million seller sub-orders/day.
- 50 billion offers require seller/SKU/region sharding/search.
- 2 million payout/ledger events/s requires partitioned ledger/outbox.

### Capacity implications

Seller and offer partitions isolate hot sellers. Checkout splits by seller. Settlement ledger is append/durable. Payout uses batching/reconciliation.

---

## 04 — Naive Architecture

One database stores seller, product, inventory, order, and payout. Payment/fulfillment calls synchronous.

**Problems**

- Seller data mixed.
- Hot offer/seller lock.
- Split payment uncertain.
- Payout duplicate.
- Moderation/Fraud delayed.
- Dispute/return inconsistent.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Seller collision | account/data | tenant/RBAC/KYC |
| Offer hot key | DB load | seller/SKU shard |
| Split checkout partial | wrong order | seller sub-order |
| Payment split wrong | loss | capture/ledger |
| Fulfillment one seller | partial | per-seller shipment |
| Payout duplicate | money loss | payout ID/ledger |
| Refund wrong | seller/fee | return/settlement |
| Fraud seller | prohibited | hold/moderate |
| Review abuse | trust | verified/evidence |
| Catalog misuse | counterfeit | canonical/moderate |
| Cross-region KYC | compliance | region policy |
| Dispute stale | support | ledger/evidence |

---

## 06 — Architecture Evolution

### V1 — Single seller/store

Catalog/order/payment.

### V2 — Seller/offer

Tenant/seller, listing, inventory.

### V3 — Split checkout

Seller sub-orders/payment/fulfillment.

### V4 — Payout/commission

Ledger/fee/refund/settlement.

### V5 — Moderation/dispute/reputation

Risk/KYC/listing/review/claim.

### V6 — Regional resilience

Regional seller/offer/ledger/payment/support.

### Proposed architecture

1. Seller onboarding/KYC/bank.
2. Canonical/offer/listing moderation.
3. Inventory/search/checkout.
4. Split seller sub-orders/reservations.
5. Payment split/capture/refund.
6. Seller fulfill/ship/tracking.
7. Commission/refund/fee ledger.
8. Payout batching/reconcile.
9. Review/dispute/moderation.
10. Regional audit/analytics.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Marketplace/seller/control |
| TBD | Seller Identity | Account/KYC/tax/bank/team |
| TBD | Listing/Offer | Canonical/listing/price/stock |
| TBD | Catalog/Moderation | Approve/index/counterfeit |
| TBD | Search/Recommend | Multi-seller offer/relevance |
| TBD | Cart/Checkout | Multi-seller split/quote |
| TBD | Inventory | Seller/SKU/reserve |
| TBD | Order/Seller Suborder | Split state/outbox |
| TBD | Payment/Split | Capture/refund/split |
| TBD | Fulfillment/Tracking | Seller/warehouse/ship |
| TBD | Commission/Ledger | Fee/tax/refund/payout |
| TBD | Payout | Bank/hold/reconcile |
| TBD | Reputation/Dispute | Rating/review/claim |
| TBD | Fraud/Moderation | Seller/listing/payment risk |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/sellers` | Onboarding |
| POST | `/v1/sellers/{id}/kyc` | KYC/bank/tax |
| POST | `/v1/sellers/{id}/offers` | Create offer |
| GET | `/v1/search?q=&seller=` | Search offers |
| POST | `/v1/cart/items` | Add seller offer |
| POST | `/v1/orders/intents` | Split checkout |
| POST | `/v1/orders/{id}/seller/{seller}/ship` | Seller shipment |
| POST | `/v1/returns` | Buyer return |
| POST | `/v1/payouts/{seller}` | Payout |
| POST | `/v1/disputes` | Claim/dispute |
| POST | `/v1/moderation/listings/{id}` | Approve/reject |

### Illustrative data model

**sellers**

| Field | Type | Purpose |
|---|---|---|
| seller_id | UUID | Stable |
| account/kyc/tax/bank | fields | Compliance |
| region/status/risk | fields | Scope |
| payout/settlement | fields | Money |
| state | enum | Pending/active/suspended |

**offers**

| Field | Type | Purpose |
|---|---|---|
| seller/offer/SKU | IDs | Tenant/item |
| price/stock/ship/return | fields | Sale |
| region/condition | fields | Eligibility |
| moderation/state | fields | Approval |
| version/outbox | fields | Sync |

**marketplace_orders**

| Field | Type | Purpose |
|---|---|---|
| order_id | UUID | Parent |
| buyer/payment/address | IDs/JSON | Customer |
| suborders | list | Seller split |
| total/fee/tax | fields | Money |
| state/outbox | fields | Lifecycle |

**seller_suborders**

| Field | Type | Purpose |
|---|---|---|
| suborder_id | UUID | Seller |
| order/seller/items | IDs/JSON | Scope |
| inventory/payment/ship | IDs | Dependencies |
| fee/commission/refund | fields | Ledger |
| state | enum | Lifecycle |

**ledger_entries**

| Field | Type | Purpose |
|---|---|---|
| ledger_id/event_id | IDs | Idempotency |
| seller/buyer/order | IDs | Scope |
| debit/credit/fee | fields | Money |
| state/payout/refund | fields | Settlement |
| occurred_at/source | fields | Audit |

---

## 08 — Data Flow

### Seller onboarding/listing

1. Seller registers/KYC/tax/bank.
2. Risk/compliance approves.
3. Seller creates canonical/listing/offer.
4. Moderation validates.
5. Catalog/search/index publishes.

### Split checkout

1. Cart groups offers by seller.
2. Inventory reserves seller/SKU.
3. Payment authorizes split/capture.
4. Parent/suborders commit/outbox.
5. Seller fulfillment requests.

### Fulfillment/return

1. Seller WMS/carrier ships.
2. Tracking updates suborder.
3. Return creates RMA/refund.
4. Restock/fee/commission adjust.

### Payout

1. Delivered/return window commits seller amounts.
2. Commission/tax/refund/fee ledger.
3. Payout batch to bank.
4. Reconciliation handles provider delay.

### Moderation/dispute

1. Listing/seller/buyer evidence.
2. Risk/moderation hold/refund.
3. Dispute adjudication and ledger.
4. Reputation/review updates.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Seller KYC fail | verification | hold/review |
| Listing counterfeit | risk/report | quarantine |
| Offer stale | index/stock | reindex/deny |
| Split inventory fail | partial reservation | cancel/release |
| Payment split timeout | provider state | reconcile/refund |
| Seller fulfill fail | suborder lag | cancel/reallocate |
| Payout duplicate | payout ID | idempotent |
| Refund wrong fee | ledger diff | hold/reconcile |
| Dispute stale | evidence lag | review |
| Seller hot offer | DB load | shard/cache |
| Cross-region policy | mismatch | region deny |
| Region outage | health | regional replay |

---

## 10 — Scaling

### Seller/offer

Shard by seller/SKU/region. Offer index/search regional. Hot seller isolation/queue.

### Checkout

Parent order and seller suborders. Atomic reserve/payment event. Outbox each seller.

### Ledger/payout

Append entries by seller/order/payout. Batch payout and reconcile provider.

### Moderation

Async listing/risk queue. High-risk/fraud hold. Evidence retained.

### Region

Seller/KYC/bank/ledger region policy. Cross-region settlement explicit.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Split order | seller isolation | complexity |
| Central payment | UX | split reconciliation |
| Seller WMS | flexibility | variability |
| KYC strict | trust | onboarding delay |
| Ledger | audit | storage |
| Batch payout | cost | delay |
| Async moderation | scale | unsafe delay |
| Strong payout | accuracy | provider latency |
| Central catalog | quality | seller mapping |

---

## 12 — Cost

### Cost drivers

- Seller/onboarding/KYC.
- Offer/list/search/inventory.
- Payment/split/refund.
- Fulfillment/return/carrier.
- Ledger/payout/bank.
- Moderation/fraud/dispute.
- Analytics/region/storage.

### Estimation worksheet

Let `S` = sellers, `L` = offers, `O` = orders/day, `P` = split sellers/order.

- Offer storage = `L × region/replica`.
- Split checkout = `O × P × reserve/payment/fulfillment`.
- Payout events = delivered/return/refund/fee.
- Moderation = listing/report/fraud review.
- Ledger = event × retention.

Use provider/payment/bank/region pricing.

---

## 13 — Security

- Seller KYC/tax/bank and role scope.
- Separate buyer/seller PII/payment.
- Signed listing/order/payout/provider events.
- Prevent cross-seller data and payment access.
- Moderation/counterfeit/fraud controls.
- Encrypt bank/tax/PII and retain audit.
- Audit seller listing/order/payout/override.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Seller | onboard/KYC/bank/risk |
| Listing | create/moderate/index/reject |
| Offer | stock/price/region/latency |
| Checkout | split/reserve/payment/order |
| Fulfillment | ship/cancel/tracking/return |
| Ledger | fee/refund/payout/drift |
| Payout | success/retry/hold/duplicate |
| Dispute | open/claim/refund/reputation |

Propagate seller/offer/parent/suborder/payment/payout IDs. Redact KYC/bank/PII. Alert KYC backlog, listing counterfeit, split failure, payout duplicate, ledger drift, refund mismatch, seller abuse, and region outage.

---

## 15 — Simulation

### Learning objective

Demonstrate seller onboarding/listing, split checkout/payment/fulfillment, payout/ledger, moderation/dispute, return/refund, and region failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| sellers | Sellers | Slider | 50000000 | 100 | 500000000 |
| active_offers | Active offers | Slider | 50000000000 | 10000 | 1000000000000 |
| orders_per_day | Orders/day | Slider | 100000000 | 1000 | 1000000000 |
| checkout_rps | Checkout RPS | Slider | 500000 | 1 | 50000000 |
| split_seller_ratio | Split seller ratio | Slider | 0.2 | 0 | 1 |
| payout_events_per_second | Payout events/s | Slider | 2000000 | 1 | 100000000 |
| region_count | Regions | Slider | 50 | 1 | 100 |
| dispute_rate | Dispute rate | Slider | 0.001 | 0 | 1 |

### Required scenarios

1. Seller onboard/KYC/bank.
2. Listing/offer/moderation.
3. Multi-seller cart/split order.
4. Inventory/payment split timeout.
5. Seller fulfillment/ship.
6. Delivery/return/refund.
7. Commission/fee/payout.
8. Payout duplicate/reconcile.
9. Dispute/evidence/reputation.
10. Counterfeit/prohibited listing.
11. Seller fraud suspension.
12. Region failover.

### Acceptance checks

- Seller cannot access other seller data.
- Split order fails atomically or reconciles.
- Payout is idempotent.
- Return adjusts commission/fee.
- Moderation holds prohibited listing.
- Dispute updates ledger once.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design a seller marketplace for 50 million sellers, 50 billion offers, 100 million orders/day, 500,000 checkout RPS, 20% split seller orders, and 2 million payout events/s.

**Learner deliverables**

1. Requirements/capacity.
2. Seller onboarding.
3. Catalog/offer/moderation.
4. Split checkout.
5. Payment/fulfillment.
6. Ledger/payout.
7. Return/dispute.
8. Seller reputation.
9. Security/region/cost.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Marketplace vs single seller? | Seller isolation/offer/split/payout |
| Q02 | Beginner | Canonical vs seller listing? | Shared catalog vs seller offer |
| Q03 | Intermediate | How is split checkout modeled? | Parent/order seller suborders |
| Q04 | Intermediate | How is seller inventory reserved? | Seller/SKU/location lease |
| Q05 | Intermediate | How is payment split? | Capture/refund/ledger seller allocation |
| Q06 | Intermediate | How is payout calculated? | Delivered/refund/fee/tax ledger |
| Q07 | Advanced | How is payout duplicate prevented? | Payout ID/ledger outbox |
| Q08 | Advanced | How are seller disputes handled? | Evidence/hold/refund/reputation |
| Q09 | Advanced | How are counterfeit listings prevented? | Moderation/risk/identity/report |
| Q10 | Advanced | How is seller data isolated? | Tenant/RBAC/keys/search/audit |
| Q11 | Advanced | How are partial shipments reconciled? | Suborder/line/shipment state |
| Q12 | Advanced | How are returns/refunds settled? | RMA/restock/refund/commission |
| Q13 | Advanced | How is KYC fail handled? | Hold/pending/review/no payout |
| Q14 | Advanced | How is a hot seller scaled? | Shard/queue/cache/limit |
| Q15 | Advanced | Which consistency differs? | Order/payment/payout strong; listing/reputation eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Sellers/offers/orders/payout |
| Architecture/data flow | 15 | Seller/offer/split/order |
| Split checkout/payment | 20 | Suborder/reserve/capture |
| Payout/ledger/return | 20 | Fee/refund/reconcile |
| Moderation/reputation/dispute | 15 | KYC/risk/review |
| Security/reliability/cost | 20 | Tenant/audit/region/failover |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
