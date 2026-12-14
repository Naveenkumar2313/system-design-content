# CS-108 — Design Payment Ledger

> **Content status:** Educational reference design. This document proposes a generic payment ledger, not the private architecture of any financial institution. All workloads, prices and financial examples are synthetic.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 108 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-108 |
| System name | Payment Ledger |
| Real-world reference | Generic payment processor subledger |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 108 |
| Difficulty | Advanced (proposed) |
| Short description | An authoritative append-only journal recording payment obligations and movements with atomic balanced postings. |
| Primary users | Payment services, finance operators, auditors, reconciliation services |
| Key concepts | Double entry, atomic posting, idempotency, balance projections, reconciliation, immutable history |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

The ledger records confirmed economic events supplied by trusted upstream services. It does not authorize cards, initiate bank transfers, or establish whether an external payment actually succeeded. CS-107 covers that orchestration; CS-109 can extend the accounting model into a general-purpose accounting system. Here the emphasis is a payment subledger with merchant liabilities, processor receivables, cash, fees and refunds. Use integer minor units, one currency per journal, synthetic identifiers, and no real payment credentials. Foreign exchange, tax accounting and general ledger consolidation are outside the initial scope. A single transactional database is the initial authority; regional expansion preserves that authority rather than permitting independent conflicting writes.

## 01 — Story

Imagine a marketplace accepting a fictional payment of 100 units for a merchant. The processor confirms capture, but the money has not yet arrived in the platform's bank account. The platform owes the merchant 97 units and earns a fee of 3 units. A dashboard showing 100 units of cash would be misleading: the platform instead holds a receivable from the processor. The ledger records this distinction. When the processor settles the payment, a second journal converts the receivable into cash. When the merchant is paid, another journal reduces both cash and the merchant liability. Each stage has a separate economic meaning and a durable reference.

Now suppose the capture notification arrives twice because the sender did not receive an acknowledgment. The ledger must recognize the same economic event rather than create another obligation. If the first request committed but its response was lost, a retry must return the original journal identifier. If the capture was recorded incorrectly, the finance team must not overwrite history: an authorized correction posts a new journal referencing the original. An auditor can then reconstruct the original decision and its correction.

A ledger is not simply a transaction history screen. It is the source of truth from which financial balances and reports can be derived. A balance cache can disappear and be rebuilt. A lost committed journal cannot be reconstructed reliably from a dashboard alone. The system therefore favors correctness over accepting writes during uncertain ownership or storage failure.

## 02 — Requirements

### Functional requirements

| ID | Requirement | Acceptance condition |
|---|---|---|
| FR1 | Create ledger accounts | Unique account and currency with immutable account type |
| FR2 | Post balanced journals | All entries and balance changes commit together |
| FR3 | Deduplicate economic events | Same event returns original journal; changed payload conflicts |
| FR4 | Query authoritative balances | Return committed balance and version |
| FR5 | Retrieve journal history | Stable cursor and bounded page size |
| FR6 | Record capture, settlement and payout | Separate event types and references |
| FR7 | Record refunds and corrections | New linked journal; no mutation of posted entries |
| FR8 | Publish committed events | Durable outbox with replay support |
| FR9 | Reconcile external records | Matched and unmatched items with evidence |
| FR10 | Audit and close periods | Authorized access and controlled late adjustments |

### Non-functional requirements

| ID | Proposed target |
|---|---|
| NFR1 | Zero unbalanced committed journals |
| NFR2 | Zero duplicate journals for the same economic event |
| NFR3 | Posting p99 under 150 ms within healthy home region |
| NFR4 | Authoritative balance read p99 under 100 ms |
| NFR5 | 99.95% monthly posting availability target |
| NFR6 | Zero loss of acknowledged journals within configured quorum failure model |
| NFR7 | Projection lag p99 under 10 seconds in normal operation |
| NFR8 | Complete attributable audit trail for privileged actions |

The latency targets exclude upstream payment confirmation. Availability is not permission to weaken invariants: a minority partition must reject writes. A 99.95% target allows approximately 21.6 minutes of unavailability in a 30-day month. Disaster recovery beyond the quorum failure model needs a separately measured recovery point and recovery time. These are design objectives, not achieved measurements.

## 03 — Scale

Assume 2 million captures, 1 million settlement allocations, 500,000 payouts and 500,000 refunds or adjustments per day: 4 million journals daily. Assume an average of three entries per journal, 40 million balance/history reads and 4 million projection events. Use a peak multiplier of five and 86,400 seconds per day. Round capacity planning rates upward.

