# CS-031 — Design In-App Notification System

> **Content status:** Educational reference design. This document proposes a scalable, highly available in-app notification system supporting real-time notification delivery, persistent notification storage, unread notification counts, read and unread status management, user preferences, notification categorization and multi-device synchronization; it does not claim to describe any vendor's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 31 in Category B: Communication & Collaboration. The required structure follows the 18-section case-study template.

## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-031 |
| System name | In-App Notification System |
| Real-world reference | GitHub notifications, social and collaboration app inboxes |
| Category | COMMUNICATION & COLLABORATION |
| Category number | B |
| Case number | 31 |
| Difficulty | Advanced |
| Short description | Durable personalized notification inbox with live updates and synchronized read state |
| Primary users | Application users, developers, operations teams |
| Key concepts | Outbox, fan-out, WebSocket, cursor pagination, deduplication, unread counters |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-10 |

### Scope and assumptions
Design a multi-tenant notification inbox for authenticated users. Push, SMS and email are excluded. Live signals are hints; the persisted inbox is authoritative. All targets and capacity estimates are illustrative.

## 01 — Story
A teammate mentions a student in a project discussion. The application emits an event, the notification service checks membership and preferences, saves an inbox item and signals connected devices. The bell count increases. Reading the item on a laptop updates the phone too. A disconnected device catches up from the inbox when it returns.


### User journey and correctness boundaries

Consider a project workspace with three members. When a comment mentions two of them, the project service first commits the comment and its event. The notification service is not responsible for committing the comment itself. It consumes the event, determines which members are eligible and creates one personalized item for each eligible recipient. The actor need not receive their own mention unless product policy explicitly allows it.

One recipient has a laptop and phone connected. Both receive a lightweight version hint, but there is only one stored item and one unread increment. The other recipient is offline and receives no hint. When that recipient opens the application later, the inbox API returns the persisted notification. A hint is therefore an optimization of discovery, not evidence that a user saw or read an item.

Reading an item on the laptop changes server-side state. The phone receives a new version hint and fetches the change. If the phone also submits a read request, the operation is a no-op because the item is already read. If workspace access is subsequently revoked, the API must deny access to the notification content even if a previously generated hint or cached item remains on a device.

The learning objective is to separate three different guarantees: reliable event ingestion, durable personalized inbox state and best-effort live delivery. The design does not include OS-level push, SMS or email; those are separate case studies.

## 02 — Requirements
| ID | Requirement | Priority |
|---|---|---|
| FR01 | Accept authenticated events with stable event IDs | Must |
| FR02 | Resolve authorized recipients and preferences | Must |
| FR03 | Persist at most one inbox item per logical recipient, with eventual creation for eligible durable jobs | Must |
| FR04 | List notifications with cursor pagination | Must |
| FR05 | Mark individual items read and synchronize across devices | Must |
| FR06 | Mark all items read through a captured sequence watermark | Must |
| FR07 | Deliver live hints to connected sessions | Must |
| FR08 | Group related items and expire old entries | Should |

Targets: 99.95% inbox API availability, p95 list latency below 200 ms, p95 event-to-inbox below 2 seconds at healthy load. Live hints are best effort; durable inbox writes are not.


### Non-functional requirements

| ID | Requirement | Illustrative target or invariant |
|---|---|---|
| NFR01 | Availability | 99.95% monthly inbox API availability |
| NFR02 | Read latency | Regional p95 list latency below 200 ms |
| NFR03 | Processing latency | p95 event-to-inbox below 2 seconds for eligible ordinary events at healthy load |
| NFR04 | Durability | Acknowledged inbox commits survive one storage replica failure |
| NFR05 | Consistency | Atomic item, unread counter and change record mutations within one inbox |
| NFR06 | Isolation | No cross-tenant or cross-recipient content disclosure |
| NFR07 | Recovery | Reconnect via retained change cursor or authorized snapshot |
| NFR08 | Retention | Illustrative 30-day item retention; separate change and deduplication horizons |

Availability is measured over eligible API requests, with explicit treatment of client errors. A 99.95% time-based availability equivalent is 21.6 minutes in a 30-day month; request-based SLOs instead use an error budget of 0.05% of eligible requests. Neither guarantees uninterrupted service for each user. The event-to-inbox clock begins at durable source commit and ends at recipient inbox commit, not at WebSocket receipt. Large campaigns should have separate completion objectives so that a million-recipient announcement does not obscure personal mention latency.

