# CS-104 — Design UPI-like Payment System

> **Content status:** Educational reference design. This document proposes a generic interbank instant-payment network inspired by UPI; it does not claim to describe NPCI's private production architecture. All workloads, prices and service targets are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 104 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-104 |
| System name | UPI-like Payment System |
| Real-world reference | NPCI UPI (reference product, not asserted architecture) |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 104 |
| Difficulty | Advanced (proposed) |
| Short description | Interbank instant payment routing with durable transaction tracking and reconciliation |
| Primary users | Payers, beneficiaries, payment apps, participating banks, operations teams |
| Key concepts | VPA, payment switch, bank ledger, idempotency, reversal, settlement, reconciliation |
| Related component IDs | CMP-001 (Load Balancer); other IDs pending catalogue mapping |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

Domestic INR push payments between participating banks, alias resolution, transaction status and exception handling are in scope. QR codes are represented as synthetic payment requests. The simulator never connects to real banks or handles real credentials. Collect requests, international transfers, offline payments, credit products and exact scheme settlement rules are outside scope. Bank interfaces below are fictional contracts, not actual UPI message formats. The switch does not hold customer deposits. Banks own their account balances; interbank settlement is a separate obligation from customer posting. A trusted bank authentication boundary supplies an opaque authorization reference, never a PIN to the switch.

## 01 — Story

A customer wants to pay a merchant without knowing the merchant's bank account number. A payment app resolves the merchant's alias, displays the verified recipient and amount, and submits an authorized payment to an interbank switch. The switch coordinates the payer bank and beneficiary bank and reports the result. The customer may see a pending status if one participant is temporarily unreachable. A pending response is not proof that funds did not move.

Consider a fictional payment of INR 250 from account A at Bank P to account B at Bank Q. The payer bank checks authorization and available funds, records a debit once, and returns a durable reference. The beneficiary bank records a credit once. The switch records both confirmations before reporting success. A subsequent settlement process reconciles the obligations between banks; it does not debit the customer a second time. If the credit outcome is unknown, the switch queries the beneficiary bank instead of issuing a fresh transfer.

Actors include the payer, beneficiary, payment app or PSP, alias directory, switch, payer bank, beneficiary bank and reconciliation operator. Each has a distinct trust boundary. The app displays state but is not the financial authority. The directory resolves identifiers but cannot authorize transfers. The switch coordinates but cannot invent a bank posting. Operations staff investigate discrepancies through audited workflows rather than directly editing balances.

The central design problem is coordinating independent financial systems without assuming a distributed database transaction spans all banks. Correctness must survive duplicate requests, network delays, process crashes and delayed callbacks. Fast responses are desirable, but an accurate pending result is preferable to a misleading success or failure.

## 02 — Requirements

| ID | Functional requirement | Acceptance condition |
|---|---|---|
| FR1 | Resolve VPA | Return verified recipient reference and directory version |
| FR2 | Initiate authorized payment | Bind payer, beneficiary, amount and currency to authorization |
| FR3 | Route payer debit | One logical debit per transaction |
| FR4 | Route beneficiary credit | One logical credit per transaction |
| FR5 | Query status | Return durable state and reference |
| FR6 | Deduplicate requests | Same key and payload return same logical transaction |
| FR7 | Resolve uncertain outcomes | Query participant before deciding next action |
| FR8 | Reverse failed transfer | Reverse only confirmed debit with definitive non-credit evidence |
| FR9 | Reconcile | Compare switch records and bank reports |
| FR10 | Notify | Deliver versioned status events asynchronously |

| ID | Non-functional requirement | Proposed target |
|---|---|---|
| NFR1 | Availability | 99.95% monthly switch API availability |
| NFR2 | Latency | p95 internal initiation overhead under 150 ms, excluding bank calls |
| NFR3 | Correctness | No duplicate logical debit or credit |
| NFR4 | Durability | Acknowledged authoritative state survives single-zone loss |
| NFR5 | Scalability | Support calculated peak with headroom |
| NFR6 | Privacy | No raw PIN or full account details in logs |
| NFR7 | Recovery | Proposed regional RTO 15 minutes; no acknowledged state loss under quorum assumption |
| NFR8 | Auditability | Every state transition attributable and traceable |

