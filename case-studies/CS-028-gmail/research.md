# CS-028 — Design Gmail

## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-028 |
| System name | Gmail |
| Real-world reference | Google Gmail |
| Category | COMMUNICATION & COLLABORATION |
| Category number | Not supplied |
| Case number | 28 |
| Difficulty | Advanced |
| Short description | Searchable, intelligent, synchronized email inbox |
| Primary users | Individuals and organizations |
| Key concepts | SMTP, labels, threads, search, change logs, spam classification, durable queues |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-05 |

### Scope and assumptions
Proposed Gmail-like system, not Google's private topology. Includes web/mobile mail, Internet delivery, labels, categories, drafts, search and notifications. Excludes calendar, advertising and model training. All scale, cost and SLO figures are illustrative.

## 01 — Story
A student receives an assignment email with an attachment. The inbox classifies it, groups replies into a conversation and lets the student apply a label without duplicating the message. A reply drafted on a laptop appears on a phone. Searching for the assignment finds it after indexing. If the recipient's mail server is unavailable, the outgoing reply remains queued for retry.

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

## 03 — Scale
Assume 10 million daily active accounts, 50 million inbound messages and 20 million submitted messages/day, average encoded size 100 KB, peak multiplier 5, two external recipients per submission. Inbound peak = ceil(50M/86400 × 5) = 2894/s; submission peak = 1158/s; outbound recipient jobs = 2316/s. Unique content = 7 TB/day or 2.555 PB/year; three replicas = 7.665 PB before indexes, metadata and backups. Assume 500,000 concurrent clients polling every 60 seconds: about 8334 requests/s; push hints reduce idle polling. Decimal units.

## 04 — Naive Architecture
A single application receives SMTP, serves the inbox, scans mail, searches a database and sends external messages synchronously. Easy to prototype, but slow remote servers and expensive search compete with inbox access.

## 05 — Problems
Remote SMTP timeouts tie up workers; large attachments inflate database backups; full scans make search slow; spam bursts delay legitimate mail; simultaneous draft edits conflict; a single database or region can halt the service.

## 06 — Architecture Evolution
V1 monolith and database. V2 replicated API and SMTP ingress with protocol-specific load balancers. V3 durable staging and outbox, inbound classification workers and per-domain outbound retry queues. V4 account-sharded mailbox metadata, blob store, search index, change log and notification service. V5 home-region ownership, replicated storage and fenced failover; independent regional SMTP pools.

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

## 08 — Data Flow
Inbound SMTP stages content, classifies it, commits mailbox metadata and a change event atomically, then schedules indexing and notification. Outbound API commits sent copy and outbox together using an idempotency key. Relay resolves MX and handles temporary or permanent responses. Search retrieves candidate IDs and rechecks current account permissions and deletion state. Draft edits use version checks; conflicts return current version for reconciliation.

Data model: Account(account_id, quota); Message(account_id, message_id, blob_id, thread_id, received_at, version); Label(account_id, label_id); MessageLabel(account_id, message_id, label_id); Draft(account_id, draft_id, version, blob_id); Change(account_id, sequence, operation); DeliveryJob(job_id, recipient, attempt, next_attempt, state). Partition by account; indexes on account/time and account/thread. Thread grouping uses message references and subject heuristics, not subject alone.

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

## 10 — Scaling
Shard mailbox metadata by account; isolate exceptionally busy accounts with subpartitions and bounded concurrency. Separate SMTP domain queues to avoid head-of-line blocking. Scale classification and indexing consumers by queue age. Cache recent mailbox pages with versioned invalidation. Store large immutable bodies separately; apply per-account quota and garbage collection only after references expire.

## 11 — Trade-offs
Strong mailbox writes simplify labels and draft versions but increase cross-region latency. Asynchronous search improves write throughput but permits temporary stale results. Home-region ownership avoids conflicting writers but may slow distant clients. Classification protects users but false positives require spam recovery and feedback. Push hints save polling traffic but cannot replace durable sync.

## 12 — Cost
Illustrative steady-state annual content footprint: 7.665 PB replicated. At assumed $0.02/GB-month, end-of-year storage run rate is $153,300/month; not a Google price. Add search, compute, network, backups and scanning. If a worker processes 200 messages/s, peak inbound requires ceil(2894/200)=15 workers, or 19 with 25% headroom. Benchmark before deployment.

## 13 — Security
TLS for client access and SMTP where negotiated; encryption at rest, managed keys, OAuth scopes, MFA, account-scoped authorization and audit trails. Validate SPF/DKIM/DMARC as appropriate; scan attachments, isolate suspicious content, protect against abusive sending and enforce quotas. Do not log message bodies or credentials. Standard email is not automatically end-to-end encrypted. Deletion must propagate to indexes and respect documented retention policies.

## 14 — Observability
Track submission and mailbox p95 latency, queue age by domain, classification lag, spam false-positive feedback, index freshness, sync cursor errors, storage quota, replica lag and delivery status. Alert on sustained queue age or replication lag. Use synthetic test mail and redacted trace IDs, not private content.

## 15 — Simulation
Model one-second ticks for inbound staging, classification, mailbox commits, search indexing and outbound relay. Learners change arrival rate, worker capacity and outages; observe queue growth, search lag and domain isolation. See simulation-spec.md for equations and tests.

## 16 — Design Challenge
A burst triples inbound traffic while search is unavailable. Keep mailbox writes available, prevent unscanned delivery and recover the index without starving new messages. Explain capacity, backpressure, replay and user-visible status.

## 17 — AI Interview
1. Why separate labels from folders? Multiple labels can reference one message.
2. Why acknowledge SMTP only after durable staging? To avoid losing accepted mail.
3. How do you handle stale search? Recheck authoritative metadata and replay index changes.
4. How do devices recover missed notifications? Fetch changes using a cursor or full resync.
5. Why cannot SMTP guarantee exactly-once delivery? Remote acknowledgment can be lost after acceptance.

## 18 — Architecture Score
Illustrative rubric (1–5): V1 availability 1, scalability 1, consistency 3, operability 2, security isolation 2 (9/25). V4: 4, 4, 4, 4, 4 (20/25). V5: 5, 5, 4, 3, 4 (21/25). Scores are teaching judgments, not measured Gmail performance. Validate with load tests, failure drills and security review.