Read state is authoritative on the server. The initial scope includes marking individual items read and read-all; an explicit mark-unread operation is a proposed extension and must use the same conditional transaction rules. Grouping changes presentation, not the underlying item count. Preference changes suppress future creation; authorization revocation additionally restricts existing content.

## 03 — Scale
Assume 5 million daily active users, 20 million source events/day, average three eligible recipients/event. 60 million inbox items/day = 694.44/s average, 6945/s rounded peak at 10x. At 512 bytes/item, 30.72 GB/day; 30 days = 921.6 GB raw, 2.7648 TB (approximately 2.765 TB) with three replicas, excluding indexes. Assume 500,000 simultaneous sockets and two sessions per online recipient. At 40% online recipients, peak live hints ≈ 5556/s. At 256 bytes/hint, payload bandwidth ≈ 1.42 MB/s, excluding transport overhead.


### Workload derivation and headroom

| Metric | Calculation | Result |
|---|---|---:|
| Average source events/s | 20,000,000 / 86,400 | 231.48 |
| Rounded peak events/s | ceil(231.48 × 10) | 2,315 |
| Peak unique jobs/s | 2,315 × 3 | 6,945 |
| Replay jobs/s (simulation default) | floor(6,945 × 0.1) | 694 |
| Total write attempts/s | 6,945 + 694 | 7,639 |
| Spare write attempts/s | 10,000 − 7,639 | 2,361 |
| Peak live hints/s | floor(6,945 × 0.4) × 2 | 5,556 |
| Hint payload bandwidth | 5,556 × 256 bytes | 1.422 MB/s |
| Monthly replicated item bytes | 60M × 512 × 30 × 3 | 2,764.8 GB |

All units are decimal. The source rate is rounded before recipient expansion to match the simulation. The 10% duplicate fraction is a simulation assumption, not a measured production replay rate. Duplicate attempts consume worker and database capacity but do not create additional items. The 512-byte record excludes secondary indexes, change logs, counters, replication protocol overhead and backups. Payload bandwidth excludes framing, TLS, heartbeats and read-state hints.

At 20,000 sockets per gateway, 25 instances are the theoretical minimum. A proposed fleet of 32 provides 640,000 nominal slots, or 78.125% utilization at 500,000 connections. Losing one instance leaves 620,000 nominal slots; regional placement and reconnect load still require testing. If every connected client polls every ten seconds, the API sees 50,000 requests/s. If a hypothetical 10% reconnect within one minute, catch-up alone adds about 833 requests/s before pagination. These scenarios are independent of the simulation's 2,000 read actions/s, which model read-state mutations rather than list requests.

For a hypothetical worker sustaining 500 write attempts/s, 16 workers cover the 7,639 attempts/s baseline and 20 provide 10,000 attempts/s. This is an illustrative sizing assumption, not a benchmark. Database capacity, broker capacity and audience lookup may constrain throughput before worker CPU does.

## 04 — Naive Architecture
A single application server writes notifications to SQL and clients poll every ten seconds. This is easy to debug and sufficient for a small community. At 500,000 clients, polling alone produces 50,000 requests/s even when nothing changes.


### Initial request path — `architecture.png`

The producer calls a notification function inside the same application. The function looks up recipients, inserts SQL rows and returns. A client periodically requests its latest notifications and unread count. A simple composite index on recipient and creation order can support small inboxes, and a uniqueness constraint is useful even in this early version.

This architecture has few moving parts and is appropriate for a prototype with limited audience sizes. Its weaknesses appear when a source action must wait for thousands of inserts, or when a notification insert is performed separately from the source commit. A crash between those operations can lose an event. A database transaction can solve the problem if both records share the same database, but synchronous expansion still increases source latency. Polling also creates traffic even when the inbox is unchanged. The initial design is a teaching baseline, not a recommendation to discard relational databases.

## 05 — Problems
Synchronous audience expansion delays the source action; polling wastes resources; duplicate events inflate counts; reconnect storms overload reads; a popular workspace creates hot partitions; stale permissions can reveal sensitive previews. Concurrent read operations can decrement a counter twice.


