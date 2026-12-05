# CS-034 — Design a Group Chat System

> **Content status:** Educational reference design. This case proposes a scalable group chat architecture and does not claim to describe a named product's proprietary implementation. Capacity, latency, and retention figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 34 in Category B: Communication & Collaboration. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-034 |
| System name | Group Chat System |
| Real-world reference | WhatsApp-like private groups, Slack-like workspaces, Discord communities, Teams, and gaming communities are product examples |
| Category | Communication & Collaboration |
| Category number | B |
| Case number | 34 |
| Difficulty | Intermediate |
| Short description | A real-time shared-conversation platform that manages membership, assigns per-group sequence numbers, persists and synchronizes messages, fans out delivery, tracks receipts, pushes notifications, and serves media. |
| Primary users | Group members, administrators, mobile/web clients, operators, moderation and trust teams |
| Key concepts | Membership, fan-out on write/read, hybrid fan-out, per-group sequencing, offline sync, acknowledgments, receipts, media, notifications |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-05 |

### Scope and assumptions

- The system supports private and moderated groups, text, attachments, replies, reactions, mentions, edit/delete policy, delivery/read state, and offline sync.
- A group is a shared conversation. Each active member has authorized access; removed members may retain copies already synchronized where policy permits.
- One message must have one immutable logical ID and a server-assigned per-group sequence.
- Online devices receive real-time events. Offline devices synchronize by sequence/cursor.
- Delivery means a device acknowledged receipt. Read means the conversation was opened and acknowledged.
- End-to-end encryption may prevent server-side search and moderation; transport TLS remains required.

---

## 01 — Story

A user creates a team group and invites several colleagues. The group service creates group metadata and membership records and publishes membership events. When a member sends a message, the client assigns a local ID, the server validates membership, assigns a monotonic group sequence, and stores the message durably.

A fan-out service distributes the message to online devices and persistent recipient inboxes. Offline members retrieve missing sequences after reconnecting. Delivery/read state is device-aware, while a compact per-user last-read sequence avoids one full receipt record per message-recipient pair.

### Actors

1. **Client:** Sends messages, attachments, replies/reactions, receipts, and sync cursors.
2. **API Gateway/load balancer:** Authenticates REST calls and distributes WebSocket traffic.
3. **WebSocket gateway:** Maintains real-time member-device sessions.
4. **Group/membership service:** Creates groups and applies admin/member/ban permissions.
5. **Message service:** Validates, deduplicates, sequences, persists, and publishes messages.
6. **Fan-out service:** Creates online/offline delivery work.
7. **Queue/workers:** Process durable fan-out and notification jobs.
8. **History/read service:** Returns cursor-paginated messages and last-read state.
9. **Media service/storage/CDN:** Stores attachments and serves authorized downloads.
10. **Push service:** Alerts offline or background devices.
11. **Redis:** Caches membership, hot sequences, cursors, and delivery state.
12. **Monitoring:** Tracks latency, backlog, ordering, delivery, and failure.

### Core user journey

1. Creator establishes a group and adds members.
2. Membership service persists roles and active status.
3. Sender creates a client message ID and sends content.
4. Backend validates membership and anti-abuse policy.
5. Server assigns a group sequence and persists the immutable message.
6. Outbox publishes a group message event.
7. Fan-out resolves active devices and offline/member sync needs.
8. Online devices receive ordered events and acknowledge delivery.
9. Client opens conversation and updates last-read sequence.
10. Offline devices synchronize missed sequences after reconnect.
11. Notification service alerts background/mentions/muted policy as appropriate.

### Problem boundaries

This case covers group membership, message sequencing, fan-out, persistence, receipts, sync, media, notifications, and scale. It does not implement a complete social graph, content moderation ML, specific E2EE protocol, or search engine.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Create groups and configure metadata/settings | Must |
| FR-02 | Add/remove/leave members according to roles | Must |
| FR-03 | Send text, media, replies, reactions, mentions | Must |
| FR-04 | Persist messages with stable IDs and group sequence | Must |
| FR-05 | Deliver online messages and queue offline catch-up | Must |
| FR-06 | Return cursor-paginated history | Must |
| FR-07 | Track accepted/delivered/read state | Must |
| FR-08 | Synchronize across devices and prevent duplicates | Must |
| FR-09 | Edit/delete own content according to policy | Should |
| FR-10 | Search group/member/message metadata | Should |
| FR-11 | Generate push notifications and mute/mention rules | Must |
| FR-12 | Upload, validate, scan, and serve attachments | Must |
| FR-13 | Support large groups with hybrid fan-out | Must |
| FR-14 | Emit audit and moderation events | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Online delivery latency | Illustrative p95 < 1 second within region |
| NFR-02 | Availability | 99.95% messaging API; connection tier degraded gracefully |
| NFR-03 | Ordering | Monotonic per-group sequence for stored messages |
| NFR-04 | Durability | Accepted messages survive service failure per RPO |
| NFR-05 | Reliability | At-least-once fan-out plus client deduplication |
| NFR-06 | Scale | Millions of groups and large-member groups |
| NFR-07 | Storage | Encrypted/separate media and message metadata |
| NFR-08 | Privacy | Membership and role authorization on all reads/writes |
| NFR-09 | Consistency | Eventual delivery state; eventual membership updates; strict sequence uniqueness |
| NFR-10 | Security | TLS, auth, authz, scanning, rate limiting, audit |

