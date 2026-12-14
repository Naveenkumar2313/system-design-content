# CS-119 — Design Cryptocurrency Exchange

> **Content status:** Educational reference design for an isolated classroom simulation. No real assets, exchange accounts, blockchain connections, deposits, withdrawals or trading services are supported. All workload and cost figures are illustrative.
>
> **Source alignment:** The Codorythm catalogue identifies this as Case Study 119 in Category F: Payments & Financial Systems. The structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-119 |
| System name | Cryptocurrency Exchange |
| Real-world reference | Generic centralized exchange concepts |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 119 |
| Difficulty | Advanced (proposed) |
| Short description | Isolated simulation of digital asset record consistency and exchange event processing |
| Primary users | Learners, instructors, simulated operators |
| Key concepts | Ledger, event sequencing, reconciliation, replication, custody boundaries |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

Only fictional, nonredeemable counters A and B exist. A fixed instructor-authored event fixture represents exchange activity; learners investigate system correctness, not trading decisions. No live prices, investment strategies, executable matching engine, wallet keys, addresses, payment rails or external network adapters are included. A real centralized exchange maintains internal account records and may interact with external blockchains; these are distinct trust domains. NIST IR 8202 describes blockchains as distributed, tamper-resistant ledgers [R1]. This does not imply that an exchange's internal database is a blockchain or that custody is risk-free.

## 01 — Story

A classroom team is asked to explain why two screens can disagree about a digital asset balance. One screen reads a durable journal, while another reads a cached projection that has not yet consumed the latest event. The difference is a distributed systems problem, not evidence that either asset has changed market value. A learner opens a synthetic account history and compares the authoritative sequence number with the projection watermark. The interface marks the older view as stale rather than presenting it as current.

A second learner observes a simulated exchange event arriving twice after a worker restarts. Without deduplication, a naive consumer increments the displayed balance twice. The journal, however, contains only one accepted event. This example motivates immutable event identity, atomic commits and replayable views. The objective is to explain how a centralized exchange could separate authoritative accounting from high-volume display workloads while keeping the exercise completely disconnected from real finance.

A third learner studies an instructor-authored external observation that is later superseded. The system preserves both observations and displays an unresolved discrepancy until a review fixture supplies a resolution. This illustrates that internal records and external evidence have different lifecycles. The exercise never generates a real transaction or treats an observed external record as proof of ownership.

## 02 — Requirements

### Functional requirements

| ID | Requirement |
|---|---|
| FR1 | Load a versioned fictional event fixture |
| FR2 | Display synthetic account history |
| FR3 | Record unique accepted events |
| FR4 | Maintain balanced journal entries per asset |
| FR5 | Display order lifecycle from prerecorded events |
| FR6 | Build versioned balance projections |
| FR7 | Detect missing or duplicate events |
| FR8 | Compare independent synthetic evidence |
| FR9 | Record reviewed discrepancy outcomes |
| FR10 | Reset an isolated classroom run |

### Non-functional requirements

| ID | Proposed target |
|---|---|
| NFR1 | Read p95 below 200 ms at modeled load |
| NFR2 | Journal acceptance p95 below 300 ms |
| NFR3 | 99.9% monthly read availability |
| NFR4 | No acknowledged journal loss within quorum failure model |
| NFR5 | No duplicate logical journal effect |
| NFR6 | Projection lag below 5 seconds in steady state |
| NFR7 | Recovery exercise within 15 minutes |
| NFR8 | No external financial connectivity |

Availability and latency are targets, not measured results. A read can be available but stale; a mutation can be deliberately unavailable to protect consistency. Acceptance tests should distinguish these cases. An instructor must be able to reproduce the same fixture and expected final state across resets. Each run has a distinct namespace so one class cannot contaminate another class's records.

## 03 — Scale

Assume 1 million fixture events, 2 million projection deliveries and 10 million reads per day. A peak multiplier of 10 is applied to daily averages over 86,400 seconds. Round capacity demand upward. Event acceptance is 116/s, projection deliveries 232/s, and reads 1,158/s. With 10% additional delivery attempts, the rounded projection demand is 256/s. Four workers at an assumed 100 attempts/s each provide 400/s, leaving 144/s spare capacity.

