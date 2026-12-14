# CS-109 — Design Double-Entry Accounting System

> **Content status:** Educational reference design. This document proposes a generic general-ledger accounting platform, not any vendor's private architecture. All amounts, workloads and prices are illustrative.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 109 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-109 |
| System name | Double-Entry Accounting System |
| Real-world reference | Generic enterprise general ledger |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 109 |
| Difficulty | Advanced (proposed) |
| Short description | Multi-tenant accounting platform with balanced journals, controlled periods and reproducible financial statements |
| Primary users | Accountants, controllers, auditors, integration services |
| Key concepts | Chart of accounts, atomic journals, accrual accounting, trial balance, period close, reporting snapshots |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

Use fictional organizations and currency units. Each legal entity has one functional currency and a separate book. Multi-currency remeasurement, tax filing, payroll calculation and intercompany consolidation are excluded; external subledgers can submit approved accounting events. The platform records accounting facts rather than moving real money. CS-108 concentrates on payment-specific receivables and merchant obligations; this case covers general-purpose accounting, accruals, closing and financial reporting. Accounting policies and retention periods require professional and jurisdiction-specific review before production use.

## 01 — Story

A small fictional business receives 1,000 units of owner capital, purchases equipment for 300 cash, earns 200 revenue on credit and pays 80 in wages. A simple cash spreadsheet would show 620 units of cash but would omit the receivable, equipment and earned revenue. A general ledger records both sides of every economic event and preserves the evidence needed to explain each balance. The accounting equation remains assets = liabilities + equity, with current-period profit included in equity.

| Event | Debit | Credit | Amount |
|---|---|---|---:|
| Capital contribution | Cash | Owner capital | 1,000 |
| Equipment purchase | Equipment | Cash | 300 |
| Credit sale | Receivables | Revenue | 200 |
| Wages paid | Wage expense | Cash | 80 |

The resulting debit balances are cash 620, equipment 300, receivables 200 and expense 80. Credit balances are capital 1,000 and revenue 200. Trial balance totals are both 1,200. Assets are 1,120; liabilities zero; equity including profit is 1,120. Profit is 120 before any depreciation or tax. The equipment purchase is not immediately an expense in this simplified example. A later depreciation journal would debit depreciation expense and credit accumulated depreciation.

An accountant discovers that wages should have been 70, not 80. A posted journal is never edited: an approved correction credits wage expense and debits cash by 10 if the original cash posting was erroneous. If actual cash paid was 80, a different evidence-supported correction is required. The system cannot infer economic truth merely from balanced entries. Every report must identify its book, period, accounting policy and posting watermark.

## 02 — Requirements

| ID | Functional requirement | Acceptance condition |
|---|---|---|
| FR1 | Manage chart of accounts | Unique code per book; controlled account type and status |
| FR2 | Draft and approve journals | Separate creator and approver for manual postings |
| FR3 | Post journals atomically | Equal debits and credits; all lines committed together |
| FR4 | Deduplicate source events | Same key and payload return original result |
| FR5 | Retrieve general ledger | Stable account history with snapshot cursor |
| FR6 | Generate trial balance | Debit and credit totals agree at same watermark |
| FR7 | Generate financial statements | Versioned account mappings and reproducible totals |
| FR8 | Manage periods | Closed period rejects ordinary postings |
| FR9 | Reverse or adjust journals | New linked journal with approval and reason |
| FR10 | Reconcile and audit | Evidence, exceptions and attributable decisions |

| ID | Non-functional requirement (proposed) |
|---|---|
| NFR1 | Zero unbalanced committed journals |
| NFR2 | Zero duplicate postings for a durable economic key |
| NFR3 | Posting p99 below 200 ms in healthy home region |
| NFR4 | Account history p99 below 250 ms for bounded pages |
| NFR5 | 99.95% monthly posting availability target |
| NFR6 | Zero acknowledged journal loss within configured quorum failure model |
| NFR7 | Normal reporting projection lag p99 below 15 seconds |
| NFR8 | Reproducible published statements and attributable privileged actions |

Availability is subordinate to accounting correctness. A minority partition cannot accept postings. The monthly availability target permits approximately 21.6 minutes of downtime in 30 days; this is a target, not a measured result. Report generation is a separate asynchronous workload and does not share the posting latency objective.

