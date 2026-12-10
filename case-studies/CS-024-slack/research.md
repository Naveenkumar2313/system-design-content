# CS-024 — Design Slack

> **Content status:** Educational reference design. This document proposes a scalable, highly available workplace communication and collaboration platform inspired by Slack; it does not claim to describe Slack's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 24 in Category B: Communication & Collaboration. The required structure follows the 18-section case-study template.
## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-024 |
| System name | Slack |
| Real-world reference | Slack (reference product, not an asserted architecture source) |
| Category | Communication & Collaboration |
| Category number | B |
| Case number | 24 |
| Difficulty | Advanced |
| Short description | Workspace-based real-time collaboration and searchable conversations |
| Primary users | Members, guests, administrators, integration developers |
| Key concepts | WebSocket, pub/sub, tenant isolation, fan-out, indexing, outbox, cursor sync |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-10 |

### Scope and assumptions
Text, channels, DMs, threads, reactions, files, search and notifications. Calls and collaborative document editing excluded. All numerical targets are illustrative. Unlike a Signal-like design, the proposed service can process authorized message content for search; TLS and encryption at rest are required.

---

## 01 — Story
A project team needs a shared conversation that remains searchable after members disconnect. A workspace is a tenant; a channel is a conversation within it. A thread groups replies beneath a parent message.

### Actors and core user journey
A member joins an authorized channel, sends a message, receives a durable acknowledgment, and teammates receive live updates. Offline teammates later synchronize from a cursor. A colleague searches for the message and replies in a thread. Administrators manage membership and retention.

### Actors

- **Member:** Participates in authorized conversations and retrieves historical messages.
- **Guest:** Has restricted workspace or channel access rather than unrestricted membership.
- **Administrator:** Manages roles, retention, integrations and workspace policy.
- **Integration developer:** Connects an application using explicitly granted scopes.

### Worked user journey

1. A developer opens a project channel and submits a status update with a client-generated message identifier.
2. The service verifies membership and commits the message before acknowledging acceptance.
3. Online colleagues receive the update through their existing connections; an offline colleague receives no durable per-device copy.
4. When the offline colleague returns, the client requests authorized history from its saved cursor and merges it with live updates.
5. A teammate searches for the update and replies in its thread. The search index may briefly lag behind the authoritative history.

### Problem boundaries

Message acceptance, delivery, indexing and notification are distinct outcomes. A successful send does not mean every recipient has read the message. Presence is approximate and is not evidence of delivery. The design excludes calls, document editing and vendor-specific ranking algorithms.

---

## 02 — Requirements
| ID | Functional requirement | Priority |
|---|---|---|
| FR01 | Create workspaces and manage roles | Must |
| FR02 | Public/private channels and DMs | Must |
| FR03 | Send, edit, delete and retrieve messages | Must |
| FR04 | Live delivery and reconnect sync | Must |
| FR05 | Threads, reactions and unread state | Must |
| FR06 | Permission-filtered search | Must |
| FR07 | File upload and authorized download | Should |
| FR08 | Mentions, notification preferences | Should |
| FR09 | Scoped app integrations and webhooks | Should |
| FR10 | Retention and audit events | Should |

### Non-functional requirements

| ID | Requirement | Initial target / policy |
|---|---|---|
| NFR-01 | Send availability | 99.95% monthly |
| NFR-02 | Durable acknowledgment | p95 under 200 ms in home region |
| NFR-03 | Online delivery | p95 under 500 ms in home region |
| NFR-04 | Search freshness | Under 10 seconds normally |
| NFR-05 | Ordering | Per conversation, not global |
| NFR-06 | Durability | No acknowledged loss under single-node failure |
| NFR-07 | Security | Tenant isolation and current authorization |
| NFR-08 | Scalability | Independently scale connections, writes and consumers |

Non-functional targets: 99.95% monthly send availability; p95 durable acknowledgment under 200 ms and online delivery under 500 ms within home region at design load; search freshness under 10 s normally. Per-conversation ordering, no acknowledged loss under single-node failure, tenant isolation, and bounded retries. These are design goals, not measured Slack SLOs.

