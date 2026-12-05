# CS-038 — Design Real-Time Whiteboard

> **Content status:** Educational reference design. This case proposes a Miro/FigJam-like collaborative whiteboard architecture and does not claim to describe a named product's private implementation. Capacity, latency, and storage figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 38 in Category B: Communication & Collaboration. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-038 |
| System name | Real-Time Whiteboard |
| Real-world reference | Miro-like, FigJam-like, online canvas, and visual collaboration tools are product examples |
| Category | Communication & Collaboration |
| Category number | B |
| Case number | 38 |
| Difficulty | Intermediate |
| Short description | A low-latency visual collaboration platform that represents an infinite canvas as spatial objects, synchronizes concurrent operations, handles cursors/presence, persists autosave/versions/media, and scales to large boards and sessions. |
| Primary users | Designers, facilitators, teams, students, operators, administrators |
| Key concepts | Canvas objects, CRDT/operation log, spatial indexing, virtual rendering, WebSockets, presence, offline sync, media, export |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-05 |

### Scope and assumptions

- The board is conceptually infinite but has a bounded object coordinate range and board policy limits.
- Objects include strokes, shapes, text, sticky notes, lines/arrows, images, connectors, frames, and groups.
- Canvas operations are spatial and transform/object-identity based, unlike text document character operations.
- Persistent operations and ephemeral cursor/events are separated.
- Client-side rendering uses spatial/viewport indexing to avoid drawing off-screen objects.
- CRDT or operation transformation is selected per object or whole board; this case favors a CRDT-like merge for offline-first object updates and a server-authoritative sequence for durable ordering.

---

## 01 — Story

A team opens a shared whiteboard. User A draws a rectangle, User B adds a sticky note, and User C draws an arrow. The clients optimistically update a local object map, send compact operations, receive acknowledged revisions, and broadcast events to room members.

The whiteboard service validates permission, room membership, object ownership, and operation shape. The synchronization engine assigns or merges object changes into a durable canvas state. Only viewport-visible objects are rendered; spatial indexes maintain query and hit-test performance. User C can disconnect, edit locally, reconnect, and merge changes without replaying unrelated cursor traffic.

### Actors

1. **Web/mobile client:** Renders viewport, captures gestures, stores local operations, and sends updates.
2. **API Gateway/load balancer:** Authenticates REST/WebSocket traffic and routes resources.
3. **Board service:** Board metadata, assets, share, export, versions.
4. **Permission service:** Viewer/commenter/editor role and resource authorization.
5. **Realtime gateway:** WebSocket room, heartbeat, ack, reconnect.
6. **Canvas synchronization/CRDT engine:** Orders/merges object operations.
7. **Spatial index:** Bounds, tile, R-tree/quadtree/search indexing.
8. **Presence service:** Cursors, selections, viewport, active users.
9. **Media service/object storage/CDN:** Images/assets and previews.
10. **Broker/queue:** Room events, autosave, export, notification.
11. **Database/cache:** Canvas state, operations, versions, hot board state.
12. **Monitoring:** Latency, WebSockets, object operations, rendering, exports.

### Complete three-user journey

1. A creates a board and shares it with B/C.
2. A, B, and C join a room and load the visible object tile plus metadata.
3. A draws a rectangle; client creates object and stroke operations.
4. B adds a sticky note and changes text.
5. C draws an arrow and references both objects.
6. A moves/resizes the rectangle.
7. Collaboration service validates operations and assigns/merges board revisions.
8. Realtime gateway broadcasts object updates/cursors.
9. Clients update local object map and spatial index.
10. Auto-save persists deltas/snapshot and creates periodic versions.
11. C disconnects and queues operations locally.
12. C reconnects, receives missing revisions, and merges its operations without losing A/B changes.

### Problem boundaries

