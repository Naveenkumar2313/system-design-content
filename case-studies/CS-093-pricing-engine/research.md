# CS-093 — Design Pricing Engine

> **Content status:** Educational reference design. This case proposes a configurable pricing engine and does not claim to describe the private infrastructure of a named commerce provider.
>
> **Source alignment:** The catalogue identifies this as Case 93 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-093 |
| System name | High-scale configurable pricing engine |
| Real-world reference | Large direct-retail and marketplace pricing systems are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 93 |
| Difficulty | Intermediate |
| Short description | A deterministic pricing platform for base/customer/list prices, promotions, coupons, bundles, taxes, shipping, currency, stacking, conflict resolution, quote snapshots, and auditing. |
| Primary users | Customer/cart/checkout, merchandiser, seller, finance, operator |
| Key concepts | Money precision, rule engine, precedence, promotion, coupon, quote, version, atomic coupon, tax, currency |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Pricing engine evaluates product line, cart, customer, region, currency, channel, and time.
- Base, seller, customer, membership, promotion, coupon, tax, and shipping are separate stages.
- Money is stored as integer minor units or decimal; binary floating-point is not used.
- Quotes are immutable and versioned for checkout.
- All values are illustrative.

---

## 01 — Story

Customer adds a product to cart. Cart service requests a price quote with SKU/offer/quantity/currency/region/customer/channel/address/promo/coupon context. Pricing engine loads the effective rule set for that market and time.

It evaluates base/list/seller/customer/member prices, product and cart promotions, coupon eligibility, bundles, thresholds, stacking, and conflict precedence. Rule outcomes are deterministic and expose final line/item discount, tax basis, shipping/fee eligibility, and reasons.

Coupon redemption may require atomic quota/usage tracking. The engine reserves or validates coupon state but does not capture/convert it into sale until checkout/quote is committed. Quote service stores a snapshot and TTL.

At checkout, order service replays or validates the quote with a rule/version hash. Price changes create reprice/reject/approval behavior. Tax and shipping can be downstream but share the same quote basis and currency.

### Actors

1. **Cart/checkout:** Price quote/request/snapshot.
2. **Catalog/offer:** SKU/base/seller/region.
3. **Customer/member:** Segment/account/currency/address.
4. **Rule engine:** Product/cart/promo/coupon evaluation.
5. **Promotion service:** Campaign/rule/conflict/limit.
6. **Coupon service:** Code/eligibility/quota/redemption.
7. **Tax/shipping:** Region/address/tax/fee.
8. **Quote:** Version/snapshot/TTL/commit.
9. **Audit/ops:** Rule change/precedence/reconciliation.

### Core journey

1. Request line/cart quote.
2. Load market/rule/version.
3. Resolve base/customer/seller price.
4. Evaluate item/cart/promotions.
5. Validate/stack coupons.
6. Calculate shipping/tax/fee.
7. Emit immutable quote/reasons.
8. Commit at checkout or reprice.
9. Record audit/rule/coupon.
10. Reconcile/expire quote.

### Problem boundaries

This case covers pricing rule evaluation, promotions/coupons/bundles, money/currency/tax basis, quote, conflict, concurrency, cache, audit, and operational rollout. It does not own catalog/inventory/order in full.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Base/list/seller/member/customer prices | Must |
| FR-02 | Product/cart/promotional rules | Must |
| FR-03 | Coupon validation/redemption/quota | Must |
| FR-04 | Bundle/threshold/BOGO/percent/fixed | Must |
| FR-05 | Stacking/conflict/precedence | Must |
| FR-06 | Region/currency/locale rounding | Must |
| FR-07 | Tax basis/shipping/fee separation | Must |
| FR-08 | Quote snapshot/TTL/revalidation | Must |
| FR-09 | Rule version/publish/rollback | Must |
| FR-10 | Customer/segment/eligibility | Must |
| FR-11 | Idempotent quote/redemption | Must |
| FR-12 | Audit/explanation/reconciliation | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Quote latency | p95 below 200 ms |
| NFR-02 | Availability | 99.95% quote/rule |
| NFR-03 | Financial accuracy | no floating point |
| NFR-04 | Determinism | same inputs/rule version |
| NFR-05 | Scale | millions quotes/s |
| NFR-06 | Consistency | strong coupon/quote commit |
| NFR-07 | Rule rollout | version/canary/rollback |
| NFR-08 | Audit | every rule/discount/coupon |
| NFR-09 | Cache | rule/price/quote bounded |
| NFR-10 | Security | rule/coupon/tenant/PII |

### Out of scope

