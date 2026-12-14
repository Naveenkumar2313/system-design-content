# CS-113 — Design Refund System

> **Content status:** Educational reference design. This document proposes a generic refund orchestration service using fictional payments and simulated partners; it does not describe any vendor's private production architecture. All workload and pricing figures are illustrative.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 113 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-113 |
| System name | Refund System |
| Real-world reference | Generic payment processor refund service |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 113 |
| Difficulty | Advanced (proposed) |
| Short description | Safely orchestrate full and partial refunds against captured payments. |
| Primary users | Merchant operators, customers, finance and support teams |
| Key concepts | Reservations, idempotency, state machines, reconciliation, outbox, fencing |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

Single-currency captured payments, original funding instrument refunds, simulated external partners and integer minor currency units. No real money movement, credentials or provider integration is required. Authorization voids, chargebacks and merchant settlement are distinct workflows. Refund policy and legal timelines vary by jurisdiction and provider; this design does not assert universal rules.

---

## 01 — Story

A fictional merchant sells an item for 10,000 minor units. The customer returns part of the order and the merchant requests a refund of 3,000. A second return may arrive before the first refund is complete. The service must prevent the sum of successful and unresolved refunds from exceeding the captured amount, even when several operators act concurrently.

A refund is a new financial operation linked to a previous capture. It is not deletion of the original payment. The original capture remains visible in history and a successful refund produces a separate accounting event. The customer may see a pending refund before their funding institution displays the credit; these are different observations.

Actors include a merchant operator who initiates a request, a customer who views its progress, a payment partner that executes the simulated refund, a finance reviewer who resolves discrepancies and an accounting service that records financial effects. Support staff can inspect evidence but cannot arbitrarily mark an uncertain refund successful.

The central teaching problem is uncertainty: a partner may accept a refund but the response may be lost. A timeout does not prove failure. Keeping the amount reserved protects the remaining refundable balance while recovery obtains authoritative evidence. This sacrifices some availability for correctness. The design distinguishes request acceptance, partner confirmation, ledger posting and customer-visible credit.

## 02 — Requirements

### Functional requirements

| ID | Requirement |
|---|---|
| FR1 | Create a refund against an eligible captured payment. |
| FR2 | Support full and partial refunds in the original currency. |
| FR3 | Atomically reserve refundable capacity. |
| FR4 | Deduplicate requests using merchant-scoped idempotency keys. |
| FR5 | Execute simulated partner operations asynchronously. |
| FR6 | Expose refund status and history with tenant authorization. |
| FR7 | Process authenticated partner outcome events. |
| FR8 | Record confirmed financial effects using a stable ledger event ID. |
| FR9 | Reconcile partner reports and unresolved operations. |
| FR10 | Provide audited exception review and notifications. |

### Non-functional requirements

| ID | Proposed target |
|---|---|
| NFR1 | Zero accepted over-refunds within the modeled authority. |
| NFR2 | Zero duplicate economic effects for the same operation ID. |
| NFR3 | Local acceptance p95 below 200 ms at modeled peak. |
| NFR4 | Status reads p95 below 150 ms. |
| NFR5 | 99.95% monthly API availability target, not partner completion guarantee. |
| NFR6 | RPO zero for acknowledged commits under modeled quorum failures. |
| NFR7 | Recover authority within five minutes when quorum is available. |
| NFR8 | Auditable state transitions and tenant-isolated access. |

Acceptance latency measures the local durable reservation, not completion at an external institution. A pending operation may remain unresolved beyond the service's target when a partner is unavailable. Availability measurements should include rejected requests caused by authority loss rather than hiding them. Correctness targets are invariants, not percentile objectives.

## 03 — Scale

Assume 2 million refund requests per day, 10 million status reads and 4 million asynchronous jobs (execution, outcome and reporting combined). Peak multiplier is five. Use decimal storage units and round provisioned rates upward.