The case covers board lifecycle, canvas object state, realtime operations, CRDT conflict behavior, spatial rendering, autosave, media, export, offline, security, scaling, and failures. It does not implement a full vector graphics editor or proprietary product UI.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Create, rename, open, delete, and share boards | Must |
| FR-02 | Viewer/commenter/editor permission and access revocation | Must |
| FR-03 | Freehand strokes, shapes, arrows, text, sticky notes | Must |
| FR-04 | Images, frames, groups, rotate, resize, selection | Must |
| FR-05 | Move/layer/connect objects and maintain references | Must |
| FR-06 | Undo/redo per session or operation semantics | Should |
| FR-07 | Multiple users see live object/cursor changes | Must |
| FR-08 | Incremental autosave, snapshot, and version restore | Must |
| FR-09 | Infinite canvas viewport with pan/zoom | Must |
| FR-10 | Offline create/update/delete and reconnect merge | Must |
| FR-11 | Comments/annotations and presence | Should |
| FR-12 | Export PNG/SVG/PDF | Should |
| FR-13 | Bounded rate, object count, payload, and canvas metadata | Must |
| FR-14 | Audit sharing/edit/export/action events | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Drawing latency | Illustrative p95 < 100 ms in-region for local/room echo |
| NFR-02 | Availability | 99.95% for board open/edit APIs |
| NFR-03 | Canvas consistency | Documented convergence for object operations |
| NFR-04 | Presence consistency | Eventual; TTL expiry and stale view allowed |
| NFR-05 | Rendering | Viewport/tile/spatial index avoids full-canvas scan |
| NFR-06 | Durability | Accepted operations survive per RPO |
| NFR-07 | Bandwidth | Compact delta/stroke batching and presence throttling |
| NFR-08 | Scale | Millions of boards and thousands of active sessions |
| NFR-09 | Offline | Local operation queue and deterministic merge |
| NFR-10 | Security | Role, object, media, export, and room authorization |

### Out of scope

Full CAD/vector graphics engine, proprietary product internals, media transcoding implementation, or complex bitmap rendering algorithms.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 100 million |
| Daily active users | 20 million |
| Concurrent users | 5 million |
| Active board sessions | 1 million |
| Average collaborators/board | 5 |
| Average objects/board | 1,000 |
| Large-board share | 1% |
| Drawing operations/second | 500,000 |
| Cursor events/second | 2 million |
| Average operation size | 300 bytes |
| Average board metadata size | 5 MiB |
| Daily object/image uploads | 10 million |
| Average image | 2 MiB |

Operation throughput:

- `500,000 × 300 bytes ≈ 150 MB/s ≈ 1.2 Gbit/s` canvas operation payload before fan-out/protocol overhead.
- `2 million` cursor events/s × 100 bytes ≈ 200 MB/s ≈ 1.6 Gbit/s before batching; cursor traffic must be throttled and not persisted.
- 1 million active boards × 5 collaborators imply 5 million sockets/board-session connections.
- 10 million × 2 MiB ≈ 19.07 TiB/day media before replicas/thumbnails/transforms.
- 1% × 1 million active boards can be large/hot boards, requiring partitioning/spatial indexing.

The canvas operation fan-out is board×viewer count. A 100-user board at 500 operations/s may create tens of thousands of recipient events/s.

### Sizing questions

- 2D/3D/infinite coordinate bounds?
- Stroke sampling and event compression?
- CRDT library/object metadata size?
- Snapshot tile and z-order strategy?
- Large-board/object count limits?
- Cursor freshness and region residency?

---

## 04 — Naive Architecture

### Simplest viable design

One client sends an entire board JSON after each change. A server overwrites it in a database and broadcasts the JSON to every connected client.

**Components**
- Web client
- Application server
- Board database
- WebSocket server

**Flow**
1. Load full board.
2. Edit locally.
3. Send full board.
4. Server overwrites state.
5. Broadcast full board to clients.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

This design demonstrates a board state but loses updates, uses extreme bandwidth, cannot synchronize strokes incrementally, has no offline merge, and scans/replaces large boards.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Full board transfer | Large latency/storage/bandwidth | Incremental object/patch operations |
| Last-write-wins | Lost object/state | CRDT/operation identity and merge |
| Cursor traffic floods | Broker/socket overload | Throttle/batch/ephemeral TTL |
| Hot board | One room/worker overload | Board partition/broker and viewport batching |
| Spatial query scan | Slow hit-test/render | Quadtree/R-tree/tile index |
| Stroke event storm | Network/CPU | Point batching/compression |
| Offline edits | Stale state/merge | Local CRDT/operation queue |
| Duplicate operation | Object overwrite/duplicate | Stable operation ID |
| Large image upload | Slow board/load | Signed direct upload/object/CDN |
| Snapshot incomplete | Recovery state wrong | Revision/object consistency |
| Z-index conflict | Visual order ambiguity | Server tie-break/ordered layer field |
| Connector stale reference | Broken connections | Stable object IDs and endpoint updates |
| Reconnection flood | Gateway/DB spike | Backoff, sync cursor, batch |
| Export large board | Worker memory | Tile/render job and bounded resource |

---

