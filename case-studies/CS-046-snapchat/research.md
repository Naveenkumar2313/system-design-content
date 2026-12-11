# CS-046 — Design Snapchat

> **Content status:** Educational reference design. This document proposes a Snapchat-like ephemeral multimedia messaging and Stories service; it does not claim to describe Snap Inc.'s private production architecture. Numerical workload, retention policies and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 46 in Category C: Social Media. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-046 |
| System name | Snapchat |
| Real-world reference | Snapchat (reference product, not an asserted architecture source) |
| Category | Social Media |
| Category number | C |
| Case number | 46 |
| Difficulty | Advanced (proposed) |
| Short description | Private ephemeral multimedia messaging and time-limited Stories |
| Primary users | Senders, recipients, Story viewers, trust and safety operators |
| Key concepts | Object storage, signed upload, media processing, expiry, state machines, idempotency, authorization, queues, CDN |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

Direct photo/video Snaps, mutual friendships, private group delivery, Stories and delivery receipts are included. The proposed product permits a recipient to open a direct Snap once, with a 10-second viewing lease, and expires unopened Snaps after 24 hours. Stories expire 24 hours after publication. These are simplified teaching policies, not assertions about Snapchat settings. Saved conversations, Memories, advertising, AR lenses, maps and video calls are outside the core design. The service does not promise that a recipient cannot retain a copy. Server authorization and deletion are distinct operations.

## 01 — Story

A student sends a photo of a project prototype to two friends. The client first obtains an upload session, sends the bytes directly to private object storage and waits for validation. Only after the asset is ready does the service publish the Snap. Each recipient receives an independent inbox entry. One friend opens it immediately, while the other is offline. The first friend's view does not remove the second friend's entitlement. The offline friend can retrieve the Snap before the unopened deadline. After the last entitlement ends, the asset becomes eligible for deletion, provided no other authorized reference or applicable retention obligation exists.

The sender also publishes a Story visible to friends. A viewer who is blocked after the Story is published must no longer be able to obtain a new playback grant. The Story list may briefly contain a stale candidate, but the playback service checks current policy. This distinction is important: a cache can accelerate discovery without becoming an authority for access. The client may display an expired placeholder rather than silently failing to load a thumbnail.

A beginner should distinguish three objects: the media asset (bytes), the Snap or Story (publication metadata), and the recipient entitlement (who may open it and when). Separating them avoids copying the same video for every recipient and permits different lifecycle rules. A delivery receipt indicates a server or device event, not proof that a person watched or understood the content.

## 02 — Requirements

| ID | Functional requirement | Priority |
|---|---|---|
| FR01 | Authenticate accounts and manage friendship/block state | Must |
| FR02 | Create bounded, private resumable media uploads | Must |
| FR03 | Validate and process uploaded images and videos | Must |
| FR04 | Publish a Snap to authorized recipients with stable request ID | Must |
| FR05 | List recipient inbox with cursor pagination | Must |
| FR06 | Open a Snap using an atomic per-recipient viewing lease | Must |
| FR07 | Publish and list time-limited Stories with audience checks | Must |
| FR08 | Synchronize delivery and open receipts across devices | Must |
| FR09 | Deny expired or revoked content and schedule physical deletion | Must |
| FR10 | Report content, enforce moderation and document retention exceptions | Must |

| ID | Non-functional requirement | Proposed target |
|---|---|---|
| NFR01 | Inbox and metadata API availability | 99.95% monthly |
| NFR02 | Inbox list latency | p95 under 200 ms at healthy load |
| NFR03 | Ready Snap to durable inbox visibility | p95 under 2 s at healthy load |
| NFR04 | Media processing latency | p95 under 10 s for supported small images; video measured separately |
| NFR05 | Authorization | No new grants after authoritative expiry or revocation |
| NFR06 | Durability | Acknowledge publication only after metadata and outbox commit |
| NFR07 | Deletion | p95 eligible object deletion within 1 hour, excluding documented holds |
| NFR08 | Recovery | Proposed regional RTO 15 min, RPO 60 s for asynchronous replicas |

