# CS-081 — Amazon-like Marketplace Simulation Specification

## Goal

Demonstrate catalog/search/cart, inventory, checkout/payment, order, warehouse/carrier tracking, returns/refunds, seller, fraud, and regional failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 300000000 | 10000 | 2000000000 |
| catalog_skus | Catalog SKUs | Slider | 2000000000 | 10000 | 100000000000 |
| orders_per_day | Orders/day | Slider | 100000000 | 1000 | 1000000000 |
| checkout_rps | Checkout RPS | Slider | 500000 | 1 | 50000000 |
| search_rps | Search RPS | Slider | 5000000 | 1 | 50000000 |
| sellers | Sellers | Slider | 50000000 | 100 | 500000000 |
| warehouses | Warehouses | Slider | 10000 | 1 | 100000 |
| packages_per_day | Packages/day | Slider | 150000000 | 1000 | 1000000000 |

## Required scenarios

1. Search/catalog/offer.
2. Add cart/reprice/promo.
3. Inventory reservation success/failure.
4. Payment authorization/capture/refund.
5. Payment timeout reconciliation.
6. Fulfillment/warehouse/carrier.
7. Cancel race/partial cancel.
8. Return/RMA/restock.
9. Fraud hold/false/true.
10. Seller catalog/offer update.
11. Carrier outage/alternate.
12. Region outage/failover.

## Output metrics

- Search latency/catalog freshness.
- Cart reprice/promo/checkout.
- Reservation held/released/conflict.
- Payment auth/capture/refund/reconcile.
- Fulfillment pick/pack/ship.
- Carrier ETA/tracking/delivery.
- Return/refund/restock.
- Fraud hold/review/payout.
