# CS-037 — Design Google Docs-like Collaboration

> **Content status:** Educational reference design. This case proposes a Google Docs-like collaboration platform and does not claim to describe Google's private infrastructure. Capacity, latency, and implementation figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 37 in Category B: Communication & Collaboration. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-037 |
| System name | Google Docs-like Collaboration |
| Real-world reference | Google Docs and similar browser document editors are product examples, not asserted architectures |
| Category | Communication & Collaboration |
| Category number | B |
| Case number | 37 |
| Difficulty | Intermediate |
| Short description | A complete product-style platform for creating, sharing, editing, commenting, suggesting, synchronizing, restoring, and collaborating on shared documents in near real time. |
| Primary users | Authors, editors, commenters, viewers, administrators, operators |
| Key concepts | Real-time collaboration, OT/CRDT, WebSocket rooms, snapshots, versions, permissions, cursors, comments, suggestions, offline sync |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-05 |

### Scope and assumptions

- Documents contain rich text, paragraphs, formatting, comments, suggestions, and optional embedded attachments.
- Three users are used in the complete journey to make simultaneous edit and conflict behavior concrete.
- A server-authoritative collaboration engine owns document revision and conflict resolution.
- OT or CRDT state is selected behind an integration boundary; clients receive one normalized update format.
- Viewer/commenter/editor roles are checked on room join and every mutation.
- Presence, cursor/selection, comments, and document content are treated as different consistency domains.

### Differentiation from CS-036

CS-036 focuses on the lower-level concurrent editing problem: operation ordering, OT/CRDT merge, snapshots, offline updates, and persistence. CS-037 expands that engine into a complete product architecture: invitations/link sharing, permissions, presence UX, comments/suggestions, version history, document lifecycle, notifications, CDN/assets, and multi-user workflows.

---

## 01 — Story

User A creates a document and shares it with User B as editor and User C as commenter. A, B, and C open the document and join the same collaboration room. A edits a paragraph while B inserts text elsewhere and C adds a comment or deletion request. Their clients apply server-acknowledged updates in near real time.

The document service verifies identity and role; the collaboration service sequences/merges content operations; the realtime gateway broadcasts updates; the presence service publishes cursors; the version service preserves snapshots; and the persistence layer stores a durable revision log. When a client loses connectivity, it queues local updates and reconciles from the latest snapshot/revision.

### Actors

1. **Document user:** Creates, opens, edits, comments, shares, or views.
2. **Web/mobile client:** Local document state, operation queue, UI, presence/cursor rendering.
3. **API Gateway/load balancer:** REST auth/routing and WebSocket distribution.
4. **Authentication/identity:** User/device identity and session.
5. **Document/permission service:** Document metadata, sharing, roles, policy.
6. **Collaboration service:** OT/CRDT merge and ordered revision.
7. **Synchronization engine:** Snapshot plus missing revisions.
8. **Realtime gateway:** Room membership and WebSocket delivery.
9. **Presence/comment/version services:** Ephemeral and durable collaboration features.
10. **Broker/cache/storage:** Realtime distribution, hot data, operations/snapshots.
11. **Notifications:** Sharing/comment/version events.

### Complete three-user journey

1. User A creates `Project Plan`.
2. A shares edit access with B and comment access with C.
3. B and C open the document; API gateway validates permissions.
4. Each client loads snapshot, latest revision, comments, and presence state.
5. A inserts paragraph text while B adds text elsewhere and C deletes a sentence.
6. Clients apply local changes, send operation IDs/base revisions.
7. Collaboration service validates each role and transforms/merges content.
8. Server assigns revisions and broadcasts changes to room members.
9. Cursors/selections render for authorized editor/viewer policies.
10. Auto-save/snapshot worker persists state and version checkpoints.
11. C disconnects, queues updates, reconnects, and syncs from its base revision.
12. A/B/C eventually view the same document state and receive comment/presence updates.

### Problem boundaries

