# CS-110 — Design Transaction Processing System

> **Content status:** Educational reference design. This document proposes a generic transaction execution service using synthetic records; it does not describe any vendor's private production architecture. All workload and cost values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 110 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-110 |
| System name | Transaction Processing System |
| Real-world reference | Generic distributed OLTP infrastructure |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 110 |
| Difficulty | Advanced (proposed) |
| Short description | Execute bounded atomic mutations across transactional records with durable outcomes and recoverable coordination. |
| Primary users | Application services, platform engineers, operators |
| Key concepts | ACID, serializability, WAL, consensus, two-phase commit, idempotency |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

The service executes predefined operations over fictional inventory and quota records. It is not a real payment gateway, banking interface or arbitrary SQL execution service. One logical database owns each record; distributed atomic operations span at most four shards. External side effects are outside the atomic boundary. The design prioritizes correctness over availability during loss of quorum.

## 01 — Story

A reservation application must decrement an available quota and create a reservation together. If the service crashes after decrementing the quota but before creating the reservation, a naive implementation loses capacity. If a response disappears after both writes commit, a client retry can consume quota twice. A transaction service addresses both problems by making the outcome durable and associating each logical request with one identity.

Consider a synthetic record A with 100 units and record B with 20 units. A move of 30 units should produce A=70 and B=50. A second concurrent request to move 80 units from A cannot also succeed if the first request commits first. The sum remains 120; neither record may become negative. The example is deliberately independent of real money. The same infrastructure can support inventory, booking and accounting applications, although their business rules remain separate.

The caller needs a definitive committed or aborted result, or an explicit pending result when the outcome is uncertain. A timeout is not proof of abort. The system must preserve that distinction throughout retries, monitoring and recovery.


## 02 — Requirements

| ID | Functional requirement |
|---|---|
| FR1 | Submit a predefined transaction with a tenant-scoped operation ID. |
| FR2 | Validate record ownership, operation type and bounded input. |
| FR3 | Execute single-shard mutations atomically. |
| FR4 | Coordinate atomic transactions spanning up to four shards. |
| FR5 | Enforce serializable isolation for supported mutations. |
| FR6 | Return the durable outcome for repeated identical requests. |
| FR7 | Reject reuse of an operation ID with a different payload. |
| FR8 | Expose authorized transaction status and committed versions. |
| FR9 | Recover prepared transactions using durable decisions. |
| FR10 | Publish committed events through a transactional outbox. |

| ID | Non-functional requirement / proposed target |
|---|---|
| NFR1 | 99.95% monthly submission availability under normal quorum conditions. |
| NFR2 | Single-shard p95 latency under 100 ms in-region. |
| NFR3 | Cross-shard p95 latency under 300 ms in-region. |
| NFR4 | No partial committed outcomes for supported atomic operations. |
| NFR5 | No acknowledged commit loss within the configured quorum failure model. |
| NFR6 | Sustain 580 logical requests/s at modeled peak. |
| NFR7 | Tenant isolation and encrypted transport/storage. |
| NFR8 | Recover ordinary worker outages within five minutes at baseline load. |

Latency targets exclude unresolved transactions and must be measured separately from pending age. Availability counts valid submissions that receive a definitive result within the service deadline; returning pending is not automatically a successful availability observation. Correctness invariants are not percentile targets.


## 03 — Scale

Assume 10 million logical transactions per day, 90% single-shard and 10% cross-shard, with an average of two participants for cross-shard requests. Peak multiplier is five. Average transaction rate is 10,000,000 / 86,400 = 115.74/s; peak is rounded upward to 579/s, provisioned at 580/s. At that planning rate, 522 single-shard and 58 cross-shard requests arrive per second. Participant workload is 522 + 2 × 58 = 638 participant executions/s. This is not a count of database writes: prepare, decision, indexes and replication add work.

Assume one committed event per logical transaction for conservative sizing and 10% delivery retry overhead. Event attempt rate is 638/s. Four workers at 200 attempts/s provide 800/s, leaving 162/s spare. A 30-second complete worker outage accumulates 19,140 attempts; ideal recovery is ceil(19,140/162) = 119 seconds after service resumes. Retries are modeled as equivalent work, not necessarily distinct messages.