| Metric | Calculation | Result |
|---|---|---:|
| Peak refund requests | 2,000,000 / 86,400 × 5 | 116/s |
| Peak status reads | 10,000,000 / 86,400 × 5 | 579/s |
| Peak jobs | 4,000,000 / 86,400 × 5 | 232/s |
| Attempts with 10% overhead | ceil(232 × 1.1) | 256/s |
| Worker capacity | 4 × 100 | 400/s |
| Spare capacity | 400 − 256 | 144/s |
| Daily refund metadata | 2M × 2 KB | 4 GB |
| 30-day replicated metadata | 4 × 30 × 3 | 360 GB |
| Seven-day replicated jobs | 4M × 1 KB × 7 × 3 | 84 GB |
| Daily status response bytes | 10M × 2 KB | 20 GB |

A 30-second worker outage at peak accumulates 7,680 attempts. With traffic continuing, ideal recovery is ceil(7680 / 144) = 54 seconds. This fluid approximation ignores uneven partition load, partner rate limits and retry delays. The simulation should expose those assumptions instead of treating recovery as a guaranteed SLA.

Storage excludes indexes, backups, original payment records and long-term evidence retention. The refund rate is a synthetic workload, not an estimate of actual merchant return behavior. Size the payment authority using lock duration and transaction latency measurements, not just the average request rate. A single heavily refunded payment can create contention even when total throughput is modest.

## 04 — Naive Architecture

![V1](architecture.png)

A single application receives a request, reads the captured amount, writes a refund row and calls a simulated partner. A relational database stores payment counters and refund history. This is a useful starting point because one database transaction can enforce the local reservation invariant.

The incorrect version performs a read followed by an independent write: two requests each observe 7,000 remaining and both reserve 5,000. The correct prototype locks the payment row, validates the remaining amount and inserts the refund and reservation in one transaction. Network calls must occur after commit, not while the lock is held.

A synchronous partner call is still fragile: if the process crashes after local commit but before sending, the refund may never be executed. If the partner accepts and the process crashes before recording the result, a retry may duplicate the external effect. These limitations motivate durable execution jobs and stable operation identifiers.

## 05 — Problems

| Problem | Consequence | Required mitigation |
|---|---|---|
| Concurrent partial refunds | Over-refund | Atomic reservation under payment authority |
| Duplicate API request | Repeated refund | Unique scoped key and payload comparison |
| Lost partner response | Unknown outcome | Keep reservation; query authoritative status |
| Crash after local commit | Missing execution | Transactional outbox |
| Duplicate outcome event | Duplicate accounting | Stable event identity and guarded transition |
| Late conflicting outcome | Incorrect terminal state | Quarantine and reconcile |
| Partner outage | Queue growth | Bounded retries, backpressure and isolation |
| Stale read replica | Misleading capacity | Authoritative eligibility checks |
| Regional split brain | Conflicting reservations | Quorum and fenced writes |

A failed notification does not imply a failed refund. Likewise, a successful HTTP response from an intermediary may mean only that a request was accepted. The adapter must map partner-specific semantics to a documented internal state, preserving raw evidence for later review. Never release a reservation solely because a retry budget is exhausted.

## 06 — Architecture Evolution

### V1 — Local transactional authority

![V1](architecture.png)

The application and database enforce the refund cap. This stage demonstrates local atomicity but lacks reliable background execution.

### V2 — Replicated API

![V2](architecture-v2.png)

A load balancer distributes stateless requests. All mutations reach the same authoritative payment partition. Read replicas serve history with a freshness indicator; they never authorize refunds. Idempotency is persisted centrally rather than in process memory.

### V3 — Durable execution

![V3](architecture-v3.png)

The reservation and execution outbox record commit together. A relay publishes jobs at least once. Workers use the same stable partner operation ID for retries, and a recovery scanner finds unresolved work. The broker is not the financial source of truth.

### V4 — Specialized refund service

![V4](architecture-evolved.png)

Separate partner adapters, outcome ingestion, reconciliation and ledger integration from the reservation authority. Confirmed success atomically converts reserved amount into refunded amount and creates a ledger outbox event. The ledger consumes this event idempotently; the refund exposes accounting status separately until the posting receipt arrives. Exceptions retain evidence and require authorized review.

### V5 — Regional resilience

![V5](architecture-global.png)

Each payment partition has one logical write leader backed by a consensus quorum. Regional API replicas route writes to that leader. A replacement leader obtains a higher epoch, and storage rejects stale epochs. Workers may replay jobs after failover, so partner idempotency remains essential. If quorum is unavailable, refuse new reservations rather than accepting conflicting writes. Read-only history can remain available with explicit staleness.

