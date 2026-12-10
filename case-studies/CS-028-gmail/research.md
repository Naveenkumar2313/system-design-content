# CS-028 — Design Gmail

> **Content status:** Educational reference design. This document proposes a scalable, highly available email communication platform inspired by Gmail, supporting intelligent inbox categorization, conversation threading, email search, spam filtering, attachment management, labels and multi-device synchronization; it does not claim to describe Google's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 28 in Category B: Communication & Collaboration. The required structure follows the 18-section case-study template.
## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-028 |
| System name | Gmail |
| Real-world reference | Google Gmail |
| Category | COMMUNICATION & COLLABORATION |
| Category number | B |
| Case number | 28 |
| Difficulty | Advanced |
| Short description | Searchable, intelligent, synchronized email inbox |
| Primary users | Individuals and organizations |
| Key concepts | SMTP, labels, threads, search, change logs, spam classification, durable queues |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-10 |

### Scope and assumptions
Proposed Gmail-like system, not Google's private topology. Includes web/mobile mail, Internet delivery, labels, categories, drafts, search and notifications. Excludes calendar, advertising and model training. All scale, cost and SLO figures are illustrative.

## 01 — Story

A student receives an assignment email with an attachment. The inbox classifies it, groups replies into a conversation and lets the student apply a label without duplicating the message. A reply drafted on a laptop appears on a phone. Searching for the assignment finds it after indexing. If the recipient's mail server is unavailable, the outgoing reply remains queued for retry.

### Actors and user journeys
The account owner reads, composes, labels and searches mail. An external sender interacts through SMTP rather than the mailbox API. A recipient's provider independently decides whether to accept a message. Administrators manage account access, retention and sending policies. Background workers classify messages and update derived views without requiring a user session.

Consider a student who receives three replies to an assignment. Each reply has its own message identity, but the conversation view groups related messages. Applying both Course and Important labels creates two associations, not two copies of the attachment. Archiving removes the inbox association without deleting the message. A search result should reflect current access and deletion state even if the index is behind.

A draft is different from a submitted message: it can change until the user sends it. If two devices edit the same draft concurrently, the service must detect conflicting versions instead of silently discarding one edit. After submission, the sent copy is visible even while external delivery remains pending. These distinct states explain why mailbox availability, search freshness and Internet delivery must be measured separately.

### Boundaries
The design uses public Gmail concepts as inspiration. It does not reproduce Google's classifier, storage engine or production deployment. Public feature references are recorded in `references.md`; their live verification remains pending. The companion email-system case study covers general protocol interoperability; this case emphasizes account-centric organization and synchronization.

---

## 02 — Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR01 | Send and receive SMTP email | Must |
| FR02 | Inbox, sent, drafts, trash and spam | Must |
| FR03 | Multiple labels and conversation threading | Must |
| FR04 | Full-text search scoped to account | Must |
| FR05 | Attachments, quota and scanning | Must |
| FR06 | Spam classification, categories and user filters | Must |
| FR07 | Multi-device change synchronization | Must |
| FR08 | Push notification hints and retry status | Should |

Targets: 99.95% mailbox API availability; p95 durable send acknowledgment below 300 ms excluding upload; local delivery below 2 seconds and indexing below 10 seconds in healthy conditions. External SMTP delivery has no fixed deadline guarantee. Survive one storage replica failure without losing acknowledged writes.

### Non-functional requirements
| ID | Requirement | Proposed target / verification |
|---|---|---|
| NFR01 | Mailbox availability | 99.95% monthly successful eligible API requests |
| NFR02 | Send acknowledgment | Regional p95 below 300 ms after upload, at design load |
| NFR03 | Local delivery | Below 2 seconds under healthy conditions; measure acceptance to mailbox commit |
| NFR04 | Search freshness | Below 10 seconds normally; measure commit to searchable version |
| NFR05 | Durability | Acknowledged writes survive one storage replica failure |
| NFR06 | Consistency | Atomic mailbox mutation and change event; version-checked draft writes |
| NFR07 | Privacy | Account-scoped authorization on every resource access |
| NFR08 | Recovery | Durable backlog survives process restart; expired cursors trigger resync |

For a 30-day month, 99.95% time-based availability corresponds to 21.6 minutes of downtime if traffic is uniform; a request-based SLO must instead count failed eligible requests. External SMTP delays, user upload duration and client network failures must be distinguished from internal processing latency. Define these measurement boundaries before testing.

