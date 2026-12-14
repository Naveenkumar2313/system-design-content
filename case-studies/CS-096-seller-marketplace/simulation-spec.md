# CS-096 — Seller Marketplace Simulation Specification

## Goal

Demonstrate seller onboarding/listing, split checkout/payment/fulfillment, payout/ledger, moderation/dispute, return/refund, and region failover.

## Controls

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

## Required scenarios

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

## Output metrics

- Seller onboard/KYC/bank/risk.
- Offer index/moderation/reject.
- Split reserve/payment/suborder.
- Fulfillment/ship/return/refund.
- Commission/fee/payout/ledger.
- Dispute/reputation/moderation.
