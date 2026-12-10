# CS-026 — Design Microsoft Teams

> **Content status:** Educational reference design. This document proposes a scalable, highly available enterprise communication and collaboration platform inspired by Microsoft Teams, supporting real-time messaging, video conferencing, meeting scheduling, file sharing and collaborative document editing; it does not claim to describe Microsoft's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 26 in Category B: Communication & Collaboration. The required structure follows the 18-section case-study template.
## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-026 |
| System name | Microsoft Teams |
| Real-world reference | Microsoft Teams (reference product, not an asserted architecture source) |
| Category | Communication & Collaboration |
| Category number | B |
| Case number | 26 |
| Difficulty | Advanced |
| Short description | Enterprise messaging, meetings and document collaboration |
| Primary users | Employees, educators, guests, administrators |
| Key concepts | Tenant isolation, WebSocket, outbox, SFU, calendar, document permissions |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-10 |

### Scope and assumptions
Proposed educational design, not Microsoft production topology. Includes tenant-scoped teams, channels, chats, meetings, screen sharing, calendar integration, search and shared documents. PSTN telephony, billing and implementing a full office editor are excluded. All scale and SLO figures are illustrative.

---

## 01 — Story

An employee signs in through their organization, posts a channel message, schedules a meeting and shares a document. A colleague reconnects after losing internet and catches up on messages. A guest waits in the meeting lobby until admitted. Two authorized employees edit the shared document through a document provider. The platform must keep one organization's data separate from another's.

### Actors

1. **Employee or educator:** Sends messages, organizes meetings and shares documents within authorized spaces.
2. **Guest:** Participates subject to the host organization's invitation, membership and meeting admission rules.
3. **Organizer:** Schedules meetings, admits participants and manages meeting controls.
4. **Tenant administrator:** Configures identity, retention, guest access and audit policies.
5. **Document and calendar providers:** Own their respective editing and calendar resources.

### Core user journey

1. An employee signs in using an organizational identity provider. The application establishes a session associated with the selected tenant.
2. The employee opens a team channel. The service checks current membership before returning history.
3. The employee sends a message with a client-generated identifier. The chat service acknowledges it only after durable storage.
4. Online colleagues receive the committed event over persistent connections. Offline colleagues retrieve missed history when they return.
5. The employee schedules a meeting. The calendar adapter records the request and reconciles the external calendar event.
6. A guest joins the lobby. Only after admission does meeting control issue credentials for the media session.
7. Participants exchange audio, video and screen-sharing tracks through a media service independently of chat.
8. Two employees open a shared file. Both the collaboration service and the document provider check authorization; the provider handles editing and version conflicts.

### Problem boundaries

A tenant represents an organization, a team groups members, and a channel organizes a conversation. A meeting is a separate resource with its own admission rules. Access to a channel does not automatically authorize access to every document or meeting linked there. This distinction is essential for enterprise collaboration. The design integrates an existing document editor rather than implementing its internal conflict-resolution algorithm.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR01 | Tenant identity, teams, membership and roles | Must |
| FR02 | Channel posts, direct chats, threads and edits | Must |
| FR03 | Live delivery and offline history sync | Must |
| FR04 | Scheduled meetings, lobby and participant controls | Must |
| FR05 | Audio, video and screen sharing | Must |
| FR06 | File sharing and provider-backed coauthoring | Must |
| FR07 | Permission-filtered search and notifications | Should |
| FR08 | Retention, audit and guest policy | Must |

Targets: 99.95% monthly chat write availability, regional p95 durable acknowledgment under 200 ms, online delivery under 500 ms, meeting join under 5 seconds under healthy conditions. These are design targets, not measured vendor performance. Per-conversation ordering; acknowledged writes survive a single replica failure.

### Non-functional requirements

| ID | Requirement | Initial target / policy |
|---|---|---|
| NFR-01 | Chat acknowledgment | Regional p95 below 200 ms at design load |
| NFR-02 | Live delivery | Regional p95 below 500 ms under healthy conditions |
| NFR-03 | Availability | 99.95% monthly chat write availability |
| NFR-04 | Durability | Acknowledged writes survive a single replica failure with a healthy quorum |
| NFR-05 | Consistency | Per-conversation order; eventual search and notification updates |
| NFR-06 | Meeting join | Under 5 seconds in healthy conditions, excluding human lobby wait |
| NFR-07 | Security | Current tenant, membership and resource authorization |
| NFR-08 | Scalability | Independently scale chat, gateways, media and integrations |
| NFR-09 | Observability | Measure latency, failures, queue age and media quality |
| NFR-10 | Accessibility | Support keyboard navigation, accessible meeting controls and provider-supported captions |

