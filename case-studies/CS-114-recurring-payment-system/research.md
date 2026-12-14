# CS-114 — Design Recurring Payment System

> **Content status:** Educational reference design. This document proposes a generic recurring payment service; it does not describe any vendor's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 114 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-114 |
| System name | Recurring Payment System |
| Real-world reference | Generic scheduled payment orchestration |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 114 |
| Difficulty | Advanced (proposed) |
| Short description | Execute authorized recurring obligations safely and reliably at scheduled times. |
| Primary users | Customers, merchants, operations teams |
| Key concepts | Mandates, durable schedules, idempotency, leases, reconciliation, cancellation |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

Use fictional accounts and an offline mock payment provider. A billing system supplies an immutable obligation amount and currency; this service owns collection scheduling, not invoice pricing, tax, proration or revenue recognition (CS-115). No actual payment credentials, real payment execution or jurisdiction-specific compliance claims are included. Assume monthly fixed-amount mandates, explicit consent, configurable advance notice and bounded retry policies. Provider capabilities are contractual assumptions, not universal guarantees.

## 01 — Story

A customer authorizes a merchant to collect a fixed amount monthly. The merchant submits a schedule linked to the authorization. On each due date the service checks that the mandate remains valid, records a unique collection occurrence and requests a mock provider to collect the amount. A successful result produces a receipt; a temporary failure may produce another eligible attempt. A timeout is not proof that money did not move. The service must resolve that uncertainty before attempting another collection.

Consider a fictional 1,000-unit monthly membership. The customer authorizes up to 1,000 units per occurrence. The March collection becomes due on March 31 in the customer's chosen time zone. The scheduler wakes twice because a worker restarted. Both wakeups refer to the same occurrence; only one durable attempt may be created. If the provider reports success but the response is lost, a status query or authenticated event resolves the original attempt. Creating a new attempt solely because of the timeout could collect twice.

Actors include the customer who grants and revokes consent, merchant who supplies obligations, scheduling service, payment provider, accounting consumer and operations reviewer. The customer must be able to distinguish scheduled, pending, successful and failed collections. A merchant must distinguish an unpaid obligation from an unresolved attempt. Neither should interpret a queued job as evidence of payment.

## 02 — Requirements

| ID | Functional requirement |
|---|---|
| FR-01 | Register and version explicit mandates with amount, currency and validity limits. |
| FR-02 | Create, pause and cancel recurring schedules. |
| FR-03 | Generate one immutable occurrence per schedule and cycle. |
| FR-04 | Deliver required advance notices and record their status. |
| FR-05 | Validate mandate and obligation before authorizing dispatch. |
| FR-06 | Create durable, uniquely identified payment attempts. |
| FR-07 | Resolve provider results, including ambiguous outcomes. |
| FR-08 | Retry only eligible definitive failures within policy. |
| FR-09 | Publish confirmed collections and accounting events reliably. |
| FR-10 | Reconcile external evidence and expose audited exceptions. |

| ID | Non-functional requirement (proposed target) |
|---|---|
| NFR-01 | 99.95% monthly schedule API availability. |
| NFR-02 | p95 schedule API latency under 250 ms excluding provider calls. |
| NFR-03 | 99% of eligible occurrences dispatched within 5 minutes under planned load. |
| NFR-04 | No duplicate successful collection per occurrence under modeled provider contract. |
| NFR-05 | No new dispatch authorization after committed cancellation. |
| NFR-06 | Zero acknowledged authoritative write loss within modeled quorum failures. |
| NFR-07 | Recover scheduling within 15 minutes of supported failover. |
| NFR-08 | Every financial outcome traceable to mandate, occurrence, attempt and evidence. |

The dispatch target excludes paused, revoked, notice-blocked and unresolved occurrences. Availability is measured independently of provider availability. Cancellation cannot guarantee reversal of a previously authorized in-flight operation; the user interface must disclose this distinction. A provider without stable deduplication and status lookup cannot support the same automated retry guarantees.

## 03 — Scale

Assume 12 million active monthly schedules, evenly distributed on average over a 30-day planning month, with calendar clustering. This gives 400,000 due occurrences/day. Assume 1.2 attempts per occurrence on average (including definitive-failure retries), 480,000 attempts/day, and 2 million status reads/day. Provision a 20× peak multiplier for clustered billing dates. Peak due rate = ceil(400000/86400×20) = 93/s; peak attempt rate = ceil(480000/86400×20) = 112/s; peak reads = ceil(2000000/86400×20) = 463/s. These are independent planning envelopes, not a guarantee that every month is evenly distributed.

