# CS-036 — Design Collaborative Document Editing

> **Content status:** Educational reference design. This case proposes a Google Docs-like collaborative editing architecture and does not claim to describe a named product's private implementation. Workload, latency, and retention figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 36 in Category B: Communication & Collaboration. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-036 |
| System name | Collaborative Document Editing |
| Real-world reference | Google Docs, Notion, online code editors, and collaborative whiteboard tools are product examples, not asserted architectures |
| Category | Communication & Collaboration |
| Category number | B |
| Case number | 36 |
| Difficulty | Intermediate |
| Short description | A distributed editing system that keeps a shared document synchronized across simultaneous users, resolves concurrent edits, persists snapshots and operations, tracks presence/cursors, supports offline changes, comments, permissions, and version history. |
| Primary users | Document authors/editors/viewers/commenters, administrators, operators |
| Key concepts | OT or CRDT, WebSocket rooms, document sequence, snapshots, operation log, offline merge, presence, permissions, acknowledgments |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-05 |

### Scope and assumptions

- The system supports rich text/structured document edits, comments, suggestions, sharing, version history, cursors/selections, and offline editing.
- The collaboration engine is authoritative for conflict resolution; a cache/database is not independently used to merge concurrent edits.
- Server-assigned document revisions establish a linear history for persistence and synchronization.
- Presence/cursor state is ephemeral and eventually consistent. Document content requires durable, acknowledged persistence.
- The design chooses a server-authoritative CRDT or OT service only if it can preserve transformation invariants, ordering, and access control. This case recommends a centrally coordinated CRDT/operation engine because it simplifies exact history and offline merge design.

---

## 01 — Story

A team opens a document and makes changes simultaneously. Each client updates a local representation immediately, sends an operation or CRDT update, and waits for an acknowledged server revision. The collaboration service validates document permission and operation shape, assigns or merges a revision, persists/queues it, and broadcasts the resulting update to the room.

If two users insert text at the same position, the system must deterministically merge them without losing either insertion. If a client disconnects, it retains local operations and a base revision, reconnects, and replays or merges them against the server state.

### Actors

1. **Web/mobile client:** Maintains local document state, sends operations/updates, renders cursors/comments, and stores an offline queue.
2. **API Gateway/load balancer:** Authenticates REST and routes WebSocket connections.
3. **Authentication/access service:** Validates identity and document permissions.
4. **Document service:** Creates metadata, permissions, snapshots, versions, comments, and access checks.
5. **Collaboration service:** Owns revision and conflict-resolution logic.
6. **Synchronization service:** Reconciles missing revisions and snapshots.
7. **Realtime gateway:** Maintains document rooms and broadcasts updates.
8. **Presence service:** Tracks cursors, selections, and active collaborators.
9. **Broker/cache:** Isolates hot updates and distributes room events.
10. **Database/object storage:** Stores document metadata, operations, snapshots, versions, comments, and attachments.
11. **Monitoring:** Measures update latency, persistence, reconnect, and conflict outcomes.

### Core user journey

1. User opens a document.
2. Client authenticates and API gateway checks document permission.
3. Client loads snapshot plus operation tail or CRDT state.
4. Client joins a document room over WebSocket.
5. User edits locally and creates an operation/CRDT update.
6. Client sends update with base revision/idempotency key.
7. Collaboration service validates membership/operation and resolves conflict.
8. Service assigns an acknowledged revision and persists it.
9. Gateway broadcasts transformed/merged update to room members.
10. Clients apply update and update their cursors, presence, or comments.
11. Snapshot/auto-save worker persists compact state and version data.

### Problem boundaries