### Acceptance boundaries

A successful send means the message is durably committed, not that every recipient has read it. Live delivery and search freshness are separate objectives. A scheduled meeting may remain pending while the calendar provider is unavailable. The application must distinguish pending, confirmed and failed operations instead of presenting every request as successful. Guest admission is an authorization decision, not simply a valid meeting link.

### Out of scope for the initial version

- PSTN telephony and telephone-number management.
- Billing and full enterprise licensing.
- Implementing a complete office document editor or calendar provider.
- Unspecified global active-active writes and universal end-to-end encryption guarantees.

---

## 03 — Scale

| Assumption | Value |
|---|---:|
| Daily active users | 2 million |
| Messages/user/day | 40 |
| Messages/day | 80 million |
| Average writes/s | 926 |
| Peak writes/s (5×) | 4,630 |
| Mean online recipients | 12 |
| Peak delivery events/s | 55,560 |
| Concurrent sockets | 300,000 |
| Message size | 1 KB |
| Raw message storage/day | 80 GB |
| Raw message storage/year | 29.2 TB |
| Concurrent meeting participants | 40,000 |

Three replicas require 87.6 TB/year before indexes and backups. At 15,000 sockets per gateway, 20 gateways are the theoretical minimum; deploy 30 for headroom. At 1% attachments and 2 MB each, files add 1.6 TB/day. With 40,000 meeting participants each publishing 1 Mbps and receiving four 1 Mbps streams, aggregate media ingress is 40 Gbps and egress 160 Gbps before overhead.

### Capacity calculations

All units below are decimal unless stated otherwise. These are planning assumptions, not Microsoft measurements.

- Daily messages = 2,000,000 × 40 = 80,000,000.
- Average write rate = 80,000,000 / 86,400 = approximately 925.93 messages/sec. The rounded planning rate is 926; five times that rate is 4,630.
- Peak delivery demand = 4,630 × 12 = 55,560 events/sec. A message is stored once logically but may generate multiple online delivery events.
- At an assumed 1 KB per delivery event, peak payload bandwidth is 55.56 MB/sec or 444.48 Mbps, excluding protocol overhead.
- Gateway capacity = 30 × 15,000 = 450,000 sockets. At 300,000 connections, utilization is 66.7%. Losing ten gateways leaves exactly 300,000 nominal slots, with no spare capacity.
- Raw annual message storage = 80 GB × 365 = 29.2 TB. Three full copies require 87.6 TB before indexes, outbox records and backups.
- Attachment growth = 80 million × 0.01 × 2 MB = 1.6 TB/day, or 48 TB per 30 days before retention and replication.

### Meeting bandwidth

A selective forwarding unit (SFU) receives media tracks and forwards selected tracks to subscribers. Under the simplified workload, 40,000 participants each publish one 1 Mbps stream. Aggregate ingress is 40 Gbps. Each receives four remote streams, so egress is 160 Gbps. These values describe the entire modeled media fleet, not one SFU. The simulation's 200 Gbps egress capacity leaves 40 Gbps of nominal headroom. Doubling subscriptions to eight raises demand to 320 Gbps, exceeding capacity by 120 Gbps.

Actual media sizing must include audio, video layers, screen sharing, packet overhead, retransmissions, TURN traffic, room distribution and network variability. The model assumes sufficient peers for each subscription count. A bandwidth shortfall is not a measured packet-loss percentage.

### Questions for a production sizing exercise

- How many devices connect per user and how often do they reconnect?
- How unevenly are messages and meetings distributed among tenants?
- What are the actual attachment retention and replication requirements?
- What proportion of meeting participants publish video, share screens or require relays?
- What regional latency, residency and disaster recovery constraints apply?

---

## 04 — Naive Architecture

### Simplest viable design

The initial application owns the chat API, membership checks, persistent connections, scheduling and document-link metadata. A relational database stores authoritative records. A separate simple media relay forwards live tracks. The application delegates identity and document editing to external providers even in the prototype.

**Chat flow:** Authenticate, authorize the conversation, commit the message, acknowledge and broadcast to local connected recipients. A process failure between commit and broadcast can lose the live event, but history remains available.

**Meeting flow:** Create a meeting record, check admission policy, allocate the relay and issue session credentials. Media does not need to be stored in the message database.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