At 1.5 KB per transaction including outcome and logical mutation metadata, raw storage is 15 GB/day, 450 GB per 30 days and 1.35 TB with three replicas. At 0.5 KB per event, seven days of replicated event retention uses 105 GB. These estimates exclude indexes, WAL amplification, backups and compression. Measure those separately before procurement.

Assume 20 million status reads/day at 2 KB each: 40 GB/day response payload and 1,158 peak reads/s. A status lookup requiring a definitive outcome reads the authority; historical analytics may use a lagging projection. Capacity tests must include contention, not just uniform keys.


## 04 — Naive Architecture

![V1](architecture.png)

A single application and relational database are a useful starting point. The application validates the operation, starts a serializable database transaction, checks the operation identity, reads records, applies constraints, stores the outcome and commits. All changes and the outbox row share one transaction. The application acknowledges only after commit.

For a single database this is simpler than building a separate coordinator. Database WAL and crash recovery already provide durable atomicity. A unique tenant and operation ID prevents duplicate logical effects. If the application loses its connection during commit, it queries the durable outcome instead of assuming failure. The first version can use one database for all synthetic records and a bounded connection pool.

The limitation is capacity and fault domain, not an inherent lack of ACID. Do not replace a correct local transaction with distributed coordination merely to make the architecture look sophisticated.


## 05 — Problems

| Problem | Consequence | Required response |
|---|---|---|
| Lost commit response | Caller cannot infer outcome | Stable operation ID and status lookup |
| Concurrent writes | Lost updates or invariant violation | Serializable isolation and constraints |
| Hot record | Lock waits and tail latency | Bounded admission and short transactions |
| Cross-shard operation | Partial state if independent commits | Durable atomic commit protocol |
| Coordinator crash | Prepared participants remain blocked | Recover decision from replicated authority |
| Duplicate event | Repeated downstream effect | Consumer deduplication |
| Replica lag | Stale status | Authority reads for definitive outcomes |
| Network partition | Competing leaders | Quorum and fencing |

Snapshot isolation alone can permit write skew when two transactions read the same invariant but update different records. For example, two workers may each see that another worker is on duty and independently mark themselves off duty. A serializable transaction or explicit invariant lock is necessary. Testing only write conflicts on one row misses this anomaly.

Deadlocks can occur when transactions acquire resources in different orders. Consistent ordering reduces the risk but does not eliminate every dependency. The database must detect or time out conflicts and abort a victim before prepare; prepared participants cannot independently abort merely because a timer expires.


## 06 — Architecture Evolution

### V2 — Replicated API
![V2](architecture-v2.png)

Stateless API replicas sit behind a load balancer. A replicated database retains a single logical write authority. Connection pools bound concurrency. Read replicas serve historical queries with explicit freshness metadata; operation status and invariant checks use the authority. Replication is not a substitute for isolation.

### V3 — Durable events
![V3](architecture-v3.png)

A transactional outbox stores event intent alongside committed state. A relay publishes events to a durable broker. Consumers deduplicate by event ID and update their projections atomically with their processed-event marker. A relay crash after publish but before marking delivery may produce a duplicate; it must not produce a second transaction.

### V4 — Sharded execution
![V4](architecture-evolved.png)

A replicated coordinator records transaction identity, participant list and decision. Participants execute under serializable concurrency control and durably prepare before voting yes. A commit decision is written only after every participant votes yes. An abort decision is durable before participants release prepared resources. Each participant applies the same decision idempotently. A committed result is exposed after all participants acknowledge application; conflicting readers wait behind prepared locks rather than observing a partial operation. Cross-shard snapshot reads require their own coordinated read protocol and are not offered by independent replica queries.

### V5 — Regional resilience
![V5](architecture-global.png)

Each coordinator and shard is a consensus group with one elected leader. The example uses three voting replicas in distinct failure domains; majority is two. A minority cannot decide or post. Leadership terms fence stale writers at the storage layer. A regional outage may increase latency or stop writes if quorum is unavailable. This design does not claim availability during arbitrary partitions.


## 07 — Components

