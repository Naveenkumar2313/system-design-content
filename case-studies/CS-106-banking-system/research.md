# CS-106 — Design Banking System

> **Content status:** Educational reference design. This document proposes a generic retail core banking system, not the private architecture of any bank. All workloads, costs and financial examples are illustrative; no real accounts or money are used.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 106 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-106 |
| System name | Banking System |
| Real-world reference | Generic retail core banking |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 106 |
| Difficulty | Advanced (proposed) |
| Short description | Authoritative deposit accounts, transfers, interest, statements and reconciliation |
| Primary users | Customers, authorized bank staff, operations and auditors |
| Key concepts | ACID, double-entry ledger, reservations, business date, reconciliation, fencing |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

The design covers single-currency retail deposit accounts, internal transfers, externally confirmed deposits and withdrawals, account lifecycle, interest accrual and statements. Lending, securities, foreign exchange, physical cash handling and actual payment network integration are excluded. External rails are simulated. The bank owns the authoritative deposit ledger; a payment gateway or wallet is not a substitute for that ledger. No regulatory approval or production readiness is asserted.

## 01 — Story

A fictional customer opens a savings account after an authorized onboarding process. An initial deposit is credited only after the funding source confirms receipt. The customer sees posted and available balances, transfers money to another account, and receives a statement showing the transaction. If the network response is lost, the customer sees a pending status rather than being asked to initiate another debit. Bank staff can investigate exceptions without directly editing balances.

The central challenge is not displaying a number quickly but preserving the meaning of that number through simultaneous requests, retries, operational outages and accounting close. An account balance is a financial liability of the bank, not merely a cache entry. Every posted movement must have an offsetting accounting entry. The system must explain why the balance changed, who authorized the change, when it was posted and which business date it belongs to.

A beginner can imagine a notebook with two columns: every transfer reduces one account and increases another. A database adds concurrency control and durable storage to that notebook. At larger scale, replicated APIs and asynchronous notifications improve throughput, but the financial notebook must still behave as a single authority for each transaction.

## 02 — Requirements

### Functional requirements

| ID | Requirement | Acceptance condition |
|---|---|---|
| FR1 | Account lifecycle | Approved account can open, freeze and close under explicit rules |
| FR2 | Balance inquiry | Posted, held and available amounts identified separately |
| FR3 | Deposits | Credit only on confirmed funding evidence |
| FR4 | Withdrawals | Reserve funds before external submission |
| FR5 | Internal transfers | Debit and credit commit atomically |
| FR6 | External transfers | Durable pending operation and reconciliation |
| FR7 | Interest | Versioned product rules and unique accrual periods |
| FR8 | Statements | Stable ledger-based history and opening/closing balances |
| FR9 | Corrections | Linked compensating journals, never destructive edits |
| FR10 | Operations | Authorized exception review and auditable approvals |

### Non-functional requirements

| ID | Proposed target | Measurement |
|---|---|---|
| NFR1 | 99.95% internal posting availability | Valid requests completing within service objective |
| NFR2 | p95 internal transfer under 300 ms | API receipt to durable commit, excluding external rails |
| NFR3 | p95 balance reads under 150 ms | Authoritative balance endpoint |
| NFR4 | Zero unbalanced committed journals | Continuous invariant checks |
| NFR5 | Zero duplicate logical postings | Unique operation and journal constraints |
| NFR6 | RPO zero for acknowledged quorum commits | Tested within specified replication fault model |
| NFR7 | RTO 15 minutes for regional authority recovery | Fenced failover drill |
| NFR8 | 99% notifications within 60 seconds | Commit-to-delivery latency during normal operation |

These are design objectives, not guarantees. External payment completion depends on the external participant. A pending response is a valid outcome, not an excuse to report a completed payment. Availability calculations must count unavailable authority rather than silently serving stale balances as authoritative.

## 03 — Scale

Assume 10 million active accounts, 6 million internal transfers, 2 million confirmed deposits, 1 million external withdrawals and 100 million balance/history reads per day. Assume 20 million notification jobs daily, a peak multiplier of five and a 10% notification retry overhead. These independent planning assumptions are not measured banking traffic.

| Workload | Daily volume | Peak per second (rounded up) |
|---|---:|---:|
| Internal transfers | 6,000,000 | 348 |
| Deposits | 2,000,000 | 116 |
| Withdrawals | 1,000,000 | 58 |
| Reads | 100,000,000 | 5,788 |
| Notification jobs | 20,000,000 | 1,158 |

