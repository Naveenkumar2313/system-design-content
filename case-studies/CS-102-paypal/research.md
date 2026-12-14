# CS-102 — Design PayPal

> **Content status:** Educational reference design. This document proposes a PayPal-inspired wallet and payment platform; it does not describe PayPal's private production architecture. Numerical workload, cost and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 102 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-102 |
| System name | PayPal |
| Real-world reference | PayPal (reference product only) |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 102 |
| Difficulty | Advanced (proposed) |
| Short description | Wallet transfers, merchant checkout and financial settlement |
| Primary users | Consumers, merchants, finance and support operators |
| Key concepts | Wallet ledger, holds, idempotency, funding, disputes, reconciliation |
| Related component IDs | CMP-001 (Load Balancer); others pending catalogue mapping |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

Use synthetic accounts and a single currency per transaction, represented as integer minor units. Support internal wallet transfers, merchant checkout, external funding, withdrawals, refunds and disputes. External banks and processors are simulated. Foreign exchange, credit, interest, actual financial transactions and jurisdiction-specific licensing are outside scope. The exercise is not a production compliance assessment.

## 01 — Story

A customer has 100 synthetic currency units in a wallet and purchases an item for 30. The platform authenticates the customer, displays the merchant and amount, and records consent. The wallet authority checks available funds and creates a hold. The merchant receives a pending checkout reference, not a promise of final settlement. Capture converts the hold into a balanced journal: debit the customer's wallet liability and credit the merchant's payable liability. The customer now has 70 and the merchant has a pending receivable of 30. Settlement policy determines when the merchant may withdraw the funds.

A second customer sends 20 units to another wallet. Both accounts are maintained by the same ledger authority in this example, so the transfer can commit atomically. A lost response must not cause a second debit. The sender can retrieve the original transfer by its identifier. External funding differs: a bank response can be delayed or ambiguous, so a pending deposit is not automatically spendable. The system must distinguish confirmed funding, provisional credits and available funds. This exercise permits spending only confirmed credits.

Later, a merchant refunds 10 units. A refund references the original capture and is limited by the unrefunded amount. A dispute is different from a voluntary refund: evidence, review, holds and a final decision may be involved. The platform records each change rather than overwriting financial history. A support operator can explain the resulting balance using journal entries and operation references without accessing sensitive payment credentials.

## 02 — Requirements

| ID | Functional requirement | Acceptance condition |
|---|---|---|
| FR1 | Wallet balance | Show available and held amounts separately |
| FR2 | Internal transfer | Atomic debit and credit |
| FR3 | Merchant checkout | Bind consent to merchant, currency and amount |
| FR4 | Authorization and capture | Capture only an active hold |
| FR5 | External funding | Credit only confirmed deposits |
| FR6 | Withdrawal | Reserve funds before external submission |
| FR7 | Refund | Enforce remaining refundable amount |
| FR8 | Dispute | Record case, evidence and resolution |
| FR9 | Notifications | Deliver versioned events asynchronously |
| FR10 | Reconciliation | Compare provider records and internal journals |

| ID | Non-functional requirement | Proposed target |
|---|---|---|
| NFR1 | Internal transfer latency | p95 under 300 ms in home region |
| NFR2 | Read latency | p95 under 150 ms |
| NFR3 | Availability | 99.95% monthly for eligible API requests |
| NFR4 | Financial integrity | Every committed journal balances per currency |
| NFR5 | Durability | No acknowledged journal loss within quorum fault model |
| NFR6 | Privacy | Tenant-scoped access and minimized sensitive data |
| NFR7 | Recovery | Regional recovery target 15 minutes where quorum survives |
| NFR8 | Event freshness | p95 notification lag under 10 seconds at normal load |

Targets are not measured results. Provider-dependent operations may remain pending beyond API latency targets. A fast acknowledgement is not proof of successful settlement. Financial correctness takes precedence over availability during a partition. The availability denominator includes valid requests that the service is unable to process; business declines are tracked separately.

## 03 — Scale

Assume 10 million daily active accounts, 5 million internal transfers, 4 million merchant captures, 1 million funding operations, 500,000 withdrawals, 200,000 refunds, 100 million balance/history reads and 30 million notification events per day. Use a peak multiplier of five. Divide daily counts by 86,400 and multiply by five; round capacity targets upward.