## 07 — Components

| Component | Responsibility |
|---|---|
| API/load balancer | Authentication, routing, validation and rate limits |
| Refund authority | Eligibility, reservation, state transition and idempotency |
| Payment database | Captured, reserved and refunded counters |
| Outbox relay/broker | Durable at-least-once job delivery |
| Partner adapter | Simulated execution and status mapping |
| Outcome consumer | Validate evidence and apply guarded transitions |
| Reconciliation | Compare independent reports and identify exceptions |
| Ledger service | Idempotent balanced journal posting |
| Review console | Audited investigation and approval |
| Notification worker | Customer and merchant updates |

### Data model

`payment(tenant_id, payment_id, currency, captured_minor, reserved_minor, refunded_minor, version)` has a composite primary key. `refund(tenant_id, refund_id, payment_id, amount_minor, state, partner_operation_id, version, accounting_state)` stores the operation. `idempotency(tenant_id, key, request_hash, refund_id)` has a unique tenant/key constraint. `outbox(event_id, aggregate_id, version, type, payload)` stores durable events. `evidence(source, source_event_id, digest, received_at, refund_id)` preserves outcome provenance. `exception(case_id, refund_id, reason, state, reviewer)` tracks investigations.

Use integer minor units and checked arithmetic. Enforce nonnegative counters and reserved + refunded <= captured. All modifications to captured capacity, including any competing adjustment workflow, must share the same authority or be excluded from this model. The refund and payment rows reside in the same partition. A ledger journal is a separate authoritative record, not a mutable refund status field.

### API contracts

| Endpoint | Semantics |
|---|---|
| POST /payments/{id}/refunds | Accept synthetic amount and idempotency key; return 202 and refund ID after durable reservation |
| GET /refunds/{id} | Return state, amount, currency, accounting status and version |
| GET /payments/{id}/refunds | Cursor-paginated authorized history |
| POST /internal/outcomes | Authenticated simulated partner evidence ingestion |

A reused key with identical canonical request returns the original operation. A changed amount or payment ID returns conflict. An amount exceeding available capacity returns a business rejection without mutation. A new key does not bypass the cap. A request whose response was lost can be retried with the original key. Keys are retained for the modeled retry and audit horizon; archival must preserve uniqueness or reject expired replay explicitly.

## 08 — Data Flow

See [data-flow.md](data-flow.md) for sequence diagrams.

1. Authenticate tenant and validate positive amount and currency.
2. Begin transaction, claim scoped idempotency key and lock payment row.
3. Compute available = captured − refunded − reserved. Reject if insufficient.
4. Insert refund in RESERVED state, increment reserved and insert execution outbox record; commit.
5. Worker submits simulated operation with stable partner ID. On ambiguous response mark PENDING_UNKNOWN, retaining reservation.
6. Confirmed success under the payment lock decrements reserved, increments refunded, marks SUCCEEDED and inserts ledger event.
7. Definitive non-execution decrements reserved and marks FAILED. Conflicting evidence enters review without releasing funds.
8. Ledger consumes stable event ID, posts balanced journal and returns receipt. Notifications are asynchronous.

### Worked example

A captured payment of 10,000 has no previous refunds. Request A reserves 3,000; available becomes 7,000. Request B reserves 5,000; available becomes 2,000. Request C for 3,000 is rejected. A succeeds: reserved becomes 5,000, refunded becomes 3,000, available remains 2,000. B times out: no counter changes. Definitive failure of B releases 5,000 and available becomes 7,000.

For a simplified merchant liability model, a confirmed refund of 3,000 debits merchant payable and credits refund clearing payable by 3,000. When the simulated partner settles the refund, debit refund clearing payable and credit cash by 3,000. This assumes sufficient merchant payable and excludes fee reversal, taxes and chargebacks. Other funding models require different accounts. Each journal balances independently; the original capture is preserved.

### State machine

RESERVED → SUBMITTED → SUCCEEDED or FAILED; SUBMITTED → PENDING_UNKNOWN → SUCCEEDED or FAILED. A worker may recover RESERVED or SUBMITTED after a crash. Terminal transitions require authoritative evidence and are idempotent. REVIEW is an exception flag, not a reason to erase the underlying state. Accounting status is PENDING or POSTED for successful refunds. A customer-visible credit timestamp, if available, is a separate observation.