The prototype establishes resource boundaries and the user journey before introducing distributed delivery. It is easier to debug a membership check or a message transaction in one application. Its limitations become visible when persistent connections, provider calls and media demand compete for resources.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Single app | Outage affects all features | Replicated gateways and services |
| Synchronous fan-out | Slow recipients delay sender | Durable outbox and broker |
| Shared media and chat capacity | Meetings degrade messaging | Independent media plane |
| Missing tenant checks | Cross-organization disclosure | Tenant-scoped authorization |
| Stale search permissions | Unauthorized results | Query-time ACL checks |
| Duplicate calendar callbacks | Duplicate meetings | Idempotent integration worker |

### Additional bottlenecks and failure mechanisms

| Problem | Why it occurs | User/system impact | Likely improvement |
|---|---|---|---|
| Commit/broadcast gap | Process fails after database commit | Live event missing | Transactional outbox and history sync |
| Reconnect storm | Many clients reconnect after outage | Connection admission overload | Jitter, backoff and bounded catch-up |
| Hot conversation | Many writes share one sequence owner | Increased queue age | Dedicated capacity and batching |
| Provider dependency | External service times out | Scheduling or editing delayed | Explicit pending state and reconciliation |
| Slow recipient | Socket cannot drain promptly | Unbounded gateway memory | Bounded buffers and resume |
| Guest policy changes | Cached decisions become outdated | Unauthorized meeting access | Current admission checks and revocation |

A bottleneck should be diagnosed before adding servers. More gateways do not resolve a saturated message partition; more chat workers do not add SFU egress. Similarly, increasing search throughput cannot repair an incorrect authorization decision. Separate capacity and correctness problems when evaluating an architecture.

---

## 06 — Architecture Evolution

These are proposed learning stages, not a historical account of Microsoft Teams infrastructure.

### V1 — Single application and database

See `architecture.png`. Keep message and membership operations in one application and use a simple media relay. The database provides authoritative history; local broadcasts are best effort. This stage is appropriate for learning the basic API contract, but it lacks independent scaling and robust live delivery recovery.

### V2 — Replicated gateways and shared state

See `architecture-v2.png`. Place CMP-001 Load Balancer before replicated gateways. A shared session directory identifies the gateway hosting each connection. Keep authoritative messages in a replicated database. Health checks remove unhealthy targets; clients reconnect and fetch history rather than assuming a socket can be migrated transparently. A shared directory is ephemeral routing information, not the source of message durability.

### V3 — Durable event delivery

See `architecture-v3.png`. Commit the message and outbox entry in one transaction. A relay publishes committed events to a broker, and delivery workers route events to authorized online sessions. The relay may publish twice if it crashes after publication but before marking completion. Consumers therefore deduplicate by stable event identifiers. Conversation sequence numbers support ordered history; live arrival can be reordered and reconciled by the client. Search and notifications can consume events without delaying the sender.

### V4 — Independent enterprise collaboration services

See `architecture-evolved.png`. Separate policy, chat, meeting control, media, calendar and document integration responsibilities. Meeting control manages the lobby and credentials; SFUs forward media without involving the durable chat broker. The calendar adapter reconciles external events using stable operation identifiers. The document adapter checks both conversation access and provider permissions. Search and audit have separate storage and access policies. These boundaries reduce shared failure impact but require explicit service contracts and operational monitoring.

### Global evolution

See `architecture-global.png`. Regional gateways accept connections near users, while tenant home regions own authoritative chat writes. Regional media pools serve meetings according to participant location and capacity. Replication must obey tenant residency policies. During failover, fence the previous writer before promoting a standby to prevent divergent sequence allocation. Asynchronous regional replication can lose recent acknowledged writes in a regional disaster; the single-replica durability guarantee does not cover that event. Define and test recovery point and recovery time objectives before claiming regional resilience.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Edge/load balancer | TLS, routing, connection admission |
| TBD | Identity/policy | Validate identity, tenant, membership and guest rules |
| TBD | Gateway | Persistent connections and resume cursors |
| TBD | Chat service | Validate and persist messages; allocate conversation sequence |
| TBD | Message store/outbox | Atomic durable message and event commit |
| TBD | Broker/workers | Retryable fan-out, notifications and indexing |
| TBD | Meeting control | Schedule, lobby, admission and session state |
| TBD | SFU/TURN | Forward media and relay connectivity when needed |
| TBD | Calendar adapter | Idempotent calendar operations and reconciliation |
| TBD | Document adapter | Provider authorization, file metadata and version links |
| TBD | Search | Tenant-scoped index with current ACL validation |
| TBD | Audit | Protected administrative and compliance events |