### Out of scope

Complete search/moderation engines, proprietary E2EE protocol details, voice/video calls, and private provider infrastructure.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Daily active users | 100 million |
| Group messages/day | 5 billion |
| Average members/group | 20 |
| Large-group share | 1% of groups |
| Average text payload | 1 KiB |
| Messages/second average | 57,870 |
| Peak/average factor | 5× |
| Peak messages/second | ~289,350 |
| Media share | 10% |
| Average media | 500 KiB |

For 5 billion messages/day:

- Average text delivery throughput: `5 billion / 86,400 ≈ 57,870` logical messages/second.
- 5× peak approximately 289,350 logical messages/second.
- 20-member average can generate 20 recipient deliveries; 10% large or active behavior raises fan-out further.
- 10% media × 500 KiB × 5 billion ≈ about 226 TiB/day before derivatives, retries, replicas, and retention.
- Metadata 1 KiB × 5 billion ≈ 4.66 TiB/day before indexes and replicas.

Large groups require membership snapshots and batched queues. Sending to every member independently is expensive and can exceed queue/database limits.

### Sizing questions

- Private versus public/community group size.
- Online/offline and active-member ratio.
- Read receipt granularity.
- Retention and deletion policy.
- Region residency and RPO/RTO.
- Text/media ratio and attachment limits.

---

## 04 — Naive Architecture

### Simplest viable design

One application server receives a group message, retrieves every member, opens a socket or HTTP call for each member, writes messages, and stores delivery rows.

**Components**
- Web/mobile client
- Application server
- Group membership DB
- Message DB
- WebSocket connections

**Flow**
1. Sender posts message.
2. Server reads all members.
3. Server writes message and one row per recipient.
4. Server pushes bytes to active sockets.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

This design shows basic group distribution but creates one synchronous fan-out, database row explosion, hot server/queue pressure, ordering ambiguity, and no bounded offline sync.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Fan-out explosion | Queue/write amplification | Hybrid fan-out and online filtering |
| Delivery row explosion | Storage/database cost | Last-read sequence and compact pending state |
| Duplicate sends | Message repeated | Client/message ID idempotency |
| Out-of-order events | Inconsistent chat view | Per-group server sequence |
| Worker crash | Delivery lost/duplicate | Ack, retry, outbox, DLQ |
| Offline member backlog | Sync delay | Persistent group inbox/cursor sync |
| Membership race | Removed member sees message | Membership snapshot/version check |
| Large hot group | Queue/database hot spot | Partition, batch, hybrid, regional workers |
| Read receipt explosion | Per-pair storage | Per-user last-read sequence |
| Media in database | Expensive metadata storage | Object storage/CDN and reference |
| Reconnect storm | Gateway/queue overload | Exponential reconnect and sync batch |
| Delete/edit ambiguity | Older cached copies differ | Versioned message/retraction event |
| Push storm | Notification abuse | Batching, mute, mention, dedup |
| Redis outage | Cache misses/hot state | Database fallback and degraded cache |

---

## 06 — Architecture Evolution

### V1 — Synchronous delivery

Sender request waits for each recipient. External and database latency block sender capacity.

### V2 — Store and durable queue

The message is persisted once and publication is queued through an outbox. Sender does not wait for recipient work.

### V3 — Membership snapshot and server sequence

The server validates membership and assigns a monotonically increasing group sequence. Concurrent senders use conditional writes/serialization.

### V4 — Fan-out strategy

Small active groups use fan-out on write. Large or dormant groups use fan-out on read or hybrid delivery.

### V5 — Delivery/read state and sync

Online devices receive real-time events. Offline devices catch up by cursor; per-user last-read sequence replaces a full receipt matrix.

