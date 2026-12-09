# CS-054 — Simulation Specification

## Goal

Demonstrate public/private follow, accept/reject/cancel, block/privacy, duplicate prevention, cursor pagination, mutual queries, counters, cache, notifications, and hot accounts.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| registered_users | Registered users | Slider | 1000000000 | 1000 | 10000000000 |
| follow_writes_per_second | Writes/s | Slider | 289000 | 1 | 5000000 |
| list_reads_per_second | List reads/s | Slider | 1160000 | 1 | 100000000 |
| average_follows_per_user | Follows/user | Slider | 500 | 0 | 100000 |
| private_account_share | Private account share | Slider | 0.20 | 0 | 1 |
| duplicate_request_probability | Duplicate probability | Slider | 0.05 | 0 | 1 |
| concurrent_accept_reject | Accept/reject concurrency | Slider | 100 | 1 | 100000 |
| cache_hit_ratio | Cache hit ratio | Slider | 0.95 | 0 | 1 |

## Required scenarios

1. Public follow/unfollow.
2. Private pending/accept/reject/cancel.
3. Accept/reject race.
4. Block removes relationships.
5. Duplicate follow/request.
6. Cursor list pagination.
7. Counter drift.
8. Mutual followers.
9. Celebrity hot account.
10. Privacy/list cache stale.
11. Notification failure/retry.
12. Deleted account cleanup.

## Acceptance checks

- No duplicate active edge/request.
- Accept/reject leaves one terminal state.
- Self-follow is rejected.
- Block denies future relationship.
- Cursor page stable.
- Unblock does not restore removed edges by default.
