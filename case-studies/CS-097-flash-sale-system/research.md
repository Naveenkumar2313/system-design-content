# CS-097 — Design Flash Sale System

> **Content status:** Educational reference design. This case proposes a flash sale platform and does not claim to describe the private infrastructure of a named commerce provider.
>
> **Source alignment:** The catalogue identifies this as Case 97 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-097 |
| System name | High-concurrency flash sale platform |
| Real-world reference | Large flash sale events from Amazon/Flipkart/e-commerce platforms are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 97 |
| Difficulty | Intermediate |
| Short description | A limited-time limited-stock sale platform for campaign activation, virtual queues, preallocation, atomic reservation, short leases, checkout, cache protection, fraud, reconciliation, and rollback. |
| Primary users | Customer, campaign operator, inventory, checkout/payment, support |
| Key concepts | Virtual queue, hot SKU, stock counter, preallocation, lease, oversell, backpressure, cache stampede, reconciliation |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Sale has campaign/SKU/region/warehouse/time/limit/quantity.
- Virtual queue reduces demand before checkout.
- Stock counter is authoritative for sale eligibility and preallocation.
- Checkout reservation is a short lease, not final purchase.
- All values are illustrative.

---

## 01 — Story

A campaign operator creates a flash sale: SKU/Seller/region/warehouse/price/start/end/limit. Campaign service validates inventory and creates preallocation counters. Catalog/CDN cache exposes read-only sale metadata while checkout gate protects purchase.

Before sale start, frontend waits or uses countdown. At start, virtual queue gateway admits bounded users in batches. Admission creates a short sale token tied to SKU/account/region/queue sequence. Bots, repeated accounts, and abnormal requests are risk-checked.

Admitted user creates a cart/checkout intent. Reservation service atomically decrements sale stock and creates a short lease. If payment/order succeeds, lease confirms the sale; timeout/cancel releases stock. Return/refund is separate.

Read-heavy catalog/search stays cached and is not a source of sale availability. A hot-key/cache stampede cannot bypass stock; sale state uses atomic counters/shards.

### Actors

1. **Customer:** View/countdown/join/checkout.
2. **Campaign operator:** SKU/time/price/stock/limit.
3. **Catalog/CDN:** Sale metadata/static page.
4. **Queue gateway:** Rate/admission/token/position.
5. **Flash sale service:** Campaign/SKU/account/limit.
6. **Inventory:** Available/preallocated/reserved.
7. **Checkout/payment:** Quote/intent/auth/order.
8. **Fraud/risk:** Account/bot/velocity.
9. **Notification/ops:** Start/end/stock/reconcile.

### Core journey

1. Publish campaign/SKU/preallocation.
2. Warm catalog/cache.
3. Join virtual queue.
4. Admission/risk creates token.
5. Atomic reserve/lease.
6. Checkout/payment/order.
7. Confirm or release timeout.
8. Sold-out/end state.
9. Reconcile stock/counter.
10. Rollback/cancel/refund.

### Problem boundaries

This case covers sale campaign, virtual queue, stock counter/reservation, admission/risk, cache protection, checkout, cancellation/release, reconciliation, rollback. It does not own full catalog/payment/order.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Campaign/SKU/region/warehouse/time/price | Must |
| FR-02 | Preallocated limited stock | Must |
| FR-03 | Virtual queue/admission/token | Must |
| FR-04 | Atomic reserve/confirm/release | Must |
| FR-05 | Customer/sku/region/max quantity | Must |
| FR-06 | Start/end/sold-out state | Must |
| FR-07 | Countdown/read-only catalog cache | Must |
| FR-08 | Bot/risk/velocity/account | Must |
| FR-09 | Checkout/payment/order integration | Must |
| FR-10 | Lease timeout/cancel/refund | Must |
| FR-11 | Reconciliation/rollback/audit | Must |
| FR-12 | Notification/start/end/position | Should |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Sale page | p95 below 500 ms |
| NFR-02 | Admission | p95 below 1 s |
| NFR-03 | Reserve | p95 below 100 ms; atomic |
| NFR-04 | Availability | 99.95% queue/offer |
| NFR-05 | Peak | 10–100× normal traffic |
| NFR-06 | Oversell | zero |
| NFR-07 | Consistency | strong sale counter; cache eventual |
| NFR-08 | Lease | bounded/expiry |
| NFR-09 | Fraud | risk/bot/velocity |
| NFR-10 | Observability | queue/reserve/lease/reconcile |