### Acceptance criteria and scope boundaries

A private channel must not appear in unauthorized search results, including snippets and result counts. Retrying an accepted send with the same client identifier must return the existing message rather than create another. Reusing that identifier with different content must be rejected. A guest's access is determined by explicit grants, not by the ability to guess a conversation identifier.

The availability objective applies to eligible send requests; deliberate authorization denials are not infrastructure failures. Measure durable acknowledgment separately from recipient delivery and search freshness. A 30-day month at 99.95% availability permits approximately 21.6 minutes of unavailability under a time-based interpretation; a request-based SLI instead uses the fraction of eligible requests served successfully. Define the measurement method before evaluating the target.

---

## 03 — Scale
| Assumption | Value |
|---|---:|
| Daily active users | 1 million |
| Messages per active user/day | 40 |
| Messages/day | 40 million |
| Average sends/sec | 463 |
| Peak sends/sec (5× average) | 2,315 |
| Concurrent connections | 200,000 |
| Mean online recipients/message | 8 |
| Peak live delivery events/sec | 18,520 |
| Message record size | 1 KB |
| Raw message storage/day | 40 GB |
| Raw message storage/365 days | 14.6 TB |

Three replicas imply 43.8 TB for one year before indexes, backups and overhead. If 2% of messages attach a 2 MB file, media adds 1.6 TB/day before replication. At 20,000 connections per gateway, ten gateways are the theoretical minimum; deploy 15 for headroom and validate with load tests. Measure large-channel skew, reconnect storms, and search query complexity separately.

### Capacity calculations

Using decimal storage units and rounded workload values:

- Average sends = 40,000,000 / 86,400 ≈ 463 messages/sec.
- Peak sends = 463 × 5 ≈ 2,315 messages/sec.
- Average live fan-out = 463 × 8 ≈ 3,704 delivery events/sec.
- Peak live fan-out = 2,315 × 8 = 18,520 delivery events/sec.
- Annual raw message data = 40 GB × 365 = 14.6 TB.
- Attachment count = 40,000,000 × 0.02 = 800,000 files/day; at 2 MB each this is 1.6 TB/day.

The 15-gateway baseline provides 300,000 theoretical connection slots at 20,000 connections each. With one gateway unavailable, 280,000 slots remain. This is only a connection estimate; TLS handshakes, memory, outgoing bandwidth and message processing may impose lower limits. The simulation separately assumes 250 sends/sec per gateway, giving 3,750 sends/sec before failures. Neither limit is a production benchmark.

At a mean of eight online recipients and 1 KB per event, live payload alone is approximately 320 GB/day, excluding history reads, protocol overhead, attachments and retransmission. A channel with thousands of online members can produce much higher fan-out than the mean. Model the distribution of channel sizes and peak events, not just averages.

### Questions for production sizing

Measure concurrent sessions per user, message size distribution, retention duration, attachment download frequency, search complexity and geographic distribution. Establish separate capacity budgets for reconnect history, indexing and live delivery.

---

## 04 — Naive Architecture
One application handles authentication, message writes, WebSockets and SQL search. A relational database stores memberships and messages. A single server broadcasts after commit. See architecture.png. This is easy to build but cannot reliably recover a broadcast lost after commit.

### Simplest viable request flow

1. Client authenticates and opens a connection to the application.
2. Application checks workspace and conversation membership.
3. A database transaction inserts the message and assigns its conversation sequence.
4. Application acknowledges the committed write and broadcasts to locally connected recipients.
5. A reconnecting client reads stored history from the database.

### Why begin here?

A single process makes the distinction between durable storage and transient socket delivery easy to observe. It also exposes the gap between committing a message and broadcasting it: a process crash in that interval leaves a valid message in history without a live event. The next stages solve this without requiring learners to understand every distributed component at once.

---