Availability excludes neither bank failures nor pending transactions when measuring end-to-end completion: track those separately. A switch may be reachable while a bank is unavailable. Report initiation availability, completion rate and pending age as different indicators. Targets require load and disaster tests before any production claim.

## 03 — Scale

Assume 20 million active accounts, 20 million initiated transfers/day, 40 million alias lookups/day, 60 million status reads/day and 40 million notification events/day. Peak multiplier is five times the daily average. A day contains 86,400 seconds. Round capacity demand upward.

| Operation | Daily count | Peak/s |
|---|---:|---:|
| Initiation | 20,000,000 | 1,158 |
| Alias lookup | 40,000,000 | 2,315 |
| Status read | 60,000,000 | 3,473 |
| Notification | 40,000,000 | 2,315 |

Each successful transfer requires at least two bank posting operations. At peak, a conservative all-success assumption yields 2,316 posting requests/s before queries and reversals. Bank-specific limits matter more than aggregate capacity: a bank receiving 40% of payer traffic sees approximately 464 debit requests/s. Credit traffic may have a different distribution. Provision separate connection pools and admission limits per participant. A global spare capacity figure cannot guarantee that a particular bank is healthy.

For notification processing, use 2,315 rounded unique events/s and 10% additional delivery attempts. ceil(2315 × 1.1) = 2,547 attempts/s. Twelve workers at 250 attempts/s provide 3,000 attempts/s, leaving 453 attempts/s spare. These workers do not represent bank posting capacity. With a 30-second complete notification outage, backlog is 76,410 attempts; ideal drain time is ceil(76410/453) = 169 seconds. This ignores retry backoff and assumes stable demand after recovery.

At 1 KB per transfer record and 2 KB of state history per transfer, daily authoritative metadata is 60 GB (decimal units). Thirty days with three copies require 5.4 TB, excluding indexes and backups. Forty million notification records at 1 KB each require 840 GB for seven days with three copies. Long-term audit retention must follow applicable obligations; these windows are sizing examples, not retention policy. At 2 KB per status response, 60 million reads transfer 120 GB/day before protocol overhead.

## 04 — Naive Architecture

![V1](architecture.png)

A single application accepts requests, resolves aliases from a database and calls two simulated banks synchronously. It stores transaction state in a relational table. This is a useful teaching prototype because the complete flow can be traced in one process. Use unique transaction identifiers, a durable state record before contacting a bank, and participant-side deduplication even at this stage. A database rollback cannot undo a bank operation already committed externally.

The prototype should expose a status endpoint so that a client timeout does not cause the user to create another transfer. A local test can inject a crash after debit acknowledgement but before credit dispatch. On restart, the application must recover the persisted state and query the debit outcome when necessary. This demonstrates why simply wrapping two HTTP calls in a database transaction is insufficient.

## 05 — Problems

| Problem | Consequence | Design response |
|---|---|---|
| Lost bank response | Unknown debit or credit | Durable operation ID and status query |
| Duplicate client request | Potential duplicate transfer | Scoped idempotency key and payload hash |
| Single application | Outage affects all traffic | Replicated stateless API |
| Slow bank | Exhausted shared connections | Participant bulkheads and bounded queues |
| Stale alias | Incorrect recipient risk | Versioned resolution bound to authorization |
| Late callback | State regression | Version checks and legal transition table |
| Regional partition | Competing coordinators | Quorum ownership and fencing |