### Out of scope

Named-provider internals, complete catalog/payment/order, exact region, tax.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Peak visitors | 100 million |
| Flash sale RPS | 50 million |
| Hot SKUs | 10,000 |
| Sale stock/SKU | 100–1 million |
| Admission RPS | 500,000 |
| Checkout RPS | 300,000 |
| Queue positions | millions |
| Sale duration | 1–6 hours |

### Back-of-envelope calculations

- 100 million visitors × sale page = 100 million read burst protected by CDN/cache.
- 50 million RPS checkout/admission requires edge queue/rate, not central database.
- 10,000 hot SKUs require counters, queue, and inventory partitions.
- 300,000 checkout RPS × short reserve requires atomic counter and queue.

### Capacity implications

Sale page/CDN immutable. Queue/admission near edge/region. Stock counters shard by SKU/warehouse/seller. Lease and checkout low-latency. Reconcilers use ledger.

---

## 04 — Naive Architecture

User reads SKU and increments inventory row on checkout.

**Problems**

- Database stampede.
- Oversell race.
- No queue/admission.
- Hot SKU lock.
- Token/cancel unclear.
- Cache stale sold-out.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Inventory race | oversell | atomic counter |
| Queue bypass | abuse | signed token |
| Bot | unfair | risk/velocity/device |
| Lease leak | stock stranded | TTL/release |
| Hot SKU | lock/load | shard/preallocate |
| CDN stale | wrong sold out | version/short cache |
| Stock reconcile | mismatch | ledger/snapshot |
| Payment timeout | uncertain | lease/order reconcile |
| Checkout double | duplicate | intent ID |
| Campaign rollback | wrong sale | version/disable |
| Region mismatch | wrong stock | region counter |
| Return/refund | stock policy | restock/return |

---

## 06 — Architecture Evolution

### V1 — Direct sale page/stock

No queue, database decrement.

### V2 — CDN/queue

Static sale cache and virtual queue.

### V3 — Preallocated counter

Shard SKU/counter/lease.

### V4 — Admission/risk

Signed token/account/device/velocity.

### V5 — Checkout/order

Intent/payment/confirm/release.

### V6 — Reconcile/rollback

Ledger, snapshots, cancel/refund, audit.

### Proposed architecture