| Bottleneck | Observable symptom | Design response |
|---|---|---|
| Synchronous fan-out | Source action latency grows with audience | Durable source outbox and asynchronous jobs |
| Dual write | Committed comment has no notification event | Atomic business action and outbox |
| Polling | High idle read traffic | Version hints and cursor catch-up |
| Duplicate replay | Multiple items or inflated unread count | Unique key and conditional transaction |
| Concurrent reads | Counter underflow | Update only on actual unread-to-read transition |
| Hot workspace | Personal mentions wait behind announcements | Paged expansion and fair priority lanes |
| Stale access | Revoked content remains visible | Current authorization on reads and invalidation |
| Slow socket | Unbounded gateway memory | Bounded buffers, coalescing and reconnect |

A broker's delivery acknowledgment is not a database commit. If a worker acknowledges before storing an item, a crash may permanently lose the notification. If it acknowledges after commit, a crash between commit and acknowledgment causes replay instead. The latter is safe when the database enforces uniqueness. Similarly, a cache-only counter may diverge after a crash; a durable transactional counter is preferred for the baseline. Each improvement should address a specific failure mode rather than introducing distributed services solely for complexity.

## 06 — Architecture Evolution
V1 single server and polling. V2 stateless API replicas behind a load balancer with shared inbox storage. V3 transactional source outbox, durable event broker and idempotent fan-out workers. V4 partitioned inbox, transactional unread counts, preference and authorization checks, live gateway and reconciliation. V5 regional gateways and home-region ownership of each inbox, replicated durable state and fenced failover.


### Stage-by-stage design

| Stage | Existing diagram filename | Main architectural change |
|---|---|---|
| V1 | `architecture.png` | Single application, database and polling |
| V2 | `architecture-v2.png` | Load-balanced stateless API replicas |
| V3 | `architecture-v3.png` | Durable outbox, broker and fan-out workers |
| V4 | `architecture-evolved.png` | Partitioned inbox, counters, live gateway and reconciliation |
| V5 | `architecture-global.png` | Regional gateways and fenced inbox ownership |

**V2 — Scale API reads.** Route authenticated requests to healthy API replicas. Keep session-independent inbox state in shared storage; do not maintain unread counts in individual API processes. Replication improves availability, but stale read replicas can return outdated counts. Route read-after-write requests to the authoritative owner or use a version barrier.

**V3 — Decouple the source action.** The producer writes the business action and outbox event in one local transaction. A relay publishes committed events and retries until acknowledged. Fan-out expands audiences into bounded recipient pages and durably checkpoints progress. Replaying a page is safe because recipient keys are stable. This separates source latency from audience size, but introduces eventual notification creation and requires queue monitoring.

**V4 — Make the inbox authoritative.** Partition by tenant and recipient, keeping item state, counter and change outbox within one transaction boundary. A separate relay publishes version hints to a session directory and gateway fleet. A disconnected client uses a change cursor, not a gateway replay buffer, to recover. Preference and permission services are consulted at creation and access as appropriate. Retention and reconciliation are independent background workloads.

**V5 — Regional resilience.** Gateways may be near users while each inbox has a single logical write owner. Route mutations to the home region and replicate durable state. On failover, acquire a new ownership epoch and reject writes from the previous owner. Asynchronous cross-region replication may lose recently acknowledged changes during a regional disaster; a zero regional RPO would require stronger cross-region durability before acknowledgment and higher latency. The single-replica guarantee does not imply zero regional RPO.

The diagram filenames refer to the existing companion assets; the prose describes proposed logical stages rather than asserting specific vendor deployments.

## 07 — Components
| Component | Responsibility |
|---|---|
| Event ingress | Authenticate producer, validate schema and event ID |
| Outbox relay | Publish committed source events at least once |
| Broker | Buffer events and recipient jobs |
| Fan-out workers | Resolve audience in pages, check access and preferences |
| Inbox store | Unique tenant/user/event/type key, monotonic user sequence, read state |
| Counter | Transactionally update unread total with inbox mutation |
| Change relay | Publish committed inbox changes to session routing |
| WebSocket gateway | Authenticate sessions and send versioned hints |
| Inbox API | Cursor reads, read mutations and reconnect catch-up |
| Retention worker | Delete expired items and adjust unread totals |


### Data model and transaction boundary