| Workload | Daily | Peak per second |
|---|---:|---:|
| Journals | 4,000,000 | 232 |
| Entries | 12,000,000 | 695 |
| Reads | 40,000,000 | 2,315 |
| Unique projection events | 4,000,000 | 232 |

Peak journals = ceil(4,000,000 / 86,400 × 5) = 232. Entries are estimated independently from daily volume; a conservative bound based on rounded journal rate is 696 entries/s. With a 10% retry allowance, plan for ceil(232 × 1.1) = 256 projection attempts/s. Four workers each processing 100 attempts/s provide 400 attempts/s, leaving 144 attempts/s spare. This is a model of attempt capacity, not a claim about measured database throughput.

Assume 400 bytes per journal and 200 bytes per entry, including a simplified allocation for metadata but excluding indexes. Daily journal and entry storage is 4M × 400 + 12M × 200 = 4 GB. Thirty days with three copies requires 360 GB. One year of raw journal and entry history is 1.46 TB before replication, indexes, backups and compression. A 1 KB event retained seven days with three copies requires 84 GB. Forty million reads averaging 2 KB produce 80 GB/day of response payload. Decimal storage units are used consistently.

A 30-second projection worker outage at peak accumulates 7,680 attempt-equivalent jobs. With arrivals continuing at 256/s, ideal recovery is ceil(7,680 / 144) = 54 seconds. Actual recovery depends on partition skew, retry delays, broker overhead and database contention. A projection outage must not prevent a healthy ledger from posting until a bounded outbox storage threshold is reached.

## 04 — Naive Architecture

![V1](architecture.png)

Start with a single application and a relational database. The application validates an event, opens a transaction, inserts the journal and its entries, updates balance rows, and commits. It serves history from the same database. A unique constraint on the economic event key protects against duplicate insertion. Even the prototype must reject unbalanced journals and enforce account currency. Do not begin with a mutable balance-only table: that loses the evidence required to explain the balance.

The initial design is attractive because transaction boundaries are easy to reason about and operational overhead is low. A small team can test failure cases with one database. The limitations are a single application instance, contention between reporting and posting, limited failover and lack of durable downstream publication. A database transaction alone cannot atomically deliver a message to an unrelated broker; that gap motivates the outbox in V3.

## 05 — Problems

| Problem | Consequence | Required response |
|---|---|---|
| Duplicate upstream event | Double-counted obligation | Unique economic event key |
| Partial posting | Money created or lost in records | Atomic journal transaction |
| Hot clearing account | Lock contention | Controlled account bucketing |
| Stale replica | Incorrect available balance | Authoritative reads for decisions |
| Lost response | Uncertain posting outcome | Retry same key and query status |
| Broker unavailable | Delayed reports | Durable outbox and bounded backlog |
| Incorrect external record | Balanced but inaccurate journal | Reconciliation and correction |
| Region partition | Conflicting writers | Quorum and fencing |

Double entry is necessary but insufficient. A balanced journal posted to the wrong merchant account still represents an error. The posting service must validate account ownership, event type, currency, amount and source authorization. Reconciliation must compare economic records, not merely verify that debit totals equal credit totals.

## 06 — Architecture Evolution

### V1 — Transactional prototype

Use the single application and database described above. All writes share one transaction boundary. The prototype is appropriate for demonstrating accounting invariants, not for claiming production availability.

### V2 — Replicated API

![V2](architecture-v2.png)

Introduce a load balancer and stateless posting API replicas. Keep one logical database authority with synchronous replication within its configured failure domain. Read replicas handle historical queries with explicit freshness metadata. The load balancer improves API availability but cannot remove contention on a single account. Never route a financial authorization decision to a stale replica.

### V3 — Durable asynchronous projection

![V3](architecture-v3.png)

Add an outbox row in the same transaction as each journal. A relay publishes committed events to a durable broker. Projection workers build statements and reporting views. Delivery is at least once; consumers deduplicate by journal ID and projection type. A worker crash after committing its view but before acknowledging the broker must not apply the same journal twice. Commit the deduplication record and projection update atomically.

### V4 — Specialized payment ledger

![V4](architecture-evolved.png)

Separate posting authority, history API, reconciliation, controlled correction workflow and reporting projections. Only posting authority can create journals. Reconciliation imports independent processor and bank records and proposes exceptions; approved corrections return through posting authority. Partition large historical tables by posting date and use account indexes for retrieval. Keep atomic postings inside a transactional consistency boundary. For high-volume shared accounts, introduce explicitly mapped clearing subaccounts and consolidate them for reporting, not for unrestricted spending decisions.

### V5 — Multi-region architecture

![V5](architecture-global.png)