This case covers editing semantics, realtime synchronization, persistence, access, presence, comments, versions, offline recovery, scaling, and failure. It does not implement a rich-text parser, office binary format converter, search engine, or an entire editor UI.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Create, rename, delete, and retrieve documents | Must |
| FR-02 | Share documents with viewer/commenter/editor roles | Must |
| FR-03 | Synchronize simultaneous edits in near real time | Must |
| FR-04 | Represent text/formatting operations or CRDT updates | Must |
| FR-05 | Show collaborator cursors/selections/presence | Should |
| FR-06 | Deduplicate and acknowledge updates | Must |
| FR-07 | Auto-save and periodic snapshot changes | Must |
| FR-08 | Preserve version history and restore previous versions | Must |
| FR-09 | Support comments, replies, mentions, and suggestions | Should |
| FR-10 | Continue editing and queue updates offline | Must |
| FR-11 | Merge/reconcile offline updates after reconnection | Must |
| FR-12 | Recover missing updates and stale client state | Must |
| FR-13 | Audit document sharing/edit/delete activity | Must |
| FR-14 | Enforce content and operation size/rate limits | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Realtime update latency | Illustrative p95 < 150 ms inside region for in-room delivery |
| NFR-02 | Availability | 99.95% for document open/edit APIs |
| NFR-03 | Strong consistency | Revision and operation ordering for one active document |
| NFR-04 | Eventual consistency | Presence/cursor and analytics, not document content |
| NFR-05 | Durability | Accepted revisions survive node failure per RPO |
| NFR-06 | Scalability | Scale WebSockets, collaboration partitions, snapshots, and storage independently |
| NFR-07 | Bandwidth | Send operations/deltas, not the full document on each edit |
| NFR-08 | Security | Document and operation authorization plus room isolation |
| NFR-09 | Conflict safety | No lost update under tested concurrent editing |
| NFR-10 | Recovery | Reconnect can restore state from snapshot and revision tail |

### Out of scope

Binary office import/export, full-text search, media transcoding, presentation systems, proprietary document formats, or private named-product architecture.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 100 million |
| Daily active users | 20 million |
| Concurrent editing sessions | 2 million |
| Documents created/day | 2 million |
| Average document size | 100 KiB |
| Large document share | 1% |
| Edits/active user/hour | 30 |
| Average operation size | 400 bytes |
| Average active editors/document | 3 |
| Concurrent WebSocket connections | 5 million |
| Snapshot interval | 100 revisions or 5 minutes |

Average edit events:

- `20 million × 30 / 3,600 ≈ 166,667` edits/second for active editing-hour traffic.
- A 5× burst gives approximately `833,335` operation events/second.
- 400-byte operations × 166,667 ≈ 66.7 MB/seconds `≈ 533 Mbit/s` average logical operation payload, before acknowledgments, presence, fan-out, and protocol overhead.
- 2 million documents × 100 KiB ≈ 190.7 GiB/day as a simple initial-state volume, before versions, snapshots, replicas, and large documents.

Snapshot frequency should balance recovery cost and storage. A snapshot every 100 revisions or 5 minutes creates a rebuild point while the operation tail remains queryable.

### Sizing questions

- How many active editors versus viewers per document?
- Text/formatting/media operation ratio?
- Snapshot and version retention?
- Regional editing and cross-region latency?
- Maximum document size and operation count?
- Are comments separate from document operations?
- How strong must last-sequence acknowledgement be?

---

## 04 — Naive Architecture

### Simplest viable design

The client loads one document row, sends the entire document after each edit, and overwrites the database.

**Components**
- Web client
- Application server
- Document database

**Flow**
1. Client downloads document.
2. Every edit replaces the stored document.
3. Other clients poll for document changes.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

