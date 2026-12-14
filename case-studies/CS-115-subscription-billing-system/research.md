# CS-115 — Design Subscription Billing System

> **Content status:** Educational reference design. This document proposes a generic subscription billing platform, not any vendor's private production architecture. All workloads, prices and financial examples are illustrative; no live payment integration is required.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 115 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-115 |
| System name | Subscription Billing System |
| Real-world reference | Generic SaaS billing; Stripe Billing as a public product reference |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 115 |
| Difficulty | Advanced (proposed) |
| Short description | Convert subscription contracts and metered usage into reproducible invoices, coordinate collection and maintain auditable billing history. |
| Primary users | Subscribers, merchant administrators, finance teams, support operators |
| Key concepts | Versioned prices, usage aggregation, proration, invoices, dunning, idempotency, outbox, reconciliation |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

The reference platform supports fixed monthly fees and graduated usage pricing in one currency per subscription. Fixed fees are billed in advance and usage in arrears. Tax is supplied by a versioned external calculation interface; jurisdiction-specific tax law, revenue recognition and real payment credentials are outside scope. All examples use fictional minor currency units. Collection is delegated to a simulated payment processor. CS-114 owns recurring payment execution; CS-115 owns the contract, billable quantities, invoice and collection policy. An invoice is not itself evidence of a successful payment.

## 01 — Story

A small software company offers a monthly plan with an included allowance and charges for extra API requests. Customers expect predictable bills, the ability to upgrade, and a record of exactly what was charged. Initially the company uses a spreadsheet and a monthly script. As customers grow, the script runs twice after a restart, an upgrade changes the price of historical usage, and support cannot explain a disputed invoice.

The billing platform replaces the script with durable subscription contracts and explicit billing periods. A customer selects a published price version, sees the next renewal date, and receives an invoice with separate fixed and metered lines. The merchant can publish a new price without changing existing contracts. A payment timeout does not create a second collection automatically. Finance can reproduce an invoice using its original inputs even after the product catalogue changes.

A useful mental model is a restaurant tab: the menu determines prices, the order records consumption, the bill calculates the amount due, and payment settles the bill. These are separate facts. In a subscription product, the tab repeats across defined time windows, and some items are purchased before consumption. The system must therefore preserve both contractual time and processing time.

## 02 — Requirements

### Functional requirements

| ID | Requirement | Acceptance condition |
|---|---|---|
| FR-01 | Publish versioned plans and prices | Existing subscriptions retain their assigned version |
| FR-02 | Create and modify subscriptions | Changes have explicit effective timestamps and history |
| FR-03 | Generate billing periods | Unique period identity; no overlapping recurring base periods |
| FR-04 | Accept usage events | Stable event identity prevents double counting |
| FR-05 | Rate usage and fixed fees | Reproduce totals from immutable input snapshots |
| FR-06 | Calculate proration and discounts | Explicit rounding and deterministic application order |
| FR-07 | Finalize invoices | One regular invoice per subscription cycle; immutable finalized lines |
| FR-08 | Coordinate collection | Stable collection identity and no second attempt while outcome is unknown |
| FR-09 | Manage cancellation and dunning | Policy-driven retries and entitlement transitions |
| FR-10 | Correct and reconcile bills | Linked credit/debit documents and auditable exceptions |

### Non-functional requirements

| ID | Proposed target | Measurement |
|---|---|---|
| NFR-01 | 99.9% read API availability | Successful valid reads per month |
| NFR-02 | p95 API read latency below 250 ms | Gateway histogram excluding client network |
| NFR-03 | p95 usage acknowledgement below 300 ms | Durable ingestion acknowledgement |
| NFR-04 | 99% of eligible invoices finalized within 2 hours of cutoff plus grace | Cycle completion metrics |
| NFR-05 | Zero duplicate finalized regular invoices | Database invariant and audit |
| NFR-06 | Zero duplicate economic collection effects | Processor and ledger reconciliation |
| NFR-07 | RPO zero for acknowledged authority writes under modeled single replica failure | Quorum failover tests |
| NFR-08 | RTO under 15 minutes for modeled regional failover with quorum available | Recovery drill |

These are design targets, not measured guarantees. An invoice blocked by missing usage or tax evidence is visible as an exception rather than silently counted as complete. Availability must not override financial correctness.