Named-provider pricing internals, dynamic auction bidding, exact tax jurisdiction, and payment settlement.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Active SKUs/offers | 5 billion |
| Quote RPS | 5 million |
| Promotion rules | 10 million |
| Active coupons | 1 million |
| Coupon redemptions/s | 500,000 |
| Regions/currencies | 200 |
| Rule evaluations/cart | 100–1,000 |
| Quote retention | 30 minutes |

### Back-of-envelope calculations

- 5 million quote RPS requires cache/compiled rules and no broad database scan.
- 500,000 coupon redemptions/s requires atomic coupon/usage partition.
- 1,000 rules ×5 million quotes is 5 billion rule evaluations/s—index/filter rules before evaluation.
- 200 currencies/regions ×base rule requires bounded cache and rule index.

### Capacity implications

Base/offer prices cache. Rules compile and index by SKU/category/segment/region/time. Coupon counters partition and lease. Quote and rule stores regionally replicate.

---

## 04 — Naive Architecture

Cart service loads all prices/promotions/coupons and evaluates code sequentially.

**Problems**

- Database scan.
- Float rounding.
- Coupon race.
- Rule conflict nondeterministic.
- Quote not reproducible.
- Deployment changes price.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Float rounding | money error | integer minor/decimal |
| Rule scan | latency | index/compile/prune |
| Coupon oversell | quota loss | atomic counter/lease |
| Stacking conflict | wrong discount | precedence/stack policy |
| Price change | quote drift | immutable quote/version |
| Coupon duplicate | reuse | redemption ID |
| Segment mismatch | wrong eligible | identity/context snapshot |
| Currency conversion | wrong | fixed/quoted FX source |
| Tax basis wrong | compliance | rule stage/tax separation |
| Bad rule deploy | revenue | canary/validate/rollback |
| Cache stale | old price | version/TTL/invalidate |
| Audit missing | dispute | rule/line/reason ledger |

---

## 06 — Architecture Evolution

### V1 — Base prices

Catalog/offer lookup.

### V2 — Rule/promotion engine

Indexed product/cart/segment.

### V3 — Coupon/limit

Eligibility/quota/redemption.

### V4 — Quote snapshot

Immutable version/TTL/revalidate.

### V5 — Tax/shipping/currency

Region/currency/provider stage.

### V6 — Rollout/audit/reconcile

Canary/rule version/lineage/rollback.

### Proposed architecture

1. Quote API validates quote context.
2. Price store loads base/seller/member prices.
3. Rule index selects eligible candidates.
4. Rule engine evaluates deterministic precedence.
5. Coupon service validates/locks/redeems.
6. Tax/shipping/fee stage uses snapshot.
7. Quote commits immutable result/reasons.
8. Checkout validates quote/version.
9. Coupon/price ledger records.
10. Audit/rule rollout reconciles.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Pricing/quote/rule traffic |
| TBD | Quote API | Context/line/checkout quote |
| TBD | Price Store | Base/seller/member/region |
| TBD | Rule Index | SKU/category/segment/time candidates |
| TBD | Rule Engine | Evaluate/precedence/explanation |
| TBD | Promotion | Campaign/cart/bundle/rule |
| TBD | Coupon | Code/eligibility/quota/redemption |
| TBD | Tax/Fee | Region/address/tax/fee |
| TBD | Currency/FX | Minor unit/conversion/version |
| TBD | Quote Store | Immutable quote/TTL/hash |
| TBD | Rule Registry | Version/publish/canary/rollback |
| TBD | Audit/Reconcile | Rule/line/coupon/settle |

### Pricing stages

| Stage | Input | Output |
|---|---|---|
| Base | SKU/seller/region | base amount |
| Customer/member | account/segment | adjusted price |
| Item promotion | line/category | item discount |
| Cart promotion | cart/bundle | cart discount |
| Coupon | code/customer/cart | coupon discount |
| Shipping/fee | address/region | fee |
| Tax | jurisdiction/basis | tax |
| Quote | all | final/totals/reasons |

### Illustrative quote payload

```json
{
  "quoteId": "quote-123",
  "currency": "USD",
  "sku": "sku-123",
  "quantity": 2,
  "baseMinor": 10000,
  "discountMinor": 1500,
  "taxMinor": 680,
  "shippingMinor": 500,
  "totalMinor": 9680,
  "ruleVersions": ["base-v3","sale-v2","coupon-v4"],
  "expiresAt": "2026-12-12T20:30:00Z"
}
```

### Illustrative data model

**price_records**

| Field | Type | Purpose |
|---|---|---|
| offer/sku/region/currency | IDs/fields | Scope |
| base_minor | integer | Money |
| segment/seller | fields | Source |
| effective_at/end_at | timestamp | Time |
| rule_version | ID | Audit |