This design explains state loading but loses concurrent updates, transfers too much bandwidth, cannot order edits, has poor acknowledgment semantics, and has no reliable offline merge or cursor/presence state.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Last-writer-wins overwrite | Concurrent edits lost | Revision-aware operation/CRDT merge |
| Full-document update | High network/storage cost | Incremental operation/delta |
| No operation ordering | Out-of-order document corruption | Per-document revision/sequence |
| Duplicate update | Document repeat/extra position | Idempotency key + revision |
| Offline stale base | Local merge conflict | Snapshot/base revision and replay/merge |
| Permission race | Unauthorized edit | Server authorization every update |
| Room fan-out overload | WebSocket broker hot spot | Partition by document and batch presence |
| Single collaboration host | Hot document failure | Stateless server behind document partition/lease |
| Snapshot gap | Slow document restore/rebuild | Snapshot tail and compaction policy |
| Operation log too large | Storage/replay cost | Snapshot + bounded tail |
| Persistence failure | Ack would lie | Do not ack revision until durable/lease policy |
| Lost ack | Client retries update | Stable operation ID |
| Cursor update storm | Noise/network cost | Throttle/expire presence |
| Large rich document | Parsing/serialization cost | Chunk/structured operation and limits |
| Broker outage | Realtime stale but persistence continues | Sequence/reconnect resync |

---

## 06 — Architecture Evolution

### V1 — Full-document overwrite

The server stores/replaces the entire document. The design is easy but unsafe and bandwidth-heavy.

### V2 — Incremental operations and acknowledgments

The client sends operation type, position/range, payload, base revision, and idempotency key. The server assigns a revision and broadcasts one result.

### V3 — Server-authoritative collaboration engine

The document is owned by a partitioned collaboration service/actor. OT or CRDT logic is executed serially per document. Persistence reads and writes use server state.

### V4 — Snapshots and operation tail

The client loads the latest snapshot and bounded operation tail. Older operations are compacted into snapshots and versions.

### V5 — Offline queue and reconnection

The client stores local operations/CRDT updates and base state. It reconnects, receives state, and reconciles without duplicate application.

### V6 — Regional scale and presence isolation

Document rooms, collaboration workers, and storage scale independently. Ephemeral presence stays in Redis/broker and does not become an operation log.

### Proposed evolved architecture

1. Client authenticates and obtains document permission.
2. Document service returns metadata, latest snapshot, revision, and room capability.
3. Client joins a document-specific WebSocket room.
4. Collaboration service validates document/operation and processes it under a server/partition sequence.
5. Update is persisted transactionally or through outbox as required.
6. Broker announces revision to room and regional subscribers.
7. Clients apply acknowledged update and cursor/presence changes.
8. Snapshot service periodically compacts operation history.
9. Sync service restores a stale client from snapshot plus missing revisions.
10. Version service creates named/periodic snapshots for restore.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes API and WebSocket traffic |
| TBD | Web/Mobile Client | Local state, operations/CRDT, offline queue, presence |
| TBD | API Gateway | Authentication, REST routing, rate limits |
| TBD | Authentication/Authorization | Identity and document role checks |
| TBD | Document Service | Metadata, permissions, comments, versions |
| TBD | Collaboration Service | Validate, sequence, transform/merge, ack |
| TBD | Synchronization Service | Snapshot and missing-revision reconciliation |
| TBD | Realtime Gateway | WebSocket room and broadcast |
| TBD | Presence Service | Cursors, selections, active collaborators |
| TBD | Auto-save Worker | Debounced snapshot/persistence |
| TBD | Message Broker | Room events, operation/outbox publication |
| TBD | Redis/Cache | Hot state, room membership, presence, leases |
| TBD | Document Database | Operations, snapshots, versions, metadata |
| TBD | Object Storage | Large snapshot/export/media storage |
| TBD | Notification Service | Share/comment/version notifications |
| TBD | Monitoring/Audit | Latency, failures, permissions, document activity |

### Component interactions

- Client → API gateway → authentication/document service.
- Client ↔ realtime gateway → collaboration service.
- Collaboration service → document DB/outbox/cache.
- Broker → realtime gateways in region/document partition.
- Presence service → Redis/broker, not durable operation log.
- Auto-save/version worker → snapshot/DB/object storage.
- Sync service → snapshot + operation tail → stale client.

---

## 08 — Data Flow

### Flow A: Open and join