| Operation | Daily volume | Peak/s |
|---|---:|---:|
| Internal transfer | 5,000,000 | 290 |
| Capture | 4,000,000 | 232 |
| Funding | 1,000,000 | 58 |
| Withdrawal | 500,000 | 29 |
| Refund | 200,000 | 12 |
| Reads | 100,000,000 | 5,788 |
| Notification events | 30,000,000 | 1,737 |

Assuming two journal lines per listed financial operation, 10.7 million operations generate 21.4 million lines daily. At 400 bytes per line, raw storage is 8.56 GB/day, or 770.4 GB for 30 days with three copies. Holds, indexes, audit logs and backups are excluded. This simplified estimate assumes one journal per operation; actual clearing and settlement may create additional journals. Notification payloads of 1 KB require 30 GB/day and 630 GB for seven days with three copies.

Notification attempts include 10% extra duplicate/retry work: ceil(1737 × 1.1) = 1911/s. Ten normalized workers at 250 attempts/s provide 2500/s, leaving 589/s spare. A 30-second complete worker outage produces 57,330 attempts of backlog; ideal recovery is ceil(57330/589) = 98 seconds. This assumes constant arrivals, immediate restoration and no retry amplification beyond the model. It is not a ledger throughput estimate. Ledger capacity must be benchmarked with realistic account contention and transaction isolation.

## 04 — Naive Architecture

![V1](architecture.png)

A single application handles wallet reads, transfers, merchant checkout, provider requests and notifications. A relational database stores accounts, balances, operations and journals. A transaction locks both wallet accounts in deterministic order, validates available funds, inserts journal lines and updates balances. A unique operation key prevents duplicate execution. The application calls an external provider only after recording a durable operation.

This prototype is useful for learning because the financial invariants are visible in one database. It should not hold database locks while waiting for a bank. A provider call cannot participate in a local SQL transaction; an unknown outcome requires reconciliation. A synchronous email or webhook call after commit can fail independently, leaving the financial operation successful but the notification missing. A single process and database also create availability and scaling limits.

## 05 — Problems

A read-heavy workload competes with balance mutations. A popular merchant account becomes a contention point because every capture updates its payable balance. Unbounded retries after a timeout can overload providers and increase ambiguity. A stale cached balance cannot authorize spending. A withdrawal and a transfer racing against the same funds must not both succeed if their combined amount exceeds the available balance.

External settlement introduces a separate source of truth. A provider may accept a withdrawal but return no response; treating it as failed and releasing the hold immediately can allow the same funds to be spent twice. Conversely, marking it successful without evidence misstates the account. The correct intermediate state is pending reconciliation. Duplicate and out-of-order provider events require deduplication and state validation. Dispute evidence and customer messages must be isolated from general application logs.

## 06 — Architecture Evolution

### V2 — Replicated API and reads

![V2](architecture-v2.png)

Introduce a load balancer, stateless API replicas, a read replica and a history cache. Route balance authorization to the primary authority; read replicas serve history with a freshness indicator. A successful mutation returns a journal version that can be used to request a sufficiently fresh read. Cache failures fall back to bounded database reads rather than unlimited retries. Replication improves read throughput but does not increase write capacity on a single hot account.

### V3 — Durable asynchronous processing

![V3](architecture-v3.png)

Persist operation state and outbox records transactionally. A relay publishes events to a durable broker. Separate workers handle notifications, provider reconciliation and read projections. Delivery is at least once, so consumers use event IDs and versions. A relay crash after publishing but before marking an event sent can produce duplicates; this is expected. Financial commits do not depend on the notification worker being available.

### V4 — Specialized wallet and payment services

![V4](architecture-evolved.png)

A wallet authority owns available balances, holds and journal commits. Checkout, funding, withdrawal and dispute services orchestrate operations through that authority. A provider adapter isolates external contracts and timeouts. Reconciliation compares external records against operation references and clearing balances. A risk policy service may require additional verification or decline a request; it cannot silently mutate a balance. History projections and notification workers consume durable events. Operators use an audited case interface, not direct database edits.

### V5 — Global deployment

![V5](architecture-global.png)

