# CS-025 — Design Discord

> **Content status:** Educational reference design. This document proposes a scalable, highly available real-time communication and community collaboration platform inspired by Discord, supporting text messaging, voice channels, video communication and presence management; it does not claim to describe Discord's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 25 in Category B: Communication & Collaboration. The required structure follows the 18-section case-study template.

## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-025 |
| System name | Discord |
| Real-world reference | Discord (reference product, not an asserted architecture source) |
| Category | Communication & Collaboration |
| Category number | B |
| Case number | 25 |
| Difficulty | Advanced |
| Short description | Community text, voice and video collaboration |
| Primary users | Members, moderators, administrators, bot developers |
| Key concepts | WebSocket, guild routing, fan-out, SFU, WebRTC, permissions, sharding |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-10 |

### Scope and assumptions
Proposed educational architecture, not Discord's private infrastructure. Includes guilds, text channels, DMs, voice/video rooms, presence, attachments, search and moderation. Excludes billing and game streaming optimization. All capacity and latency targets are illustrative.

## 01 — Story
A gaming community creates a guild (a community space), organizes channels by topic, and grants roles to members. A member posts a message, joins a voice room and reconnects after losing internet. A moderator removes abusive content. Text history is durable; live media is transient. A selective forwarding unit (SFU) forwards media streams without requiring every participant to upload a separate stream to every other participant.


### Actors

- **Member:** Joins communities, reads channels, sends messages and participates in calls.
- **Moderator:** Reviews reports and applies community rules within delegated permissions.
- **Administrator:** Configures roles, channel visibility and integration policies.
- **Bot developer:** Uses authorized application credentials and narrowly scoped capabilities.

### Core user journey

1. A member signs in and selects a guild. The client obtains only channels visible to that member.
2. The member opens a text channel and retrieves a page of recent messages.
3. A new message appears locally as pending until the server confirms durable storage.
4. Connected members receive an event; disconnected members recover history when they return.
5. The member joins a voice channel. The voice control service checks permissions and selects a media server.
6. Audio travels through the media plane while text continues through the durable messaging plane.
7. A moderator removes a reported message. Clients and search consumers receive a versioned deletion event.

### Problem boundaries

A guild is an authorization and organizational boundary, not necessarily a physical database shard. A channel provides a conversation boundary. Direct messages have their own membership rules. The system must distinguish durable history from temporary signals such as typing and presence. Voice packets are useful only within a short playback window; storing and replaying every packet would not restore a live conversation. Recording, billing and specialized game-streaming optimization are excluded.

---

## 02 — Requirements
| ID | Requirement | Priority |
|---|---|---|
| FR01 | Guilds, channels, roles and membership | Must |
| FR02 | Text messages, edits, deletes, DMs and threads | Must |
| FR03 | Live delivery, reconnect and history sync | Must |
| FR04 | Voice/video join, leave and mute | Must |
| FR05 | Presence and typing indicators | Should |
| FR06 | Attachments and permission-filtered search | Should |
| FR07 | Moderation, reporting and audit records | Must |
| FR08 | Scoped bots and notifications | Should |

Targets: 99.95% monthly text send availability, p95 durable acknowledgment below 200 ms and online text delivery below 500 ms within a region; voice one-way latency target below 150 ms where network conditions permit. Per-channel message order, idempotent writes and no acknowledged loss under single-node failure. Media quality adapts to network conditions.


### Non-functional requirements

| ID | Requirement | Initial target / policy |
|---|---|---|
| NFR-01 | Send availability | 99.95% monthly, illustrative |
| NFR-02 | Durable acknowledgment | p95 below 200 ms at regional design load |
| NFR-03 | Online delivery | p95 below 500 ms within region |
| NFR-04 | Media latency | One-way voice below 150 ms where network permits |
| NFR-05 | Durability | Acknowledged writes survive a single-node failure |
| NFR-06 | Consistency | Per-channel ordering and idempotent sends |
| NFR-07 | Security | Current authorization for text and media operations |
| NFR-08 | Scalability | Independently scale gateways, storage, delivery and SFUs |
| NFR-09 | Observability | Measure text reliability and media quality separately |