Assume 10% delivery overhead on attempt jobs: ceil(112×1.1) = 124 deliveries/s. Four workers at 50 deliveries/s each provide 200/s, leaving 76/s spare. A 30-second complete outage accumulates 3,720 deliveries; ideal recovery is ceil(3720/76) = 49 seconds. This assumes constant arrivals, no provider throttling and no additional outages. Delivery overhead represents repeated queue messages, not new financial attempts.

| Record | Daily count | Bytes/record | Raw daily storage |
|---|---:|---:|---:|
| Occurrence | 400000 | 1000 | 0.4 GB |
| Attempt | 480000 | 1500 | 0.72 GB |
| Total | | | 1.12 GB |

Thirty days with three replicas require 100.8 GB before indexes and backups. Annual raw metadata is 408.8 GB. At two 500-byte events per attempt, seven days of three-copy event retention require 10.08 GB. Two million 2 KB status responses consume 4 GB/day. Schedule and mandate metadata are additional: 12 million × 2 KB = 24 GB raw if one combined record is assumed. Real sizing requires measurement of row overhead, indexes, update amplification and retention obligations.

A month-end spike can be more concentrated than the peak assumption. If one million occurrences are due within ten minutes, generation alone needs 1,667/s. The service must either provision for that contract or spread execution across an explicitly authorized window; silently shifting payment dates is not acceptable. Measure due-age distributions rather than daily averages.

## 04 — Naive Architecture

![V1](architecture.png)

A single application stores schedules and runs a periodic database scan. It creates an occurrence, calls a mock provider and updates the result. A relational database provides unique constraints and local transactions. This is a useful prototype because it makes the relationship between schedule, attempt and result explicit without introducing a broker prematurely.

Even this prototype must persist an attempt before an external call. A database transaction cannot atomically include an independent provider. If the process crashes after provider success but before local update, the attempt remains unresolved and must be recovered using its original identity. Never hold a database lock during network I/O. A single scheduler can also become unavailable during deployments, and a full table scan becomes expensive as schedule count grows.

## 05 — Problems

Calendar arithmetic is not a fixed number of seconds: monthly dates, daylight-saving transitions and leap years require explicit rules. A schedule anchored to day 31 may use the last day of shorter months while retaining its original anchor. Store the intended local date, time zone, resolved UTC instant and policy version. Do not compute the next date by adding 30 days.

Duplicate scheduler wakeups, broker redelivery and lost responses create different duplication risks. A unique occurrence prevents duplicate cycle creation; a unique attempt prevents duplicate dispatch intent; provider deduplication prevents repeated delivery of that intent from becoming repeated collection. These layers are complementary. A queue acknowledgement alone establishes none of them.

Revocation can race with dispatch. A stale worker must not authorize a new attempt after cancellation. The authority serializes cancellation and dispatch authorization, while an already authorized operation may still complete. A retry after a definitive decline is a new attempt, but a retry after uncertainty must refer to the original attempt. Without this distinction, automatic recovery becomes a source of financial errors.

## 06 — Architecture Evolution

### V2 — Replicated API
![V2](architecture-v2.png)

A load balancer routes authenticated requests to stateless API replicas. The authoritative database enforces unique cycle keys and mandate versions. Read replicas serve history only, with freshness labels; authorization reads go to the writer. Scheduler replicas claim due records using bounded leases and fencing tokens. Expired leases allow recovery but do not grant permission to create a second financial attempt.

### V3 — Durable asynchronous execution
![V3](architecture-v3.png)

The occurrence and outbox event commit together. A relay publishes to a durable broker, and workers consume at least once. A worker checks the current mandate, notice and occurrence state in a transaction before creating a dispatch intent. Provider calls happen outside that transaction. The result handler applies authenticated evidence idempotently. A recovery scanner finds old unresolved attempts even if a queue message disappears.

### V4 — Specialized orchestration
![V4](architecture-evolved.png)

Separate schedule generation, mandate authority, dispatch authority, provider adapter, result processing, reconciliation and accounting projection. These are logical responsibilities, not necessarily separate deployments. The dispatch authority owns the transaction that checks the current mandate and creates an attempt. The provider adapter receives only an opaque mock token and stable attempt identifier. Reconciliation reads provider evidence and submits validated results to the same authority; it cannot directly edit financial history.

