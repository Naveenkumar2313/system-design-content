# CS-118 — Design Stock Trading Platform

> **Content status:** Educational reference design. This document proposes a fictional securities-market simulator and does not describe any vendor's private production architecture. All figures are illustrative assumptions; no real money, securities or live trading connections are supported.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 118 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-118 |
| System name | Stock Trading Platform |
| Real-world reference | Generic brokerage and exchange architecture, conceptual only |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 118 |
| Difficulty | Advanced (proposed) |
| Short description | A synthetic market with durable order records, simulated executions and portfolio projections |
| Primary users | Learners, instructors, simulated market operators |
| Key concepts | Sequencing, reservations, event replay, order lifecycle, market data, reconciliation |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

The system is an isolated classroom model. Fictional instruments and nonredeemable counters are generated locally. There are no brokerage accounts, live quotes, external order routes, deposits, withdrawals, leverage, derivatives, investment recommendations or real financial transactions. The purpose is to study distributed systems, not trading performance. A brokerage order manager and an exchange matching authority are separate conceptual roles; this simulator models both behind an explicit boundary. Real market rules and settlement calendars vary by jurisdiction and venue.

## 01 — Story

A learner opens a classroom market containing fictional instrument ALPHA. The displayed book is a projection of previously committed events, not an authoritative promise of execution. The learner examines a prerecorded order lifecycle and sees how a simulated order becomes accepted, partially filled, completed or canceled. A second learner observes the same sequence through a different connection. Both should eventually see identical committed outcomes even if their network connections deliver messages in different orders.

The instructor introduces a duplicate event and a service interruption. The portfolio must not gain fictional units twice. A cancellation and a fill can arrive close together; the authoritative sequence, rather than the arrival order at the browser, determines the result. This makes the system an example of state machine replication and asynchronous projections.

A real brokerage may route orders to a separate venue; it does not necessarily own the exchange order book. The SEC investor education bulletin distinguishes order instructions from execution outcomes [R1, R2]. Here the venue is entirely simulated. No external market behavior or profitability is inferred from the exercise.

The main learning objective is to distinguish acceptance, execution, reporting and settlement. Acceptance means the simulator has recorded a valid instruction. Execution means a fictional match has been committed. Reporting communicates that fact. Settlement is a later simulated transfer of ownership counters. A delayed report does not undo a committed execution.


## 02 — Requirements

### Functional requirements

| ID | Requirement | Acceptance criterion |
|---|---|---|
| FR-01 | Load fictional instruments | Only seeded classroom instruments are available |
| FR-02 | Record synthetic order instructions | Stable identity and immutable initial payload |
| FR-03 | Reserve fictional resources | No negative available counters |
| FR-04 | Sequence simulated venue events | Unique increasing sequence per instrument |
| FR-05 | Represent partial execution | Filled plus remaining plus canceled quantity equals original quantity |
| FR-06 | Process cancellation | Only remaining quantity may be canceled |
| FR-07 | Publish book snapshots and deltas | Sequence gaps trigger snapshot recovery |
| FR-08 | Project portfolio state | Each execution contributes at most once |
| FR-09 | Simulate settlement | Cash and unit conservation checked |
| FR-10 | Expose audit and reset | Instructor can inspect events and reset isolated scenarios |

### Non-functional requirements

| ID | Target (illustrative) |
|---|---|
| NFR-01 | 99.9% classroom read availability per month |
| NFR-02 | p95 acceptance latency under 150 ms within one region |
| NFR-03 | p95 projection lag under 2 seconds in normal load |
| NFR-04 | No acknowledged event loss under one replica failure |
| NFR-05 | No duplicate execution application |
| NFR-06 | Recover a failed leader within 60 seconds when quorum remains |
| NFR-07 | Tenant isolation and authenticated instructor actions |
| NFR-08 | Reproducible event replay and traceable scenario versions |

Acceptance latency is measured from authenticated ingress to durable acknowledgement, not from submission to execution. Availability is measured separately for read and mutation paths. These are targets, not benchmark results. A quorum outage may intentionally violate availability to preserve correctness.


## 03 — Scale

Assume 1 million synthetic order commands, 2 million venue events, 10 million status reads and 20 million delivered quote messages per simulated day. A 10x peak multiplier represents a concentrated classroom load test, not a market opening prediction.

| Workload | Average/s | Rounded peak/s |
|---|---:|---:|
| Commands | 11.57 | 116 |
| Venue events | 23.15 | 232 |
| Reads | 115.74 | 1158 |
| Quote deliveries | 231.48 | 2315 |

