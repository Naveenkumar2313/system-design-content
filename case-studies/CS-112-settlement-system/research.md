# CS-112 — Design Settlement System

> **Content status:** Educational reference design. This document proposes a fictional, prefunded domestic money settlement service; it does not describe any private production architecture. All workloads, prices and financial examples are illustrative.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 112 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-112 |
| System name | Settlement System |
| Real-world reference | Generic domestic payment settlement infrastructure |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 112 |
| Difficulty | Advanced (proposed) |
| Short description | Discharge validated obligations using prefunded gross or multilateral net settlement |
| Primary users | Participant institutions, treasury operators, auditors |
| Key concepts | Netting, liquidity, atomic posting, finality, reconciliation, idempotency |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

Single currency, integer minor units, synthetic participants and a fictional authoritative settlement asset ledger. No real bank integration, lending, securities, foreign exchange or legal certification. Gross and net modes share the same ledger. Netting is assumed contractually permitted in the fictional scheme. The system never creates liquidity to cover a shortfall. Legal finality in real systems depends on governing rules and law; the simulation models finality at durable atomic ledger commit. BIS PFMI principles 7–9 inform the distinction between liquidity, finality and settlement assets [R1].

## 01 — Story

A clearing platform has already validated a payment from institution A to institution B. The customer-facing payment may appear successful, but the institutions still owe each other money. Settlement is the process of discharging those obligations using an agreed settlement asset. Clearing establishes what is owed; settlement changes the authoritative balances; reconciliation checks independent evidence afterward. These stages must not be collapsed into one status flag.

Consider three institutions with obligations A to B of 100 units, B to C of 70 and C to A of 40. Gross settlement moves each obligation separately, requiring sufficient funds at each step. Net settlement computes A owes 60, B receives 30 and C receives 30. The net vector sums to zero. The fictional scheme can discharge all three obligations together by debiting A 60 and crediting B and C 30 each. If A has only 50 available, the batch waits; neither creditor receives a partial credit under the chosen all-or-nothing policy. The example demonstrates why netting can reduce liquidity requirements without eliminating liquidity risk.

A participant dashboard displays accepted obligations, upcoming cycle, available prefunding, pending batches and final receipts. Operators can investigate delays but cannot manually mark an obligation settled. Auditors can reconstruct each batch from its immutable membership, rule version and journal. The educational goal is to make financial correctness visible even when network responses are lost or workers restart.

## 02 — Requirements

| ID | Functional requirement | Acceptance condition |
|---|---|---|
| FR1 | Accept validated obligations | Stable source ID, currency and positive integer amount |
| FR2 | Deduplicate ingestion | Identical replay returns original; changed payload conflicts |
| FR3 | Schedule settlement cycles | Explicit business date, cutoff and versioned calendar |
| FR4 | Freeze batch membership | Each obligation allocated to at most one active batch |
| FR5 | Compute net positions | Sum of signed positions is zero |
| FR6 | Support gross settlement | One obligation posted atomically |
| FR7 | Enforce prefunding | No participant balance becomes negative |
| FR8 | Commit settlement | Journal, balances, membership state and outbox atomic |
| FR9 | Recover and reconcile | Stable batch ID resolves uncertain outcomes |
| FR10 | Publish receipts and reports | Versioned evidence references authoritative journal |

| ID | Non-functional requirement | Proposed target |
|---|---|---|
| NFR1 | Financial safety | Zero duplicate economic effects and unbalanced journals |
| NFR2 | Availability | 99.95% monthly status API target |
| NFR3 | Ingestion latency | p95 below 200 ms excluding upstream |
| NFR4 | Settlement timeliness | Eligible funded cycles complete within 15 minutes of cutoff |
| NFR5 | Durability | RPO zero for quorum-acknowledged postings under modeled single-region failure |
| NFR6 | Recovery | RTO 15 minutes target when quorum remains available |
| NFR7 | Auditability | Every final obligation traceable to source and journal |
| NFR8 | Isolation | Participant-scoped access; privileged actions audited |

Targets are design goals, not measured results. An unfunded batch is not eligible for the latency target; its age must still be monitored. Availability of reads is distinct from availability of safe writes. The system prioritizes correctness over accepting settlement during loss of quorum.

## 03 — Scale

Assume 200 participants, 6 million obligations per day, 24 hourly net cycles, 2 million status reads per day and one ingestion event per obligation. Peak ingestion multiplier is five. For simplicity the baseline workload is net mode; gross mode is a separately benchmarked extension, not an additional uncounted workload.