## 05 — Problems
| Bottleneck | Consequence | Remedy |
|---|---|---|
| Single app | Outage and connection limit | Replicate gateways |
| Local socket registry | Cross-node delivery fails | Shared routing and pub/sub |
| Commit/broadcast gap | Missed live events | Transactional outbox |
| Large channels | Fan-out overload | Batched per-gateway delivery |
| SQL text search | Competes with writes | Async search index |
| Stale permissions | Private content exposure | Authoritative access checks |
| Hot conversation | Partition saturation | Dedicated capacity, batching and limits |

### Additional failure and performance concerns

| Problem | Why it occurs | Improvement |
|---|---|---|
| Duplicate sends | Client retries after a lost acknowledgment | Durable idempotency key |
| Reconnect storm | Many sessions disconnect simultaneously | Jittered backoff and bounded history reads |
| Slow recipients | Socket buffers grow faster than clients consume | Bounded queues and cursor recovery |
| Out-of-order edits | Asynchronous consumers process different versions | Version-aware updates and deletion tombstones |
| Media contention | Large file transfers compete with chat traffic | Private object storage and separate transfer path |

The bottlenecks are independent: adding gateways cannot fix a saturated database, and increasing database capacity cannot fix a delivery worker backlog. Diagnose the constrained resource before scaling.

---

## 06 — Architecture Evolution
- V1 (architecture.png): single app and SQL database.
- V2 (architecture-v2.png): load balancer, replicated gateways and shared connection routing; database remains authoritative. Reconnect retrieves missed messages.
- V3 (architecture-v3.png): message service commits message and outbox atomically; relay publishes durable events; delivery workers route to gateways. At-least-once delivery requires deduplication.
- V4 (architecture-evolved.png): conversation-sharded storage, independent search and notification consumers, object storage, membership authorization. Large channels use batched gateway fan-out rather than durable copies per member.
- Global (architecture-global.png): workspace home region owns writes; regional gateways relay requests; replicated standby is fenced before promotion. Asynchronous cross-region replication may lose recent writes during regional disaster; explicit RPO target of 60 seconds and RTO target of 15 minutes require testing. No global total ordering.

### Stage-by-stage design rationale

**V1:** Keep membership and messages in the relational database. This supports transactional authorization and sequencing but ties connection capacity to one application. A restart interrupts every connected user.

**V2:** Separate connection handling from shared durable state. Each gateway maintains its own socket registry; shared routing identifies which gateway hosts an authorized session. The load balancer selects healthy gateways for new connections. Existing sockets cannot simply migrate when a gateway fails, so reconnect and cursor recovery remain essential.

**V3:** Write the message and outbox entry in the same transaction. A relay publishes committed entries and records progress after broker acknowledgment. A relay crash can cause duplicate publication, so consumers must be idempotent. This design avoids losing the publication obligation after a successful commit, but does not guarantee exactly-once network delivery.

**V4:** Partition conversation history and move search, notification and file handling into independent paths. A slow search consumer should not block durable message acceptance. Authorization remains a cross-cutting dependency. Large-channel delivery is grouped by gateway to reduce repeated routing work while still accounting for each actual recipient event.

**Global:** Assign each workspace an authoritative home region. Regional gateways reduce connection setup distance but writes still incur travel to the home region. Standby promotion requires fencing the old writer and validating replication progress. The stated RPO and RTO are objectives, not guarantees; if replication is asynchronous, regional loss can exceed the single-node durability guarantee.

---

## 07 — Components
| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load balancer | Route connections to healthy gateways |
| TBD | Gateway | Authenticate sockets, heartbeat, bounded buffers |
| TBD | Authorization service | Workspace/channel membership and roles |
| TBD | Message service | Validate, deduplicate, assign conversation sequence |
| TBD | Message store | Durable records and transactional outbox |
| TBD | Event broker | Replayable conversation-keyed events |
| TBD | Delivery workers | Route events to online authorized sessions |
| TBD | Search index | Tenant-scoped text retrieval; recheck permissions |
| TBD | Notification worker | Mentions, preferences, quiet hours, dedup |
| TBD | Object storage | Private files with scoped short-lived URLs |
| TBD | Presence cache | Ephemeral online status with TTL |

**Component ID policy:** CMP-001 is the only confirmed ID. All other IDs remain TBD until registered in the master component index.

### Component interactions

