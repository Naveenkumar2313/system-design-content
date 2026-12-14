# CS-120 — Design Financial Notification System

> **Content status:** Educational reference design. This document proposes a generic financial notification service, not a description of any institution's private production architecture. All workloads, prices and records are illustrative.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 120 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-120 |
| System name | Financial Notification System |
| Real-world reference | Generic bank and payment service alerts |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 120 |
| Difficulty | Advanced (proposed) |
| Short description | Convert authoritative financial events into secure, traceable customer notifications |
| Primary users | Customers, support staff, operations teams |
| Key concepts | Outbox, deduplication, preferences, delivery state, privacy, reconciliation |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

Synthetic financial events only; no real customer data or live provider connections. The system does not authorize payments or determine balances. It consumes committed events from authoritative financial systems. Policy examples are fictional and require jurisdiction-specific review before production use.

## 01 — Story

A customer expects a prompt confirmation after a payment and a useful warning when an account event needs attention. A notification is not proof that money moved: the financial ledger remains the source of truth. The notification platform must preserve this distinction even during outages. A delayed alert should never imply that a payment failed. A support agent needs to distinguish an event that was never received, a message waiting for delivery, a provider acceptance and a confirmed delivery.

Consider a fictional customer whose payment is recorded as pending and subsequently completed. The first event may generate an informational alert; the second produces a separate confirmation with its own event identifier. A duplicate copy of the completion event must not create another logical notification. A later reversal is a new fact rather than an edit to the original payment. The inbox can show all three facts with timestamps and a link to the authoritative record.

The central design problem is not merely sending messages at scale. It is delivering the correct information to the correct recipient, using the correct policy, without claiming more certainty than the underlying event or channel can provide. Unlike CS-029 push notifications or CS-031 in-app notifications, this case emphasizes financial event provenance, sensitive content minimization and auditable delivery decisions across channels.


## 02 — Requirements

| ID | Functional requirement |
|---|---|
| FR1 | Ingest authenticated committed financial events |
| FR2 | Validate event schema and source identity |
| FR3 | Resolve authorized recipients |
| FR4 | Apply versioned notification policies and preferences |
| FR5 | Render localized, privacy-preserving templates |
| FR6 | Create durable notification and channel jobs |
| FR7 | Track provider acceptance and delivery evidence separately |
| FR8 | Deduplicate events and callbacks |
| FR9 | Expose authorized inbox and delivery history |
| FR10 | Reconcile uncertain deliveries and audit decisions |

| ID | Non-functional requirement (proposed target) |
|---|---|
| NFR1 | Ingestion p95 below 150 ms within provisioned load |
| NFR2 | Critical eligible jobs dispatched p95 within 5 seconds in healthy conditions |
| NFR3 | 99.95% monthly ingestion availability objective |
| NFR4 | No duplicate logical job for the same deduplication key |
| NFR5 | No cross-tenant disclosure |
| NFR6 | Recover committed notification records with zero loss for covered quorum failures |
| NFR7 | Restore regional processing within 15 minutes in tested failover scenarios |
| NFR8 | Trace every decision to event, policy and template version |

Dispatch latency ends at the first provider submission attempt, not device delivery. External providers and offline devices make end-to-end delivery guarantees impossible. Availability and recovery targets are design objectives, not measured results. Optional marketing messages are outside scope. A mandatory notice classification must be defined by reviewed policy rather than a hard-coded assumption that all financial messages override consent.


## 03 — Scale

Assume 10 million committed events per day, 1.5 eligible channel jobs per event on average, 20 million inbox reads per day, a peak multiplier of five and 10% additional delivery attempts. A day contains 86,400 seconds. Round peak rates upward for planning.

| Quantity | Calculation | Result |
|---|---|---:|
| Peak events/s | ceil(10M × 5 / 86400) | 579 |
| Peak jobs/s | ceil(15M × 5 / 86400) | 869 |
| Peak attempts/s | ceil(869 × 1.10) | 956 |
| Peak reads/s | ceil(20M × 5 / 86400) | 1158 |
| Worker capacity | 12 × 100 | 1200/s |
| Spare capacity | 1200 − 956 | 244/s |
| Daily job metadata | 15M × 800 bytes | 12 GB |
| 30-day replicated job metadata | 12 × 30 × 3 | 1080 GB |
| Seven-day replicated event log | 10M × 500 bytes × 7 × 3 | 105 GB |

