# CS-111 — Design Payment Reconciliation System

> **Content status:** Educational reference design. This document proposes a generic payment reconciliation service; it does not describe any vendor's private production architecture. All workload and cost figures are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 111 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-111 |
| System name | Payment Reconciliation System |
| Real-world reference | Generic processor and bank reconciliation |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 111 |
| Difficulty | Advanced (proposed) |
| Short description | Compare independent financial records and resolve discrepancies with auditable evidence. |
| Primary users | Finance operations, accountants, auditors |
| Key concepts | Matching, ingestion, settlement, exceptions, lineage, idempotency |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

Synthetic single-currency payment data, daily processor reports and bank statements. No live payment connections or credentials. Reconciliation observes and compares records; the ledger owns postings and the settlement service owns movement of funds. Cross-currency matching, chargeback adjudication and statutory reporting are extensions. All amounts are integer minor units, with currency explicit even in the single-currency prototype.

## 01 — Story

A merchant receives a daily processor report showing captured payments, refunds, fees and a net payout. The bank statement shows a deposit. Finance needs to know whether the deposit corresponds to the expected payout, and whether each underlying payment is represented exactly once. Comparing the total alone is insufficient: two errors of equal magnitude can cancel each other. Comparing individual payments alone is also insufficient because the bank deposit is typically aggregated.

Consider three captures of 10000, 20000 and 5000 minor units. A refund of 4000 and fees of 1000 yield a net payout of 30000. The bank reports 30000. This is consistent only if the individual capture and refund identifiers match, the fees are supported by the processor report, and the bank deposit is linked to the correct payout. A second deposit of the same amount on the same day is not interchangeable evidence. A missing capture may be a timing difference rather than lost funds. The system preserves both facts and the reasoning used to classify them.

The operator begins with a dashboard showing source completeness, unmatched records, outstanding amounts and age. Opening a case reveals original evidence, normalized fields, candidate matches and the applicable rule version. A reviewer can approve a proposed correction but cannot edit the original evidence. If a financial correction is needed, a separate ledger service receives an authorized request and returns a durable reference. Reconciliation verifies that reference in a later run rather than assuming that sending the request corrected the books.

## 02 — Requirements

| ID | Functional requirement |
|---|---|
| FR1 | Import internal ledger extracts, processor reports and bank statements. |
| FR2 | Validate manifests, schemas, counts, currencies and control totals. |
| FR3 | Preserve original evidence and normalized records with lineage. |
| FR4 | Deduplicate imports and identify conflicting revisions. |
| FR5 | Match individual payment and refund records using scoped identifiers. |
| FR6 | Match payout groups and bank deposits using allocation records. |
| FR7 | Classify missing, duplicate, amount, currency and timing discrepancies. |
| FR8 | Support exception ownership, review and evidence-backed resolution. |
| FR9 | Submit approved adjustment requests to the authoritative ledger and verify outcomes. |
| FR10 | Produce reproducible reconciliation reports and audit exports. |

| ID | Non-functional target (proposed) |
|---|---|
| NFR1 | 99.9% monthly availability for operator APIs. |
| NFR2 | p95 dashboard reads below 500 ms for indexed queries. |
| NFR3 | Complete daily matching within 2 hours after all required sources arrive. |
| NFR4 | Zero duplicate active allocations for a source record. |
| NFR5 | No silent loss of acknowledged evidence. |
| NFR6 | Tenant isolation and role-based access for all records. |
| NFR7 | Reproduce reports using pinned input and rule versions. |
| NFR8 | Regional recovery target RTO 30 minutes; RPO zero for quorum-committed case decisions under modeled single-region loss. |

Availability targets exclude upstream source arrival from the matching deadline, but source lateness is measured separately. An incomplete source must never be represented as a successful reconciliation. A dashboard can remain available while the matching pipeline is delayed, provided the freshness watermark is visible.

## 03 — Scale