Data model: Tenant(tenant_id), Membership(tenant_id, team_id, user_id, role), Conversation(tenant_id, conversation_id), Message(tenant_id, conversation_id, seq, client_id, body), Meeting(tenant_id, meeting_id, state), FileLink(tenant_id, provider_id, ACL_version). Unique sender/client_id within conversation prevents duplicate sends. Partition messages by tenant and conversation; use bounded time buckets for long histories.

### Component ID policy

CMP-001 (Load Balancer) is the only confirmed component identifier. All other components listed above remain TBD until registered in the master component index. Do not invent component IDs independently.

### Component interactions and state ownership

| State | Authoritative owner | Consistency expectation |
|---|---|---|
| Tenant membership and guest rules | Identity/policy service | Current authorization at protected operation |
| Messages and sequence | Message store | Atomic commit within conversation |
| Outbox | Message store | Same transaction as message |
| Socket routing | Gateway/session directory | Ephemeral, refreshed on reconnect |
| Meeting admission | Meeting control | Current participant state |
| Calendar event | Calendar provider and adapter mapping | Reconciled external state |
| Document content and versions | Document provider | Provider-defined editing semantics |
| Search index | Search service | Eventual freshness, current ACL check |
| Audit records | Audit service | Protected, policy-governed retention |

Use tenant identifiers in resource keys and indexes, not merely in display metadata. Partition by tenant and conversation while preserving a single logical sequence owner for each conversation. Time buckets help bound history queries but must not independently allocate conflicting sequence numbers. A document link stores a reference and permission metadata; it does not duplicate the provider's authoritative file content.

---

## 08 — Data Flow

Sign-in yields an identity token; gateway validates it and policy checks membership. Chat writes commit with outbox before acknowledgment. Workers deliver to online sockets and index asynchronously. Offline clients request history after their last sequence. Meeting control checks lobby policy and issues short-lived media credentials; media travels independently of chat. Document links are resolved through provider ACL checks. See data-flow.md for sequences.

### Flow A: Authenticate and send a channel message

1. Client signs in with the identity provider and obtains a token intended for the service.
2. Gateway validates token signature, issuer, audience and expiration, then resolves tenant context.
3. Policy service checks current membership and permission to post in the target conversation.
4. Chat service validates message size, thread reference and client-generated message ID.
5. Within one transaction, allocate a conversation sequence, insert the message and insert an outbox event. Enforce uniqueness for the tenant, conversation, sender and client ID.
6. After durable commit, return the message ID and sequence. If the response is lost, a retry with the same ID returns the existing record; conflicting payload reuse is rejected.
7. Relay publishes the committed event. Workers resolve authorized recipients and batch delivery by gateway.
8. Clients merge by message ID and version. Search and notification workers process events independently.

### Flow B: Offline synchronization

1. Client reconnects with backoff and jitter, authenticates and supplies its last synchronization cursor.
2. Gateway rechecks current membership. Revoked users receive no history.
3. Read bounded history after the cursor using an authorized query. Buffer concurrent live events during catch-up.
4. Merge history and buffered events by ID and sequence, then advance the cursor. If the cursor is too old, use a paginated authorized snapshot.

Sequence gaps may reflect deletion or access changes; a client must not assume every numeric sequence is visible. Edits and deletes carry versions so delayed events cannot overwrite newer state.

### Flow C: Schedule and join a meeting

1. Organizer submits a meeting request with an idempotency key. Meeting control checks organizer rights.
2. Calendar adapter persists the scheduling operation and calls the calendar provider. Store the provider event ID after confirmation; reconcile uncertain outcomes before retrying.
3. Attendee requests admission. Meeting control evaluates tenant, guest and lobby policy.
4. If admission is pending, return lobby state without media credentials. After admission, issue short-lived credentials scoped to the room and participant.
5. Client negotiates secure media transport. ICE selects a viable connectivity path; TURN can relay traffic when required. The SFU forwards subscribed tracks rather than storing them in chat history.
6. Meeting control and media service enforce mute, removal and screen-sharing permissions. Revoked participants must lose access to subsequent media.

### Flow D: Open and coauthor a document

1. Client opens a file link through the document adapter.
2. Policy service checks tenant and conversation access. The adapter resolves current provider permissions.
3. Only if both checks allow access does the provider establish an editing session.
4. Authorized clients submit edits directly to the provider, which owns conflict resolution and document versions.
5. If access is revoked, deny new access and rely on provider session revocation capabilities for existing sessions. If the provider is unavailable, show a temporary error rather than claiming the file was deleted.

### Flow E: Search and notifications

Committed events feed independent workers. Search candidates are tenant-scoped and checked against current permissions before snippets or counts are returned. Notifications respect membership and preferences, with minimal sensitive content in payloads. A delayed index must never be treated as an authorization authority.