| Component | Responsibility |
|---|---|
| API gateway / load balancer | Authentication, routing, admission |
| Transaction API | Canonical validation and operation identity |
| Coordinator | Durable participant set and final decision |
| Shard executor | Serializable reads, writes and prepared state |
| Replicated storage | WAL, consensus and durable records |
| Recovery worker | Resolve pending outcomes from authority |
| Outbox relay | Publish committed transaction events |
| Broker | Durable asynchronous delivery |
| Projection worker | Idempotent reporting updates |
| Observability | Metrics, traces and invariant alarms |

### Data model

| Entity | Key and fields |
|---|---|
| Operation | tenant_id, operation_id; payload_hash, tx_id, status |
| Transaction | tx_id; participants, decision, term, created_at |
| Record | tenant_id, record_id; value, version |
| Participant | tx_id, shard_id; prepare_state, write_intent, decision |
| Outbox | event_id; tx_id, payload, publication_state |
| Consumer receipt | consumer_id, event_id; processed_at |

The operation identity is unique within a tenant. Canonical payload hashing includes operation type, record IDs, amounts and relevant preconditions. A changed request with the same ID is a conflict, not a new transaction. The operation mapping is retained for the supported retry horizon; older requests are rejected or resolved from an archive, never silently reexecuted. Record values use bounded integers and checked arithmetic. The participant set is immutable once preparation begins.

### API contract

`POST /v1/transactions` accepts operation_id, operation_type, record IDs and quantity. A committed response contains tx_id and status; a pending response contains tx_id and a status URL. Invalid input returns a validation error; mismatched operation identity returns conflict. `GET /v1/transactions/{tx_id}` returns an authorized durable status. The service does not expose arbitrary SQL or real payment credentials.

A coordinator record can transition from ACTIVE to PREPARING to COMMIT_DECIDED or ABORT_DECIDED, then to COMMITTED or ABORTED after participant acknowledgments. Decisions are immutable. A participant may be INIT, PREPARED, COMMITTED or ABORTED. The recovery worker must distinguish a decision from its application.


## 08 — Data Flow

See [data-flow.md](data-flow.md) for sequence diagrams.

For a single-shard request the API routes to the owning shard, which atomically checks identity, locks or validates records, checks business constraints, writes records and outcome, and creates an outbox row. A successful response follows durable commit. A serialization failure may be retried with the same operation identity and bounded backoff, provided no commit decision exists.

For a cross-shard request the coordinator durably registers the request and participant set. Each participant prepares its local changes and holds conflicting locks. A yes vote means the participant can recover the prepared state after a crash. The coordinator records commit only after all yes votes; otherwise it records abort. Participants retrieve and apply the decision, acknowledge it, and the coordinator finalizes the outcome and outbox event atomically. No event is published merely because a participant prepared.

If the coordinator fails after deciding commit but before sending messages, recovery reads the decision and resends it. If a participant cannot contact the decision authority, it remains prepared. A timeout triggers investigation and recovery, not unilateral rollback. If a caller retries while the operation is pending, the API returns the same transaction identity.


## 09 — Failure Scenarios

| Failure | Recovery | Invariant |
|---|---|---|
| API crashes before durable registration | Retry same ID | No duplicate effect |
| Response lost after commit | Read stored outcome | One logical execution |
| Participant rejects validation | Durable abort decision | No partial commit |
| Coordinator crashes after prepare | Recover decision or decide abort if no decision exists and authority permits | No contradictory decisions |
| Coordinator crashes after commit decision | Replay commit | Commit cannot become abort |
| Participant crashes after yes vote | Restore prepared state from WAL | Vote remains durable |
| Broker unavailable | Retain outbox | Committed state remains authoritative |
| Consumer crashes after projection commit | Deduplicate replay | One projection effect |
| Minority partition | Reject writes | No split brain |

An operator must never manually release prepared locks without checking the authoritative decision. A recovery scanner uses bounded batches and prioritizes the oldest prepared transactions. If a participant is unavailable, report the affected transaction as pending application and alert on age. The system may reject new requests to a saturated shard to protect unrelated workloads.

Backups must include coordinator decisions and participant state at a recoverable consistent boundary. Restoring one shard to an arbitrary earlier point while leaving others at current state can violate atomicity. Disaster recovery requires coordinated restore, log replay and invariant validation before reopening writes.


## 10 — Scaling