Regional gateways route mutations to the current ledger owner. A quorum-backed authority and fencing epoch prevent two regions from committing conflicting debits. Regional read projections may lag. Failover requires proof that the old owner cannot commit and that the new owner has the committed journal prefix. If quorum is unavailable, financial mutations stop while safe reads may continue with a freshness warning. Cross-region latency is a trade-off accepted for integrity. This is a conceptual deployment, not a claim about PayPal.

## 07 — Components

| Component | Responsibility | ID |
|---|---|---|
| Load balancer | Route healthy API instances | CMP-001 |
| API gateway | Authentication and request validation | Pending |
| Wallet authority | Holds, atomic journals, balances | Pending |
| Checkout service | Merchant consent and capture orchestration | Pending |
| Provider adapter | External funding and withdrawal | Pending |
| Dispute service | Case state and evidence | Pending |
| Reconciliation | Compare provider and internal records | Pending |
| Broker and outbox | Durable event distribution | Pending |
| Read projection | History and balance display | Pending |
| Notification worker | Versioned delivery | Pending |

### Data model

| Entity | Key fields and constraints |
|---|---|
| Account | account_id, currency, status, owner_id |
| Balance | account_id, posted_minor, held_minor, version |
| Hold | hold_id, account_id, amount_minor, state, expiry |
| Operation | operation_id, actor_id, type, state, request_hash |
| Journal | journal_id, operation_id unique, currency, created_at |
| Journal line | journal_id, account_id, debit_minor, credit_minor |
| Checkout | checkout_id, merchant_id, payer_id, amount, consent_version |
| Refund | refund_id, capture_id, amount, state |
| Dispute | dispute_id, capture_id, state, evidence_ref |
| Outbox | event_id, aggregate_id, version, payload_ref |

The balance row is a transactionally maintained summary of posted journal lines. Available wallet funds equal posted spendable balance minus active holds. Merchant pending and available liabilities are distinct accounts. Journal entries are immutable; corrections use compensating entries. Each journal must balance by currency, and operation uniqueness must be enforced in the same transaction as journal insertion. An operation with the same idempotency key but a different request hash is rejected rather than interpreted as a retry.

### API contracts

| Endpoint | Purpose |
|---|---|
| POST /transfers | Create internal transfer |
| POST /checkouts | Create merchant checkout |
| POST /checkouts/{id}/authorize | Reserve wallet funds after consent |
| POST /checkouts/{id}/capture | Capture active hold |
| POST /funding | Create external funding operation |
| POST /withdrawals | Reserve and initiate withdrawal |
| POST /captures/{id}/refunds | Request refund |
| POST /disputes | Open dispute case |
| GET /operations/{id} | Retrieve authoritative state |
| GET /wallets/{id}/history | Paginated journal view |

Mutation requests carry an idempotency key scoped to actor and operation type. Amounts are positive integers and currency is explicit. The service validates ownership and rejects mismatched currencies. Pending operations return a durable reference. History pagination uses a stable journal sequence and cursor, not a mutable offset. Access to a merchant checkout does not imply access to the payer's wallet history.

## 08 — Data Flow

For an internal transfer of 20 from A to B, lock both accounts in canonical order. Check A's available balance, insert a journal debiting A's wallet liability and crediting B's wallet liability, update both summaries and insert an outbox event in one transaction. If A starts with 100 and B with 30, the result is 80 and 50. The total liability remains 130. If the response is lost, the same operation key returns the committed result. A second request with a different key is a distinct transfer and must pass the balance check again.

For merchant checkout, authorization creates a hold but no posted transfer journal. Capture atomically transitions the hold from ACTIVE to CAPTURED and posts the customer-to-merchant journal. Expiration instead transitions ACTIVE to RELEASED. Only one terminal transition can win. A refund debits the merchant liability and credits the customer liability; if merchant funds are insufficient, the exercise routes the case to a pending exception rather than creating an unexplained negative wallet balance.

For external funding, a durable operation is created before the provider request. Confirmed receipt posts debit clearing asset and credit customer wallet liability. For withdrawal, reserve funds, submit a provider operation and retain the hold while outcome is unknown. Confirmed payout debits wallet liability and credits clearing asset; definitive failure releases the hold. Provider clearing and bank settlement may require additional journals beyond the simplified example. See data-flow.md for sequence diagrams.