### Acceptance criteria
- A message with two labels appears in both views without duplicating its body.
- Repeating a send with the same idempotency key returns the original accepted operation rather than creating another submission.
- A device missing a notification still retrieves all retained changes after its cursor.
- Search downtime does not prevent mailbox reads or durable sends.
- A classifier outage does not deliver unclassified inbound mail through the normal pipeline.
- A request for another account's message or attachment is denied, even when its identifier is known.

---

## 03 — Scale

Assume 10 million daily active accounts, 50 million inbound messages and 20 million submitted messages/day, average encoded size 100 KB, peak multiplier 5, two external recipients per submission. Inbound peak = ceil(50M/86400 × 5) = 2894/s; submission peak = 1158/s; outbound recipient jobs = 2316/s. Unique content = 7 TB/day or 2.555 PB/year; three replicas = 7.665 PB before indexes, metadata and backups. Assume 500,000 concurrent clients polling every 60 seconds: about 8334 requests/s; push hints reduce idle polling. Decimal units.

### Detailed sizing worksheet
| Quantity | Calculation | Result |
|---|---|---:|
| Average inbound | 50,000,000 / 86,400 | 578.70/s |
| Average submissions | 20,000,000 / 86,400 | 231.48/s |
| Peak combined content intake | 2,894 + 1,158 | 4,052/s |
| Peak encoded content bandwidth | 4,052 × 100 KB | 405.2 MB/s |
| Peak outbound payload | 2,316 × 100 KB | 231.6 MB/s |
| Daily recipient jobs | 20 million × 2 | 40 million |
| Monthly raw content growth | 7 TB × 30 | 210 TB |
| Monthly replicated growth | 210 TB × 3 | 630 TB |

The 7 TB/day calculation counts inbound and submitted content once at ingestion. It assumes the modeled submissions are distinct from the external inbound stream. Multiple mailbox references and recipient jobs are additional metadata; they do not automatically multiply the stored body. Encoded size already includes MIME overhead, so attachments must not be added again without changing the size assumption. Retention is a sizing window, not a promise to delete every message after a year.

The 500,000 clients polling once per minute generate about 8,333.33 requests/s on average (8,334 rounded up for capacity). If notifications reduce polling frequency to once per five minutes, the idle baseline becomes approximately 1,667/s, excluding notification-triggered sync and active user reads. Notifications reduce unnecessary work but do not eliminate synchronization.

### Capacity and backlog
At the companion simulation defaults, staging has 4,000 - 2,894 = 1,106 spare inbound writes/s, classification has 606 spare messages/s, mailbox commits have 1,106 spare/s and indexing has 606 spare/s. Relay capacity of 3,000 attempts/s exceeds 2,316 new jobs/s by 684 attempts/s in the healthy case. These are model capacities, not measured server benchmarks. Retries consume relay capacity and reduce the spare margin.

Search query rate, query complexity, label mutations, draft autosaves and large-account skew are not quantified in the original workload. Measure them separately rather than sizing the entire platform from SMTP throughput alone.

---

## 04 — Naive Architecture

A single application receives SMTP, serves the inbox, scans mail, searches a database and sends external messages synchronously. Easy to prototype, but slow remote servers and expensive search compete with inbox access.

### V1 request path
See `architecture.png`. A client sends a request to the application, which authenticates the user and writes to a relational database. Inbound SMTP is handled by the same deployment. A mailbox list reads rows by account and timestamp; a basic search scans text in the account's messages. Outbound delivery uses a synchronous remote SMTP connection in this deliberately naive design.

A prototype can still use unique account/message keys, authorization checks and durable local transactions. It must not acknowledge mail before durable acceptance. The main limitation is coupling: a remote server that takes several seconds to respond occupies a worker that could otherwise serve an inbox request. If the process crashes after a database commit but before an in-memory notification, the message remains stored but the live event is lost.

This version is useful for learning message identity, envelope versus headers, label associations and draft versions before adding distributed queues. It is not the recommended architecture at the stated scale.

---

## 05 — Problems

Remote SMTP timeouts tie up workers; large attachments inflate database backups; full scans make search slow; spam bursts delay legitimate mail; simultaneous draft edits conflict; a single database or region can halt the service.

| Problem | Mechanism | User impact | Improvement |
|---|---|---|---|
| Remote dependency coupling | Synchronous SMTP waits | Slow send response | Durable asynchronous relay |
| Search scans | Shared database CPU and I/O | Slow inbox reads | Separate inverted index |
| Classification backlog | Arrival exceeds scanning capacity | Delayed inbound mail | Independent worker pool and admission control |
| Draft conflicts | Concurrent writes without versions | Lost edits | Optimistic concurrency |
| Missed notifications | Ephemeral events | Stale device view | Durable account change log |
| Attachment growth | Large blobs in metadata database | Expensive backups | Immutable object storage |
| Domain skew | One destination consumes relay slots | Healthy domains delayed | Fair domain scheduling |
| Stale index | Delayed deletion or permission update | Incorrect results | Authoritative result validation |

