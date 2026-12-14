# CS-093 — Pricing Engine Simulation Specification

## Goal

Demonstrate base/member/seller price, rule precedence, promotions/coupons, stacking, money/currency, tax/fees, quote, rollout, and reconciliation.

## Controls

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

## Required scenarios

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

## Output metrics

- Quote RPS/latency/total.
- Candidate/evaluated rule count.
- Coupon reserve/commit/release/reject.
- Currency/rounding/tax/fee.
- Quote TTL/reprice/commit.
- Rule canary/publish/rollback.
- Audit/reconciliation discrepancy.
