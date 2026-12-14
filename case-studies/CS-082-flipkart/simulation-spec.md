# CS-082 — Flipkart-like Marketplace Simulation Specification

## Goal

Demonstrate search/pincode, flash sale, cart/pricing, inventory/payment, warehouse/carrier, returns/seller, fraud, and regional failover.

## Controls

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

## Required scenarios

1. Search/pincode/offer/ETA.
2. Flash sale queue/admission.
3. Cart/promo/GST/COD.
4. Inventory reserve success/failure.
5. UPI/card/wallet/COD risk.
6. Payment timeout reconciliation.
7. Warehouse/seller allocation.
8. Carrier/hub/ETA/tracking.
9. Cancel/partial cancel race.
10. Return/refund/restock.
11. Seller update/payout.
12. Region/outage/fraud spike.

## Output metrics

- Search/pincode/offer freshness.
- Sale queue/admit/reject/lease.
- Cart quote/GST/COD.
- Inventory held/released/conflict.
- Payment/COD/fraud/refund.
- Warehouse/pick/pack/ship.
- Carrier/ETA/delivery.
- Return/restock/payout.