| Record | Key and important fields |
|---|---|
| Event | tenant, event_id, type, actor, object, created_at |
| Inbox item | tenant, user, sequence, event_id, type, read_at, expires_at |
| Unique constraint | tenant, user, event_id, type |
| Counter | tenant, user, unread_count, version |
| Change log | tenant, user, change_sequence, item_id, operation |
| Preference | tenant, user, category, enabled |
| Proposed fan-out checkpoint | tenant, event_id, page cursor, status |
| Proposed session directory | tenant, user, session_id, gateway_id, lease expiry |

These fields follow `data-flow.md`; checkpoint and session records are implementation extensions. The inbox sequence identifies creation order; change_sequence advances for every mutation including reads and deletions. They must not be treated as interchangeable. A notification ID can be an opaque identifier derived from the unique key or stored separately. An index on (tenant, user, sequence descending) supports stable pagination; an unread index may support reconciliation and read-all at additional write cost.

Only CMP-001 (Load Balancer) is confirmed in the supplied metadata. Other component IDs remain TBD rather than inventing catalogue mappings. The load balancer handles API routing and WebSocket upgrades; the gateway owns transient sockets, not authoritative read state. The counter is a logical responsibility colocated with the inbox transaction, not a separate remote counter service that would reintroduce dual writes.

A proposed transaction for a recipient job is:

```text
BEGIN
  lock or serialize the recipient inbox state
  insert item if unique recipient-event key is absent
  if inserted:
    allocate creation sequence
    increment unread count
    append change record and change outbox
COMMIT
acknowledge recipient job
```

The implementation must enforce uniqueness atomically rather than relying on a prior existence check. Sequence gaps are acceptable if cursor semantics handle them; ordering is per inbox. A durable deduplication tombstone or bounded replay horizon is needed after item expiry so that a delayed replay does not resurrect an expired notification. Store only the minimum object reference and preview necessary for the feature.

## 08 — Data Flow
Producer commits business action and outbox together. Relay publishes event; worker resolves recipients and commits item, counter and change outbox in one transaction. A duplicate key produces no second increment. Gateway sends a version hint after commit. Client fetches authorized content using GET /notifications?before=cursor; GET /notifications/changes?after=sequence returns changes or requires full resync when history is unavailable. PATCH /notifications/{id}/read is idempotent. POST /notifications/read-all captures a sequence watermark and affects only items at or below it. Recheck access on reads; hide revoked content and reconcile counters.


### API contracts and synchronization

| Operation | Proposed behavior |
|---|---|
| Producer event ingestion | Validate producer identity, schema and stable event ID; acknowledge durable acceptance only |
| `GET /notifications?before=cursor` | Return authorized items in descending creation order and opaque next cursor |
| `GET /notifications/changes?after=sequence` | Return ordered mutations and next change cursor, or resync-required |
| `PATCH /notifications/{id}/read` | Conditionally mark read; return authoritative count and version |
| `POST /notifications/read-all` | Capture creation watermark and mark eligible older items read |

**Creation flow.** The source transaction commits the business action and outbox. The relay publishes the event at least once. Workers resolve eligible recipients in pages, check preferences and membership, then commit each recipient item with counter and change record. Acknowledge work only after the durable recipient commit or after a durable handoff to recipient jobs. The change relay routes a version hint to connected sessions. Clients never access the database directly.

**Individual read.** Suppose unread_count is 7 and two devices concurrently mark item 42 read. The first transaction changes read_at from null and decrements the count to 6. The second sees an already-read item and makes no decrement. Both can return the current version and count. If mark-unread is added, it increments only on a real read-to-unread transition. Concurrent operations are serialized by the inbox owner; an optional expected version can reject stale conflicting actions.

**Read-all race.** Capture maximum creation sequence 100 when the operation starts. A new notification with sequence 101 arrives before the operation completes. Only unread items with sequence at or below 100 are affected. For small inboxes this can be a single transaction. Large inboxes may need bounded batches with a persisted watermark and explicit in-progress status; retries must reuse the original watermark, not capture a new one. The count must reflect actual transitions, not blindly reset to zero.

**Reconnect.** Subscribe to hints before catch-up, fetch changes after the last applied change cursor, and coalesce hints received during the fetch. Apply changes idempotently by item ID and version. If the cursor is too old, obtain an authorized snapshot with a consistent change watermark and resume from that watermark. A paginated snapshot needs a stable snapshot boundary or equivalent versioned reconciliation so changes during paging are not missed. Deletion and permission invalidation produce tombstones or a resync signal. An opaque pagination cursor should be bound to tenant, recipient and query filters; it is not an authorization credential.