## 03 — Scale

Assume 100,000 books, 3 million journals/day, four lines per journal, 30 million history reads/day and one projection event per journal. Use a peak multiplier of five, decimal storage units and 86,400 seconds/day.

| Workload | Daily | Peak/s (rounded up) |
|---|---:|---:|
| Journals | 3,000,000 | 174 |
| Lines | 12,000,000 | 695 |
| Reads | 30,000,000 | 1,737 |
| Projection events | 3,000,000 | 174 |

The conservative line capacity bound is 174 × 4 = 696/s. With 10% retry allowance, projection attempts = ceil(174 × 1.1) = 192/s. Four workers at 75 attempts/s each provide 300/s, leaving 108/s spare. A 30-second outage accumulates 5,760 attempt-equivalent jobs; ideal drain time with continuing arrivals is ceil(5,760/108) = 54 seconds. Actual lag depends on skew, transaction latency and retry scheduling.

Assume 500 bytes per journal and 250 bytes per line. Daily storage = 3M × 500 + 12M × 250 = 4.5 GB. Thirty days with three copies = 405 GB; annual raw storage = 1.6425 TB. A 1 KB event retained seven days with three copies needs 63 GB. Reads averaging 2 KB produce 60 GB/day. These estimates exclude indexes, snapshots, backups and compression. Close-day workload may exceed the ordinary peak: benchmark imports and reports separately, with admission control and reserved posting capacity.

## 04 — Naive Architecture

![V1](architecture.png)

A single accounting application serves a relational database containing accounts, periods, journals and lines. It validates and posts in one transaction. Trial balances are computed by grouping posted lines by account. This is a reasonable starting point because the database provides atomicity without distributed coordination. Draft journals are stored separately or explicitly excluded from posted queries. The initial deployment supports one region and bounded report ranges. Never use floating-point values for money; store integer minor units and checked sums. Even the prototype requires authorization, backups and a unique source event constraint.

## 05 — Problems

| Problem | Consequence | Required response |
|---|---|---|
| Concurrent posting and closing | Journal enters closed period | Serialize period transition with posting |
| Lost response | Duplicate economic effect | Durable idempotency key |
| Large trial balance scan | Posting latency increases | Isolate reporting projections |
| Account mapping changes | Historical report changes | Version mappings and snapshots |
| Unbalanced import | Invalid books | Reject before atomic commit |
| Hot book | Lock contention | Book-aware routing and bounded batches |
| Late event | Incorrect period | Explicit adjustment policy |
| Projection replay | Doubled report totals | Transactional consumer deduplication |

A balanced journal may still use the wrong account or period. Validation therefore combines mathematical invariants with approved account mappings, source evidence and review. Closing is a business control, not merely a UI flag. Reporting must not mix rows from different posting watermarks.

## 06 — Architecture Evolution

![V2](architecture-v2.png)

V2 introduces a load balancer and stateless API replicas. The posting authority remains one logical transactional database per book. Read replicas serve history only when their freshness is acceptable. API replicas cannot independently decide that a period is open; the database transaction checks the authoritative period state. This improves request capacity but does not eliminate database contention.

![V3](architecture-v3.png)

V3 adds a transactional outbox and durable broker. A committed journal and its outbox event share the same transaction. Reporting workers consume events at least once and update account-period totals with a durable event deduplication record in the same projection transaction. Reports show the highest contiguous processed book sequence, not merely the maximum observed sequence. A missing sequence prevents declaring a snapshot complete.

![V4](architecture-evolved.png)

V4 separates chart and period administration, posting authority, approval workflow, reporting, reconciliation and audit. The close coordinator establishes a cutoff under the same transactional period guard used by posting. It waits for projection completeness through that cutoff, runs reconciliation and trial balance checks, then publishes an immutable report manifest. Reopening requires independent approval and produces a new report version; the previous report remains available. The authoritative database holds journals, period state, balances and outbox. Reporting stores are rebuildable.

![V5](architecture-global.png)