### V5 — Regional resilience
![V5](architecture-global.png)

Partition by merchant and schedule identity, keeping mandate and its schedules within a common authority partition where feasible. Replicate authoritative state through a consensus quorum across failure domains. A regional ownership epoch fences stale database writers. Provider calls already in flight are not fenced by a database epoch; recovery must preserve the same attempt identity and reconcile before creating a replacement. If quorum is lost, stop new dispatch authorization rather than permit conflicting writes. Read-only history may remain available with a freshness warning.

## 07 — Components

| Component | Responsibility | State ownership |
|---|---|---|
| API/load balancer | Authentication, routing, rate limits | None |
| Mandate authority | Consent and revocation | Mandate versions |
| Schedule generator | Calendar and due occurrences | Schedule cursor |
| Dispatch authority | Eligibility and attempt creation | Occurrences, attempts |
| Notice worker | Advance notice delivery | Notice evidence |
| Outbox relay/broker | Durable work delivery | Delivery offsets |
| Provider adapter | Mock collection and status | No financial authority |
| Result handler | Validated outcome transitions | Attempt evidence |
| Reconciliation | Compare external and internal records | Exceptions |
| Ledger consumer | Idempotent accounting posting | Separate ledger |

### Data model

| Entity | Essential fields and constraints |
|---|---|
| Mandate | tenant_id, mandate_id, version, status, currency, max_amount, valid_until, consent_ref |
| Schedule | schedule_id, mandate_id, anchor_day, timezone, next_due, policy_version, status |
| Occurrence | occurrence_id, schedule_id, cycle_key, amount_minor, currency, due_at, status; unique(schedule_id,cycle_key) |
| Attempt | attempt_id, occurrence_id, ordinal, provider_ref, state, request_hash; unique(occurrence_id,ordinal) |
| Notice | occurrence_id, policy_version, delivered_at, evidence_ref |
| Outbox | event_id, aggregate_id, version, payload, created_at |
| Evidence | source, external_event_id, digest, received_at; unique(source,external_event_id) |

Tenant scope is part of every identity and access check. Store money as integer minor units with explicit currency. An occurrence freezes its amount and policy version; a changed mandate applies only to eligible future authorization, not to rewriting prior attempts. A partial unique constraint or locked occurrence row prevents more than one unresolved attempt. Successful occurrence status is terminal for collection; refunds belong to CS-113.

### Logical API contracts (offline examples)

| Operation | Input | Result |
|---|---|---|
| Create schedule | mandate reference, anchor, time zone, obligation reference, idempotency key | schedule ID or validation error |
| Cancel schedule | schedule ID, expected version | cancellation version and in-flight indicator |
| Read occurrence | occurrence ID | state, amount, attempt summary, freshness |
| Record mock result | attempt ID, evidence ID, outcome | accepted, duplicate or conflict |

Identical idempotency keys with different canonical payloads return conflict. Retain economic identity beyond short-lived HTTP retry caches. No endpoint accepts raw payment credentials in this educational model.

## 08 — Data Flow

See [data-flow.md](data-flow.md) for sequence diagrams. First, validate consent and create a schedule. The scheduler claims a due record, inserts the unique occurrence and advances its cursor in one transaction. If advance notice is required, dispatch waits for the required evidence and lead time. The dispatcher locks the occurrence and mandate authority record, verifies current consent, amount, currency, schedule status and absence of unresolved or successful attempts, then creates the attempt and outbox intent. The worker sends the synthetic request using the durable attempt ID. The result handler commits the outcome and any success event together.

| Attempt state | Allowed next state |
|---|---|
| AUTHORIZED | PENDING, SUCCEEDED, DEFINITIVE_FAILED |
| PENDING | SUCCEEDED, DEFINITIVE_FAILED |
| SUCCEEDED | None (collection terminal) |
| DEFINITIVE_FAILED | None (new attempt may be eligible) |

Occurrence state is separate: SCHEDULED, NOTICE_BLOCKED, COLLECTING, RETRY_WAIT, PAID, EXHAUSTED or CANCELLED. A cancellation while COLLECTING sets a stop-future-attempts flag; the existing attempt remains resolvable. A success event is emitted once using a unique occurrence-based economic event identity. Ledger posting may lag and has its own status. Conflicting provider evidence is quarantined, not silently overwritten.

Example: attempt 1 returns a definitive retryable decline. Policy allows one further attempt after a delay. Attempt 2 times out and remains PENDING. The next scheduled retry does not create attempt 3 while attempt 2 is unresolved. A later success marks the occurrence PAID. A duplicate success event leaves the amount and journal unchanged.