These are decimal units and exclude indexes, backups, attachments, provider records and database write amplification. Averages conceal correlated bursts: a batch settlement can generate many events in a short interval. Capacity must be tested with skewed tenant traffic and realistic provider latency. If provider throughput is lower than worker capacity, effective capacity is the minimum of the two. The 10% attempt overhead is a workload assumption, not a recommended retry limit.

A 30-second complete worker outage at peak produces 28,680 queued attempts. Once service resumes at 1,200 attempts/s with arrivals continuing at 956/s, ideal recovery takes ceil(28680/244) = 118 seconds. This fluid approximation excludes scheduling delays and provider throttling. If capacity falls below arrivals, the queue cannot drain without additional capacity or reduced input.


## 04 — Naive Architecture

![V1](architecture.png)

A single service reads events, selects a template, writes a database row and calls a channel provider synchronously. This is useful for demonstrating the basic flow with a small synthetic dataset. It is easy to inspect the state in one database and avoids early distributed coordination.

However, a provider timeout can block event processing. A crash after the provider accepts a message but before the local database records acceptance creates uncertainty. If the service retries blindly, the recipient may see duplicates. If it never retries, an important alert may be lost. Adding a database transaction around a network request does not make the provider participate in that transaction. The prototype should therefore be treated as a learning baseline, not a reliable financial notification service.


## 05 — Problems

The naive design couples source ingestion to external provider latency. A slow provider consumes threads and causes unrelated channels to stall. Duplicate upstream delivery is normal in at-least-once systems; without durable deduplication the same event can generate multiple messages.

Preference changes race with queued work. A destination may be revoked after a job is created. Templates can change while a retry is pending, causing inconsistent content. Events can arrive out of order and a stale status message may confuse the customer. A provider callback can be repeated or delayed; treating its arrival order as authoritative can incorrectly regress delivery state.

A financial notification also creates privacy risk. Full account identifiers or transaction details in lock-screen previews can expose information to unintended viewers. Logs and dead-letter queues can become secondary stores of sensitive content. Operational tooling must therefore be designed with redaction and authorization from the beginning.

Finally, a regional outage can produce two active dispatchers. Database ownership fencing protects local writes, but cannot undo an external submission already in flight. Recovery must account for uncertain external effects rather than assuming a lease alone prevents duplicate messages.


## 06 — Architecture Evolution

### V2 — Replicated ingestion
![V2](architecture-v2.png)

Introduce a load balancer and stateless API replicas. Persist authenticated events in a durable inbox with a unique source-event key. The acknowledgment is returned only after commit. This separates ingestion availability from any individual application instance, but synchronous delivery remains a bottleneck.

### V3 — Durable asynchronous work
![V3](architecture-v3.png)

Write notification jobs and outbox records in one transaction. A relay publishes to a durable broker; workers consume independently by channel. Repeated publication is expected and handled by stable job identifiers. This makes backpressure visible and isolates provider failures.

### V4 — Specialized financial notification platform
![V4](architecture-evolved.png)

Separate event intake, policy evaluation, recipient directory, template rendering, job authority, dispatch workers, callback processing and reconciliation. Maintain a customer inbox projection and an append-only audit trail. The authoritative job record stores policy and template versions, not unrestricted financial payloads. Critical and ordinary traffic have separate queues and reserved capacity.

### V5 — Regional resilience
![V5](architecture-global.png)

Use regional API endpoints with a quorum-backed job authority and one fenced dispatch owner per partition. Read projections may be regional and stale; expose freshness. During loss of quorum, stop new authoritative mutations. On failover, inspect unresolved submissions before dispatching them again. A provider that lacks deduplication or status lookup cannot support a strict external exactly-once guarantee.


## 07 — Components