V5 routes each book to its home region and uses a consensus-backed transactional store with enforced leadership epochs. A majority must acknowledge a commit within the stated failure model. Regional read replicas can serve labeled stale history, but only the current authority posts. During failover, the new leader must establish a higher epoch and recover committed state before accepting writes. An old leader cannot commit through a minority partition. Cross-book consolidation is outside scope; no journal spans independent book authorities.

## 07 — Components

| Component | Responsibility | State |
|---|---|---|
| Load balancer (CMP-001) | Route authenticated API traffic | Health and routing |
| Accounting API | Validate requests and permissions | Stateless |
| Chart service | Account codes, types, mapping versions | Authoritative metadata |
| Approval workflow | Draft review and separation of duties | Draft versions and approvals |
| Posting authority | Atomic journals and account totals | Transactional database |
| Close coordinator | Period transitions and cutoff | Period state and manifests |
| Outbox relay and broker | Durable event delivery | Outbox and offsets |
| Reporting workers | Account-period projections | Deduplication and watermark |
| Reconciliation service | Compare source records and journals | Evidence and exceptions |
| Audit store | Privileged action history | Protected append-only records |

### Data model

| Entity | Key and important fields |
|---|---|
| Book | book_id, entity_id, currency, epoch |
| Account | book_id, account_id, code, type, normal_side, status |
| Period | book_id, period_id, start_date, end_date, state, cutoff_seq |
| Draft | draft_id, book_id, version, creator, payload_hash, approval |
| Journal | book_id, journal_id, source_key, hash, period_id, sequence, reversal_of |
| Line | journal_id, line_no, account_id, side, amount_minor |
| AccountTotal | book_id, account_id, debit_total, credit_total, version |
| Outbox | event_id, book_id, sequence, payload, published_at |
| ReportManifest | book_id, period_id, version, cutoff_seq, mapping_version, digest |

Unique constraints cover account code within a book, source key within a book and line number within a journal. Foreign keys or equivalent transactional checks prevent cross-book account references. Account type is immutable after posting; a new account and approved reclassification are safer than rewriting historical semantics. Account mappings for financial statements are versioned separately. Store both debit and credit totals to make trial balance reconstruction straightforward; normal balance is debit minus credit for assets and expenses, credit minus debit for liabilities, equity and revenue. Contra accounts use their configured normal side.

### API contracts

| Endpoint | Behavior |
|---|---|
| POST /books/{book}/drafts | Create versioned draft |
| POST /drafts/{id}/approve | Approve exact draft hash |
| POST /books/{book}/journals | Post approved or trusted source event with idempotency key |
| GET /books/{book}/accounts/{id}/history | Bounded cursor and snapshot sequence |
| POST /books/{book}/periods/{id}/close | Start authorized close job |
| GET /books/{book}/reports/{id} | Return immutable manifest and report |
| POST /journals/{id}/reversals | Request linked approved correction |

Return 201 for new posting, 200 for matching retry, 409 for changed payload or incompatible period state, 422 for invalid journal and 503 when authoritative commit is unavailable. A lost response is not evidence of failure. The client retries the same economic key. The server canonicalizes account IDs, sides, amounts, effective date and source reference before hashing; approval binds to that exact content. Editing a draft invalidates its approval.

## 08 — Data Flow

See [data-flow.md](data-flow.md) for sequence diagrams. Posting first authenticates the source and checks book authorization. Inside a serializable transaction, check existing economic key before rejecting a closed period so a valid retry can return its prior result. Lock the period guard, verify it is open, validate accounts and currency, and verify positive line amounts with equal debit and credit sums. Acquire account locks in stable order; allocate a book sequence transactionally; insert journal, lines, account totals and outbox. Commit before acknowledgment. Retry serialization conflicts with the same key and bounded backoff. A unique-key race must be resolved by reading the committed winner and comparing hashes.

Closing acquires the period guard, changes OPEN to CLOSING and records the cutoff. In-flight postings either commit before the cutoff or observe CLOSING and fail. The coordinator verifies source reconciliation, projection completeness and report totals. It publishes a report manifest and transitions to CLOSED atomically with manifest metadata. If checks fail, the period remains CLOSING until an authorized resolution or cancellation. A close job retry resumes by job ID. Late corrections use an authorized open adjustment period or controlled reopening; never silently change a published report.

### Statement construction