## 09 — Failure Scenarios

| Failure | Recovery and invariant |
|---|---|
| Crash before reservation commit | Rollback; no refund or outbox record |
| Lost acceptance response | Retry same key; return existing refund |
| Relay publishes twice | Worker deduplicates or uses stable partner ID |
| Partner timeout | Retain reservation; status lookup and reconciliation |
| Partner lacks idempotency/status | Do not blindly retry uncertain operation; review |
| Duplicate success | Guarded transition; no second counter update |
| Ledger unavailable | Keep success and accounting pending; replay event |
| Conflicting terminal evidence | Preserve history; investigate with finance |
| Quorum loss | Stop mutations; recover fenced authority |
| Poison event | Quarantine, alert and retain evidence |

Recovery scans use durable state and bounded leases. A lease expiry permits another worker to inspect the operation, not to invent a new partner ID. A partner's definitive failure must establish non-execution under its contract. If the evidence is incomplete, the refund remains pending. Reconciliation compares amounts, currency, identifiers and status, not merely matching totals.

An operator cannot simply edit counters to resolve a discrepancy. A confirmed unexpected external effect requires a controlled incident workflow and appropriate accounting correction. If the model's assumptions are violated, suspend affected payment capacity until the authoritative records are reconciled.

## 10 — Scaling

Partition by tenant and payment ID so all refunds against one capture serialize locally. Route using a versioned partition map. During migration, fence the old owner before activating the new owner; copying rows alone is insufficient. Independent payments can execute in parallel.

Use separate queues or fair scheduling for partner adapters. A slow partner must not exhaust every worker. Bound in-flight requests, respect simulated partner capacity and apply jittered backoff. Queue age is a better signal than depth alone when job durations differ. Scale workers from measured throughput and lag, with a maximum derived from downstream capacity.

A hot payment remains inherently serialized for reservation changes. Keep transactions short, avoid network calls inside locks and reject excessive requests before acquiring the lock. Read history from indexed projections; use keyset pagination on creation time and refund ID. For an authoritative remaining amount, read the primary authority. Cache immutable history only with tenant-scoped keys.

At peak 116 reservation requests per second, a hypothetical 10 ms lock duration would permit about 100 sequential operations per second on one payment, ignoring overhead. This illustrates why global capacity cannot remove a single-key bottleneck. Benchmark realistic skew and failover, and measure lock wait distributions before selecting shard counts.

## 11 — Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Reserve before execution | Prevent over-refunds | Pending amounts reduce availability |
| Strong payment authority | Consistent cap | Cross-region latency and quorum dependency |
| Async partner execution | Fast durable acceptance | Pending states and operational complexity |
| At-least-once delivery | Recoverable jobs | Deduplication required |
| Separate ledger | Clear accounting ownership | Temporary accounting lag |
| Immutable evidence | Auditability | Storage and retention cost |

A saga can coordinate independent services but cannot replace the atomic reservation invariant. A compensating action is not guaranteed to reverse an external refund. Prefer a durable pending state over optimistic release when outcomes are uncertain. A single database is simpler at small scale; partitioning is justified by measured load, not by fashion. Strong consistency is needed for capacity, while history and notifications tolerate eventual consistency with clear freshness semantics.

## 12 — Cost

Illustrative monthly partial infrastructure model, not a provider quote:

| Item | Assumption | Monthly USD |
|---|---|---:|
| API replicas | 4 × 120 | 480 |
| Database nodes | 3 × 350 | 1050 |
| Workers | 4 × 100 | 400 |
| Broker | 3 × 100 | 300 |
| Metadata storage | 360 GB × 0.10 | 36 |
| Event storage | 84 GB × 0.10 | 8.40 |
| Response transfer | 600 GB × 0.05 | 30 |
| Observability | allowance | 200 |
| Total | | 2504.40 |

This excludes partner fees, personnel, taxes, backup storage, additional regions, ledger infrastructure and compliance costs. Retention policies affect storage more than request throughput in a mature system. Archive evidence according to applicable policy, preserving integrity and retrieval ability. Reduce unnecessary status polling with notifications, but do not trade away durable financial records to reduce cost. Load testing and measured resource utilization are prerequisites for a real budget.

