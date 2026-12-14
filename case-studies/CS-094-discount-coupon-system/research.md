# CS-094 — Design Discount/Coupon System

> **Content status:** Educational reference design. This case proposes a discount/coupon system and does not claim to describe the private infrastructure of a named commerce provider.
>
> **Source alignment:** The catalogue identifies this as Case 94 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-094 |
| System name | High-scale discount and coupon platform |
| Real-world reference | Large direct-retail and marketplace discount systems are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 94 |
| Difficulty | Intermediate |
| Short description | A coupon/promotion platform for campaign rules, eligibility, stacking/conflicts, atomic quotas, reservation/redemption, quotes, abuse/fraud, rollback, audit, and settlement. |
| Primary users | Customer, merchandiser, campaign operator, pricing/checkout, finance |
| Key concepts | Coupon, discount, campaign, eligibility, quota, reservation, redemption, precedence, stacking, quote, fraud |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Discounts include product/cart, fixed/percent/BOGO/threshold/free-shipping and merchant/seller scopes.
- Coupons can be public, private, account-targeted, one-time, or limited global code.
- Checkout validates eligibility and atomically reserves quota.
- Paid order commits redemption; cancel/return releases or adjusts according to policy.
- All values are illustrative.

---

## 01 — Story

A merchandiser creates a campaign: scope, discount type, value, currency, region, customer segment, eligibility, start/end, stacking, and use limit. Draft is validated and canary-published.

A customer applies a coupon or receives an automatic discount. Validation service loads coupon/campaign rule, account/cart/quote context, product/region/payment/usage data. It returns eligible discount, reason, and a reservation or preview.

Atomic coupon/quota service prevents oversubscription. A quote can reserve the coupon and/or account usage for a short lease. Concurrent checkout retries use redemption ID, so the same cart cannot consume twice.

Pricing engine evaluates fixed/percent/cart/bundle/merchant/seller stacking and conflict precedence. Checkout stores immutable quote/coupon/rule versions. Order commit converts reserved redemption to committed or releases it on cancellation/timeout.

Returns/refunds adjust coupon/usage according to policy. Campaign rollback/reconciliation updates usage and audit.

### Actors

1. **Customer:** Apply/remove/checkout/cancel.
2. **Merchandiser/operator:** Campaign/coupon/limit/segment.
3. **Discount engine:** Eligibility/rule/effect/stack.
4. **Coupon service:** Code/quota/account usage/redemption.
5. **Pricing/quote:** Final amount/rule version/snapshot.
6. **Cart/checkout:** Context/reservation/commit.
7. **Order/payment:** Paid state/refund/reconciliation.
8. **Fraud/abuse:** Bot/account/seller misuse.
9. **Audit/analytics:** Revenue, margin, usage, rollback.

### Core journey

1. Create/draft/publish campaign/coupon.
2. Customer/cart requests validation.
3. Eligibility/region/segment/time/limit.
4. Stack/conflict/precedence.
5. Atomic quota reserve.
6. Quote stores coupon/rule/result.
7. Checkout commits redemption.
8. Cancel/timeout releases.
9. Return/refund/reconciliation.
10. Rollback/audit/analytics.

### Problem boundaries

This case covers campaigns/coupon lifecycle, discount rules, validation/stack/conflict, quotas/redemption, quote/checkout, cancel/return, abuse, audit, and rollout. It does not own catalog/inventory/payment in full.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Campaign/coupon create/draft/publish/rollback | Must |
| FR-02 | Fixed/percent/free shipping/BOGO/threshold | Must |
| FR-03 | Account/segment/SKU/category/region eligibility | Must |
| FR-04 | Coupon code and unique/public/private | Must |
| FR-05 | Global/per-account/per-day/per-order quota | Must |
| FR-06 | Stack/conflict/precedence/priority | Must |
| FR-07 | Quote reserve/commit/release | Must |
| FR-08 | Duplicate redemption/idempotency | Must |
| FR-09 | Cancel/timeout/return/refund handling | Must |
| FR-10 | Rule version/audit/explanation | Must |
| FR-11 | Abuse/fraud/bot/account/device | Must |
| FR-12 | Currency/rounding/fee/tax basis | Must |
| FR-13 | Seller/merchant scope | Should |
| FR-14 | Analytics/margin/revenue/usage | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Coupon validation | p95 below 200 ms |
| NFR-02 | Availability | 99.95% coupon/quote |
| NFR-03 | Quota correctness | no oversubscription |
| NFR-04 | Scale | millions coupons/redemptions |
| NFR-05 | Determinism | same rule/input/version |
| NFR-06 | Money | integer minor/decimal rounding |
| NFR-07 | Abuse | bot/velocity/account/seller |
| NFR-08 | Consistency | strong quota/redemption; eventual analytics |
| NFR-09 | Rollback | canary/publish/fast rollback |
| NFR-10 | Audit | campaign/rule/use/refund |

