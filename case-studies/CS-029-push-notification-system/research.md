# CS-029 — Design Push Notification System

## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-029 |
| System name | Push Notification System |
| Real-world reference | FCM, APNs, Web Push |
| Category | COMMUNICATION & COLLABORATION |
| Category number | Not supplied |
| Case number | 29 |
| Difficulty | Advanced |
| Short description | Reliable, preference-aware delivery of notifications to devices |
| Primary users | Application developers, application users, operations teams |
| Key concepts | Device tokens, fan-out, queues, TTL, retries, provider quotas, deduplication |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-05 |

### Scope and assumptions
Design a notification orchestration service using external mobile and browser push providers. It does not replace OS-level delivery infrastructure. Excludes SMS and email. All capacity, cost and SLO numbers are illustrative, not provider guarantees.

## 01 — Story
A school app publishes a timetable change. Its backend requests a notification for opted-in students. The service finds their registered devices, checks preferences, queues delivery and sends via the appropriate provider. An offline phone may receive the alert later if it has not expired. Opening the app retrieves authoritative timetable data; a push is only a hint. A revoked device token is removed without affecting other devices.

## 02 — Requirements
| ID | Requirement | Priority |
|---|---|---|
| FR01 | Register, rotate and revoke device endpoints | Must |
| FR02 | Accept authenticated idempotent send requests | Must |
| FR03 | Expand users and topics into eligible device jobs | Must |
| FR04 | Honor consent, preferences, quiet hours and expiry | Must |
| FR05 | Route to FCM, APNs or Web Push | Must |
| FR06 | Schedule notifications and retry transient errors | Must |
| FR07 | Track provider acceptance separately from client receipt | Must |
| FR08 | Cancel pending campaigns and expose aggregate status | Should |

Targets: 99.95% submission API availability; p95 durable acceptance under 200 ms; p95 first attempt within 5 seconds for eligible immediate jobs under healthy capacity. No guaranteed device receipt. Durable acceptance requires replicated persistence.

## 03 — Scale
Assume 10 million daily active users, 20 million registered devices, 30 million logical user notifications/day and 1.5 eligible devices per notification. Device jobs = 45 million/day; average 521/s; peak multiplier 10 gives 5209/s (rounded up). Assume 1 KB/job: 45 GB/day or 315 GB for seven days, 945 GB with three replicas, excluding indexes. At 5% transient failure probability and at most three attempts, expected attempts/job = 1 + 0.05 + 0.0025 = 1.0525 under independent failures; peak about 5483 attempts/s. Correlated outages require separate backlog modeling.

## 04 — Naive Architecture
One API process reads device tokens from a database and calls providers synchronously. A small application can start here, but provider latency and bulk fan-out block requests. A crash after a provider call can leave delivery status ambiguous.

## 05 — Problems
Slow providers exhaust request workers; a large campaign starves transactional alerts; token rotation produces stale endpoints; retries amplify overload; duplicate requests create repeated alerts; an outage can leave expired notifications queued. Provider acceptance does not establish device receipt.

## 06 — Architecture Evolution
V1 synchronous API and token database. V2 load-balanced stateless API replicas with shared registry. V3 transactional outbox, scheduler, fan-out and durable queues with separate provider workers. V4 preference checks, priority lanes, provider-specific rate limits, retry scheduler, status store and optional client receipts. V5 regional ingress, home-region job ownership, replicated state and fenced failover; provider quotas coordinated across regions.

## 07 — Components
| Component | Responsibility |
|---|---|
| API gateway | Authenticate tenants, enforce quotas and request limits |
| Registry | Store tenant/user/device mapping, provider token version and consent |
| Job store/outbox | Atomically persist request and dispatch intent |
| Scheduler | Release due jobs, enforce cancellation and TTL |
| Fan-out service | Paginate audience expansion; create unique device jobs |
| Preference service | Apply category consent and quiet hours at dispatch |
| Priority queues | Isolate transactional and bulk traffic |
| Provider workers | Translate payloads, enforce quotas, classify responses |
| Retry scheduler | Delayed exponential backoff with jitter and bounded attempts |
| Status service | Track accepted, queued, provider accepted, failed, expired and optional received |

Data model: endpoint(tenant,user,device,provider,token_version,consent); request(tenant,idempotency_key,payload_ref,send_at,expires_at); job(request,device,token_version,state,attempt,next_attempt); receipt(job,event_type,time). Unique request key per tenant and unique job per request/device. Do not log raw tokens.

