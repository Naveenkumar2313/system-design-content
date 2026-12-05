# CS-032 — Simulation Specification

## Goal

Demonstrate heartbeat/TTL behavior, multi-device aggregation, idle/manual status, privacy, subscriptions, fan-out, Redis/broker failure, stale epoch, and regional reconciliation.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_sessions | Concurrent sessions | Slider | 10000000 | 100 | 1000000000 |
| heartbeat_interval_seconds | Heartbeat interval | Slider | 30 | 5 | 300 |
| heartbeat_ttl_seconds | Heartbeat TTL | Slider | 75 | 10 | 900 |
| idle_seconds | Idle threshold | Slider | 300 | 30 | 86400 |
| subscriptions_per_user | Subscriptions/user | Slider | 500 | 0 | 100000 |
| state_transitions_per_second | Transitions/s | Slider | 10000 | 1 | 10000000 |
| redis_failure_probability | Redis failure probability | Slider | 0 | 0 | 1 |
| network_loss_probability | Network loss probability | Slider | 0.01 | 0 | 1 |
| graceful_disconnect_share | Graceful disconnect share | Slider | 0.60 | 0 | 1 |
| devices_per_user | Devices/user | Slider | 2 | 1 | 20 |

## Derived values

- Heartbeat RPS ≈ concurrent_sessions / heartbeat_interval_seconds.
- Lease expiry window = heartbeat TTL minus heartbeat age.
- Offline occurs after the last valid session expires/removes.
- Fan-out updates/second ≈ transitions × subscribers × privacy-adjusted delivery ratio.
- Redis RPS includes session writes, heartbeat refresh, account aggregate, and bulk reads.
- Flapping transitions can be debounced or suppressed.

## Required scenarios

1. Connect, heartbeat, and graceful disconnect.
2. Disconnect one device with another remaining.
3. Missed heartbeat and lease expiry.
4. Idle threshold and activity resumption.
5. Manual busy/Do Not Disturb override.
6. Privacy-hidden contact and last-seen.
7. Bulk contact retrieval.
8. Rapid connect/disconnect flapping.
9. Redis or broker outage.
10. Gateway split or stale epoch event.
11. Hot-user fan-out and coalescing.
12. Regional outage and reconciliation.

## Acceptance checks

- Last active session controls offline transition.
- Missed heartbeat expires stale session.
- Old epoch events cannot override newer state.
- Privacy policy executes before fan-out.
- Bulk retrieval is bounded and cache-aware.
- Heartbeat traffic is jittered and bounded.
- Rapid transitions are debounced.