| Metric | Calculation | Result |
|---|---|---:|
| Average ingestion | 6,000,000 / 86,400 | 69.44/s |
| Peak ingestion | ceil(69.44 × 5) | 348/s |
| Peak reads | ceil(2,000,000 / 86,400 × 5) | 116/s |
| Average cycle membership | 6,000,000 / 24 | 250,000 |
| Peak cycle assumption | 2 × average | 500,000 |
| Required scan rate | ceil(500,000 / 900) | 556/s |
| Event attempts | ceil(348 × 1.1) | 383/s |
| Worker capacity | 6 × 100 | 600/s |
| Spare capacity | 600 − 383 | 217/s |

At 800 bytes per obligation, raw daily storage is 4.8 GB; 30 days with three replicas is 432 GB. Annual raw storage is 1.752 TB. At 500 bytes per ingestion event, seven days with three replicas require 63 GB. These decimal units exclude indexes, WAL, backups, compression and report artifacts. At 2 KB per status response, daily response traffic is 4 GB. The net journal has at most 200 nonzero participant entries per cycle, but membership evidence remains proportional to obligation count. Do not confuse reduced posting count with reduced ingestion work.

A 30-second event-worker outage accumulates 11,490 attempts at the modeled peak. Once workers recover, ideal drain time is ceil(11,490 / 217) = 53 seconds. This assumes constant traffic and service rate; it is not a settlement completion guarantee. A peak cycle must scan at least 556 rows/s, so benchmark membership verification independently of event processing. At 1,000 rows/s a 500,000-row scan takes 500 seconds, leaving 400 seconds for validation, approval and commit in the illustrative deadline. A failed validation may consume the entire budget and should raise an alert rather than bypass checks.

## 04 — Naive Architecture

![V1](architecture.png)

A single application accepts obligations, stores them in a relational database and runs a scheduled job to settle a batch. The same database contains participant balances, obligations, batch membership and journals. This is a useful starting point because a local transaction can protect the monetary invariant without introducing distributed commit. An application mutex alone is insufficient: another process or restart can bypass it. Database constraints and transactions must enforce the invariant.

For a small synthetic gross transaction, the application locks the two participant rows in ascending ID order, verifies sufficient funds, inserts a balanced journal and updates the balances. It then commits before responding. A net batch uses the same principle but locks all affected participant rows. A failed transaction leaves no partial effects. The naive design should already use stable source IDs; adding them only after scaling would make historical duplicates difficult to repair.

The main weakness is operational coupling. A large report scan can compete with settlement writes, a scheduler restart may repeat work, and one server failure affects all functions. A single database instance also has limited failure tolerance. The architecture evolution addresses these limitations without weakening the financial authority.

## 05 — Problems

| Problem | Consequence | Design response |
|---|---|---|
| Duplicate obligation | Inflated net debit | Unique source key and payload hash |
| Cutoff race | Missing or repeated membership | Durable acceptance sequence and frozen watermark |
| Concurrent batches | Overspent prefunding | Shared authoritative balance locks |
| Lost commit response | Duplicate settlement attempt | Unique journal per batch; status lookup |
| Slow reports | Posting contention | Separate asynchronous projections |
| Participant shortfall | Cycle cannot complete | Wait and alert; no fabricated liquidity |
| Region split | Conflicting balances | Quorum-backed single write authority |

A particularly subtle failure is a batch calculated from a moving query. If new obligations arrive while the net positions are being calculated, the resulting vector may not correspond to the membership list. The system therefore freezes membership before computing positions. A second failure is marking a batch complete after sending an instruction to another service. In this design the authoritative ledger commit is the modeled finality boundary, not a request acknowledgement. If a real external settlement asset were introduced, the authority boundary would need to be redesigned around independently confirmed finality.

## 06 — Architecture Evolution

### V1 — Local transaction

One application and one relational database. Suitable for demonstrating the gross transfer invariant and a small net batch. Use database constraints and explicit transactions from the start.

### V2 — Replicated API

![V2](architecture-v2.png)

A load balancer routes requests to stateless API replicas. A replicated database provides a single logical write authority. Historical reads can use replicas with a visible freshness watermark. Current available liquidity and final settlement status use authoritative reads. API replicas do not cache spendable balances for authorization.

### V3 — Durable asynchronous processing

![V3](architecture-v3.png)

Ingestion writes an obligation and outbox record in one transaction. A relay publishes to a broker; workers prepare reports and notifications. Consumer deduplication uses event ID and version. The broker is not the financial authority. A scheduler can rediscover unfinished cycles from durable state even when an event is delayed.

### V4 — Specialized settlement

![V4](architecture-evolved.png)