With 10% extra event delivery attempts, provision for ceil(232 × 1.1) = 256 attempts/s. Four projection workers at 100 attempts/s each provide 400 attempts/s, leaving 144 attempts/s spare. A 30-second outage creates 7680 attempts of backlog; ideal drain time is ceil(7680/144) = 54 seconds after recovery. This assumes continued baseline arrivals, no poison messages and full worker capacity. A doubled arrival rate of 512 exceeds capacity by 112/s.

At 1 KB per command and 1 KB per venue event, raw authoritative storage is 3 GB/day using decimal units. Thirty days at replication factor three requires 270 GB before indexes and backups. Annual raw volume is 1.095 TB. Seven days of 2 million events/day at 0.5 KB and three replicas requires 21 GB. Quote payloads at 200 bytes imply 4 GB/day of delivered payload, excluding protocol overhead. At peak this is about 3.704 Mbps. The quote count is already fan-out deliveries, so multiplying by subscriber count again would double-count bandwidth.

The workload does not determine the maximum throughput of a single instrument. Measure per-instrument queue depth, event commit latency and skew separately. A uniform distribution can conceal a hot partition. Capacity figures are illustrative and must be replaced with measurements before deployment.


## 04 — Naive Architecture

![V1](architecture.png)

A browser calls a single application that stores fictional orders, book state and portfolios in one relational database. The application uses a transaction to update state and append an audit event. A simple polling endpoint exposes the current snapshot. This is suitable for a small deterministic classroom demonstration because the consistency boundary is obvious and debugging requires only one database.

A transaction must not return success before its durable commit. A unique request identity protects against repeated submissions after a lost response. The initial implementation can use one transaction per simulated command, with all affected rows locked in a consistent order. The database remains the source of truth; an in-memory copy is disposable.

The design deliberately starts without a broker, cache or separate market-data service. Those components introduce failure modes and should be justified by workload or isolation needs. Even the simplest version must enforce tenant boundaries and preserve an audit trail.


## 05 — Problems

The single application couples read-heavy quote traffic to authoritative writes. Slow browser polling consumes connections and database capacity. A process crash interrupts all services even if the database remains healthy. A naive read-modify-write implementation can also lose updates when concurrent requests inspect the same available fictional balance.

A second problem is ambiguous outcomes. If a response disappears after commit, a client cannot know whether its command succeeded. Retrying with a new identity risks duplicating the effect. Similarly, a projector that writes a portfolio and crashes before acknowledging an event will receive it again. Without an atomic deduplication record, the portfolio becomes incorrect.

A third problem is inconsistent visibility. The book may show a new execution while the portfolio still reflects an earlier version. This is acceptable only when the interface labels its version and does not use the projection as authority. A missing delta must not silently produce an incorrect book. The learner should see a resynchronization state rather than a fabricated complete view.

Finally, regional failover can create competing writers. Two independent leaders may each accept a conflicting command. The architecture must prefer a temporary pause over divergent committed histories.


## 06 — Architecture Evolution

### V2 — Replicated API
![V2](architecture-v2.png)

A load balancer distributes requests among stateless API replicas. The transactional store remains authoritative and replicated. Request identity is shared across replicas. This improves availability of the API layer but does not automatically scale the write authority. Health checks distinguish a healthy process from a process unable to reach its database.

### V3 — Durable events
![V3](architecture-v3.png)

The same transaction that commits a state change writes an outbox record. A relay publishes committed records to a broker. Portfolio and quote projectors consume events independently. Delivery may repeat; each consumer records its processed event identity with its local update. A snapshot carries its last applied sequence. Clients reconnect using that sequence or request a fresh snapshot if history is unavailable.

### V4 — Specialized simulation services
![V4](architecture-evolved.png)

Separate the order manager, resource authority, fictional venue sequencer, portfolio projector, market-data gateway and settlement simulator. The order manager owns request state, while the venue owns execution sequence. Reservations remain held until authoritative terminal evidence permits release. Durable messages bridge the two authorities; a timeout alone cannot prove that a command failed. The settlement simulator consumes committed executions, not UI messages.

### V5 — Regional recovery
![V5](architecture-global.png)

