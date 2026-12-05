# CS-036 — Simulation Specification

## Goal

Demonstrate operation ordering, OT/CRDT merge, offline reconnect, duplicate suppression, acknowledgments, persistence, snapshots, presence, and hot-document scaling.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_editors | Concurrent editors | Slider | 100 | 1 | 10000 |
| edits_per_second | Edits/s/document | Slider | 50 | 1 | 10000 |
| operation_bytes | Operation bytes | Slider | 400 | 20 | 100000 |
| conflict_mode | Conflict mode | Select | CRDT | OT / CRDT |
| offline_users | Offline users | Slider | 10 | 0 | 1000 |
| snapshot_revisions | Snapshot interval | Slider | 100 | 10 | 10000 |
| persistence_failure_probability | Persistence failure | Slider | 0 | 0 | 1 |
| broker_failure_probability | Broker failure | Slider | 0 | 0 | 1 |
| network_loss_probability | Network loss | Slider | 0.01 | 0 | 1 |
| random_seed | Seed | Integer | 36 | 0 | 2147483647 |

## Required scenarios

1. Simultaneous insertion at position zero.
2. Concurrent insert/delete.
3. Offline edit followed by reconnect.
4. Duplicate update retry.
5. Missing revision resync.
6. Persistence failure and lost ack.
7. Snapshot at 100 revisions.
8. Broker outage.
9. Permission revoked mid-session.
10. Thousands of viewers.
11. Large document operation.
12. Cursor/presence storm.

## Acceptance checks

- Concurrent insert operations retain both texts.
- Revisions are monotonic and acknowledged.
- Duplicate operation IDs have no duplicate effect.
- Offline merge converges.
- Persistence failure prevents false ack.
- Snapshot plus tail restores current state.
- Presence loss does not corrupt document content.