1. Campaign registry/preallocation.
2. CDN/cache static sale metadata.
3. Queue/admission/risk.
4. Signed sale token.
5. Atomic stock counter reserve.
6. Checkout/intent/payment.
7. Confirm/release lease.
8. Order/sell ledger.
9. Reconcile/sold-out.
10. Rollback/return/audit.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Sale/queue/checkout routing |
| TBD | Campaign | SKU/time/price/region/stock |
| TBD | CDN/Static | Sale page/metadata |
| TBD | Queue Gateway | Position/admission/token |
| TBD | Fraud/Risk | Bot/account/velocity |
| TBD | Stock Counter | Atomic shard/reserve |
| TBD | Lease | TTL/confirm/release |
| TBD | Checkout/Intent | Quote/order/payment |
| TBD | Inventory | Preallocation/confirm/release |
| TBD | Reconcile | Ledger/cache/snapshot |
| TBD | Audit/Operator | Rollback/monitor/notify |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/flash-sales` | Create campaign |
| GET | `/v1/flash-sales/{id}` | Campaign status |
| POST | `/v1/flash-sales/{id}/queue` | Join |
| GET | `/v1/flash-sales/{id}/queue/{token}` | Position/admission |
| POST | `/v1/flash-sales/{id}/reservations` | Reserve lease |
| POST | `/v1/flash-sales/reservations/{id}/confirm` | Confirm |
| POST | `/v1/flash-sales/reservations/{id}/release` | Release |
| POST | `/v1/flash-sales/{id}/stop` | End/cancel |

### Illustrative data model

**flash_sales**

| Field | Type | Purpose |
|---|---|---|
| sale_id | UUID | Campaign |
| SKU/seller/warehouse/region | IDs | Scope |
| price/quantity/limit | fields | Sale |
| start/end/state | fields | Lifecycle |
| rule version | ID | Audit |

**sale_counters**

| Field | Type | Purpose |
|---|---|---|
| sale/SKU/shard | IDs | Scope |
| preallocated | integer | Stock |
| reserved/confirmed | integer | State |
| available | integer | Counter |
| version | integer | CAS |

**sale_reservations**

| Field | Type | Purpose |
|---|---|---|
| reservation_id/account/sku | IDs | Scope |
| quantity | integer | Lease |
| token | opaque | Admission |
| expires_at | timestamp | TTL |
| state | enum | Held/confirmed/released/expired |

**queue_entries**

| Field | Type | Purpose |
|---|---|---|
| queue_id/account/device | IDs | Scope |
| position/sequence | fields | Admission |
| sale token/status | fields | Token |
| joined/expires | timestamps | Lifecycle |

---

## 08 — Data Flow

### Campaign launch

1. Operator creates campaign/SKU/region/time/price.
2. Inventory preallocates stock.
3. Counter shards initialize.
4. CDN/static page warms.
5. Sale status transitions.

### Queue/admission

1. User joins with account/device.
2. Risk/velocity check.
3. Queue position/sequence.
4. Admitted users receive signed short token.
5. Token/redeem is one-time.

### Reserve/checkout

1. User submits SKU/token/quantity.
2. Counter atomically reserves.
3. Lease/intent starts checkout.
4. Payment/order confirms.
5. Timeout/cancel releases.

### Sold out/end

1. Available reaches zero.
2. Campaign state flips/signal.
3. CDN/cache/read state updates.
4. New admissions stop.
5. Existing leases may continue or policy.

### Reconcile

1. Counter/ledger/inventory snapshot.
2. Lease and order compare.
3. Missing/canceled/expired adjust.
4. Audit/rollback.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Stock oversell | counter conflict | reject |
| Lease leak | expiry | release |
| Queue bypass | token/sequence | deny |
| Bot burst | risk/velocity | throttle |
| Counter hot key | latency | shard/preallocate |
| CDN stale | sold-out mismatch | version/short TTL |
| Payment timeout | provider state | reconcile/release |
| Duplicate checkout | intent ID | idempotent |
| Counter mismatch | ledger diff | hold/reconcile |
| Campaign rollback | operator | stop/release |
| Region mismatch | sale key | deny |
| Queue outage | health | fail closed/read mode |

---

## 10 — Scaling

### Queue

Virtual queue near edge/region. Bounded admission. Signed token/sequence. Queue position updates batched.

### Counter

Shard by SKU/warehouse/region. Preallocate stock. Atomic reserve/confirm/release. Sold-out state cache.

### Page/CDN

Static countdown/catalog cached. Dynamic status/API small. Origin shield protects campaign.

### Checkout

Lease decouples payment. Checkout RPS shard. Timeout/cleanup worker.

### Reconcile

Snapshot/ledger/lease compare. Correction uses approved adjustment.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Virtual queue | protect | wait UX |
| Preallocation | fast | stranded/stock |
| Atomic counter | no oversell | hot shard |
| Short lease | throughput | lost checkout |
| Long lease | UX | stock hold |
| Signed token | anti-bypass | rotate/expiry |
| CDN static | scale | stale state |
| Central stock | accuracy | region latency |
| Regional counter | locality | transfer |
| Strong fraud | fairness | false reject |

---

## 12 — Cost

### Cost drivers

- Queue/edge/admission.
- Counter/lease database.
- CDN/static page.
- Checkout/payment.
- Risk/fraud.
- Reconcile/audit/notification.

### Estimation worksheet

Let `V` = visitors, `A` = admitted RPS, `S` = sale SKUs, `C` = checkout RPS.

- Queue cost = V × join/position/status.
- Counter cost = S × shard/reserve/confirm.
- Checkout = C × quote/reserve/payment.
- CDN = V × static page × cache.
- Reconcile = lease/order/snapshot diff.

Use provider edge/cache/database/payment pricing.

---

## 13 — Security

- Signed account/queue/sale tokens.
- Account/device/region/quantity limits.
- Bot/risk/velocity/captcha.
- Atomic server stock; never trust client.
- Signed/canonical campaign and stop.
- Encrypt customer/intent and audit.
- Prevent reservation abuse/enumeration.
- Reconcile payout/refund/cancel.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Queue | join/position/admit/reject |
| Counter | available/reserve/confirm/release |
| Lease | held/expire/cancel/stranded |
| Checkout | quote/payment/order/timeout |
| CDN | page hit/miss/sold out |
| Fraud | bot/velocity/reject/false |
| Reconcile | ledger/counter/diff |
| Campaign | start/end/state/rollback |

Propagate sale/SKU/account/queue/reservation/order IDs. Redact customer/PII/token. Alert oversell conflict, queue bypass, counter mismatch, lease leak, CDN sold-out stale, payment timeout, bot spike, and reconciliation drift.

---

## 15 — Simulation

### Learning objective

Demonstrate campaign, CDN/queue, admission/risk, stock counter/lease, checkout/payment, sold-out/end, reconcile, rollback, and failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| peak_visitors | Peak visitors | Slider | 100000000 | 1000 | 1000000000 |
| flash_sale_rps | Sale RPS | Slider | 50000000 | 1 | 500000000 |
| hot_skus | Hot SKUs | Slider | 10000 | 1 | 100000 |
| stock_per_sku | Stock/SKU | Slider | 100000 | 1 | 10000000 |
| admission_rps | Admission RPS | Slider | 500000 | 1 | 50000000 |
| checkout_rps | Checkout RPS | Slider | 300000 | 1 | 50000000 |
| lease_seconds | Lease s | Slider | 300 | 10 | 86400 |
| region_count | Regions | Slider | 20 | 1 | 100 |

### Required scenarios

1. Campaign start/end/rollback.
2. CDN countdown/page.
3. Queue/admission/risk.
4. Signed token bypass.
5. Atomic reserve/sold out.
6. Lease timeout/cancel.
7. Payment timeout/reconcile.
8. Duplicate checkout.
9. Hot SKU shard.
10. Counter mismatch.
11. Bot burst.
12. Region failover.

### Acceptance checks

- No oversell.
- Queue bypass fails.
- Reservation lease releases once.
- Sold-out state cannot be bypassed.
- Duplicate checkout creates one order.
- Rollback stops new sale and reconciles.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design flash sale for 100 million visitors, 50 million sale RPS, 10,000 hot SKUs, 500,000 admission RPS, 300,000 checkout RPS, and 20 regions.

**Learner deliverables**

1. Requirements/capacity.
2. Campaign/preallocation.
3. Queue/admission/risk.
4. Atomic stock/lease.
5. CDN/cache.
6. Checkout/payment.
7. Sold-out/rollback.
8. Reconcile/audit.
9. Region/security/cost.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Flash sale vs promotion? | Short limited stock and admission |
| Q02 | Beginner | Why virtual queue? | Backpressure/protect checkout |
| Q3 | Intermediate | How is oversell prevented? | Atomic SKU counter/lease |
| Q04 | Intermediate | How is lease released? | Cancel/timeout/payment |
| Q05 | Intermediate | How is queue bypass prevented? | Signed token/account/sequence |
| Q06 | Intermediate | How is CDN stale handled? | Version/short TTL/sold out |
| Q07 | Advanced | How are hot SKUs sharded? | Sale/SKU/warehouse/region shard |
| Q08 | Advanced | How is payment timeout reconciled? | Lease/order/provider state |
| Q09 | Advanced | How are bots handled? | Device/velocity/risk/captcha |
| Q10 | Advanced | How is checkout duplicate prevented? | Intent/reservation/order ID |
| Q11 | Advanced | How is stock reconciled? | Counter/ledger/lease snapshot |
| Q12 | Advanced | How is rollback performed? | Stop/cancel/release/adjust |
| Q13 | Advanced | How is sold-out propagated? | Counter state/cache/edge |
| Q14 | Advanced | How is a user fair-admitted? | Batch/sequence/limit |
| Q15 | Advanced | Which consistency differs? | Stock strong; catalog/status analytics eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Visitors/RPS/SKU/region |
| Architecture/data flow | 15 | Campaign/queue/counter/checkout |
| Oversell/lease/correctness | 25 | Atomic/cancel/reconcile |
| Queue/fraud/backpressure | 20 | Token/risk/position |
| CDN/checkout/rollback | 15 | Cache/payment/stop |
| Security/cost/observability | 15 | PII/audit/metrics/cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