Separate cycle scheduler, netting workers, settlement authority, liquidity monitor and reconciliation service. The netting workers prepare immutable membership and position vectors; the authority independently verifies their version and conservation before posting. The same database transaction controls balances and final batch state. Large membership sets are staged before posting; finality is represented by the batch state, so the commit does not need to rewrite every member row. Member status is derived from the immutable allocation and final batch state.

### V5 — Multi-region resilience

![V5](architecture-global.png)

Three failure domains host a quorum-replicated logical authority. A majority is required for commits; stale leaders are fenced by the storage protocol. Regional APIs may accept read traffic, but all settlement writes route to the current authority. A minority partition cannot settle. This sacrifices availability during quorum loss to preserve conservation. Cross-region latency must be measured before promising a posting SLA.

## 07 — Components

| Component | Responsibility | State ownership |
|---|---|---|
| API/load balancer | Authentication, routing, validation | Stateless |
| Obligation service | Durable acceptance and deduplication | Obligation table |
| Cycle scheduler | Cutoff and business calendar | Cycle state |
| Netting workers | Frozen membership and position calculation | Staged immutable results |
| Settlement authority | Validate, lock and commit | Balances, journals, batch state |
| Liquidity monitor | Detect shortfalls | Derived alerts |
| Outbox relay/broker | At-least-once event transport | Delivery state |
| Reporting/reconciliation | Compare receipts and source totals | Derived evidence |

### Data model

| Table | Key fields and constraints |
|---|---|
| participant | participant_id PK, status, currency |
| balance | participant_id + currency PK, amount >= 0, version |
| obligation | source + source_id UNIQUE, payer, payee, amount > 0, currency, accepted_seq, payload_hash |
| cycle | cycle_id PK, business_date, cutoff, watermark, rule_version, state |
| batch | batch_id PK, cycle_id, mode, membership_hash, state, version |
| allocation | obligation_id PK, batch_id FK; immutable once frozen |
| position | batch_id + participant_id PK, signed_amount |
| journal | journal_id PK, batch_id UNIQUE, committed_at |
| entry | journal_id + line_no PK, participant_id, signed_delta |
| outbox | event_id PK, aggregate_id, version, payload |

The allocation primary key enforces at most one batch membership for this simplified no-rebatch design. An unfunded batch retains its membership and can retry the same batch. A real scheme may need cancellation and reallocation rules; those are deliberately excluded. Currency is validated across all rows. Signed deltas use bounded integer arithmetic with overflow checks. A journal is append-only and its entries sum to zero. Funding is modeled as initial prefunding or a separately confirmed balanced transfer from a designated funding account, never an arbitrary balance edit.

### API contracts

| Endpoint | Purpose | Result |
|---|---|---|
| POST /obligations | Accept source obligation | 201 or original record; 409 on conflict |
| GET /obligations/{id} | Read derived status | Accepted, allocated, settled |
| GET /cycles/{id} | Inspect cycle | Cutoff, watermark, state |
| GET /batches/{id} | Inspect batch | State, positions, journal reference |
| GET /participants/{id}/liquidity | Authoritative balance | Amount and version |
| GET /receipts/{id} | Retrieve final evidence | Immutable journal reference |

These are conceptual interfaces for a synthetic environment. No live credentials or real payment rail instructions are included. The source ID is scoped to the authenticated sender. An identical retry is safe; a changed amount under the same ID is rejected. Read access is checked independently of possession of an ID.

## 08 — Data Flow

See `data-flow.md` for sequence diagrams. Ingestion validates the source and writes the obligation with a monotonically ordered acceptance sequence. The sequence must reflect committed visibility: a serialized acceptance counter or a database snapshot with a durable membership manifest is needed; a bare auto-increment ID does not guarantee commit order. The chosen prototype serializes acceptance watermark advancement with cycle freezing. Late arrivals belong to the next eligible cycle.

The scheduler freezes a cycle and assigns its eligible obligations to a batch. Workers calculate each participant's incoming minus outgoing amount from the immutable membership. They store a canonical sorted position vector and membership hash. The authority verifies that every member is eligible, currency matches, the position vector matches the obligations, and its sum is zero. Verification occurs against immutable staged data before the short posting transaction; the transaction checks the exact verified version and digest to prevent a time-of-check/time-of-use race.

The posting transaction locks the batch and all affected balances in a deterministic order. It checks the batch is not already final and all resulting balances are nonnegative. It inserts a unique journal and balanced entries, updates balances, marks the batch final and writes the outbox. A response is sent only after durable commit. If the response is lost, a retry resolves the original batch ID and returns its journal. No external call is made inside the posting transaction.