## 09 — Failure Scenarios

| Failure | Expected handling |
|---|---|
| Lost transfer response | Return original committed operation |
| Concurrent debits | Serialize against available balance |
| Capture versus expiry | Conditional terminal transition |
| Unknown provider result | Retain pending operation and hold |
| Duplicate provider event | Deduplicate and validate state |
| Broker unavailable | Retain committed outbox |
| Notification worker unavailable | Queue work; financial state unchanged |
| Stale read replica | Route freshness-sensitive reads to authority |
| Regional partition | Reject mutations without valid ownership |
| Reconciliation mismatch | Open audited exception; no blind adjustment |

Consider a wallet with 100 available and two concurrent requests for 80 and 40. Under transaction isolation one may succeed first; the other must observe the updated available amount and fail. The system must never report both successful. A provider timeout is not equivalent to a decline. Reconciliation uses the original provider operation reference, and a retry is permitted only when the provider contract guarantees safe idempotency or the outcome is definitively known. A duplicate webhook cannot create a second journal because operation uniqueness is enforced at the authority.

## 10 — Scaling

Partition read history by account and time. Cache immutable history pages and short-lived display summaries, but never use those summaries to approve a debit. Scale stateless APIs independently from the ledger. Initially use a single logical transactional ledger with replicated storage. At higher write volume, partition by account ownership and use a transactional distributed database or an explicitly designed cross-partition clearing protocol. Do not assume two independent local commits form an atomic transfer.

Hot merchant accounts may use multiple payable subaccounts, with settlement combining their committed balances. Each subaccount has an independent nonnegative spending policy; withdrawals require an authoritative reservation across the selected funds. This reduces contention at the cost of more complex reconciliation. Benchmark skewed workloads, lock wait time, transaction aborts and quorum latency. Use bounded queues and admission control to protect the authority, with separate quotas for reads and mutations. Notification workers can scale on queue age and processing rate, independently of financial writes.

## 11 — Trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Strong ledger consistency | Prevents double spending | Higher write latency during contention |
| Holds before external payout | Protects available funds | Funds may remain unavailable during uncertainty |
| Async notifications | Isolates financial commit | Eventual delivery and duplicates |
| Immutable journals | Auditable history | Additional storage and correction complexity |
| Home-region ownership | Clear mutation authority | Remote write latency |
| Confirmed funding only | Avoids provisional credit risk | Slower availability of funds |

A wallet system differs from a merchant-only gateway because customer balances are a first-class financial liability. A balance is not merely a cached sum of payment intents. The system must preserve obligations across transfers, refunds and withdrawals. Strong consistency is essential for spending decisions, while search, history and notifications may tolerate bounded lag. A distributed ledger database simplifies atomic cross-account operations but requires careful transaction retry handling and operational expertise. A single ledger is easier to reason about at the initial scale, provided capacity is measured rather than assumed.

## 12 — Cost

Illustrative monthly infrastructure budget in USD, using assumed unit prices rather than vendor quotes:

| Item | Calculation | Monthly USD |
|---|---|---:|
| API compute | 30 × 100 | 3000 |
| Ledger compute | 12 × 350 | 4200 |
| Notification workers | 10 × 100 | 1000 |
| Other workers | 12 × 100 | 1200 |
| Ledger storage | 770.4 GB × 0.10 | 77.04 |
| Event storage | 630 GB × 0.10 | 63 |
| Broker and cache | Assumed allowance | 2000 |
| Observability and backup | Assumed allowance | 2000 |
| **Total** | | **13540.04** |

This partial budget excludes provider fees, network transfer, compliance staffing, fraud losses, support, taxes, additional journal types and long-term retention. The 30-day hot storage estimate is not a legal retention policy. Real cost depends on regional redundancy, transaction throughput and actual provider contracts. The purpose is to compare architecture choices, not estimate PayPal's expenditure.

## 13 — Security

Authenticate users and authorize every wallet, checkout and dispute operation by ownership and role. Bind checkout consent to amount, currency and merchant identity. Use hosted tokenization for external payment credentials and avoid storing raw card details. Encrypt transport and storage, rotate service credentials and isolate financial administration. Require audited approvals for manual financial corrections. Never log secrets, full payment credentials or unnecessary personal information.