For a selected book and cutoff, compute account totals from opening balances and posted activity. Trial balance presents net debit and credit balances and checks equality. Income statement uses revenue less expenses for the selected period; balance sheet uses cumulative assets, liabilities and equity at cutoff, including unclosed earnings. After a year-end closing journal transfers temporary account balances into retained earnings, do not add those earnings again. Reports must distinguish period activity from cumulative balances and use a mapping version that includes every relevant account exactly once. Cash flow classification requires additional transaction metadata and is an extension, not inferred from account balances alone.

## 09 — Failure Scenarios

| Failure | Response | Invariant |
|---|---|---|
| Crash before commit | Rollback and retry | No partial journal |
| Lost commit response | Retry same key | One economic effect |
| Duplicate broker event | Deduplicate transactionally | Projection unchanged |
| Missing sequence | Pause complete watermark | No incomplete final report |
| Posting races close | Period guard serializes | No post after cutoff |
| Report worker outage | Replay durable outbox | Posting remains independent within storage limits |
| Wrong posted account | Approved linked adjustment | Original preserved |
| Stale regional leader | Reject write | Single authority |
| Corrupt projection | Rebuild from snapshot and log | Journal unchanged |

Restore a verified backup and replay committed logs to a known point. Validate counts, per-book debit and credit sums, account totals, period state and outbox continuity. Compare source subledger totals and external evidence. Internal balancing cannot detect a missing balanced journal. Run restoration drills and record actual recovery times. Beyond the quorum failure model, recovery point depends on backup and log replication; do not promise zero loss universally.

## 10 — Scaling

Partition by book because journals cannot span books. A large tenant can still dominate one partition; route it to dedicated capacity and benchmark its posting mix. The period guard can use shared locks for ordinary postings and exclusive locks for close, while account totals require ordered exclusive locks. A per-book sequence counter may serialize commits; measure its contention before introducing more complex ordering. Do not substitute a nontransactional sequence if contiguous completeness depends on it. Historical line tables can be partitioned by posting date with indexes on book, account and sequence. Use snapshot-bounded keyset pagination instead of large offsets.

Reporting workers aggregate by book, account and period. Partition broker traffic by book to preserve ordinary ordering, but still handle replay and gaps. Large report exports use asynchronous jobs and bounded resource pools. A reporting snapshot should be created at a consistent cutoff, not by combining live queries across different replicas. During month-end, schedule bulk imports and reconciliation separately from interactive posting. Admission control protects the database rather than accepting unbounded work. Benchmark with realistic multi-line journals, hot accounts, concurrent close and replica lag; a simple insert benchmark is insufficient.

## 11 — Trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Immutable posted journals | Audit and replay | Correction complexity |
| Transactional account totals | Fast authoritative reads | Lock contention |
| Book partitioning | Natural isolation | Large book bottleneck |
| Asynchronous reporting | Posting isolation | Freshness delay |
| Controlled period close | Reproducible statements | Operational coordination |
| Versioned mappings | Historical consistency | Metadata management |
| Quorum writes | Prevent conflicting authority | Availability and latency trade-off |

A general ledger can compute balances from all lines on demand, but this becomes expensive as history grows. Transactional totals provide a fast path and independent recomputation detects drift. Event delivery is at least once; one committed effect is achieved by durable identity and atomic updates, not a claim of exactly-once networking. A balanced journal is necessary but not sufficient for correct accounting. Human review and source reconciliation remain essential.

## 12 — Cost

Illustrative USD unit prices, 730 hours and 30 days; not vendor quotations.

| Resource | Calculation | Monthly USD |
|---|---|---:|
| API replicas | 6 × 730 × 0.10 | 438.00 |
| Database nodes | 3 × 730 × 0.80 | 1,752.00 |
| Hot journal storage | 405 × 0.12 | 48.60 |
| Broker nodes | 3 × 730 × 0.20 | 438.00 |
| Broker storage | 63 × 0.10 | 6.30 |
| Reporting workers | 4 × 730 × 0.10 | 292.00 |
| Response transfer | 1,800 × 0.08 | 144.00 |
| Monitoring | fixed | 300.00 |
| **Partial total** | | **3,418.90** |