The case covers document lifecycle, collaboration, sharing, permissions, comments, suggestions, versions, presence, offline merge, storage, and operations. It does not implement an office binary format converter or proprietary private infrastructure.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Authenticate users and create/delete/rename documents | Must |
| FR-02 | Share by invitation/link with viewer/commenter/editor roles | Must |
| FR-03 | Synchronize multiple editors in near real time | Must |
| FR-04 | Track and render cursors/selections/presence | Should |
| FR-05 | Add comments, replies, mentions, and suggestions | Should |
| FR-06 | Auto-save, snapshot, version history, and restore | Must |
| FR-07 | Queue offline edits and reconcile after reconnect | Must |
| FR-08 | Deduplicate and acknowledge operations | Must |
| FR-09 | Retrieve latest document state and missing revisions | Must |
| FR-10 | Revoke share/access and remove room membership | Must |
| FR-11 | Export/download or copy document according to permission | Should |
| FR-12 | Audit sharing/edit/restore/comment activity | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Synchronization latency | Illustrative p95 < 150 ms inside region |
| NFR-02 | Availability | 99.95% document open/edit API |
| NFR-03 | Document consistency | Ordered acknowledged revisions for content |
| NFR-04 | Presence consistency | Eventual; stale cursors expire |
| NFR-05 | Durability | Accepted revisions survive single-node failure |
| NFR-06 | Scalability | Independent API, realtime, collaboration, DB, and snapshot tiers |
| NFR-07 | Bandwidth | Send operations/deltas, presence throttling |
| NFR-08 | Security | Access checks on join and every mutation |
| NFR-09 | Offline | Local queue survives app/network outage |
| NFR-10 | Conflict safety | No lost concurrent text under tested OT/CRDT invariants |

### Out of scope

Office binary converters, proprietary algorithms, full text search, media transcoding, or implementation of named product private architecture.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 100 million |
| Daily active users | 20 million |
| Concurrent document sessions | 2 million |
| Documents created/day | 2 million |
| Average document size | 100 KiB |
| Average collaborators/document | 3 |
| Edits/active user/hour | 30 |
| Operation bytes | 400 |
| WebSocket connections | 5 million |
| Snapshot interval | 100 revisions or 5 minutes |

Active edit traffic:

- `20 million × 30 / 3,600 ≈ 166,667` edits/second.
- 5× burst ≈ `833,335` edit operations/second.
- 400 bytes × 166,667 ≈ 66.7 MB/s operation payload ≈ 533 Mbit/s, before ack/fan-out/presence.
- 2 million documents/day × 100 KiB ≈ 190.7 GiB/day initial-state volume, before snapshots/versions/replicas.
- Presence/cursor traffic is normally much higher in event count than text payload and must be throttled separately.

### Sizing questions

- Viewer/editor/commenter ratio?
- Average rich-text operation versus full-format update?
- Snapshot and version retention?
- Regional document affinity?
- Maximum document and room size?
- Comment/suggestion update volume?

---

## 04 — Naive Architecture

### Simplest viable design

Each client loads a document and sends the whole document after edits. The server overwrites a database row and returns it to polling clients.

**Components**
- Web client
- Application server
- Document database

**Flow**
1. Load document.
2. Replace full document after edit.
3. Poll for updates.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

This design demonstrates document CRUD but loses simultaneous edits, uses excessive bandwidth, lacks ordering/ack, and does not support live cursors/offline merge.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Last-writer-wins | Lost edits | Server revision/OT/CRDT |
| Full document transfer | Bandwidth/storage | Incremental operations/deltas |
| No ack revision | Uncertain persistence | Stable revision/operation ID |
| Duplicate update | Repeat content | Idempotency and dedup |
| Permission race | Unauthorized edit | Recheck permission on every mutation |
| Hot document | Gateway/worker overload | Document partition/actor |
| Offline stale state | Merge conflict | Snapshot/base revision/local queue |
| Cursor storm | Realtime noise | Presence throttle/TTL |
| Snapshot gap | Slow recovery | Snapshot plus bounded tail |
| Broker outage | Realtime stale | Persist + reconnect resync |
| Lost ack | Client retries | Stable operation ID and retry state |
| Restore conflict | Saved state overwritten | Snapshot restore creates new version/revision |
| Comment inconsistency | Anchor drift | Position/anchor revision handling |
| Share-link leak | Unauthorized access | Expiring capability/role and audit |