### V6 — Media, push, and regional scale

Attachments use object storage/CDN. Push is independent. Regions, partitions, and workers isolate large hot groups.

### Proposed evolved architecture

1. Client authenticates and sends message over WebSocket/HTTP.
2. Gateway validates device/session and routes to message service.
3. Message service validates membership and idempotency.
4. Sequencer atomically assigns the next group sequence.
5. Message/outbox is stored durably.
6. Publisher emits group event to queue.
7. Fan-out service loads membership or active snapshot.
8. Online device tasks push real-time events.
9. Offline/pending tasks update a durable inbox or cursor state.
10. Read service advances last-read sequence.
11. Push service sends privacy-bounded notification to offline devices.
12. Media service serves attachment references independently.

### Fan-out strategies

**Fan-out on write**
- Store one logical message and create delivery tasks for recipients.
- Strong for small/medium active groups and low-latency reads.
- Cost: member×message write/task amplification.

**Fan-out on read**
- Store one group message.
- Recipients sync/open and retrieve it by sequence/cursor.
- Strong for very large or dormant groups.
- Cost: read-time query and potentially high reconnect cost.

**Hybrid fan-out**
- Maintain small recipient inboxes or active-device push for hot groups.
- Store conversation-level message and sync cursor for large/dormant groups.
- Batch delivery, filter online devices, and keep a compact pending state.

### Ordering

Assign sequence `S` inside a group. Concurrent writes must use conditional/serialized sequence allocation. Clients sort by `(group_id, sequence)` and use `message_id` only for deduplication. User timestamps are hints, not global ordering.

If sequence allocation and message commit are separated, use a transaction/actor/outbox or a conditional sequence reservation with commit verification and gap reconciliation.

### Database model

| Table | Key fields |
|---|---|
| users | user_id, username, profile_image, created_at |
| groups | group_id, name, created_by, description, settings, created_at |
| group_members | membership_id, group_id, user_id, role, status, joined_at, left_at |
| messages | message_id, group_id, sender_id, sequence_number, type, content/ref, created_at, edited_at, deleted_at |
| message_delivery | delivery_id, message_id, recipient_device_id, status, delivered_at |
| group_read_state | group_id, user_id, last_read_sequence, updated_at |
| media | media_id, uploader_id, storage_reference, type, size, status |

Primary uniqueness:

- Unique `(group_id, sequence_number)` for messages.
- Unique `(group_id, message_id)`/stable global message ID.
- Unique `(group_id, user_id)` for active membership.
- Unique `(group_id, user_id)` for last-read state.

Index `(group_id, sequence_number DESC)` for history and `(recipient_id, pending_sequence)` for offline inbox.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes API and WebSocket traffic |
| TBD | API Gateway | Auth, REST, rate limits, routing |
| TBD | WebSocket Gateway | Real-time connection/session |
| TBD | Group Management | Group metadata/settings |
| TBD | Membership Service | Membership/role/ban validation |
| TBD | Message Service | Validate/deduplicate/persist/publish |
| TBD | Sequencing Service | Group sequence uniqueness |
| TBD | Outbox/Queue | Durable event publication |
| TBD | Fan-out Service | Write/read/hybrid delivery tasks |
| TBD | Delivery/Sync Service | Online push/offline cursor sync |
| TBD | Read Receipt Service | Last-read and status |
| TBD | History Service | Cursor pagination |
| TBD | Media Service | Upload authorization/metadata |
| TBD | Object Storage/CDN | Attachment bytes |
| TBD | Push Service | Offline/mention/mute notifications |
| TBD | Redis | Membership, sequences, cursor, hot state |
| TBD | Monitoring/Audit | Metrics, logs, moderation, failures |

### Interactions

- Client → gateway → auth/membership → message service.
- Message service → DB/outbox → queue.
- Queue → fan-out → online gateway/offline inbox/push.
- History/read/receiver → message DB/Redis.
- Media client → media API → object storage/CDN.

---

## 08 — Data Flow

### Flow A: Send

1. Client generates message ID and sends it.
2. API/WebSocket gateway authenticates device.
3. Message service checks membership/role/policy.
4. Sequencer assigns monotonic group sequence.
5. Message and outbox event persist in one transaction or durable workflow.
6. Event publisher publishes once or repeatedly; consumer deduplicates.
7. Fan-out creates online/offline work.
8. Sender receives accepted acknowledgment.

### Flow B: Receive

1. Online gateway locates recipient device sockets.
2. Fan-out sends ordered event.
3. Device acknowledges accepted/delivered.
4. Message service records compact receipt/state.
5. Offline recipients remain pending or use pull sync.