Gross mode follows the same path with one obligation per batch and a two-party vector. Net mode uses the entire frozen cycle. Both share the same liquidity authority, so a gross payment cannot spend funds simultaneously consumed by a net batch. Reports derive member status from batch finality and compare journal totals with the frozen vector. An outbox delay cannot change a final settlement into a pending one.

## 09 — Failure Scenarios

| Failure | Detection | Recovery and invariant |
|---|---|---|
| Duplicate source | Unique key conflict | Return original if hash matches |
| Worker crash during staging | Incomplete manifest | Resume same cycle; no posting before verified freeze |
| Unfunded participant | Negative projected balance | Wait; retry same batch after confirmed funding |
| Deadlock | Database abort | Retry same batch with bounded backoff |
| Crash before commit | No committed journal | Retry safely |
| Lost response after commit | Status lookup | Return original journal |
| Broker outage | Outbox age | Replay events; ledger remains final |
| Corrupt position vector | Recompute mismatch | Quarantine batch; no posting |
| Quorum loss | Storage rejects writes | Wait for safe authority restoration |

A shortfall is a business exception, not a transient database error. Blind retry loops waste capacity and can starve other cycles. The liquidity monitor wakes a waiting batch after a confirmed balance change, with a periodic scan as a safety net. The all-or-nothing batch policy can delay otherwise funded participants; this is an explicit trade-off. No automatic unwind of final journals is permitted. Corrections, if legally authorized, would be new linked transactions rather than edits to history.

## 10 — Scaling

Scale ingestion and reporting horizontally, but keep the settlement asset ledger as one logical consistency domain for this workload. Partition immutable obligations by business date and source hash, preserving global source uniqueness through a dedicated deduplication index. Parallel netting workers produce partial sums by participant; a deterministic reduction produces the final vector. Use integer arithmetic and stable ordering to make replay reproducible.

A hot participant is a natural serialization point. Increasing API replicas does not increase the throughput of one locked balance row. Netting reduces the number of balance mutations, while short posting transactions reduce lock hold time. Avoid holding locks during report generation or membership scans. If the ledger eventually requires sharding, cross-shard atomicity needs a separate distributed transaction protocol and careful recovery; simply publishing debit and credit messages is insufficient.

The 200-participant bound makes a single atomic net journal practical as an educational assumption, but must be benchmarked with concurrent gross traffic. Use admission control when the authoritative database approaches saturation. Prioritize status queries and finality recovery over expensive exports. Historical reports can be generated from snapshots with explicit version and cutoff. A slow consumer should not block settlement commits.

## 11 — Trade-offs

| Decision | Benefit | Cost / alternative |
|---|---|---|
| Prefunded settlement | No modeled unsecured overdraft | Requires liquidity; credit facilities excluded |
| Multilateral netting | Fewer balance mutations | Batch delay and participant dependency |
| Gross mode | Immediate individual finality when funded | More liquidity and posting work |
| Single logical ledger | Simple atomic conservation | Potential throughput bottleneck |
| Immutable membership | Reproducible netting | Less flexibility after cutoff |
| Quorum writes | Prevent divergent finality | Minority unavailable |
| Async reports | Isolate posting latency | Stale views need watermarks |

The chosen netting model assumes an enforceable fictional rulebook. It is not a claim that netting is appropriate for every jurisdiction or payment type. A real system would evaluate settlement asset risk, participant default procedures, liquidity stress and legal finality with qualified specialists. The prototype intentionally excludes credit extensions and partial batch settlement because each adds distinct risk and state transitions.

## 12 — Cost

Illustrative monthly partial infrastructure model, USD, not a vendor quote. Assume 730 hours per month and provisioned storage rather than actual billed usage.

| Item | Calculation | Monthly USD |
|---|---|---:|
| API replicas | 4 × 0.10 × 730 | 292.00 |
| Workers | 6 × 0.08 × 730 | 350.40 |
| Ledger nodes | 3 × 0.50 × 730 | 1,095.00 |
| Provisioned ledger storage | 600 GB × 0.12 | 72.00 |
| Broker | 3 × 0.12 × 730 | 262.80 |
| Evidence archive | 200 GB × 0.025 | 5.00 |
| Monitoring allowance | fixed | 200.00 |
| Total | sum | 2,277.20 |

This excludes inter-region transfer, support, backups beyond the allowance, compliance, staff, network connectivity, taxes and actual settlement asset funding. Liquidity is not a cloud compute cost. The 600 GB provisioned ledger storage is aggregate across replicas and leaves 168 GB above the modeled 432 GB raw footprint; benchmark indexes and WAL before adopting it. Increase storage if observed overhead exceeds headroom. Cost per million obligations is 2,277.20 / 180 = about 12.65 USD for a 30-day month, excluding all omitted categories.

