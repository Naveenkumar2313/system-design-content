# CS-097 — Flash Sale System Simulation Specification

## Goal

Demonstrate campaign, CDN/queue, admission/risk, atomic stock/lease, checkout/payment, sold-out/end, reconcile, rollback, and region failover.

## Controls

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

## Required scenarios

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

## Output metrics

- Queue join/position/admit/reject.
- Risk/bot/account/velocity.
- Counter available/reserve/confirm/release.
- Lease hold/expire/cancel/stranded.
- Checkout payment/order/timeout.
- CDN hit/sold-out stale.
- Counter/ledger reconcile.
