# CS-052 — Simulation Specification

## Goal

Demonstrate idempotent state transitions, concurrent reactions, sharded counters, event aggregation, realtime updates, notification dedup, cache, and viral target isolation.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| reaction_writes_per_second | Reaction writes/s | Slider | 115000 | 1 | 5000000 |
| reaction_read_rps | Reaction reads/s | Slider | 1000000 | 1 | 50000000 |
| hot_target_share | Hot target share | Slider | 0.001 | 0 | 1 |
| counter_shards | Counter shards/target | Slider | 256 | 1 | 4096 |
| duplicate_retry_probability | Duplicate retry probability | Slider | 0.05 | 0 | 1 |
| concurrent_user_requests | Concurrent requests/target | Slider | 100 | 1 | 100000 |
| notification_group_window_ms | Notification grouping | Slider | 60000 | 100 | 3600000 |
| cache_hit_ratio | Cache hit ratio | Slider | 0.98 | 0 | 1 |
| drift_probability | Drift probability | Slider | 0 | 0 | 0.1 |

## Required scenarios

1. Add/duplicate/remove like.
2. Concurrent LIKE/LOVE/UNLIKE changes.
3. Hot post with sharded counters.
4. Retry after timeout.
5. Worker/outbox crash.
6. Cache stale or eviction.
7. Realtime delta out of order.
8. Notification grouping/dedup.
9. Private/blocked target reaction.
10. Drift reconciliation.
11. Reaction breakdown read.
12. Abuse spike/rate limit.

## Acceptance checks

- Only one active reaction per user-target.
- Duplicate retry produces no duplicate event.
- Concurrent final state is one allowed reaction or none.
- Shard sum converges to authoritative state.
- Own-state read is not merely cache stale.
- Notifications are grouped/deduplicated.
