# CS-105 — Design Digital Wallet

> **Content status:** Educational reference design. This document proposes a generic stored-value digital wallet, not any vendor's private production architecture. Workload, pricing and performance figures are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 105 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-105 |
| System name | Digital Wallet |
| Real-world reference | Generic stored-value wallet |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 105 |
| Difficulty | Advanced (proposed) |
| Short description | Maintain stored-value balances and safely move value between accounts |
| Primary users | Wallet holders, merchants, support and finance operators |
| Key concepts | Ledger, holds, idempotency, concurrency, reconciliation, projections |
| Related component IDs | CMP-001 (Load Balancer); other mappings pending |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

All accounts, money and external providers are synthetic. Use one currency per wallet, integer minor units and a nonnegative available balance. Support confirmed top-ups, internal transfers, merchant holds and captures, refunds and withdrawals. Exclude credit, interest, foreign exchange, cryptocurrency, real provider integration and licensing implementation. Unlike CS-104, the wallet owns its customer liability ledger; unlike CS-102, merchant marketplace disputes are not a primary subsystem. CS-108 and CS-109 can explore ledger and accounting internals separately.

## 01 — Story

A fictional customer, A, starts with 100 units of confirmed wallet value. The wallet shows a posted balance of 100 and available balance of 100. A merchant checkout for 30 creates a hold, leaving posted balance unchanged but reducing available balance to 70. When the merchant captures the full amount, the hold is consumed and a balanced journal moves 30 units of liability from A to the merchant. A now has posted and available balances of 70. If checkout expires instead, the hold is released and available balance returns to 100. A hold is a reservation, not a second monetary balance.

A transfers 20 units to another fictional wallet B. Both balances change in one transaction. If the network loses the response, the operation remains committed; a repeat request with the same key retrieves the original result. A different request with the same key is rejected. The recipient does not depend on a notification to receive the funds. Notifications describe committed facts rather than causing them.

External funding introduces a different boundary. A top-up request for 50 may be acknowledged by the wallet before the simulated provider confirms the credit. Until confirmation, the amount is pending and cannot be spent. A withdrawal reserves existing value before submission. An ambiguous provider result leaves the reservation active until reconciliation establishes the outcome. A support operator can inspect the operation history and explain the difference between posted, held and available amounts without changing them directly.

## 02 — Requirements

| ID | Functional requirement | Acceptance condition |
|---|---|---|
| FR1 | Wallet creation and status | Unique owner/currency wallet; restricted status enforced |
| FR2 | Balance and history | Posted, held and available displayed separately |
| FR3 | Confirmed top-up | One journal per confirmed external operation |
| FR4 | Internal transfer | Atomic debit and credit |
| FR5 | Merchant reservation | Hold cannot exceed available balance |
| FR6 | Capture or release | Exactly one terminal hold transition |
| FR7 | Withdrawal | Reserve before external submission; reconcile uncertainty |
| FR8 | Refund | Bound cumulative refunds by original capture |
| FR9 | Notifications | Durable asynchronous events with stable identifiers |
| FR10 | Reconciliation | Compare journals, balances and external records |

| ID | Non-functional requirement | Proposed target |
|---|---|---|
| NFR1 | Internal transfer latency | p95 below 300 ms in home region |
| NFR2 | Balance read latency | p95 below 150 ms |
| NFR3 | API availability | 99.95% monthly eligible requests |
| NFR4 | Financial integrity | Zero unbalanced committed journals |
| NFR5 | Durability | No acknowledged journal loss within quorum fault model |
| NFR6 | Security | Ownership and role checks on every protected operation |
| NFR7 | Recovery | 15-minute regional recovery target when quorum survives |
| NFR8 | Notification freshness | p95 under 10 seconds at normal load |

These are targets, not benchmark results. Business declines are distinguished from infrastructure failures. An accepted pending operation is not counted as a successful completed transfer. Measure completion latency separately for external operations. During a partition the authority rejects mutations rather than risk conflicting debits. The service can still show clearly labeled stale history when safe; it must not imply a stale balance is spendable.

## 03 — Scale

