# CS-030 — Design SMS Gateway

> **Content status:** Educational reference design. This document proposes a scalable, highly available SMS gateway supporting message submission, telecom provider integration, intelligent message routing, priority-based processing, rate limiting, automatic retries, provider failover and delivery status tracking; it does not claim to describe any vendor's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 30 in Category B: Communication & Collaboration. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-030 |
| System name | SMS Gateway |
| Real-world reference | Twilio Messaging, telecom SMSCs |
| Category | COMMUNICATION & COLLABORATION |
| Category number | B |
| Case number | 30 |
| Difficulty | Advanced |
| Short description | Reliable, consent-aware SMS submission and delivery tracking |
| Primary users | Application developers, opted-in recipients, operations teams |
| Key concepts | SMPP, SMSC, segmentation, queues, receipts, idempotency, quotas |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

Design an application-to-person SMS orchestration gateway using authorized telecom providers. The gateway owns request acceptance, policy, scheduling, submission and status reconciliation, but does not own the carrier radio network or handset. Voice, MMS, RCS and carrier infrastructure implementation are excluded. All numerical targets and prices are illustrative. Provider capabilities, local regulations and billing contracts require deployment-specific verification. The companion `references.md` is a candidate evidence register, not a completed external audit.

## 01 — Story

A clinic needs to remind opted-in patients about upcoming appointments. Its application submits a generic reminder containing no sensitive medical details. The gateway checks the tenant's sender authorization, recipient consent and message encoding. It saves the request and returns an identifier without waiting for the carrier. The clinic can continue serving other requests while delivery happens asynchronously.

A worker later reserves capacity and submits the message through an approved provider. The provider returns an identifier, indicating acceptance for processing rather than confirmed handset delivery. A subsequent delivery receipt may report success or failure. If the provider temporarily rejects the message, the gateway schedules another attempt within its useful lifetime. If the response is lost and acceptance cannot be determined, the gateway holds the job for reconciliation rather than automatically sending a second copy.

If the patient opts out while the reminder is queued, the worker suppresses it. An already submitted SMS cannot reliably be recalled. The application can display the difference between pending, accepted, delivered, failed and unknown states. The patient retrieves appointment details from the authenticated clinic portal instead of the SMS itself.

### Learning objective

The central problem is coordinating durable internal processing with an external delivery system that has independent capacity, policies and uncertain outcomes. A successful API response is not proof of delivery, and a delivery receipt is not proof that a person read the message. Learners should understand why asynchronous processing, segment-aware capacity and explicit uncertainty are essential.

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR01 | Authenticate tenants and register approved senders | Must |
| FR02 | Validate destination, encoding, consent and idempotency key | Must |
| FR03 | Persist requests and enqueue segment-aware jobs | Must |
| FR04 | Submit via authorized HTTP or SMPP provider adapters | Must |
| FR05 | Enforce tenant, sender and provider quotas | Must |
| FR06 | Process authenticated delivery receipts and inbound opt-outs | Must |
| FR07 | Retry definite transient failures before expiry | Must |
| FR08 | Expose status, audit history and aggregate billing estimates | Must |
| FR09 | Schedule eligible messages and cancel pending work | Should |
| FR10 | Isolate transactional and bulk traffic using fair scheduling | Should |

### Non-functional requirements

| ID | Target | Measurement / boundary |
|---|---|---|
| NFR01 | 99.95% monthly submission availability | Valid eligible API requests; external delivery excluded |
| NFR02 | p95 durable acceptance below 200 ms | API entry to durable commit response |
| NFR03 | p95 first attempt below 5 seconds | Eligible immediate jobs under healthy capacity |
| NFR04 | Survive one storage replica failure | Acknowledged requests remain recoverable |
| NFR05 | Idempotent internal acceptance | Same tenant/key/payload resolves to one request |
| NFR06 | Tenant isolation and consent enforcement | Authorization and revocation tests |
| NFR07 | Accurate status semantics | Never infer delivery from submission alone |

The availability target corresponds to 21.6 minutes of equivalent unavailability in a 30-day time-based budget; request-based SLOs instead count failed eligible requests. Neither metric includes carrier delivery guarantees. Scheduled jobs and policy-suppressed requests must not distort immediate-dispatch latency metrics. A successful durable commit must survive the modeled single-replica failure; regional disaster recovery has a separate replication boundary.