**rules**

| Field | Type | Purpose |
|---|---|---|
| rule_id/version | IDs | Immutable |
| scope | JSON | SKU/category/segment/region |
| type | enum | Percent/fixed/BOGO/threshold |
| precedence/stack | fields | Conflict |
| effective/expiry | timestamp | Time |
| state | enum | Draft/canary/published |

**coupon_redemptions**

| Field | Type | Purpose |
|---|---|---|
| redemption_id | UUID | Idempotency |
| coupon/account/cart | IDs | Scope |
| quote_id | ID/null | Commit |
| state | enum | Reserved/committed/released |
| expires_at | timestamp | Lease |

**quotes**

| Field | Type | Purpose |
|---|---|---|
| quote_id | UUID | Snapshot |
| input_hash | hex | Determinism |
| currency/minor totals | fields | Money |
| rule_versions/reasons | JSON | Audit |
| expires_at/committed | fields | Lifecycle |

---

## 08 — Data Flow

### Base and rule quote

1. Quote API validates account/sku/region/currency/cart.
2. Price store loads base/customer/seller.
3. Rule index prunes candidates.
4. Rule engine evaluates precedence/stack.
5. Coupon service reserves/redemption.
6. Tax/shipping stages calculate.
7. Quote store stores immutable snapshot.

### Checkout

1. Checkout submits quote ID/input hash.
2. Pricing validates quote TTL/version/rule.
3. Coupon reservation commits once.
4. Order stores quote snapshot.
5. Timeout releases coupon reservation.

### Rule publish

1. Rule author creates draft.
2. Validator checks scope/money/conflict/stack.
3. Canary applies to subset.
4. Metrics guard against margin/revenue.
5. Publish version or rollback.

### Reconciliation

1. Quote/outbox/order compare.
2. Coupon and rule ledgers reconcile.
3. Currency/tax/fx source snapshot.
4. Discrepancy holds or adjustment.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Float rounding | invariant/test | integer/decimal |
| Rule index stale | version mismatch | fail/reindex |
| Coupon oversubscribe | counter conflict | reject/retry |
| Coupon duplicate | redemption ID | idempotent |
| Quote stale | TTL/hash | reprice/reject |
| Rule bad deploy | quality guardrail | rollback |
| Currency source stale | FX age | fail/last known |
| Tax mismatch | jurisdiction/test | hold/ref |
| Cache wrong rule | version key | invalidate |
| Stacking conflict | rule trace | precedence/fallback |
| Provider fee outage | timeout | hold/fail closed |
| Audit loss | ledger mismatch | replay/hold |

---

## 10 — Scaling

### Rule indexing

Index rules by SKU/category/segment/region/currency/time. Compile/rule cache avoids broad evaluation. Rule count is bounded per quote.

### Price store

Offer/base/member price partition. Cache by scope/version. Invalidate on effective-time/version.

### Coupon

Counter by coupon/account/cart shard. Atomic reservation/commit/release. Quota can be approximate until authoritative reconciliation.

### Quote

Quote store partitions by account/order/expiry. Quote TTL and hash prevent stale checkout.

### Region

Rule/price/currency caches regional. Cross-region rule change replicates version atomically or via rollout.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Integer money | accuracy | decimal scale |
| Broad rule index | flexible | candidate cost |
| Compiled rule | speed | rollout/cache |
| Strong coupon | no oversubscribe | latency/lock |
| Approx coupon | scale | reconciliation |
| Immutable quote | checkout | reprice |
| Long quote | UX | stale |
| Deep stacking | flexible | conflict |
| Best discount | customer | revenue |
| Rule precedence | predictable | complexity |

---

## 12 — Cost

### Cost drivers

- Rule/price/quote reads and cache.
- Coupon counters and transactions.
- Rule index/replica.
- Quote storage/TTL.
- Tax/FX/fee provider.
- Audit/reconciliation.

### Estimation worksheet

Let `Q` = quote RPS, `R` = candidate rules/quote, `C` = coupon redemptions/s.

- Rule cost ≈ `Q × R × evaluate cost`.
- Price cache = base/member/region × replica.
- Coupon cost = `C × atomic counter`.
- Quote storage = Q × quote TTL × size.
- Audit = quote/rule/coupon event × retention.

Use provider database/cache/rule/fee pricing.

---

## 13 — Security