Assume 8 million active accounts and the following daily volumes. Peak capacity is ceil(daily volume / 86400 × 5). These are synthetic planning figures.

| Operation | Daily volume | Peak/s |
|---|---:|---:|
| Internal transfers | 4,000,000 | 232 |
| Merchant captures | 3,000,000 | 174 |
| Top-ups | 1,000,000 | 58 |
| Withdrawals | 500,000 | 29 |
| Refunds | 200,000 | 12 |
| Balance/history reads | 80,000,000 | 4630 |
| Notification events | 20,000,000 | 1158 |

The five monetary operation types total 8.7 million per day. Assuming two journal lines of 400 bytes each, raw journal storage is 6.96 GB/day, or 626.4 GB for 30 days with three copies. This excludes additional clearing journals, indexes, holds, backups and audit records. Notification payloads at 1 KB require 20 GB/day or 420 GB for seven days with three copies. Retention windows here describe hot capacity only, not legal requirements.

Notification attempts include 10% extra work: ceil(1158 × 1.1) = 1274/s. Six workers at 250 attempts/s provide 1500/s and 226/s spare capacity. A complete 30-second outage creates 38,220 attempts of backlog. Ideal recovery is ceil(38220 / 226) = 170 seconds. This fluid approximation assumes constant arrival and immediate restoration, not a guarantee about individual notification latency. Ledger throughput must be measured independently using realistic contention, durable commits and replication. At 2 KB per read response, daily read egress is 160 GB before protocol overhead.

## 04 — Naive Architecture

![V1](architecture.png)

A single application handles authentication, wallet operations and reads. A relational database contains wallet rows, holds, operations and journals. A transfer locks the two wallets in stable identifier order, checks the sender's available amount, writes a balanced journal and updates both balances atomically. The prototype is deliberately small so students can trace each invariant. Provider requests are issued only after a durable operation record exists; a database lock must not remain held across a network call.

A naive alternative that reads a balance, calculates a new value in application memory and writes it later is unsafe under concurrency. Two requests can observe the same initial balance and each believe sufficient funds exist. A cache does not fix this race. The initial design therefore already requires transactional correctness, even before adding distributed components. The database is the authority, not the application process or the notification system.

## 05 — Problems

A single process limits throughput and couples slow external calls to user-facing work. A database outage prevents financial mutations. Synchronous notification delivery increases latency and can produce ambiguous client outcomes when a message fails after commit. A read replica may lag and cannot safely authorize spending. Hot merchant wallets create lock contention even when total traffic is modest. A provider may accept a withdrawal but lose the response, making immediate release of reserved funds unsafe.

Operational risks include duplicate callbacks, delayed events, mismatched currency, stale ownership after failover and manual corrections without evidence. Financial errors are not resolved by silently rewriting balances. Every correction must be an authorized compensating journal tied to a documented exception. An architecture that scales requests but cannot reconstruct balances after a failure is incomplete.

## 06 — Architecture Evolution

### V2 — Replicated application

![V2](architecture-v2.png)

A load balancer distributes requests across stateless API instances. The transactional authority remains shared, with replicated storage. History reads can use replicas when the response carries a freshness watermark. A just-completed transfer can return its committed version; a subsequent read requiring that version goes to the authority if the replica has not caught up. Connection pools and bounded concurrency protect the database from bursts.

### V3 — Durable asynchronous work

![V3](architecture-v3.png)

Insert an outbox event in the same transaction as the journal. A relay publishes events to a durable broker and marks delivery progress. If the relay crashes after publishing but before recording progress, the event may be published again. Consumers deduplicate using event identity. External funding and withdrawal operations have durable state and a recovery scanner; notifications never change balances. A dead-letter queue preserves failed notification work for controlled replay.

### V4 — Specialized wallet authority

![V4](architecture-evolved.png)

Separate wallet authority, funding orchestration, reconciliation and read projections. The wallet authority owns balance rows, holds, journal entries and operation uniqueness. The funding orchestrator maintains external references and sends verified outcome commands to the authority. Reconciliation compares internal records against synthetic provider reports and opens exceptions. The projection service builds history views and notification consumers deliver messages. These services may be independently deployed, but splitting deployment does not permit independent commits of the two sides of an internal transfer.