The gateway authenticates sessions and forwards sends to the message service. The authorization service supplies current membership decisions; the message store owns durable history and outbox state. The relay and broker connect committed writes to delivery, indexing and notification consumers. The file service authorizes uploads and downloads against workspace and conversation membership. Presence is ephemeral and may expire without changing membership or history.

The search index is a derived view, not an authority for access or message durability. A connection registry likewise describes current routing rather than persistent user state. Keeping these responsibilities separate allows independent scaling and clear recovery semantics.

---

## 08 — Data Flow
POST /workspaces/{w}/conversations/{c}/messages with client_message_id, text and optional thread_root_id. Authenticate, verify membership and parent conversation, then atomically store message, sequence and outbox. Return message_id and sequence after commit. Consumers deliver events asynchronously. GET messages?after_seq=... restores gaps; use paginated snapshots when cursors expire. Search results are filtered by current authorization, including snippets. Edits and deletes emit versioned events; deletion removes search content and follows retention policy.

Example record: workspace_id=w1, conversation_id=c9, message_id=m42, seq=42, author_id=u7, thread_root_id=null, version=1. Unique key (workspace_id, conversation_id, sender_id, client_message_id) deduplicates sends. Sequence allocation is transactional; clients must not assume every visible sequence is contiguous after deletion or access changes.

### Flow A — Send and durable acknowledgment

1. Authenticate the sender and validate the workspace, conversation and optional thread parent.
2. Check current membership and enforce message size and rate limits.
3. Look up the idempotency key; return the existing result for an identical retry.
4. In one transaction, allocate the conversation sequence and persist the message and outbox event.
5. Return the message identifier and sequence after durable commit.
6. Relay the outbox event to the broker; delivery workers resolve online sessions and recheck access before forwarding.
7. Clients merge the event by message ID and version, rather than displaying duplicates.

### Flow B — Reconnect and history

Subscribe and buffer live events before taking a history high-water mark. Fetch authorized pages after the saved cursor up to that mark, merge buffered events, and deduplicate. If the cursor has expired, obtain a paginated snapshot. Sequence gaps may represent deleted or inaccessible records; the server's next cursor is authoritative. Revoked members receive a denial, not a history snapshot.

### Flow C — Search and notifications

Index workers apply versioned message events and deletion tombstones. Search queries are tenant-scoped and candidate results are checked against current permissions before exposing content, snippets or counts. Notification workers evaluate mentions, preferences and current access; deduplicate by event and recipient. Notification failure does not undo the original message commit.

### Flow D — File sharing

The file service grants a scoped upload URL. The client uploads to private object storage; the service validates completion and scans the file before marking it ready. The message service accepts only ready file identifiers belonging to the correct tenant. Downloads require current access and short-lived authorization. Previously downloaded bytes cannot be recalled.

### Example event record

```json
{
  "event_id": "evt_42_v1",
  "workspace_id": "w1",
  "conversation_id": "c9",
  "message_id": "m42",
  "sequence": 42,
  "version": 1,
  "type": "MessageCreated"
}
```

The event is illustrative. Consumers use stable event IDs and message versions; deletion tombstones must survive the relevant replay window. A sequence is scoped to a conversation, not a workspace or global timeline.

---

## 09 — Failure Scenarios
| Failure | Response |
|---|---|
| Gateway crashes | Reconnect with jitter and resume cursor |
| ACK lost | Retry same client ID; return existing record |
| Broker unavailable | Keep committed outbox; alarm on lag |
| Consumer duplicates | Idempotent event IDs and version checks |
| Search lag | Show freshness warning; chat remains available |
| Membership revoked | Invalidate subscriptions; deny subsequent fetch/search |
| Slow client | Bound buffer; disconnect and resume |
| Database unavailable | Reject new writes rather than falsely acknowledge |
| Region outage | Fence old writer, promote standby, reconcile within RPO |

### Recovery exercise: broker outage

At baseline, the message store accepts 2,315 sends/sec while the broker is unavailable. After ten seconds, the outbox contains 23,150 events. Once the broker returns, a relay capable of 4,000 events/sec has a net drain rate of 1,685 events/sec while new sends continue. The backlog therefore needs about 14 one-second ticks to drain, assuming no other limits. Live delivery and indexing may develop separate backlogs during catch-up.