A common misconception is that a timeout means failure. The remote participant may have committed before its response was lost. Another misconception is that a broker guarantees exactly-once financial effects. Brokers may redeliver messages; the bank must deduplicate the logical operation atomically with posting. Finally, caching is suitable for directory and display reads but not for deciding whether an account has enough money. Only the bank's authoritative transaction can enforce that condition.

## 06 — Architecture Evolution

### V1 — Transactional prototype

Keep the application and transaction store together while learning the payment lifecycle. Use synthetic bank adapters with explicit outcome states. The design is simple but has limited availability and poor isolation between slow participants.

### V2 — Replicated API

![V2](architecture-v2.png)

Introduce a load balancer, stateless API replicas, directory cache and read replicas. Keep transaction mutations on the authoritative database. Read replicas can serve history but may lag; status requests immediately after initiation should use the authority or a version-aware read. Directory cache entries carry expiry and version. A changed recipient binding requires fresh confirmation rather than silently rerouting an authorized payment.

### V3 — Durable orchestration

![V3](architecture-v3.png)

Persist transfer state and operation intents before dispatch. A transactional outbox publishes state changes to a broker. A coordinator resumes interrupted work using durable operation identifiers. Bank adapters expose posting and status-query interfaces. Separate notification workers consume committed events; notification failure cannot reverse a payment. A periodic recovery scan finds operations that have not progressed within their expected interval.

### V4 — Specialized payment switch

![V4](architecture-evolved.png)

Separate alias resolution, transaction authority, participant adapters, reconciliation and notification delivery. Participant adapters isolate connection pools, quotas and failure policies. The coordinator advances a transaction only after authoritative evidence. Reconciliation compares bank records with switch operations and produces exception cases. An operator can approve a permitted corrective operation through an audited workflow, but cannot mark a transfer successful without evidence of both postings.

### V5 — Regional resilience

![V5](architecture-global.png)

Route each transaction to one authoritative home partition with quorum replication. A replacement owner obtains a higher fencing epoch before dispatching operations. Participant deduplication remains essential because a previously dispatched request may still arrive after failover. Regional replicas serve non-authoritative reads with explicit freshness. If quorum is lost, pause new financial mutations rather than create conflicting histories. Recovery resumes existing operations with their original identifiers.

## 07 — Components

| Component | Responsibility | State ownership |
|---|---|---|
| Load balancer (CMP-001) | Distribute API traffic | None |
| API service | Validate requests and authenticate app | Request context |
| Alias directory | Resolve versioned recipient binding | Alias mapping |
| Coordinator | Advance legal transaction states | Transaction authority |
| Transaction database | Store operations and outbox atomically | Switch state |
| Bank adapter | Translate fictional participant contracts | Connection and attempt metadata |
| Payer bank | Authorize and post debit | Payer account ledger |
| Beneficiary bank | Post credit | Beneficiary account ledger |
| Broker | Deliver committed events | Event retention |
| Reconciliation | Compare independent evidence | Exception cases |
| Notification workers | Deliver status events | Delivery receipts |

Only CMP-001 is mapped to the existing component catalogue. Other names are conceptual components, not invented catalogue identifiers.

### Data model

| Entity | Key fields | Constraint |
|---|---|---|
| Alias | alias, recipient_ref, version, status | Unique active alias |
| Transfer | transfer_id, payer_ref, recipient_ref, amount_minor, currency, state, version | Immutable payment terms after authorization |
| Idempotency | app_id, key, payload_hash, transfer_id | Unique app_id + key |
| Operation | transfer_id, kind, operation_id, outcome, bank_ref | Unique transfer_id + kind |
| Outbox | event_id, transfer_id, version, payload | Atomic with state change |
| Exception | case_id, transfer_id, evidence, resolution | Audited transitions |

Store amounts as integer minor units. INR 250 is 25,000 paise. Never use floating point for balances. Bank references are opaque. Keep the transfer state and operation history separate so that multiple transport attempts can refer to one logical operation. An operation may be dispatched repeatedly only under the same identifier and a participant contract that guarantees deduplication; otherwise query or escalate. Retain deduplication evidence for the full permitted replay window and prevent expired identifiers from silently creating new operations.