## 03 — Scale

### Workload assumptions

| Parameter | Value |
|---|---:|
| Logical messages/day | 20,000,000 |
| Mean segments/message | 1.3 |
| Peak multiplier | 10 |
| Logical record size | 1 KB |
| Record retention window | 30 days |
| Replication factor | 3 |
| Independent definite transient failure probability | 5% |
| Maximum total attempts | 3 |

Average logical arrivals = 20,000,000 / 86,400 = 231.48/s. Peak logical arrivals = 2,314.81/s, rounded to 2,315. Daily segment demand = 26 million. Peak segment demand using rounded logical arrivals is 2,315 × 1.3 = 3,009.5, approximately 3,010/s.

With independent definite transient failures and at most three total attempts, the expected attempt multiplier is 1 + 0.05 + 0.05² = 1.0525. Expected peak segment attempts are approximately 3,168/s when calculated from the unrounded workload. This is a planning expectation, not a guarantee: correlated provider outages invalidate independence, and ambiguous submissions are not automatically retried. At 3,500 segment attempts/s of modeled quota, approximately 332 attempts/s remain above expected peak demand. A quota is a ceiling, not necessarily achieved throughput.

### Storage and bandwidth

Raw logical metadata grows by 20 GB/day, or 600 GB over 30 days. Three copies require 1.8 TB in decimal units. This excludes segment records, attempt histories, receipts, indexes, audit records, payload storage and backups. Estimate those separately using measured record sizes and retention periods. At peak, logical record ingestion alone is about 2.315 MB/s before replication and protocol overhead. SMS radio payload size is not the same as the serialized HTTP request size; network provisioning must account for headers, encryption, callbacks and connection overhead.

### Encoding and segmentation

SMS has a limited user-data payload. Common GSM-7 limits are 160 septets for a single segment and 153 per concatenated segment; common Unicode limits are 70 and 67 UTF-16 code units respectively. Extension-table characters can consume two septets, and supplementary Unicode characters can consume two code units. Actual headers and provider encoding policies may change these limits. Use a tested encoder and compare estimated counts with provider-reported billable units. For example, 161 basic GSM-7 characters commonly require two segments, as do 71 single-code-unit Unicode characters. Do not split by visible character count alone.

The simulation uses an integer segment count per logical job, default 1. The production planning mean of 1.3 is a population average, not a fractional segment on an individual message. Keep these models separate.

## 04 — Naive Architecture

![V1 — Single synchronous gateway](architecture.png)

A single API process validates a request, writes a database record, calls a provider synchronously and returns the result. It also handles callbacks and status queries. This is inexpensive to prototype and easy to understand at small scale. However, provider response time becomes part of API latency, and the process can exhaust its connection pool when a provider slows down.

Consider 100 requests/s and an average provider response time of two seconds. Approximately 200 concurrent provider requests are needed in steady state, using Little's law. If response time rises to ten seconds, the same arrival rate requires about 1,000 concurrent requests. This simplified example ignores queueing and illustrates why synchronous dependence creates resource pressure. Increasing the HTTP timeout does not fix the underlying bottleneck.

A crash after provider acceptance but before recording its identifier creates uncertainty. The database alone cannot make a remote provider call atomic. The naive design also lacks durable scheduling, tenant fairness and reliable reconciliation. It is useful as a baseline, not the recommended architecture.

## 05 — Problems

| Problem | Consequence | Proposed improvement |
|---|---|---|
| Synchronous provider calls | Slow acceptance and exhausted API workers | Durable outbox and async dispatch |
| Ambiguous provider response | Duplicate external sends if blindly retried | Unknown state and reconciliation |
| Character-count-only limits | Incorrect quota and cost estimates | Tested segment estimator |
| Shared FIFO across tenants | Large campaigns delay other traffic | Fair scheduling and reserved capacity |
| Duplicate or late receipts | Incorrect status and counters | Idempotent event ingestion and state validation |
| Consent changes while queued | Unauthorized pending dispatch | Recheck authoritative consent before submission |
| Single region or database | Broad outage | Replication and controlled failover |
| Provider quota reduction | Growing backlog and expiry | Backpressure and quota-aware dispatch |