These problems require different remedies. Adding API replicas cannot resolve a saturated classifier or a hot mailbox partition. Likewise, increasing search capacity cannot repair an SMTP delivery outage. The architecture must expose queue depth and isolate the resource responsible for each bottleneck.

---

## 06 — Architecture Evolution

V1 monolith and database. V2 replicated API and SMTP ingress with protocol-specific load balancers. V3 durable staging and outbox, inbound classification workers and per-domain outbound retry queues. V4 account-sharded mailbox metadata, blob store, search index, change log and notification service. V5 home-region ownership, replicated storage and fenced failover; independent regional SMTP pools.

### V1 — Single application and database
`architecture.png`: establish the mailbox data model, account authorization and basic SMTP interaction. A single deployment is simple to debug but creates shared failure and scaling limits.

### V2 — Replicated ingress and APIs
`architecture-v2.png`: distribute HTTP requests across healthy API replicas and use protocol-appropriate routing for SMTP connections. An SMTP transaction remains on its selected connection; a load balancer cannot migrate an unfinished transaction transparently. Shared durable storage allows replicas to serve the same account without relying on local memory. Replication must provide the stated single-node durability guarantee, not merely asynchronous copies.

### V3 — Durable asynchronous delivery
`architecture-v3.png`: separate inbound staging, classification and outbound relay. Persist content and job intent before acknowledging ownership. A transactional outbox couples mailbox changes to durable event publication. Workers claim jobs with leases and retry after failures. Idempotent consumers prevent repeated local processing from creating duplicate mailbox items. Remote SMTP still has ambiguous outcomes that local deduplication cannot eliminate.

### V4 — Independent mailbox, search and sync services
`architecture-evolved.png`: partition metadata by account, move bodies and attachments to object storage, and maintain an account change log. Search consumers update an inverted index asynchronously. Notification workers emit coalesced hints. A mailbox transaction remains the source of truth for labels, draft versions and deletion. Separate pools protect inbox operations from expensive indexing and classification.

### V5 — Regional deployment
`architecture-global.png`: assign an authoritative home region to each account. Regional API and SMTP pools route durable operations to the owner. A standby can be promoted only after fencing the old writer and evaluating replication position. Synchronous cross-region replication reduces disaster loss but increases latency; asynchronous replication requires an explicit nonzero potential loss window. The original design does not specify numerical regional RPO/RTO, so those targets remain open for review. Clients reconnect and resume from durable cursors after failover.

The diagram filenames are the existing companion assets. The descriptions are proposed architectural interpretations, not claims about Google infrastructure.

---

## 07 — Components

| Component | Responsibility |
|---|---|
| API gateway | Authentication, quota, routing |
| SMTP ingress | Accept mail only after durable staging |
| Policy workers | Authentication checks, malware scanning, spam and category classification |
| Mailbox service | Account-scoped message, thread and label metadata |
| Blob store | Immutable message bodies and attachments with authorized access |
| Outbox and relay | Durable recipient jobs, DNS MX, retry and bounce |
| Search index | Account-scoped inverted index, asynchronous updates |
| Change log | Monotonic account cursor, tombstones and sync |
| Notification service | Coalesced hints; clients fetch authoritative changes |

### Component identifiers and ownership
| Component ID | Component | State / responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Healthy API and protocol ingress routing |
| TBD | Mail API / gateway | Authentication, quotas and request validation |
| TBD | SMTP ingress | Durable inbound acceptance |
| TBD | Classifier | Policy, scanning and categorization |
| TBD | Mailbox service | Authoritative account metadata |
| TBD | Blob store | Durable immutable content |
| TBD | Relay / outbox | Recipient-specific delivery state |
| TBD | DNS resolver | TTL-aware MX lookup |
| TBD | Search index | Derived account-scoped retrieval |
| TBD | Change log | Durable account mutation history |
| TBD | Notification service | Non-authoritative wake-up hints |

Only CMP-001 is confirmed in the supplied component mapping. Other IDs must be assigned through the component catalogue rather than invented here.