At 2 KB per accepted event, raw journal storage is 2 GB/day. Thirty days at three replicas requires 180 GB, excluding indexes, backups and overhead. Annual raw journal volume is 730 GB. Projection messages of 0.5 KB at 2 million/day require 21 GB for seven days with three replicas. These are decimal units. A 30-second worker outage produces 7,680 queued attempts; ideal recovery takes ceil(7680/144) = 54 seconds if arrivals remain constant. A real recovery may be slower due to contention, cold caches and retries.

Capacity is not the same as throughput observed in a benchmark. The model assumes independent worker tasks and no hot partition. A single ordered stream can limit effective parallelism even if aggregate CPU is idle. Measure per-partition lag and service time before increasing worker count. Storage retention should distinguish replayable journal evidence from disposable projections; deleting the latter must not destroy the ability to rebuild.

## 04 — Naive Architecture

![V1](architecture.png)

A single classroom application loads a fixture, stores journal rows and serves account views from one database. This is a useful baseline because there are few moving parts and the learner can trace an event from ingestion to display. A local transaction makes the accepted event and its journal entries visible together. The application can use a single read snapshot for a consistent history.

The limitations become visible when multiple classes read simultaneously or a long reconciliation scan competes with event acceptance. A restart interrupts both reads and ingestion. An in-memory deduplication set disappears on restart, and a cache may show a balance from a different sequence than its history. The baseline should be measured before introducing distributed components; a small classroom may not need the later stages at all.

## 05 — Problems

| Problem | Observable symptom | Design response |
|---|---|---|
| Duplicate delivery | Repeated display effect | Durable event identity |
| Missing sequence | Incomplete history | Gap detection and replay |
| Stale cache | Different balance versions | Watermark and stale label |
| Partial commit | Unbalanced journal | Atomic journal transaction |
| Worker crash | Growing backlog | Durable queue and replay |
| Regional partition | Competing writers | Quorum and fencing |
| Evidence mismatch | Unexplained discrepancy | Review queue |

A duplicate message is not necessarily a duplicate business event: transport retries are expected. The system distinguishes delivery identity from logical event identity. A gap is also different from a duplicate; silently skipping a missing sequence can make a projection appear healthy while hiding incomplete state. A stale view must not be used as authority for accepting a new state transition. These distinctions are the core learning objectives.

## 06 — Architecture Evolution

### V2 — Replicated reads

![V2](architecture-v2.png)

A load balancer distributes classroom requests among stateless API instances. The journal remains authoritative. Read replicas can serve history with an explicit version watermark. Replication lag is surfaced rather than hidden. The load balancer improves request distribution but cannot repair a corrupt journal or guarantee database availability.

### V3 — Durable event distribution

![V3](architecture-v3.png)

A durable outbox records projection work in the same transaction as the accepted journal event. A relay publishes to a broker; workers update derived views. Delivery can repeat, so the projection stores processed event identity with its state change. A broker acknowledgement is not proof that a projection has been updated.

### V4 — Specialized services

![V4](architecture-evolved.png)

Separate fixture ingestion, journal authority, projection workers, evidence comparison and review. This isolates expensive scans from the journal path. The review service records evidence and decisions but cannot directly edit accepted journal history. The fictional external observation source is a static fixture, not a blockchain connection.

### V5 — Regional resilience

![V5](architecture-global.png)

Regional read APIs can serve versioned projections while one quorum-backed authority accepts journal events. A minority partition cannot accept new authoritative changes. A recovered leader must prove its current epoch before writing. This sacrifices some availability to avoid divergent histories. Cross-region latency is a trade-off, and a classroom deployment can use a simulated quorum rather than actual regional infrastructure.

## 07 — Components

| Component | Responsibility | Authority |
|---|---|---|
| Load balancer | Distribute reads | None |
| Fixture reader | Validate fixture version | Fixture identity |
| Journal service | Accept balanced event | Authoritative journal |
| Outbox relay | Publish committed events | None |
| Broker | Durable delivery | Transport only |
| Projection worker | Build read views | Derived only |
| Evidence comparator | Detect discrepancies | Evidence records |
| Review service | Record review decisions | Review history |
| Audit store | Preserve operator actions | Audit evidence |

### Logical records