### Example message record

```json
{"tenant_id":"t1","conversation_id":"c9","message_id":"m42","sender_id":"u7","client_id":"client-42","seq":42,"version":1,"body":"Meeting agenda"}
```

### Example scheduling operation

```json
{"tenant_id":"t1","meeting_id":"mt1","idempotency_key":"schedule-1","state":"pending","provider_event_id":null}
```

These are proposed teaching records, not vendor API schemas. See `data-flow.md` for the companion sequence diagrams.

---

## 09 — Failure Scenarios

| Failure | Response |
|---|---|
| Gateway crash | Reconnect with jitter and resume cursor |
| Broker unavailable | Keep durable outbox; alert on backlog age |
| Duplicate event | Deduplicate by message ID and sequence |
| SFU failure | Rejoin replacement media node; chat remains available |
| Calendar provider timeout | Retry with idempotency key and reconcile |
| Document provider unavailable | Preserve link; show temporary unavailable state |
| Region loss | Fence old writer before promotion; disclose replication lag |
| Membership revoked | Invalidate sessions and check current ACL before reads |

### Recovery validation

| Failure | Detection | User-visible outcome | Evidence of recovery |
|---|---|---|---|
| Message store quorum lost | Commit failures | New sends unavailable | Successful durable commits after restoration |
| Slow socket | Buffer limit reached | Reconnect required | History catch-up without duplicates |
| Search consumer delayed | Index lag | Recent messages absent from search | Freshness restored, permissions still enforced |
| Guest not admitted | Policy decision | Lobby wait | No credentials issued before admission |
| File access revoked | Provider ACL check | Access denied | No file content returned |

For a broker outage, committed messages remain in the outbox. At the simulation's default rate, ten seconds of outage creates 46,300 pending events. After recovery, an 8,000 events/sec broker drains 3,370 pending events per second while new writes continue. The delivery queue may temporarily grow because replay produces more fan-out than the live workload. Recovery is complete only when both queues return to their expected baseline.

A media node failure interrupts affected calls; meeting control allocates replacement capacity and clients renegotiate. Chat should continue if its dependencies remain healthy. A calendar timeout is an uncertain external outcome, so reconcile before creating another event. These distinct recovery paths are central to the design.

---

## 10 — Scaling

Scale gateways by sockets and reconnect rate; chat partitions by conversation write load; fan-out workers by queue age. Hot channels use batched recipient lookup and per-gateway delivery. Scale SFUs by bandwidth, CPU and subscription count rather than participant count alone. Separate media and chat resource pools. Keep large files outside the message database. Apply tenant quotas and backpressure to prevent noisy neighbors.

### 10× traffic

At unchanged workload ratios, peak writes become 46,300/sec and delivery demand becomes 555,600/sec. Add chat partitions, gateways and delivery workers based on measured capacity. If socket concurrency also increases tenfold, 3 million sockets require 200 gateways at the assumed maximum capacity, or 300 at the original headroom ratio. Scale search and integration workers separately. Validate that the database quorum and outbox relay can sustain the write rate.

### 100× traffic

Distribute tenants across isolated service cells and allocate dedicated partitions for hot conversations. Batch delivery per gateway and avoid storing a durable message copy for every recipient. Apply tenant quotas so one large meeting or channel does not consume the entire fleet. Allocate media pools based on regional bandwidth, packet rate and room placement rather than multiplying gateway counts alone.

### 1,000× traffic

Use regional entry points, tenant-aware placement and independent failure domains. Automate capacity admission and controlled failover. A single hot conversation still has a sequencing bottleneck; benchmark batching and dedicated capacity before relaxing ordering guarantees. Residency constraints can prevent moving a tenant to an otherwise healthy region, so failover capacity must be planned within allowed locations.

### Scaling decision checklist

Measure socket count, reconnect rate, write latency, partition skew, outbox age, delivery queue growth, media egress and provider error rates. Identify the constrained resource before scaling. Validate headroom under component loss, not just normal traffic. Keep chat, media and provider integration capacity independently adjustable.

---

## 11 — Trade-offs

Strong per-conversation ordering simplifies history but limits a hot partition. Asynchronous indexing improves write latency but search can lag. SFUs reduce client upload compared with mesh calls but consume server egress. Tenant home regions simplify residency and consistency but increase distant write latency. Provider-backed editing reduces implementation complexity but adds external dependencies.

### Decision records

