# CS-038 — Simulation Specification

## Goal

Demonstrate object operations, stroke batching, CRDT merge, viewport rendering, cursor throttling, offline reconnect, media/export, snapshots, and hot-board scaling.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| active_boards | Active boards | Slider | 1000000 | 1 | 10000000 |
| collaborators_per_board | Collaborators/board | Slider | 5 | 1 | 10000 |
| drawing_operations_per_second | Drawing ops/s | Slider | 500000 | 1 | 10000000 |
| cursor_events_per_second | Cursor events/s | Slider | 2000000 | 1 | 50000000 |
| average_objects_per_board | Objects/board | Slider | 1000 | 1 | 1000000 |
| viewport_object_limit | Viewport objects | Slider | 2000 | 10 | 100000 |
| offline_users | Offline users | Slider | 10 | 0 | 10000 |
| snapshot_interval_seconds | Snapshot interval | Slider | 300 | 10 | 86400 |
| broker_failure_probability | Broker failure | Slider | 0 | 0 | 1 |

## Required scenarios

1. Three-user rectangle/sticky/arrow/move.
2. Concurrent object move/delete.
3. Stroke chunk ordering.
4. Offline edit/reconnect merge.
5. Cursor throttling.
6. 10000-user board.
7. Large board viewport.
8. Image upload/export.
9. Broker/DB failure.
10. Permission revoke.
11. Snapshot/restore.
12. Spatial index rebuild.

## Acceptance checks

- Objects retain stable IDs.
- Move/delete precedence is documented.
- Stroke points remain ordered.
- Cursors are ephemeral and throttled.
- Offline operations merge once.
- Only viewport objects are rendered.
- Export reflects acknowledged state.