## 03 — Scale

Assume 6 million active monthly subscriptions, 30-day planning months, 200,000 renewal invoices per day, 60 million usage events per day, 4 million status reads per day and 400,000 invoice workflow jobs per day. Real calendar months are not fixed 30-day intervals; the planning approximation is used only for capacity.

| Workload | Average per second | Peak (10×, rounded up) |
|---|---:|---:|
| Usage events | 694.44 | 6,945 |
| Renewal invoices | 2.31 | 24 |
| Status reads | 46.30 | 463 |
| Workflow jobs | 4.63 | 47 |

A renewal spike can exceed the daily-average multiplier: if 400,000 invoices become eligible together and must finish in two hours, the minimum completion rate is 55.56 invoices/s. Provision a separate finalization pool of 8 workers at 10 invoices/s each, giving 80/s and approximately 83.3 minutes to process the burst in ideal conditions. This assumes tax and usage snapshots are ready and no contention; measure actual service time and reserve capacity for retries.

For workflow delivery assume 10% extra attempts at peak: ceil(47 × 1.1) = 52/s. Four workers at 25/s provide 100/s, leaving 48/s spare. A 30-second worker outage produces 1,560 attempts of backlog in the simplified model. Recovery after restoration takes ceil(1560/48) = 33 seconds. Usage ingestion is separate: 16 partitions at 500 events/s provide 8,000/s before replication overhead. A hot tenant may exceed one partition even if aggregate capacity is sufficient.

Storage uses decimal units. Usage records at 200 bytes each consume 12 GB/day raw, or 1.08 TB for 30 days with three copies. Invoices at 4 KB each consume 0.8 GB/day, or 72 GB for 30 days with three copies. Annual raw invoice storage is 292 GB. Workflow events at 500 bytes each consume 0.2 GB/day or 4.2 GB for seven days with three copies. Status responses averaging 2 KB generate 8 GB/day. Indexes, backups, compression and replication traffic are not included in these estimates.

## 04 — Naive Architecture

![V1](architecture.png)

A single application exposes subscription and usage APIs, stores plans, contracts and events in a relational database, and runs a scheduled billing task. For each due subscription it queries usage, calculates the amount, inserts an invoice and calls the payment adapter. This is easy to explain and suitable for a synthetic prototype.

Even V1 needs a unique cycle key and an immutable price snapshot. A database transaction can protect invoice creation but cannot atomically commit an external payment. Calling the processor while holding a database lock increases contention and still leaves uncertainty if the response is lost. Instead persist a collection intent and execute it after commit. The prototype can poll that intent table before a dedicated broker is introduced.

## 05 — Problems

| Problem | Consequence | Required improvement |
|---|---|---|
| Scheduler restarts | Duplicate invoice attempts | Unique cycle key and durable cursor |
| Mutable price | Historical bill changes | Immutable version and rating snapshot |
| Duplicate usage | Inflated charges | Source-scoped event deduplication |
| Late usage | Incomplete bill | Grace window and correction policy |
| Concurrent upgrade | Inconsistent proration | Serialize contract changes |
| Processor timeout | Unknown collection outcome | Stable attempt identity and reconciliation |
| Renewal burst | Missed invoice SLA | Partitioned scheduler and worker pools |
| Reporting lag | Misleading paid status | Authority read for critical decisions |

A timestamp alone is not a safe billing cursor. Multiple subscriptions may share a renewal instant, so a cursor must include a stable tie-breaker or use durable work claims. A retry must not recalculate a finalized invoice using current prices. A late event cannot simply be inserted into a closed invoice; the correction must reference the original service period.

## 06 — Architecture Evolution

### V2 — Replicated API

![V2](architecture-v2.png)

A load balancer distributes requests to stateless replicas. The contract database is authoritative for subscription versions, cycle identities and invoice state. Scheduler replicas claim due work using leases and conditional updates. Lease expiration permits recovery but does not prove the previous worker stopped; finalization checks a fencing token or unique cycle constraint at commit. Read replicas serve historical views with visible freshness metadata.

### V3 — Durable asynchronous workflow

![V3](architecture-v3.png)