### Flow C: Reply/reaction/edit/delete

Replies reference a message ID and preserve sequence of the new envelope. Reactions/edit/delete are versioned events. A recipient sees the effective state through event version plus base message record.

### Flow D: Offline sync

1. User reconnects and sends group cursor/last sequence.
2. History service loads missing messages.
3. Messages are ordered and paginated.
4. Device updates cursor after application/process ack.
5. Duplicate message IDs are ignored.

### Example envelope

```json
{
  "message_id": "msg_01J...",
  "group_id": "grp_01J...",
  "sender_id": "usr_01J...",
  "sequence": 8421,
  "type": "TEXT",
  "content": "Meeting moved to 3 PM",
  "reply_to": null,
  "created_at": "2026-12-05T13:30:00Z",
  "idempotency_key": "client-key"
}
```

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| WebSocket crash | Socket close/session lease | Reconnect, sync cursor |
| Duplicate submission | Client/message ID | Idempotent persist/return original |
| Queue failure | Publish/lag/consumer error | Outbox replay, retry/DLQ |
| Worker crash | Visibility timeout | At-least-once retry/dedup |
| Database outage | Transaction error | Replicas/failover; do not accept unsafe write |
| Redis outage | Cache health/error | Membership/history DB fallback |
| Out-of-order event | Sequence gap | Buffer and reconcile; replay missing |
| Offline member backlog | Inbox/cursor age | Scale sync/fan-out, bounded batch |
| Reconnect storm | RPS/queue/socket | Backoff, batch sync, gateway capacity |
| Media upload failure | Object status | Resume/scoped retry |
| Delivery ack loss | Missing state | Query/sync sequence; sender status stays pending |
| Large group hot spot | Queue/DB latency | Partition/batch/hybrid |

---

## 10 — Scaling

- Partition messages by group and queue work by group hash.
- Scale online gateway, fan-out, sync, and push workers independently.
- Use Redis for membership/sequence/hot group cache.
- Shard message DB by group or time/group composite.
- Use hybrid fan-out: push active devices and store compact pending state.
- Batch notification and history operations.
- Use cursor pagination rather than offset pagination.
- Apply per-group/per-user/per-tenant rate limits and backpressure.

Very large groups should avoid a database receipt row per message/member. Use last-read sequence, compact digest, or bounded per-member status.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| Fan-out write | Fast recipient access | Storage/task amplification |
| Fan-out read | Lower write cost | Read/reconnect cost |
| Hybrid | Adaptive balance | Complexity |
| Strong global order | Simple mental model | Expensive and unnecessary |
| Per-group sequence | Correct local order | Cross-group no global order |
| Full read receipts | Precise status | Large matrix |
| Last-read sequence | Efficient | Less device-specific detail |
| E2EE | Strong privacy | Server search/moderation limits |
| TLS only | Search/moderation | Service sees plaintext |

---

## 12 — Cost

### Cost categories

WebSocket/gateway compute, queue requests, database writes/reads/storage, Redis, object storage/CDN, push, logs/traces, replication, and regional networking.

### Estimation worksheet

Let `M` = logical messages/day, `A` = average recipients, `R` = retry/duplicate factor, `Media` = media GiB/day.

`delivery_tasks/day ≈ M × A × R`

`text_metadata/day ≈ M × message_metadata_size`

`media_monthly_cost = Media × 30 × storage_rate + CDN_egress`

Queue, database, fan-out, push, and storage costs must be estimated separately.

---

## 13 — Security

- Authenticate devices and authorize every group join/read/write.
- Enforce role-based admin/member permissions.
- Use TLS for client and inter-service traffic.
- Use end-to-end encryption only if the design accepts search/moderation/key implications.
- Apply secure media upload/grants and malware scanning.
- Rate-limit send, join, invite, mention, history, and sync operations.
- Prevent removed members from future writes and protected reads.
- Audit membership, role, delete/edit, and moderation events.
- Encrypt media at rest and redact payload/signing credentials from logs.
- Isolate tenant/group data and archive according to policy.

---

## 14 — Observability

### Metrics

Messages sent/accepted/delivered/read, p50/p95/p99 delivery latency, active WebSockets, queue depth/lag, retries/DLQ, database latency, sync lag, push success, media upload/download failure, group hot spots, membership error, and failed deliveries.

### Logs/traces

Use message/group/device/tenant trace IDs. Redact plaintext when E2EE/policy requires. Trace send, sequence, outbox, fan-out, receipt, sync, push, and media operations.

