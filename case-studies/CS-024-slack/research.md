# CS-024 — Design Slack

Educational Slack-like architecture; not a claim about Slack production infrastructure.

## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-024 |
| System name | Slack |
| Real-world reference | Slack |
| Category | COMMUNICATION & COLLABORATION |
| Category number | Not supplied |
| Case number | 24 |
| Difficulty | Advanced |
| Short description | Workspace-based real-time collaboration and searchable conversations |
| Primary users | Members, guests, administrators, integration developers |
| Key concepts | WebSocket, pub/sub, tenant isolation, fan-out, indexing, outbox, cursor sync |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-05 |

### Scope and assumptions
Text, channels, DMs, threads, reactions, files, search and notifications. Calls and collaborative document editing excluded. All numerical targets are illustrative. Unlike a Signal-like design, the proposed service can process authorized message content for search; TLS and encryption at rest are required.

## 01 — Story
A project team needs a shared conversation that remains searchable after members disconnect. A workspace is a tenant; a channel is a conversation within it. A thread groups replies beneath a parent message.

### Actors and journey
A member joins an authorized channel, sends a message, receives a durable acknowledgment, and teammates receive live updates. Offline teammates later synchronize from a cursor. A colleague searches for the message and replies in a thread. Administrators manage membership and retention.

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

Non-functional targets: 99.95% monthly send availability; p95 durable acknowledgment under 200 ms and online delivery under 500 ms within home region at design load; search freshness under 10 s normally. Per-conversation ordering, no acknowledged loss under single-node failure, tenant isolation, and bounded retries. These are design goals, not measured Slack SLOs.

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

## 04 — Naive Architecture
One application handles authentication, message writes, WebSockets and SQL search. A relational database stores memberships and messages. A single server broadcasts after commit. See architecture.png. This is easy to build but cannot reliably recover a broadcast lost after commit.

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

## 06 — Architecture Evolution
- V1 (architecture.png): single app and SQL database.
- V2 (architecture-v2.png): load balancer, replicated gateways and shared connection routing; database remains authoritative. Reconnect retrieves missed messages.
- V3 (architecture-v3.png): message service commits message and outbox atomically; relay publishes durable events; delivery workers route to gateways. At-least-once delivery requires deduplication.
- V4 (architecture-evolved.png): conversation-sharded storage, independent search and notification consumers, object storage, membership authorization. Large channels use batched gateway fan-out rather than durable copies per member.
- Global (architecture-global.png): workspace home region owns writes; regional gateways relay requests; replicated standby is fenced before promotion. Asynchronous cross-region replication may lose recent writes during regional disaster; explicit RPO target of 60 seconds and RTO target of 15 minutes require testing. No global total ordering.

## 07 — Components
| Component | Responsibility |
|---|---|
| Load balancer | Route connections to healthy gateways |
| Gateway | Authenticate sockets, heartbeat, bounded buffers |
| Authorization service | Workspace/channel membership and roles |
| Message service | Validate, deduplicate, assign conversation sequence |
| Message store | Durable records and transactional outbox |
| Event broker | Replayable conversation-keyed events |
| Delivery workers | Route events to online authorized sessions |
| Search index | Tenant-scoped text retrieval; recheck permissions |
| Notification worker | Mentions, preferences, quiet hours, dedup |
| Object storage | Private files with scoped short-lived URLs |
| Presence cache | Ephemeral online status with TTL |

## 08 — Data Flow
POST /workspaces/{w}/conversations/{c}/messages with client_message_id, text and optional thread_root_id. Authenticate, verify membership and parent conversation, then atomically store message, sequence and outbox. Return message_id and sequence after commit. Consumers deliver events asynchronously. GET messages?after_seq=... restores gaps; use paginated snapshots when cursors expire. Search results are filtered by current authorization, including snippets. Edits and deletes emit versioned events; deletion removes search content and follows retention policy.