Availability excludes deliberate policy denials but includes unexpected dependency errors. Upload duration depends on the client network and is not included in metadata latency. The deletion target is an operational objective, not a promise that every backup or recipient copy disappears within one hour. Regional RPO is a target to test; asynchronous replication can lose recently acknowledged writes during catastrophic failover. For authorization uncertainty, prefer temporary unavailability to exposing private media.

## 03 — Scale

Use decimal units: 1 MB = 1,000,000 bytes; 1 GB = 1,000 MB. Assume 10 million daily active accounts, 20 million direct Snaps and 5 million Stories per day. Direct Snaps have three recipients on average. Each publication contains one processed media asset averaging 1 MB across retained variants. Assume 100 million inbox requests, 50 million direct playback starts and 100 million Story playback starts per day. A five-times-average peak factor is applied independently to each operation; this is a planning envelope, not a measured joint traffic distribution.

| Operation | Daily volume | Average/s | Peak/s (rounded up) |
|---|---:|---:|---:|
| Direct Snap publication | 20,000,000 | 231.48 | 1,158 |
| Story publication | 5,000,000 | 57.87 | 290 |
| Recipient inbox entries | 60,000,000 | 694.44 | 3,473 |
| Inbox requests | 100,000,000 | 1,157.41 | 5,788 |
| Direct playback starts | 50,000,000 | 578.70 | 2,894 |
| Story playback starts | 100,000,000 | 1,157.41 | 5,788 |

Peak rate = ceil(daily volume / 86,400 × 5). The simulation uses the rounded publication rate of 1,158 and three recipients, producing 3,474 jobs/s instead of the independently rounded aggregate 3,473. Keep this one-job difference explicit. At 10% duplicate attempts the simulator adds floor(3,474 × 0.10) = 347 attempts/s, for 3,821 total. Ten workers each handling 500 attempts/s supply 5,000 attempts/s, leaving 1,179 attempts/s of headroom. Actual worker throughput must be measured with database contention, network latency and payload distributions.

Media ingestion is 25 million × 1 MB = 25 TB/day. A conservative 48-hour online retention planning envelope is 50 TB logical or 150 TB with three explicitly billed copies. This is not an annual accumulation estimate: the service continuously deletes eligible media. Processing scratch space, quarantine, backups and legal holds are additional. A 256-byte recipient row gives 15.36 GB/day; seven days of receipt metadata gives 107.52 GB logical or 322.56 GB with three copies, before indexes. The seven-day receipt retention is a proposed operational policy; it does not authorize media playback.

Assume average transferred playback bytes of 0.8 MB per start. Daily delivery is 150 million × 0.8 MB = 120 TB; average bandwidth is 1.389 GB/s or 11.11 Gbit/s. Five-times peak is 55.56 Gbit/s, excluding protocol overhead. An assumed 80% byte cache hit ratio would leave 24 TB/day origin delivery. Private media caching is conditional on authorization-aware delivery; a cache hit must not bypass access checks. Client retries, abandoned uploads and video size tails can dominate costs. Measure p95 and p99 asset sizes before purchasing capacity.

## 04 — Naive Architecture

![V1](architecture.png)

A single application accepts media bytes, writes them to local disk, inserts a message row into SQL and serves inbox and playback requests. A scheduled task deletes expired files. This is understandable for a small prototype because the developer can follow one request through one process. A relational transaction can protect the recipient state, but cannot atomically commit a local file and database row. A crash between the two operations leaves either an orphan file or a broken reference.

A periodic deletion job alone is insufficient: if it runs every minute, a request could still retrieve expired content between the deadline and the next sweep. Every playback request must check the deadline, even in the simplest architecture. The single server also competes for CPU between image conversion, API requests and file transfer. A slow video upload can occupy resources needed for a tiny receipt update. Scaling the server vertically delays but does not eliminate this contention. A prototype should already separate publication IDs from file names and use server-generated expiry timestamps so later migration does not require changing client semantics.

## 05 — Problems