The user can see committed messages in history even when live delivery is delayed. Monitor oldest outbox age, publish rate and consumer lag to confirm recovery. If durable storage itself becomes unavailable, reject new sends rather than acknowledging data that has not been committed.

### Recovery exercise: membership change

Invalidate the affected subscription and check authorization on subsequent delivery, history and search. If authorization cannot be verified, do not expose private content. An old search index entry must not bypass this rule. Record the revocation and denied access without logging message bodies.

---

## 10 — Scaling
10×: increase gateways and delivery workers, partition by conversation, isolate search. 100×: distribute workspace placement across regions, dedicate partitions to hot channels, batch per gateway, rate-limit reconnects. 1,000×: use cell-based isolation, independent failure domains and automated placement. A single hot conversation still has an ordering bottleneck; benchmark sequencer and choose batching or explicitly weaker ordering. Track connection count, fan-out, bytes/sec and partition skew rather than sends alone.

### Quantified scaling checkpoints

At 10× peak sends, offered load becomes 23,150 sends/sec and expected live demand becomes 185,200 events/sec at the same mean fan-out. Under the illustrative 250 sends/sec gateway limit, at least 93 healthy gateways would be needed for sends alone; connection and bandwidth constraints may require more. Database, relay and consumer capacity must also increase. This is a sizing exercise, not a deployment recommendation.

At 100×, conversation-based partitioning allows independent conversations to use different storage and broker partitions. Workspace placement should account for load rather than only workspace count. A single unusually busy conversation may still saturate its sequence allocator. Batching reduces coordination overhead but must preserve the stated ordering contract.

At 1,000×, isolate groups of workspaces in cells with independent gateways, stores and consumers. Limit the blast radius of a failed cell and maintain explicit placement and recovery procedures. Rebalancing must preserve authoritative ownership and avoid two simultaneous writers for one conversation.

---

## 11 — Trade-offs
| Choice | Benefit | Cost |
|---|---|---|
| WebSocket vs polling | Low latency | Stateful connections |
| Durable log vs ephemeral pub/sub | Replay | Storage and lag |
| Fan-out on read vs per-user copies | Lower large-channel write amplification | More read work |
| Home-region writes vs multi-writer | Simpler ordering | Remote latency |
| Async search vs synchronous indexing | Fast sends | Eventual search freshness |
| Server-readable content vs E2EE | Search and retention | Stronger server trust requirement |

### Required decision record format

For each major decision, document context, options, chosen approach, rationale, benefits, sacrifices and revisit conditions.

**Example:** Choose a transactional outbox over direct post-commit publication because the system must retain the obligation to publish after a crash. The cost is additional storage, relay processing and duplicate handling. Revisit the mechanism if the chosen database supports an equivalent durable change stream with suitable retention and replay guarantees.

**Example:** Choose asynchronous search indexing because message acceptance should not depend on search availability. The sacrifice is temporary search staleness. Revisit if product requirements demand immediate search visibility, while preserving authorization checks.

---

## 12 — Cost
Illustrative worksheet, not vendor pricing: 15 gateways × 730 hours × $0.20 = $2,190/month; 43.8 TB replicated steady-state message storage × $0.10/GB-month = $4,380/month; 18,520 peak deliveries/sec × 1 KB is 18.52 MB/s payload before overhead. Estimate actual monthly egress from average delivery rate, not peak. Add media, search, database compute, broker, backups, monitoring and cross-region traffic separately; subtotal is not total cost. Avoid double-counting replication if managed storage pricing already includes it.

### Cost categories and worksheet

| Cost item | Main driver | Measurement needed |
|---|---|---|
| Gateway compute | Instance hours and connections | Concurrent sessions, CPU, memory |
| Message store | Writes, replicas, indexes | Commit rate, retention, storage |
| Broker and relay | Event throughput and retention | Published events, backlog |
| Delivery workers | Fan-out and bandwidth | Recipient events/sec |
| Search | Index size and query complexity | Indexed bytes, queries/sec |
| Files | Object storage and transfer | Uploads, downloads, retention |
| Observability | Ingestion and retention | Logs, metrics and sampled traces |