Usage ingestion acknowledges only after durable storage. Normalization and aggregation workers consume events at least once, deduplicate by source identity and maintain versioned period totals. The scheduler writes a billing job and outbox record in the same transaction. A relay publishes to a broker; workers can replay safely. A dead-letter queue preserves malformed messages for investigation, not automatic deletion. Separate usage and invoice queues prevent ingestion spikes from starving renewals.

### V4 — Specialized billing architecture

![V4](architecture-evolved.png)

The catalogue publishes immutable price versions. Contract authority records effective intervals. Metering owns raw events and aggregate snapshots. Rating is a deterministic computation over a sealed usage snapshot, contract segments, discount rules and tax quote. Invoice authority validates the snapshot versions and finalizes one regular invoice per cycle. Collection workers delegate payment execution to a simulated processor using a durable intent. Dunning consumes definitive outcomes and applies policy. Reconciliation compares invoice, payment and ledger evidence; it never silently rewrites finalized documents.

The boundary between rating and finalization matters: rating can run multiple times, but only the authority can commit a legal invoice identity. A draft can be discarded or recalculated. Finalization stores input hashes, rule versions and totals, then emits an outbox event. If a concurrent contract change affects the billed interval, a stale draft is rejected and recomputed. Changes after finalization use linked adjustments.

### V5 — Multi-region ownership

![V5](architecture-global.png)

Route each subscription to a home shard with a quorum-backed write authority. Regional APIs can accept reads from replicas but forward authoritative mutations to the current leader. On failover a new epoch fences the old leader; workers must validate epoch at the durable commit boundary. External calls also need stable processor identities because database fencing alone cannot cancel an already dispatched request. If quorum is unavailable, pause financial mutations and show pending status. Restore from backups and replay outbox records with deduplication. Regional replicas are not independent writers for the same contract.

## 07 — Components

| Component | Responsibility | Durable state |
|---|---|---|
| API gateway / load balancer | Authentication, routing, quotas | Configuration |
| Catalogue | Immutable plan and price versions | Price versions |
| Contract authority | Subscription lifecycle and effective intervals | Subscription and segments |
| Usage ingestion | Validate and deduplicate events | Raw event identity and payload |
| Metering workers | Aggregate usage by period | Versioned snapshots |
| Scheduler | Find due cycles and claim jobs | Cycle and lease |
| Rating engine | Deterministic line calculation | Rule version and input hash |
| Invoice authority | Finalize and issue corrections | Invoice and lines |
| Collection adapter | Coordinate synthetic payment | Intent and attempt |
| Dunning / entitlement | Policy-driven service state | Policy and transition history |
| Reconciliation | Compare independent evidence | Exceptions and resolution records |
| Outbox / broker | Durable asynchronous delivery | Event identity and offsets |

### Logical data model

```sql
price_version(price_id, version, currency, base_minor, rules_json, PRIMARY KEY(price_id,version))
subscription(tenant_id, subscription_id, state, anchor, timezone, version, PRIMARY KEY(tenant_id,subscription_id))
contract_segment(subscription_id, effective_from, effective_to, price_id, price_version)
usage_event(tenant_id, source_id, event_id, subscription_id, occurred_at, quantity, payload_hash, PRIMARY KEY(tenant_id,source_id,event_id))
billing_cycle(subscription_id, cycle_start, cycle_end, state, epoch, PRIMARY KEY(subscription_id,cycle_start))
invoice(invoice_id, subscription_id, cycle_start, kind, currency, total_minor, snapshot_hash, state)
invoice_line(invoice_id, line_no, amount_minor, rule_version, evidence_ref, PRIMARY KEY(invoice_id,line_no))
collection_intent(invoice_id, intent_id, amount_minor, state)
collection_attempt(intent_id, attempt_no, provider_key, state, UNIQUE(provider_key))
outbox(event_id, aggregate_id, version, payload, published_at)
```

This is schema notation, not executable DDL. Production keys must include tenant scope wherever identifiers are not globally unique. A partial unique index on regular invoices enforces one per cycle; adjustment documents have separate identities and original invoice references. Non-overlapping contract segments require a range exclusion constraint or serialized validation. Monetary values use integer minor units; rating uses exact decimal arithmetic before documented rounding. Never mix currencies in an invoice. Usage quantity units and allowable precision are defined by the meter.

### API contracts