Assume 2 million internal rows, 2 million processor rows and 100000 bank rows per day. The bank rows are fewer because deposits aggregate payments. Total input is 4.1 million rows/day. At 1 KB per normalized row, raw normalized storage is 4.1 GB/day; 30 days with three replicas is 369 GB. Annual unreplicated normalized storage is 1496.5 GB. Original files, indexes, allocation records and backups are additional. At 500 bytes per original row on average, evidence storage is 2.05 GB/day before compression.

The two-hour processing window requires 4,100,000 / 7200 = 569.45 rows/s, rounded up to 570. Provision 8 workers at 100 rows/s each, giving 800 rows/s and 230 rows/s spare at the rounded target. With 10% retry amplification the target becomes 627 attempts/s and spare capacity becomes 173. A 30-second outage at this attempt rate creates 18810 queued attempts. Ideal recovery is ceil(18810 / 173) = 109 seconds after restoration, assuming arrivals remain constant. This is a simplified capacity model, not a guarantee of matching throughput.

Assume 1% of internal records need investigation: 20000 exceptions/day. At 5 minutes each this is 1667 staff-hours/day, so automatic classification, source completeness and grouping by root cause are essential. A missing report should create a source-level incident rather than millions of independent manual tasks. Track both affected records and grouped incidents so operational efficiency does not conceal financial exposure.

## 04 — Naive Architecture

![V1](architecture.png)

A single application uploads CSV files into a relational database, joins payment IDs, compares amounts and displays unmatched rows. This is suitable for a small controlled dataset. Use a transaction for importing a batch and keep a unique source identifier. Even the prototype must retain original evidence and avoid directly changing financial balances.

A simple equality join works when both systems share a stable transaction identifier. It fails when one payment has multiple captures or refunds, when processor IDs are reused across merchants, or when a bank statement represents a group of transactions. The prototype should explicitly reject ambiguous joins rather than select the first matching row. A human reviewer can inspect these cases while the architecture evolves.

## 05 — Problems

| Problem | Consequence | Required improvement |
|---|---|---|
| Duplicate report delivery | Double counting | Content hash and source identity |
| Late or missing report | False exceptions | Completeness watermark |
| Different time zones | Incorrect day grouping | Preserve event time and business date |
| Aggregate payouts | Incorrect one-to-one matching | Explicit allocation model |
| Concurrent matching | Double allocation | Transactional uniqueness |
| Rule changes | Irreproducible reports | Versioned runs |
| Manual edits | Lost audit trail | Append-only decisions |
| Large source outage | Exception flood | Source-level incident grouping |

A particularly dangerous case is a report that has the expected filename but different contents. Treat it as a revision or conflict, never silently overwrite the prior object. A second risk is using a timestamp window as proof of identity. Time is useful for candidate retrieval, but it cannot establish that two records describe the same economic event. The system must separate candidate generation from final allocation.

## 06 — Architecture Evolution

### V1 — Single application

Import, match and review in one process. The relational database stores evidence metadata, records and decisions. This minimizes infrastructure overhead but couples large imports to interactive queries.

### V2 — Replicated API

![V2](architecture-v2.png)

Place stateless operator APIs behind a load balancer. Store original files in immutable versioned object storage and normalized records in the database. Use read replicas for historical reports only; authoritative case decisions use the primary. The API returns a durable import identifier rather than waiting for a large file to finish processing.

### V3 — Durable asynchronous ingestion

![V3](architecture-v3.png)

A durable queue separates ingestion from matching. Workers validate and normalize source rows, record progress, and publish ready events through an outbox. Acknowledgment occurs after the database commit. Replayed messages are safe because import and row identities are unique. Poison records are quarantined with a reason and do not silently disappear. A scheduler starts matching only after the required source manifests are complete.

### V4 — Specialized reconciliation

![V4](architecture-evolved.png)

Separate candidate matching, allocation authority, exception workflow and reporting. Matching workers propose candidate edges; the allocation authority atomically checks available amounts and persists decisions. The exception workflow tracks ownership and approvals. A ledger adapter sends authorized adjustment requests and observes their outcomes. A reporting projection builds dashboards from durable events. Original evidence remains accessible through scoped references.