---

## 06 — Architecture Evolution

### V1 — CRUD document

Create/read/update/delete document. No real collaboration.

### V2 — Incremental operations

Clients send operations/deltas with base revision and operation ID. Server assigns revisions and broadcasts acknowledged updates.

### V3 — Collaboration room

WebSocket room receives operations/cursors/comments. Realtime gateways scale independently.

### V4 — OT/CRDT engine

Document actor serializes conflict resolution and guarantees monotonic revision.

### V5 — Snapshot/version/offline

Snapshot worker, version history, stale-client sync, and offline queue complete recovery.

### V6 — Product controls

Sharing, permissions, comments, suggestions, presence, notification, moderation, audit, and regional scale.

### Proposed evolved architecture

1. Client loads document metadata and permission.
2. Sync service loads snapshot and missing revisions.
3. Client joins a document room.
4. Local edits generate operations/CRDT updates.
5. Collaboration service validates, transforms/merges, assigns revision, and persists.
6. Broker broadcasts accepted update.
7. Other clients apply update and cursor/presence.
8. Comments/suggestions reference document positions/anchors.
9. Snapshot/version workers preserve named/periodic checkpoints.
10. Offline client merges updates and sync state after reconnect.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes API and WebSocket traffic |
| TBD | Web/Mobile Client | Local document, operation queue, UI |
| TBD | CDN | Static assets/download distribution |
| TBD | API Gateway | REST/auth/routing/rate limits |
| TBD | Authentication | Identity/session/token |
| TBD | User/Document Service | Profile/document metadata |
| TBD | Permission Service | Share role and access |
| TBD | Collaboration Service | OT/CRDT merge/revision |
| TBD | Realtime Gateway | Room/socket/heartbeat/ack |
| TBD | Synchronization Engine | Snapshot + missing revision |
| TBD | Presence Service | Cursor/selection/active session |
| TBD | Comment Service | Comments/replies/suggestions |
| TBD | Version Service | Snapshots/named versions/restore |
| TBD | Auto-save Worker | Debounce/persist/compact |
| TBD | Broker | Room/outbox/event distribution |
| TBD | Redis | Hot document, presence, lease |
| TBD | Document DB | Document operations/metadata/versions |
| TBD | Object Storage | Large snapshots/exports |
| TBD | Notification | Share/comment/version notifications |
| TBD | Monitoring/Audit | Metrics, logs, tracing, security |

### Component interactions

- Client → CDN/API gateway → auth/document/permission.
- Client ↔ realtime gateway ↔ collaboration service.
- Collaboration → DB/outbox/broker.
- Broker → room gateways/presence/comment subscribers.
- Snapshot/version worker → DB/object storage.
- Notification service → share/comment/restore events.

---

## 08 — Data Flow

### Three-user workflow

1. A creates and shares document.
2. B opens as editor; C opens as commenter.
3. API validates roles.
4. Each client loads snapshot/revision/comments/presence.
5. A edits paragraph.
6. B inserts text elsewhere.
7. C submits comment or deletion suggestion.
8. Collaboration service merges A/B content by server revision.
9. C's suggestion remains separate from accepted text.
10. Room broadcasts updates/cursors/ack.
11. Auto-save creates snapshot; version worker retains restore checkpoint.
12. C disconnects, queues local edit state, reconnects, and syncs.

### Edit flow

```json
{
  "event":"document.update",
  "document_id":"doc_01J...",
  "operation_id":"op_01J...",
  "base_revision":842,
  "operation":{"type":"insert","position":120,"text":" reliable "},
  "client_id":"cli_a"
}
```

Acknowledgment:

```json
{"event":"document.ack","operation_id":"op_01J","revision":843,"applied":true}
```

### Broadcast