1. Client opens document.
2. API validates viewer/editor/commenter role.
3. Document service returns metadata and latest snapshot/region.
4. Sync service returns snapshot revision and bounded operation tail.
5. Client joins room with current revision.
6. Realtime gateway registers authorized WebSocket.
7. Collaboration/presence state adds active session.

### Flow B: Edit

1. Client applies edit locally.
2. Client creates update with operation ID, base revision, document ID, and operation payload.
3. Realtime gateway sends update to collaboration service.
4. Collaboration service checks permission and idempotency.
5. It transforms/merges update under the document's server sequence.
6. It assigns acknowledged revision and persists event/state.
7. Broker broadcasts revision update to room.
8. Other clients apply update and update local cursor/base revision.
9. Sender receives ack or retry instruction.

### Flow C: Persistence

1. Collaboration service may use outbox/transaction to persist revision and operation.
2. Snapshot worker periodically writes snapshot at revision `R`.
3. Older operations beyond compaction threshold become recoverable only through snapshot/version policy.
4. Storage failure prevents false success ack and keeps update retryable.

### Flow D: Reconnect

1. Client reconnects with last acknowledged revision and local pending updates.
2. Sync service loads latest snapshot and revisions after base revision.
3. Client applies server operations and merges its offline update queue.
4. Duplicate IDs are ignored.
5. If state is too stale, client reloads snapshot and replay/merge policy restarts.

### Flow E: Presence and comments

Presence/cursor updates are ephemeral events. Comments are durable operations/API records and may reference a document position/revision. Comment changes do not rewrite document content.

### REST examples

**Create**

`POST /api/v1/documents`

```json
{"title":"Design review","folder_id":"fld_01J"}
```

**Fetch**

`GET /api/v1/documents/{documentId}?include=snapshot,collaboration`

**Share**

`POST /api/v1/documents/{documentId}/share`

```json
{"principal_id":"usr_01J","role":"EDITOR"}
```

**Restore**

`POST /api/v1/documents/{documentId}/versions/{versionId}:restore`

**Comment**

`POST /api/v1/documents/{documentId}/comments`

```json
{"anchor":{"start":120,"end":140},"body":"Please clarify this section"}
```

Status codes include `200/201/202/400/401/403/404/409/429/503`.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| WebSocket server crash | Socket close/lease | Reconnect to room and resync revision |
| Collaboration service failure | Health/partition error | Route document to another worker; replay outbox |
| Broker outage | Publish/lag error | Persistence continues; reconnect resync; buffer/digest |
| Database outage | Transaction error | Reject/hold ack, retry, region failover |
| Network interruption | Heartbeat/retry | Local queue and offline merge |
| Duplicate update | Stable operation ID | Idempotent no-op |
| Out-of-order update | Missing base revision | Buffer or reload snapshot |
| Lost ack | Client timeout | Retry same operation ID |
| Client crash | Reconnect/local durable queue | Resume from local state/cursor |
| Partial sync | Revision gap/hash mismatch | Snapshot reload and resync |
| Snapshot failure | Snapshot worker health | Retain operation tail/retry |
| Concurrent reconnections | Duplicate room join | Idempotent session registry |
| Permission revoked | Authz/policy update | Remove room and reject future updates |

---

## 10 — Scaling

- Partition collaboration actors/rooms by `document_id`.
- Run multiple stateless gateways; route document updates to the document owner/partition.
- Use WebSocket sticky routing only for the connection, not document authority.
- Cache hot snapshots/membership/presence with TTL.
- Batch presence and cursor updates.
- Compress operation payload and fan-out.
- Snapshot frequently for very hot/large documents.
- Compact operation tails after snapshot verification.
- Partition databases by document or tenant.
- Regional deploy documents with replication/failover based on residency and RPO.

A document with thousands of viewers should isolate presence and broadcast; only a bounded editor set affects operation processing.

---

## 11 — Trade-offs

### OT vs CRDT