### V5 — Multi-region recovery

![V5](architecture-global.png)

Route each tenant or reconciliation partition to one authoritative leader backed by a three-region consensus group. A quorum of two is required for committed decisions. Minority partitions cannot create allocations or approve corrections. Evidence objects must be durably replicated before a manifest is marked ready. A failover worker resumes from committed checkpoints and uses the same operation identifiers. Cross-region read projections may lag and expose their watermark. This favors financial correctness over write availability during a partition.

## 07 — Components

| Component | Responsibility | State |
|---|---|---|
| Import API | Register source delivery | Manifest identity |
| Evidence store | Preserve original files | Versioned objects and hashes |
| Normalizer | Validate and canonicalize rows | Checkpoints |
| Scheduler | Gate runs on completeness | Source watermarks |
| Candidate matcher | Generate deterministic candidates | Rule version |
| Allocation authority | Commit exclusive or partial allocations | Transactional database |
| Exception workflow | Review and approve decisions | Case history |
| Ledger adapter | Request and verify corrections | Stable operation IDs |
| Reporting worker | Build reports and dashboards | Projection watermark |

### Data model

| Entity | Important fields and constraints |
|---|---|
| Manifest | tenant, source, report_id, revision, hash, expected_count, control_total, state; unique scoped report revision |
| SourceRow | manifest_id, row_number, external_id, event_type, amount_minor, currency, event_time, business_date; unique manifest and row number |
| Run | tenant, scope, input_manifest_ids, rule_version, state, watermark |
| Allocation | run_id, left_row, right_row, allocated_minor, decision_id, state |
| Exception | case_id, type, affected_rows, owner, status, version |
| Decision | decision_id, actor, reason, evidence_refs, prior_version, timestamp |
| Adjustment | operation_id, case_id, approval_id, ledger_reference, state |
| Outbox | event_id, aggregate_id, version, payload, delivery_state |

Use composite tenant keys on every relationship. A row may participate in multiple allocations only where the rule permits partial matching; the sum of active allocated amounts must not exceed its normalized allocatable amount. Lock involved rows in deterministic order, validate remaining capacity and write allocations and outbox events in one transaction. An exclusive match is the special case of allocating the full amount. Superseding a decision requires an explicit release or replacement transaction with history retained.

### API contracts

| Operation | Contract |
|---|---|
| POST /imports | Manifest metadata and idempotency key; returns import ID |
| GET /imports/{id} | Validation status, counts and completeness |
| POST /runs | Pinned manifest IDs and rule version; returns run ID |
| GET /runs/{id} | Progress, watermark and control totals |
| GET /exceptions | Tenant-scoped cursor pagination |
| POST /exceptions/{id}/decisions | Expected version, evidence, reason and action |
| GET /reports/{id} | Immutable report version and lineage |

Identical retries return the original operation; changed payloads under the same key return conflict. Optimistic version checks prevent two reviewers from overwriting each other's decisions. Authorization is checked on every request, including evidence retrieval. An accepted adjustment request is not a confirmed posting; its status remains pending until the ledger confirms it.

## 08 — Data Flow

See [data-flow.md](data-flow.md) for sequence diagrams and matching rules.

First register the report identity and hash. Store the original object, verify its checksum and parse into staging. Compare expected row counts and control totals before marking the manifest ready. Pin the complete manifest set and rule version in a run. Normalize identifiers, signs, currencies and event types without losing raw values. Match internal captures and refunds to processor events by scoped identifiers, then aggregate processor events into payout groups. Compare each group with bank deposits using payout references and allocation totals.

For the example in section 01, expected net is 35000 - 4000 - 1000 = 30000. If the bank deposit is 29900, the residual is 100. Do not automatically classify it as a fee: a fee must have supporting evidence. If two deposits of 15000 are explicitly associated with the same payout, allocate both and verify their total. If no reliable association exists, keep the case ambiguous. Store the exact rule and evidence that led to each match.

