# CS-088 — Shopping Cart Simulation Specification

## Goal

Demonstrate guest/auth cart, concurrent mutation, merge, save-later, stale price/inventory, checkout quote, expiry, and failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| active_carts | Active carts | Slider | 500000000 | 1000 | 5000000000 |
| mutations_per_second | Mutations/s | Slider | 2000000 | 1 | 50000000 |
| reads_per_second | Reads/s | Slider | 5000000 | 1 | 50000000 |
| average_items_per_cart | Items/cart | Slider | 20 | 1 | 500 |
| guest_cart_ratio | Guest cart ratio | Slider | 0.3 | 0 | 1 |
| checkout_rps | Checkout RPS | Slider | 500000 | 1 | 50000000 |
| duplicate_mutation_ratio | Duplicate mutation ratio | Slider | 0.01 | 0 | 1 |
| region_count | Regions | Slider | 20 | 1 | 100 |

## Required scenarios

1. Add/remove/update/restore.
2. Duplicate mutation replay.
3. Concurrent quantity devices.
4. Remove vs stale add.
5. Guest-to-account merge.
6. Duplicate merge replay.
7. Stale price/promo.
8. Inventory unavailable.
9. Checkout quote timeout.
10. Quote then order clear.
11. Guest expiry/save-later.
12. Cross-region failover.

## Output metrics

- Mutation success/duplicate/conflict.
- Cart read/enrichment/availability.
- Guest/account merge quantity.
- Stale quote/price/promo.
- Checkout intent/reserve/clear.
- Guest expiry/save-later.
- Region conflict/replay.
