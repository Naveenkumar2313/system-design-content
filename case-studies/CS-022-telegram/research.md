# CS-022 — Design Telegram

> **Content status:** Proposed educational architecture for a Telegram-like messaging service; not a claim about Telegram's private infrastructure.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-017 |
| System name | Telegram-like Messaging System |
| Real-world reference | Telegram |
| Category | Messaging & Communication Systems (proposed) |
| Category number | Unverified |
| Case number | 17 (provisional) |
| Difficulty | Intermediate (with advanced extension topics) |
| Short description | Real-time cloud messaging, groups, channels and media sharing across devices |
| Primary users | Senders, recipients, group administrators, channel publishers |
| Key concepts | Persistent connections, ordering, durable logs, fan-out, synchronization, object storage |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-05 |

### Scope and assumptions
Cloud chats, groups, channels, media and multi-device sync are in scope. Voice/video calls, bots and end-to-end encrypted secret chats are extensions. All workload values are illustrative.

## 01 — Story
A sender sends a message to a friend who may be offline. The service saves the message, acknowledges it and delivers it to connected devices. Offline devices synchronize later. Groups support multiple participants; channels distribute posts to subscribers.

### Actors
Sender, recipient, group administrator, channel publisher and service operator.

### Core user journey
1. Authenticate and establish a connection.
2. Open a conversation and submit a message with a client-generated ID.
3. Server checks membership, assigns a sequence and durably commits the message.
4. Sender receives an acknowledgement; online recipients receive an update.
5. Offline recipients retrieve missing messages after reconnecting.

### Problem boundaries
Focus on durable cloud messaging, not every Telegram feature.

## 02 — Requirements
### Functional requirements
| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Authenticate users and devices | Must |
| FR-02 | Send and retrieve private messages | Must |
| FR-03 | Support groups and membership roles | Must |
| FR-04 | Publish and read channel posts | Must |
| FR-05 | Deduplicate retried sends | Must |
| FR-06 | Synchronize offline devices | Must |
| FR-07 | Upload and retrieve media | Should |
| FR-08 | Track read cursors and delivery state | Should |
| FR-09 | Edit and delete messages subject to policy | Should |
| FR-10 | Notify offline users | Should |
| FR-11 | Support blocking and reporting | Should |

### Non-functional requirements
| ID | Requirement | Initial target / policy |
|---|---|---|
| NFR-01 | Send latency | p95 commit acknowledgement under 200 ms within home region |
| NFR-02 | Availability | 99.9% monthly illustrative target |
| NFR-03 | Durability | Acknowledge only after durable replicated commit in evolved design |
| NFR-04 | Consistency | Ordered messages per conversation; eventual delivery across devices |
| NFR-05 | Scalability | Scale connections, writes and fan-out independently |
| NFR-06 | Security | Authenticated access, encryption in transit and at rest |
| NFR-07 | Observability | Track commit latency, queue lag and sync failures |
| NFR-08 | Maintainability | Separate messaging, delivery and media responsibilities |

### Out of scope for the initial version
Calls, bots, payments, stories and secret-chat implementation.

## 03 — Scale
### Workload assumptions
| Metric | Illustrative value | Reasoning |
|---|---:|---|
| Daily active users | 1 million | Teaching scenario |
| Messages/day | 50 million | 50 per active user |
| Average writes/sec | 579 | 50 million / 86400 |
| Peak writes/sec | 5,000 | Rounded peak assumption |
| Concurrent connections | 100,000 | Assumed peak |
| Mean message record | 1 KB | Excludes media |
| Raw message growth | 50 GB/day | Decimal units |
| Media uploads/day | 500,000 | Assumed |
| Mean media size | 2 MB | Assumed |
| Raw media growth | 1 TB/day | Before replicas |
| Mean delivery targets | 4 | Small-chat workload only |
| Peak delivery tasks/sec | 20,000 | 5,000 × 4 |

### Capacity notes
Thirty days of raw messages require 1.5 TB; three replicas require 4.5 TB before indexes. Media requires 30 TB raw over 30 days. Large channels use pull-based history rather than duplicating every message for every subscriber.

### Questions for a production sizing exercise
What are group sizes, connection churn, retention, media egress and geographic distribution?