| Component | Responsibility | State |
|---|---|---|
| Load balancer | Route authenticated API traffic | Stateless |
| Event intake | Validate source and persist event identity | Durable inbox |
| Policy engine | Classify event and evaluate eligibility | Versioned policy |
| Recipient directory | Resolve verified destinations | Restricted directory |
| Template service | Render approved localized content | Versioned templates |
| Job authority | Own notification and attempt state | Transactional database |
| Outbox relay | Publish committed work | Durable cursor |
| Broker | Buffer and partition jobs | Replicated log |
| Dispatch workers | Submit eligible messages | Leases and attempts |
| Callback intake | Validate delivery evidence | Deduplicated evidence |
| Reconciler | Resolve unknown outcomes | Review records |
| Inbox projection | Serve authorized customer history | Rebuildable read model |

Logical schema: `source_event(source_id,event_id,subject_ref,event_type,occurred_at,source_version,payload_ref)` has a unique pair of source and event ID. `notification(notification_id,event_ref,recipient_ref,policy_version,template_version,created_at)` has a unique event-recipient-purpose key. `channel_job(job_id,notification_id,channel,state,version,destination_version)` is unique per notification and channel. `attempt(attempt_id,job_id,provider_ref,state,created_at)` records each logical submission. `evidence(provider_id,evidence_id,attempt_id,kind,received_at)` is unique per provider and evidence ID. `outbox(event_id,aggregate_id,version,payload_ref)` is committed with job mutations.

Store sensitive destinations separately under restricted access. A job references a destination version instead of embedding an address in the broker. Keep immutable event identity distinct from mutable delivery status. Database constraints enforce uniqueness; a cache is never the only deduplication authority. Partition keys must preserve transactional ownership of a job and its attempts.


## 08 — Data Flow

The financial source commits its business record and an outbox event atomically. Its relay may deliver that event more than once. Intake authenticates the source, validates schema and commits a unique inbox row. Repeated events with identical identity and content return the existing acknowledgment; conflicting content is quarantined for review.

A planner resolves recipients from an authorized directory, evaluates a versioned policy and creates notification jobs plus outbox rows in one transaction. Suppression decisions are audited with a reason. A worker claims a job using a versioned lease, checks current destination validity and eligibility, persists a stable attempt identity, and submits to the synthetic provider. A timeout becomes UNKNOWN, not FAILED.

Provider evidence is authenticated and deduplicated. The state transition uses a conditional update against the current version. ACCEPTED means the provider acknowledged submission; DELIVERED means channel-specific delivery evidence exists. Neither means the customer read or understood the message. A read receipt, where available, is a separate fact.

Example: event E1 generates notification N1 with push and inbox jobs. Replaying E1 creates no new jobs. The push attempt times out, so its state is UNKNOWN while the inbox remains available. Reconciliation later records provider acceptance. A repeated callback does not create another transition. If a later financial event E2 reverses the payment, it generates a separate notification.

API contracts are logical and synthetic: event ingestion returns accepted or duplicate; inbox reads use an authenticated subject and opaque cursor; preference updates require an expected version; delivery evidence intake accepts only authenticated provider events. Do not expose internal provider identifiers or destination addresses to unrelated clients. See `data-flow.md` for sequence diagrams.


## 09 — Failure Scenarios

| Failure | Required response |
|---|---|
| Duplicate source event | Return existing event identity |
| Crash after job commit | Relay resumes from durable outbox |
| Broker redelivery | Reuse existing job state |
| Provider timeout | Preserve UNKNOWN and reconcile |
| Definitive provider rejection | Apply reviewed retry or terminal policy |
| Duplicate callback | Deduplicate evidence and transition |
| Destination revoked | Suppress new submission |
| Out-of-order financial event | Preserve provenance and avoid stale status claims |
| Quorum loss | Stop unsafe authoritative writes |
| Provider outage | Isolate channel queue and report delay |

The most difficult failure occurs between an external provider accepting a message and the worker persisting its response. If a provider supports stable idempotency identifiers, reuse the same logical submission identifier when resolving uncertainty. If it does not, do not promise exactly-once delivery. Escalate unresolved cases according to a reviewed policy and retain evidence.

Cancellation and destination changes are checked before submission. A message already accepted externally may not be retractable. This limitation must be visible to operators and users. A lease expiring does not prove the previous worker did not send a message. A replacement worker must inspect the durable attempt state before taking action.


## 10 — Scaling