### Out of scope

Named-provider internals, exact tax/legal, complete pricing, ad auction, and payment settlement.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Active campaigns | 10 million |
| Active coupon codes | 1 billion |
| Validation RPS | 5 million |
| Redemption/commit RPS | 500,000 |
| Cart/checkout RPS | 500,000 |
| Currency/region count | 200 |
| Account usage records | trillions |
| Rule evaluations/quote | 100–1,000 |

### Back-of-envelope calculations

- 500,000 redemption RPS needs atomic per-coupon/account/region counters.
- 5 million validation RPS can use cached active rule indexes.
- 1 billion codes × account usage requires partitioned key/value and aggregation.
- 1,000 rules/quote ×5 million would be billions/s, so scope pruning is essential.

### Capacity implications

Code/eligibility indexes cache. Coupon counters shard by coupon/account. Redemption ledger partitions order/account/coupon. Rule audit/outbox replicated.

---

## 04 — Naive Architecture

At checkout, one database row stores coupon global usage and account usage. Code executes rule if/else.

**Problems**

- Global counter lock.
- Duplicate redemption.
- Rule drift.
- Float rounding.
- No stacking/conflict.
- No reserve/return/reconcile.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Counter oversubscribe | lost margin | atomic reserve |
| Duplicate redeem | reuse | redemption ID |
| Stale rule | wrong discount | version/cache |
| Stacking conflict | wrong amount | precedence/stack |
| Coupon bot | abuse | identity/risk/velocity |
| Account share | quota loss | account/device/limit |
| Quote timeout | leased quota leak | TTL/release |
| Return refund | wrong usage | policy ledger |
| Rounding | financial error | integer/decimal |
| Bad campaign | revenue | canary/rollback |
| Region mismatch | wrong coupon | region/currency |
| Audit missing | dispute | rule/input/line ledger |

---

## 06 — Architecture Evolution

### V1 — Static coupon code

One code/global limit.

### V2 — Campaign/rule

Scope/eligibility/time/stack.

### V3 — Per-account/quota

Global/account/order counters.

### V4 — Reserve/commit

Quote lease and redemption.

### V5 — Fraud/rollback

Risk/velocity/canary/rollback.

### V6 — Regional ledger/reconcile

Region/currency/reconciliation/audit.

### Proposed architecture

1. Campaign/coupon registry stores versioned rules.
2. Validation service indexes eligibility.
3. Discount engine evaluates deterministic rules.
4. Coupon service reserves global/account quota.
5. Quote stores snapshot/rule/version.
6. Checkout commits reservation/redemption.
7. Cancel/timeout releases.
8. Return/refund/reconciliation.
9. Fraud/abuse gates.
10. Audit/analytics/rollback.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Coupon/promotion/quote traffic |
| TBD | Campaign Registry | Campaign/coupon/version/policy |
| TBD | Rule Index | Eligibility/segment/SKU/region |
| TBD | Coupon Validation | Code/account/cart/time |
| TBD | Discount Engine | Effect/stack/precedence |
| TBD | Quota/Redemption | Atomic reserve/commit/release |
| TBD | Quote Store | Snapshot/rule/coupon/TTL |
| TBD | Checkout | Commit/release/refund |
| TBD | Fraud/Abuse | Identity/velocity/device/risk |
| TBD | Audit/Analytics | Usage/revenue/margin/rollback |
| TBD | Reconciliation | Ledger/order/coupon diff |

### Discount types