The server rebroadcasts transformed/normalized operations, not necessarily the sender's original local base form.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| WebSocket crash | Socket close/lease | Reconnect, room resync |
| Collaboration failure | Health/partition ack | Reassign document actor, replay outbox |
| Broker outage | Publish/lag/error | Persistence continues; reconnect resync |
| DB outage | Transaction error | Hold ack and retry/fail over |
| Network interruption | Heartbeat/timeouts | Local queue/offline merge |
| Duplicate event | Operation ID | Idempotent no-op |
| Out-of-order update | Missing revision | Buffer/reload snapshot |
| Lost ack | Client timeout | Retry stable operation |
| Permission revoke | Policy version mismatch | Remove room/update and reject |
| Snapshot failure | Worker error | Preserve tail/retry |
| Reconnect storm | Socket/RPS spike | Backoff/batch/sync capacity |
| Conflict bug | State divergence | Halt/diagnose, snapshot, resync |

---

## 10 — Scaling

- Partition collaboration rooms by document ID.
- Scale WebSocket gateways and collaboration workers independently.
- Use Redis for hot snapshot/lease/presence and broker for room events.
- Batch presence/cursor updates.
- Compress operations/deltas.
- Snapshot hot/large documents more frequently.
- Compact old operations after snapshot verification.
- Shard document DB by document/tenant.
- Region-affinitize documents and reconcile cross-region edits.
- Set connection, operation, document size, and room backpressure limits.

A document with thousands of viewers can broadcast a small operation to room members while limiting presence and comment fan-out.

---

## 11 — Trade-offs

### OT vs CRDT

| Dimension | OT | CRDT |
|---|---|---|
| Model | Transform against concurrent operations | Merge distributed state |
| Authority | Central ordered server | Replica/identifier merge |
| Offline | Replay/transform after reconnect | Local merge after reconnect |
| Complexity | Transform matrices and ordering | Tombstones/metadata/rich text overhead |
| Scale | Document actor plus history | Replica-friendly but metadata-heavy |
| Suitable use | Server-authoritative product | Peer/offline-first systems |

For simultaneous inserts `"Hello"` and `"World"` at the same position, OT transforms operations against server tie-break order. CRDT assigns deterministic unique positions and merges both items. A single tie-break policy must make both clients converge.

**Recommendation:** Use an audited CRDT or a server-authoritative OT implementation selected by rich-text complexity. This case favors CRDT for offline merge and OT for central ordered text; the final implementation must not present them interchangeably.

### Other trade-offs

- WebSocket vs polling.
- SQL metadata vs NoSQL/object operation/snapshot storage.
- Snapshot frequency vs cost.
- Immediate persist vs batched persistence.
- Strong document consistency vs eventual presence.
- Central actor vs distributed replicas.

---

## 12 — Cost

### Cost categories

WebSocket/gateway compute, broker, Redis, collaboration workers, DB reads/writes, snapshots/object storage, CDN/static/media, logs, traces, and regional replication.

### Estimation worksheet

Let `E` = edits/second, `O` = operation bytes, `V` = average viewers/document, `D` = documents/day, `S` = average snapshot bytes.

`operation_ingress_bytes/s = E × O`

`room_fanout_bytes/s = E × V × O`

`daily_initial_document_bytes = D × average_document_size`

`snapshot_storage/day ≈ snapshot_count × S × replication_factor`

Cost room fan-out and presence separately from operation persistence.

---

## 13 — Security

- Authenticate REST and WebSocket connections.
- Check viewer/commenter/editor role on join and mutation.
- Revoke access and remove active room membership.
- Validate operation type, range, size, base revision, and document ID.
- Encrypt transport/storage.
- Protect share links/invitations and expiring capabilities.
- Apply rate limits and reconnection limits.
- Audit share, role, edit, delete, restore, export.
- Redact document content from logs.
- Isolate object/snapshot/export authorization.

---

## 14 — Observability

### Metrics

Active editors/viewers, WebSocket connections, edit RPS, p50/p95/p99 synchronization latency, conflict resolution latency, failed/deduplicated updates, missing revisions, persistence latency, reconnect rate, broker lag, snapshot failures, DB latency, and hot document load.

### Logs/traces