## 06 — Architecture Evolution

### V1 — Full board snapshots

A client loads and overwrites a full board JSON. It is easy but unsafe and inefficient.

### V2 — Object operations

Create/update/delete/move/resize operations address object IDs rather than entire board bytes.

### V3 — Board room and broker

A realtime gateway maintains board rooms. A broker fans accepted operations to room gateways.

### V4 — CRDT/operation merge

Object updates carry stable IDs and logical positions. Concurrent create/update/delete operations merge or apply a documented tie-break.

### V5 — Spatial/viewport rendering

Tile/quadtree/R-tree indexes let clients query visible objects. Offscreen object updates do not trigger full rerender.

### V6 — Media, snapshots, export, offline

Object storage/CDN, snapshots/versions, offline queues, and export jobs complete the product.

### Proposed evolved architecture

1. Client loads board metadata and initial visible tile snapshot.
2. Permission service validates viewer/editor/commenter.
3. Realtime gateway joins board room and presence.
4. Local gesture creates object/patch operations.
5. Canvas synchronization/CRDT engine validates/merges and assigns revision.
6. Board DB/outbox persists accepted operation and snapshot state.
7. Broker broadcasts object and cursor events.
8. Spatial index updates object bounds.
9. Client renders only viewport-visible objects.
10. Auto-save/snapshot worker creates version/checkpoint.
11. Offline client merges local operations after reconnect.
12. Export/media jobs read snapshots/object storage and produce artifacts.

### Object model

```json
{
  "object_id":"obj_01J...",
  "board_id":"board_01J...",
  "type":"rectangle",
  "x":100,
  "y":200,
  "width":320,
  "height":180,
  "rotation":0,
  "z_index":42,
  "created_by":"usr_01J...",
  "state":"ACTIVE",
  "revision":843,
  "payload":{"fill":"#fff","stroke":"#111","stroke_width":2}
}
```

Stroke:

```json
{
  "object_id":"stroke_01J",
  "type":"stroke",
  "points":[{"x":12,"y":14,"p":0.6},{"x":20,"y":18,"p":0.7}],
  "tool":"pen",
  "color":"#111",
  "stroke_width":3,
  "revision":844
}
```

Connector:

```json
{"object_id":"conn_01J","type":"connector","source":{"object_id":"obj_a"},"target":{"object_id":"obj_b"},"points":[...],"z_index":43}
```

Persistent objects use stable IDs, bounds, state, type, revision, and payload. Selections/cursor positions remain ephemeral.

### CRDT conflict

- Object create: stable `object_id` prevents two creates becoming one.
- Move/resize: version/last-writer or componentwise merge with revision/vector clock.
- Delete vs update: tombstone/active state needs documented precedence; deletion wins or update resurrect must be policy-defined.
- Concurrent text/sticky edits: per-object text CRDT/operation transform.
- Group/un-group: membership set is CRDT-like or lock/actor-controlled.
- Freehand stroke: append-only point chunks with stable stroke ID and ordering.

The system should not claim that simple last-write-wins is conflict-free for every shape/group/text case.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes API and WebSocket traffic |
| TBD | Web/Mobile Client | Canvas render, gestures, local operations |
| TBD | CDN | Static assets and media delivery |
| TBD | API Gateway | Auth, REST, rate, routing |
| TBD | Authentication/User | Identity/profile/device |
| TBD | Board Service | Board metadata/settings |
| TBD | Permission Service | Viewer/commenter/editor/access |
| TBD | Realtime Gateway | Room/socket/heartbeat/ack |
| TBD | Canvas Sync Engine | Operation merge/revision |
| TBD | CRDT/Operation Processor | Object and stroke state |
| TBD | Spatial Index | Tile/quadtree/R-tree queries |
| TBD | Presence | Cursor/viewport/selection TTL |
| TBD | Message Broker | Room/outbox/export events |
| TBD | Redis | Hot board/lease/presence |
| TBD | Board Database | Operations/snapshots/metadata |
| TBD | Object Storage/CDN | Images/exports/backups |
| TBD | Media/Export Service | Upload, thumbnail, PNG/SVG/PDF |
| TBD | Version/Autosave | Snapshots/checkpoints |
| TBD | Monitoring/Audit | Metrics, logs, permissions |

### Interactions

- Client ↔ realtime gateway ↔ canvas sync.
- API gateway ↔ board/permission/media/exports.
- Sync engine ↔ board DB/broker/spatial index/cache.
- Presence ↔ Redis/broker; it is not durable operation history.
- Export/media worker ↔ snapshot/object storage/CDN.

