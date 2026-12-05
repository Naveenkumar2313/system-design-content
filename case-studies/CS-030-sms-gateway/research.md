# CS-030 — Design SMS Gateway

## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-030 |
| System name | SMS Gateway |
| Real-world reference | Twilio Messaging, telecom SMSCs |
| Category | COMMUNICATION & COLLABORATION |
| Category number | Not supplied |
| Case number | 30 |
| Difficulty | Advanced |
| Short description | Reliable, consent-aware SMS submission and delivery tracking |
| Primary users | Application developers, opted-in recipients, operations teams |
| Key concepts | SMPP, SMSC, segmentation, queues, receipts, idempotency, quotas |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-05 |

### Scope and assumptions
Design an application-to-person SMS orchestration gateway using authorized telecom providers. Carrier radio infrastructure is outside scope. All scale, prices and targets are illustrative. No private vendor architecture is asserted.

## 01 — Story
A clinic sends an opted-in patient a generic appointment reminder. Its application submits a message to the gateway, which checks consent and sender eligibility, stores the request, and schedules delivery. A carrier may accept the message before the phone receives it. A later delivery receipt updates the status. The patient can revoke consent; future messages are suppressed. Sensitive appointment details remain in the clinic portal.

## 02 — Requirements
| ID | Requirement |
|---|---|
| FR01 | Authenticate tenants and register approved senders |
| FR02 | Validate destination, encoding, consent and idempotency key |
| FR03 | Persist requests and enqueue segment-aware jobs |
| FR04 | Submit via authorized HTTP or SMPP provider adapters |
| FR05 | Enforce tenant, sender and provider quotas |
| FR06 | Process authenticated delivery receipts and inbound opt-outs |
| FR07 | Retry definite transient failures before expiry |
| FR08 | Expose status, audit history and aggregate billing estimates |

Targets: 99.95% submission availability, p95 durable acceptance below 200 ms, p95 first attempt below 5 seconds under healthy capacity. Carrier delivery is not guaranteed.

## 03 — Scale
Assume 20 million logical messages/day, 1.3 segments/message, peak factor 10. Average 231.5 messages/s; peak 2,315 messages/s or about 3,010 segments/s. With 5% independent definite transient failure and three attempts, expected attempts per segment = 1.0525; peak about 3,168 segment attempts/s. At 1 KB per logical record, 20 GB/day; 30 days and three replicas require 1.8 TB before indexes and receipts. Correlated outages need separate backlog modeling.

## 04 — Naive Architecture
A single API validates requests, writes a database record and synchronously calls a provider. Simple to operate, but provider delays block clients and a crash after submission leaves uncertain status.

## 05 — Problems
Provider throttling, duplicate sends after ambiguous timeouts, long-message cost surprises, receipt reordering, consent changes during queueing, single-node failure and noisy tenants. SMS is not an end-to-end encrypted channel.

## 06 — Architecture Evolution
V1 single synchronous server. V2 load-balanced stateless APIs and shared database. V3 transactional outbox, durable queue and asynchronous workers. V4 consent-aware dispatch, encoding estimator, quota scheduler, provider adapters and receipt reconciliation. V5 regional ingress, home-region ownership, replicated state and fenced failover. Failover never bypasses carrier restrictions or sender registration.

## 07 — Components
| Component | Responsibility |
|---|---|
| Load balancer | Health-aware API routing |
| Submission API | Authentication, validation, idempotency |
| Consent registry | Recipient preferences and revocation |
| Message store/outbox | Atomic acceptance and publication |
| Scheduler | Expiry, fairness and segment-based quotas |
| Provider adapter | Authorized HTTP/SMPP integration |
| Receipt processor | Verify callbacks, reconcile provider IDs |
| Status store | Monotonic state projection and audit |
| Inbound processor | Apply opt-outs and acknowledge inbound events |

## 08 — Data Flow
POST /messages accepts tenant-scoped idempotency key and returns 202 plus message ID only after durable commit. Outbox relay publishes job; worker rechecks consent and expiry, reserves segment capacity, then submits. Provider acceptance records provider ID, not handset delivery. Authenticated callbacks update segment states; logical delivery requires all segments delivered. GET /messages/{id} is tenant scoped. Duplicate callbacks are harmless.