Partition event intake by source and subject, and jobs by notification identity. Maintain per-job ordering where required rather than imposing a global order across all customers. A single busy tenant should not monopolize workers; use bounded per-tenant queues and fair scheduling. Reserve capacity for reviewed critical classes, while ensuring ordinary queues continue to make progress.

Channel-specific worker pools scale independently. Monitor oldest eligible job age rather than queue depth alone: a small queue containing an old critical alert can be more important than a large queue of recent informational alerts. Apply backpressure when providers throttle. Do not create an unbounded retry storm.

Read projections can be cached by authenticated subject and version. Cache keys must include tenant and authorization scope. Cache failure falls back to bounded database reads, with load shedding for nonessential queries. Rebuild projections from durable events and compare checkpoints before declaring them current.

At peak, 12 workers provide 1,200 attempts/s under the stated benchmark assumption. Losing two workers leaves 1,000/s, only 44/s spare. Losing three leaves 900/s, below arrivals. This illustrates why a nominally redundant worker fleet still needs capacity planning for correlated failures.


## 11 — Trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Transactional outbox | Durable handoff | Relay lag and cleanup |
| At-least-once broker | Recoverable delivery | Deduplication required |
| Separate channel pools | Failure isolation | More operational complexity |
| Versioned templates | Reproducible decisions | Version retention |
| Minimal previews | Better privacy | Less detail without sign-in |
| Quorum authority | Consistent job state | Higher write latency |
| Async inbox projection | Read scalability | Visible staleness |

Choose strong consistency for event identity, job state and destination revocation checks. Eventual consistency is acceptable for inbox search and analytics if freshness is disclosed. Avoid claiming that a globally ordered broker is necessary: ordering within an aggregate is sufficient for most state transitions.

A generic notification service can share delivery infrastructure with financial notifications, but financial policy and evidence should remain explicit boundaries. This prevents a marketing template change or bulk campaign from silently altering critical financial delivery behavior. The design favors correctness and privacy over maximum delivery speed when evidence is uncertain.


## 12 — Cost

Illustrative monthly infrastructure estimate, using fictional unit prices rather than vendor quotations.

| Item | Calculation | Monthly USD |
|---|---|---:|
| API and planner compute | 8 × 70 | 560 |
| Dispatch workers | 12 × 60 | 720 |
| Database compute | 3 × 180 | 540 |
| Broker compute | 3 × 100 | 300 |
| Job storage | 1080 GB × 0.10 | 108 |
| Event storage | 105 GB × 0.10 | 10.50 |
| Monitoring allowance | fixed | 200 |
| Total partial infrastructure | sum | 2438.50 |

Channel provider fees, network egress, backups, indexes, security services, support and taxes are excluded. With 450 million logical jobs in a 30-day month, even small per-message provider charges may dominate compute. A real budget requires channel mix, regional rates and contract terms. Do not interpret this partial estimate as a production quote.

Cost optimization should prioritize reducing unnecessary messages through correct policy and deduplication, not suppressing required notices. Batch nonurgent projection work when appropriate, retain only necessary metadata, and archive according to reviewed retention policy. Measure cost per logical notification separately from cost per provider attempt.


## 13 — Security

Authenticate financial event producers and restrict each source to permitted event types and tenants. Authorize recipient resolution against the authoritative subject relationship. Use encrypted transport and storage, managed secrets, restricted service identities and audited access to destination data. Do not place credentials or raw financial payloads in logs, queues or templates.

Use generic previews that direct customers to their authenticated inbox for sensitive details. Avoid embedding reusable authentication secrets or asking recipients to disclose credentials. Template changes require review, versioning and tests for unsafe substitutions. Localized content should preserve meaning and accessibility.

Provider callbacks require authenticity checks, replay protection and schema validation. Treat callback payloads as untrusted evidence, not instructions. Restrict support tooling to necessary fields and record privileged access. Retention and deletion policies must balance privacy obligations with required audit evidence; no universal retention period is asserted here.

Threat modeling should consider unauthorized recipient changes, cross-tenant reads, forged events, compromised templates, excessive data retention and denial of service. Test these controls using synthetic identities and records. A production implementation would require independent security and regulatory review.


## 14 — Observability