---

## 08 — Data Flow

### Flow A: Initial load

1. Client opens board and checks permission.
2. API loads board metadata/version.
3. Sync service loads latest snapshot and viewport-tile index.
4. Client receives visible object tiles and cursor/presence state.
5. Client joins realtime room.

### Flow B: Three-user collaboration

1. A creates rectangle.
2. B adds sticky note and changes text.
3. C draws arrow referencing both objects.
4. A moves rectangle.
5. Operation processor merges stable object states/revisions.
6. Realtime gateway broadcasts objects/cursor updates.
7. Clients apply operations and update spatial index.
8. Board auto-save persists state.

### Flow C: Stroke streaming

1. Pointer move generates local point batch.
2. Client sends bounded stroke chunk.
3. Processor appends points to stable stroke object.
4. Broker broadcasts partial stroke.
5. At pointer-up, client sends final stroke commit.

### Flow D: Offline reconnect

1. Client writes operations to local CRDT/operation queue.
2. Reconnect sends base state/revision.
3. Sync service sends missing objects/revisions.
4. Client merges local operations.
5. Server acknowledges final merged revision.
6. UI discards only acknowledged duplicate operations.

### Flow E: Media/export

1. Client requests upload URL.
2. Object storage receives file; metadata/thumbnail job runs.
3. Client creates image object with storage reference.
4. Export service reads snapshot and renders bounded board subset/full board.
5. Output is written to object storage and returned.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| WebSocket server crash | Socket close/heartbeat | Reconnect, rejoin, resync cursor |
| Broker outage | Publish/lag error | Board DB remains authoritative; reconnect sync |
| Canvas worker crash | Ack/session health | Reassign board actor, replay outbox |
| Database outage | Transaction error | Hold ack/retry/failover |
| Network interruption | Heartbeat/timeouts | Offline queue and CRDT merge |
| Duplicate operation | Operation ID | Idempotent no-op |
| Out-of-order operation | Missing revision | Buffer or reload snapshot/tail |
| Lost ack | Client timeout | Retry stable operation |
| Spatial index stale | Bounds/query mismatch | Rebuild index from snapshot |
| Export worker failure | Job status | Retry bounded render job |
| Media upload failure | Provider status | Resume/reissue scoped URL |
| Large board hot spot | Queue/latency/CPU | Partition, tile, viewport filter |
| Permission revoke | Policy version mismatch | Remove room and reject operation |

---

## 10 — Scaling

- Partition boards/rooms across realtime/canvas workers.
- Use document-like object state plus spatial tile indexes.
- Scale WebSocket gateways independently from collaboration workers.
- Throttle/batch cursor and freehand events.
- Send viewport-visible objects and delta updates.
- Use Redis for hot board presence/lease; broker for room events.
- Shard board database/operations by board or tenant.
- Shard large objects and media in object storage/CDN.
- Queue export jobs and auto-save jobs independently.
- Region-affinitize active board participants and replicate snapshots.

Thousands of simultaneous viewers use presence batching and filtered object broadcasts. Editors are the operation-processing limit.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| Full-board snapshot | Simple | Bandwidth/memory/last-write conflict |
| Object operation | Incremental | Operation identity and merge complexity |
| CRDT | Offline merge | Metadata/memory |
| OT | Server-authoritative | Central transform/order complexity |
| Vector rendering | Resolution-independent | Text/font/layout complexity |
| Raster tile cache | Fast viewport | Cache invalidation/storage |
| Broker broadcast | Low latency | Broker/room event cost |
| Local only cache | Fast offline | Stale/sync risk |

### Concurrent shape/text choice

Stable object IDs avoid duplicate creates. Position/move updates use a revision/operation tie-break or CRDT per-property merge. Stroke points append by stroke ID/chunk sequence. Group membership and delete state use explicit versioned operations.

---

## 12 — Cost

### Cost categories

WebSocket gateways, broker, Redis, canvas workers, database, snapshots, object storage/CDN, exports, media thumbnails, logs, and regional networking.

### Estimation worksheet

Let `E` = drawing operations/s, `O` = operation bytes, `V` = viewers/board, `I` = image GiB/day.

`operation_ingress_bytes/s = E × O`

`room_fanout_bytes/s = E × V × O`

`cursor_payload/s = cursor_events/s × cursor_bytes`

`daily_media_storage = I + thumbnails + replicas`