Example record: workspace_id=w1, conversation_id=c9, message_id=m42, seq=42, author_id=u7, thread_root_id=null, version=1. Unique key (workspace_id, conversation_id, sender_id, client_message_id) deduplicates sends. Sequence allocation is transactional; clients must not assume every visible sequence is contiguous after deletion or access changes.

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

## 10 — Scaling
10×: increase gateways and delivery workers, partition by conversation, isolate search. 100×: distribute workspace placement across regions, dedicate partitions to hot channels, batch per gateway, rate-limit reconnects. 1,000×: use cell-based isolation, independent failure domains and automated placement. A single hot conversation still has an ordering bottleneck; benchmark sequencer and choose batching or explicitly weaker ordering. Track connection count, fan-out, bytes/sec and partition skew rather than sends alone.

## 11 — Trade-offs
| Choice | Benefit | Cost |
|---|---|---|
| WebSocket vs polling | Low latency | Stateful connections |
| Durable log vs ephemeral pub/sub | Replay | Storage and lag |
| Fan-out on read vs per-user copies | Lower large-channel write amplification | More read work |
| Home-region writes vs multi-writer | Simpler ordering | Remote latency |
| Async search vs synchronous indexing | Fast sends | Eventual search freshness |
| Server-readable content vs E2EE | Search and retention | Stronger server trust requirement |

## 12 — Cost
Illustrative worksheet, not vendor pricing: 15 gateways × 730 hours × $0.20 = $2,190/month; 43.8 TB replicated steady-state message storage × $0.10/GB-month = $4,380/month; 18,520 peak deliveries/sec × 1 KB is 18.52 MB/s payload before overhead. Estimate actual monthly egress from average delivery rate, not peak. Add media, search, database compute, broker, backups, monitoring and cross-region traffic separately; subtotal is not total cost. Avoid double-counting replication if managed storage pricing already includes it.

## 13 — Security
TLS, encryption at rest, scoped tokens, role-based access, tenant keys on every query, private object storage, malware scanning, rate limits, audit trails and secret rotation. Recheck access for search, file downloads and subscriptions. Validate integration signatures and replay windows; least-privilege scopes. Retention and legal holds require explicit policy. Never log tokens or message bodies by default. No claim of end-to-end encryption.

## 14 — Observability
Measure send p50/p95/p99, connection count, reconnect rate, outbox age, broker lag, fan-out latency, search freshness, denied access and notification errors. Trace using opaque message/event IDs; avoid private content. Example alerts: p95 send >200 ms for 5 min, oldest outbox >30 s for 5 min, search lag >10 s for 10 min. Validate thresholds under load.

## 15 — Simulation
Learners send messages to channels and watch durable writes, asynchronous fan-out, search lag and reconnect recovery. Controls include send rate, recipients, gateway failures, broker availability and worker capacity. See simulation-spec.md for equations and scenarios. The model is deterministic and not a production benchmark.

## 16 — Design Challenge
Design a workspace with 50,000 members and a channel with 10,000 online readers. Preserve ordering, avoid per-recipient durable message copies, recover from broker failure and prevent revoked members from searching private messages. Submit architecture, capacity estimates, failure timeline and trade-off record.

## 17 — AI Interview
1. Why acknowledge only after durable commit?
2. How does a reconnect recover a missed event?
3. Why is a message outbox needed?
4. How do you handle a hot channel?
5. How do you prevent stale search permissions from leaking content?
6. What happens if a region fails during replication?
7. How do edits and deletes reach search and clients?
Evaluate reasoning, correctness, quantified capacity and explicit trade-offs.

## 18 — Architecture Score
| Dimension | Points |
|---|---:|
| Requirements and scope | 10 |
| Capacity and scaling | 15 |
| Architecture and data model | 20 |
| Reliability and ordering | 20 |
| Security and tenant isolation | 20 |
| Observability and cost | 10 |
| Trade-off clarity | 5 |
Total 100. Award full points only for justified, internally consistent designs; partial credit for incomplete reasoning. A cross-tenant data leak or false durability guarantee requires remediation regardless of score.