The acknowledgment objective measures the server's durable write path; it does not promise that every recipient has received the message. Online delivery measures eligible connected recipients. Voice latency includes network and playback effects and must be measured separately from text. A 99.95% objective over a 30-day month corresponds to approximately 21.6 minutes of unavailability under a time-based interpretation; request-based availability needs its own denominator and measurement policy.

### Out of scope for the initial version

Global total message ordering, permanent media recording, billing and a complete commercial bot marketplace. No claim is made about actual Discord encryption coverage or production service objectives.

---

## 03 — Scale
| Assumption | Value |
|---|---:|
| Daily active users | 2 million |
| Messages/user/day | 50 |
| Messages/day | 100 million |
| Average sends/s | 1,157.4 |
| Peak sends/s (5×) | 5,787 (rounded) |
| Mean online recipients/send | 20 |
| Peak delivery events/s | 115,740 |
| Concurrent gateway connections | 400,000 |
| Message record | 1 KB |
| Raw text storage/day | 100 GB |
| Raw text storage/year | 36.5 TB |
| Concurrent voice participants | 50,000 |

Three text replicas require 109.5 TB/year before indexes and backups. At 20,000 sockets/gateway, deploy 30 gateways for headroom (20 theoretical minimum). For 10-person voice rooms with 32 kbps audio per participant, aggregate SFU ingress is 1.6 Gbps and egress 14.4 Gbps before overhead, assuming every stream is forwarded to nine peers. Video is modeled separately because bitrate and subscriptions differ. At 1% attachments and 2 MB each, object storage grows by 2 TB/day.


### Capacity calculations

- Average send rate = 100,000,000 / 86,400 = 1,157.4 messages/sec.
- Rounded peak = 5,787 messages/sec; multiplying this rounded value by 20 recipients yields 115,740 recipient events/sec, matching the simulator.
- Gateway capacity = 30 × 20,000 = 600,000 sockets. At 400,000 connections utilization is 66.67%. This is a connection limit, not a measured throughput guarantee.
- Raw annual text storage = 100 GB × 365 = 36.5 TB using decimal units. Three copies require 109.5 TB before indexes, metadata and backups.
- Attachments = 100 million × 1% × 2 MB = 2 TB/day. Store attachment bytes separately from message records.

### Media sizing

For N participants divided into equal rooms of size r, with each participant publishing audio at bitrate b, ingress is N × b. If every participant subscribes to all other streams, egress is N × (r − 1) × b. With 50,000 participants, ten-person rooms and 32 kbps streams, ingress is 1.6 Gbps and egress is 14.4 Gbps. A single participant has no other stream to receive. Partially filled rooms require separate accounting, as specified in the simulator.

These figures omit transport overhead, retransmission, relay traffic and video. Video capacity must use actual selected layers, subscription counts and bitrates. For example, a hypothetical 500 kbps video stream forwarded to four viewers requires 2 Mbps of SFU egress for that stream alone. This is an additional teaching example, not a simulator default.

### Questions for a production sizing exercise

Measure connection lifetime, messages per active channel, recipient skew, room occupancy, media bitrate distribution, attachment retention and regional traffic. Averages conceal viral events: one channel may generate more delivery work than thousands of quiet channels. Validate socket capacity against memory, heartbeat processing and reconnect rates rather than relying on a fixed connection count.

---

## 04 — Naive Architecture
One app owns HTTP, WebSocket sessions, authorization and SQL history; a single media relay forwards voice. Simple deployment, but one outage affects all users and media competes with text workloads.


### Simplest viable design

The client uses HTTP for history and a persistent WebSocket for events. A single application validates membership, writes messages to a relational database and broadcasts to its locally connected clients. A media relay serves voice rooms separately at the logical level, even if the prototype shares infrastructure.

