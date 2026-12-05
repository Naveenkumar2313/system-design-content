# CS-026 — Design Microsoft Teams

## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-026 |
| System name | Microsoft Teams |
| Real-world reference | Microsoft Teams |
| Category | COMMUNICATION & COLLABORATION |
| Category number | Not supplied |
| Case number | 26 |
| Difficulty | Advanced |
| Short description | Enterprise messaging, meetings and document collaboration |
| Primary users | Employees, educators, guests, administrators |
| Key concepts | Tenant isolation, WebSocket, outbox, SFU, calendar, document permissions |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-05 |

### Scope and assumptions
Proposed educational design, not Microsoft production topology. Includes tenant-scoped teams, channels, chats, meetings, screen sharing, calendar integration, search and shared documents. PSTN telephony, billing and implementing a full office editor are excluded. All scale and SLO figures are illustrative.

## 01 — Story
An employee signs in through their organization, posts a channel message, schedules a meeting and shares a document. A colleague reconnects after losing internet and catches up on messages. A guest waits in the meeting lobby until admitted. Two authorized employees edit the shared document through a document provider. The platform must keep one organization's data separate from another's.

## 02 — Requirements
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

## 04 — Naive Architecture
A single application handles sign-in, chat, meeting scheduling, file metadata and WebSocket sessions using one SQL database. A single media relay handles calls. This is easy to deploy but creates shared failure and capacity limits.

## 05 — Problems
| Problem | Impact | Improvement |
|---|---|---|
| Single app | Outage affects all features | Replicated gateways and services |
| Synchronous fan-out | Slow recipients delay sender | Durable outbox and broker |
| Shared media and chat capacity | Meetings degrade messaging | Independent media plane |
| Missing tenant checks | Cross-organization disclosure | Tenant-scoped authorization |
| Stale search permissions | Unauthorized results | Query-time ACL checks |
| Duplicate calendar callbacks | Duplicate meetings | Idempotent integration worker |

## 06 — Architecture Evolution
- V1: Single app, SQL database and media relay.
- V2: Load balancer, replicated gateways, shared session directory and replicated database.
- V3: Chat service commits messages and outbox atomically; broker and delivery workers fan out events; clients resume from cursors.
- V4: Separate identity/policy, meeting control, SFU media, calendar and document integrations, search and audit services.
- V5: Regional gateways and media pools; tenant home-region writes with fenced failover and policy-aware replication.

## 07 — Components
| Component | Responsibility |
|---|---|
| Edge/load balancer | TLS, routing, connection admission |
| Identity/policy | Validate identity, tenant, membership and guest rules |
| Gateway | Persistent connections and resume cursors |
| Chat service | Validate and persist messages; allocate conversation sequence |
| Message store/outbox | Atomic durable message and event commit |
| Broker/workers | Retryable fan-out, notifications and indexing |
| Meeting control | Schedule, lobby, admission and session state |
| SFU/TURN | Forward media and relay connectivity when needed |
| Calendar adapter | Idempotent calendar operations and reconciliation |
| Document adapter | Provider authorization, file metadata and version links |
| Search | Tenant-scoped index with current ACL validation |
| Audit | Protected administrative and compliance events |

Data model: Tenant(tenant_id), Membership(tenant_id, team_id, user_id, role), Conversation(tenant_id, conversation_id), Message(tenant_id, conversation_id, seq, client_id, body), Meeting(tenant_id, meeting_id, state), FileLink(tenant_id, provider_id, ACL_version). Unique sender/client_id within conversation prevents duplicate sends. Partition messages by tenant and conversation; use bounded time buckets for long histories.

## 08 — Data Flow
Sign-in yields an identity token; gateway validates it and policy checks membership. Chat writes commit with outbox before acknowledgment. Workers deliver to online sockets and index asynchronously. Offline clients request history after their last sequence. Meeting control checks lobby policy and issues short-lived media credentials; media travels independently of chat. Document links are resolved through provider ACL checks. See data-flow.md for sequences.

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

## 10 — Scaling
Scale gateways by sockets and reconnect rate; chat partitions by conversation write load; fan-out workers by queue age. Hot channels use batched recipient lookup and per-gateway delivery. Scale SFUs by bandwidth, CPU and subscription count rather than participant count alone. Separate media and chat resource pools. Keep large files outside the message database. Apply tenant quotas and backpressure to prevent noisy neighbors.

## 11 — Trade-offs
Strong per-conversation ordering simplifies history but limits a hot partition. Asynchronous indexing improves write latency but search can lag. SFUs reduce client upload compared with mesh calls but consume server egress. Tenant home regions simplify residency and consistency but increase distant write latency. Provider-backed editing reduces implementation complexity but adds external dependencies.

## 12 — Cost
Illustrative monthly model: 30 gateways × $120 = $3,600; 20 chat/worker nodes × $150 = $3,000; 12 TB provisioned database × $100/TB = $1,200; 48 TB new file storage × $20/TB = $960 for one month of new files. Subtotal $8,760 excludes existing storage, replicas beyond provisioned capacity, search, media compute, backups, taxes and network. At 160 Gbps egress for 2 equivalent peak hours/day, monthly media egress is 4.32 PB (decimal); at hypothetical $0.02/GB this adds $86,400. Not a vendor quote.

## 13 — Security
Use organization identity, short-lived tokens, least privilege and server-side tenant checks on every resource. Encrypt transport and storage; do not claim all meetings or chats are end-to-end encrypted. Enforce guest/lobby policies, signed short-lived file access, malware scanning, retention and audit controls. Avoid message bodies and tokens in logs. Validate provider callbacks and enforce tenant-specific data residency. Test cross-tenant access denial and revoked permissions.

## 14 — Observability
Measure durable acknowledgment p95, online delivery lag, oldest outbox age, reconnect rate, search freshness, meeting join success, media packet loss/jitter and SFU egress. Track calendar reconciliation failures and authorization denials without logging sensitive content. Alert on SLO burn rate and regional replication lag. Use correlation IDs across chat and integration workflows.

## 15 — Simulation
Animate message persistence, outbox delivery, meeting media and provider calls independently. Learners vary traffic, recipients, gateways, media subscriptions and failures. Show queue growth, bandwidth shortfall and denied operations; do not invent latency from utilization. See simulation-spec.md.

## 16 — Design Challenge
A company-wide meeting starts while a busy channel receives ten times normal fan-out. Keep chat available, respect guest permissions and handle a failed SFU. Learner chooses gateway count, worker capacity, media subscription limits and recovery strategy. Evaluate backlog, media shortfall, access correctness and durable acknowledgments.

## 17 — AI Interview
1. Why acknowledge only after durable commit? Expected: avoid acknowledged loss.
2. Why separate meeting media from chat? Expected: independent latency and bandwidth needs.
3. How prevent cross-tenant search leakage? Expected: tenant partition and current ACL check.
4. How handle duplicate calendar events? Expected: idempotency and reconciliation.
5. How recover a regional writer? Expected: fencing, replication lag assessment and controlled promotion.

## 18 — Architecture Score
| Criterion | Weight | Proposed score / 5 |
|---|---:|---:|
| Scalability | 25 | 4 |
| Reliability | 25 | 4 |
| Security and isolation | 25 | 4 |
| Maintainability | 15 | 3 |
| Cost efficiency | 10 | 3 |
Weighted score: 75/100. Educational rubric, not a benchmark. Validate with load tests, tenant isolation tests, media quality tests and disaster recovery drills.