The companion `data-flow.md` specifies ingestion, read synchronization and offline recovery sequences. These API contracts expand those flows without changing their durable-versus-transient boundary.

## 09 — Failure Scenarios
| Failure | Recovery |
|---|---|
| Broker unavailable | Keep committed source outbox and retry with backoff |
| Worker crash after commit | Redelivery hits unique key; no extra count |
| Gateway unavailable | Inbox remains durable; reconnect fetches missed changes |
| Database unavailable | Do not acknowledge recipient job until durable commit |
| Counter drift | Recompute from unread visible items using versioned reconciliation |
| Permission revoked | Invalidate affected items and deny content at read time |
| Region outage | Promote replica only with fencing; disclose replication lag |


### Quantified recovery and consistency checks

At the simulation default of 7,639 generated attempts/s, a 30-second broker outage accumulates 229,170 source jobs if arrivals remain constant. With 10,000 jobs/s fan-out and write capacity after recovery, the ideal net drain is 2,361 jobs/s; ceil(229,170 / 2,361) = 98 seconds. This assumes both stages remain healthy, no additional retry amplification and no other bottleneck. The backlog is durable; live hints may arrive late or be dropped.

If the write store is unavailable, fan-out can continue only while durable write-queue capacity remains. Apply backpressure before storage limits are reached. A failed transaction cannot increment the unread count or emit a committed change. If a gateway fails, the durable pipeline continues; clients reconnect with jitter and recover from their change cursor.

Counter reconciliation must not overwrite concurrent updates. Read the authoritative count and its version from a consistent snapshot, recompute unread eligible items, then conditionally repair only if the version is unchanged. Otherwise retry or serialize the repair. Authorization changes may make a stored counter temporarily stale until invalidation is processed; content access must still be denied immediately by current authorization checks. Expose a reconciled visible count when strict visibility is required.

Regional recovery requires a tested ownership lease or fencing mechanism, replication position checks, routing updates and replay. Proposed recovery objectives must be validated by drills; no numeric regional RPO or RTO is guaranteed by the supplied reference.

## 10 — Scaling
Partition inboxes by tenant and user hash; maintain per-user ordering, not global ordering. Paginate large audiences and throttle noisy tenants. Scale fan-out by oldest job age and gateway fleet by sockets and egress. Use bounded client buffers and jittered reconnects. For exceptionally large audiences, consider shared announcement records with per-user read state, accepting more expensive reads.


### Partitioning, fairness and gateway sizing

Hash the tenant and recipient together to distribute ordinary inboxes while preserving local transactions. Partition broker recipient jobs by the same logical inbox key where practical. A single unusually active inbox can still become hot; isolate it, rate-limit its producers and batch compatible operations. Splitting one inbox across independent writers complicates ordering and counters and is not the baseline design.

Large audiences are expanded using durable pages rather than materializing a million jobs in memory. Use stable audience semantics (for example, a snapshot of candidate membership followed by current authorization checks). Store progress only after durable handoff. Reserve capacity for personal mentions and use weighted fair scheduling across tenants; unused reserved capacity may be borrowed if it can be reclaimed promptly.

At the default write capacity, a million extra unique jobs would take at least ceil(1,000,000 / 2,361) = 424 seconds to drain using spare capacity, ignoring replay and assuming normal load continues. With 10% extra replay jobs, the ideal lower bound becomes ceil(1,100,000 / 2,361) = 466 seconds. The fan-out stage must have equivalent spare capacity. These are planning estimates, not campaign completion guarantees.

Gateway autoscaling should consider active connections, connection establishment rate, memory, outbound bytes and slow-client buffers. Coalesce hints to the latest version and drop them when buffers fill; never drop durable inbox records to protect a socket. Reconnect backoff and jitter spread authentication and snapshot reads over time. A shared announcement record with per-user read state may reduce write amplification for very large audiences, but requires a different counting and access model and is not included in the existing simulation.

## 11 — Trade-offs
Fan-out on write gives fast personalized reads but duplicates storage; fan-out on read saves writes but complicates unread counts. WebSocket reduces polling but needs connection management. Transactional counters provide consistency at extra write cost. Grouping reduces clutter but must not silently change read semantics: count unread underlying items, not visual groups.