| Method and path | Behaviour |
|---|---|
| POST /v1/subscriptions | Create contract with request idempotency key |
| POST /v1/subscriptions/{id}/changes | Apply version-checked effective change |
| POST /v1/usage-events | Accept durable source event or return existing result |
| GET /v1/subscriptions/{id} | Return authoritative contract and next boundary |
| GET /v1/invoices/{id} | Return immutable finalized lines and current collection status |
| POST /v1/invoices/{id}/adjustments | Authorized correction with reason and stable key |

A reused idempotency key with a different canonical payload returns conflict. Authentication and tenant authorization precede lookup. A usage acknowledgement means stored, not billed. Invoice payment state is derived from confirmed allocations, not from the mere existence of an attempt. All write responses include stable resource identity and version.

## 08 — Data Flow

See `data-flow.md` for sequence diagrams and failure branches.

### Billing cycle and usage

Use half-open intervals [start,end) in the subscription's contractual timezone, stored as UTC instants. A monthly anchor on the 31st clamps to the last day of shorter months but returns to the 31st when possible. Explicitly define handling of daylight-saving ambiguity and nonexistent local times; this design resolves to the earlier valid instant for ambiguous times and the next valid instant for gaps. A usage event at the exact end belongs to the next period. The ingestion timestamp determines lateness, not the service period. A configurable grace period allows delayed events before the usage snapshot is sealed. Events received afterward are evaluated for a linked adjustment.

### Worked rating example

A 30-day illustrative cycle has an old monthly price of 3,000 units and a new price of 6,000 units. The customer upgrades with 10 days remaining. The original base fee was already invoiced in advance. Credit unused old service: 3,000 × 10/30 = 1,000. Charge remaining new service: 6,000 × 10/30 = 2,000. Net proration is 1,000. This is a separate adjustment or a line on the next invoice according to the contract; do not charge the entire new monthly price for the partial period.

For a separate graduated meter example, 1,000 units are included, the next 500 cost 2 minor units each and additional units cost 1 each. Usage of 1,700 costs 500 × 2 + 200 × 1 = 1,200. This differs from volume pricing, where one rate may apply to all billable units. The price version declares the model. For a synthetic invoice with base 6,000 and usage 1,200, a 10% discount on base only is 600; subtotal is 6,600. An illustrative 5% tax quote on that subtotal is 330; total is 6,930. This is arithmetic, not tax guidance. The rounding policy rounds each final line half-up to minor units and sums the rounded lines; tax uses the quote's explicit basis. Negative adjustments follow the same signed rounding convention.

### Finalization and collection

The worker seals a usage snapshot and obtains a tax quote. Rating produces draft lines and a hash of canonical inputs. The authority locks the cycle, validates the contract version and snapshot identity, inserts invoice and lines, marks cycle finalized and inserts an outbox event atomically. Collection begins only after commit. A timeout leaves the attempt UNKNOWN. Query or reconcile the same provider identity before any new attempt. A definitive retryable failure may permit a new attempt under policy and valid authorization. Confirmed success is applied once using a unique provider transaction identity. Partial payments allocate only the confirmed amount; the invoice remains partially paid until its outstanding amount reaches zero.

## 09 — Failure Scenarios

| Failure | Detection | Recovery and invariant |
|---|---|---|
| Duplicate scheduler claim | Unique cycle conflict | Return existing invoice; no second regular invoice |
| Worker crashes before commit | Lease expiry | Reclaim and rerate; no partial invoice |
| Worker crashes after commit | Outbox lag | Replay event; same invoice identity |
| Usage replay with changed payload | Hash conflict | Quarantine and investigate |
| Late usage after seal | Event-time comparison | Linked adjustment, never mutate final lines |
| Tax quote unavailable | Dependency error | Hold draft; do not invent tax |
| Processor timeout | Attempt deadline | UNKNOWN, reconcile same identity |
| Duplicate success webhook | Unique provider transaction | Apply allocation once |
| Cancellation during dispatch | Contract version and intent state | Prevent new unauthorized attempts; resolve in-flight outcome |
| Regional partition | Quorum/epoch failure | Pause authority writes, recover with fencing |

Cancellation at period end prevents renewal of the next period, but does not erase legitimate outstanding invoices. Immediate cancellation uses explicit effective time and adjustment policy. The cancellation API cannot promise reversal of an already authorized in-flight payment; it reports the unresolved state. Dunning must distinguish a definitive decline from a transport timeout. Support sees the evidence and can escalate exceptions without bypassing accounting controls.