Each authoritative partition has one fenced leader backed by a replicated quorum. Regional read gateways may serve explicitly versioned projections. A minority partition cannot accept authoritative changes. Recovery restores committed state and resumes from the durable sequence. A stale leader cannot publish new authoritative events after losing its epoch. This is a conceptual regional design; no production exchange latency claim is made.


## 07 — Components

| Component | Responsibility | Authority |
|---|---|---|
| Load balancer (CMP-001) | Route authenticated API traffic | None |
| Order manager | Validate synthetic commands and track lifecycle | Order request identity |
| Resource store | Hold fictional cash and units | Available and reserved counters |
| Venue sequencer | Commit fictional execution and cancellation events | Instrument sequence |
| Outbox relay | Publish committed records | No independent business authority |
| Broker | Durable asynchronous delivery | Transport only |
| Portfolio projector | Apply executions idempotently | Read model only |
| Quote gateway | Deliver snapshots and deltas | Read model only |
| Settlement simulator | Record fictional ownership transfer | Settlement journal |
| Audit service | Inspect immutable history | Read-only evidence |

### Logical data model

| Entity | Key | Important fields |
|---|---|---|
| Scenario | scenario_id | seed, version, status |
| Instrument | scenario_id, instrument_id | fictional label, unit scale |
| Order | scenario_id, order_id | request_hash, original_qty, filled_qty, canceled_qty, version |
| Reservation | scenario_id, reservation_id | order_id, resource, held, released |
| VenueEvent | scenario_id, instrument_id, sequence | event_id, type, payload, epoch |
| Execution | scenario_id, execution_id | order references, quantity, fictional price |
| ProjectionCheckpoint | consumer, partition | last_sequence |
| AppliedEvent | consumer, event_id | applied_at |
| SettlementJournal | scenario_id, execution_id | balanced counter movements, status |

All quantities and fictional currency amounts use integers. Foreign keys and uniqueness constraints are scoped to the scenario. The order state is derived from committed events, with a materialized version for efficient reads. An immutable execution identifier is different from an order identifier because one order may have multiple executions. A settlement journal is unique per execution in this simplified model. In a real system, clearing arrangements may aggregate obligations differently.

### Consistency boundaries

The resource store and order manager share a transaction in the initial implementation. The venue uses a separate durable log in V4. This is not a distributed atomic transaction across services: the reservation protocol and durable evidence govern completion. The portfolio projector never authorizes new orders. An instructor reset creates a new scenario identity rather than deleting history under an active identifier.


## 08 — Data Flow

The detailed sequence diagrams are in [data-flow.md](data-flow.md). The interface exposes only classroom operations: load a scenario, inspect an order, advance a prerecorded event, and read a versioned snapshot. No live broker API is present.

A scenario command carries a stable identifier and expected version. The order manager checks authorization and reserves fictional resources before recording acceptance and an outbox event. The venue receives the event, commits the next instrument sequence and emits a result. The order manager applies the result once. A terminal result releases unused reservations. If a result is missing, the order remains pending and the reservation stays in place until evidence is recovered.

For a synthetic order of 10 units, a committed fill of 4 leaves 6 remaining. A later cancellation of the remainder yields filled=4, canceled=6, remaining=0. A duplicate fill event cannot change these quantities. A cancellation received by the UI before the fill does not change the authoritative ordering. The projection buffers or resynchronizes on a sequence gap.

A settlement example transfers four fictional units from a seeded seller to a seeded buyer and 40 fictional currency counters in the opposite direction. The sum of ownership counters and the sum of currency counters are unchanged. The example excludes fees and taxes. Pending settlement is displayed separately from settled ownership. A journal must be balanced before it is committed.


## 09 — Failure Scenarios

| Failure | Expected behavior | Verification |
|---|---|---|
| Lost acceptance response | Return existing result for same request identity | One order record |
| Duplicate venue event | Deduplicate by immutable event ID | One execution effect |
| Cancellation races with fill | Resolve by authoritative sequence | Quantity invariant |
| Missing quote delta | Mark stale and reload snapshot | No silent gap |
| Projector crash after write | Replay safely | Checkpoint and effect atomic |
| Venue response unknown | Retain reservation | No premature release |
| Leader loses quorum | Pause authoritative changes | No conflicting epochs |
| Settlement worker outage | Keep execution pending settlement | Replay journal once |
| Broker backlog | Degrade projection freshness | Authoritative history retained |

Failure tests must include a crash immediately before commit and immediately after commit but before acknowledgement. These cases look similar to a caller yet require different recovery behavior. The stable identity resolves the ambiguity. A retry with changed payload must be rejected rather than treated as the same command.