Peak rate = ceiling(daily volume / 86,400 × 5). The three posting categories total approximately 521 peak logical postings per second before interest and corrections. Summing separately rounded categories gives 522; capacity planning uses the conservative rounded sum. At two entries per posting, the baseline is approximately 1,044 entries per second. Fees and multi-leg journals increase this number and must be measured separately.

At 400 bytes per entry and two entries per posting, nine million daily postings consume 7.2 GB/day of raw journal entries. Thirty days with three copies consume 648 GB, excluding indexes, WAL, backups and interest. A year of raw entries is 2.628 TB before replication. Financial retention must follow applicable policy; thirty days is only a hot-storage sizing window, not a deletion policy.

At 2 KB per read response, daily response payload is 200 GB. Peak payload throughput is approximately 11.576 MB/s or 92.608 Mb/s, excluding protocol overhead. A notification payload of 1 KB produces 20 GB/day and 420 GB for seven days with three copies. Six workers at 250 attempts/s each supply 1,500 attempts/s. Rounded demand is ceiling(1,158 × 1.1) = 1,274 attempts/s, leaving 226 attempts/s spare. A 30-second complete outage creates 38,220 attempt-equivalents; ideal drain time is ceiling(38,220 / 226) = 170 seconds. This assumes constant arrivals and no additional retry amplification.

Interest is a separate workload: if all ten million accounts need a daily accrual calculation within four hours, the scheduler must sustain about 695 accounts/s. It must not monopolize posting resources. Accrual calculation and journal posting may be separated, with a durable unique period key and a documented product-specific posting schedule.

## 04 — Naive Architecture

Diagram: `architecture.png`.

A single application receives requests and stores accounts, journals, entries and operations in one relational database. A transaction locks the affected accounts, validates available funds, writes a balanced journal and updates balances before commit. An external adapter is called only after a durable pending operation exists; external calls are not held inside database transactions.

This is a reasonable educational baseline because atomicity is easy to demonstrate. The application can return a committed transaction identifier and reconstruct a statement from entries. However, one application and one database create availability and throughput limits. A synchronous notification sent after commit can fail even though the transaction succeeded. The baseline must never report that the money movement failed merely because the notification failed.

## 05 — Problems

| Problem | Consequence | Required response |
|---|---|---|
| Concurrent debits | Overspending | Lock or serializable transaction with retry |
| Lost response after commit | Duplicate request | Durable idempotency record |
| External timeout | Unknown debit outcome | Reconcile using original operation identity |
| Replica lag | Stale balance | Authoritative read for spending decisions |
| Hot account | Lock contention | Admission control and measured partition strategy |
| Interest batch restart | Duplicate accrual | Unique account/period/rule key |
| Regional split brain | Conflicting journals | Quorum and fencing |
| Statement drift | Incorrect customer history | Reconcile against ledger sequence |

A read-then-write implementation outside a transaction is unsafe. Two requests can each see 100 units available and both attempt to spend 80. The authority must serialize the decision; after one succeeds, the second sees 20 and is rejected. A distributed cache lock alone cannot establish correctness if it expires or a client pauses. The database transaction is the final enforcement point.

## 06 — Architecture Evolution

### V1 — Transactional prototype

Use one relational authority with ACID transactions. Store operation identity and journal together. This minimizes distributed failure modes but has a single failure domain. See `architecture.png`.

### V2 — Replicated API

See `architecture-v2.png`. Add CMP-001 load balancer and stateless API replicas. A read replica serves explicitly historical statements with a visible watermark. Balance and mutation requests use the primary authority. Authentication is shared but financial decisions remain in the ledger transaction. Replication improves read throughput, not the write capacity of a hot account.

### V3 — Durable asynchronous processing

See `architecture-v3.png`. Write an outbox event in the same transaction as the journal. A relay publishes to a durable broker; notification and statement projection consumers deduplicate event IDs. External operation workers use stable identifiers and reconcile uncertain outcomes. A broker outage delays downstream delivery without undoing committed journals. A relay crash after publishing but before marking sent can produce duplicates, which consumers must tolerate.

### V4 — Core banking specialization

See `architecture-evolved.png`. Separate account lifecycle, posting authority, external rail orchestration, interest scheduler, statement projection and reconciliation. These are logical boundaries, not a requirement to deploy separate microservices. The posting authority owns accounts, holds and journals in one transactional domain. Account lifecycle restrictions are checked in that same domain at posting time. Interest jobs submit ordinary idempotent journals rather than bypassing financial controls. Reconciliation compares external evidence, internal operations and clearing balances. Exception review requires authorized approval and creates compensating journals when appropriate.