Partition by tenant and record ownership so common operations remain local. A directory maps records to shards with versioned routing metadata. Moving a shard requires fencing old ownership, draining or transferring prepared transactions and validating the new replica group before enabling writes. Avoid migrating a record while an unresolved transaction owns its lock.

A hot tenant may require dedicated shards or finer record partitioning. A single heavily contended record cannot be scaled by simply adding API replicas; its updates must serialize. Admission limits and short critical sections reduce queueing. Where the business invariant permits, preallocated independent quota buckets can reduce contention, but allocation and rebalancing must preserve the total quota.

Load testing should vary cross-shard fraction, participant count, skew and transaction duration. At 580 requests/s and a 100 ms mean execution time, Little's law suggests roughly 58 concurrent requests in steady state, but prepared transactions during failures can increase this sharply. Bound connection pools and prepared-state capacity independently. Use backpressure rather than unbounded queues.

Reporting scales independently through projections. The authoritative transaction path must not depend on analytics availability.


## 11 — Trade-offs

| Choice | Benefit | Cost / limitation |
|---|---|---|
| Serializable isolation | Protects cross-record invariants | Retries and contention |
| Single-shard first | Simpler recovery and lower latency | Requires locality-aware partitioning |
| Two-phase commit | Atomic cross-shard outcome | Prepared locks may block during outages |
| Consensus per group | Durable decisions and fencing | Quorum latency and reduced partition availability |
| Transactional outbox | No lost event intent after commit | Duplicate delivery and storage overhead |
| Saga for external actions | Supports independent services | Compensation is not atomic rollback |

Consensus and two-phase commit solve different problems: consensus replicates a group's decision; atomic commit coordinates decisions across groups. Using consensus in the coordinator does not remove the need for durable participant votes. Conversely, two-phase commit alone does not guarantee coordinator availability.

A saga is appropriate for long-running external workflows where atomic database transactions cannot include external services. It is not a replacement for the strict atomic record move in this case study. Compensation may fail and needs explicit business handling.


## 12 — Cost

Illustrative monthly model, not vendor quotes. Assume 730 hours/month and decimal GB.

| Item | Calculation | Monthly USD |
|---|---|---:|
| API replicas | 6 × 730 × 0.08 | 350.40 |
| Coordinator replicas | 3 × 730 × 0.15 | 328.50 |
| Shard replicas | 12 × 730 × 0.20 | 1,752.00 |
| Projection workers | 4 × 730 × 0.08 | 233.60 |
| Journal storage | 1,350 × 0.12 | 162.00 |
| Broker storage | 105 × 0.10 | 10.50 |
| Response transfer | 1,200 × 0.05 | 60.00 |
| **Partial total** | | **2,897.00** |

This model excludes managed service premiums, load balancers, broker compute, backups, WAL, cross-region transfer, support and taxes. Four shards with three replicas each are a starting topology, not a measured throughput guarantee. Benchmark the storage engine with realistic conflict rates before sizing production. Cost per million logical requests is approximately 2,897 / 300 = $9.66 for this partial model. Optimize locality and retention before reducing redundancy required for correctness.


## 13 — Security

Authenticate service identities and authorize each operation against tenant and record ownership. Validate operation types, quantity bounds, participant limits and payload size. Use encrypted transport and storage, managed secrets and least-privilege database roles. Do not allow callers to submit arbitrary SQL. Restrict coordinator decisions to authenticated internal services and verify the current leadership term.

Audit administrative actions, schema changes, ownership transfers and recovery decisions. Separate operator and application roles; require reviewed procedures for exceptional recovery. Logs should contain correlation IDs and state transitions rather than secrets or sensitive payloads. Rate limits and tenant quotas protect shared capacity. Retention and deletion policies must distinguish operational metadata from legally required records; this educational design makes no compliance certification claim.

Threat modeling should include cross-tenant access, replay, malformed requests, stale leader writes and unauthorized recovery commands. Tests should verify rejection without mutation. Use synthetic records in all demonstrations.


## 14 — Observability

| Metric | Interpretation / proposed alert |
|---|---|
| Commit and abort rates | Break down by operation and reason |
| p95/p99 latency | Separate local and distributed paths |
| Oldest prepared age | Alert above 30 seconds; investigate authority |
| Decision application lag | Detect committed decisions not yet applied |
| Serialization retry rate | Investigate sustained contention |
| Lock wait duration | Identify hot records |
| Quorum health | Alert on loss of majority |
| Outbox backlog and age | Detect publication delay |
| Invariant violations | Any violation is critical |

