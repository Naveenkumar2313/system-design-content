# CS-091 — Order Management System Simulation Specification

## Goal

Demonstrate intent/order ledger, inventory/payment saga, split fulfillment, carrier, cancel/modify, return/refund, reconciliation, and failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| orders_per_day | Orders/day | Slider | 100000000 | 1000 | 1000000000 |
| peak_order_rps | Peak order RPS | Slider | 100000 | 1 | 50000000 |
| average_lines_per_order | Lines/order | Slider | 3 | 1 | 100 |
| provider_events_per_second | Provider events/s | Slider | 2000000 | 1 | 100000000 |
| fulfillment_nodes | Fulfillment nodes | Slider | 10000 | 1 | 100000 |
| carrier_count | Carriers | Slider | 500 | 1 | 10000 |
| return_orders_per_day | Return orders/day | Slider | 5000000 | 1 | 100000000 |
| region_count | Regions | Slider | 50 | 1 | 100 |

## Required scenarios

1. Idempotent order create.
2. Inventory/payment timeout.
3. Partial/split shipment.
4. Cancel before/after shipment.
5. Address/line modify.
6. Carrier event out of order.
7. Refund duplicate.
8. Return/inspect/restock.
9. Outbox loss/replay.
10. Reconciliation drift.
11. Fraud hold/release.
12. Region failover.

## Output metrics

- Order/line state and invalid transition.
- Intent/duplicate/order success.
- Inventory reserve/confirm/release.
- Payment auth/capture/refund/reconcile.
- Shipment split/ship/delivery.
- Outbox lag/retry/DLQ.
- Return/refund/restock.