| Problem | Consequence | Architectural response |
|---|---|---|
| Media bytes traverse API | High bandwidth and memory pressure | Direct bounded object uploads |
| Synchronous processing | Slow requests and retries | Durable media processing jobs |
| Recipient expansion in request | Latency grows with group size | Outbox and paginated fan-out |
| Duplicate publish or job | Duplicate inbox entries | Request IDs and unique recipient keys |
| Concurrent opens | Two devices consume one entitlement | Atomic lease transition |
| Expiry worker delay | Stale object remains on disk | Read-time authorization plus deletion queue |
| Cached private media | Revocation may be bypassed | Authorization at delivery edge |
| Shared asset deletion | Other recipient loses access | Reference-aware lifecycle coordination |
| Viral Story | Hot metadata and origin traffic | Cached candidates, CDN and bounded origin fills |

A particularly subtle race occurs when a sender blocks a recipient while an open request is in flight. Define a linearization point at the authorization decision and serialize policy changes against grant creation using a current policy version. A grant issued before revocation may have already delivered bytes; the system cannot retract them. Subsequent requests must be denied. A second race occurs when a deletion worker sees zero references while a new publication is attempting to attach the same asset. The asset lifecycle transaction must prevent new references once deletion begins. Treat these as correctness problems rather than simply adding more cache servers.

## 06 — Architecture Evolution

### V2 — Replicated APIs and object storage

![V2](architecture-v2.png)

A load balancer distributes metadata calls to stateless API replicas. Private object storage handles uploads and downloads. A media worker validates content and creates supported variants. The database stores asset state and publication metadata. A cache accelerates inbox candidates; a CDN can deliver authorized media without moving all bytes through the API. Upload credentials are scoped to a single staging object and bounded in time and size. The client cannot publish arbitrary object keys. The server checks the finalized object's identity and checksum before accepting it.

### V3 — Durable asynchronous publication

![V3](architecture-v3.png)

The publication service commits the Snap and an outbox event together. A relay publishes committed events to a durable broker at least once. Fan-out workers expand recipients and insert inbox entries with a unique `(snap_id, recipient_id)` key. Receipt changes are also published from a transactional outbox. The broker is a transport, not the source of truth for message state. A worker acknowledges a job only after its durable transaction succeeds. If it crashes after commit, redelivery finds the existing row and performs no duplicate effect. Large groups are expanded in pages with a persisted continuation cursor.

### V4 — Evolved ephemeral architecture

![V4](architecture-evolved.png)

Separate media processing, inbox, Story discovery, playback authorization, lifecycle and receipt services. A private origin and authorization-aware edge handle media transfer. The authoritative recipient state machine grants a short lease on open; the Story service grants playback only within the publication deadline and current audience policy. The lifecycle service first prevents access, then schedules physical deletion. Live gateway messages contain identifiers and versions rather than private media or captions. Offline clients reconcile against the durable inbox. Story discovery can merge recent posts from friends on read; popular public discovery is excluded from the initial scope.

### V5 — Regional ownership

![V5](architecture-global.png)

Regional gateways terminate client connections near users. Each recipient entitlement has one authoritative home shard and region. Publications and media have their own owners; remote operations route to the relevant owner rather than writing conflicting copies. A replicated directory maps IDs to owners. Regional replicas support recovery and non-sensitive discovery reads. Grant creation, revocation and lifecycle decisions use authoritative state. Failover requires a new fencing epoch; the old owner cannot continue accepting mutations. If the system cannot prove ownership or policy freshness, private playback is denied until recovery. Cross-region traffic and asynchronous replication lag must be included in latency and disaster recovery tests.

## 07 — Components

| Component | Responsibility | Data or state |
|---|---|---|
| Load balancer (CMP-001) | Health-based API routing | Health and connection state |
| Identity/social graph | Authenticate and evaluate friendship/block policy | Account and relationship versions |
| Upload service | Issue scoped staging credentials | Upload session, checksum, deadline |
| Media processor | Validate, scan and create variants | Processing job and asset status |
| Publication API | Commit Snap/Story and outbox | Publication metadata |
| Broker/outbox relay | Deliver durable events | Offset, retry, continuation |
| Fan-out workers | Create unique recipient entitlements | Recipient rows |
| Inbox API | List and reconcile recipient state | Cursor and change version |
| Story service | Discover unexpired candidate Stories | Author/time index |
| Playback authorization | Issue and validate viewing leases | Entitlement, policy version |
| Private object store/CDN | Deliver authorized bytes | Media variants |
| Lifecycle service | Expire references and delete eligible objects | Tombstones, deletion ledger |
| Live gateway | Send receipt/inbox hints | Session routing |