A key distinction is between a definite rejection and an ambiguous response. The former can be retried when classified as transient; the latter may already represent an accepted SMS. Treating both as identical is a correctness error. Similarly, a multipart message can have mixed segment outcomes, so a single successful receipt may not establish complete logical delivery.

## 06 — Architecture Evolution

### V1 — Single synchronous server

Use the baseline above to establish API validation, storage and a provider adapter. The system is simple but tightly coupled to external latency. It cannot provide robust asynchronous recovery.

### V2 — Replicated API tier

![V2 — Load-balanced gateway](architecture-v2.png)

Introduce CMP-001, the load balancer, and stateless API replicas with a shared replicated message store. Health checks remove unhealthy instances. Idempotency keys must be stored centrally, not in process memory. This improves API availability but does not eliminate synchronous provider dependencies or the commit-to-submit gap.

### V3 — Durable asynchronous delivery

![V3 — Durable queue and workers](architecture-v3.png)

Commit the logical request and outbox event in one transaction. Return HTTP 202 after durable acceptance. A relay publishes the event to a durable queue and marks publication after confirmation. Duplicate publication is possible, so workers use stable job identifiers and conditional state transitions. Separate workers handle provider calls, and retry scheduling does not occupy API threads. A queue lease is acknowledged only after the outcome is persisted. The external call still cannot be made atomic with the local transaction.

### V4 — Policy-aware orchestration

![V4 — Consent, quotas and receipt reconciliation](architecture-evolved.png)

Separate consent, encoding, scheduling, provider adapters, inbound processing and status projection. Use segment-based quota reservations and weighted fair scheduling. Provider-specific adapters normalize definite transient, permanent and ambiguous outcomes without erasing raw diagnostic codes. Receipt ingestion is independent of dispatch, allowing status processing even during an outbound outage. This is the recommended single-region educational design.

### V5 — Regional resilience

![V5 — Regional ownership and failover](architecture-global.png)

Deploy regional ingress and dispatch pools with replicated durable state. Assign each job a home-region owner and use fenced ownership epochs to prevent concurrent internal dispatch by two regions. Promotion requires checking replication position and ownership authority. Fencing cannot undo an external submission already in flight; reconcile uncertain jobs before any further attempt. Regional routing must respect approved sender registrations, consent, destination policies and provider contracts. Failover is not a means of bypassing carrier restrictions.

## 07 — Components

| Component | Component ID | Responsibility |
|---|---|---|
| Load balancer | CMP-001 | Health-aware API routing |
| Submission API | TBD | Authentication, validation and idempotency |
| Consent registry | TBD | Recipient preferences, sender eligibility and revocation |
| Message store/outbox | TBD | Atomic acceptance and publication intent |
| Durable queue | TBD | Leased asynchronous work and redelivery |
| Scheduler | TBD | Expiry, fairness and segment-based quota allocation |
| Encoding estimator | TBD | Predict segment counts using provider rules |
| Provider adapter | TBD | Authorized HTTP/SMPP integration and normalized outcomes |
| Receipt processor | TBD | Authenticate callbacks and reconcile provider IDs |
| Status store | TBD | Valid state projection and audit history |
| Inbound processor | TBD | Apply opt-outs and acknowledge inbound events |

Only CMP-001 is confirmed in the available component mapping. Other identifiers remain TBD until checked against the official component catalogue.

### Data design

| Entity | Suggested fields and constraints |
|---|---|
| Tenant | tenant_id, policy_version, quota_plan |
| Sender | tenant_id, sender_id, approved_route, registration_state |
| Consent | tenant_id, recipient_ref, category, state, version, updated_at |
| Message | tenant_id, message_id, idempotency_key, payload_hash, payload_ref, segment_estimate, expires_at, state |
| Outbox | event_id, message_id, event_type, publication_state |
| Attempt | attempt_id, message_id, provider, ownership_epoch, outcome, provider_message_id |
| SegmentStatus | message_id, segment_ref, normalized_state, updated_at |
| Receipt | provider, event_id_or_fingerprint, provider_message_id, event_time, received_at |