### Storage and consistency
The mailbox database owns message identity, thread membership, labels, drafts and change sequences. The blob store owns encoded content; metadata refers to a blob only after durable upload. A failed metadata commit can leave an orphan upload, which is removed after a safe grace period. Reference-aware garbage collection must respect retention and legal holds.

The search index and notification service are derived systems. They may lag without changing the authoritative mailbox. A broker transports events but does not replace the database transaction. Consumer checkpoints and event versions make replay safe. The classifier's output includes a policy version and category decision so that changes can be audited without exposing private message bodies in operational logs.

---

## 08 — Data Flow

Inbound SMTP stages content, classifies it, commits mailbox metadata and a change event atomically, then schedules indexing and notification. Outbound API commits sent copy and outbox together using an idempotency key. Relay resolves MX and handles temporary or permanent responses. Search retrieves candidate IDs and rechecks current account permissions and deletion state. Draft edits use version checks; conflicts return current version for reconciliation.

Data model: Account(account_id, quota); Message(account_id, message_id, blob_id, thread_id, received_at, version); Label(account_id, label_id); MessageLabel(account_id, message_id, label_id); Draft(account_id, draft_id, version, blob_id); Change(account_id, sequence, operation); DeliveryJob(job_id, recipient, attempt, next_attempt, state). Partition by account; indexes on account/time and account/thread. Thread grouping uses message references and subject heuristics, not subject alone.

### Flow A — Incoming mail
1. SMTP ingress validates the envelope recipient and applicable acceptance policy.
2. Persist encoded content and a stable staging job. Return SMTP 250 only after durable commit; temporary capacity failures receive a temporary refusal.
3. Classifier consumes the staging job, evaluates authentication and scanning policy, and chooses inbox, spam or policy hold.
4. Commit the mailbox item, labels and account change event atomically. Repeated processing of the same staging ID returns the existing result.
5. Publish durable events for indexing and notification. The index checkpoint is recorded only after successful application.

### Flow B — Sending mail
A proposed API contract is `POST /v1/mail/send` with an idempotency key and an authorized draft or content reference. The server validates account quota, envelope recipients and content. It commits the sent copy and recipient job intent together. A response of accepted for delivery does not mean remote acceptance. The relay resolves MX records, attempts SMTP and records each recipient's response independently. Temporary failures are retried; permanent failures produce an appropriate delivery status notification. A timeout after remote acceptance can cause duplicate external delivery.

### Flow C — Labels, threads and search
A label mutation supplies the message ID, desired label operation and expected version. The mailbox transaction updates the association and change log. Search uses an account-scoped inverted index to retrieve candidate IDs, then validates current authorization, deletion and applicable query predicates against authoritative metadata. This prevents stale index entries from exposing deleted or inaccessible content. Recent matches can still be missing until indexing catches up. Thread grouping uses References and In-Reply-To relationships plus conservative heuristics; subject alone is insufficient.

### Flow D — Draft and device synchronization
The laptop updates a draft with its expected version. A successful transaction increments the version and appends an account change event. A conflicting edit returns the current version for user or client reconciliation. The phone receives a notification hint and fetches changes after its saved cursor. It advances the cursor only after applying the returned page. Lost or duplicated hints are harmless when the durable change log remains available. An expired cursor requires a consistent snapshot with a watermark followed by incremental replay, so changes during the snapshot are not missed.

### Flow E — Attachments
Upload to account-authorized staging, enforce size and quota, scan according to policy, then bind the immutable blob to the message. Downloads require current account authorization. Expire abandoned uploads and reclaim unreferenced content only after retention requirements are satisfied.

### Illustrative records
```json
{"account_id":"a1","message_id":"m42","thread_id":"t9","blob_id":"b7","version":3,"labels":["INBOX","Course"]}
```
```json
{"account_id":"a1","sequence":105,"operation":"label_added","message_id":"m42","version":3}
```
Use unique keys for account/message, account/message/label, account/change sequence and account/idempotency key. A delivery job has its own recipient and attempt state. The examples illustrate the proposed schema, not the public Gmail API wire format.

---

## 09 — Failure Scenarios

| Failure | Recovery |
|---|---|
| Remote SMTP 4xx | Backoff with jitter and bounded retry lifetime |
| Remote SMTP 5xx | Permanent failure and delivery status notification where appropriate |
| Ambiguous remote acknowledgment | Retry may duplicate; do not promise exactly-once Internet delivery |
| Classifier unavailable | Hold staged mail for scanning; do not silently bypass policy |
| Search outage | Inbox remains available; replay index events |
| Stale sync cursor | Full mailbox resync followed by incremental changes |
| Region failure | Fence old writer, promote replica after checking replication position |