## 08 — Data Flow

See `data-flow.md` for sequence diagrams. The fictional API accepts POST /transfers with an idempotency key, immutable amount and currency, resolved recipient reference and opaque authorization reference. GET /transfers/{id} returns status only to authorized parties. POST /aliases/resolve accepts a synthetic alias. The API rejects reuse of a key with a different payload. A successful HTTP initiation response means the transfer was durably accepted, not necessarily completed.

The coordinator persists DEBIT_PENDING and the debit operation before contacting the payer bank. On confirmed debit it persists DEBIT_CONFIRMED and then CREDIT_PENDING with the credit operation. A confirmed credit permits SUCCEEDED. Definitive debit rejection permits FAILED_NO_DEBIT. A confirmed debit followed by definitive non-credit evidence permits REVERSAL_PENDING. Only a confirmed reversal permits REVERSED. Unknown outcomes remain pending; a reconciliation case can be opened without changing financial truth. A late contradictory report is quarantined for investigation rather than blindly applied.

For an illustrative transfer of 25,000 paise, the payer bank debits its customer deposit liability and credits a clearing payable. The beneficiary bank debits a clearing receivable and credits its customer deposit liability. These are illustrative bank accounting entries, not NPCI accounting rules. Each bank journal balances independently. Settlement later clears interbank obligations against settlement assets according to the applicable scheme. A reversal uses compensating entries, not deletion of history. A successful transfer is not reversed simply because a notification fails.

The bank authentication reference must bind the exact payment terms and be single-use or safely replayable for the same transaction. The switch never receives a raw PIN. A status event contains a transfer identifier, state and monotonically increasing version; consumers ignore older versions and retrieve authoritative state if a gap is detected.

## 09 — Failure Scenarios

| Failure | Required behavior |
|---|---|
| Debit response lost | Keep debit pending; query original operation |
| Credit response lost | Keep credit pending; do not reverse based on timeout |
| Definitive credit rejection | Start reversal only with reliable non-credit evidence |
| Reversal response lost | Query reversal; do not report restored funds prematurely |
| Broker unavailable | Preserve outbox; resume publication after recovery |
| Duplicate callback | Deduplicate and enforce legal transitions |
| Directory unavailable | Reject new unresolved transfers; existing bound transfers may continue |
| Quorum unavailable | Stop new authoritative mutations |

A definitive non-credit response must guarantee that the original credit cannot subsequently commit. If the participant cannot provide that guarantee, automatic reversal is unsafe and the case remains pending for reconciliation. This prevents the beneficiary receiving money while the payer also receives a reversal. The same principle applies to an ambiguous debit: a new debit identifier could charge twice.

A recovery worker uses a bounded schedule with jitter and participant-specific limits. It queries aged operations, records evidence and advances only permitted transitions. Escalation deadlines are operational targets, not permission to assume failure. Reconciliation compares transfer ID, operation kind, amount, currency and bank reference; mismatches require investigation. Reports can arrive late, so distinguish missing evidence from confirmed disagreement.

## 10 — Scaling

Partition transaction state by transfer ID and route all state transitions for a transfer to its owner. This distributes independent transfers without sacrificing per-transfer serialization. Bank account contention is handled by the bank ledger, not by hashing transfers at the switch. A popular merchant may receive many credits; its bank must manage account-level contention and durable posting. Do not assume that adding switch workers solves bank-side hot accounts.

Use bounded per-bank queues and circuit breakers to isolate slow participants. Admission control should reject or defer new requests before accepting them durably when capacity is exhausted. Already accepted transfers must remain recoverable. Prioritize status queries and resolution of existing financial operations over optional notifications during an incident. A participant outage should not block unrelated bank pairs.