### V5 — Regional resilience

![V5](architecture-global.png)

Route mutations to the current ledger owner. Quorum replication and fencing ensure an old owner cannot continue committing after failover. Regional read replicas serve permitted stale reads with freshness metadata. If quorum is lost, reject new mutations and retain durable pending work for later recovery. Cross-region latency and availability depend on placement; the diagram is a conceptual deployment, not a promise of zero downtime.

## 07 — Components

| Component | Responsibility | Authority |
|---|---|---|
| API and load balancer | Authentication, routing, admission | None for balances |
| Wallet authority | Atomic postings, holds, status checks | Financial state |
| Transactional database | Journals, balances, operations, outbox | Durable source of truth |
| Funding orchestrator | External operation lifecycle | Provider reference state |
| Reconciliation | Compare reports and raise exceptions | No direct balance edits |
| Broker and relay | Durable event transport | No financial authority |
| Read projection | History and display summaries | Derived state |
| Notification worker | Deliver committed facts | Delivery state only |

### Data model

| Entity | Key fields and constraints |
|---|---|
| Wallet | wallet_id, owner_id, currency, status, posted, held, version; unique owner/currency |
| Operation | operation_id, actor, type, idempotency_key, request_hash, state; unique actor/type/key |
| Journal | journal_id, operation_id, posting_type, currency; unique operation/posting_type |
| JournalLine | journal_id, line_no, account_id, debit, credit; nonnegative and one side only |
| Hold | hold_id, wallet_id, amount, state, expires_at, purpose |
| Capture | capture_id, hold_id unique, amount, refunded, refund_reserved |
| ProviderOperation | operation_id, provider_ref unique, state, last_checked |
| Outbox | event_id, aggregate_id, version, payload, published_at |

All amounts use checked integer arithmetic. Customer wallet balances represent liabilities: a debit reduces liability and a credit increases it. Each journal balances per currency. The posted balance is maintained transactionally with journal lines and can be reconstructed from opening entries plus subsequent postings. Available = posted − active holds. Held is a transactional summary of active reservations, not an independent source of funds. A restricted wallet can receive or release funds only according to explicit policy; status checks belong inside the authority transaction.

### API contracts

| Endpoint (conceptual) | Contract |
|---|---|
| GET /wallets/{id}/balance | Owner-scoped; returns posted, held, available, version |
| POST /transfers | Sender, recipient, currency, amount, idempotency key |
| POST /holds | Wallet, merchant, amount, expiry, key |
| POST /holds/{id}/capture | Full capture only in this model; key |
| POST /holds/{id}/release | Conditional active-to-released transition |
| POST /topups | Durable pending operation; synthetic provider only |
| POST /withdrawals | Reserve funds before submission |
| POST /refunds | Capture reference, amount, key |
| GET /operations/{id} | Authorized status and committed result |
| GET /wallets/{id}/history | Stable cursor and freshness watermark |

The server binds the key to a canonical request hash and authenticated actor. Reuse with different content returns a conflict. A pending response includes an operation reference. A retry after an ambiguous response retrieves or resumes the same logical operation. Operation uniqueness must survive the entire permitted retry window; archival must not reopen old keys accidentally. No endpoint accepts a client-provided authoritative balance.

## 08 — Data Flow

### Internal transfer

Authenticate the actor, validate amount and currency, then start a transaction. Resolve the operation key and lock both wallet rows in stable order. Check status and available balance, insert a journal with equal debit and credit, update both posted balances and versions, persist the result and outbox, and commit. Only after commit acknowledge success. A duplicate request returns the stored result. A serialization failure may retry the same logical operation with bounded backoff.

For a transfer of 20 from A to B, debit A liability 20 and credit B liability 20. If A begins with 100 and B with 0, the resulting posted balances are 80 and 20. Total wallet liability remains 100. A hold of 30 on A would make available 50 after this transfer, provided the hold was already active. The transfer must not consume reserved funds.

### External funding and withdrawal