- Never accept client-computed final price as authoritative.
- Authenticate/cap customer/seller/merchant scope.
- Encrypt quote/coupon/account/audit PII.
- Sign rule version and price snapshot.
- Prevent coupon scraping/reuse/bot abuse.
- Validate region/currency/address/segment.
- Audit rule/coupon/override/quote/checkout.
- Restrict admin rule publish/rollback.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Quote | RPS, latency, base/discount/tax/fee |
| Rule | candidate/evaluate/fallback/precedence |
| Coupon | eligibility/reserve/commit/reject |
| Price | source age/miss/invalidate |
| Quote | TTL/commit/reprice/invalid |
| Tax/FX | source age/latency/error |
| Rule rollout | canary/revenue/margin/rollback |
| Audit | quote/rule/coupon/reconcile |

Propagate quote/request/account/cart/SKU/rule/coupon IDs. Redact PII/coupon. Alert on floating/rounding/negative quote, rule mismatch, coupon oversubscribe, quote stale, currency stale, tax outage, margin drift, cache wrong version.

---

## 15 — Simulation

### Learning objective

Demonstrate base/member/offer, rule precedence, coupons, stacking, money/currency, quote, tax/fees, rule rollout, and reconciliation.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| quote_rps | Quote RPS | Slider | 5000000 | 1 | 50000000 |
| active_skus_offers | Active SKUs/offers | Slider | 5000000000 | 10000 | 100000000000 |
| promotion_rules | Promotion rules | Slider | 10000000 | 1 | 100000000 |
| active_coupons | Active coupons | Slider | 1000000 | 1 | 100000000 |
| coupon_redemptions_per_second | Coupon redemptions/s | Slider | 500000 | 1 | 50000000 |
| candidate_rules_per_quote | Rules/quote | Slider | 100 | 1 | 10000 |
| currency_region_count | Currency/regions | Slider | 200 | 1 | 1000 |
| quote_ttl_seconds | Quote TTL s | Slider | 1800 | 10 | 86400 |

### Required scenarios

1. Base/member/seller price.
2. Percent/fixed/BOGO/threshold.
3. Stacking/conflict precedence.
4. Coupon eligibility/quota.
5. Duplicate coupon/quote.
6. Currency/rounding.
7. Tax/shipping/fee.
8. Quote stale/commit.
9. Rule cache stale/bad deploy.
10. Coupon rollback/reconcile.
11. Margin/revenue guardrail.
12. Region/failover.

### Acceptance checks

- No binary floating money.
- Quote is deterministically replayable.
- Coupon quota cannot oversubscribe.
- Stacking precedence is auditable.
- Stale quote cannot be committed silently.
- Bad rule canary rolls back.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design pricing for 5 million quote RPS, 5 billion offers, 10 million active rules, 1 million coupons, 500,000 coupon redemptions/s, and 200 currencies/regions.

**Learner deliverables**

1. Requirements/capacity.
2. Money/currency.
3. Rule index/engine.
4. Promotions/coupons.
5. Stacking/conflict.
6. Quote/TTL.
7. Tax/shipping/fee.
8. Rollout/audit.
9. Coupon reconciliation.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Why not float money? | Rounding and binary precision errors |
| Q02 | Beginner | What is a quote? | Immutable server pricing snapshot |
| Q03 | Intermediate | How are rules selected? | Scope index/prune/compile |
| Q04 | Intermediate | How are coupons reserved? | Coupon/account/cart atomic lease |
| Q05 | Intermediate | How is stacking resolved? | Precedence/stack/conflict policy |
| Q06 | Intermediate | How is quote replayed? | Input/rule version/hash |
| Q07 | Advanced | How are coupons guaranteed? | Atomic counter/commit/release |
| Q08 | Advanced | How is dynamic rounding handled? | Currency minor unit/rounding mode |
| Q09 | Advanced | How are bad rules rolled back? | Draft/canary/publish/guardrail |
| Q10 | Advanced | How is tax separated from discount? | Jurisdiction/tax basis/stages |
| Q11 | Advanced | How are stale quotes handled? | TTL/revalidate/reprice |
| Q12 | Advanced | How are seller and member prices merged? | Eligible source precedence |
| Q13 | Advanced | How is promotion abuse prevented? | Eligibility/quota/fraud/audit |
| Q14 | Advanced | How is quote audit done? | Rule/reason/input/version ledger |
| Q15 | Advanced | Which consistency differs? | Coupon/quote strong; price/rule cache eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Quote/RPS/rules/coupons |
| Architecture/data flow | 15 | Price/rule/coupon/quote |
| Money/currency/tax | 20 | Minor unit/FX/tax/fee |
| Rule/promotion/conflict | 25 | Index/stack/precedence |
| Quote/coupon/reliability | 15 | Snapshot/lease/reconcile |
| Rollout/audit/observability | 15 | Canary/ledger/alerts |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