**Text flow:** authenticate, check channel permission, insert the message, commit, acknowledge, then broadcast. If broadcasting fails after commit, history remains available but the live event can be missed.

**Voice flow:** check room access, allocate the relay, negotiate a secure media session and forward subscribed streams. The database stores room metadata, not every audio packet.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

A prototype makes authorization, persistence and live delivery easy to trace. It also reveals the distinction between a successful write and successful fan-out before introducing distributed coordination.

---

## 05 — Problems
| Problem | Impact | Improvement |
|---|---|---|
| Local socket registry | Cross-node delivery fails | Distributed routing |
| Commit/broadcast gap | Missing events | Transactional outbox |
| Hot guild/channel | Fan-out overload | Batch by gateway; isolate hot partitions |
| Media contention | Voice jitter and text latency | Separate regional SFUs |
| Stale roles | Unauthorized access | Versioned permissions and authoritative checks |
| Reconnect storm | Gateway saturation | Backoff, jitter, resume cursors |


### Additional bottlenecks

| Problem | Why it occurs | Impact | Improvement |
|---|---|---|---|
| Slow consumer | Client reads slower than gateway sends | Growing memory buffers | Bound queues and resume from history |
| Search contention | Text queries share write database | Higher send latency | Independent asynchronous index |
| Attachment growth | Binary payloads dominate storage | Expensive database and backups | Private object storage |
| Regional outage | Single failure domain | Text and voice unavailable | Regional ownership and tested recovery |
| Presence churn | Frequent heartbeats and typing updates | Unnecessary durable writes | Expiring ephemeral state |

A gateway can be healthy yet overloaded. Health checks alone do not identify saturation; connection admission and backpressure are also necessary. Prioritize durable message writes and authorization over optional typing indicators when resources become constrained.

---

## 06 — Architecture Evolution
Diagram mapping: V1 — `architecture.png`; V2 — `architecture-v2.png`; V3 — `architecture-v3.png`; V4 — `architecture-evolved.png`; global — `architecture-global.png`.


### V1 — Single application and database

Keep message history and membership in one database. Broadcast after commit. This is suitable for learning but has a single failure domain and no durable event replay.

### V2 — Replicated gateways behind a load balancer

CMP-001 distributes new connections among healthy gateways. Existing WebSockets remain attached to their selected gateway until disconnection. A session directory identifies which gateway owns each active session. Shared history supports recovery, but a transient broadcast can still disappear before delivery.

### V3 — Durable events and independent fan-out

The message service writes a message and outbox record in one transaction. An outbox relay publishes committed events to a broker. The broker and consumers may deliver duplicates, so event identifiers and message versions are required. Workers group recipients by gateway to reduce routing overhead. A broker outage increases outbox age rather than invalidating already committed history.

### V4 — Independent text and media planes

Separate guild permissions, search, presence, attachment storage and voice control. Regional SFUs handle media bandwidth without competing directly with durable message writes. Search consumes committed events asynchronously. Presence uses expiry rather than durable message storage. New concerns include permission propagation, dependency health and consumer lag.

### Global evolution

Regional gateways and SFUs reduce connection and media distance. A home region owns each text channel's writes; remote gateways relay writes to that owner. A standby may be promoted only after fencing the previous writer and checking replication state. Asynchronous regional replication can lose recent writes during a regional disaster even when ordinary single-node failures do not. Define and test recovery point and recovery time objectives before claiming regional durability. Media sessions may need to reconnect to a different SFU; text history remains a separate concern.

---

## 07 — Components
| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load balancer | Route HTTP and WebSocket upgrades |
| TBD | Gateway | Authenticate sessions, heartbeat, resume and deliver events |
| TBD | Guild/permission service | Membership, roles, channel overrides and access versions |
| TBD | Message service | Validate, assign channel sequence, persist and deduplicate |
| TBD | Message store | Partition by channel and time bucket; replicated durable history |
| TBD | Outbox/broker | Publish committed events with retry |
| TBD | Fan-out workers | Resolve authorized recipients and batch by gateway |
| TBD | Presence store | Expiring online/typing state |
| TBD | Voice control | Authorize room joins and allocate regional SFU |
| TBD | SFU/TURN | Forward media; relay connectivity when required |
| TBD | Search index | Async indexing with access checks at query time |
| TBD | Object store/CDN | Private attachments with short-lived authorized access |