The estimate excludes long-term archive, backups, indexes, reporting storage, reconciliation compute, cross-region transfer, support and taxes. At 90 million journals/month the partial cost is about $0.000038 per journal. It is not a commercial price. Benchmark node sizes and retention needs before capacity procurement.

## 13 — Security

Enforce book-scoped authorization on every operation and query. Separate accountant, approver, controller, auditor and service roles. Manual journal approval must bind to the exact draft version and exclude self-approval. Closing, reopening and corrections require attributable authorization. Encrypt transport, storage and backups; minimize personal data in journal descriptions. Use opaque source references rather than credentials or bank details. Restrict direct database writes and audit privileged access independently. Application immutability alone cannot prevent a privileged administrator from tampering; protected audit retention, independent reconciliation and backup verification provide additional evidence. Validate amounts, account status, date ranges and checked integer sums. Rate-limit bulk imports and exports. Retention and financial reporting obligations depend on jurisdiction; this is not a compliance certification.

## 14 — Observability

| Metric | Proposed alert |
|---|---|
| Unbalanced committed journals | Any nonzero: critical |
| Account recomputation mismatch | Any confirmed mismatch: critical |
| Posting p99 | Above 200 ms for 10 minutes |
| Serialization retries | Above 5% for 10 minutes |
| Projection lag p99 | Above 15 seconds |
| Oldest outbox age | Above 30 seconds |
| Close job age | Beyond configured deadline |
| Missing sequence | Persistent gap: investigate |
| Quorum health | Loss of majority: critical |

Trace book, journal, source event and close job IDs without sensitive payloads. Distinguish business validation failures from infrastructure errors. Monitor reconciliation exceptions by book, currency and age. A confirmed invariant violation requires stopping affected writes, preserving evidence and reviewed recovery, not automatic balance edits. Track close duration and report version changes for operational accountability.

## 15 — Simulation

See [simulation-spec.md](simulation-spec.md). Learners use fictional currency units to post balanced journals, inspect account totals, close a period and observe projection lag. The simulation demonstrates duplicate requests, unbalanced rejection, rollback, close races, correction and stale leadership. It is a specification rather than a deployed accounting application. Core invariants are debit sum equals credit sum, one committed journal per economic key, no ordinary posting into a closed period and report completeness through its cutoff.

## 16 — Design Challenge

Design a platform supporting 174 peak journals/s and 1,737 reads/s. Demonstrate the four story journals and reconcile the trial balance to 1,200 on each side. Explain how a period close races a posting and show both legal outcomes. Design a report manifest that remains reproducible after account mapping changes. Simulate a 30-second worker outage and calculate recovery with ongoing arrivals. Explain how a lost commit response differs from a rejected journal. Deliver a schema, sequence diagram, capacity estimate, failure matrix and evidence for each invariant. A design that only balances entries without checking periods and source identity is incomplete.

## 17 — AI Interview

| Question | Expected answer direction |
|---|---|
| 1. Why double entry? | Balanced economic effects and audit evidence |
| 2. Are balanced journals always correct? | No; source and classification checks |
| 3. How are drafts separated? | Explicit state and approval hash |
| 4. How are duplicate events handled? | Durable key and canonical hash |
| 5. What happens after lost response? | Retry same key |
| 6. How does close prevent races? | Shared transactional period guard |
| 7. How is a report reproducible? | Cutoff and mapping version |
| 8. How are corrections recorded? | Linked new journal |
| 9. How do projections handle replay? | Atomic deduplication and watermark |
| 10. Why partition by book? | Atomicity and tenant isolation |
| 11. How is failover safe? | Quorum and fencing |
| 12. Why reconcile external evidence? | Detect missing or misclassified balanced events |

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | FR and NFR |
| Scalability | 15 | Book partitioning and workload |
| Reliability | 15 | Atomicity, recovery, fencing |
| Latency and performance | 10 | Targets and isolation |
| Data design and consistency | 15 | Journals, periods and snapshots |
| Security | 10 | Authorization and approvals |
| Cost efficiency | 10 | Partial cost model |
| Trade-off justification | 10 | Alternatives |
| Observability and operations | 5 | Metrics and recovery |
| **Total** | **100** | |

Score each dimension 0–4: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(score/4 × weight). Record reviewer evidence; no score assigned without review.