Additional component IDs are deliberately not invented. A relational database is a reasonable starting point for transactions and unique constraints. At scale, shard by recipient for inbox and entitlement operations, and by publication ID for publication records. Store object bytes separately. A transactional outbox is local to the owning shard; cross-shard operations use idempotent messages rather than claiming a global transaction.

Suggested logical schema:

```text
Asset(asset_id PK, owner_id, state, checksum, object_keys, version)
Publication(publication_id PK, author_id, asset_id, kind, published_at,
            expires_at, audience_version, status)
Entitlement(recipient_id, snap_id, state, expires_at, lease_id,
            lease_until, device_id, version, PRIMARY KEY(recipient_id,snap_id))
Outbox(event_id PK, aggregate_id, version, payload, published_at)
DeletionJob(asset_id, generation, status, attempts, next_retry_at)
```

Asset references are maintained by the asset owner through idempotent attach/release operations. Publication first reserves a reference; if publication fails, a reconciliation process releases the abandoned reservation. Deletion begins only after all references and reservations are resolved and retention policy permits it. A unique deletion generation prevents a delayed worker from deleting a different object. Never reuse object keys for new assets. The deletion ledger records identifiers and outcomes, not private content.

## 08 — Data Flow

1. Client calls `POST /uploads` with media type, expected size and checksum. Server authenticates, applies quotas and returns an upload session.
2. Client uploads to the staging object using scoped credentials, then calls `POST /uploads/{id}/complete`. The server verifies the object and queues processing.
3. Processor validates file format, strips unnecessary metadata, creates variants and marks the asset READY. Invalid assets become REJECTED and are cleaned up.
4. Client calls `POST /snaps` with an idempotency key, asset ID and recipient IDs. The service verifies ownership and audience, reserves the asset reference, commits publication and outbox, and returns the publication ID.
5. Relay and fan-out workers create recipient rows. Workers recheck current policy; denied recipients are not granted access. The sender can observe pending or failed delivery status without exposing private relationship details.
6. Recipient lists inbox candidates using an opaque cursor bound to their account. The response contains metadata and current state, not reusable public media URLs.
7. `POST /snaps/{id}/open` atomically changes UNOPENED to OPENED and records a device-bound lease. The lease ends at min(now + 10 seconds, publication deadline). A retry with the same request ID and device returns the existing valid lease; another device is denied.
8. The edge validates the lease, current policy and deadline before serving media. No new range requests are accepted after expiry. Bytes already delivered cannot be recalled.
9. Receipt events update the sender and other devices through versioned hints. Clients reconnect and fetch durable changes; old versions are ignored.
10. Lifecycle workers mark expired references inaccessible and release them. Once no references remain, a deletion job removes variants and invalidates caches, retrying failures.

Stories use a separate `POST /stories` publication endpoint. `GET /stories?cursor=...` returns candidate metadata from recent author indexes. `POST /stories/{id}/play` checks current friendship and block state plus the deadline. Multiple Story views are allowed until expiry, unlike the one-open direct Snap policy. A cursor contains a stable sort key and tie-breaker; it is signed and bound to the viewer. Expired candidates are skipped, and the service advances the cursor even when a page contains fewer visible items. See data-flow.md for detailed state transitions and failure boundaries.

## 09 — Failure Scenarios