## 10 — Scaling

Partition contracts by stable subscription identity within tenant. Keep cycle and invoice authority colocated to avoid distributed transactions for ordinary finalization. Usage ingestion may partition by subscription and meter; a hot subscription can use deterministic subpartitions and merge sealed aggregates. Deduplication remains authoritative across retries. A single large tenant should not monopolize shared workers: apply per-tenant quotas, weighted fair scheduling and bounded batch sizes.

Maintain a due-time index rather than scanning all six million contracts every minute. Use bounded claims ordered by due time and identity, with lease expiration and backoff. Partition large historical tables by time for retention, but retain identity tombstones for the supported replay horizon. Archive immutable invoice evidence to durable storage with checksum verification. Deleting raw usage before the dispute window expires prevents reproducibility, so retention is a policy decision rather than a purely technical optimization.

Use a separate pool for interactive reads, metering, rating and collection. Scale on oldest eligible job age and measured service rate, not queue depth alone. A million jobs due tomorrow are different from a thousand jobs overdue today. Cache immutable price versions by versioned key; do not cache mutable authorization as the final authority. For regional recovery, test restoration of contract versions, sealed snapshots, invoices and pending collection identities together. Replaying only invoices without attempts can create duplicate external effects.

## 11 — Trade-offs

| Choice | Benefit | Cost / alternative |
|---|---|---|
| Immutable price versions | Reproducible bills | More versions and migration logic |
| Advance base, arrears usage | Predictable base revenue and measured consumption | Two service intervals on one invoice |
| Grace window | Fewer late corrections | Delayed invoice availability |
| Exact decimal rating | Deterministic amounts | More explicit rounding rules |
| Transactional invoice authority | Strong uniqueness | Per-shard write bottleneck |
| At-least-once delivery | Recoverable workflows | Deduplication required |
| Home-region ownership | Clear consistency boundary | Cross-region write latency |
| Separate entitlement policy | Explicit grace and cancellation | More state coordination |

An alternative is to delegate all billing to an external provider. That reduces operational burden but introduces dependency and limits custom rating. Another alternative is real-time invoicing for every usage event, which improves immediacy but creates excessive documents and rounding complexity. This reference design chooses periodic aggregation and explicit corrections because the educational objective is reproducible billing under failure. It does not claim this choice fits every merchant.

## 12 — Cost

Illustrative monthly partial infrastructure model, not a vendor quote. Assume 730 hours/month, 30 days of retained hot data, and the workload in Section 03.

| Item | Calculation | USD/month |
|---|---|---:|
| API replicas | 6 × 730 × 0.05 | 219.00 |
| Metering workers | 16 × 730 × 0.06 | 700.80 |
| Invoice workers | 8 × 730 × 0.06 | 350.40 |
| Workflow workers | 4 × 730 × 0.05 | 146.00 |
| Database nodes | 6 × 730 × 0.20 | 876.00 |
| Hot usage storage | 1080 GB × 0.10 | 108.00 |
| Hot invoice storage | 72 GB × 0.10 | 7.20 |
| Broker storage | 4.2 GB × 0.10 | 0.42 |
| Response transfer | 240 GB × 0.09 | 21.60 |
| **Partial total** | | **2,429.42** |

Excluded: broker compute, tax service, processor fees, backups, monitoring, support, cross-region transfer, security tooling, database I/O and taxes. The worker counts are capacity assumptions, not benchmark results. A sensitivity analysis should vary usage volume, retention, worker throughput and peak concentration. Doubling raw usage doubles its storage component and may require additional partitions; it does not necessarily double all infrastructure costs.

## 13 — Security

Use tenant-scoped authorization on every resource, including usage events and invoice exports. Separate merchant administration, support, finance approval and read-only audit roles. Require dual approval for high-impact manual adjustments under a configurable policy. Preserve reason codes and evidence references. Never store raw card data in the billing service; the educational adapter uses synthetic tokens only. Verify webhook signatures and replay windows, then deduplicate event identities; signature verification alone does not establish business correctness.