Apply rate limits and risk review to unusual transaction patterns, with accessible recovery and appeal mechanisms. Risk decisions should be explainable to authorized reviewers and evaluated for false positives. Dispute evidence is access-controlled and retained according to applicable policy. Provider callbacks require signature verification and replay protection; verified callbacks still require operation-state validation. Compliance requirements vary by jurisdiction and must be reviewed by qualified professionals before production use. The educational simulator uses no real credentials or funds.

## 14 — Observability

Track API latency and availability by operation, ledger transaction aborts, lock waits, journal imbalance count, negative available balance count, hold age, pending provider operation age, reconciliation differences, outbox age, broker lag and notification success. Journal imbalance and unauthorized negative balances are critical invariant violations, not ordinary performance alerts. Alert on sustained queue growth and oldest pending operation age. Separate business declines from technical failures.

Use correlation IDs linking checkout, operation, journal and provider reference without exposing sensitive details. Audit operator actions separately from application logs. A reconciliation dashboard should distinguish unmatched provider records, missing internal records and amount mismatches. Recovery drills verify replay, failover fencing and balance reconstruction from journals. Measure p95 and p99 latency under contention, not only average throughput. A successful notification is not proof of financial settlement.

## 15 — Simulation

The companion simulation-spec.md defines a synthetic wallet state machine and a separate notification queue. Default arrival is 1737 unique events/s with 10% extra attempts, giving 1911 attempts/s. Ten workers process 250 attempts/s each. A 30-second outage accumulates 57,330 attempts and ideal recovery takes 98 seconds. Queue processing cannot change financial balances. The interface shows posted and held amounts, operation status, journal lines and queue depth. Users can test concurrent debits, duplicate requests, capture/expiry races and unknown provider outcomes with fictional accounts. No real payment integration is required.

## 16 — Design Challenge

Design a wallet checkout for a customer with 100 units and a merchant with zero. Two simultaneous checkout requests reserve 70 and 50. Explain which invariant prevents both holds from succeeding. Then assume the successful hold is captured while an expiry worker runs. Show the conditional state transition and journal entries. Finally simulate a withdrawal with a lost provider response and explain why the hold remains active. Include a diagram, data model, idempotency contract, reconciliation strategy and recovery plan. Evaluate correctness before optimizing throughput. State assumptions and identify which guarantees depend on the database or provider contract.

## 17 — AI Interview

1. Why is available balance different from posted balance? — Active holds reduce spendable funds without changing posted liability.
2. How do you prevent double spending? — Serialize authoritative balance checks and mutations.
3. Why use double-entry journals? — Every financial movement has balanced, auditable postings.
4. What happens when a transfer response is lost? — Retrieve the original operation by its idempotency key.
5. How do you handle unknown withdrawal outcomes? — Retain the hold and reconcile with the provider.
6. Can a cached balance authorize a payment? — No; only the authoritative balance may do so.
7. How do capture and expiry race? — One conditional terminal transition wins.
8. How do you prevent excessive refunds? — Reserve refundable amount atomically against the capture.
9. Why separate notification workers? — Their failures must not roll back committed money movements.
10. How do you scale a hot merchant? — Partition payable subaccounts with authoritative settlement reservations.
11. What prevents split-brain debits? — Quorum-backed ownership and fencing.
12. How do you verify recovery? — Reconstruct balances from journals and reconcile external records.

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Wallet and merchant journeys |
| Scalability | 15 | Read scaling and hot accounts |
| Reliability | 15 | Reconciliation and recovery |
| Latency and performance | 10 | Targets and contention tests |
| Data design and consistency | 15 | Holds and balanced journals |
| Security | 10 | Authorization and audit |
| Cost efficiency | 10 | Transparent partial budget |
| Trade-off justification | 10 | Consistency and availability |
| Observability and operations | 5 | Invariants and alerts |
| **Total** | **100** | |

Score each dimension from 0 (missing or incorrect), 1 (mentioned), 2 (partially explained), 3 (correct and justified), to 4 (detailed, measurable and handles edge cases). Weighted score = sum of (dimension score / 4 × dimension weight). Reviewer evidence is required; no automatic passing score is asserted.