Trace each operation across API, coordinator, participants and relay using tx_id. Avoid high-cardinality transaction IDs as metric labels. Measure pending age independently from successful latency. A synthetic canary moves units between test records and verifies conservation after commit. A reconciliation job compares coordinator decisions with participant terminal states and flags discrepancies without automatically inventing corrective writes.

Runbooks distinguish safe retry, unresolved prepare, quorum loss and projection lag. Operators should first identify the authoritative state, then restore connectivity or capacity, and finally verify invariants. Never infer financial or transactional correctness solely from a green HTTP dashboard.


## 15 — Simulation

See [simulation-spec.md](simulation-spec.md). The simulation models fictional quota records and deterministic event work, not real financial transfers. It separates durable decision state from participant application and reporting delivery.

Baseline 580 logical requests/s with 10% cross-shard traffic yields 638 participant executions/s. Event attempts are 638/s at 10% retry overhead. Four workers provide 800/s. Queue depth evolves as max(0, previous depth + arrivals − processed work). During a complete worker outage capacity is zero; after restoration the queue drains at 162/s under baseline assumptions.

The correctness panel shows A and B, operation identity, participant votes, decision, application acknowledgments and event count. A move of 30 from A=100 to B=20 must produce 70 and 50 exactly once. A crash after prepare leaves the transaction pending until a durable decision is recovered. A crash after commit decision cannot change that decision. The UI must not display intermediate participant values as a committed cross-shard snapshot.

Use a fixed seed for repeatable scenarios and reset all state between runs. The queue model is illustrative fluid arithmetic, not a measured database benchmark.


## 16 — Design Challenge

Design a service for 580 peak logical transactions/s with 10% cross-shard operations. Preserve nonnegative record values and conservation for synthetic moves. Explain how a request survives a lost response and how a coordinator recovers after one participant prepares and another becomes unavailable.

Deliver an API contract, data model, local and distributed sequence diagrams, transaction state machine, partitioning strategy, capacity estimate and recovery runbook. Compare a single database against sharded coordination and justify when complexity becomes worthwhile. Include a test where two concurrent moves compete for the same available quantity. Explain why independent replica reads cannot promise a globally consistent snapshot.

Acceptance requires no duplicate committed effect, no contradictory decisions, no unauthorized cross-tenant mutation and no event before final commit. Report pending outcomes explicitly rather than hiding them behind a generic error.


## 17 — AI Interview

| Question | Expected discussion |
|---|---|
| 1. What does ACID mean here? | Atomicity, consistency, isolation and durability for supported operations. |
| 2. Why is a timeout ambiguous? | Commit may have succeeded before response loss. |
| 3. How do retries avoid duplicates? | Stable identity and durable outcome mapping. |
| 4. Why serializable isolation? | Prevent anomalies such as write skew. |
| 5. What is a durable yes vote? | Recoverable prepared state and retained constraints. |
| 6. Can a prepared participant abort on timeout? | Not without authoritative abort decision. |
| 7. How does consensus differ from atomic commit? | Replication within a group versus coordination across groups. |
| 8. How are deadlocks handled? | Ordering, detection and pre-prepare abort. |
| 9. Why use an outbox? | Atomic event intent with committed outcome. |
| 10. How do hot records affect scaling? | Serialized contention limits throughput. |
| 11. What happens during quorum loss? | Stop unsafe decisions and writes. |
| 12. How do you validate recovery? | Compare decisions, participant states and invariants. |

A strong answer states failure assumptions and explains what is not guaranteed. A weak answer relies on retries, caches or replication without defining authority and atomicity.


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
| **Total** | **100** |

Score each criterion from 0 to 4: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(score / 4 × weight). Do not award full reliability or consistency credit to a design that permits contradictory decisions or partial committed outcomes. The rubric is an educational evaluation tool, not a production certification.

Related studies: CS-107 Payment Processing System, CS-108 Payment Ledger, CS-109 Double-Entry Accounting System and CS-111 Payment Reconciliation System. See [references.md](references.md) for further reading.