Route writes to a single logical leader backed by a consensus quorum. Remote read regions serve clearly labeled projections. Failover requires a new leadership epoch enforced by the database; a stale application lease is insufficient. If quorum is unavailable, reject new postings and preserve upstream retry identifiers. Acknowledged commits survive the stated quorum failure model. Cross-region latency and data residency constraints may require separate jurisdictional ledgers with explicit inter-ledger clearing, rather than a universal shared database.

## 07 — Components

| Component | Responsibility | State |
|---|---|---|
| Load balancer | Route authenticated API traffic | Stateless routing |
| Posting authority | Validate and atomically post journals | Transactional database |
| Account registry | Account type, currency, owner, status | Authoritative metadata |
| Journal store | Immutable headers and entries | Durable source of truth |
| Balance table | Transactionally maintained account totals | Authoritative derived state |
| Outbox relay | Publish committed journal events | Durable outbox cursor |
| Broker | Retain and redeliver events | Partitioned log |
| Projection worker | Build statements and reports | Deduplicated read models |
| Reconciliation service | Compare independent records | Exception and match records |
| Correction workflow | Approve linked adjustments | Audit and approval records |

### Data model

| Entity | Important fields and constraints |
|---|---|
| Account | account_id PK, owner_id, currency, normal_side, status |
| Journal | journal_id PK, source, event_id, event_type, payload_hash, currency, posted_at, effective_date, reversal_of; unique(source,event_id) |
| Entry | journal_id FK, line_no, account_id FK, side, amount_minor; PK(journal_id,line_no), positive amount |
| Balance | account_id PK, debit_total, credit_total, version |
| Outbox | journal_id PK, payload, published_at |
| Projection receipt | projection_name, journal_id; composite PK |
| Reconciliation item | external_source, external_id, amount, currency, status, evidence_ref |

Use integer minor units with checked arithmetic and sufficiently wide totals. A journal contains at least two entries. Enforce equal debit and credit totals within its currency through a controlled posting procedure and transaction-level validation; a row-level CHECK alone cannot enforce a cross-row sum. Deny direct insert/update privileges to ordinary application roles. Account type and currency are immutable after use. For a debit-normal account, balance = debit_total − credit_total; for a credit-normal account, balance = credit_total − debit_total. Not every account is subject to a nonnegative balance constraint: apply that rule only to designated spendable accounts according to product policy.

### API contracts

| Operation | Contract |
|---|---|
| POST /v1/journals | Trusted source, event ID, currency, entries, effective date |
| GET /v1/journals/{id} | Committed journal and entries |
| GET /v1/events/{source}/{id} | Resolve uncertain posting outcome |
| GET /v1/accounts/{id}/balance | Authoritative balance and version |
| GET /v1/accounts/{id}/entries | Bounded cursor-based history |
| POST /v1/corrections | Approved linked correction request |

A successful new posting returns 201 and journal ID; identical replay returns 200 with the same ID; changed payload under the same key returns 409; invalid journal returns 422; unavailable authority returns 503. A timeout does not prove failure. Canonicalize semantic fields before hashing, including currency and ordered entries, and exclude transport metadata. Authorize access to the source and account before returning an existing journal. The economic key persists for the journal retention period; a short-lived HTTP cache is not sufficient deduplication.

## 08 — Data Flow

See [data-flow.md](data-flow.md) for sequence diagrams. For a new posting, authenticate the upstream source, validate the event schema, and begin a transaction. Claim the unique economic key, lock affected balance rows in deterministic account-ID order, validate account status and constraints, insert entries, update debit and credit totals, and insert the outbox row. Commit before returning success. If a competing request has the same key, wait for its outcome and compare the canonical hash; do not perform a second posting. Retry serialization failures using the same key with bounded backoff.

### Worked accounting example

| Event | Debit | Credit |
|---|---|---|
| Capture 100 | Processor receivable 100 | Merchant payable 97; fee revenue 3 |
| Processor settlement | Cash 100 | Processor receivable 100 |
| Merchant payout | Merchant payable 97 | Cash 97 |

After these three journals, receivable and merchant payable are zero, cash is 3 and fee revenue is 3. Each journal independently balances. A capture is not evidence that cash has arrived. A payout instruction is not evidence that cash has left; post the payout journal only on the defined authoritative confirmation. If a refund of 20 is approved before payout and the policy retains the original fee, debit merchant payable 20 and credit refund payable 20; when the refund is confirmed paid, debit refund payable 20 and credit cash 20. This is a simplified example, not a universal accounting policy. After payout, a refund may instead require a merchant receivable or other approved funding treatment; never silently allow a negative spendable balance.

