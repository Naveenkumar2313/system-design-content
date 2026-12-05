# CS-031 — Design In-App Notification System

## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-031 |
| System name | In-App Notification System |
| Real-world reference | GitHub notifications, social and collaboration app inboxes |
| Category | COMMUNICATION & COLLABORATION |
| Category number | Not supplied |
| Case number | 31 |
| Difficulty | Advanced |
| Short description | Durable personalized notification inbox with live updates and synchronized read state |
| Primary users | Application users, developers, operations teams |
| Key concepts | Outbox, fan-out, WebSocket, cursor pagination, deduplication, unread counters |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-05 |

### Scope and assumptions
Design a multi-tenant notification inbox for authenticated users. Push, SMS and email are excluded. Live signals are hints; the persisted inbox is authoritative. All targets and capacity estimates are illustrative.

## 01 — Story
A teammate mentions a student in a project discussion. The application emits an event, the notification service checks membership and preferences, saves an inbox item and signals connected devices. The bell count increases. Reading the item on a laptop updates the phone too. A disconnected device catches up from the inbox when it returns.

## 02 — Requirements
| ID | Requirement | Priority |
|---|---|---|
| FR01 | Accept authenticated events with stable event IDs | Must |
| FR02 | Resolve authorized recipients and preferences | Must |
| FR03 | Persist personalized inbox items exactly once per logical recipient | Must |
| FR04 | List notifications with cursor pagination | Must |
| FR05 | Mark individual items read and synchronize across devices | Must |
| FR06 | Mark all items read through a captured sequence watermark | Must |
| FR07 | Deliver live hints to connected sessions | Must |
| FR08 | Group related items and expire old entries | Should |

Targets: 99.95% inbox API availability, p95 list latency below 200 ms, p95 event-to-inbox below 2 seconds at healthy load. Live hints are best effort; durable inbox writes are not.

## 03 — Scale
Assume 5 million daily active users, 20 million source events/day, average three eligible recipients/event. 60 million inbox items/day = 694.44/s average, 6945/s rounded peak at 10x. At 512 bytes/item, 30.72 GB/day; 30 days = 921.6 GB raw, 2.765 TB with three replicas, excluding indexes. Assume 500,000 simultaneous sockets and two sessions per online recipient. At 40% online recipients, peak live hints ≈ 5556/s. At 256 bytes/hint, payload bandwidth ≈ 1.42 MB/s, excluding transport overhead.

## 04 — Naive Architecture
A single application server writes notifications to SQL and clients poll every ten seconds. This is easy to debug and sufficient for a small community. At 500,000 clients, polling alone produces 50,000 requests/s even when nothing changes.

## 05 — Problems
Synchronous audience expansion delays the source action; polling wastes resources; duplicate events inflate counts; reconnect storms overload reads; a popular workspace creates hot partitions; stale permissions can reveal sensitive previews. Concurrent read operations can decrement a counter twice.

## 06 — Architecture Evolution
V1 single server and polling. V2 stateless API replicas behind a load balancer with shared inbox storage. V3 transactional source outbox, durable event broker and idempotent fan-out workers. V4 partitioned inbox, transactional unread counts, preference and authorization checks, live gateway and reconciliation. V5 regional gateways and home-region ownership of each inbox, replicated durable state and fenced failover.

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

## 08 — Data Flow
Producer commits business action and outbox together. Relay publishes event; worker resolves recipients and commits item, counter and change outbox in one transaction. A duplicate key produces no second increment. Gateway sends a version hint after commit. Client fetches authorized content using GET /notifications?before=cursor; GET /notifications/changes?after=sequence returns changes or requires full resync when history is unavailable. PATCH /notifications/{id}/read is idempotent. POST /notifications/read-all captures a sequence watermark and affects only items at or below it. Recheck access on reads; hide revoked content and reconcile counters.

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

## 10 — Scaling
Partition inboxes by tenant and user hash; maintain per-user ordering, not global ordering. Paginate large audiences and throttle noisy tenants. Scale fan-out by oldest job age and gateway fleet by sockets and egress. Use bounded client buffers and jittered reconnects. For exceptionally large audiences, consider shared announcement records with per-user read state, accepting more expensive reads.

## 11 — Trade-offs
Fan-out on write gives fast personalized reads but duplicates storage; fan-out on read saves writes but complicates unread counts. WebSocket reduces polling but needs connection management. Transactional counters provide consistency at extra write cost. Grouping reduces clutter but must not silently change read semantics: count unread underlying items, not visual groups.

## 12 — Cost
Illustrative monthly storage at $0.10/GB for 2765 GB = $276.50; 20 workers at $80/month = $1600; 25 gateway instances at $100/month = $2500; broker and API budget $1500. Subtotal $5876.50/month before network, backups, indexes, monitoring and taxes. Gateway assumption 20,000 sockets/instance requires load testing and spare capacity. Prices are hypothetical, not quotes.

## 13 — Security
Authenticate producers and users, scope every query by tenant and recipient, validate source object access, sanitize text and deep links, avoid sensitive previews in live hints, encrypt transport and storage, limit event rates, enforce retention and deletion, and audit administrative changes. Preferences must be checked before creation; revoked permissions must also be enforced on reads.

## 14 — Observability
Track event acceptance, outbox age, fan-out lag, duplicate rate, inbox commit latency, counter drift, socket count, reconnect rate, hint drops and authorization denials. Trace using event ID without logging message content. Alert on sustained lag above the two-second target or growing oldest job age.

## 15 — Simulation
Use deterministic ticks to visualize event expansion, queue growth, durable inbox writes, unread counts, live hints, duplicate suppression and offline catch-up. See simulation-spec.md for controls and acceptance tests.

## 16 — Design Challenge
A workspace announcement targets one million eligible users while personal mentions must remain timely. Propose paginated fan-out, separate priority lanes, fair tenant quotas and backpressure. Explain how reconnecting clients recover and how read-all avoids marking later arrivals read. Evaluate queue age and storage amplification.

## 17 — AI Interview
1. Why is WebSocket delivery not the source of truth? Expected: disconnects and lost hints; durable inbox and cursor recovery.
2. How do you avoid duplicate unread counts? Expected: unique key and atomic counter update.
3. What happens when two devices mark the same item read? Expected: conditional unread-to-read transition.
4. How do you handle a hot tenant? Expected: paginated fan-out, quotas, fair scheduling.
5. Why use a read-all watermark? Expected: preserve later arrivals.
6. How do you prevent cross-tenant leaks? Expected: scoped identity and current authorization checks.

## 18 — Architecture Score
| Dimension | Score / 5 | Rationale |
|---|---:|---|
| Scalability | 4 | Partitioned writes and paginated fan-out |
| Reliability | 4 | Durable outbox and idempotent replay |
| Consistency | 4 | Per-user transactions; regional lag remains |
| Security | 4 | Tenant scoping and permission rechecks |
| Cost efficiency | 3 | Fan-out duplicates records |
| Simplicity | 3 | Multiple asynchronous components |

Total: 22/30, illustrative design assessment, not benchmark results.