Cache alias lookups with short TTL and version validation. Cache only display-safe status information, with version and freshness indicators. Keep authoritative state transitions transactional. Scale notification workers independently using queue age and measured throughput. The proposed twelve workers have 15.1% spare capacity relative to total capacity at default load; loss of two workers leaves 2,500 attempts/s, slightly below demand. This reveals that the default pool is not N+2 resilient. Provision fourteen workers if that resilience is required, subject to testing.

Regional failover requires an explicit ownership protocol, not DNS changes alone. A quorum-backed owner lease and fencing epoch prevent stale coordinators from advancing state. The bank still deduplicates original operation identifiers. If a bank cannot validate fencing, restrict dispatch through the current owner and rely on participant deduplication for already in-flight requests. Validate recovery using crash tests at every external-call boundary.

## 11 — Trade-offs

| Decision | Alternative | Rationale |
|---|---|---|
| Durable coordinator | Synchronous call chain only | Recover after partial completion |
| Pending on uncertainty | Immediate failure | Avoid false failure and duplicate debit |
| Bank-owned balances | Switch wallet | Preserve interbank role boundaries |
| Quorum ownership | Unrestricted multi-region writes | Prevent conflicting state |
| Async notifications | Inline delivery | Isolate non-financial failures |
| Versioned directory | Unbounded cache | Reduce stale recipient risk |

The system favors financial correctness over immediate completion when evidence is missing. This may increase pending duration, but avoids presenting an unverified result. Strong consistency is required for state transitions and operation identity, while notifications and analytics can be eventually consistent. A single global transaction database simplifies coordination but adds latency and limits regional autonomy. Partitioned ownership improves scale but introduces routing and failover complexity. The proposed design does not attempt atomic cross-bank commits because independent participants may not support a shared transaction protocol.

## 12 — Cost

The following monthly estimate is a partial educational infrastructure budget, not a provider quote. Decimal GB are used consistently.

| Item | Assumption | Monthly USD |
|---|---|---:|
| API and coordinator | 40 instances × $100 | 4,000 |
| Notification workers | 12 × $80 | 960 |
| Transaction storage | 5,400 GB × $0.10 | 540 |
| Event storage | 840 GB × $0.10 | 84 |
| Status response transfer | 3,600 GB × $0.05 | 180 |
| Database compute | Assumed allocation | 5,000 |
| Monitoring and reconciliation | Assumed allocation | 2,000 |
| **Total** | | **12,764** |

This excludes participant infrastructure, network connectivity contracts, compliance, staff, backups, disaster recovery duplication and settlement costs. Storage assumes steady-state retained windows; longer retention increases cost. Notification capacity must be benchmarked against actual destination latency. A low cost estimate is not a reason to remove reconciliation or audit controls. Cost per initiated transfer in this partial model is $12,764 / 600 million = approximately $0.0000213, not a transaction fee or commercial pricing recommendation.

## 13 — Security

Use authenticated participant channels, encryption in transit and at rest, scoped service identities, key rotation and audited access. Treat alias lookup as sensitive because it can reveal personal information; return only the minimum recipient confirmation data and apply abuse controls. Bind authorization to immutable payment terms. Never log raw PINs, authentication secrets or complete bank account identifiers. Use synthetic identities and fake authorization references in all educational examples.

The system should detect suspicious transaction patterns and support review without exposing detection thresholds or private customer data. Apply least privilege to operations staff, require approval for corrective financial actions, and preserve tamper-evident audit history. Customer-facing status must be accurate and avoid misleading prompts to repeat a pending payment. Regulatory obligations, transaction limits, authentication rules and data residency requirements must be checked against current applicable NPCI and RBI rules before production use. This document does not establish compliance or specify live integration credentials.

## 14 — Observability

Track initiation rate, completion rate, pending age by state and bank, participant latency, definitive rejection rate, ambiguous outcome rate, duplicate operation count, reconciliation mismatches, outbox lag and notification queue age. Separate business declines from infrastructure errors. Use correlation IDs across switch and participant records without exposing sensitive account data. Record state version and operation ID in structured logs. Alert on any illegal state transition or confirmed duplicate posting; investigate immediately.