`run(run_id, fixture_version, status)` identifies an isolated exercise. `event(run_id, event_id, sequence, type, payload_hash)` identifies immutable accepted evidence. `journal_line(event_id, asset, account, debit, credit)` records integer counters. `projection(run_id, account, asset, balance, watermark)` is disposable derived state. `review(run_id, discrepancy_id, evidence_version, status)` preserves the review lifecycle. All identifiers are fictional and scoped to the run. No personal identity or real account information is needed.

### Read interfaces

The classroom UI requests run history, a balance snapshot, a discrepancy list and an event trace. Each response includes run identity and watermark. A stale response is explicitly marked. The fixture loader is an instructor-only classroom operation. There are no public order submission, deposit, withdrawal or wallet interfaces. This keeps the architecture focused on observable distributed systems behavior rather than a deployable financial service.

## 08 — Data Flow

The instructor selects a fixed fixture. The journal authority validates its identity and records the next accepted event together with balanced lines and an outbox record. A relay publishes the event; a worker updates the derived view and watermark. The UI reads the view and compares its watermark with the journal sequence. If the view is behind, the UI reports that it is catching up.

For a simple accounting fixture, account X has 100 A counters and account Y has 20 A counters. A prerecorded transfer of 10 A produces X=90 and Y=30; the total remains 120. A separate B counter journal is balanced independently. Adding A and B together is meaningless because they are different units. Replaying the same event must not change either balance a second time. The example demonstrates conservation, not a trading strategy.

The evidence comparison path reads an independent fixture snapshot at a specified sequence. Comparing snapshots from different sequences can create false discrepancies, so the comparator records both cutoffs. An unresolved mismatch remains visible until reviewed. A correction is represented by a new linked fixture event rather than overwriting history. See `data-flow.md` for the sequence diagram.

## 09 — Failure Scenarios

| Failure | Expected response | Verification |
|---|---|---|
| Worker restart | Replay committed event | Same final balance |
| Duplicate message | No repeated effect | Event count unchanged |
| Missing event | Mark view incomplete | Gap visible |
| Journal unavailable | Reject new acceptance | No false success |
| Evidence mismatch | Open review record | Original evidence retained |
| Quorum loss | Pause authoritative writes | No competing histories |
| Cache failure | Read durable projection | Latency may rise |
| Corrupt fixture | Reject fixture | No partial run |

A crash between journal commit and publication is recovered from the outbox. A crash after publication but before marking the outbox sent may produce a duplicate. This is expected under at-least-once delivery. The consumer must be idempotent. Recovery tests should inject failures at these boundaries and compare final state with a clean run. A successful HTTP response alone does not demonstrate correctness; the accepted journal and its audit evidence must agree.

## 10 — Scaling

Scale stateless read APIs independently from journal acceptance. Partition isolated runs by run identity so each run preserves its sequence while different classes can progress independently. A single hot run remains bounded by its ordered authority; adding unrelated partitions cannot accelerate that stream. Projection workers can process independent runs concurrently. Large history queries use bounded pages and a stable sequence cutoff to avoid missing or repeating rows while new events arrive.

Cache immutable fixture metadata and versioned history pages. Do not cache an unversioned balance as authoritative truth. Use backpressure when queue age exceeds the classroom target; delaying new fixture ingestion is preferable to exhausting storage. Load testing should include skewed class sizes, simultaneous resets, and a replay after outage. Report p95 and p99 latency, not only averages, because queue buildup often appears first in tail latency.

## 11 — Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Central journal | Clear authority | Ordered write bottleneck |
| Async views | Read scalability | Temporary staleness |
| Durable outbox | Recoverable publication | Extra storage and relay |
| Integer counters | Exact conservation | Explicit unit handling |
| Quorum writes | Prevent split brain | Reduced partition availability |
| Static evidence fixtures | Safe reproducibility | No live-network realism |

The centralized journal is intentionally different from a public blockchain. A blockchain's consensus and cryptographic linkage protect a shared record under its own assumptions; they do not automatically validate an exchange's private accounting. A real custody system introduces additional trust and operational risks that are outside this exercise. The classroom design chooses reproducibility over realism and uses no actual custody keys.

## 12 — Cost

Illustrative monthly partial infrastructure budget, not a vendor quote:

| Item | Calculation | USD/month |
|---|---|---:|
| API instances | 3 × 50 | 150 |
| Journal nodes | 3 × 150 | 450 |
| Broker nodes | 3 × 80 | 240 |
| Projection workers | 4 × 40 | 160 |
| Journal storage | 180 GB × 0.10 | 18 |
| Broker storage | 21 GB × 0.10 | 2.10 |
| Monitoring allowance | fixed | 100 |
| Total | | 1120.10 |