| Failure | Recovery | Invariant |
|---|---|---|
| Upload interrupted | Resume supported parts or expire staging session | No publication before READY |
| Processor crash | Retry same asset generation | No duplicate published variants |
| Broker unavailable | Retain outbox and retry | Committed publication not silently lost |
| Worker crashes after commit | Replay unique recipient key | No duplicate inbox row |
| Two devices open | Atomic conditional update | At most one active direct lease |
| Gateway disconnect | Fetch durable changes on reconnect | Hints not authoritative |
| Policy service unavailable | Deny new private grants | No stale authorization fallback |
| Deletion fails | Retry with backoff and alert on oldest job | Expired content remains inaccessible |
| Region unavailable | Fence old owner, promote verified replica | No simultaneous authoritative writers |

For example, if fan-out capacity drops to zero for 60 seconds at the default simulated 3,821 attempts/s, the attempt backlog grows to 229,260. Restoring 5,000 attempts/s leaves 1,179 attempts/s spare capacity, so ideal drain time is ceil(229,260 / 1,179) = 195 seconds. This fluid estimate excludes broker recovery, database throttling and retries beyond the configured duplicate fraction. During recovery, oldest job age is more meaningful than queue depth alone because a small queue can contain a very old job.

If a viewing lease response is lost after the transaction commits, a retry from the same device with the same idempotency key may recover the lease until its original deadline. Extending the deadline on retry would violate the one-open policy. If the device crashes and the lease expires, the Snap is consumed; this is a deliberate trade-off for deterministic behavior. The interface should explain the policy without promising that media was actually viewed. A deletion failure must never cause the system to restore an entitlement simply because bytes remain in storage.

## 10 — Scaling

Scale metadata APIs independently from media workers and fan-out workers. Media processing is CPU-intensive and varies with resolution, duration and codec. Use separate queues for images and videos, bounded concurrency and a dead-letter review path. Measure processing seconds per asset class instead of assuming all jobs have equal cost. Reject unsupported sizes before expensive processing. Autoscale fan-out on oldest job age, throughput and shard saturation, not just CPU.

Recipient-keyed partitions keep inbox reads and conditional open updates local. A very active recipient can still create a hot partition; enforce per-account limits, use bounded pages and avoid updating a single global counter on every event. For large private groups, split audience expansion into deterministic pages and schedule fairly across senders. Story discovery uses author/time indexes and cached candidate lists. A popular Story can cause many concurrent origin misses; request coalescing and bounded cache fills reduce amplification. The edge must still authorize every new request, including cached range requests.

Deletion capacity must be sized separately from publication capacity. At steady state, approximately 25 million assets/day become eligible eventually, or 289.35 assets/s on average, assuming one asset per publication and no holds. If each has three object variants, this is about 868 object deletions/s on average before retries. Expiry bursts may occur at common publication times; spread physical cleanup within the deletion SLO without delaying logical expiry. Use a time-bucket index or delayed queue instead of repeatedly scanning the entire asset table. Reconciliation detects missing jobs and orphan objects using bounded inventory batches.

## 11 — Trade-offs

| Decision | Alternative | Rationale and cost |
|---|---|---|
| Direct object upload | API proxy upload | Saves API bandwidth; needs scoped credentials and staging cleanup |
| Per-recipient entitlement | Single shared read flag | Correct independent opens; more metadata writes |
| Atomic lease | Best-effort client flag | Prevents concurrent opens; lost responses need idempotent recovery |
| Story fan-out on read | Materialize every Story to every friend | Avoids expiry-heavy writes; increases discovery read work |
| Authorization-aware edge | Public signed URL only | Supports current-policy checks; adds latency and dependency |
| Logical expiry before deletion | Delete synchronously on open | Fast denial and retries; physical bytes may remain temporarily |
| Home-region writes | Multi-master entitlement writes | Avoids double-open conflicts; remote latency and failover complexity |

The one-open model intentionally favors consistency over availability for private playback. A less restrictive replay policy could be implemented by changing the state machine, but must not be introduced silently. A CDN improves latency and origin load only if the access policy remains enforceable. Short-lived signed URLs alone cannot guarantee immediate revocation; the proposed edge validates current policy on each new request. If a provider cannot support this, use an authenticated delivery proxy or explicitly relax the revocation objective after review. Avoid claiming end-to-end encryption: server-side validation and processing in this design require access to media, and encryption at rest is a different property.

## 12 — Cost