Propagate document/session/update/trace IDs. Do not log complete document content or credentials. Trace open, join, operation, merge/transform, persist, ack, broadcast, snapshot, restore, and share.

### Alerts

- Ack/persistence success drops.
- Broker lag or fan-out backlog.
- Missing revision/out-of-order spike.
- Snapshot or restore failure.
- Reconnect storm.
- Unauthorized join/edit.
- Hot document CPU/memory.

---

## 15 — Simulation

### Learning objective

Demonstrate three-user edits, conflict convergence, offline reconnect, presence, comments/suggestions, snapshot/restore, duplicate ack, broker failure, and permission revocation.

### Controls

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

### Required scenarios

1. Three-user insert/delete/comment.
2. Simultaneous insert at position zero.
3. User disconnects and reconnects.
4. Duplicate update retry.
5. Missing revisions resync.
6. Snapshot/restore.
7. Broker/DB failure.
8. Permission revoke.
9. Cursor/presence storm.
10. 1000-viewer document.
11. Large document operations.
12. Comment/suggestion anchor drift.

### Acceptance checks

- Concurrent edit text does not disappear.
- Revisions are monotonic and acked.
- Duplicate operation IDs have no duplicate effect.
- Offline merge converges.
- Persistence failure prevents false ack.
- Snapshot plus tail restores state.
- Comment anchor follows document policy.

---

## 16 — Design Challenge

Build a Google Docs-like collaboration platform for 20 million daily active users.

**Requirements**
- Sharing and role permissions.
- Real-time document editing.
- OT/CRDT conflict resolution.
- Cursors/presence/comments/suggestions.
- Auto-save/snapshot/version/restore.
- Offline queue/reconnect.
- Regional/hot-document scale.
- Security/audit/observability.

**Learner deliverables**
1. Requirements and scale.
2. Three-user workflow.
3. Architecture/sequence/WebSocket flow.
4. OT/CRDT comparison/example.
5. Permission/share model.
6. Snapshot/operation persistence.
7. Offline/reconnect design.
8. Failure/observability/cost plan.
9. Simulation acceptance checks.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | How does editing differ from full replace? | Incremental operations/deltas and revision |
| Q02 | Beginner | What is cursor presence? | Ephemeral position/selection state |
| Q03 | Intermediate | OT vs CRDT? | Transform server operation vs merge replica state |
| Q04 | Intermediate | How are concurrent inserts merged? | Server tie-break/unique deterministic positions |
| Q05 | Intermediate | How are comments authorized? | Role check and durable comment anchor |
| Q06 | Intermediate | How are offline edits merged? | Local queue plus snapshot/revision reconciliation |
| Q07 | Advanced | How does snapshot differ from version? | Recovery state vs restorable user checkpoint |
| Q08 | Advanced | How is a lost ack handled? | Stable operation ID retry |
| Q09 | Advanced | How is hot document scaled? | Document partition/actor, broker, cache |
| Q10 | Advanced | How is permission revoked mid-edit? | Remove room and reject mutation |
| Q11 | Advanced | How is stale client recovered? | Snapshot plus missing operation tail |
| Q12 | Advanced | How are large viewer counts handled? | Batch/digest presence and room fan-out |
| Q13 | Advanced | How are comments attached to text? | Anchors and document revisions |
| Q14 | Advanced | How is restore prevented from losing current edits? | Restore creates new revision/checkpoint |
| Q15 | Advanced | Which consistency is strong? | Document revision/persistence; presence can be eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements and scale | 10 | Users, sessions, documents, edits |
| Architecture/user journey | 15 | A/B/C, gateway, collaboration, storage |
| OT/CRDT correctness | 20 | Conflict example, ordering, offline merge |
| Persistence/sync/versions | 15 | Snapshot, tail, restore, ack |
| Realtime/presence/comments | 10 | Room, cursors, comments, suggestions |
| Security/permissions | 10 | Role, share, revoke, audit |
| Scaling/failure/observability | 15 | Partition, broker, HA, metrics |
| Cost/trade-offs | 5 | SQL/object/snapshot/fan-out |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