| Decision | Benefit | Cost or limitation |
|---|---|---|
| Fan-out on write | Fast personalized reads and simple per-user counters | Storage and write amplification |
| Fan-out on read | Less duplicated announcement content | Expensive eligibility checks and unread computation |
| Transactional counter | Prevents duplicate increments and decrements | Additional write contention per inbox |
| WebSocket hints | Low idle polling load | Persistent connection operations and reconnect storms |
| Cursor change log | Efficient offline recovery | Retention and snapshot complexity |
| Home-region ownership | Simple local consistency | Remote mutation latency and failover coordination |
| Grouped presentation | Reduces visual clutter | Must preserve underlying read semantics |

The proposed baseline selects fan-out on write for ordinary personalized notifications. It uses WebSocket only as a signal, so reliability does not depend on the gateway. Strong local transactions are justified by the user-visible unread count; global ordering is unnecessary. A hybrid announcement design is an optional extension, not a requirement. Prefer a simpler polling architecture at small scale if measured load and product latency requirements permit it.

## 12 — Cost
Illustrative monthly storage at $0.10/GB for 2765 GB = $276.50; 20 workers at $80/month = $1600; 25 gateway instances at $100/month = $2500; broker and API budget $1500. Subtotal $5876.50/month before network, backups, indexes, monitoring and taxes. Gateway assumption 20,000 sockets/instance requires load testing and spare capacity. Prices are hypothetical, not quotes.


### Cost model and exclusions

| Item | Assumption | Monthly estimate |
|---|---|---:|
| Replicated item storage | 2,765 GB × $0.10 | $276.50 |
| Workers | 20 × $80 | $1,600 |
| Baseline gateways | 25 × $100 | $2,500 |
| Broker and API | Illustrative budget | $1,500 |
| Baseline subtotal | Sum | $5,876.50 |
| Additional gateway headroom | 7 × $100 | $700 |
| Proposed 32-gateway subtotal | Baseline + headroom | $6,576.50 |

The baseline is preserved from the supplied document, but 25 gateways provide no nominal socket headroom. The revised fleet is a proposed alternative, not a change to simulation defaults. The storage calculation represents a rolling 30-day footprint, not a new 30-day charge accumulated every month. Indexes, change logs, deduplication tombstones, backups, database compute, cross-region replication, observability and network charges are excluded. Avoid double-counting replicas if a managed storage price already includes replication.

At 60 million items/day, a 30-day month creates 1.8 billion items. The baseline subtotal corresponds to approximately $3.26 per million created items, but this is not a fully loaded unit cost. Actual cost depends on retention, audience size, read amplification and regional deployment. Measure cost per million durable items, per million API reads and per concurrent socket-hour separately.

## 13 — Security
Authenticate producers and users, scope every query by tenant and recipient, validate source object access, sanitize text and deep links, avoid sensitive previews in live hints, encrypt transport and storage, limit event rates, enforce retention and deletion, and audit administrative changes. Preferences must be checked before creation; revoked permissions must also be enforced on reads.


### Threat model and controls

| Risk | Control |
|---|---|
| Forged producer event | Service identity, scoped credentials and schema validation |
| Cross-tenant item access | Derive tenant and recipient from authenticated context; object-level checks |
| Revoked workspace membership | Current authorization on reads and invalidation events |
| Sensitive preview leakage | Minimal hints, restricted previews and cache clearing |
| Unsafe deep link | Allowlisted application routes and authorization at destination |
| Event flooding | Per-producer and tenant quotas, bounded payloads and audit |
| Replay | Stable event IDs, uniqueness and bounded deduplication retention |

Encrypt transport and storage, rotate credentials and avoid logging notification bodies or sensitive object identifiers unnecessarily. Treat producer-supplied text as untrusted and render it safely. A WebSocket session must be authenticated and subject to expiry and revocation; a client cannot subscribe to arbitrary recipient channels. Authorization must be checked again when the client follows a deep link. Preferences are not a substitute for access control. A user may disable a category while retaining legitimate access to the underlying object.

Retention deletion must remove or invalidate related cached content and update unread counts atomically when an unread item is removed. Audit administrative access and deletion without retaining unnecessary private content. Test cross-tenant access, revoked membership, malformed cursors and duplicate read requests before deployment.

## 14 — Observability
Track event acceptance, outbox age, fan-out lag, duplicate rate, inbox commit latency, counter drift, socket count, reconnect rate, hint drops and authorization denials. Trace using event ID without logging message content. Alert on sustained lag above the two-second target or growing oldest job age.