| Decision | Chosen option | Benefit | Sacrifice / revisit condition |
|---|---|---|---|
| Message acknowledgment | Durable commit before ACK | Clear persistence contract | Storage latency; revisit storage capacity, not durability |
| Delivery | Transactional outbox | Recoverable publication | Additional storage and relay operations |
| Search | Asynchronous index | Independent write path | Eventual freshness; revisit freshness objective |
| Media | SFU forwarding | Lower client uplink than mesh | Server egress; evaluate subscription policies |
| Calendar | Provider adapter | Reuse existing calendar system | External dependency and reconciliation |
| Documents | Provider-backed editing | Avoid rebuilding editor | Provider availability and permission semantics |
| Regional writes | Tenant home region | Simpler ordering and residency | Remote write latency and failover complexity |

### Required decision record format

Record context, options, chosen option, rationale, gains, sacrifices and measurable conditions for revisiting the decision. For example, a provider-backed editor is appropriate when the product needs shared documents but not its own editing engine. If provider availability becomes unacceptable, assess alternative providers and migration constraints before proposing an internal editor.

---

## 12 — Cost

Illustrative monthly model: 30 gateways × $120 = $3,600; 20 chat/worker nodes × $150 = $3,000; 12 TB provisioned database × $100/TB = $1,200; 48 TB new file storage × $20/TB = $960 for one month of new files. Subtotal $8,760 excludes existing storage, replicas beyond provisioned capacity, search, media compute, backups, taxes and network. At 160 Gbps egress for 2 equivalent peak hours/day, monthly media egress is 4.32 PB (decimal); at hypothetical $0.02/GB this adds $86,400. Not a vendor quote.

### Cost categories and estimation worksheet

| Cost item | Main driver | Measurement needed |
|---|---|---|
| Gateways | Instance-hours and network | Connections and reconnect rate |
| Chat and workers | Compute and operations | Writes, delivery events, queue age |
| Message store | Capacity, replicas, IOPS | Retention, record size, write rate |
| Media | Compute and egress | Concurrent tracks, bitrate, relay traffic |
| Documents | Storage and provider charges | Retained bytes and active sessions |
| Search | Index storage and queries | Index size, freshness, query volume |
| Audit and telemetry | Ingestion and retention | Event volume and retention policy |

The original illustrative subtotal is 3,600 + 3,000 + 1,200 + 960 = 8,760 dollars per month. The 12 TB provisioned database example is not sufficient for a full year of the stated three-copy message workload; it is a separate illustrative provisioned capacity, requiring an explicit retention and overhead plan. Do not present it as the annual storage requirement.

Media transfer at two equivalent peak hours per day is 160 Gbps / 8 × 7,200 seconds × 30 = 4,320,000 GB, or 4.32 PB. Multiplying by the hypothetical 0.02 dollars/GB gives 86,400 dollars. This is a sensitivity example, not a measured monthly bill. Media utilization and actual provider transfer pricing can substantially change the result.

Use selected provider, region, currency, date and pricing source for a real estimate. Avoid double-counting managed replication or provider-included storage. Include existing retained files, backup storage, cross-region traffic and integration charges separately.

---

## 13 — Security

Use organization identity, short-lived tokens, least privilege and server-side tenant checks on every resource. Encrypt transport and storage; do not claim all meetings or chats are end-to-end encrypted. Enforce guest/lobby policies, signed short-lived file access, malware scanning, retention and audit controls. Avoid message bodies and tokens in logs. Validate provider callbacks and enforce tenant-specific data residency. Test cross-tenant access denial and revoked permissions.

### Threats and controls

| Threat | Mitigation |
|---|---|
| Cross-tenant resource access | Tenant-scoped keys and server-side authorization on every operation |
| Stale channel membership | Invalidate cached decisions and recheck protected reads and delivery |
| Unauthorized guest media | Lobby admission and short-lived room-scoped credentials |
| Duplicate external callbacks | Validate authenticity and use idempotent reconciliation |
| Private file disclosure | Current provider ACL check and short-lived scoped access |
| Search leakage | Authorize candidates before returning snippets or aggregates |
| Excessive traffic | Tenant quotas, rate limits and bounded queues |
| Credential exposure | Managed secrets, rotation and redacted telemetry |

### Validation rules

Validate token issuer, audience, expiry and tenant context. Never trust a tenant identifier merely because it appears in a client request. Check conversation membership and resource ownership before writes, reads, subscriptions and search. Verify meeting admission independently of chat membership. Apply both platform and provider authorization to file access. Audit privileged changes without collecting unnecessary message bodies or tokens. Retention, legal holds and residency require explicit organizational policy; do not assume that ordinary deletion overrides a legal hold.

