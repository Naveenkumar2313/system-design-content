# CS-094 — Discount/Coupon System Simulation Specification

## Goal

Demonstrate campaign/coupon creation, eligibility, stacking, quota, reserve/commit, cancel/return, fraud, rollback, and reconciliation.

## Controls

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

## Required scenarios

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

## Output metrics

- Validation RPS/latency/eligible/reject.
- Rule candidate/evaluate/stack/conflict.
- Global/account quota/remaining.
- Reserve/commit/release/refund.
- Duplicate redemption.
- Margin/revenue/usage.
- Rollback/reconcile.