### Additional failure analysis
| Failure | Detection | Recovery and invariant |
|---|---|---|
| Lost send acknowledgment | Client timeout | Retry same idempotency key; no second local submission |
| Worker crashes after claim | Lease expiration | Reclaim job; stable IDs protect local effects |
| Blob write fails | Storage error | Do not commit references to unavailable content |
| Duplicate index event | Version/checkpoint mismatch | Ignore older versions; preserve deletion tombstones |
| Notification outage | Delivery errors | Clients use periodic or foreground sync |
| Draft version conflict | Conditional update fails | Return current version; preserve both edits for reconciliation |
| Hot account | Partition latency and throttling | Isolate workload; maintain account change ordering |

For example, if the index is unavailable for 60 seconds at the default inbound rate, 173,640 index events accumulate. At recovery, 3,500 updates/s minus 2,894 new events/s leaves 606/s for backlog drainage. The idealized drain time is ceil(173,640/606) = 287 seconds. This excludes sent-copy indexing, retries and variable production processing times, consistent with the companion simulation. Inbox commits continue during the outage.

During a durable-store outage, reject new acceptance rather than claim success. Previously accepted jobs remain durable; after recovery, replay them and monitor age. For regional failure, report the actual replication position and do not claim zero disaster loss unless the replication protocol guarantees it.

---

## 10 — Scaling

Shard mailbox metadata by account; isolate exceptionally busy accounts with subpartitions and bounded concurrency. Separate SMTP domain queues to avoid head-of-line blocking. Scale classification and indexing consumers by queue age. Cache recent mailbox pages with versioned invalidation. Store large immutable bodies separately; apply per-account quota and garbage collection only after references expire.

### 10×, 100× and 1,000× evolution
At 10× baseline traffic, peak inbound reaches approximately 28,940/s and new outbound recipient jobs reach 23,160/s using the rounded baseline. Scale staging, classifier, mailbox and relay pools independently; partition account metadata and benchmark index updates. Horizontal scaling is not automatically linear because shared storage and hot accounts can dominate.

At 100×, use multiple independent account-placement cells with bounded failure domains. Each cell has its own mailbox partitions, queues and index capacity. Route accounts through a placement directory; avoid broadcasting a search to unrelated accounts. Separate large-account partitions only with a defined account cursor and consistency contract.

At 1,000×, regional cells, automated placement and migration, admission control and independent recovery become essential. Migrate an account by copying a snapshot, replaying changes, fencing the old writer and switching ownership. This is a conceptual scaling exercise, not a claim that these workloads have been validated.

### Scaling signals
Scale API pools on request latency and concurrency; classification on oldest staging age; relay on ready jobs, delayed retries and domain response patterns; search on indexing age and query latency. Storage capacity must account for replication, backups and retention. A busy destination domain should not consume all workers: use bounded per-domain concurrency and fair scheduling. Cache recent mailbox pages with account/version keys, never as a replacement for authoritative permission checks.

---

## 11 — Trade-offs

Strong mailbox writes simplify labels and draft versions but increase cross-region latency. Asynchronous search improves write throughput but permits temporary stale results. Home-region ownership avoids conflicting writers but may slow distant clients. Classification protects users but false positives require spam recovery and feedback. Push hints save polling traffic but cannot replace durable sync.

| Decision | Selected approach | Benefit | Sacrifice / revisit condition |
|---|---|---|---|
| Labels vs physical folders | Many-to-many associations | Flexible organization without body copies | More metadata joins; revisit indexing under load |
| Search consistency | Async index plus authoritative checks | Isolates writes | Recent matches may be absent |
| Draft concurrency | Expected-version updates | Prevents silent overwrite | Conflict reconciliation required |
| Delivery | Durable per-recipient jobs | Independent retries | Queue storage and remote duplicate uncertainty |
| Notifications | Coalesced hints plus cursor | Less idle polling | Clients must implement resync |
| Regional ownership | One authoritative writer | Simpler account ordering | Remote latency and failover complexity |
| Classification | Stage then scan | Policy enforcement | Delayed visibility during outage |

### Decision record example
Context: search indexing becomes unavailable during an inbound burst. Options are synchronous indexing in the mailbox transaction or asynchronous updates through a durable event. Choose asynchronous indexing because inbox durability is more important than immediate search visibility. The sacrifice is temporary search incompleteness; mitigate with freshness indicators, replay and authoritative validation. Revisit if measured freshness consistently exceeds the target despite sufficient consumer capacity. This decision does not permit bypassing authorization or returning deleted content.

