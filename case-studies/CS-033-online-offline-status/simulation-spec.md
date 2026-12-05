# CS-033 — Simulation Specification

## Goal

Demonstrate connect/disconnect lifecycle, heartbeat TTL, multi-device aggregation, privacy, bulk status, fan-out, flapping, stale epoch, Redis/broker failure, and regional recovery.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_sessions | Concurrent sessions | Slider | 100000000 | 100 | 1000000000 |
| devices_per_user | Devices/user | Slider | 2 | 1 | 20 |
| heartbeat_interval_seconds | Heartbeat interval | Slider | 30 | 5 | 300 |
| heartbeat_ttl_seconds | Heartbeat TTL | Slider | 75 | 10 | 900 |
| subscribers_per_transition | Subscribers/transition | Slider | 500 | 0 | 100000 |
| redis_failure_probability | Redis failure probability | Slider | 0 | 0 | 1 |
| broker_failure_probability | Broker failure probability | Slider | 0 | 0 | 1 |
| network_loss_probability | Network loss probability | Slider | 0.01 | 0 | 1 |
| graceful_disconnect_share | Graceful disconnect share | Slider | 0.60 | 0 | 1 |
| flapping_probability | Flapping probability | Slider | 0.01 | 0 | 1 |

## Required scenarios

1. Connect, heartbeat, graceful disconnect.
2. Disconnect one device while another remains.
3. Missed heartbeat and TTL expiry.
4. Reconnect with stale old epoch.
5. Privacy-hidden status and last-seen.
6. Bulk contact status retrieval.
7. Redis/broker/gateway failure.
8. Rapid flapping.
9. Subscriber hot spot.
10. Regional partition/reconciliation.
11. Last-seen write storm.
12. Duplicate disconnect event.

## Acceptance checks

- Last active session controls offline transition.
- TTL expiry handles abnormal loss.
- Old epochs are rejected.
- Privacy executes before fan-out.
- Duplicate session removal is no-op.
- Flapping is debounced.
- Outputs are estimates.