| Type | Example | Calculation |
|---|---|---|
| Fixed | $10 off | Cart/line minor unit |
| Percent | 20% off | Eligible basis × 20; round |
| BOGO | Buy 2 get 1 | Eligible line allocation |
| Threshold | $100 cart | Fixed/percent after threshold |
| Free shipping | Shipping | Shipping fee zero/discount |
| Bundle | Product set | Multi-line/canonical set |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/campaigns` | Create/draft campaign |
| POST | `/v1/coupons` | Create coupon |
| POST | `/v1/coupons/validate` | Eligible/reserve preview |
| POST | `/v1/coupons/{code}/reserve` | Atomic quota reserve |
| POST | `/v1/coupons/redemptions/{id}/commit` | Commit |
| POST | `/v1/coupons/redemptions/{id}/release` | Timeout/cancel |
| POST | `/v1/coupons/redemptions/{id}/refund` | Return adjustment |
| GET | `/v1/campaigns/{id}/usage` | Analytics |

### Illustrative data model

**campaigns/coupons**

| Field | Type | Purpose |
|---|---|---|
| campaign/coupon ID/version | IDs | Immutable |
| code/type/value | fields | Discount |
| scope/eligibility | JSON | SKU/account/region |
| quota/usage limits | fields | Counter |
| stack/precedence | fields | Conflict |
| effective/end/state | fields | Lifecycle |

**coupon_redemptions**

| Field | Type | Purpose |
|---|---|---|
| redemption_id | UUID | Idempotency |
| coupon/account/cart/order | IDs | Scope |
| state | enum | Reserved/committed/released/refunded |
| quote/rule | IDs | Snapshot |
| expires_at/committed_at | timestamp | Lifecycle |

**coupon_usage**

| Field | Type | Purpose |
|---|---|---|
| coupon/account/region | IDs | Counter scope |
| quota_limit/used | integer | Atomic |
| window/start/end | fields | Limit |
| version | integer | CAS |

**discount_audit**

| Field | Type | Purpose |
|---|---|---|
| audit_id | UUID | Evidence |
| campaign/rule/coupon | IDs | Source |
| account/cart/order | IDs | Scope |
| line discounts/reasons | JSON | Amount |
| actor/event/time | fields | Audit |

---

## 08 — Data Flow

### Validation

1. Cart/checkout sends code/account/cart/region.
2. Coupon registry loads version/rule.
3. Discount engine checks eligible scope/time/usage.
4. Stack/conflict policy resolves.
5. Quota/counter reserves.
6. Quote stores discount/reasons/version.

### Commit

1. Checkout submits quote/redemption IDs.
2. Quote and coupon validate TTL/hash.
3. Redemption commits once.
4. Order stores coupon/rule/discount.
5. Timeout/cancel releases.

### Return/refund

1. Return policy determines coupon adjustment.
2. Refund and coupon use reconcile.
3. Redemption may remain committed or refund state.
4. Fraud/usage and analytics update.

### Rollback

1. Campaign operator pauses/cancels rule.
2. Existing quote determines old-version policy.
3. New checkout excludes rule.
4. Reconciliation compares committed usages/refunds.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Quota oversubscribe | counter conflict | reject/reconcile |
| Duplicate redemption | redemption ID | idempotent |
| Quote timeout | expiry | release |
| Rule stale | version mismatch | revalidate/fail |
| Stacking conflict | rule trace | precedence/deny |
| Coupon bot | risk/velocity | hold/reject |
| Currency mismatch | quote hash | reprice |
| Return duplicate | refund ID | idempotent |
| Campaign bad | guardrail | rollback |
| Cache wrong | version key | invalidate |
| Audit loss | ledger diff | hold/replay |
| Region outage | health | regional failover |

---

## 10 — Scaling

### Rule index

Index campaign/rule by SKU/category/segment/region/time. Compile candidates, not all active coupons.

### Coupon counter

Shard global/account/order usage counters. Atomic reserve/commit/release. Approximate fast path plus authoritative reconciliation.

### Quote

Partition quote/rule/coupon by checkout/account/order. TTL cleanup and immutable hash.

### Analytics

Batch/stream usage, margin, reject, bot, rollout. Raw ledger remains source.

### Region

Regional coupon/rule/cache, campaign cross-region replication, currency and legal scope.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Atomic counter | no oversubscribe | latency/lock |
| Approx counter | scale | reconciliation |
| Long reserve | cart UX | leak |
| Short reserve | accurate | checkout retry |
| Deep stacking | flexibility | conflict |
| Best discount | customer | margin |
| Precedence | predictable | complexity |
| Public code | reach | abuse |
| Targeted code | control | identity |
| Strong quote | checkout | reprice |

---

## 12 — Cost

### Cost drivers

- Coupon/campaign/rule storage.
- Validation/quota/lease transactions.
- Quote/redemption/audit.
- Pricing/rule compute.
- Analytics/fraud.
- Region replica/cache.

### Estimation worksheet

Let `V` = validation RPS, `R` = redemption RPS, `C` = active codes, `A` = audit events.

- Rule cost = `V × candidate rules`.
- Quota cost = `R × atomic counter`.
- Code index = `C × key/index`.
- Quote storage = V × reserve TTL × size.
- Audit = A × event retention.

Use provider database/cache/rule/analytics pricing.

---

## 13 — Security

- Authenticate/authorize campaign/coupon admin.
- Never trust client discount amount.
- Sign rule/coupon/quote and validate version.
- Encrypt account/coupon/audit PII.
- Prevent bot/credential/coupon scraping.
- Per-account/region/device/velocity limits.
- Audit campaign publish/rollback/redemption/refund.
- Restrict coupon/quota/admin override.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Validation | RPS, latency, eligible/reject |
| Rule | candidate/evaluate/stack/conflict |
| Coupon | reserve/commit/release/reject |
| Quota | limit/remaining/oversubscribe |
| Quote | TTL/reprice/invalid/commit |
| Fraud | bot/velocity/account/device |
| Return | refund/release/reconcile |
| Campaign | margin/revenue/usage/rollback |

Propagate campaign/coupon/redemption/quote/order/rule IDs. Redact customer/coupon PII. Alert on quota mismatch, duplicate redemption, rule stale, bad canary, margin drift, coupon abuse, audit loss, and region outage.

---

## 15 — Simulation

### Learning objective

Demonstrate campaign/coupon creation, eligibility, stacking, quota, quote reserve/commit, cancel/return, fraud, rollback, and reconciliation.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| active_coupons | Active coupons | Slider | 1000000000 | 1000 | 10000000000 |
| validation_rps | Validation RPS | Slider | 5000000 | 1 | 50000000 |
| redemption_rps | Redemption RPS | Slider | 500000 | 1 | 50000000 |
| checkout_rps | Checkout RPS | Slider | 500000 | 1 | 50000000 |
| campaign_rules | Campaign rules | Slider | 10000000 | 1 | 100000000 |
| regional_count | Regions | Slider | 200 | 1 | 1000 |
| duplicate_redemption_ratio | Duplicate ratio | Slider | 0.01 | 0 | 1 |
| reserve_ttl_seconds | Reserve TTL s | Slider | 900 | 10 | 86400 |

### Required scenarios

1. Fixed/percent/BOGO/threshold/free shipping.
2. Eligible/ineligible account/region/SKU.
3. Stacking/conflict precedence.
4. Global/per-account/per-day quota.
5. Duplicate redemption/quote.
6. Timeout/cancel release.
7. Return/refund usage.
8. Coupon abuse/bot/velocity.
9. Bad canary/rollback.
10. Currency/rounding.
11. Reconciliation drift.
12. Region failover.

### Acceptance checks

- No oversubscription.
- Duplicate redemption commits once.
- Stack/precedence is deterministic.
- Timeout/cancel releases once.
- Return policy reconciles usage.
- Bad campaign rolls back.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design discount/coupon for 1 billion active codes, 5 million validation RPS, 500,000 redemption RPS, 10 million campaign rules, 200 regions, and 500,000 checkout RPS.

**Learner deliverables**

1. Requirements/capacity.
2. Campaign/coupon model.
3. Eligibility/rule index.
4. Quota/redemption.
5. Stacking/conflict.
6. Quote/commit/release.
7. Fraud/abuse.
8. Return/refund.
9. Rollback/reconcile.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Discount vs coupon? | Automatic rule vs code/redeem |
| Q02 | Beginner | Why reserve quota? | Prevent oversubscription |
| Q03 | Intermediate | How are duplicate redemptions prevented? | Redemption ID/unique/order |
| Q04 | Intermediate | How are stacking conflicts resolved? | Precedence/stack/cap policy |
| Q05 | Intermediate | How is coupon timeout handled? | Short lease/release |
| Q06 | Intermediate | How are account limits enforced? | Account/coupon counter/atomic |
| Q07 | Advanced | How are BOGO line allocations handled? | Eligible basis/deterministic allocation |
| Q08 | Advanced | How is coupon abuse detected? | Velocity/identity/device/fraud |
| Q09 | Advanced | How is campaign rollback safe? | Version/quote/committed use |
| Q10 | Advanced | How are returns handled? | Refund policy/use/reconcile |
| Q11 | Advanced | How is a quote committed? | Hash/TTL/reservation redemptions |
| Q12 | Advanced | How is currency/rounding handled? | Minor units/round policy |
| Q13 | Advanced | How are hot coupons scaled? | Shard counter/cache/atomic |
| Q14 | Advanced | How are seller scopes isolated? | Seller/region/offer rule |
| Q15 | Advanced | Which consistency differs? | Quota/redemption strong; analytics/abuse eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Codes/validation/redemption |
| Architecture/data flow | 15 | Campaign/rule/quota/quote |
| Quota/redemption correctness | 25 | Atomic/lease/idempotent |
| Eligibility/stack/currency | 20 | Scope/conflict/minor unit |
| Fraud/rollback/reconcile | 15 | Risk/canary/audit |
| Security/cost/observability | 15 | PII/audit/metrics/cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