## 04 — Naive Architecture
### Simplest viable design
One application maintains connections, authenticates requests, writes messages to a relational database and pushes updates. Media is initially stored in the database for simplicity.

### Naive architecture diagram
See `architecture.png`.

### Why begin here?
It establishes durable send and offline history before introducing distributed delivery.

## 05 — Problems
| Problem | Why it occurs | User/system impact | Likely improvement |
|---|---|---|---|
| Connection saturation | One process owns sockets | Disconnects | Replicated gateways |
| Database bottleneck | Shared writes and history reads | Slow sends | Partition by conversation |
| Duplicate sends | Retries after lost acknowledgement | Repeated messages | Unique client message ID |
| Ordering races | Concurrent senders | Inconsistent history | Single logical sequencer per conversation |
| Fan-out amplification | Large groups | Queue overload | Hybrid push/pull |
| Media pressure | Large binary objects in DB | Slow queries | Object storage and CDN |
| Offline gaps | Lost live updates | Missing messages | Cursor-based sync |
| Single point of failure | One app or database | Outage | Replication and failover |

## 06 — Architecture Evolution
### V1 — Single application and database
One app and database; simple but limited.
### V2 — Replicated application behind a load balancer
Connection-aware load balancing, shared message database and connection directory; reconnect after gateway loss. See `architecture-v2.png`.
### V3 — Durable asynchronous delivery
Commit message and outbox atomically; broker delivers events to workers, which route to gateways. Consumers deduplicate. See `architecture-v3.png`.
### V4 — Proposed evolved architecture
Partition message store by conversation; add membership checks, sync API, presence directory, media object storage and CDN, and hybrid channel fan-out. See `architecture-evolved.png`.
### Global evolution
Route connections to nearby regions, but forward writes to the conversation home region. Replicate history; use fenced leader failover to prevent conflicting sequences. See `architecture-global.png`.

## 07 — Components
| Component | Responsibility | State |
|---|---|---|
| CMP-001 Load Balancer | Route connections | Health and routing |
| Gateway | Maintain authenticated sessions | Ephemeral sockets |
| Message service | Authorize and sequence writes | Stateless except logical shard leadership |
| Message store | History and outbox | Durable |
| Broker | Buffer delivery events | Durable |
| Delivery workers | Fan-out and routing | Retry state |
| Connection directory | Map devices to gateways | Ephemeral TTL |
| Sync API | Retrieve missing history | Cursor-based |
| Media service | Authorize upload/download | Metadata |
| Object storage/CDN | Store and serve media | Durable objects/cache |

### Component interactions
Gateways call message service; outbox relay publishes committed events; workers consult directory and push to gateways; sync reads authoritative history.

## 08 — Data Flow
### Flow A: Send message
Authenticate, authorize membership, deduplicate, allocate sequence, commit message and outbox, acknowledge.
### Flow B: Deliver and synchronize
Relay publishes event; worker pushes to online devices. Reconnecting clients fetch after last applied sequence; gaps trigger history retrieval.
### Flow C: Media
Authorize upload, store object, validate completion, send message referencing object ID; authorized recipient obtains short-lived download access.
### Example message record
`conversation_id, sequence, message_id, sender_id, client_message_id, body, media_id, created_at, version, deleted_at`.
### Example delivery event
`event_id, conversation_id, sequence, message_id, event_type`.
Unique constraints on `(conversation_id, sequence)` and `(conversation_id, sender_id, client_message_id)`.

## 09 — Failure Scenarios
| Failure | Handling |
|---|---|
| Gateway crash | Reconnect and sync from cursor |
| Lost send acknowledgement | Retry same client ID; return existing result |
| Broker unavailable | Retain outbox; retry with backoff |
| Duplicate event | Deduplicate by event ID/message sequence |
| Store quorum unavailable | Reject or retry; never falsely acknowledge |
| Region outage | Fenced failover; disclose replication lag and possible RPO |
| Media unavailable | Preserve text history; retry download |