| Dimension | OT | CRDT |
|---|---|---|
| Core model | Transform operation against concurrent operations | Merge distributed state with commutative rules |
| Ordering | Server/central transform authority required | Logical identifiers and merge determinism |
| Offline | Merge after server reconciliation | Local state can merge after reconnect |
| Complexity | Operation transform correctness and ordering | Metadata, tombstones, and document structure |
| Scale | Hot document actor plus replay | Replica-friendly but metadata-heavy |
| Suitable use | Central server-authoritative rich text | Peer/offline-first and distributed state |

**OT example:** A at base 0 inserts "Hello"; B concurrently inserts "World" at position 0. OT transforms B against A or vice versa, producing deterministic `HelloWorld` or `WorldHello` according to server tie-break rules.

**CRDT example:** Both operations receive unique identifiers/positions. A merge function inserts both items in a deterministic tree/order, producing `HelloWorld` or `WorldHello` according to the CRDT tie-break while retaining both.

Neither approach tolerates arbitrary server bugs or permission failures. OT is a reasonable choice only with a central server, ordered revisions, and transformed acknowledgments. CRDT is better when offline replicas and deterministic merge are first-class, but rich text metadata and large document storage can grow significantly.

**Selected approach:** A server-authoritative collaboration engine using CRDTs or an audited OT implementation behind a single document revision actor. For this teaching case, CRDTs provide a clear offline merge model; a chosen rich-text framework should be tested for formatting/position semantics and snapshot compaction.

### Other trade-offs

- WebSocket vs polling: WebSocket has lower latency; polling is simpler but inefficient.
- SQL vs NoSQL: SQL for permissions/snapshot/version integrity; NoSQL/object storage for operation tail/snapshots at measured scale.
- Snapshot frequency vs storage cost.
- Immediate persist vs batch: immediate ack is safer but higher write cost.
- Central collaboration actor vs distributed merge.

---

## 12 — Cost

### Cost categories

WebSocket gateway compute, broker, Redis, collaboration workers, database reads/writes, snapshots/object storage, CDN/object egress, logs/traces, and regional replication.

### Estimation worksheet

Let:

- `E` = edits/second
- `O` = average operation bytes
- `U` = average active editors/document
- `D` = documents created/day
- `S` = average snapshot bytes

`operation_ingress_Bps = E × O`

`room_fanout_Bps = E × average_viewers_per_document × O`

`daily_document_initial_bytes = D × average_document_size`

`snapshot_storage/day ≈ snapshots/day × S × replication_factor`

Operation volume, viewer fan-out, snapshots, and replicas must be costed separately.

---

## 13 — Security

- Authenticate REST/WebSocket identity.
- Authorize open, edit, comment, share, and restore operations.
- Check permission on every update, not only room join.
- Validate operation type/ranges/payload/size/base revision.
- Encrypt transport with TLS/WSS and storage with provider encryption.
- Validate sharing links, expiring grants, and cross-tenant access.
- Rate-limit updates, joins, comments, and reconnect.
- Redact document content from routine logs.
- Audit share, permission, restore, delete, and export.
- Isolate room IDs and prevent cross-document subscription.
- Protect snapshot/export and object storage with least-privilege access.

---

## 14 — Observability

### Metrics

Active WebSocket connections, editing sessions, update RPS, p50/p95/p99 sync latency, conflict resolution latency, failed updates, duplicate updates, missing-revision resync, persistence latency, reconnect rate, broker lag, DB latency, snapshot duration/failures, and hot-document worker utilization.

### Logs/traces

Propagate document/session/update/trace IDs. Do not log full document content or user secrets. Trace join, operation, transform/merge, persist, broadcast, ack, snapshot, and restore. Add document-size/operation-type labels without body data.

### Alerts

- Ack/persistence success falls below target.
- Broker lag or room fan-out backlog.
- Out-of-order/missing revision spike.
- Snapshot failure or operation-tail growth.
- Reconnect storm.
- Unauthorized join/update spike.
- Hot document CPU/memory or database saturation.

---

## 15 — Simulation

### Learning objective