For corrections, preserve the original journal. A full reversal swaps debit and credit sides and references the original; a corrected replacement is a separate journal. Enforce unique reversal identity and applicable remaining-amount constraints in the same transaction. Closed periods are not silently reopened: use an authorized adjustment in an open period with original effective-date evidence according to policy.

## 09 — Failure Scenarios

| Failure | Handling | Invariant |
|---|---|---|
| Crash before commit | Database rollback; retry same key | No partial journal |
| Crash after commit | Query or retry original key | One journal |
| Concurrent duplicate | Unique constraint serializes claim | One economic event |
| Deadlock | Roll back and bounded retry | No partial balance update |
| Broker outage | Retain outbox, alert on age | Committed journal retained |
| Consumer replay | Atomic receipt and view update | One projection effect |
| Missing external settlement | Exception with evidence | No invented cash posting |
| Minority region | Reject posting | Single write authority |
| Corrupt projection | Rebuild from consistent snapshot and log | Journal unchanged |

For recovery, restore a verified database backup and replay committed transaction logs to the chosen recovery point. Check journal counts, debit/credit sums per currency, account totals and outbox continuity before reopening writes. An external reconciliation process detects missing or extra economic events that internal balancing cannot detect. Test restoration regularly; backup existence is not evidence of recoverability.

## 10 — Scaling

At 232 peak journals/s, benchmark the actual transaction mix rather than extrapolating from simple insert benchmarks. Each journal writes multiple entries, account totals and an outbox row. Shared clearing accounts can serialize otherwise independent transactions. Bucket clearing accounts by processor and stable partition key, with explicit account mapping and finance-approved consolidation. Do not shard a spendable account into independently writable balances unless a proven allocation protocol preserves the spending constraint.

Partition historical entries by posting date for retention and maintenance, and index account ID plus a stable posting sequence. Cursor pagination should use a snapshot boundary and a unique tie-breaker; timestamps alone can collide. Read replicas and projections handle historical queries, while authoritative reads remain on the leader. Batch reconciliation imports and limit their resource consumption so reporting cannot starve posting. Scale workers according to lag and partition distribution; adding workers beyond available partitions may not increase throughput.

If one transactional database becomes insufficient, consider a distributed transactional database supporting atomic multi-account commits. Measure cross-shard latency and failure behavior. Alternatively separate legally distinct ledgers with explicit clearing obligations and reconciliation. A naive saga that debits one account and later credits another is not equivalent to an atomic balanced journal. Preserve the accounting boundary even when business workflows span multiple systems.

## 11 — Trade-offs

| Decision | Benefit | Cost or limitation |
|---|---|---|
| Immutable journal | Auditability and replay | More storage and correction complexity |
| Transactional balance table | Fast authoritative reads | Write amplification and locks |
| Single logical leader | Clear consistency | Regional write latency |
| Asynchronous reporting | Isolates analytical workload | Stale projections |
| Persistent economic keys | Durable duplicate protection | Index growth |
| Clearing subaccounts | Reduces hot-row contention | More reconciliation complexity |
| Integer minor units | Exact arithmetic | Currency-specific precision handling |

An event-sourced balance computed from every historical entry is conceptually simple but expensive for frequent reads. A transactionally maintained balance table provides a fast path while retaining the journal as rebuild evidence. Periodic independent recomputation detects drift. Avoid claiming exactly-once network delivery; the design instead guarantees one committed economic effect under stated transactional and identity assumptions.

## 12 — Cost

Use illustrative monthly unit prices in USD, not vendor quotes. Assume 730 hours and 30 days of traffic.

| Resource | Calculation | Monthly USD |
|---|---|---:|
| API replicas | 6 × 730 × 0.10 | 438.00 |
| Database nodes | 3 × 730 × 0.80 | 1,752.00 |
| Journal storage | 360 GB × 0.12 | 43.20 |
| Broker nodes | 3 × 730 × 0.20 | 438.00 |
| Broker storage | 84 GB × 0.10 | 8.40 |
| Projection workers | 4 × 730 × 0.10 | 292.00 |
| Response transfer | 2,400 GB × 0.08 | 192.00 |
| Monitoring allowance | fixed | 300.00 |
| **Partial total** | | **3,463.60** |

This is a partial baseline excluding long-term retention, backups, indexes, cross-region transfer, reconciliation compute, support, security services and taxes. Database node sizing is hypothetical and must be validated by load tests. At 120 million journals per 30-day month, the modeled partial cost is about $0.0000289 per journal; it is not a payment fee or full operating cost. Storage grows with retention, and the 30-day hot tier cannot replace required historical records.