Transport encryption and encryption at rest are distinct from end-to-end encryption. The proposed server-readable search architecture does not establish universal E2EE. Any such feature requires a separate protocol and threat model.

---

## 14 — Observability

Measure durable acknowledgment p95, online delivery lag, oldest outbox age, reconnect rate, search freshness, meeting join success, media packet loss/jitter and SFU egress. Track calendar reconciliation failures and authorization denials without logging sensitive content. Alert on SLO burn rate and regional replication lag. Use correlation IDs across chat and integration workflows.

### Metrics

| Metric | Type | Why it matters |
|---|---|---|
| `chat_send_latency_ms` | Histogram | Durable acknowledgment performance |
| `chat_write_errors_total` | Counter | Write reliability |
| `active_sockets` | Gauge | Gateway capacity |
| `outbox_oldest_age_seconds` | Gauge | Publication delay |
| `delivery_queue_depth` | Gauge | Fan-out saturation |
| `meeting_join_latency_ms` | Histogram | Admission and connection performance |
| `sfu_egress_bps` | Gauge | Media bandwidth saturation |
| `media_packet_loss_ratio` | Derived | Observed media quality |
| `calendar_reconciliation_errors_total` | Counter | Integration reliability |
| `search_index_lag_seconds` | Gauge | Search freshness |

### Logs, traces and alerts

Use opaque request and event identifiers to correlate gateway, policy, store and worker activity. Record outcomes and timing, not message bodies, file content or credentials. Track media packet loss and jitter using actual media telemetry, not a queue model. Avoid unbounded user or conversation labels in metrics. Alert on sustained chat SLO violations, growing outbox age, low healthy gateway capacity, media egress saturation and failed provider reconciliation. Validate alert thresholds with load tests and distinguish a legitimate authorization denial from an infrastructure failure.

---

## 15 — Simulation

Animate message persistence, outbox delivery, meeting media and provider calls independently. Learners vary traffic, recipients, gateways, media subscriptions and failures. Show queue growth, bandwidth shortfall and denied operations; do not invent latency from utilization. See simulation-spec.md.

### Initial simulation controls

The following defaults are from `simulation-spec.md`; the companion specification remains authoritative for ranges and implementation.

| Control | Default | Unit |
|---|---:|---|
| sends | 4,630 | messages/sec |
| recipients | 12 | recipients/message |
| sockets | 300,000 | connections |
| gateways | 30 | instances |
| socketCapacity | 15,000 | sockets/gateway |
| writeCapacity | 8,000 | writes/sec |
| brokerCapacity | 8,000 | events/sec |
| deliveryCapacity | 80,000 | deliveries/sec |
| participants | 40,000 | participants |
| subscriptions | 4 | streams/participant |
| bitrate | 1 | Mbps/stream |
| mediaCapacity | 200 | Gbps |

Boolean controls: brokerDown, mediaDown and providerDown default to false; tenantAllowed, guestAdmitted and fileAllowed default to true.

### Model equations

Use deterministic one-second ticks. Accepted writes = min(sends, writeCapacity) when tenantAllowed, otherwise zero. Rejected writes = sends minus accepted. Outbox available = prior outbox + accepted. Published = zero during broker outage, otherwise min(outbox available, brokerCapacity). Next outbox = outbox available minus published. Delivery available = prior delivery queue + published × recipients. Delivered = min(delivery available, deliveryCapacity). Next delivery queue = delivery available minus delivered.

Socket utilization = sockets / (gateways × socketCapacity). Excess sockets = max(0, sockets − gateways × socketCapacity). This is a separate capacity indicator, not an automatic reduction in accepted writes in this model.

Media ingress = participants × bitrate / 1,000 Gbps. Requested egress = participants × subscriptions × bitrate / 1,000 Gbps. Available egress is zero during media outage, otherwise min(requested egress, mediaCapacity). Shortfall = requested minus available. Guest admission is a sample join, not a multiplier on existing participants. File access succeeds only when tenantAllowed and fileAllowed are true and providerDown is false.

### Experiments and expected outcomes

| Scenario | Expected result |
|---|---|
| Defaults | 4,630 accepted writes; 55,560 deliveries per tick; 160 Gbps requested media egress |
| Busy channel, recipients=120 | Delivery backlog grows 475,600 per tick |
| Broker outage for 10 ticks | Outbox grows 46,300; durable acknowledgments retained |
| Broker recovery | Outbox drains 3,370 per tick while backlog permits |
| Subscriptions=8 | 320 Gbps demand; 120 Gbps shortfall |
| Media outage | Zero available media egress; chat model unchanged |
| Gateways=15 | 75,000 excess sockets |
| Tenant denied | Zero new accepted writes; file denied |
| Guest lobby | No credentials for sample guest |
| File revoked | File denied despite existing link |
| Provider outage | Temporary file unavailability; chat continues |

