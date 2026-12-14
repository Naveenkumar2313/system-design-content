# CS-085 — E-Commerce Platform Simulation Specification

## Goal

Demonstrate catalog/search/cart, inventory/checkout/payment, order, fulfillment/carrier, returns/seller, fraud, recommendations, and regional failover.

## Controls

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

## Required scenarios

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

## Output metrics

- Search latency/catalog freshness.
- Cart/quote/promo/tax.
- Reservation held/released/conflict.
- Payment auth/capture/refund/reconcile.
- Fulfillment pick/pack/ship.
- Carrier ETA/tracking/delivery.
- Return/refund/restock.
- Fraud hold/review/payout.