Demonstrate concurrent edits, OT/CRDT merge, offline reconciliation, snapshots, reconnect, persistence failure, hot documents, cursors, and acknowledgement.

### Controls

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

### Required scenarios

1. Two simultaneous insertions at position zero.
2. Concurrent insert/delete on adjacent text.
3. Offline user edits and reconnects with server changes.
4. Duplicate update retry.
5. Missing revision resync.
6. Persistence failure and lost ack.
7. Snapshot at 100 revisions.
8. Broker outage and room resync.
9. Permission revoked during active session.
10. Thousands of viewers and limited editors.
11. Large document operation.
12. Cursor/presence update storm.

### Acceptance checks

- Concurrent insert operations do not lose text.
- Revision sequence is monotonic and acknowledged.
- Duplicate operations have no duplicate effect.
- Offline merge converges on the same document state.
- Persistence failure prevents false ack.
- Snapshot plus tail restores the latest state.
- Presence update loss does not corrupt document content.

---

## 16 — Design Challenge

Build a Google Docs-like collaborative editor for 20 million daily active users, with a small-to-large editor/viewer population per document.

**Requirements**
- Permission-checked WebSocket room.
- Incremental operations/deltas.
- Server-authoritative conflict resolution.
- Durable revision/outbox and snapshot tail.
- Offline queue and reconnection merge.
- Cursors/presence/comments/versions.
- Hot-document and regional scaling.
- Failure/recovery/observability.
- OT/CRDT and storage trade-off justification.

**Learner deliverables**
1. Requirements and scale assumptions.
2. Architecture and collaboration sequence.
3. OT/CRDT resolution with examples.
4. Snapshot/operation persistence model.
5. WebSocket protocol.
6. Offline merge and stale resync.
7. Security/permission and failure plan.
8. Cost and observable metrics.
9. Simulation with measurable acceptance checks.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Why replace full document each edit? | Incremental delta is lower bandwidth and safer |
| Q02 | Beginner | What is a document revision? | Ordered acknowledged server state |
| Q03 | Intermediate | How do OT and CRDT differ? | Transform central operations vs merge distributed state |
| Q04 | Intermediate | How are duplicate edits prevented? | Stable operation ID and revision/base/idempotency |
| Q05 | Intermediate | How do offline edits merge? | CRDT merge or OT replay against snapshot/revision |
| Q06 | Intermediate | How are stale clients recovered? | Snapshot plus missing revision tail |
| Q07 | Advanced | How does a hot document scale? | Document partition/actor, broker, cache, presence separation |
| Q08 | Advanced | When may a revision be acknowledged? | Durable/accepted state according to persistence policy |
| Q09 | Advanced | How are simultaneous insert/delete resolved? | Tie-break and transform/CRDT position semantics |
| Q10 | Advanced | How are snapshots different from versions? | Snapshot is recovery state; version is user/restorable point |
| Q11 | Advanced | How is permission revoked mid-edit? | Remove room/authz and reject future operations |
| Q12 | Advanced | How is cursor data stored? | Ephemeral Redis/broker TTL, not operation log |
| Q13 | Advanced | How are broker outages handled? | Persisted revisions remain; reconnect resync |
| Q14 | Advanced | How is operation log compacted? | Snapshot, verified tail, retention policy |
| Q15 | Advanced | Which approach is selected and why? | Server-authoritative collaboration/CRDT or audited OT with ordered actor |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements and scale | 10 | Users, sessions, edits, storage |
| Architecture/data flow | 15 | Client, gateway, collaboration, storage |
| OT/CRDT correctness | 20 | Conflict example, ordering, offline merge |
| Persistence/sync | 15 | Snapshot, revision, tail, ack |
| WebSocket/presence | 10 | Room, heartbeat, cursor, reconnect |
| Scalability/failure | 15 | Partition, broker, hot document, HA |
| Security/observability | 10 | RBAC, audit, metrics |
| Cost/trade-offs | 5 | Snapshot, OT/CRDT, SQL/object |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