The original dollar figures are hypothetical unit prices, not current provider quotes. At the assumed average fan-out, monthly live payload is about 9.6 TB over 30 days before overhead. File storage growth can dominate message storage; retention and download rates must be estimated separately. Record provider, region, currency, pricing date and included replication before using the worksheet for a real budget.

---

## 13 — Security
TLS, encryption at rest, scoped tokens, role-based access, tenant keys on every query, private object storage, malware scanning, rate limits, audit trails and secret rotation. Recheck access for search, file downloads and subscriptions. Validate integration signatures and replay windows; least-privilege scopes. Retention and legal holds require explicit policy. Never log tokens or message bodies by default. No claim of end-to-end encryption.

### Threats and controls

| Threat | Control |
|---|---|
| Cross-tenant access | Tenant-scoped keys and server-side membership checks |
| Stale private search result | Recheck current authorization before exposure |
| Duplicate or replayed send | Idempotency key and authenticated request context |
| Unsafe file | Private storage, validation and scanning |
| Excessive traffic | Per-tenant limits, bounded buffers and quotas |
| Excessive integration access | Explicit scopes, credential rotation and audit records |

### Validation rules

Derive sender identity from authenticated credentials rather than trusting a client-supplied author ID. Validate thread and file references against the same tenant and conversation policy. Apply current authorization to all read and write paths. Restrict administrative access and audit sensitive actions. Define retention, deletion and legal-hold behaviour explicitly; do not promise immediate physical deletion from every backup. The proposed search model assumes authorized server-side content processing, not end-to-end encryption.

---

## 14 — Observability
Measure send p50/p95/p99, connection count, reconnect rate, outbox age, broker lag, fan-out latency, search freshness, denied access and notification errors. Trace using opaque message/event IDs; avoid private content. Example alerts: p95 send >200 ms for 5 min, oldest outbox >30 s for 5 min, search lag >10 s for 10 min. Validate thresholds under load.

### Metrics and diagnostic interpretation

| Metric | Type | Why it matters |
|---|---|---|
| `message_send_latency_ms` | Histogram | Durable acceptance performance |
| `active_connections` | Gauge | Gateway pressure |
| `outbox_oldest_age_seconds` | Gauge | Publication delay |
| `delivery_backlog` | Gauge | Live fan-out pressure |
| `search_index_age_seconds` | Gauge | Search freshness |
| `authorization_denials_total` | Counter | Access enforcement and anomalies |

A rising outbox age with stable send latency suggests a publication bottleneck. Rising delivery backlog with normal outbox age suggests fan-out pressure. Search lag alone should not be interpreted as message loss. Use bounded metric labels and sampled traces across gateway, commit, relay and consumer stages. Keep message bodies, credentials and private search terms out of routine telemetry.

---

## 15 — Simulation
Learners send messages to channels and watch durable writes, asynchronous fan-out, search lag and reconnect recovery. Controls include send rate, recipients, gateway failures, broker availability and worker capacity. See simulation-spec.md for equations and scenarios. The model is deterministic and not a production benchmark.

### Initial simulation controls

| Control | Default | Range |
|---|---:|---|
| Offered sends/sec | 2315 | 0–100000 |
| Gateways | 15 | 1–100 |
| Failed gateways | 0 | 0–gateway count |
| Sends/sec per gateway | 250 | 50–5000 |
| Durable commits/sec | 3000 | 0–100000 |
| Online recipients/message | 8 | 0–10000 |
| Relay events/sec | 4000 | 0–100000 |
| Live events/sec | 25000 | 0–1000000 |
| Indexed messages/sec | 3000 | 0–100000 |
| Broker available | Yes | On / Off |
| Commit latency | 30 ms | 1–1000 ms |

### Model and experiments