## 08 — Data Flow
POST /notifications validates tenant and payload, commits request and outbox, then returns 202 with request ID. Scheduler releases due requests. Fan-out resolves endpoints and writes jobs idempotently. Workers recheck consent, current token and TTL, then call provider. A successful response records provider acceptance, not delivery. Transient errors schedule retries; permanent token errors invalidate only the matching token version. Optional authenticated client receipts update status independently.

## 09 — Failure Scenarios
| Failure | Response |
|---|---|
| API crash after commit | Same idempotency key returns existing request |
| Broker unavailable | Outbox retains pending dispatch; alert on age |
| Provider 429 or temporary error | Respect retry hints, reduce rate and retry before TTL |
| Invalid endpoint | Conditional token invalidation; no retry of invalid version |
| Worker crash after provider acceptance | Retry may duplicate; client deduplication where supported |
| Preference revoked | Recheck before attempt; already accepted pushes cannot be recalled |
| Regional outage | Fence old owner before replay; acknowledge possible duplicate attempts |

## 10 — Scaling
Shard registry by tenant/user and jobs by request/device hash. Paginate large audiences and checkpoint fan-out. Separate provider and priority queues, reserve transactional capacity, and use weighted fair scheduling. Scale workers by queue age and provider quota, not queue depth alone. Use bounded concurrency, circuit breakers and backpressure. At 5209 jobs/s and 100 attempts/s per worker, at least 55 workers handle expected peak attempts; 70 gives illustrative headroom if quotas allow.

## 11 — Trade-offs
At-least-once processing favors recovery but can duplicate provider calls. Exactly-once display cannot be promised. Strict global ordering reduces throughput; most notifications need only per-entity versioning. Collapsing replaceable updates saves traffic but is inappropriate for distinct events. Storing minimal payloads protects privacy but requires app fetches. Topic fan-out is efficient but individual preference enforcement may require explicit endpoint expansion.

## 12 — Cost
Illustrative monthly model: 70 workers × $0.05/hour × 730 = $2555; 945 GB replicated queue/job storage × $0.10/GB-month = $94.50; 1.35 billion jobs/month × 1 KB = 1350 GB payload traffic before retries; at $0.09/GB = $121.50. Subtotal $2771/month, excluding API, registry, monitoring, provider charges, backups and cross-region replication. These are hypothetical unit prices, not a quote.

## 13 — Security
Use tenant-scoped authorization, TLS, encrypted token storage, managed provider credentials, secret rotation and audit logs. Require authenticated endpoint registration and deletion. Avoid sensitive lock-screen content; use minimal payloads and authenticated app fetches. Enforce consent, retention and deletion. Restrict campaign permissions and rate-limit abuse. Validate payload size and prevent cross-tenant token access.

## 14 — Observability
Measure submission latency, outbox age, fan-out lag, oldest eligible job, provider acceptance rate, throttling, retry count, expiry and invalid token rate by provider and priority. Track optional client receipts separately with coverage. Correlate request and job IDs without payloads or raw tokens. Alert on sustained queue age, quota saturation and error spikes.

## 15 — Simulation
Use synthetic devices and one-second ticks. Animate request acceptance, fan-out, priority queues, provider attempts, retry delay and expiry. Let learners vary audience size, quota, outage and consent. Show provider acceptance separately from simulated client receipt. See simulation-spec.md for deterministic rules.

## 16 — Design Challenge
A campaign creates 100,000 device jobs while a provider permits 2,000 attempts/s and transactional traffic consumes 500/s. Estimate minimum bulk drain time: ceil(100000/1500)=67 seconds without failures. Design reserved capacity, TTL and cancellation behavior; explain what changes during a 30-second outage.

## 17 — AI Interview
1. Why return 202 rather than wait for device delivery? Expected: durable asynchronous acceptance.
2. How do you avoid duplicate fan-out? Expected: unique request/device keys and checkpoints.
3. Why distinguish provider acceptance from receipt? Expected: OS/network behavior is outside service control.
4. How do you handle token rotation? Expected: versioned conditional invalidation.
5. How do you protect urgent alerts from bulk traffic? Expected: reserved capacity and fair queues.
6. What happens after ambiguous provider timeout? Expected: bounded retry and possible duplicate, not exactly-once guarantee.

## 18 — Architecture Score
| Dimension | V1 | V4 | Rationale |
|---|---:|---:|---|
| Scalability | 2 | 4 | Sharded fan-out and independent workers |
| Reliability | 1 | 4 | Durable outbox, retry and expiry |
| Security | 2 | 4 | Tenant isolation and consent |
| Observability | 1 | 4 | Per-stage metrics and status |
| Simplicity | 5 | 2 | More services and operational overhead |
Scores are educational judgments on a 1–5 scale, not benchmarks. V5 improves regional resilience at additional consistency and operational cost.