Use a unique constraint on tenant and idempotency key. Identical normalized payloads return the original identifier; a different payload with the same key returns a conflict. Retain keys for a documented retry window. Store sensitive payloads and recipient details under access-controlled references. Index pending work by due time and state, and index provider identifiers within their provider/account scope. A receipt arriving before its mapping is available is durably buffered for reconciliation.

### Provider boundary

HTTP adapters submit requests through provider APIs. SMPP adapters communicate with authorized SMS infrastructure using provider-supported sessions and submission/receipt operations. SMPP is a protocol between messaging entities, not a guarantee of handset delivery. The SMSC manages downstream store-and-forward delivery according to its own policies. Adapter-specific session limits, receipt mappings and supported protocol versions require contract verification. Keep connection management and callback normalization outside the tenant-facing API.

## 08 — Data Flow

### Durable submission

1. The tenant application sends `POST /messages` with a tenant-scoped idempotency key.
2. The gateway authenticates the caller, validates the approved sender and checks eligibility and payload constraints.
3. The message store commits the request and outbox event atomically.
4. Only after durable commit does the API return HTTP 202 and the message ID. A lost API response can be retried using the same key.

### Asynchronous dispatch

The outbox relay publishes the job. A worker leases it, checks current consent, expiry, cancellation and ownership, then reserves segment quota. If eligible, it persists an attempt intent and calls the authorized provider. A definite acceptance stores the provider ID; a definite temporary rejection schedules a bounded retry; a permanent rejection ends the job; an ambiguous outcome becomes unknown. The worker acknowledges the queue lease after durable outcome recording. If the worker crashes during the call, recovery must treat unresolved intent as potentially submitted rather than blindly repeat it.

### Receipts and status

The provider sends an authenticated callback. The receipt processor durably records and deduplicates it, then reconciles it with the relevant attempt and segment records. It acknowledges the callback after persistence. `GET /messages/{id}` returns the current authorized projection. An early receipt is buffered; a duplicate receipt cannot increment delivery counts twice. Late events cannot regress a terminal state without explicit reconciliation. If all required segments are reported delivered, the logical message may be marked delivered; mixed results require a partial or unresolved status where supported by provider evidence. Receipt coverage varies, so missing evidence remains unknown rather than assumed failed or delivered.

### Opt-out

An authenticated inbound event is mapped to the correct tenant, sender and recipient policy. Persist revocation before acknowledging processing. Pending workers consult the current consent version before dispatch. An already submitted message is outside the gateway's recall boundary. A concurrent revocation and external call have a small unavoidable race; define the policy decision boundary, minimize the interval and audit the outcome.

See `data-flow.md` for the four existing sequence diagrams and edge cases. The production partial-delivery model is richer than the simulation's all-or-none receipt model.

## 09 — Failure Scenarios

| Failure | Recovery and correctness boundary |
|---|---|
| Database unavailable | Reject new acceptance; retry same key after recovery |
| API crashes after commit | Return existing ID on retry |
| Broker unavailable | Retain outbox, alert on age, relay when healthy |
| Duplicate queue event | Conditional job transition; no new logical request |
| Definite temporary rejection | Bounded retry with jitter and expiry |
| Ambiguous timeout or worker crash | Hold unknown; reconcile before resubmission |
| Receipt arrives before mapping | Buffer durably and reconcile later |
| Duplicate/out-of-order receipt | Deduplicate and validate state transition |
| Consent revoked | Suppress unsent work; submitted SMS cannot be recalled |
| Region loss | Fence old owner, assess replication, reconcile in-flight work |

### Retry policy

In the proposed production design, retry only classified definite transient outcomes. Use bounded exponential backoff with jitter and honor provider retry guidance. Never schedule an attempt beyond expiry or the configured maximum attempts. The companion simulation instead uses a fixed retry delay for deterministic teaching. A dead-letter or reconciliation queue must not silently convert unknown outcomes into retryable failures. Operators should record the evidence supporting any manual resolution.

### Disaster recovery