## 09 — Failure Scenarios
| Failure | Response |
|---|---|
| Database unavailable | Reject acceptance; client retries same key |
| Broker unavailable | Preserve outbox and relay later |
| Definite temporary rejection | Bounded backoff with jitter and expiry |
| Ambiguous timeout | Mark unknown; reconcile before resubmission |
| Duplicate/out-of-order receipt | Deduplicate and apply valid state transitions |
| Consent revoked | Suppress unsent jobs; already submitted SMS cannot be recalled |
| Region loss | Fence old owner before activating standby |

## 10 — Scaling
Partition jobs by tenant and destination region; isolate tenants using fair scheduling. Scale workers by oldest queue age and available provider capacity, not just CPU. Keep callback ingestion separate from dispatch. Use connection pools and bounded concurrency. GSM-7 commonly allows 160 septets in a single segment or 153 per concatenated segment; Unicode commonly allows 70 or 67 UTF-16 code units respectively. Actual encoding, extension characters and headers affect counts; use a tested encoder and provider-specific validation.

## 11 — Trade-offs
Asynchronous acceptance improves latency but introduces eventual status consistency. At-least-once internal queues need idempotent consumers; exactly-once external SMS delivery cannot be promised. Strict consent checks add latency but prevent unauthorized dispatch. Regional ownership simplifies consistency but may add cross-region latency. SMS has broad reach but limited payload and privacy.

## 12 — Cost
At 26 million segments/day and hypothetical $0.01 per billable segment, base delivery cost is $260,000/day or $7.8 million per 30 days. Actual fees depend on geography, carrier, sender and billing rules; retries may incur charges. At hypothetical $0.10/GB-month, 1.8 TB replicated record storage costs $180/month excluding indexes, backups and compute. Track cost per delivered logical message and per tenant.

## 13 — Security
Use TLS, scoped credentials, encrypted storage, secret rotation, tenant authorization, authenticated callbacks and audit logs. Minimize phone number and message retention; redact logs. Enforce opt-in, opt-out, approved senders, applicable local rules and abuse monitoring. Do not send secrets or sensitive medical content in SMS. No sender impersonation or unsolicited campaigns.

## 14 — Observability
Track acceptance latency, queue age, segment attempts, throttling, unknown outcomes, receipt lag, opt-out suppression and cost. Alert on oldest eligible job above SLO and unusual rejection rates. Correlate internal IDs with provider IDs without logging message bodies or full numbers.

## 15 — Simulation
Animate submission, outbox, queue, consent check, provider and receipt path using synthetic recipients. Learners adjust arrival rate, segment count, capacity, failures and expiry; compare synchronous versus queued design. Show acceptance separately from delivery and demonstrate unknown outcomes.

## 16 — Design Challenge
A provider outage lasts 60 seconds at 3,000 incoming segments/s. Estimate backlog (180,000 segments ignoring expiry). With restored capacity 5,000/s and arrivals 3,000/s, ideal drain time is 90 seconds. Explain why consent rechecks, expiry and retry load change this estimate.

## 17 — AI Interview
1. Why does HTTP 202 not mean delivered? It acknowledges acceptance only.
2. How do you avoid duplicate sends? Tenant-scoped idempotency, durable outbox and reconciliation of ambiguous outcomes.
3. Why count segments? Provider capacity and billing can be segment based.
4. What happens when consent changes? Recheck before dispatch and suppress pending work.
5. How do you fail over safely? Fence the former owner and reconcile in-flight submissions.

## 18 — Architecture Score
| Criterion | Proposed score / 5 | Rationale |
|---|---:|---|
| Scalability | 4 | Partitioned queues and quota-aware workers |
| Reliability | 4 | Durable acceptance; external delivery uncertainty remains |
| Security | 4 | Tenant isolation and consent; SMS privacy limitations |
| Maintainability | 4 | Isolated adapters and state machine |
| Cost efficiency | 3 | Carrier fees dominate |

Total 19/25; educational rubric, not a measured benchmark.