### V5 — Multi-region resilience

See `architecture-global.png`. Regional APIs route financial writes to the current ledger authority. A quorum-replicated transactional store spans independent failure domains. A new leader must acquire a higher fencing epoch before accepting writes; stale leaders cannot commit. Historical projections can be replicated asynchronously with freshness labels. If quorum is lost, new postings stop rather than risking contradictory balances. RPO zero applies only to acknowledged commits within the assumed quorum fault model; correlated disasters require separate backup recovery planning.

## 07 — Components

| Component | Responsibility | State ownership |
|---|---|---|
| Load balancer (CMP-001) | Route healthy API instances | None |
| Account service | Lifecycle and product metadata | Account records via authority |
| Posting authority | Validate and atomically post | Accounts, holds, journals |
| External rail orchestrator | Durable external operations | Operation state |
| Interest scheduler | Calculate period accrual | Job progress and rule version |
| Outbox relay and broker | At-least-once delivery | Delivery state |
| Statement projection | Historical query model | Derived entries and watermark |
| Reconciliation | Compare evidence and identify exceptions | Exception records |
| Notification worker | Deliver customer updates | Delivery deduplication |

### Data model

| Entity | Important fields and constraints |
|---|---|
| Account | account_id, customer_id, currency, product_id, status, posted_minor, held_minor, version |
| Journal | journal_id, operation_id unique, business_date, posted_at, correction_of |
| Entry | journal_id, line_no unique within journal, ledger_account_id, side, amount_minor, currency |
| Hold | hold_id, account_id, amount_minor, state, operation_id unique, expiry policy |
| Operation | operation_id, actor_scope, idempotency_key, request_hash, state, external_ref |
| Interest accrual | account_id, period, rule_version, amount_minor, posting_operation_id; unique account and period |
| Outbox | event_id unique, journal_id, payload, created_at, delivery state |
| Reconciliation exception | evidence_id, operation_id, discrepancy, status, approval trail |

Money uses integer minor units; interest calculations use fixed-precision decimal arithmetic before rounding under a versioned rule. Every journal balances independently by currency. A transaction cannot update the cached authoritative balance without corresponding entries. A unique idempotency key is scoped to actor and operation type, and a changed payload under the same key is rejected. Retention of deduplication evidence must cover the retry and reconciliation horizon.

### API contracts (conceptual, synthetic only)

| Operation | Result |
|---|---|
| POST /accounts | Approved account identifier or pending review |
| GET /accounts/{id}/balance | Posted, held, available, version, as_of |
| POST /transfers | Operation ID and committed/pending/rejected status |
| POST /withdrawals | Durable operation ID and reservation status |
| GET /operations/{id} | Authoritative operation status |
| GET /accounts/{id}/statement | Cursor, entries, watermark and balances |

Authorization is checked for every resource, not merely at login. An account identifier is not proof of ownership. Requests include a synthetic amount and currency; mutations include an idempotency key. A response timeout is not a transaction status. Clients query the original operation rather than guessing its outcome.

## 08 — Data Flow

See `data-flow.md` for sequence diagrams. For an internal transfer, validate actor and account eligibility, lock both accounts in deterministic order, check available balance, insert operation and journal, write debit and credit entries, update balances and insert outbox in one transaction. Return success only after durable commit. For deposit liabilities, a debit decreases the payer liability and a credit increases the recipient liability. A transfer of 30 units from A (100) to B (20) yields A=70 and B=50; total liabilities remain 120.

For a confirmed external deposit of 50, debit the bank cash/clearing asset and credit the customer deposit liability. For an external withdrawal, reserve 30 first without a journal, submit the durable operation to the simulated rail, and keep the reservation while the outcome is uncertain. On confirmed success, debit customer liability and credit cash/clearing asset, consuming the hold atomically. On definitive failure, release the hold. A later contradictory external report becomes a reconciliation exception, not an automatic second posting.

Interest example: a fictional product with a constant eligible balance of 10,000 units and an illustrative annual simple rate of 3.65% on an Actual/365 basis accrues one unit for one day. Debit interest expense and credit customer deposit liability when posted. Real products may use different day-count, compounding, rounding and tax rules. A daily accrual record can accumulate fractional minor units until the configured posting date. Replaying a completed period must not create another journal.