Cost operation ingestion, room fan-out, spatial index, database, object storage/CDN, export compute, and presence separately.

---

## 13 — Security

- Authenticate board open/edit/export and room join.
- Check viewer/commenter/editor permission on every mutation.
- Revoke access and remove active room membership.
- Validate object ID/type/bounds/z-index/payload/operation size.
- Use signed media upload/download URLs and scan uploads.
- Encrypt transport/storage.
- Isolate tenant/board rooms and object storage keys.
- Rate-limit strokes, cursor events, uploads, exports.
- Redact board content from routine logs.
- Audit share, edit, delete, export, restore.

---

## 14 — Observability

### Metrics

Active boards/users/sessions, WebSocket connections, object operation RPS, cursor RPS, p50/p95/p99 echo latency, merge time, ack failure, broker lag, Redis hit/latency, sync gap, viewport object count, export duration/failure, media upload/download, and hot-board load.

### Logs/traces

Trace board/session/object/update/trace IDs. Avoid full board JSON and private payload. Trace load, join, operation, merge, persist, broadcast, cursor, export, and snapshot.

### Alerts

- Operation or cursor lag spike.
- Broker/DB/cache/worker failure.
- Missing/stale revision.
- Hot board or room backlog.
- Export/upload failure.
- Permission/unauthorized operation spike.
- Reconnect storm.

---

## 15 — Simulation

### Learning objective

Demonstrate object operation, stroke batching, CRDT merge, viewport rendering, cursor throttling, media, offline reconnect, snapshot, export, and hot-board scale.

### Controls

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

### Required scenarios

1. Three-user rectangle/sticky/arrow/move sequence.
2. Concurrent object move/delete.
3. Freehand stroke chunk ordering.
4. Offline edit and reconnect merge.
5. Cursor storm throttling.
6. Hot 10000-user board.
7. Large board viewport.
8. Image upload/export.
9. Broker/DB failure.
10. Permission revoke mid-session.
11. Snapshot/restore.
12. Spatial index rebuild.

### Acceptance checks

- Every object has stable ID and deterministic state.
- Concurrent move/delete follows documented precedence.
- Stroke points remain ordered.
- Cursors are ephemeral and throttled.
- Offline operations merge once.
- Only viewport objects render.
- Export/snapshot reflects acknowledged state.

---

## 16 — Design Challenge

Design a Miro/FigJam-like whiteboard for millions of concurrent users and thousands of collaborators on hot boards.

**Requirements**
- Infinite canvas viewport and spatial index.
- Object operation CRDT/merge.
- WebSocket room/presence.
- Offline queue/reconnect.
- Autosave/snapshot/export/media.
- Permissions, security, and audit.
- Hot-board partition and scale.
- Observability and failure plan.

**Learner deliverables**
1. Architecture and three-user flow.
2. Object JSON and operation model.
3. CRDT/tombstone/spatial ordering.
4. Realtime and viewport design.
5. Persistence/offline/export.
6. Security/performance/cost.
7. Simulation and acceptance checks.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | What is an infinite canvas? | Large virtual coordinate system with viewport rendering |
| Q02 | Beginner | How is text doc sync different? | Spatial object and identity/geometry state |
| Q03 | Intermediate | What is an object operation? | Stable-ID create/update/delete/move/resize |
| Q04 | Intermediate | How are strokes synchronized? | Stable stroke ID, chunk sequence, append merge |
| Q05 | Intermediate | How are cursors kept separate? | Ephemeral TTL/batching, not persisted objects |
| Q06 | Intermediate | How are visible objects queried? | Spatial tile/quadtree/R-tree index |
| Q07 | Advanced | How are move/delete conflicts handled? | Explicit tombstone/version/property merge |
| Q08 | Advanced | How does offline merge work? | Stable IDs and CRDT/operation queue |
| Q09 | Advanced | How are hot boards scaled? | Board partition, worker, broker, viewport fan-out |
| Q10 | Advanced | How is export consistent? | Snapshot acknowledged state and bounded job |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements and scale | 10 | Boards, objects, operations, cursor |
| Architecture/data flow | 15 | Client, gateway, sync, storage |
| Spatial object/CRDT model | 20 | IDs, geometry, z-index, tombstone |
| Realtime/rendering | 15 | WebSocket, viewport, spatial index |
| Offline/persistence/export | 15 | Queue, snapshot, media, version |
| Security/privacy | 10 | Permission, media, audit |
| Scaling/failure/observability | 15 | Hot board, broker, HA, metrics |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