## 10 — Scaling
### 10× traffic
Add gateways and workers; partition conversation writes and history reads.
### 100× traffic
Separate hot conversations, use channel pull, cache immutable history pages and scale media delivery.
### 1,000× traffic
Regional connection fleets, home-region shards, capacity isolation and coordinated failover.
### Scaling decision checklist
Measure connection count, write throughput, hot shards, fan-out and egress before scaling.

## 11 — Trade-offs
| Decision | Alternative | Trade-off |
|---|---|---|
| Persistent connections | Polling | Lower update latency, more connection state |
| Per-conversation order | Global order | Scalable, no universal ordering |
| Hybrid fan-out | Push to all | Lower large-channel amplification, more read work |
| Home-region writes | Multi-leader | Simpler ordering, cross-region latency |
| Cloud chats | End-to-end encrypted chats | Server-side sync/search versus stronger content confidentiality |
### Required decision record format
Context, alternatives, decision, consequences, validation metrics.

## 12 — Cost
### Cost categories
Compute, replicated storage, broker, media storage, CDN egress, backups and monitoring.
### Estimation worksheet
Monthly cost = gateway hours × hourly price + worker hours × hourly price + stored GB × GB-month price + delivered GB × egress price + database/broker charges. Use actual provider quotes; no vendor cost asserted.

## 13 — Security
### Threats and controls
Account takeover: session revocation and strong authentication. Unauthorized reads: membership checks on every operation. Spam: quotas, blocking and reporting. Media exposure: scoped access and short-lived URLs. Data leakage: encryption, minimal logs and retention controls.
### Validation rules
Validate message size, membership, media ownership and idempotency keys. Cloud chats are not equivalent to end-to-end encrypted secret chats; do not promise E2EE for this baseline.

## 14 — Observability
### Metrics
Active connections, send RPS, commit p95, delivery lag, outbox backlog, duplicate rate, sync errors and shard utilization.
### Logs and traces
Use correlation IDs and message IDs; exclude message bodies and credentials.
### Example alerts
Sustained commit p95 above 200 ms, growing outbox backlog, unavailable shard quorum.

## 15 — Simulation
### Learning objective
Show how connections, durable writes, fan-out and offline sync interact.
### Initial simulation controls
Send RPS, gateway count, connections, store capacity, worker count, fan-out, online fraction and broker health.
### Expected outputs
Committed messages, rejected sends, queue depth, delivered updates and sync backlog.
### Experiments
Increase group size, fail a gateway, pause broker and compare push versus pull.
### Simulation model warning
Synthetic workload; not measured Telegram performance. See `simulation-spec.md`.

## 16 — Design Challenge
### Challenge: Build a Telegram-like messaging service
Support 5,000 sends/sec and 100,000 connections. Preserve per-chat order and retry safety, and keep large-channel fan-out bounded. Deliver architecture, schema, failure policy and capacity calculations.

## 17 — AI Interview
### Interviewer question bank
| ID | Difficulty | Question | Expected concepts |
|---|---|---|---|
| Q01 | Beginner | What happens when a message is sent? | Commit, ack, delivery |
| Q02 | Beginner | How do offline users catch up? | Cursor sync |
| Q03 | Intermediate | How do retries avoid duplicates? | Idempotency |
| Q04 | Intermediate | How do concurrent sends remain ordered? | Sequencing |
| Q05 | Intermediate | How do channels scale? | Hybrid fan-out |
| Q06 | Advanced | How does region failover preserve order? | Fencing, replication |
| Q07 | Advanced | How do cloud and secret chats differ? | Encryption boundaries |
### Follow-up evaluation dimensions
Requirements, capacity, correctness, failure recovery, security and trade-offs.

## 18 — Architecture Score
### Proposed evaluation rubric
| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | User journeys |
| Scalability | 15 | Capacity and fan-out |
| Reliability | 15 | Recovery |
| Latency and performance | 10 | Commit and delivery |
| Data design and consistency | 15 | Ordering and deduplication |
| Security | 10 | Access and encryption |
| Cost efficiency | 10 | Cost model |
| Trade-off justification | 10 | Decisions |
| Observability and operations | 5 | Metrics |
| **Total** | **100** | |
### Scoring guidance
0 missing; 1 mentioned; 2 partial; 3 correct; 4 detailed and justified. Weighted score = sum(score/4 × weight). Human review required.