For each one-second tick, healthy gateways H = max(0, gateways − failed). Accepted sends A = min(offered sends, H × gateway capacity, database capacity). Rejected sends equal offered minus accepted. Append accepted messages to the durable outbox; publish up to relay capacity when the broker is available. Each published message contributes its captured recipient count to the live queue and one event to the index queue. Deliver and index up to their respective capacities under the conditions in `simulation-spec.md`.

At baseline A = 2315, published = 2315, live deliveries = 18520 and indexed = 2315. Queues remain empty after the first tick. The estimated ACK latency is 10 + 30 + 20 × (2315/3750)² ≈ 47.6 ms; it is not a measured percentile. When no sends are accepted, report no latency value.

Experiments: increase offered traffic tenfold; disable the broker for ten seconds; increase recipients to 1000; fail all gateways; reduce index capacity to 500; reconnect an offline client; revoke membership. Track queues independently and preserve FIFO batches with captured recipient counts. Offline clients recover history rather than accumulating durable live copies. The model must conserve accepted and published events and distinguish delivered, skipped and pending live attempts.

---

## 16 — Design Challenge
Design a workspace with 50,000 members and a channel with 10,000 online readers. Preserve ordering, avoid per-recipient durable message copies, recover from broker failure and prevent revoked members from searching private messages. Submit architecture, capacity estimates, failure timeline and trade-off record.

### Learner deliverables and evaluation prompts

1. Functional and non-functional requirements with explicit scope.
2. High-level architecture and component responsibilities.
3. Message API, idempotency key and conversation sequence model.
4. Send, reconnect, search and file-sharing flows.
5. Capacity estimates for ordinary and large-channel traffic.
6. Failure timeline showing commit, broker recovery and consumer catch-up.
7. Security and observability plan plus justified trade-offs.

Explain how a channel with 10,000 online readers produces 10,000 potential live delivery attempts for a single message without requiring 10,000 durable message records. Describe how the design responds if the delivery tier cannot keep up and how clients recover authorized history. Demonstrate that revoked members cannot retrieve private content through an outdated search index.

---

## 17 — AI Interview
1. Why acknowledge only after durable commit?
2. How does a reconnect recover a missed event?
3. Why is a message outbox needed?
4. How do you handle a hot channel?
5. How do you prevent stale search permissions from leaking content?
6. What happens if a region fails during replication?
7. How do edits and deletes reach search and clients?
Evaluate reasoning, correctness, quantified capacity and explicit trade-offs.

### Additional interview questions

| ID | Difficulty | Question | Strong answer should cover |
|---|---|---|---|
| Q08 | Beginner | How do channels differ from threads? | Conversation scope and parent reference |
| Q09 | Intermediate | Why separate search from sends? | Derived index, latency and freshness |
| Q10 | Intermediate | How are duplicate retries handled? | Durable key and payload validation |
| Q11 | Advanced | How do you size gateway capacity? | Connections, sends, bandwidth and headroom |
| Q12 | Advanced | Why fence a regional writer? | Ownership, split-brain prevention and RPO |

Assess whether the learner separates acceptance, delivery and reading; explains the scope of ordering; identifies access checks; and distinguishes illustrative objectives from actual vendor performance.

---

## 18 — Architecture Score

### Proposed evaluation rubric

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | User journeys and scope |
| Scalability | 15 | Connection, write and fan-out capacity |
| Reliability | 15 | Outbox, reconnect and recovery |
| Latency and performance | 10 | ACK, delivery and search objectives |
| Data design and consistency | 15 | Sequence, idempotency and versions |
| Security | 10 | Tenant isolation and current access |
| Cost efficiency | 10 | Transparent workload and cost model |
| Trade-off justification | 10 | Decision records |
| Observability and operations | 5 | Metrics and recovery evidence |
| **Total** | **100** | |

### Scoring guidance

- 0: Missing or technically incorrect.
- 1: Mentioned without explanation.
- 2: Partially explained.
- 3: Correct and reasonably justified.
- 4: Detailed, measurable and handles edge cases.

Weighted score = sum of (dimension score / 4 × dimension weight). Include reviewer evidence and comments. A cross-tenant leak or false durability guarantee requires remediation regardless of score.