## 09 — Failure Scenarios

| Failure | Safe response | Verification |
|---|---|---|
| Duplicate scheduler claim | Unique cycle key and atomic cursor advance | One occurrence |
| Worker crash before call | Replay same durable intent | Same attempt ID |
| Lost provider response | Pending; query or reconcile original attempt | No new attempt |
| Definitive retryable decline | Schedule bounded retry if still eligible | New ordinal only |
| Cancellation race | Serialize cancellation and authorization | No later authorization |
| Notice delivery failure | Block dispatch until policy satisfied | No unauthorized collection |
| Duplicate result | Deduplicate evidence and terminal transition | One success event |
| Conflicting evidence | Quarantine and review | No blind overwrite |
| Ledger consumer outage | Retain outbox and replay | One accounting effect |
| Quorum loss | Stop new authoritative writes | No split brain |

Recovery scans use age thresholds and bounded batches. They must not convert unknown outcomes into failures merely because an SLA elapsed. Operations teams need a separate unresolved-age alert and a documented escalation path. A backup restore must recover attempt identities and provider evidence together; otherwise a restored scheduler could replay an already collected cycle. Reconciliation after restore is a prerequisite to resuming uncertain dispatches.

## 10 — Scaling

Use an index on (partition, next_due, schedule_id) for active schedules. Workers claim bounded batches rather than scanning every schedule. Time buckets can reduce index contention but the database remains authoritative. Spread merchant partitions across workers and use per-merchant concurrency budgets to prevent one large merchant from starving others. A fair queue separates new due work from retries and reconciliation.

A hot merchant may require subpartitioning by schedule, but a mandate shared across partitions complicates revocation. Prefer co-location or a strongly consistent authorization service; do not rely on asynchronous revocation cache invalidation for financial decisions. Use admission control when provider capacity falls below arrival rate. Queue age, not only queue length, determines whether the five-minute dispatch objective is threatened.

Read replicas and caches can accelerate history, but display pending status when freshness is uncertain. A status request requiring read-your-writes should route to the authority or wait for a known version. Backpressure should defer work without losing occurrence identity. Retry delays use bounded jitter to avoid synchronized retry storms, and policy must define maximum attempts and deadline. Calendar scheduling remains based on the original anchor, not on the time of a delayed collection.

## 11 — Trade-offs

| Choice | Benefit | Cost / limitation |
|---|---|---|
| Database due index vs in-memory timers | Durable and recoverable | Polling and index load |
| At-least-once queue vs assumed exactly-once | Practical crash recovery | Explicit deduplication |
| Fixed cycle identity vs timestamp identity | Stable across rescheduling | Calendar policy complexity |
| Strong mandate check vs cached consent | Correct revocation ordering | Authority latency |
| Pending on timeout vs immediate retry | Avoid duplicate collection | Slower resolution |
| Single authority partition vs active-active writes | Clear ordering | Reduced write availability during partition |
| Separate billing and collection | Clear ownership | Integration and reconciliation overhead |

A provider's idempotency retention window is a real boundary. If an unresolved attempt outlives it, automated resend is unsafe unless the provider offers another durable lookup or equivalent guarantee. Escalate instead. Exactly-once financial effect is an end-to-end property under stated contracts, not a feature automatically supplied by a broker.

## 12 — Cost

Illustrative monthly planning model, not a vendor quote. Assume 730 hours/month and decimal GB.

| Item | Calculation | USD/month |
|---|---|---:|
| API replicas | 4 × 730 × 0.08 | 233.60 |
| Scheduler/dispatch workers | 4 × 730 × 0.10 | 292.00 |
| Database nodes | 3 × 730 × 0.30 | 657.00 |
| Broker nodes | 3 × 730 × 0.12 | 262.80 |
| Metadata storage | 100.8 × 0.12 | 12.10 |
| Event storage | 10.08 × 0.10 | 1.01 |
| Response transfer | 120 × 0.09 | 10.80 |
| Total | rounded line items | 1469.31 |

This partial model excludes mandate storage, indexes, backups, monitoring, notice delivery, provider fees, support, taxes and cross-region traffic. A peak worker count may not be needed all month, but scaling down must preserve recovery capacity. Provider throughput and notice delivery costs can dominate infrastructure cost. Validate with measured service times and actual contractual rates before production planning.

## 13 — Security

