# CS-092 — Order Tracking System Simulation Specification

## Goal

Demonstrate carrier ingest, normalization/dedup, out-of-order timeline, ETA, notification, proof, reconciliation, split shipment, and failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| active_shipments | Active shipments | Slider | 500000000 | 1000 | 5000000000 |
| carrier_events_per_day | Carrier events/day | Slider | 10000000000 | 1000 | 100000000000 |
| peak_event_rps | Peak event RPS | Slider | 2000000 | 1 | 50000000 |
| track_page_rps | Track page RPS | Slider | 10000000 | 1 | 500000000 |
| carrier_count | Carriers | Slider | 500 | 1 | 10000 |
| notification_events_per_day | Notifications/day | Slider | 1000000000 | 1000 | 100000000000 |
| eta_recompute_per_second | ETA recompute/s | Slider | 500000 | 1 | 50000000 |
| region_count | Regions | Slider | 50 | 1 | 100 |

## Required scenarios

1. Webhook/poll provider event.
2. Duplicate/out-of-order event.
3. Provider schema/adapter change.
4. Carrier outage/throttle.
5. ETA source stale/model.
6. Notification dedup/opt-out.
7. Proof/POD mismatch.
8. RTO/exception loop.
9. Split shipment/order timeline.
10. Missing event reconciliation.
11. Tracking link revoke.
12. Region failover/replay.

## Output metrics

- Carrier ingest/parse/duplicate/429.
- Raw/normalized timeline.
- Effective timestamp/regression/correction.
- ETA source/confidence/age/error.
- Notification send/dedup/opt-out.
- Proof verify/missing/mismatch.
- Reconcile missing/late/duplicate.