Data model: Guild(id), Membership(guild_id,user_id,roles,version), Channel(id,guild_id), Message(channel_id,sequence,id,author_id,body), Outbox(event_id,payload), Session(user_id,gateway_id,cursor), VoiceSession(room_id,user_id,sfu_id,expiry). DM membership uses a separate conversation ACL. Unique sender/client message ID prevents duplicate writes.


### Component ID policy

CMP-001 (Load Balancer) is the only confirmed component ID. All other components in the table remain TBD until registered in the master component index. No new IDs are assigned here.

### Component interactions

- Client → Load Balancer → Gateway → Message Service → Message Store.
- Message Service → Permission Service for write authorization.
- Message Store → Outbox Relay → Broker → Fan-out Workers → Gateway.
- Search consumer → Search Index; search API → Permission Service before returning results.
- Client → Voice Control → Permission Service → Regional SFU; media travels directly to the allocated media endpoint or through TURN when required.
- Attachment API → private object storage and scanning workflow.

### Data design notes

Use a channel identifier and sequence to retrieve ordered history; time buckets bound the size of historical partitions. Keep the logical channel sequencer independent of bucket rollover. Scope the client message identifier to the sender and conversation so retries cannot accidentally deduplicate unrelated messages. Membership and permission versions support invalidation, but a cached version alone is not an authoritative grant. Session and presence records expire; message records follow explicit retention rules.

---

## 08 — Data Flow
Text: gateway authenticates, message service checks channel access, atomically writes message and outbox, returns acknowledgment, broker distributes event, fan-out delivers to authorized sessions. Reconnect replays bounded events or fetches authorized history. Voice: control service validates join permission and issues short-lived room credentials; client negotiates secure media transport with SFU. Media packets do not traverse the durable message broker. See data-flow.md.


### Flow A: Durable text send

1. Client submits channel ID, client message ID and body through the authenticated gateway.
2. Message service checks current send permission and validates the request.
3. Within a transaction, deduplicate the request, assign a channel sequence and commit message plus outbox.
4. Return message ID and sequence only after the configured durable commit succeeds.
5. Relay publishes the outbox event; consumers process it at least once.
6. Fan-out checks recipient access and batches authorized events by gateway.
7. Clients deduplicate events and update their local conversation view.

A lost acknowledgment does not mean the write failed. Retrying with the same client ID returns the original result when already committed. A different payload using the same key should be rejected as a conflict rather than silently replacing the message.

### Flow B: Reconnect and presence

Validate the session and resume cursor. Replay retained authorized events if possible; otherwise fetch paginated history after the last known channel sequence. Deletion or access changes can produce gaps in visible history, so sequence gaps are a signal to synchronize, not proof of data loss. Refresh presence with heartbeats and expire it after missed heartbeats. Typing signals may be dropped under pressure.

### Flow C: Voice and video join

Voice control checks connect and speak permissions, selects an SFU and issues a short-lived room credential. The client negotiates secure media transport. ICE assists connectivity establishment; TURN provides relay connectivity when required. The SFU forwards authorized subscribed streams rather than mixing or durably storing all packets. On failure, allocate another SFU and renegotiate. Do not replay old voice packets through the text broker.

### Flow D: Search and attachments

Search retrieves channel-scoped candidates from an asynchronous index and rechecks current permissions before exposing content or snippets. Edits and deletes carry versions so late events cannot restore older content. Uploads are size-limited and quarantined until scanning completes. Download authorization is short-lived; previously issued URLs expire or require a revocable proxy when immediate revocation is required.