This excludes networking, backups, taxes, engineering labor, support and regional redundancy beyond the modeled nodes. A local classroom environment can simulate all roles on one machine and avoid these hypothetical costs. The estimate is intended to teach cost decomposition. Increasing retention raises storage cost approximately linearly under the stated assumptions, while adding replicas also increases write and network overhead.

## 13 — Security

The classroom application uses fictional identities and nonredeemable counters. It must not accept real wallet addresses, private keys, seed phrases, payment credentials or external endpoints. Disable outbound financial connectivity and separate instructor permissions from learner read access. Use least privilege for services and protect audit records from unauthorized modification. Validate fixture schemas and reject oversized or malformed input. Avoid logging sensitive data even if a learner accidentally enters it.

Custody in real systems refers to control over assets and associated credentials; loss or compromise can have serious consequences. This case study discusses the trust boundary conceptually and does not implement custody. NIST IR 8202 provides background on distributed ledgers and cryptographic mechanisms [R1]. A tamper-evident log is not a substitute for access control, backups or independent reconciliation. Security review should verify isolation as well as conventional application controls.

## 14 — Observability

Track accepted events per second, duplicate delivery count, projection lag in seconds and sequence numbers, queue depth, journal transaction errors, reconciliation discrepancies and quorum availability. Use a run ID and event ID to correlate traces across services. Do not interpret a high duplicate count alone as data corruption; check whether duplicate logical effects occurred. A growing queue with flat acceptance throughput suggests downstream capacity pressure.

Proposed alerts: projection lag above the five-second target for a sustained interval; any journal imbalance; any accepted write without quorum; any unresolved sequence gap. The latter three are correctness incidents rather than ordinary performance warnings. A dashboard should show the authoritative watermark alongside each projection watermark. During recovery, compare replayed balances against the fixture oracle before declaring the run healthy.

## 15 — Simulation

See `simulation-spec.md`. The simulation is a deterministic classroom visualization, not a working exchange. Learners vary event rate, worker count, outage duration and duplicate delivery frequency. The fixture's accounting outcomes are fixed. The visualization shows journal acceptance, broker backlog, projection watermarks and reconciliation evidence. It never offers real or simulated investment returns, live prices, or a trading interface.

The queue model is Q(t+1)=max(0,Q(t)+arrivals(t)-capacity(t)). During a complete worker outage capacity is zero. After recovery, backlog decreases only if capacity exceeds arrivals. This simple model omits service-time variance and partition skew, which should be stated in the interface. Correctness checks compare final state with the fixed fixture, independently of the queue model.

## 16 — Design Challenge

Design a classroom run that processes the stated peak workload while surviving a 30-second projection outage. Explain which records are authoritative, which are rebuildable, and how a learner can identify stale data. Draw the boundary between internal journal records and fictional external evidence. Calculate spare capacity and ideal recovery time. Then describe how the system behaves when the journal loses quorum.

Acceptance criteria: no duplicate logical effect, no unbalanced journal, no hidden sequence gap, no false success during quorum loss, and a visible distinction between stale and current views. The learner should justify any additional service rather than simply adding infrastructure. A smaller design that meets the requirements is preferable to an unnecessarily complex one.

## 17 — AI Interview

1. Why is an internal exchange journal distinct from a blockchain?
2. What makes a projection different from authoritative state?
3. How does a watermark communicate freshness?
4. Why must counters be balanced separately by asset?
5. What happens if an event is delivered twice?
6. How can a missing sequence be detected?
7. Why is the outbox useful after a crash?
8. What limits scaling of a single ordered run?
9. How do you calculate ideal backlog recovery?
10. Why should a minority partition reject writes?
11. How do you compare evidence at a common cutoff?
12. What security boundaries keep this classroom model isolated?

Expected answers should identify the relevant invariant, explain a failure case and justify the design choice. Interviewers should distinguish conceptual understanding from memorized component names.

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

Score each criterion from 0 to 4: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(weight × score / 4). Do not award a high score merely because the diagram contains many services. Require evidence that the design satisfies the stated invariants and workload assumptions. A simulation specification is not evidence of runtime performance.