---

## 12 — Cost

Illustrative steady-state annual content footprint: 7.665 PB replicated. At assumed $0.02/GB-month, end-of-year storage run rate is $153,300/month; not a Google price. Add search, compute, network, backups and scanning. If a worker processes 200 messages/s, peak inbound requires ceil(2894/200)=15 workers, or 19 with 25% additional throughput relative to offered load. Benchmark before deployment.

### Transparent cost worksheet
| Item | Illustrative calculation | Monthly amount |
|---|---|---:|
| Year-end replicated content | 7,665,000 GB × $0.02 | $153,300 |
| New replicated content in 30 days | 630,000 GB × $0.02 | $12,600 run-rate increment |
| Outbound payload | 40M jobs/day × 100 KB × 30 | 120 TB transfer |
| Example outbound transfer charge | 120,000 GB × hypothetical $0.05 | $6,000 |

The new-content run-rate increment is not an additional charge to add to the year-end footprint; it describes how the footprint grows. Outbound transfer excludes retries, protocol overhead, downloads and replication. The unit prices are hypothetical and not current provider quotes. Managed storage may already include replication; avoid charging for replicas twice.

For classification, 2,894/200 = 14.47, so 15 workers are the theoretical minimum at the assumed benchmark. Applying 25% additional throughput gives ceil(2,894 × 1.25 / 200) = 19 workers. This is additional capacity relative to load, not a guarantee of 25% idle capacity. To target at most 75% utilization, use ceil(2,894/(200 × 0.75)) = 20 workers. Real worker throughput depends on message sizes and scanning complexity.

Total cost also includes API compute, classifier compute, index storage and replicas, queue operations, database metadata, monitoring, backups, network and disaster recovery. Measure cost per accepted message, per active account and per retained GB. Retention and attachment lifecycle are major cost drivers; never delete content solely to meet a cost target without respecting user and policy requirements.

---

## 13 — Security

TLS for client access and SMTP where negotiated; encryption at rest, managed keys, OAuth scopes, MFA, account-scoped authorization and audit trails. Validate SPF/DKIM/DMARC as appropriate; scan attachments, isolate suspicious content, protect against abusive sending and enforce quotas. Do not log message bodies or credentials. Standard email is not automatically end-to-end encrypted. Deletion must propagate to indexes and respect documented retention policies.

### Threat and control matrix
| Threat | Defensive control |
|---|---|
| Account takeover | MFA, scoped OAuth, session revocation and anomaly monitoring |
| Cross-account access | Server-side account authorization on metadata, search and blobs |
| Malicious attachments | Policy scanning, safe rendering and restricted downloads |
| Abusive sending | Authenticated submission, quotas and reputation monitoring |
| Spoofed sender domain | SPF, DKIM and DMARC evaluation with alignment |
| Stale search deletion | Authoritative validation and versioned tombstones |
| Credential leakage | Secret management, rotation and redacted logs |

SPF evaluates authorization of sending hosts for the relevant envelope identity; DKIM verifies a domain signature over selected message content and headers; DMARC evaluates alignment with the visible From domain and publishes handling policy. These mechanisms do not establish that message content is trustworthy. The proposed service uses TLS for client access and negotiated SMTP transport with applicable transport policy; this does not imply universal end-to-end encryption.

Apply least privilege to worker identities: an indexing worker should not be able to modify account credentials. Keep private attachment objects inaccessible by default and authorize each download. Limit notification payloads to non-sensitive hints. Deletion must remove user-visible access immediately at the authoritative layer and propagate to derived indexes; physical reclamation follows retention and backup policy. Audit administrative access without recording message bodies unnecessarily. Test account isolation with synthetic accounts before release.

---

## 14 — Observability

Track submission and mailbox p95 latency, queue age by domain, classification lag, spam false-positive feedback, index freshness, sync cursor errors, storage quota, replica lag and delivery status. Alert on sustained queue age or replication lag. Use synthetic test mail and redacted trace IDs, not private content.

| Metric | Type | Interpretation |
|---|---|---|
| mailbox_request_duration_ms | Histogram | API p95 and p99 by operation |
| submission_accepted_total | Counter | Durable accepted submissions |
| staging_oldest_age_seconds | Gauge | Classification delay |
| mailbox_commit_total | Counter | Inbox and spam commit volume |
| index_backlog_events | Gauge | Pending index events, not seconds |
| index_freshness_seconds | Histogram | Commit-to-index elapsed time |
| relay_attempt_total | Counter | Recipient attempts by response class |
| relay_oldest_ready_age_seconds | Gauge | Delivery queue health |
| sync_cursor_expired_total | Counter | Resync pressure |
| draft_conflict_total | Counter | Concurrent editing conflicts |
| replication_lag_seconds | Gauge | Disaster recovery exposure |