### Example message record

```json
{
  "channel_id": "channel_42",
  "message_id": "msg_100",
  "sequence": 100,
  "author_id": "user_7",
  "client_message_id": "client_001",
  "version": 1,
  "body": "Welcome to the community"
}
```

See `data-flow.md` for the companion sequence diagrams and edge cases.

---

## 09 — Failure Scenarios
| Failure | Recovery |
|---|---|
| Gateway crash | Reconnect with jitter; resume or history sync |
| Broker unavailable | Keep durable outbox; retry and expose delivery lag |
| Duplicate event | Deduplicate by event/message ID |
| Store quorum unavailable | Reject writes; never falsely acknowledge |
| SFU failure | Reallocate room and renegotiate; brief audio interruption |
| Search lag | Show delayed results; recheck permissions |
| Region failure | Fence old writer; promote only sufficiently replicated state |
| Role revoked | Invalidate caches and sessions; deny subsequent delivery/download |


### Recovery validation

| Failure | Detection | User-visible outcome | Recovery evidence |
|---|---|---|---|
| Gateway crash | Probe and socket disconnects | Temporary live interruption | Reconnect success and history convergence |
| Broker outage | Publish errors and outbox age | Delayed live events | Backlog drains without duplicate visible messages |
| Store quorum loss | Commit errors | New sends fail or remain pending | No false acknowledgment; successful commits resume |
| SFU failure | Media heartbeat and quality signals | Voice interruption | Room reallocation and successful renegotiation |
| Permission change | Access version invalidation | Restricted content no longer accessible | Denied reads, search and new media joins |

During an extended broker outage, durable outbox storage is finite. Apply admission control before exhausting it. During a reconnect storm, use bounded exponential backoff with jitter and rate-limited history recovery. A slow client should not consume unlimited gateway memory. Regional recovery must explicitly distinguish single-node durability from possible asynchronous replication loss. Record trigger, detection time, user outcome and measured recovery for every exercise.

---

## 10 — Scaling
Shard text by channel with time buckets for history. Preserve a single logical sequencer per channel; hot channels may need dedicated capacity. Route events by guild/channel and batch recipient delivery per gateway. Keep presence ephemeral with TTL. Place SFUs near participants; limit room size, adapt bitrate and use selective subscriptions for video. Autoscale on sockets, broker lag, packet rate and egress, not CPU alone.


### 10× traffic

At the rounded baseline, 10× sends means 57,870 writes/sec and 1,157,400 recipient events/sec if fan-out remains unchanged. Scale gateways, message partitions, broker and delivery workers independently. Reassess database transaction throughput and index lag. These loads exceed some simulator control ranges; use the arithmetic for planning rather than treating the simulator as a full deployment model.

### 100× traffic

Distribute guild placement across regions and isolate unusually active channels. Batch fan-out by gateway, partition history and provision independent search capacity. Keep one logical ordering authority per channel; adding shards does not automatically remove a single hot channel's sequencing bottleneck. Scale media using packet rate, room placement and network egress.

### 1,000× traffic

Use independent cells with bounded failure domains, automated placement and regional capacity reserves. Establish migration procedures that preserve channel ownership and prevent concurrent writers. Define disaster recovery, replication and operational cost budgets. Do not assume linear scaling across every dependency.

### Scaling decision checklist

Measure sockets, write throughput, delivery amplification, queue age, partition skew, search freshness, media egress and reconnect rates. Identify the actual bottleneck before increasing instance counts. Validate that a scaling action does not simply move pressure to another dependency.

---

## 11 — Trade-offs
Durable outbox adds latency and storage but avoids losing committed events. Fan-out on write improves live delivery but amplifies hot-channel traffic; history reads avoid per-user message copies. Home-region ownership simplifies ordering but adds remote write latency. SFUs reduce client uplink compared with mesh but increase server egress. Server-side text search requires authorized server processing; do not imply end-to-end encryption for this proposed text design.


### Decision comparison