A confirmed top-up debits the appropriate clearing asset and credits wallet liability. A withdrawal first creates a hold and durable provider operation. On definitive success, consume the hold, debit wallet liability and credit the clearing asset in one local transaction. On definitive failure, release the hold without a monetary journal. Unknown outcomes remain pending. This simplified clearing model assumes provider confirmation represents the defined posting milestone; later cash settlement can require separate journals outside the capacity estimate.

### Merchant capture and refund

Capture locks the hold and wallet, checks active state and expiry using authoritative time, consumes the hold and moves liability to the merchant wallet. Expiry and capture use conditional transitions so only one wins. Refunds lock the original capture and merchant wallet, enforce remaining refundable amount and available merchant funds, and post the reverse liability movement. Insufficient merchant funds produce a pending/manual-review or declined refund under this simplified policy, not a fabricated credit. See data-flow.md for sequence diagrams.

## 09 — Failure Scenarios

| Failure | Expected handling |
|---|---|
| Concurrent spending | Serialize balance checks and postings |
| Lost transfer response | Return original committed result on retry |
| Capture versus expiry | One conditional terminal transition |
| Unknown top-up | Do not credit spendable balance |
| Unknown withdrawal | Retain reservation and reconcile |
| Duplicate provider callback | Deduplicate operation and posting type |
| Broker outage | Retain committed outbox |
| Stale replica | Route version-sensitive read to authority |
| Regional partition | Fence old owner; reject unsafe writes |
| Reconciliation mismatch | Open audited exception |

Consider simultaneous debits of 80 and 40 from an available balance of 100. Whichever commits first changes the amount observed by the other; both cannot succeed. If a withdrawal for 80 has an unknown result, the remaining available amount is 20 until the outcome is resolved. Releasing the hold merely because a timeout elapsed would violate the spending invariant. Recovery must query the original simulated provider reference, not create an unrelated new operation.

## 10 — Scaling

Scale stateless APIs and read projections independently. Partition history by wallet and time, using cursor pagination over a stable ordering such as committed sequence and journal identifier. Cache immutable pages, not spending decisions. Separate read and mutation quotas and bound queue depth. Monitor lock waits and aborts by account to identify skew rather than relying on average throughput.

Start with one logical transactional authority. If writes exceed measured capacity, use a distributed transactional database with atomic cross-partition operations or a separately specified clearing protocol. A pair of independent shard commits is not an atomic transfer. Hot merchant wallets may use payable subaccounts, but spending across them requires an authoritative reservation and consistent total. Benchmark the trade-off between contention reduction and reconciliation complexity. Keep notification capacity independent of ledger capacity and scale workers on oldest event age as well as queue depth.

## 11 — Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Strong consistency | Prevents conflicting debits | Quorum and lock latency |
| Immutable journals | Audit and reconstruction | Storage and correction complexity |
| Holds | Protect reserved funds | Temporarily unavailable value |
| Confirmed funding only | Avoids unconfirmed spendable credit | Delayed availability |
| Async projections | Scalable reads and notifications | Lag and duplicates |
| Regional ownership | Clear write authority | Remote latency and partition unavailability |

A wallet is not simply a payment history database. Its balance is an obligation to the holder, and every accepted movement must preserve that obligation. Strong consistency is necessary at the spending boundary, while notifications and history may tolerate bounded lag. Choosing a single logical authority simplifies correctness but concentrates operational responsibility. Splitting services should follow measured bottlenecks, not a desire to maximize component count.

## 12 — Cost

Illustrative monthly infrastructure budget in USD, not vendor quotes:

| Item | Calculation | USD/month |
|---|---|---:|
| API compute | 24 × 100 | 2400 |
| Ledger compute | 12 × 350 | 4200 |
| Notification workers | 6 × 100 | 600 |
| Other workers | 10 × 100 | 1000 |
| Journal hot storage | 626.4 GB × 0.10 | 62.64 |
| Event storage | 420 GB × 0.10 | 42 |
| Broker and cache | Assumed | 1600 |
| Observability and backup | Assumed | 1800 |
| **Total** | | **11704.64** |