Statements use ledger sequence and a snapshot watermark. Opening balance plus signed entries equals closing balance. Business date and actual posting timestamp are separate: a late correction is recorded at its real posting time and assigned a business date according to approved accounting policy, not silently backdated. Pagination must preserve a stable snapshot even as new transactions arrive.

## 09 — Failure Scenarios

| Failure | Safe behavior | Recovery evidence |
|---|---|---|
| API crash before commit | No journal visible | Transaction rollback |
| API crash after commit | Same result on retry | Operation and journal ID |
| Deadlock | Roll back and bounded retry | Database conflict metric |
| External timeout | Hold remains active | Original external reference |
| Broker unavailable | Outbox retained | Oldest unpublished event age |
| Duplicate event | Consumer no-op | Deduplication record |
| Interest worker crash | Resume unfinished periods | Unique period record |
| Replica lag | Route authoritative read or label history | Watermark |
| Quorum loss | Stop writes | Fencing epoch and quorum status |
| Reconciliation mismatch | Exception review | Evidence and approval trail |

Recovery must distinguish a technical failure from a financial rejection. A definitive insufficient-funds rejection can be returned immediately. An uncertain external outcome cannot safely be converted to a rejection simply to improve latency metrics. Operations staff need an exception queue with aging, ownership and evidence. They must not manually alter a balance to make a dashboard match. Corrections use approved compensating journals linked to the original record.

## 10 — Scaling

Scale stateless APIs horizontally and historical reads through projections. Benchmark the ledger using realistic contention, transaction size and durability settings. A single transactional domain is the initial choice because transfers between accounts require atomicity. Partition tables by account or time where supported, but do not assume physical sharding automatically preserves cross-account atomicity. If multiple write shards become necessary, use a proven distributed transactional database or an explicitly designed clearing protocol with durable intermediate state; the latter changes the atomic transfer contract and requires separate validation.

Hot accounts such as settlement accounts can serialize many transactions. Measure lock wait percentiles and use bounded queues, batching where accounting semantics permit, and appropriately partitioned clearing accounts with reconciliation. Never split a customer balance into independent spendable replicas without a proven allocation invariant. Reserve capacity for customer postings during interest runs and statement generation. Archive historical entries according to retention policy while preserving audit access and statement reconstruction.

For the notification workload, six workers provide 1,500 attempts/s. Doubling unique arrivals at the same retry ratio gives approximately 2,548 attempts/s and backlog growth of 1,048 attempts/s. Autoscaling should use oldest event age and sustained queue growth, not CPU alone. Financial posting and notification workers use separate resource pools so downstream delivery congestion cannot exhaust ledger connections.

## 11 — Trade-offs

| Choice | Benefit | Cost or limitation |
|---|---|---|
| ACID posting authority | Atomic balances and journals | Write coordination and contention |
| Authoritative balance reads | Correct spending decisions | Higher latency than cache |
| Async statement projection | Read scale | Freshness lag |
| Durable holds | Prevent conflicting spending | Funds temporarily unavailable |
| At-least-once events | Recoverable delivery | Deduplication required |
| Quorum replication | Fenced financial writes | Cross-region latency and reduced availability during partitions |
| Immutable corrections | Auditability | More complex history |

The design favors consistency for financial mutations and permits eventual consistency for explicitly derived views. A user may see a notification later than the transaction appears in their balance. This is acceptable if the interface explains the distinction. A distributed transaction coordinator is not introduced merely to make the diagram look sophisticated; it is justified only when the measured write bottleneck requires it.

## 12 — Cost

Illustrative monthly planning model, not a vendor quotation. Assume 730 hours/month and decimal GB. Prices are fictional unit rates used to demonstrate arithmetic.

| Resource | Calculation | USD/month |
|---|---|---:|
| API instances | 12 × 0.15 × 730 | 1,314 |
| Ledger nodes | 6 × 0.80 × 730 | 3,504 |
| Workers | 12 × 0.12 × 730 | 1,051.20 |
| Broker nodes | 3 × 0.25 × 730 | 547.50 |
| Hot journal storage | 648 × 0.12 | 77.76 |
| Event storage | 420 × 0.10 | 42 |
| Read egress | 200 × 30 × 0.08 | 480 |
| Monitoring allowance | Assumed | 800 |
| **Partial total** | | **7,816.46** |

This excludes account and index storage, backups, WAL, cross-region traffic, external rail fees, support, compliance, staffing and taxes. It is not a complete operating budget. Measure storage amplification and actual replication traffic before sizing. Increasing quorum node count or geographic distance may increase cost and commit latency. Cost optimization cannot remove required durability or audit controls.