A report is finalized only when its input set is complete and every record is classified. A finalized report may still contain unresolved exceptions; report completeness and financial reconciliation success are different states. Later evidence produces a new report version rather than rewriting the earlier result.

## 09 — Failure Scenarios

| Failure | Handling | Verification |
|---|---|---|
| Duplicate file | Return existing manifest | Row count unchanged |
| Conflicting revision | Quarantine or explicit supersession | Both hashes retained |
| Partial upload | Keep manifest incomplete | No run starts |
| Worker crash after commit | Replay with same identity | No duplicate allocation |
| Late statement | Mark source pending | No premature missing classification |
| Ambiguous candidates | Open exception | No automatic allocation |
| Concurrent reviewers | Reject stale version | One accepted decision |
| Ledger response lost | Query stable operation ID | No second correction |
| Quorum lost | Reject new decisions | No split-brain allocation |

Recovery must distinguish a failed request from an unknown outcome. If an adjustment was submitted but the response was lost, the adapter queries the ledger using the original operation ID. If the ledger cannot establish the outcome, the case remains pending. A retry with a new identity could create a duplicate financial correction. The same principle applies to allocation commits whose responses are lost.

## 10 — Scaling

Partition normalized records by tenant, source and business-date bucket. Candidate retrieval uses indexes on scoped external ID, event type, currency and payout reference. Exact identifier matching is approximately linear with indexed lookups; unrestricted pairwise comparison is quadratic and unsuitable for millions of rows. Bound candidate sets for fallback matching and route ambiguous groups to review.

Large merchants may dominate a partition. Split ingestion by file chunk and candidate generation by stable identifier hash, but keep allocation authority consistent for records that can compete for the same amount. Payout groups that span chunks require a completeness barrier. Use a separate queue for interactive review events so bulk imports cannot starve operator actions. Apply backpressure when database latency rises, and scale workers only after checking database and object storage capacity.

For historical reprocessing, create a new run with pinned inputs. Do not overwrite active allocations from another run without an explicit promotion transaction. A shadow run can compare proposed results without creating authoritative allocations. This enables rule evaluation on old evidence and prevents a new rule from silently changing closed reports.

## 11 — Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Batch matching | Complete source windows | Delayed visibility |
| Streaming provisional matches | Early alerts | More revisions |
| Exact identifiers | High precision | Lower recall when IDs missing |
| Heuristic candidates | Better investigation coverage | Ambiguity and review burden |
| Immutable evidence | Auditability | Storage and retention cost |
| Strong allocation consistency | Prevents double counting | Coordination latency |
| Read projections | Fast dashboards | Eventual consistency |

Choose batch finalization with optional provisional alerts. Use exact identifiers for automatic decisions and conservative fallback rules for candidate suggestions. Amount and date alone are insufficient for automatic matching. A tolerance is a documented business rule, not permission to discard residuals. Every residual remains visible and must be classified. A manual decision must retain the evidence and reason, and high-risk adjustments require independent approval.

## 12 — Cost

Illustrative monthly infrastructure budget, not vendor pricing:

| Item | Assumption | Monthly USD |
|---|---|---:|
| API replicas | 4 × 80 | 320 |
| Matching workers | 8 × 100 | 800 |
| Database compute | 3 × 300 | 900 |
| Normalized storage | 369 GB × 0.12 | 44.28 |
| Evidence storage | 61.5 GB × 0.03 | 1.85 |
| Queue and reporting | fixed estimate | 300 |
| Monitoring | fixed estimate | 200 |
| Total | rounded | 2566.13 |

This partial estimate excludes long-term evidence retention, backups, indexes, cross-region transfer, support, taxes and staffing. Evidence storage assumes one billed copy for the 30-day hot tier; additional regional copies increase cost. Manual review can dominate infrastructure cost, so measure exceptions per thousand records and time to resolution. Do not reduce review cost by automatically accepting uncertain matches.

## 13 — Security

