# CS-090 — Inventory Management System Simulation Specification

## Goal

Demonstrate balance/ledger/reservation, allocation/WMS, replenishment/transfer, return/adjustment, channel visibility, reconciliation, and failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| sku_location_records | SKU-location records | Slider | 100000000000 | 10000 | 1000000000000 |
| reservation_rps | Reservation RPS | Slider | 500000 | 1 | 50000000 |
| inventory_events_per_second | Inventory events/s | Slider | 2000000 | 1 | 100000000 |
| channel_updates_per_second | Channel updates/s | Slider | 1000000 | 1 | 100000000 |
| warehouses | Warehouses | Slider | 10000 | 1 | 100000 |
| regions | Regions | Slider | 50 | 1 | 100 |
| duplicate_event_ratio | Duplicate event ratio | Slider | 0.01 | 0 | 1 |
| reservation_lease_seconds | Reservation lease s | Slider | 900 | 10 | 86400 |

## Required scenarios

1. Receive/purchase stock.
2. Reserve/confirm/release.
3. Reservation lease expire.
4. Duplicate WMS event.
5. Late shipment/return.
6. Inter-warehouse transfer.
7. Cycle count/adjustment.
8. Damaged/quarantine/restock.
9. Channel stale/refresh.
10. Low-stock/replenishment.
11. Hot SKU oversell.
12. Region failover/replay.

## Output metrics

- On-hand/available/reserved/inbound/damaged.
- Reservation hold/confirm/release/expire/conflict.
- Ledger duplicate/late/drift.
- WMS receipt/pick/ship/return lag.
- Transfer source/dest/in-transit.
- Channel stale/update/error.
- Low-stock/replenishment.