## 13 — Security

Use strong authentication, resource-level authorization, least privilege, separation of duties, encryption in transit and at rest, managed keys, restricted service identities, signed and authenticated external messages, replay protection, request validation, rate limits, immutable audit evidence and monitored administrative access. Account freezes and closure rules must be enforced by the posting authority, not merely by the UI. Sensitive identifiers are masked in logs; synthetic fixtures are used for development and testing.

Customer onboarding and transaction monitoring are modeled as authorized compliance workflows. Requirements vary by jurisdiction and product; qualified reviewers must determine applicable KYC, AML, privacy, retention, consumer protection and operational resilience obligations. No real credentials, bank integrations or regulated activity are required for this educational case. Staff cannot approve their own high-risk correction requests. Audit records identify actor, reason, operation and approval without exposing unnecessary personal information.

## 14 — Observability

| Signal | Example alert or objective |
|---|---|
| Unbalanced journal count | Any nonzero value: critical |
| Negative available balance | Any unexpected value: critical |
| Posting p95 | Above 300 ms for sustained window |
| Lock wait and deadlocks | Rising contention versus baseline |
| Pending external operation age | Exceeds rail-specific review threshold |
| Outbox oldest age | Above 60 seconds during normal operation |
| Statement watermark lag | Exceeds freshness objective |
| Interest completion | Missed scheduled processing window |
| Reconciliation discrepancies | Unexplained amount or aging threshold |
| Quorum and fencing | Loss of write authority: critical |

Trace operation IDs across API, ledger, outbox and external orchestration. Separate rejected, pending and committed outcomes in dashboards. Use synthetic probes and aggregate metrics without logging credentials or full customer data. Test backup restoration and failover regularly; a successful backup job alone does not prove recoverability. Incident reviews should record customer impact, financial reconciliation results and corrective actions.

## 15 — Simulation

See `simulation-spec.md`. The simulation uses fictional balances and a deterministic event queue. Learners can compare naive read-then-write behavior with serialized posting, examine duplicate requests, observe hold lifecycle and simulate notification backlog. No actual bank connections are made. The primary learning goal is to explain why a financial invariant must survive failures even when availability or freshness degrades.

## 16 — Design Challenge

Design a bank with ten million accounts and the workload in Section 03. Show an atomic internal transfer, an external withdrawal with uncertain outcome, a daily interest job and a regional failover. Explain how statements remain reconcilable when projections lag. Calculate worker capacity and backlog recovery, then identify at least three assumptions requiring load testing. Deliver a component diagram, schema, sequence flows, failure matrix and cost model. Evaluate whether the proposed architecture preserves balanced journals, unique logical operations and nonnegative available balances. Do not claim actual banking compliance from an educational design.

## 17 — AI Interview

| Question | Expected reasoning |
|---|---|
| 1. Why is a bank balance not a cache value? | Authoritative ledger and transaction invariants |
| 2. How does an internal transfer commit? | Atomic debit, credit and balance update |
| 3. How do concurrent debits avoid overspending? | Locking or serializable isolation |
| 4. What happens after a lost commit response? | Idempotency and original operation lookup |
| 5. Why keep an uncertain withdrawal hold? | External outcome not yet established |
| 6. How is interest replay prevented? | Unique period and durable posting identity |
| 7. How are statements paginated? | Stable watermark and cursor |
| 8. Why use an outbox? | Atomic event intent with journal |
| 9. How do you scale hot accounts? | Contention measurement and safe partitioning |
| 10. How is regional split brain prevented? | Quorum and fencing |
| 11. How do you correct a wrong journal? | Approved linked compensating entry |
| 12. What proves recovery succeeded? | Invariants, reconciliation and restored service objectives |

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Account and posting journeys |
| Scalability | 15 | Workload and contention analysis |
| Reliability | 15 | Recovery and fencing |
| Latency and performance | 10 | Measurable service objectives |
| Data design and consistency | 15 | Balanced journals and atomic holds |
| Security | 10 | Authorization and audit controls |
| Cost efficiency | 10 | Transparent partial cost model |
| Trade-off justification | 10 | Consistency and availability decisions |
| Observability and operations | 5 | Metrics and reconciliation |
| **Total** | **100** | |

Score each dimension from 0 to 4: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum of (dimension score / 4 × dimension weight). Reviewer evidence and comments are required; no automatic perfect score is assigned.