This partial estimate excludes provider fees, network egress, compliance staffing, support, taxes, additional journals and long-term retention. Compute quantities are illustrative and require benchmarking. Compare cost per successful operation and per retained journal, not merely per API request. A cheaper deployment that loses acknowledged transactions is not an acceptable optimization.

## 13 — Security

Enforce authenticated ownership and role checks for every wallet and operation. Bind consent to recipient, amount and currency. Protect credentials and sensitive data with encryption, least privilege and secret rotation. Use synthetic provider tokens only in the exercise. Never log secrets or full payment credentials. Administrative corrections require documented evidence, separation of duties and immutable audit records. Risk controls should include rate limits, review of anomalous activity and accessible appeal mechanisms. Provider callbacks require authenticated origin, replay protection and state validation. Real deployment would require jurisdiction-specific professional compliance review; this document is not a licensing or compliance assessment.

## 14 — Observability

Track request latency, business declines, technical failures, lock waits, transaction aborts, journal imbalance count, negative available balances, hold age, pending provider operation age, outbox lag, notification lag and reconciliation differences. Any unbalanced journal or unauthorized negative available balance is a critical invariant violation. Correlation IDs connect operation, journal and provider references without exposing personal data. Recovery drills reconstruct balances from journals, compare active holds, replay outbox events and test fencing. Measure p95 and p99 latency under contention. A successful notification does not establish successful financial posting.

## 15 — Simulation

The companion simulation uses fictional wallets and a separate notification queue. Default unique event rate is 1158/s, retry overhead 10%, six workers at 250 attempts/s and a 30-second outage. The queue accumulates 38,220 attempts and ideally recovers in 170 seconds. Display posted, held and available balances, operation state, journal lines, queue depth and invariant checks. Users can explore duplicate transfers, concurrent debits, capture/expiry races and ambiguous provider outcomes. No real funds, credentials or integrations are required.

## 16 — Design Challenge

Given wallet A with 100 units and B with zero, design two simultaneous reservations of 70 and 50. Explain why both cannot succeed. Capture the successful reservation while an expiry worker runs and show the resulting journal and hold state. Then model an unknown withdrawal outcome and explain why funds remain reserved. Provide a diagram, data model, idempotency contract, recovery plan and measurable acceptance tests. Explain how your design changes when the two wallets belong to different partitions. Evaluate financial correctness before optimizing latency.

## 17 — AI Interview

1. What is posted versus available balance? — Available subtracts active holds from posted value.
2. Why are holds not monetary journals? — They reserve spending capacity without moving liability.
3. How is double spending prevented? — Atomic authoritative checks and mutations.
4. What happens after a lost transfer response? — Retrieve the original operation result.
5. Why use integer minor units? — Avoid floating-point rounding errors.
6. Can a cached balance approve spending? — No, only the authority can.
7. How do capture and expiry race? — A conditional transition permits one winner.
8. What happens to an unknown withdrawal? — Retain the hold and reconcile.
9. How are duplicate events handled? — Stable event and operation identities.
10. How do cross-shard transfers remain atomic? — Distributed transactions or a separately specified clearing protocol.
11. What prevents split-brain writes? — Quorum-backed ownership and fencing.
12. How do you verify recovery? — Reconstruct balances and reconcile holds and external records.

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Wallet journeys and acceptance conditions |
| Scalability | 15 | Read scaling, contention and partitioning |
| Reliability | 15 | Recovery and reconciliation |
| Latency and performance | 10 | Targets and capacity model |
| Data design and consistency | 15 | Journals, holds and atomic operations |
| Security | 10 | Authorization and audit |
| Cost efficiency | 10 | Transparent partial budget |
| Trade-off justification | 10 | Consistency and availability choices |
| Observability and operations | 5 | Invariants and recovery drills |
| **Total** | **100** | |

Score each dimension from 0 (missing or incorrect), 1 (mentioned), 2 (partially explained), 3 (correct and justified), to 4 (detailed, measurable and handles edge cases). Weighted score = sum of (score / 4 × weight). Reviewer evidence is required; no automatic passing score is asserted.