Encrypt transport and storage, rotate secrets, restrict worker service identities and redact personal data from logs. Validate quantities, currency, effective timestamps and price versions. Bound request sizes and rate-limit usage ingestion per tenant. Detect anomalous usage spikes before finalization and route suspicious data to review rather than silently charging. Export audit records to restricted immutable storage. Retention and deletion policies must account for applicable accounting obligations; this case study does not prescribe legal retention periods.

## 14 — Observability

| Metric | Proposed alert or use |
|---|---|
| Due cycle age | Oldest eligible cycle exceeds 2 hours |
| Usage ingestion lag | Sustained lag threatens grace window |
| Snapshot completeness | Missing expected source watermark |
| Duplicate invoice conflicts | Investigate abnormal increase |
| Rating failures | Group by rule version and reason |
| Unknown collection age | Escalate beyond configured SLA |
| Invoice-to-ledger mismatch | Any unexplained amount difference |
| Outbox lag | Oldest unpublished event exceeds 60 seconds |
| Quorum and epoch errors | Immediate authority health alert |
| API p95 latency | Sustained breach of 250 ms target |

Trace subscription, cycle, invoice and attempt identities across asynchronous hops. Avoid customer identifiers as unbounded metric labels. Maintain dashboards for invoice completion, late usage, payment outcomes and reconciliation exceptions. A runbook for delayed invoices checks source watermarks, worker capacity, tax availability and authority health before increasing retries. An incident review records the affected cycle range and whether any finalized document or collection effect was duplicated.

## 15 — Simulation

The companion `simulation-spec.md` defines a deterministic synthetic environment with 12 controls and nine scenarios. Learners can change arrival rates, worker capacity, grace windows and payment outcomes. The queue model is separate from the financial state model: increasing workers cannot resolve an unknown payment outcome or missing evidence. The simulator shows draft versus finalized invoices, unique cycle identity, usage deduplication, adjustments and collection state. It must not connect to real payment services. A passing run preserves all invariants even when availability is reduced.

## 16 — Design Challenge

Design a billing platform for the stated six million subscriptions. A renewal burst of 400,000 cycles arrives together, a usage source is delayed, and a processor returns unknown outcomes. Explain how to meet the two-hour target for eligible cycles without charging from incomplete evidence. Show the schema constraint for one regular invoice, the transaction boundary for finalization, and the recovery path after a lost response. Calculate the effect of halving worker throughput: 8 × 5 = 40 invoices/s, so the burst takes 10,000 seconds (about 2.78 hours), exceeding the target. Propose a capacity or scheduling change and state its cost and limitations. Include an upgrade example and explain why a finalized invoice cannot be edited in place.

## 17 — AI Interview

| Question | Expected reasoning |
|---|---|
| 1. Billing versus payment processing? | Invoice obligation versus collection execution |
| 2. Why version prices? | Historical reproducibility |
| 3. How avoid duplicate invoices? | Unique cycle identity and atomic finalization |
| 4. How deduplicate usage? | Source-scoped identity and payload hash |
| 5. How handle month-end anchors? | Explicit calendar policy and half-open periods |
| 6. How calculate proration? | Effective segments, credit and charge, rounding |
| 7. Graduated versus volume pricing? | Different tier application semantics |
| 8. What if usage arrives late? | Grace window and linked correction |
| 9. What if collection times out? | Unknown state and same-identity reconciliation |
| 10. How handle cancellation races? | Version check and in-flight outcome distinction |
| 11. How scale renewal bursts? | Due index, partitioning and measured capacity |
| 12. How fail over safely? | Quorum, fencing, stable external identity |

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Contract, usage, invoice and collection journeys |
| Scalability | 15 | Burst sizing and partitioning |
| Reliability | 15 | Outbox, replay and recovery |
| Latency and performance | 10 | API and cycle targets |
| Data design and consistency | 15 | Versioned inputs, unique cycle and immutable lines |
| Security | 10 | Tenant isolation and audit |
| Cost efficiency | 10 | Transparent partial cost model |
| Trade-off justification | 10 | Alternatives and limitations |
| Observability and operations | 5 | Metrics and runbooks |
| **Total** | **100** | |

Score each dimension from 0 (missing or incorrect), 1 (mentioned), 2 (partially explained), 3 (correct and justified), to 4 (detailed, measurable and handles edge cases). Weighted score = sum(score / 4 × weight). A reviewer should attach evidence and comments; this is not an automatic certification.