### Logs, traces and alerts
Correlate staging IDs, message IDs and delivery job IDs across asynchronous stages. Use opaque identifiers and restrict access to diagnostic logs. Avoid high-cardinality account labels in general metrics. Track domain-level delivery health with bounded aggregation.

Proposed alerts include sustained p95 submission latency above 300 ms, index freshness above 10 seconds, increasing oldest staging age and replication lag beyond the approved recovery objective. Threshold durations should be calibrated with load tests and SLO burn rates. Synthetic test mail can validate submission, local delivery, indexing and sync without exposing private content. A successful SMTP response alone does not validate the entire mailbox journey.

---

## 15 — Simulation

Model one-second ticks for inbound staging, classification, mailbox commits, search indexing and outbound relay. Learners change arrival rate, worker capacity and outages; observe queue growth, search lag and domain isolation. See simulation-spec.md for equations and tests.

### Existing simulation controls
| Control | Default | Meaning |
|---|---:|---|
| inbound | 2894 | Incoming mail/s |
| stagingCap | 4000 | Staging writes/s |
| classifierCap | 3500 | Classification/s |
| spamShare | 0.1 | Spam fraction |
| mailboxCap | 4000 | Mailbox commits/s |
| indexCap | 3500 | Index updates/s |
| sends | 1158 | Outgoing submissions/s |
| sendCap | 1500 | Durable submissions/s |
| recipients | 2 | External recipients/send |
| relayCap | 3000 | Recipient attempts/s |
| slowShare | 0.25 | Slow domain fraction |
| slowDown | false | Slow domain outage |
| retryDelay | 10 | Retry delay ticks |
| maxAttempts | 5 | Maximum attempts |
| indexDown | false | Search outage |
| classifierDown | false | Classifier outage |
| storeDown | false | Durable store outage |

### Deterministic tick model
Initialize queues and counters to zero. Inbound accepted = 0 when storeDown, otherwise min(inbound, stagingCap). Refused = inbound - accepted. Append accepted to staging FIFO. Classified = 0 when storeDown or classifierDown, otherwise min(staging backlog, classifierCap). Remove classified, assign floor(classified × spamShare) to spam and the remainder to inbox, then append to mailbox FIFO. Committed = 0 when storeDown, otherwise min(mailbox backlog, mailboxCap). Append one index event per commit. Indexed = 0 when indexDown or storeDown, otherwise min(index backlog, indexCap). Index backlog is a count, not a latency measurement.

Outgoing accepted = 0 when storeDown, otherwise min(sends, sendCap). Create accepted × recipients jobs; floor(jobs × slowShare) go to the slow domain. Release due delayed jobs at the start of relay processing. Alternate nonempty domain FIFOs up to relayCap unless storeDown. Each job is attempted at most once per tick. Healthy jobs succeed; slow jobs temporarily fail only when slowDown. Failed jobs retry at tick + retryDelay unless maxAttempts is reached, when they expire. The model excludes sent-copy indexing, local recipients and ambiguous SMTP outcomes.

### Experiments and expected outcomes
| Scenario | Setup | Expected result |
|---|---|---|
| Healthy | Defaults | 2894 commits and indexed events; 2316 remote accepted per tick |
| Search outage | indexDown=true | Index backlog grows 2894/tick; mailbox continues |
| Classifier outage | classifierDown=true | Staging grows 2894/tick; no new commits from empty state |
| Traffic burst | inbound=6000 | 4000 accepted, 2000 refused; staging grows 500/tick |
| Slow domain | slowDown=true | Healthy jobs continue; slow jobs retry or expire |
| Store outage | storeDown=true | No new acceptance; durable queues retained |
| Recovery | Restore capacity | Backlogs drain only where capacity exceeds arrivals |

At default classification, floor(2894 × 0.1) = 289 spam and 2605 inbox commits per healthy tick. The slow-domain allocation is floor(2316 × 0.25) = 579 jobs. Display queued, committed and indexed states separately. Check conservation: cumulative inbound accepted = staging backlog + mailbox backlog + cumulative commits; cumulative commits = indexed total + index backlog; inbox plus spam commits = total commits; created recipient jobs = remote accepted + expired + ready + delayed jobs. Reset must reproduce identical results for identical controls. This is an educational model, not a measured Gmail benchmark.