Replicate durable request and attempt state across failure domains. Single-node failure should not lose acknowledged work under the stated quorum assumption. For regional loss, asynchronous replication may leave a nonzero recovery point objective (RPO); the actual RPO and recovery time objective (RTO) depend on measured replication and promotion behavior. Do not promise zero regional loss without synchronous durability across the relevant failure domains. Exercise recovery with synthetic traffic before declaring readiness.

## 10 — Scaling

Partition message storage by tenant and message identifier; partition scheduling by destination region and provider capacity while retaining tenant fairness. Avoid putting every job for a large tenant into a single hot partition. A scheduler can allocate bounded batches across tenants, with reserved capacity for eligible transactional work and a fair share for other traffic. Apply backpressure at acceptance when durable capacity is exhausted; do not return 202 for work that cannot be safely retained.

Scale API replicas by request latency and concurrency, workers by oldest eligible queue age and available provider capacity, and receipt processors by callback lag. Adding workers cannot increase a hard provider quota. Quotas may be expressed in messages, segments or other provider-specific units; normalize only where the contract supports it. A shared quota coordinator or bounded regional allocations prevent multiple workers from independently spending the same capacity.

For an illustrative worker benchmark of 100 segment attempts/s, 3,168 expected peak attempts/s requires at least 32 workers, before headroom. A proposed 40-worker pool provides nominal compute capacity of 4,000 attempts/s, but a 3,500 provider quota still limits dispatch. Benchmark actual latency and connection limits. A provider outage may require reducing admissions or letting expired jobs terminate rather than building an unlimited backlog.

## 11 — Trade-offs

| Decision | Benefit | Cost / limitation |
|---|---|---|
| Asynchronous acceptance | Low API latency and durable recovery | Eventual status consistency |
| Transactional outbox | No lost committed publication intent | Additional writes and duplicate relay events |
| Unknown state rather than blind retry | Reduces duplicate external sends | Some messages remain unresolved longer |
| Segment-aware scheduling | More accurate capacity and cost estimates | Encoding complexity and provider variance |
| Authoritative consent recheck | Respects changed preferences | Additional dependency and latency |
| Regional ownership | Simpler internal consistency | Remote write latency and failover complexity |
| Minimal SMS payload | Limits privacy exposure | Recipient may need authenticated app access |

Exactly-once internal request creation is achievable within the idempotency retention boundary, but exactly-once external delivery is not guaranteed. A provider idempotency feature may reduce uncertainty only if its documented scope and retention cover the attempt. A second provider cannot generally deduplicate a first provider's accepted request. Prefer explicit uncertainty over false success or uncontrolled duplicate delivery.

## 12 — Cost

At 26 million segments/day and a hypothetical $0.01 per billable segment, base delivery cost is $260,000/day or $7.8 million over 30 days. This is not a provider quote. Actual prices depend on destination, carrier, sender, registration, encoding and billing rules. Failed attempts and retries may or may not be billable; do not assume every attempt incurs a charge.

| Item | Illustrative calculation | Monthly estimate |
|---|---|---:|
| Base delivery | 26M × 30 × $0.01 | $7,800,000 |
| Replicated logical metadata | 1,800 GB × $0.10/GB-month | $180 |
| Worker compute (additional assumption) | 40 × 730 hours × $0.05/hour | $1,460 |
| Partial subtotal | Excludes other infrastructure and fees | $7,801,640 |

If every additional expected attempt were billed at the same rate, the independent retry model would imply an additional 780M × 0.0525 × $0.01 = $409,500 per month. This is a sensitivity example, not a billing prediction. Add API compute, receipts, indexes, backups, monitoring, network and regional replication separately. Track estimated versus invoiced segments, cost per delivered logical message and per-tenant budget usage. A message with two segments may cost twice the per-segment rate even though the application sees one logical message.

## 13 — Security

Authenticate applications using scoped credentials and enforce tenant ownership on every message, sender and status query. Encrypt transport and stored sensitive data, rotate provider secrets and restrict adapter access. Validate callback authenticity using the provider's documented mechanism and reject replay where supported. A valid callback still needs tenant/provider mapping and state validation. Protect audit logs from unauthorized modification.