| Decision | Option A | Option B | Considerations |
|---|---|---|---|
| Live transport | Polling | WebSocket | Simplicity versus persistent session overhead |
| Event delivery | Direct broadcast | Durable outbox and broker | Lower initial complexity versus replay and reliability |
| Media topology | Peer mesh | SFU | Client upload burden versus server egress |
| Search | Synchronous | Asynchronous | Immediate freshness versus send latency |
| Ordering | Global | Per-channel | Coordination cost versus sufficient conversation order |
| Presence | Durable database | Expiring cache | Persistence versus low-cost transient updates |

### Required decision record format

Record context, alternatives, chosen option, rationale, gains, sacrifices and revisit conditions. For example, choose an SFU for group rooms to reduce repeated client uploads. The sacrifice is server bandwidth and regional media operations. Revisit the choice if room sizes, subscription patterns or measured client capabilities change.

---

## 12 — Cost
Illustrative monthly raw text growth is 3 TB (30 days), or 9 TB with three replicas. Media grows 60 TB/month before lifecycle policies. At 14.4 Gbps sustained voice egress for 24 hours, transfer would be 155.52 TB/day; actual usage depends on concurrency and speaking activity. Cost = compute hours × unit price + storage GB-month × price + egress GB × price + managed service charges. No vendor pricing assumed. Track media bandwidth, index replicas and cross-region replication separately.


### Cost categories and worksheet

| Cost item | Driver | Measurement needed |
|---|---|---|
| Gateways | Instance hours and sockets | Connection count and memory |
| Message storage | Replicated bytes and operations | Writes, reads, retention |
| Broker | Event throughput and retention | Event size and lag |
| Search | Index size and queries | Indexed bytes and replicas |
| Media | SFU compute and transfer | Packet rate and egress |
| Attachments | Object bytes and downloads | Upload rate and lifecycle |
| Observability | Ingestion and retention | Logs, metrics and traces |

Thirty gateways running continuously for a 730-hour billing month represent 21,900 gateway-hours. At the hypothetical peak voice rate, 14.4 Gbps / 8 × 86,400 seconds = 155.52 TB/day. This is a sustained-peak scenario, not expected daily transfer. Integrate actual traffic over time to estimate egress. Add relay traffic and cross-region replication where billed. Record provider, region, date, currency and pricing source before producing a currency estimate. Avoid counting replicas twice when a managed service already includes them in its quoted price.

---

## 13 — Security
TLS for APIs and gateways; secure media transport and short-lived room credentials. Enforce guild/channel/DM authorization on every read/write, search and media join. Apply rate limits, scoped bot tokens, attachment scanning, private object access, audit trails and retention/deletion controls. Include user reporting, blocking and age-appropriate community safety controls. Avoid logging message content or credentials unnecessarily. Voice transport encryption alone does not establish end-to-end encryption; any E2EE feature requires a separately specified protocol and threat model.


### Threats and controls

| Threat | Mitigation |
|---|---|
| Unauthorized channel access | Server-side membership and role checks |
| Stale search permissions | Recheck candidates before returning snippets |
| Unauthorized voice join | Short-lived scoped credentials and current room authorization |
| Credential exposure | Secret protection, rotation and scoped tokens |
| Abusive traffic | Rate limits, bounded queues and moderation tools |
| Unsafe attachments | Quarantine, scanning and authorized downloads |
| Cross-community data leakage | Guild/conversation scope on storage and search operations |
| Sensitive telemetry | Minimize content collection and restrict access |

### Validation rules

Check permissions on sends, history, search, attachment access and media joins. Enforce role changes on existing subscriptions and media sessions, not merely on new requests. Use separate authorization for direct messages. Provide reporting, blocking and moderation workflows, with appropriate privacy and access restrictions. Encrypt transport and stored data; do not equate transport encryption with end-to-end encryption. Define retention and deletion behavior for replicas, indexes and backups. Bot integrations receive only the permissions required for their approved functions.

---