## 13 — Security

Authenticate every request and authorize the merchant's ownership of the captured payment. Separate refund initiation, exceptional approval and accounting correction roles. Use least privilege for service identities, encrypted transport and storage, and managed secret rotation. The educational simulation contains no actual card numbers, bank credentials or real provider connections.

Validate partner evidence using the adapter's authenticated channel and documented signature semantics; deduplicate source event IDs and reject mismatched tenant, amount, currency or operation identity. Preserve a digest and provenance of evidence without exposing sensitive payloads in logs. Rate-limit by tenant and payment, and alert on unusual refund patterns for human review.

Audit records include actor, reason, prior and new state, timestamp and correlation ID. Restrict access to audit exports and apply retention controls. A balanced ledger is not proof of authorization: access checks and evidence validation remain necessary. Regulatory and PCI obligations depend on actual deployment scope and require specialist assessment.

## 14 — Observability

| Metric | Purpose |
|---|---|
| Reservation latency p95/p99 | Detect lock contention |
| Refund acceptance/rejection rate | Understand capacity and policy outcomes |
| Pending age by partner | Identify uncertain operations |
| Queue oldest age and depth | Detect processing delay |
| Partner timeout and retry rate | Isolate external failures |
| Ledger posting lag | Detect accounting backlog |
| Reconciliation exception count/age | Track unresolved financial discrepancies |
| Invariant violations | Critical correctness alert |
| Leader epoch and quorum health | Detect authority loss |

Trace requests using refund ID and correlation ID, not sensitive payment data. Distinguish local acceptance latency from partner completion latency. An invariant violation should stop affected writes and trigger incident review, not merely generate a dashboard warning. Test alerts by injecting synthetic failures and verify that recovery restores both state and financial evidence. Define runbooks for unknown outcomes, ledger backlog and regional failover.

## 15 — Simulation

See [simulation-spec.md](simulation-spec.md). The simulation uses fictional balances and a deterministic event queue. Learners change arrival rate, worker capacity, outage duration and partner outcomes, then observe available capacity, pending amounts, successful refunds and queue recovery. The central invariant is reserved + refunded <= captured. Duplicate requests and duplicate outcomes must not change the counters twice. The queue model is separate from financial state, so processing attempts never directly imply financial success. The simulator should display the operation timeline and explain why an uncertain outcome retains capacity.

## 16 — Design Challenge

Design a refund service for the workload in section 03. Begin with a single database and evolve toward regional resilience. Demonstrate two concurrent partial refunds, a lost acceptance response, a partner timeout and a ledger outage. Specify the authority for each state and the evidence required for terminal transitions. Calculate queue recovery after a 30-second outage and explain how a partner rate limit changes the result. Provide an API contract, data model, failure table and architecture diagram. A successful submission must preserve the refund cap, avoid duplicate economic effects and distinguish partner confirmation from accounting completion. Discuss what changes when chargebacks share captured capacity; do not assume that a separate service can safely mutate the same cap without coordination.

## 17 — AI Interview

| Question | Expected reasoning |
|---|---|
| 1. Why is a refund not deletion? | Original capture remains; separate financial event. |
| 2. How prevent concurrent over-refunds? | Atomic reservation under one payment authority. |
| 3. What happens on timeout? | Keep reservation and recover evidence. |
| 4. What does idempotency protect? | Same operation, same payload, stable result. |
| 5. Why use an outbox? | Atomic local state and durable work intent. |
| 6. Can broker delivery be exactly once economically? | Not alone; external and ledger deduplication. |
| 7. How handle ledger outage? | Success remains; accounting event replayed. |
| 8. Why not use replica for eligibility? | Stale counters may permit overspending. |
| 9. How scale a hot payment? | Short serialized mutations; independent keys parallel. |
| 10. What does fencing prevent? | Stale authority accepting conflicting writes. |
| 11. How reconcile unknown outcomes? | Match authoritative evidence and preserve exceptions. |
| 12. What changes with chargebacks? | Shared capacity policy and coordinated authority. |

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

Score each criterion from 0 to 4: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(score / 4 × weight). A design allowing over-refunds or blind retries after uncertain external execution requires correction regardless of aggregate score. Evaluate the actual design and evidence rather than assigning an automatic perfect score.