## 13 — Security

Use service identities and mutually authenticated transport for trusted event sources. Enforce tenant and account authorization on every read and write. Restrict posting privileges to a controlled service role and prevent ordinary operators from directly editing entries. Require independent approval for manual corrections, with separation of duties and attributable audit records. Encrypt storage and backups, rotate credentials, and avoid storing card numbers, PINs or authentication secrets in ledger metadata. Use opaque references to upstream payment records.

Apply schema validation, checked integer arithmetic, bounded entry counts and rate limits. Audit changes to account metadata, access policies and reconciliation decisions. Protect audit records with independent retention and access controls; append-only application semantics do not by themselves prevent a privileged database administrator from altering data. Test backup access and restoration permissions. Retention and privacy policies require jurisdiction-specific review; financial records may need to be retained while unnecessary personal data is minimized. This educational design is not a compliance certification.

## 14 — Observability

| Metric | Proposed alert or interpretation |
|---|---|
| Unbalanced committed journals | Any nonzero count: critical |
| Balance recomputation mismatch | Any confirmed mismatch: critical |
| Posting p99 | Above 150 ms for 10 minutes |
| Serialization retry rate | Above 5% for 10 minutes |
| Oldest unpublished outbox age | Above 30 seconds |
| Projection lag p99 | Above 10 seconds |
| Unmatched settlement amount | Finance-defined threshold by currency and age |
| Quorum health | Loss of majority: critical |

Trace using journal ID, source event ID and correlation ID, not raw personal or payment credentials. Separate business declines from infrastructure errors. Reconciliation dashboards show counts and amounts by currency, age and source; never sum unlike currencies. On-call responders should be able to identify whether an issue affects authoritative posting or only reporting. During a confirmed invariant violation, stop affected writes, preserve evidence and follow a reviewed recovery procedure rather than automatically editing balances.

## 15 — Simulation

See [simulation-spec.md](simulation-spec.md). The learner observes journal entries, authoritative balances, projection balances and a queue of pending delivery attempts. The simulation uses fictional units and deterministic events. It demonstrates duplicate delivery, rollback, lost responses, stale reporting, correction and leadership fencing. It is a specification, not a deployed financial service. The core equations are debit sum = credit sum for each journal, balance according to normal side, and queue_next = max(0, queue + arrivals − capacity). A failed posting cannot change the journal count or any balance.

## 16 — Design Challenge

Design a ledger that handles 232 peak journals/s while keeping a 150 ms posting p99 target. Explain how a shared processor receivable account can become a bottleneck and propose a bucketing strategy that preserves financial reporting. Demonstrate a capture, settlement and payout with balanced entries. Then simulate a lost response, a duplicate event and a 30-second projection outage. Show why the original journal remains unchanged during correction. Finally describe how failover prevents an old leader from accepting new writes. Deliver a schema, transaction sequence, capacity estimate, failure matrix and evidence for each invariant. A solution that merely scales API replicas without addressing the database authority is incomplete.

## 17 — AI Interview

| Question | Expected answer direction |
|---|---|
| 1. Why not store only balances? | Journal evidence, replay and audit |
| 2. What makes a journal balanced? | Equal debit and credit per currency |
| 3. Why is capture not cash? | Receivable until settlement |
| 4. How do retries avoid duplicate postings? | Durable economic key and canonical hash |
| 5. What if the response is lost? | Query or retry the same key |
| 6. How do you prevent partial postings? | Single atomic transaction |
| 7. How do you handle a wrong journal? | Linked reversal or adjustment |
| 8. Why can reports be stale? | Asynchronous projections with freshness metadata |
| 9. How do you handle hot accounts? | Controlled subaccounts and benchmarked locks |
| 10. Why reconcile if journals balance? | External economic correctness |
| 11. How does regional failover remain safe? | Quorum and enforced fencing |
| 12. How do you rebuild a projection? | Consistent snapshot, replay and deduplication |

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | FR and NFR acceptance conditions |
| Scalability | 15 | Workload, hot accounts and partitioning |
| Reliability | 15 | Atomic posting, recovery and fencing |
| Latency and performance | 10 | Targets and authoritative read path |
| Data design and consistency | 15 | Journal schema and invariants |
| Security | 10 | Authorization and correction controls |
| Cost efficiency | 10 | Transparent partial cost model |
| Trade-off justification | 10 | Alternatives and consistency decisions |
| Observability and operations | 5 | Metrics and recovery procedures |
| **Total** | **100** | |

Score each dimension from 0 to 4: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum of (dimension score / 4 × dimension weight). Record evidence and reviewer comments. No score is assigned without review.