## 14 — Observability
Track p95 send acknowledgment and live delivery, active sockets, reconnect rate, broker lag, outbox age, duplicate rate, authorization denials, search freshness, SFU packet loss/jitter/RTT and egress. Use correlation IDs without message bodies. Alert on sustained SLO violations and queue growth; test recovery with synthetic clients.


### Metrics

| Metric | Type | Purpose |
|---|---|---|
| `message_ack_latency_ms` | Histogram | Durable send performance |
| `live_delivery_latency_ms` | Histogram | Online delivery delay |
| `gateway_connections` | Gauge | Socket saturation |
| `outbox_oldest_age_seconds` | Gauge | Publication delay |
| `delivery_queue_depth` | Gauge | Fan-out pressure |
| `search_index_lag_seconds` | Gauge | Search freshness |
| `sfu_egress_bps` | Gauge | Media bandwidth |
| `media_packet_loss_ratio` | Gauge / derived | Measured media quality |
| `authorization_denied_total` | Counter | Access policy outcomes |

### Logs, traces and alerts

Correlate gateway, message commit, broker publication and fan-out using opaque identifiers. Do not use individual user or channel IDs as unrestricted metric labels. Sample traces and exclude private content. Example proposed alerts include sustained acknowledgment p95 above 200 ms, increasing outbox age and SFU egress approaching tested capacity. Media packet loss and jitter must come from measurements, not from a bandwidth-only simulation. Test alerts with synthetic clients and verify recovery as well as failure detection.

---

## 15 — Simulation
Learners adjust traffic, recipients, gateway count, broker capacity, voice room size and bitrate. Compare text throughput and media bandwidth independently; inject gateway, broker and SFU failures. Show durable versus delivered messages, queue growth, permission denial and reconnect recovery. See simulation-spec.md.


### Initial simulation controls

| Control | Default | Suggested range |
|---|---:|---:|
| Text sends/sec | 5,787 | 0–50,000 |
| Recipients/message | 20 | 1–1,000 |
| Concurrent sockets | 400,000 | 0–2,000,000 |
| Gateways | 30 | 1–200 |
| Sockets/gateway | 20,000 | 1,000–50,000 |
| Durable writes/sec | 10,000 | 0–100,000 |
| Broker events/sec | 10,000 | 0–100,000 |
| Deliveries/sec | 150,000 | 0–1,000,000 |
| Voice participants | 50,000 | 0–200,000 |
| Room size | 10 | 1–100 |
| Audio kbps/stream | 32 | 8–128 |
| SFU egress capacity (Gbps) | 20 | 0–500 |

Broker outage, SFU outage and sender authorization are Boolean controls. Use the exact one-second tick equations in `simulation-spec.md`: accepted writes are bounded by write capacity and authorization; published events are bounded by available outbox and broker capacity; deliveries are bounded by available recipient events and delivery capacity. Carry remaining queues into the next tick.

### Expected outputs and experiments

- Baseline: 5,787 acknowledgments/sec, 115,740 deliveries/sec, 66.67% socket utilization and 14.4 Gbps requested audio egress.
- Viral guild: 200 recipients per message produces 1,157,400 events/sec; the delivery queue grows by 1,007,400/sec at default capacity.
- Broker outage for ten ticks: outbox grows by 57,870 events. After recovery, net drain is 4,213 events/sec while new traffic continues. Delivery may temporarily queue while the broker catches up.
- Voice surge: room size 30 increases requested egress above 20 Gbps. SFU failure makes modeled media capacity zero without changing text counters.
- Gateway loss: 15 gateways support 300,000 sockets, leaving 100,000 excess connections.
- Permission denial: no new accepted sends; previously queued work may still drain, subject to conceptual recipient authorization.

### Simulation model warning

The deterministic model omits video, retries, network jitter and per-recipient permission distribution. It reports bandwidth shortfall and queue growth, not measured latency or packet loss. Socket overflow is displayed separately and does not automatically reduce offered text traffic. Delivered events are not unique messages. Reset clears counters and queues.