A sequence gap is not necessarily data loss: messages can be delayed or delivered out of order. The consumer should recover from an authoritative snapshot and then apply only contiguous newer events. If a snapshot is unavailable, show stale status. Do not advance the checkpoint past missing events merely to improve lag metrics.


## 10 — Scaling

Partition authoritative venue logs by scenario and instrument, and portfolio read models by scenario and account. This keeps unrelated instruments independent. A single instrument remains a serial ordering domain in this simplified model. Adding replicas to that domain improves resilience, not necessarily write throughput. Scale reads independently using cached snapshots and fan-out gateways.

Hot instruments require admission control, bounded queues and explicit backpressure. Do not split one ordered stream across unrelated writers without a protocol that preserves its ordering semantics. Batch projection writes where safe, but preserve event identities and per-partition order. Slow subscribers can receive a newer snapshot rather than an unbounded backlog of obsolete quote deltas.

Measure service time distributions under skewed workloads, not only averages. A load test should vary command traffic, subscriber count and projection worker capacity independently. If event delivery exceeds capacity for a sustained period, queue depth grows approximately by the difference between arrival and service rates. Recovery requires positive spare capacity. Increasing worker count helps only until another shared resource saturates.

Regional gateways can cache public fictional book snapshots, while private portfolio views require tenant authorization. A regional cache must never become the source of resource availability. Replication lag should be surfaced with the snapshot version and age.


## 11 — Trade-offs

| Choice | Benefit | Cost / limitation |
|---|---|---|
| Single ordered venue partition | Deterministic replay | Hot instrument bottleneck |
| Strong resource reservations | Prevents negative counters | Lock contention |
| At-least-once event delivery | Simple durable recovery | Deduplication required |
| Asynchronous portfolio projection | Independent read scaling | Temporary stale views |
| Snapshot plus deltas | Efficient fan-out | Gap detection complexity |
| Quorum-based ownership | Prevents divergent history | Writes pause without quorum |
| Immutable journal | Audit and reproducibility | Storage growth |

A single database is preferable for the first classroom implementation because it makes correctness easier to inspect. Separate services become useful when read traffic or failure isolation justifies them. Event sourcing can simplify deterministic replay, but schema evolution and historical interpretation require discipline. A snapshot is an optimization, not a replacement for retained authoritative evidence.

The design prioritizes correctness over uninterrupted mutation availability. Read availability can remain high during a write pause if the interface clearly labels stale data. This is a deliberate educational choice rather than a universal prescription for real financial venues.


## 12 — Cost

Illustrative monthly infrastructure model, using arbitrary planning rates rather than provider quotes:

| Item | Calculation | USD/month |
|---|---|---:|
| API replicas | 4 × 50 | 200 |
| Authority nodes | 3 × 200 | 600 |
| Broker nodes | 3 × 100 | 300 |
| Projection workers | 4 × 50 | 200 |
| Quote gateways | 2 × 75 | 150 |
| Metadata storage | 270 GB × 0.10 | 27 |
| Event storage | 21 GB × 0.10 | 2.10 |
| Quote transfer | 120 GB × 0.09 | 10.80 |
| Monitoring allowance | fixed | 100 |
| Total | sum | 1589.90 |

This partial estimate excludes backups, indexes, cross-region transfer, engineering, support, taxes, security reviews and real financial infrastructure. The metadata and event storage rows represent separate logical copies. Actual billing depends on region, service and retention. The model is intended to teach how assumptions map to cost, not to quote a deployable trading service.

A sensitivity exercise can double the quote delivery volume while holding authoritative writes constant. Payload transfer rises by 10.80 dollars under the assumed rate, but gateway capacity may also need to increase. The latter is a step function and cannot be inferred solely from bytes transferred.


## 13 — Security

The simulator accepts no real payment details, brokerage credentials or personal financial records. All instrument identifiers and balances are fictional. Network access to live trading systems is absent. The instructor role can create or reset scenarios; learners can inspect only their assigned scenario. Server-side authorization is checked on every resource access, including snapshots and event subscriptions.

Use authenticated sessions, transport encryption, least-privilege service identities, schema validation, bounded payloads and rate limits. Audit administrative changes and scenario seed versions. Do not log secrets or session tokens. Separate operational logs from immutable business events. Use synthetic fixtures for testing and avoid importing customer datasets.