---

## 16 — Design Challenge

A burst triples inbound traffic while search is unavailable. Keep mailbox writes available, prevent unscanned delivery and recover the index without starving new messages. Explain capacity, backpressure, replay and user-visible status.

### Deliverables and evaluation
The learner must submit a requirements table, capacity worksheet, staged architecture, mailbox schema, data-flow sequence, failure timeline and decision record. Include a demonstration of a draft conflict, a lost notification and a deleted message that remains temporarily present in the index. Explain why each is handled by authoritative state rather than trusting a derived view.

For the triple inbound burst, 2,894 × 3 = 8,682 arrivals/s. With default staging capacity, 4,000 are accepted and 4,682 temporarily refused per tick. Classification processes 3,500, so staging grows 500/tick. With search disabled, the index grows 3,500/tick from an initially empty pipeline. The learner must distinguish refused mail (still the sending server's responsibility) from accepted backlog (the local service's responsibility). After restoring normal arrivals and search, explain which queues drain and at what net rates. Do not bypass scanning to make the backlog disappear.

Success requires correct conservation equations, account isolation, durable acceptance, explicit search staleness and justified capacity changes. A design that falsely acknowledges unpersisted mail or exposes another account's content requires remediation regardless of numerical score.

---

## 17 — AI Interview

1. Why separate labels from folders? Multiple labels can reference one message.
2. Why acknowledge SMTP only after durable staging? To avoid losing accepted mail.
3. How do you handle stale search? Recheck authoritative metadata and replay index changes.
4. How do devices recover missed notifications? Fetch changes using a cursor or full resync.
5. Why cannot SMTP guarantee exactly-once delivery? Remote acknowledgment can be lost after acceptance.

### Interviewer question bank
| ID | Difficulty | Question | What a strong answer should cover |
|---|---|---|---|
| Q01 | Beginner | Why use labels rather than duplicate folders? | Many-to-many associations, one body |
| Q02 | Beginner | What distinguishes SMTP acceptance from reading? | Transfer of responsibility, no read guarantee |
| Q03 | Beginner | What is a conversation thread? | Message references, conservative grouping |
| Q04 | Intermediate | How does a draft conflict resolve? | Expected version, reconciliation |
| Q05 | Intermediate | Why use durable staging? | Acceptance boundary, replay |
| Q06 | Intermediate | How does search recover after an outage? | Durable events, checkpoints, versions |
| Q07 | Intermediate | How do devices recover missed hints? | Cursor, snapshot watermark, replay |
| Q08 | Intermediate | How do you isolate slow domains? | Fair scheduling, bounded concurrency |
| Q09 | Advanced | Why is SMTP not exactly once? | Ambiguous remote acknowledgment |
| Q10 | Advanced | How do you migrate a hot account? | Snapshot, replay, fencing, cursor contract |
| Q11 | Advanced | How do you prevent stale index disclosure? | Account scope, authoritative checks, tombstones |
| Q12 | Advanced | How do you estimate storage and recovery cost? | Encoded size, replication, retention, backlog rates |

Evaluate assumptions, numerical reasoning, failure boundaries, privacy and trade-offs. Ask candidates to distinguish public Gmail features from proposed internal implementation.

---

## 18 — Architecture Score

### Proposed evaluation rubric
| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | User journeys and measurable targets |
| Scalability | 15 | Account placement, worker and storage sizing |
| Reliability | 15 | Durable acceptance, retry and recovery |
| Latency and performance | 10 | API latency and search freshness |
| Data design and consistency | 15 | Labels, threads, drafts and change log |
| Security | 10 | Account isolation and policy controls |
| Cost efficiency | 10 | Transparent storage and transfer model |
| Trade-off justification | 10 | Decision records and alternatives |
| Observability and operations | 5 | Metrics, alerts and failure drills |
| **Total** | **100** | |

### Scoring guidance
0 = missing or incorrect; 1 = mentioned without explanation; 2 = partially explained; 3 = correct and reasonably justified; 4 = detailed, measurable and handles edge cases. Weighted score = sum of (dimension score / 4 × dimension weight). Record reviewer evidence and comments. Do not assign a measured production score without testing. The earlier five-dimension illustrative scores are replaced by this mentor-aligned rubric.

### Review checklist
Confirm all five architecture assets match the proposed stages, validate the companion simulation acceptance checks, test account isolation and durable-store failure, and verify public documentation listed in `references.md`. Research status remains educational draft pending human review.

---