Proposed alerts include p95 internal overhead above 150 ms for five minutes, notification queue age above 60 seconds, and sustained growth in pending operations for a participant. These are illustrative operational thresholds, not scheme requirements. Dashboards should distinguish customer completion from notification delivery. A successful notification is not evidence of a successful payment. Reconciliation dashboards should show unmatched counts and amounts by currency and participant, with aging buckets and evidence links. Test alerts using synthetic failures and document the recovery runbook.

## 15 — Simulation

See `simulation-spec.md`. The simulator has two independent panels: a deterministic transfer state machine and a notification queue. Use fictional accounts with integer balances and operation IDs. The state machine demonstrates debit, credit, pending outcomes and confirmed reversal. The queue model demonstrates worker capacity and recovery without changing financial state. Default demand is 2,547 attempts/s, capacity 3,000 and spare 453. A 30-second outage produces 76,410 queued attempts and ideal recovery takes 169 seconds.

The learner can vary event volume, peak multiplier, retry overhead and worker count. They can also inject lost responses and duplicate messages into the synthetic transfer. A lost response must not change the underlying bank posting. Display both the bank's simulated truth and the switch's observed state to make uncertainty visible. Assert that each operation posts at most once, each journal balances, and success requires confirmed debit and credit. No real payment API or credentials are used.

## 16 — Design Challenge

Design a system that handles twice the default initiation traffic while one participant is temporarily unavailable. Preserve correctness for accepted transfers and explain how admission control isolates the affected bank. Calculate the new notification demand if event volume doubles, choose a worker count with headroom and explain why that count does not guarantee bank capacity. Demonstrate recovery after a lost credit response without issuing a duplicate credit or unsafe reversal.

Deliver a component diagram, state transition table, capacity calculation, API contract and failure matrix. Explain the evidence needed before marking a payment successful or reversed. Identify which data can be cached and which must remain authoritative. Include a reconciliation plan and privacy considerations. Evaluation should reward correctness and explicit assumptions rather than matching an undocumented real-world implementation.

## 17 — AI Interview

1. Why is a UPI-like switch different from a digital wallet? — Banks own balances; the switch coordinates transfers.
2. Why is a timeout not a definitive failure? — The remote posting may already have committed.
3. How do you prevent duplicate debit? — Stable operation ID and atomic participant deduplication.
4. What makes a reversal safe? — Confirmed debit and definitive non-credit evidence.
5. How do you handle a changed VPA mapping? — Bind the verified version to authorization; reconfirm changes.
6. Why separate notification workers? — Delivery failure must not alter financial state.
7. How do you isolate a slow bank? — Per-participant pools, queues and admission control.
8. Why use integer minor units? — Avoid rounding errors in monetary arithmetic.
9. How do you recover after coordinator crash? — Durable intents, original IDs and status queries.
10. What does reconciliation compare? — Independent records, references, amounts and outcomes.
11. How do you prevent split brain? — Quorum ownership, fencing and participant deduplication.
12. What is the difference between customer credit and settlement? — Customer posting and interbank obligation clearance are distinct.

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Payment journeys and constraints |
| Scalability | 15 | Peak demand and participant isolation |
| Reliability | 15 | Recovery and reconciliation |
| Latency and performance | 10 | Internal latency budget and caching |
| Data design and consistency | 15 | Operation identity and state transitions |
| Security | 10 | Authentication boundaries and audit |
| Cost efficiency | 10 | Explicit partial cost model |
| Trade-off justification | 10 | Correctness versus availability |
| Observability and operations | 5 | Pending age and reconciliation metrics |
| **Total** | **100** | |

Scoring: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum of (dimension score / 4 × dimension weight). Require reviewer evidence; do not treat the score as a production certification.