| Metric | Interpretation |
|---|---|
| Event-to-inbox p95 | Durable processing latency, separate from live delivery |
| Oldest source and write job age | Backlog health at each stage |
| Unique commits and duplicate suppressions | Replay behavior and useful throughput |
| Unread reconciliation mismatch | Counter correctness and repair workload |
| List latency and error rate | Inbox API SLO |
| Active sockets and reconnect rate | Gateway capacity and churn |
| Delivered/dropped hints | Best-effort transport health, not user reads |
| Cursor resync rate | Change retention or client recovery issues |
| Authorization denials | Access enforcement and potential abuse |
| Replication lag | Regional recovery exposure |

Use event IDs, job IDs and redacted correlation identifiers to trace the source commit through recipient commit and hint publication. Do not put raw user IDs or message content into high-cardinality metric labels. Separate personal notification latency from bulk campaign completion. Alert on sustained SLO burn and growing oldest-job age rather than isolated transient spikes. Synthetic tests should create one item, replay its event, mark it read twice, disconnect a client and verify that reconnect restores the correct state. Gateway availability and durable inbox availability require separate dashboards.

## 15 — Simulation
Use deterministic ticks to visualize event expansion, queue growth, durable inbox writes, unread counts, live hints, duplicate suppression and offline catch-up. See simulation-spec.md for controls and acceptance tests.


### Existing simulation controls (unchanged)

| Key | Default | Range |
|---|---:|---|
| events | 2315 | 0–20000 |
| recipients | 3 | 1–100 |
| eligible | 1 | 0–1 |
| duplicate | 0.1 | 0–1 |
| fanoutCap | 10000 | 0–100000 |
| writeCap | 10000 | 0–100000 |
| online | 0.4 | 0–1 |
| sessions | 2 | 1–5 |
| hintCap | 10000 | 0–100000 |
| reads | 2000 | 0–100000 |
| brokerDown | false | Boolean |
| storeDown | false | Boolean |
| gatewayDown | false | Boolean |
| reconnect | false | Boolean |

### Deterministic tick order

1. Generate floor(events × recipients × eligible) unique jobs in the source outbox, plus floor(unique × duplicate) replay jobs referencing the same IDs.
2. If the broker is healthy, transfer up to fanoutCap jobs FIFO to the durable write queue.
3. If the store is healthy, process up to writeCap attempts FIFO. Insert unseen IDs only and increment unread once per unique commit.
4. Generate floor(newItems × online) × sessions hints. If the gateway is down, drop all; otherwise deliver min(hints, hintCap) and drop the remainder.
5. If the store is healthy, apply min(reads, unread) distinct read transitions. Repeated reads of one ID are no-ops in detailed mode.
6. On reconnect, fetch durable state for a selected synthetic user without creating items.

| Scenario | Expected result |
|---|---|
| Healthy defaults | 6,945 unique commits, 694 duplicate suppressions, 5,556 hints, unread increases by 4,945 per tick |
| writeCap=2000 | Write backlog grows by 5,639 attempts/tick |
| Broker outage | Source outbox grows; no transfer |
| Store outage | No commits or read transitions; jobs retained |
| Gateway outage | Durable commits continue; hints dropped |
| eligible=0 | No new recipient jobs |
| Offline then reconnect | No offline hints; durable items recovered |
| Duplicate read | Counter decreases only once |
| Read-all race | Later sequence remains unread |

Display producer, outbox, broker, fan-out, inbox, gateway and client; show both queues, attempts, unique commits, duplicate suppressions, unread, hint counts and oldest queue age. A two-device detail view should expose item IDs, read state and cursor. Acceptance invariants: processed attempts = unique commits + duplicate suppressions; generated jobs = pending source + pending write + processed attempts; unread = unique commits − successful read transitions in the no-expiry model; generated hints = delivered + dropped hints. Reset must clear state and reproduce deterministic results.

The aggregate model uses synthetic independent recipient jobs. It does not simulate retention expiry, real network latency, regional replication, authorization service latency or actual WebSocket transport. Do not derive p95 latency from utilization alone. Production read-all, permission invalidation and retention behavior require separate tests. See `simulation-spec.md` for the authoritative existing rules.