Illustrative monthly cost, using a 30-day month and hypothetical unit prices. The media storage price is applied to three explicitly billed copies; do not multiply by three again if a provider price already includes internal redundancy.

| Item | Calculation | Monthly USD |
|---|---|---:|
| Online media storage | 150,000 GB × $0.02 | 3,000.00 |
| Receipt metadata storage | 322.56 GB × $0.10 | 32.26 |
| Playback delivery | 120,000 GB/day × 30 × $0.03 | 108,000.00 |
| Fan-out workers | 10 × $100 | 1,000.00 |
| Media workers | 100 × $150 | 15,000.00 |
| API, broker, edge authorization budget | Assumed | 8,000.00 |
| **Partial total** | | **135,032.26** |

The 100 media workers are a budgeting placeholder, not a proven capacity estimate. At 1,448 rounded peak combined publications/s they would need an average of 14.48 completed assets/s each, which may be unrealistic for video; benchmark and resize by media class. Costs omit upload requests, object operations, processing scratch, backups, holds, moderation staffing, cross-region replication, taxes and monitoring. CDN delivery remains billable even when origin cache hits reduce origin traffic. At $0.02/GB delivery instead of $0.03, the partial total falls by $36,000/month. Reducing delivered bytes through appropriate variants may have greater impact than optimizing tiny receipt rows. Do not reduce safety checks or retention compliance to save cost.

## 13 — Security

Authenticate every API and bind upload sessions, publication IDs and leases to the relevant account. Validate ownership and recipient eligibility server-side; never trust client-supplied user IDs as authorization. Use TLS, encryption at rest, managed keys, least-privilege service identities and private storage buckets. Restrict upload credentials to staging keys, permitted operations and short deadlines. Validate actual media format and dimensions rather than trusting extensions. Remove unnecessary location metadata from delivered variants. Avoid logging media URLs, tokens, private captions or message bytes.

Block and audience changes increment authoritative policy versions. Playback checks current policy, not merely the version embedded in a cached candidate. The edge cache stores encrypted or protected bytes and never exposes a public origin URL. Rate limits protect upload, open, report and discovery endpoints. Provide age-appropriate privacy defaults, reporting and blocking controls, and minimize unsolicited contact. Moderation and legally required preservation use restricted, audited access paths; a retained copy must not become visible to ordinary recipients. Explain retention exceptions transparently. Screenshots, screen recording and external cameras cannot be reliably prevented; the design does not promise otherwise. Backup deletion follows documented retention and restoration controls; restoring a backup must replay tombstones before serving content.

## 14 — Observability

| Metric | Purpose |
|---|---|
| Upload completion and rejection rate | Detect client or validation failures |
| Processing p95 by media class | Identify CPU and codec bottlenecks |
| Oldest outbox and fan-out job age | Detect publication lag |
| Duplicate recipient insert rate | Verify replay behavior |
| Open conflict and lease retry rate | Detect multi-device races |
| Authorization error and deny rate | Separate policy decisions from outages |
| Expired grant acceptance | Correctness violation; target zero |
| Oldest eligible deletion job | Track physical cleanup SLO |
| Origin bytes and edge cache hit ratio | Track media delivery efficiency |
| Replication lag and fencing failures | Regional recovery readiness |

Use event IDs and pseudonymous identifiers in traces; restrict access and retention. Alert when p95 ready-to-inbox latency exceeds two seconds for a sustained window, when deletion age exceeds the one-hour target, or immediately on a confirmed unauthorized grant. Synthetic tests should use generated non-private assets and exercise expiry, block and concurrent open paths. A dashboard must distinguish logical expiry, deletion scheduled, object deletion confirmed and backup retention pending. Report denominators and measurement windows for every percentile and availability metric. A healthy queue does not prove correct authorization; correctness probes are necessary.

## 15 — Simulation

The deterministic one-second simulator in simulation-spec.md models direct Snap fan-out attempts, duplicate suppression, queue backlog, viewing leases and deletion delay. Default publication rate is 1,158/s, recipients 3, duplicate fraction 0.10, workers 10 and capacity 500 attempts/s/worker. The default input is 3,821 attempts/s and the queue remains stable at 5,000 capacity. A 60-second worker outage creates 229,260 attempts of backlog; ideal recovery is 195 seconds. These are synthetic queue results, not measured Snapchat performance.