Use synthetic identifiers in the educational environment. In a production design, minimize sensitive data, tokenize references where possible, encrypt transport and storage, and restrict access to original evidence. Separate importer, reviewer, approver and auditor roles. Require independent approval for financial adjustments; the reconciliation service itself has no authority to move funds. Audit every decision, evidence access and policy change. Protect audit records from ordinary application modification.

Validate uploaded file types and sizes, parse in isolated workers, and escape spreadsheet formula-like values in exports. Verify source authenticity through configured trust relationships and manifests. A checksum establishes integrity relative to an expected hash, not authenticity by itself. Keep secrets outside source code and rotate service credentials. Retention and deletion must follow applicable legal and contractual requirements; no specific jurisdictional compliance is asserted here.

## 14 — Observability

Track source arrival lag, completeness, normalization rejects, matched counts and amounts, unresolved residuals by currency, exception age, queue lag, allocation conflicts, adjustment pending duration and projection watermark. Use correlation IDs linking manifest, run, row, decision and ledger operation. Avoid raw financial details in general logs.

Alert when a required source misses its expected window, when a manifest fails control totals, when queue age threatens the two-hour deadline, or when an allocation invariant fails. An invariant failure should stop affected authoritative writes and trigger investigation. Dashboards must show both count-based and amount-based metrics; a high match percentage can hide a large unmatched amount. Define match rate using eligible complete-source records, and report incomplete-source counts separately.

## 15 — Simulation

See [simulation-spec.md](simulation-spec.md). The simulation uses fictional rows, a deterministic queue model and a transactional allocation state machine. Learners can vary worker capacity, arrival rate, retry amplification, source delay, mismatch rate and other controls. It demonstrates why a matching result is not a financial posting, why completeness matters, and why a retry must preserve identity.

The baseline has 570 unique rows/s, 627 attempts/s and capacity 800 attempts/s. During a 30-second outage the queue grows to 18810 attempts; recovery requires 109 seconds at 173 spare attempts/s. The simulation reports backlog separately from unmatched financial records. A duplicate report does not increase the count of unique source rows. An ambiguous candidate never becomes an automatic match.

## 16 — Design Challenge

Design a reconciliation service for a fictional merchant with 4.1 million daily source rows. Explain how you handle a processor report arriving two hours late, a payout split into two bank deposits, a duplicate report and a lost adjustment response. Provide a schema, matching policy, state diagram, capacity calculation and failure recovery plan. Demonstrate that two concurrent workers cannot allocate the same amount twice. Show how a new rule version can be tested without changing a finalized report. Evaluate the effect of doubling the input rate while keeping worker capacity fixed.

## 17 — AI Interview

| Question | Expected reasoning |
|---|---|
| 1. Why reconcile independent sources? | Detect omissions and discrepancies not visible in one system. |
| 2. Why is total equality insufficient? | Offset errors can cancel. |
| 3. How do you deduplicate files? | Scoped identity, revision and hash. |
| 4. What if a source is late? | Completeness gate and pending status. |
| 5. How do you match aggregate payouts? | Explicit allocations and control totals. |
| 6. How do you prevent double allocation? | Atomic capacity checks and locks. |
| 7. What if two candidates are equally plausible? | Review rather than arbitrary selection. |
| 8. How do you handle a lost correction response? | Query stable operation identity. |
| 9. Why version rules? | Reproducibility and safe shadow runs. |
| 10. How do you scale matching? | Partitioned indexed candidates and bounded fallback. |
| 11. What happens during quorum loss? | Stop authoritative writes. |
| 12. What metrics matter? | Completeness, residual amounts, age and lag. |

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

Score each criterion from 0 to 4: 0 missing or incorrect, 1 mentioned without explanation, 2 partially explained, 3 correct and reasonably justified, 4 detailed, measurable and handles edge cases. Weighted score = sum(score / 4 × weight). A design that permits duplicate active allocations, silently ignores residuals or directly edits source evidence requires correction regardless of its numerical score.