Require approved senders and documented consent, honor opt-outs and applicable local rules, and prohibit unsolicited campaigns or sender impersonation. Restrict bulk submission privileges and enforce tenant budgets and abuse monitoring. Minimize phone number and message retention; use redacted identifiers in operational logs. SMS is not an end-to-end encrypted channel. Avoid secrets and sensitive medical content; direct users to authenticated services for private details. Validate deployment-specific requirements with authorized providers and compliance reviewers.

## 14 — Observability

| Metric | Purpose |
|---|---|
| Submission availability and p95 latency | Verify API SLO |
| Oldest outbox and eligible queue age | Detect publication and dispatch bottlenecks |
| Segment attempts and quota utilization | Identify capacity pressure |
| Definite rejection and unknown outcome rate | Separate retryable failures from uncertainty |
| Receipt lag and unmatched receipt count | Detect reconciliation issues |
| Suppression and expiry count | Monitor policy and timeliness |
| Estimated versus billed segments | Detect encoding and cost discrepancies |
| Replication lag and ownership changes | Assess failover readiness |

Use request, job and attempt identifiers for tracing without logging full phone numbers or message bodies. Separate cumulative acceptance counters from current-state gauges. Alert on sustained first-attempt SLO breaches, growing unknown outcomes, callback backlog and abnormal provider rejection rates. Use synthetic opted-in test endpoints and controlled failure drills. Dashboards should distinguish provider acceptance, reported delivery and receipt coverage; delivery rate calculated only from received receipts can be misleading when coverage is incomplete.

## 15 — Simulation

Use `simulation-spec.md` as the implementation contract. The simulation uses synthetic recipients and deterministic one-second ticks, not real provider calls.

| Control | Default | Meaning |
|---|---:|---|
| arrivals | 2315 | Logical messages/sec |
| segments | 1 | Integer segments/job |
| eligible | 1 | Consent fraction |
| quota | 3500 | Segment attempts/sec |
| transient | 0.05 | Definite transient fraction |
| ambiguous | 0.01 | Unknown outcome fraction |
| retryDelay | 5 | Fixed retry delay in seconds |
| maxAttempts | 3 | Maximum total attempts |
| ttl | 120 | Pending lifetime in seconds |
| receiptDelay | 3 | Synthetic receipt delay in seconds |
| delivered | 0.95 | Delivered fraction |
| providerDown | false | Provider outage |
| storeDown | false | Store outage |
| revoke | false | Revoke pending consent |

### Tick rules

Start empty. When the store is down, reject new requests and freeze durable processing while time continues. Otherwise eligible arrivals = floor(arrivals × eligible); the remainder is suppressed. Create logical jobs with integer segment cost and expiry. Revocation suppresses pending jobs and new arrivals until disabled. Expire jobs before dispatch and release due retries. Dispatch FIFO while remaining quota covers the next job's segment cost. The simulation deliberately uses FIFO rather than the production fair scheduler.

During provider outage, dispatched jobs receive definite transient rejection. Otherwise classify floor(dispatched × transient) logical jobs as transient, then floor(dispatched × ambiguous) capped by the remaining jobs as unknown; the rest are accepted. Rotate classification order for deterministic fairness. Definite transient jobs retry after retryDelay within maxAttempts and TTL. Unknown jobs are held for simulated reconciliation, never automatically resent. Accepted jobs schedule receipts after receiptDelay; floor(due × delivered) become delivered, the remainder failed. Multipart receipts are all-or-none in this simplified model.

Count attempts in segments and states in logical jobs. Backlog growth is incoming eligible segments minus dispatched segments, adjusted for retries and expiry. Ideal drain time = backlog segments / (quota − incoming segments/sec), only when spare capacity is positive. Do not infer latency from utilization alone.

### Scenarios and acceptance checks

| Scenario | Expected outcome |
|---|---|
| Healthy capacity | Bounded backlog; receipts lag acceptance |
| Quota below demand | Queue grows; expiry removes old work |
| Provider outage | Bounded retries and expiry; no acceptance |
| Ambiguous response | Unknown without automatic retry |
| Consent revoked | Pending work suppressed; submitted work unaffected |
| Store outage | No new durable acceptance |
| Longer messages | Higher segment consumption at same logical rate |