Use tenant-scoped authorization and least privilege. Consent evidence is immutable and access controlled. Store only opaque mock payment references; never store raw card data or authentication secrets in logs. Protect data in transit and at rest, rotate service credentials and isolate the provider adapter. Authenticate result messages, validate their binding to the expected attempt, amount and currency, and deduplicate evidence. A signature alone does not prove that a result belongs to the correct occurrence.

Separate operations review from financial mutation authority. Require audited approval for manual exception resolution, and record the evidence and reason. A reviewer cannot bypass mandate limits or mark an unknown attempt failed without definitive evidence. Rate limits protect APIs and workers, but must not suppress cancellation or status recovery. Regulatory notice, consent, retention and revocation requirements vary by jurisdiction and payment rail; production deployment requires qualified review. The simulation does not connect to real payment systems.

## 14 — Observability

Track due occurrence age, dispatch latency, notice-blocked count, attempts per occurrence, definitive decline rate, unresolved attempt age, duplicate suppression, provider latency, queue depth, outbox lag, reconciliation discrepancies and ledger posting lag. Tag by region and provider class without exposing customer identifiers in metric labels. Use correlation IDs linking schedule, occurrence, attempt and evidence in restricted traces.

Alert when eligible due age exceeds five minutes, unresolved age exceeds policy, outbox lag grows, or any invariant violation occurs. Distinguish provider declines from infrastructure errors: a legitimate decline is not a server outage. Track cancellation-to-authority-commit latency and any authorization after cancellation as a critical correctness signal. Test failover and restore using synthetic records and verify that historical success events do not create new collections.

## 15 — Simulation

See [simulation-spec.md](simulation-spec.md). The offline model has two layers: a deterministic queue and an occurrence state machine. Default arrival attempts are 124/s, worker capacity 200/s, spare capacity 76/s. A 30-second outage creates 3720 queued deliveries and ideal recovery takes 49 seconds. The financial model uses a 1000-unit fictional obligation, one mandate and bounded attempts. Queue delivery duplicates never increase the number of economic attempts. Display mandate state, occurrence state, attempt ordinal, pending evidence, success count, queue depth and invariant checks. Reset clears all synthetic state.

## 16 — Design Challenge

Design for one million occurrences due in ten minutes while a provider accepts only 500 dispatches/s. Explain the resulting backlog, contractual execution window, fair scheduling and customer communication. At least 700,000 occurrences remain undispatched after ten minutes if all arrive in that window and capacity is fully used; draining them at 500/s with no new work takes 1400 seconds. Do not silently change the due date. Extend the design to handle a revocation during an unresolved attempt and explain why the existing outcome must still be reconciled. Submit an architecture diagram, state transition table, capacity calculation and failure test plan.

## 17 — AI Interview

| Question | Expected reasoning |
|---|---|
| 1. Why separate billing from collection? | Pricing and invoice ownership differ from execution. |
| 2. Why use a cycle key? | Stable identity despite repeated scheduler wakeups. |
| 3. How handle day 31? | Explicit calendar anchor and short-month rule. |
| 4. Why persist attempt before calling provider? | Recover identity after crash. |
| 5. Is timeout a failure? | No; outcome remains unknown. |
| 6. When is a new attempt allowed? | Definitive eligible failure and current consent. |
| 7. How does cancellation race resolve? | Serialize authorization and revocation. |
| 8. Why not trust a read replica for consent? | Stale authorization risk. |
| 9. What does outbox guarantee? | Atomic intent persistence, not exactly-once delivery. |
| 10. How handle provider dedup expiry? | Reconcile or escalate; no blind resend. |
| 11. What happens on quorum loss? | Stop new writes, preserve safety. |
| 12. How verify accounting? | Stable success event, idempotent posting and reconciliation. |

## 18 — Architecture Score

| Criterion | Weight |
|---|---:|
| Requirements completeness | 10 |
| Scalability | 15 |
| Reliability | 15 |
| Latency and performance | 10 |
| Data design and consistency | 15 |
| Security | 10 |
| Cost efficiency | 10 |
| Trade-off justification | 10 |
| Observability and operations | 5 |
| Total | 100 |

Score each criterion from 0 to 4: 0 missing/incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(score/4 × weight). Require evidence from the architecture, calculations and failure tests. A design that permits duplicate collection or new authorization after cancellation cannot receive full consistency or reliability credit. This rubric is an evaluation framework, not a claim that the proposed system has passed production testing.