### Alerts

- Queue oldest age and DLQ growth.
- Per-group hot-spot or delivery failure.
- Out-of-order/gap spike.
- Database/storage/CDN/Redis failure.
- Sync lag or reconnect storm.
- Push and media failure.

---

## 15 — Simulation

### Learning objective

Demonstrate message sequencing, fan-out write/read/hybrid, offline sync, read state, media, group membership, queue failures, hot groups, and reconnect storms.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| messages_per_second | Messages/s | Slider | 30000 | 1 | 1000000 |
| average_group_size | Average members | Slider | 20 | 2 | 100000 |
| online_member_ratio | Online ratio | Slider | 0.70 | 0 | 1 |
| fanout_mode | Fan-out mode | Select | hybrid | write / read / hybrid |
| retry_attempts | Retry attempts | Stepper | 5 | 0 | 20 |
| queue_workers | Queue workers | Slider | 5000 | 1 | 100000 |
| media_share | Media share | Slider | 0.10 | 0 | 1 |
| reconnect_share | Reconnect share | Slider | 0.05 | 0 | 1 |
| offline_backlog | Offline backlog size | Slider | 100 | 0 | 100000 |

### Required scenarios

1. Send and deliver in a 20-member group.
2. Concurrent senders and per-group sequence gaps.
3. Compare fan-out write/read/hybrid.
4. Offline sync by cursor.
5. Last-read sequence and duplicate ack.
6. Removed member attempts history/send.
7. Worker crash and retry.
8. Queue/DLQ outage.
9. Media upload and delivery.
10. Large 1-million-member group.
11. Reconnect storm.
12. Redis/DB failure.

### Acceptance checks

- `(group_id, sequence)` is unique and monotonic.
- Duplicate client message ID returns original logical message.
- Offline users sync without duplicates.
- Removed member cannot read future messages.
- Large groups do not create a receipt row for every member per message.
- Push is independent of message persistence.

---

## 16 — Design Challenge

Design a group chat platform for 100 million daily active users with active, medium, and million-member groups.

**Requirements**
- Membership/admin lifecycle.
- Per-group sequence and duplicate protection.
- Hybrid fan-out.
- Online/offline and read/receipt status.
- Cursor sync and media.
- Push and retry.
- Security and privacy.
- Large-group partition, cache, and cost.

**Learner deliverables**
1. Requirements and scale.
2. Architecture/data flows.
3. Membership/state model.
4. Sequencing and dedup.
5. Fan-out choices.
6. Database/partition/index plan.
7. Sync/media/push design.
8. Failure/observability/recovery.
9. Security.
10. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | How is a group message sent? | Auth, membership, sequence, persist, publish |
| Q02 | Beginner | Sent vs delivered vs read? | Persist, device receipt, conversation opened |
| Q03 | Intermediate | Why is fan-out on write costly? | Per-recipient tasks and storage |
| Q04 | Intermediate | How does fan-out on read work? | Store once and sync on cursor |
| Q05 | Intermediate | How are concurrent messages ordered? | Server per-group sequence |
| Q06 | Intermediate | How are offline users handled? | Durable inbox/history and cursor sync |
| Q07 | Advanced | How are duplicates prevented? | Message ID/idempotency and sequence |
| Q08 | Advanced | How do large groups scale? | Hybrid, batch, partition, online filter |
| Q09 | Advanced | Why avoid per-recipient read rows? | Cost; use last-read sequence |
| Q10 | Advanced | How does membership removal affect access? | Versioned membership and authorization |
| Q11 | Advanced | How does E2EE affect search? | Server sees no plaintext unless metadata/secure index |
| Q12 | Advanced | How does worker crash recover? | Visibility timeout/ack/retry/DLQ |
| Q13 | Advanced | How are edit/delete handled? | Versioned events and effective state |
| Q14 | Advanced | How is media separated? | Object storage/CDN and signed references |
| Q15 | Advanced | How does a reconnect storm recover? | Backoff, batch sync, gateway capacity |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements and scale | 10 | Members, messages, media, offline |
| Architecture/data flow | 15 | Group, queue, fan-out, sync |
| Ordering/deduplication | 15 | Per-group sequence and idempotency |
| Fan-out/scalability | 20 | Write/read/hybrid and large groups |
| Storage/receipts | 15 | Schema, partition, last-read |
| Security/privacy | 10 | Membership, media, encryption |
| Reliability/observability | 10 | DLQ, metrics, recovery |
| Cost/trade-offs | 5 | Queue, storage, CDN |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