---

## 16 — Design Challenge
A large community event increases text fan-out and voice participation simultaneously. Keep acknowledged messages durable, prevent unauthorized delivery and maintain voice quality. Explain partitioning, gateway batching, media allocation and graceful degradation. Validate with the simulation.


### Learner deliverables

1. Functional and non-functional requirements with separate text and media objectives.
2. Five-stage architecture explanation and a component responsibility map.
3. Message schema, idempotency policy and channel ordering strategy.
4. Text send, reconnect, voice join and search sequence flows.
5. Capacity estimates for storage, sockets, delivery events and media bandwidth.
6. Failure timeline covering broker outage and SFU reallocation.
7. Permission and moderation plan, cost worksheet and decision records.

### Evaluation prompts

Explain why an acknowledged message can remain durable while live delivery is delayed. Demonstrate that a voice outage does not stop text processing. Calculate how increasing room size changes egress and explain why that calculation cannot predict packet loss. Show how role revocation affects history, search and media access. Use the existing simulation scenarios to support the design, not to claim production benchmarks.

---

## 17 — AI Interview
1. Why separate text and media planes? Expected: durability versus latency and bandwidth.
2. How do you prevent duplicate messages? Expected: idempotency key and event deduplication.
3. What happens when a role changes? Expected: authoritative checks, invalidation and session updates.
4. Why use an SFU? Expected: reduced client upload with server egress trade-off.
5. How do you recover from a region outage? Expected: replication, fencing, explicit RPO and reconnect.


### Additional interview questions

| ID | Difficulty | Question | What a strong answer should cover |
|---|---|---|---|
| Q06 | Beginner | What is a guild and a channel? | Community boundary and conversation scope |
| Q07 | Intermediate | Why use an outbox? | Atomic commit and asynchronous replay |
| Q08 | Intermediate | How does reconnect work? | Cursor, replay and authorized history |
| Q09 | Intermediate | How is presence stored? | Heartbeats, TTL and ephemeral signals |
| Q10 | Advanced | How do you handle a hot channel? | Sequencing, batching and delivery capacity |
| Q11 | Advanced | How do you estimate SFU bandwidth? | Room size, bitrate and subscriptions |
| Q12 | Advanced | How do you handle stale search results? | Versioned events and current access checks |

### Follow-up evaluation dimensions

Assess whether the learner clarifies assumptions, distinguishes durable and transient data, calculates capacity consistently, explains failure recovery, protects permissions and justifies trade-offs. Reject unsupported claims about actual vendor infrastructure.

---

## 18 — Architecture Score

### Proposed evaluation rubric

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | User journeys and constraints |
| Scalability | 15 | Socket, fan-out and media capacity |
| Reliability | 15 | Durable commits and recovery |
| Latency and performance | 10 | Separate text and media objectives |
| Data design and consistency | 15 | Ordering, idempotency and lifecycle |
| Security | 10 | Permissions, isolation and moderation |
| Cost efficiency | 10 | Transparent compute, storage and transfer model |
| Trade-off justification | 10 | Decision records |
| Observability and operations | 5 | Metrics, alerts and recovery evidence |
| **Total** | **100** | |

### Scoring guidance

- 0: Missing or technically incorrect.
- 1: Mentioned without explanation.
- 2: Partially explained.
- 3: Correct and reasonably justified.
- 4: Detailed, measurable and handles edge cases.

Weighted score = sum of (dimension score / 4 × dimension weight). Require reviewer evidence and comments; do not assign an untested architecture a predetermined score. A permission leak or false durability guarantee requires remediation regardless of score.

### Evidence alignment

See `references.md` for the supplied evidence register, including Discord developer documentation, WebSocket RFC 6455, ICE RFC 8445, TURN RFC 8656 and W3C WebRTC. These are candidate public references; live access has not been performed for this revision. The architecture, workload and targets are proposed teaching assumptions, not verified Discord production facts.