## 13 — Security

Authenticate participant systems and enforce participant-scoped authorization. Separate operator, reviewer and auditor roles. Require independent approval for rule changes and any exceptional correction workflow. Store credentials in managed secret storage, rotate them, and encrypt transport and stored evidence. Never include actual account identifiers or credentials in the simulation. Use request limits to protect the authority from abusive traffic. Validate amount bounds, currency, participant status and schema version before acceptance.

Audit privileged changes with actor, timestamp, reason and before/after configuration version. A membership hash is useful for integrity verification but is not a substitute for access controls or trusted storage. Restrict journal mutation at the database role level and monitor unauthorized attempts. Backups must be encrypted and restoration tested. A real deployment would need jurisdiction-specific legal, regulatory and operational assessment; this document does not certify compliance.

## 14 — Observability

| Metric | Proposed alert |
|---|---|
| Ingestion p95 | Above 200 ms for 5 minutes |
| Oldest eligible cycle | Above 15 minutes after cutoff |
| Waiting liquidity age | Above 5 minutes, operator investigation |
| Net vector sum | Nonzero: block posting and alert immediately |
| Negative balance | Any occurrence: critical invariant violation |
| Duplicate journal | Any occurrence: critical |
| Outbox oldest age | Above 60 seconds |
| Quorum health | No majority: critical |
| Reconciliation mismatch | Any unexplained discrepancy |

Trace using obligation ID, cycle ID, batch ID and journal ID; avoid sensitive payloads. Separate business shortfalls from infrastructure failures in dashboards. Track acceptance counts, frozen membership counts, final obligation counts and unmatched evidence. Measure recovery drills using durable journal comparison, not only service uptime. The reporting view should expose its last applied event version so operators can distinguish a stale report from an actual settlement discrepancy.

## 15 — Simulation

See `simulation-spec.md`. The learner controls synthetic obligations, balances, mode, worker capacity, retries and failure conditions. The simulation has two independent tracks: a deterministic financial state machine and an illustrative event queue. Queue delay never changes the monetary outcome. Start with A=100, B=100, C=100 and the three obligations in Section 01. Net mode produces balances 40,130,130; gross mode in listed order produces the same final balances if all three execute. With A=50, the net batch waits unchanged. Show the sum of balances before and after each committed journal, membership hash, batch state and journal count. No live integrations.

## 16 — Design Challenge

Design a settlement service for 200 participants and 6 million daily obligations. Explain how cutoff membership is frozen, how a net vector is verified, and how gross and net operations share liquidity. Show a lost-response recovery trace and an unfunded batch. Calculate event capacity and storage. Extend the design to a region failure without allowing two independent finality authorities. Deliver an architecture diagram, data model, API contract, failure table and measurable test plan. Bonus: compare all-or-nothing netting with a hypothetical partial-settlement policy without implementing it; identify the legal and liquidity assumptions that would change.

## 17 — AI Interview

| Question | Expected reasoning |
|---|---|
| 1. Clearing versus settlement? | Obligations versus discharge |
| 2. Why netting? | Reduce gross funding needs; introduces dependencies |
| 3. How freeze cutoff? | Durable membership and committed watermark |
| 4. Why sum positions to zero? | Conservation within one currency |
| 5. How prevent overspending? | Atomic locks and nonnegative balances |
| 6. Lost commit response? | Stable batch ID and original journal lookup |
| 7. What if liquidity is insufficient? | Wait without partial mutation |
| 8. Why not use broker as ledger? | Delivery is not atomic financial authority |
| 9. How handle hot participants? | Short transactions and netting |
| 10. What is finality? | Modeled commit versus legally defined finality |
| 11. How survive region loss? | Quorum and fencing; minority cannot write |
| 12. How prove correctness? | Invariant tests, evidence and reconciliation |

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Gross/net and cutoff journeys |
| Scalability | 15 | Capacity and contention analysis |
| Reliability | 15 | Recovery and quorum behavior |
| Latency and performance | 10 | Cycle and posting targets |
| Data design and consistency | 15 | Atomic journals and membership |
| Security | 10 | Access and audit controls |
| Cost efficiency | 10 | Transparent partial model |
| Trade-off justification | 10 | Liquidity and finality decisions |
| Observability and operations | 5 | Metrics and recovery drills |
| **Total** | **100** | |

Score each dimension 0 (missing or incorrect), 1 (mentioned), 2 (partially explained), 3 (correct and justified), or 4 (detailed, measurable and handles edge cases). Weighted score = sum(score / 4 × weight). Human review is required; no self-assigned score is claimed.