Measure intake rate, duplicate rate, policy suppression counts, planning lag, oldest eligible job age, dispatch latency, provider acceptance rate, delivery evidence rate, unknown attempt age, callback rejection rate and reconciliation backlog. Break down metrics by channel and reviewed priority class, not by personal identifiers.

Define the critical dispatch SLI as eligible critical jobs with first submission attempted within five seconds divided by all eligible critical jobs in the observation window. Include overdue jobs that have not yet been attempted, avoiding survivorship bias. Track provider delivery separately because the service does not control devices or external networks.

Trace event ID, notification ID, job ID and attempt ID across services with redacted logs. Alert on sustained queue age, increasing unknown outcomes, missing source checkpoints and quorum loss. An incident runbook should identify affected channels, preserve evidence, pause unsafe replay and communicate uncertainty accurately.

After recovery, reconcile source event counts with planned or suppressed decisions and compare committed jobs with terminal or unresolved outcomes. A dashboard that shows only successful sends cannot reveal lost events.


## 15 — Simulation

Use a deterministic classroom simulation with synthetic events and no network connections. The controls and scenarios are specified in `simulation-spec.md`. Model arrivals, job fan-out, delivery attempts, worker capacity, provider capacity and outages. Keep a separate logical job counter and attempt counter so duplicate deliveries cannot inflate the number of customer notifications.

At each one-second tick, add offered attempts to the queue and process up to the effective capacity. During an outage capacity is zero. Track queue age and unknown outcomes separately. A duplicate event must leave the logical notification count unchanged. A duplicate callback must leave the final state unchanged.

The simulator should explain why queue recovery requires capacity greater than arrivals. It should also distinguish provider acceptance from delivery and demonstrate that a revoked destination prevents a new submission but cannot recall a message already accepted. All controls operate on fictional data; no real provider integration is part of the exercise.


## 16 — Design Challenge

Design a service that ingests 579 events/s at peak and supports 956 delivery attempts/s. A provider becomes unavailable for 30 seconds while another channel remains healthy. Explain how to preserve critical notification capacity, prevent duplicate logical jobs and recover the affected queue.

Deliver an architecture diagram, schema with uniqueness constraints, state transition table, capacity calculation, failure recovery sequence and privacy policy summary. Explain what happens when a destination changes during dispatch and when a provider times out after accepting a message. Distinguish source-of-truth financial state from notification evidence.

Acceptance criteria: repeated events produce one logical notification per purpose and recipient; unknown outcomes are not treated as definitive failures; queue recovery arithmetic is correct; critical and ordinary traffic have explicit isolation; and customer-facing content avoids sensitive previews. Explain at least two alternatives and their trade-offs.


## 17 — AI Interview

| Question | Expected discussion |
|---|---|
| 1. Why not send directly from the ledger transaction? | External calls cannot share local atomicity; use outbox |
| 2. What is the deduplication key? | Source event plus recipient and purpose; channel job uniqueness |
| 3. What does provider acceptance mean? | Submission acknowledged, not device delivery |
| 4. How handle a timeout? | Unknown state and reconciliation |
| 5. How handle preference changes? | Versioned policy and current eligibility check |
| 6. Why separate worker pools? | Channel isolation and capacity control |
| 7. How recover missing events? | Source checkpoints and durable replay |
| 8. What is the partition key? | Aggregate ownership and ordering |
| 9. How handle regional failover? | Quorum, fencing and unresolved attempt review |
| 10. How protect previews? | Minimal content and authenticated inbox |
| 11. How measure latency? | Eligible job to first attempt, separate delivery SLI |
| 12. How calculate recovery time? | Backlog divided by positive spare capacity |

Interviewers should ask candidates to justify assumptions rather than memorize the proposed topology. A strong answer identifies the limits of external exactly-once delivery and explains how to make uncertainty observable.


## 18 — Architecture Score

| Dimension | Weight |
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

Score each dimension from 0 to 4: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(score / 4 × weight). A candidate should not receive full reliability credit for asserting exactly-once external delivery without explaining provider limitations. Full security credit requires recipient authorization and privacy-preserving content, not encryption alone. No score is assigned to this reference design without independent review.

See `references.md` for suggested public technical reading.