With arrivals=100, segments=2, quota=100 and no failures, the first tick dispatches 50 jobs and leaves 50 pending. With quota=0 and ttl=3, a job created at tick 0 expires at tick 3. With ambiguous=1 and transient=0, dispatched jobs become unknown and are not retried. With receiptDelay=3, acceptance cannot become delivery before three ticks. With revoke=true, no new provider attempts occur. Accepted eligible jobs equal the sum of pending, retry, unknown, awaiting receipt, delivered, failed, expired and post-acceptance suppressed states; no state is counted twice. Display cumulative provider acceptance separately from current states.

## 16 — Design Challenge

A provider outage lasts 60 seconds while incoming demand is 3,000 segments/s. Ignoring expiry and successful dispatch, 180,000 segments of logical demand accumulate. Restored capacity is 5,000 segments/s while new arrivals continue at 3,000/s. Ideal spare capacity is 2,000/s, giving an ideal drain time of 90 seconds. This is a simplified demand calculation: attempts during the outage may exhaust retry budgets, and TTL may remove jobs before recovery. Actual simulation backlog therefore need not equal 180,000.

The learner must explain how to preserve durable acceptance, recheck consent, handle unknown outcomes and protect eligible transactional work. Compare recovery with a 120-second TTL and a shorter lifetime. Explain why some expired messages should never be sent after recovery. Show how increasing segment count changes quota pressure without changing logical arrival rate. Evaluate using the simulation's state conservation, expiry and receipt-delay checks. A strong solution acknowledges that carrier acceptance and reported delivery remain distinct.

## 17 — AI Interview

### Interviewer question bank

| ID | Difficulty | Question | What a strong answer should cover |
|---|---|---|---|
| Q01 | Beginner | Why return HTTP 202? | Durable acceptance, asynchronous delivery |
| Q02 | Beginner | What is an SMSC? | External store-and-forward infrastructure |
| Q03 | Beginner | Why count segments? | Encoding, capacity, billing |
| Q04 | Intermediate | How prevent duplicate API requests? | Tenant key, payload hash, conflict |
| Q05 | Intermediate | Why use an outbox? | Atomic intent, retryable publication |
| Q06 | Intermediate | How handle ambiguous provider responses? | Unknown state, reconciliation, no blind retry |
| Q07 | Intermediate | How handle opt-out while queued? | Authoritative recheck, recall boundary |
| Q08 | Intermediate | How handle late or duplicate receipts? | Deduplication, mapping, valid transitions |
| Q09 | Advanced | How isolate busy tenants? | Fair scheduling, quotas, backpressure |
| Q10 | Advanced | How recover from regional failure? | Fencing, replication, in-flight uncertainty |
| Q11 | Advanced | How estimate monthly cost? | Billable segments, retry sensitivity, contract |
| Q12 | Advanced | Why can delivery not be exactly once? | External atomicity boundary, receipt uncertainty |

Evaluate whether the learner states assumptions, distinguishes internal and external guarantees, explains the data model, identifies bottlenecks, justifies trade-offs and avoids unsupported vendor claims.

## 18 — Architecture Score

### Proposed evaluation rubric

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Submission, consent, delivery and status journeys |
| Scalability | 15 | Segment demand, partitioning and quota planning |
| Reliability | 15 | Outbox, retry, unknown handling and recovery |
| Latency and performance | 10 | Acceptance and first-attempt SLOs |
| Data design and consistency | 15 | Idempotency, attempt state and receipt reconciliation |
| Security | 10 | Tenant isolation, consent and callback authentication |
| Cost efficiency | 10 | Segment billing and transparent assumptions |
| Trade-off justification | 10 | External uncertainty and architecture alternatives |
| Observability and operations | 5 | Queue age, receipts, alerts and recovery drills |
| **Total** | **100** | |

### Scoring guidance

- 0: Missing or technically incorrect.
- 1: Mentioned without explanation.
- 2: Partially explained.
- 3: Correct and reasonably justified.
- 4: Detailed, measurable, and handles edge cases.

Weighted score = sum of (dimension score / 4 × dimension weight). Record evidence and reviewer comments for each dimension. Do not assign a measured production score without load tests, failure drills, security review and provider contract validation. The rubric is an educational assessment, not a vendor benchmark.