The visualization should separate the media path from the metadata path. A learner can select a recipient, open a sample Snap, attempt a second open from another device and observe denial. Advancing the clock beyond the lease or publication deadline denies new playback even if deletion is paused. Story playback uses a different state rule and permits repeated authorized views before expiry. The simulation does not model real video codecs, actual CDN behavior or network latency distributions. See the companion specification for controls, equations, scenario expectations and acceptance tests.

## 16 — Design Challenge

A school event causes direct Snap traffic to double for two minutes while a popular Story generates a burst of playback. At twice the default publication rate, unique jobs are 6,948/s and duplicate attempts are floor(694.8) = 694/s, totaling 7,642/s. With 5,000 capacity, backlog grows by 2,642/s or 317,040 over 120 seconds. After traffic returns to normal, ideal recovery takes ceil(317,040 / 1,179) = 269 seconds. Propose a scaling plan that protects authorization and receipt operations from media processing load.

A strong answer explains why adding API replicas alone cannot fix a saturated fan-out shard, how to scale workers without overwhelming the database, and how to preserve expiry during the backlog. It should also propose bounded origin fills for the Story, prioritize small metadata operations and reject new private playback when policy cannot be verified. Test concurrent opens, delayed fan-out after publication expiry, and deletion retries. Compare the cost of temporary worker capacity with the cost of missing the delivery SLO. Do not claim that a queue drain calculation guarantees user-visible latency.

## 17 — AI Interview

| ID | Difficulty | Question | Expected concepts |
|---|---|---|---|
| Q01 | Beginner | Why separate media bytes from metadata? | Object storage, bandwidth, independent scaling |
| Q02 | Beginner | Why does a Snap need per-recipient state? | Independent entitlement and expiry |
| Q03 | Intermediate | How does a direct upload become publishable? | Staging, validation, READY state |
| Q04 | Intermediate | How do retries avoid duplicate inbox entries? | Outbox, stable IDs, unique key |
| Q05 | Advanced | How do two devices opening simultaneously behave? | Conditional transaction, lease, idempotency |
| Q06 | Advanced | Why is physical deletion not the expiry mechanism? | Read-time deadline, retries, retention |
| Q07 | Intermediate | How does Story discovery differ from direct delivery? | Author index, read-time merge, repeated views |
| Q08 | Advanced | How is a cached private object protected after blocking? | Current policy at edge, deny uncertain grants |
| Q09 | Advanced | How do shared assets avoid premature deletion? | Reference reservations, lifecycle fencing |
| Q10 | Advanced | How do you recover a regional owner? | Epoch fencing, replica lag, RPO/RTO |
| Q11 | Intermediate | How do you estimate media delivery cost? | Bytes per view, volume, unit price |
| Q12 | Advanced | What happens when deletion is delayed for hours? | Logical denial, ledger, retries, alerts |

Follow-up evaluation should ask candidates to explain assumptions, distinguish state transitions from user-interface events, identify failure boundaries and justify consistency choices. Accept alternative architectures when they preserve the stated invariants and explain their costs. Do not reward unsupported claims about vendor internals.

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Direct Snap, Stories, expiry and privacy journeys |
| Scalability | 15 | Workload, sharding, media and queue capacity |
| Reliability | 15 | Outbox, replay, deletion retry and failover |
| Latency and performance | 10 | Metadata path, edge delivery, measurable targets |
| Data design and consistency | 15 | Entitlement state, lease, references, policy versions |
| Security | 10 | Authorization, private storage, moderation |
| Cost efficiency | 10 | Transparent media and worker cost model |
| Trade-off justification | 10 | Alternatives and decision boundaries |
| Observability and operations | 5 | Metrics, probes, alerts and recovery tests |
| **Total** | **100** | |

Scoring: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(dimension score / 4 × dimension weight). Require evidence and reviewer comments. No score is assigned before review or implementation testing.