## 16 — Design Challenge
A workspace announcement targets one million eligible users while personal mentions must remain timely. Propose paginated fan-out, separate priority lanes, fair tenant quotas and backpressure. Explain how reconnecting clients recover and how read-all avoids marking later arrivals read. Evaluate queue age and storage amplification.


### Learner tasks and evaluation

Start with the default workload and confirm 7,639 attempts/s against 10,000 attempts/s capacity. Add the one-million-recipient announcement as a conceptual bulk workload. Calculate spare capacity and compare a shared FIFO queue against reserved personal-notification capacity. Explain why the aggregate simulation cannot directly represent a million-recipient single event with its recipients control capped at 100; use repeated synthetic batches or a separate analytical estimate rather than silently changing the specification.

Inject a gateway outage and verify that inbox commits continue. Reconnect a synthetic client and verify that no new items or unread increments occur. Then mark one item read on two devices and demonstrate one decrement. Capture a read-all watermark, insert a later item and verify that it remains unread. Finally, explain how revoked membership affects content and counts.

A successful solution preserves durable jobs, bounds queue growth under sustainable load, protects ordinary mentions, maintains counter invariants and distinguishes hints from commits. Require a written justification of capacity, fairness, authorization and recovery decisions; do not grade only by throughput.

## 17 — AI Interview
1. Why is WebSocket delivery not the source of truth? Expected: disconnects and lost hints; durable inbox and cursor recovery.
2. How do you avoid duplicate unread counts? Expected: unique key and atomic counter update.
3. What happens when two devices mark the same item read? Expected: conditional unread-to-read transition.
4. How do you handle a hot tenant? Expected: paginated fan-out, quotas, fair scheduling.
5. Why use a read-all watermark? Expected: preserve later arrivals.
6. How do you prevent cross-tenant leaks? Expected: scoped identity and current authorization checks.


7. Why use separate creation and change sequences? Expected: creation order supports pagination and read-all; change order captures reads and deletions.
8. What happens when the source commits but the broker is unavailable? Expected: durable source outbox retains the event for retry.
9. Why not reset unread_count to zero on read-all? Expected: concurrent later arrivals and actual conditional transitions must be preserved.
10. How do you reconcile a drifting counter safely? Expected: consistent snapshot and version-conditional repair or serialized transaction.
11. What happens after retention deletes an item and an old event replays? Expected: deduplication horizon or tombstone prevents resurrection; expiry rules remain explicit.
12. What is the trade-off of regional inbox ownership? Expected: local consistency and simpler ordering versus remote latency and fenced failover; asynchronous replication has nonzero regional loss exposure.

Interview evaluation should distinguish a memorized component name from an explanation of the invariant it protects. Ask the learner to trace one event through a crash and replay, then justify the transaction boundary and recovery behavior.

## 18 — Architecture Score

### Proposed evaluation rubric

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Inbox, read state, preferences and offline recovery |
| Scalability | 15 | Workload estimates, partitioning and fair fan-out |
| Reliability | 15 | Outbox, replay, failure handling and recovery |
| Latency and performance | 10 | API and event-to-inbox SLOs, queue and socket capacity |
| Data design and consistency | 15 | Unique keys, transactional counters, cursors and watermark |
| Security | 10 | Tenant isolation, authorization and safe previews |
| Cost efficiency | 10 | Transparent storage and fleet assumptions |
| Trade-off justification | 10 | Fan-out alternatives, hints and regional ownership |
| Observability and operations | 5 | Metrics, alerts and synthetic tests |
| **Total** | **100** | |

### Scoring guidance

- 0: Missing or technically incorrect.
- 1: Mentioned without explanation.
- 2: Partially explained.
- 3: Correct and reasonably justified.
- 4: Detailed, measurable, and handles edge cases.

Weighted score = sum of (dimension score / 4 × dimension weight). For example, a scalability score of 3 contributes 11.25 of its 15 points. Do not assign a measured production score to an untested design. Human reviewers should record evidence, test outcomes and unresolved risks before awarding points.

### Evidence and review status

The companion `references.md` lists RFC 6455 (WebSocket), RFC 9110 (HTTP semantics), GitHub notification API documentation, AWS transactional outbox guidance, PostgreSQL constraints, Apache Kafka documentation and OWASP API Security. These are candidate public references, not evidence of a private vendor architecture. Live access and human review remain pending. Workload values, fleet sizing, recovery examples and prices are illustrative. Validate the actual diagrams, database transaction behavior, security controls and load tests before production use.