### Acceptance checks

Reset clears queues and counters. Cumulative accepted writes equal cumulative published events plus outbox backlog. Cumulative generated delivery events equal delivered events plus delivery backlog. Queues never become negative. Zero traffic and zero media capacity yield finite outputs. Do not infer measured latency or packet loss from the deterministic model. Existing queued events are abstracted by the fixed recipient parameter; production delivery must recheck permissions.

---

## 16 — Design Challenge

A company-wide meeting starts while a busy channel receives ten times normal fan-out. Keep chat available, respect guest permissions and handle a failed SFU. Learner chooses gateway count, worker capacity, media subscription limits and recovery strategy. Evaluate backlog, media shortfall, access correctness and durable acknowledgments.

### Learner deliverables

1. Functional and non-functional requirements with explicit assumptions.
2. Architecture diagrams showing separate chat, meeting control, media and provider paths.
3. Message, meeting and document-link schemas and API contracts.
4. Send, reconnect, meeting admission and file-access sequences.
5. Capacity estimates for gateways, fan-out and media egress.
6. Failure timeline for broker and SFU outages, including recovery metrics.
7. Tenant isolation, guest access and provider permission tests.
8. Cost model and trade-off decision records.

### Evaluation prompts

Explain why increasing chat workers does not resolve media bandwidth saturation. Calculate the backlog when recipient count increases from 12 to 120 at baseline sends. Show that guest admission is independent of a chat link and that a revoked document cannot be opened merely because the link remains visible. Demonstrate recovery without falsely acknowledging uncommitted messages. State what the simulator does not model.

---

## 17 — AI Interview

### Interviewer question bank

| ID | Difficulty | Question | What a strong answer should cover |
|---|---|---|---|
| Q01 | Beginner | What is a tenant? | Organization boundary and scoped resources |
| Q02 | Beginner | Why use WebSockets? | Persistent live updates and reconnect |
| Q03 | Beginner | What does a durable ACK mean? | Committed message, not recipient read |
| Q04 | Intermediate | Why use an outbox? | Atomic message/event persistence and retry |
| Q05 | Intermediate | How does offline sync work? | Authorized cursor history and deduplication |
| Q06 | Intermediate | Why separate media and chat? | Distinct durability, latency and bandwidth |
| Q07 | Intermediate | How does an SFU scale? | Subscriptions, bitrate and egress |
| Q08 | Intermediate | How does a guest join? | Lobby policy and scoped credentials |
| Q09 | Advanced | How prevent search leakage? | Tenant scope and current ACL checks |
| Q10 | Advanced | How reconcile calendar timeouts? | Stable operation ID and provider state |
| Q11 | Advanced | Who owns document conflicts? | Provider-backed editing and permissions |
| Q12 | Advanced | How handle regional failure? | Fencing, replication lag and explicit recovery objectives |

### Follow-up evaluation dimensions

Clarify assumptions, separate required and optional behavior, quantify capacity, explain state ownership, identify failure boundaries, justify trade-offs and avoid unsupported claims about Microsoft infrastructure.

---

## 18 — Architecture Score

### Proposed evaluation rubric

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | User journeys and constraints |
| Scalability | 15 | Capacity and partition plan |
| Reliability | 15 | Durable writes and recovery |
| Latency and performance | 10 | Chat and meeting objectives |
| Data design and consistency | 15 | State ownership, ordering and versions |
| Security | 10 | Tenant, guest and document authorization |
| Cost efficiency | 10 | Transparent workload and cost model |
| Trade-off justification | 10 | Alternatives and decision records |
| Observability and operations | 5 | Metrics, alerts and recovery tests |
| **Total** | **100** | |

### Scoring guidance

- 0: Missing or technically incorrect.
- 1: Mentioned without explanation.
- 2: Partially explained.
- 3: Correct and reasonably justified.
- 4: Detailed, measurable and handles edge cases.

Weighted score = sum of (dimension score / 4 × dimension weight). Record evidence and reviewer comments. Do not assign a measured score without testing. Cross-tenant disclosure or false durability claims require remediation regardless of score.

### Evidence boundary

See `references.md` for the supplied Microsoft Learn, IETF and W3C reference register. Its access dates and reviewer status remain pending. This revision aligns with the supplied data-flow and simulation specifications; additional architectural explanations are proposed educational design decisions, not verified production topology.