Protect against accidental cross-tenant access by including scenario identity in database keys, broker routing and cache keys. A client-supplied identifier is not proof of ownership. The server derives allowed scope from the authenticated session. Instructor reset should be an explicit audited action and should not mutate another scenario.

Real financial systems have additional regulatory, licensing, market surveillance and custody obligations. This document does not establish compliance with any jurisdiction. The classroom model is not a substitute for professional review.


## 14 — Observability

| Metric | Meaning |
|---|---|
| Acceptance p95 | Durable command acknowledgement latency |
| Venue commit latency | Time to commit authoritative sequence |
| Projection lag | Age of last applied committed event |
| Sequence gaps | Missing or reordered deltas requiring recovery |
| Deduplication count | Repeated deliveries handled safely |
| Reservation age | Unresolved synthetic operations |
| Journal imbalance | Must remain zero |
| Quorum status | Authority availability |
| Queue depth | Outstanding event deliveries |

Trace each command through request ID, order ID, event ID and execution ID. Correlation IDs support debugging but do not replace unique business identities. Record stage timestamps with a consistent clock policy; use monotonic elapsed time for latency measurements. Avoid assuming timestamps from separate machines establish a total order.

An alert on stale projections should not automatically trigger a new authoritative command. Instead inspect consumer lag and replay status. An imbalance or conflicting epoch is a correctness incident and should pause the affected scenario. Dashboards should distinguish a service outage from an intentional safety pause. Runbooks should document recovery evidence and verification steps.


## 15 — Simulation

See [simulation-spec.md](simulation-spec.md) for twelve controls and nine deterministic scenarios. The simulator is a proposed educational interface, not an implemented application. It uses prerecorded synthetic event sequences and nonredeemable counters. It does not provide investment strategies, live quotes, real order entry or profit optimization.

The central visualization has three lanes: authoritative event history, asynchronous delivery and portfolio projection. A learner can pause delivery, replay a duplicate or remove a delta to observe recovery. A separate capacity panel computes queue growth and drain time from arrival and service rates. The scenario seed makes repeated demonstrations reproducible.

Acceptance tests verify quantity conservation, nonnegative resources, one effect per event, monotonic committed sequence, balanced settlement and no authoritative mutation during quorum loss. A failed invariant should stop the scenario and identify the first inconsistent event, rather than hiding the discrepancy behind a reset.


## 16 — Design Challenge

Design a classroom system that supports 116 peak commands/s and 232 peak venue events/s while preserving deterministic order history. Explain the boundary between the order manager and fictional venue, the handling of ambiguous outcomes, and how a read projection recovers from a missing event.

Deliver an architecture diagram, logical schema, event lifecycle, capacity estimate, failure matrix and observability plan. Demonstrate a partial execution followed by cancellation using a fixed synthetic trace. Explain why an acknowledged command cannot be discarded after a network timeout. Compare a single database design with a separated event-driven design.

Stretch challenge: introduce a regional outage and show how fencing prevents conflicting writers. State the assumptions under which the recovery target is achievable. The evaluation rewards correctness, clear reasoning and reproducibility, not simulated trading returns.


## 17 — AI Interview

1. What is the difference between order acceptance and execution? — Acceptance records an instruction; execution records a committed fictional match.
2. Why separate a broker-like order manager from a venue? — They own different facts and failure boundaries.
3. Why use a stable request identity? — A lost response can be retried without duplicating the effect.
4. How is a partial execution represented? — Track original, filled, canceled and remaining quantities.
5. How is a cancellation race resolved? — By the authoritative venue sequence, not browser arrival time.
6. Why retain a reservation during uncertainty? — A timeout does not prove failure.
7. How can a projector tolerate duplicate events? — Atomically record event identity with the update.
8. How does a quote client recover a gap? — Obtain a versioned snapshot and replay contiguous newer deltas.
9. Why is a hot instrument difficult to scale? — Its ordered write domain limits independent parallelism.
10. What does quorum loss imply? — Pause authoritative writes rather than create conflicting histories.
11. How is settlement conservation verified? — Check balanced fictional currency and ownership movements.
12. What is excluded from the cost model? — Real financial connectivity, compliance, engineering and other unmodeled expenses.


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

Score each dimension from 0 to 4: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(weight × score / 4). Do not award points for unsupported claims of production readiness. The reviewer should inspect the diagrams, replay evidence, capacity assumptions and consistency invariants before assigning a score. No score is preassigned.

References and evidence boundaries are documented in [references.md](references.md).
