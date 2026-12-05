# CS-037 — Simulation Specification

## Goal

Demonstrate three-user collaboration, OT/CRDT conflict merge, live presence, comments/suggestions, offline reconnect, snapshots, version restore, and hot-document scaling.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| active_documents | Active documents | Slider | 500000 | 1 | 10000000 |
| editors_per_document | Editors/document | Slider | 3 | 1 | 10000 |
| edits_per_second | Edits/s/document | Slider | 50 | 1 | 10000 |
| viewers_per_document | Viewers/document | Slider | 20 | 0 | 100000 |
| conflict_mode | Conflict mode | Select | CRDT | OT / CRDT |
| offline_users | Offline users | Slider | 1 | 0 | 1000 |
| snapshot_revisions | Snapshot interval | Slider | 100 | 10 | 10000 |
| persistence_failure_probability | Persistence failure | Slider | 0 | 0 | 1 |
| broker_failure_probability | Broker failure | Slider | 0 | 0 | 1 |

## Required scenarios

1. Three-user insert/delete/comment workflow.
2. Simultaneous insert at position zero.
3. Offline disconnect/reconnect.
4. Duplicate update retry.
5. Missing revisions resync.
6. Snapshot/restore.
7. Broker/DB failure.
8. Permission revoke.
9. Cursor/presence storm.
10. 1000-viewer document.
11. Large document operation.
12. Comment/suggestion anchor drift.

## Acceptance checks

- Concurrent inserts retain both text fragments.
- Revision is monotonic and acknowledged.
- Duplicate operations have no duplicate effect.
- Offline merge converges.
- Persistence failure prevents false ack.
- Snapshot plus tail restores state.
- Comment anchors follow document policy.
