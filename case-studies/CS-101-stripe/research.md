# CS-101 — Design Stripe

> **Content status:** Educational reference design. This document proposes a Stripe-inspired payment platform; it does not describe Stripe's private production architecture. Workload, cost and performance figures are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 101 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-101 |
| System name | Stripe |
| Real-world reference | Stripe (reference product, not an asserted architecture source) |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 101 |
| Difficulty | Advanced (proposed) |
| Short description | Merchant-facing payment orchestration with durable financial records and settlement |
| Primary users | Merchants, customers, finance operators, support staff |
| Key concepts | Payment intents, idempotency, ledger, reconciliation, webhooks |
| Related component IDs | CMP-001 (Load Balancer); others pending catalogue mapping |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

A simulated card payment platform supports a single currency per payment, full capture, partial refunds and merchant payouts. An external processor handles card network interaction. Hosted tokenization keeps raw card data outside the proposed application. Cross-border conversion, lending, subscriptions and actual money movement are outside the exercise. All examples use synthetic accounts and integer minor currency units.

## 01 — Story

A merchant sells an item for $100. The merchant creates a payment intent and presents a hosted payment interface. The customer supplies a payment method to the external tokenization provider. The merchant receives an opaque reference rather than card details. The payment service validates ownership, amount and currency before initiating authorization. Authorization may require customer authentication; it does not mean that funds have been captured or settled.

After authorization, the merchant requests capture. The platform records a durable operation before contacting the processor. If the response is lost, the merchant sees a pending state rather than an invented success or failure. A reconciliation worker queries the processor using the original operation reference. Once capture is confirmed, the platform posts a balanced ledger journal and emits a durable event. The merchant receives a signed webhook and may independently retrieve the payment state. A later payout transfers available merchant funds, subject to settlement and holds. A refund is a separate operation linked to the original capture.

The central challenge is not merely serving high traffic. It is preserving financial correctness despite retries, concurrent requests, asynchronous processor responses and regional failures. A successful HTTP response, an accepted authorization and an available merchant balance are three different facts. The interface must explain these differences to prevent premature fulfillment or double payment.

## 02 — Requirements

| ID | Functional requirement |
|---|---|
| FR1 | Create and retrieve merchant-owned payment intents |
| FR2 | Confirm payment using an opaque payment method token |
| FR3 | Track customer authentication and authorization outcomes |
| FR4 | Capture an authorized payment once |
| FR5 | Create partial or full refunds within captured amount |
| FR6 | Record immutable balanced journals per currency |
| FR7 | Calculate pending and available merchant balances |
| FR8 | Initiate and reconcile merchant payouts |
| FR9 | Deliver signed merchant webhooks with retries |
| FR10 | Reconcile processor records and surface exceptions |

| ID | Non-functional requirement (proposed target) |
|---|---|
| NFR1 | 99.95% monthly intent API availability |
| NFR2 | Internal intent retrieval p95 below 150 ms, excluding external calls |
| NFR3 | No duplicate logical capture or refund posting |
| NFR4 | Every posted journal balances independently by currency |
| NFR5 | Merchant isolation enforced on every access |
| NFR6 | Webhook first attempt within 60 seconds for 99% of events under normal load |
| NFR7 | Zero acknowledged financial journal loss within the configured quorum failure model |
| NFR8 | Regional recovery target 15 minutes, subject to quorum and processor reconciliation |

Availability and latency are targets, not guarantees. Processor-dependent confirmation has a separate latency distribution. Financial mutation endpoints may deliberately become unavailable when authority is uncertain. The platform never substitutes a stale replica balance for authorization to spend funds. An availability target does not justify weakening financial invariants.

## 03 — Scale

Assume 1 million active merchants, 10 million payment intents per day, 8 million capture operations, 400,000 refunds, 100,000 payouts and 50 million API reads. Assume a peak multiplier of five over daily average. These counts represent distinct logical operations; retries are modeled separately. Use decimal storage units throughout.

| Operation | Daily volume | Peak per second (rounded up) |
|---|---:|---:|
| Intent creation | 10,000,000 | 579 |
| Capture | 8,000,000 | 463 |
| Refund | 400,000 | 24 |
| Payout | 100,000 | 6 |
| API reads | 50,000,000 | 2,894 |
| Webhook events | 30,000,000 | 1,737 |

Peak = ceil(daily volume / 86,400 × 5). Assume three webhook events per intent on average across all event types, one destination per event and 10% additional delivery attempts. The simulated arrival rate is ceil(1,737 × 1.10) = 1,911 attempts/s. Ten workers at 250 attempts/s each provide 2,500 attempts/s, leaving 589 attempts/s spare. A 30-second worker outage accumulates 57,330 attempts. Ideal recovery is ceil(57,330 / 589) = 98 seconds, assuming no further outage and constant arrivals. These normalized worker rates are not benchmarks. Merchant endpoint latency and retry scheduling require separate production measurements.

Assume each of 8.5 million daily capture, refund and payout journals has four entries averaging 200 bytes each. Logical journal entry storage is 6.8 GB/day; 30 days at three replicas is 612 GB. This excludes indexes, intent records, audit logs, backups and processor files. Thirty million webhook events at 1 KB each require 30 GB/day, or 630 GB for seven days at three replicas. Retention must be determined by legal and operational requirements, not by these example windows. Long-term ledger history cannot simply be discarded after 30 days.

## 04 — Naive Architecture

![V1](architecture.png)

A single application accepts requests, calls a processor and stores payment state and ledger entries in a relational database. A unique constraint on merchant and idempotency key prevents duplicate local creation. A transaction can commit payment state and journal together. This is a useful starting point because the database provides a clear consistency boundary.

The external processor is not part of that database transaction. A crash after the processor accepts a capture but before the local commit creates uncertainty. Holding a database lock across the network call increases contention without solving the atomicity problem. The prototype must therefore persist a pending operation before calling the processor and recover ambiguous outcomes. Even a small deployment requires this discipline.

## 05 — Problems

| Problem | Consequence | Mitigation |
|---|---|---|
| Lost processor response | Unknown capture outcome | Query original operation; reconcile |
| Concurrent capture | Duplicate financial effect | Conditional state transition and stable operation ID |
| Concurrent refunds | Refund total exceeds capture | Reserve refundable amount transactionally |
| Duplicate webhook | Repeated merchant side effects | Stable event ID and receiver deduplication |
| Out-of-order event | Stale state overwrites new state | Version checks and authoritative retrieval |
| Hot merchant | Lock and partition contention | Per-account serialization with bounded queues |
| Stale balance | Incorrect payout approval | Authoritative balance reservation |
| Regional split brain | Conflicting journals | Quorum and fencing |

A timeout is evidence of missing information, not proof that a payment failed. Repeating a request with a fresh operation identifier may create a second external effect. The system retains the original identifier and refuses unsafe automatic retries if the processor cannot guarantee idempotency. Operators investigate unresolved cases using processor reports. Customer-facing status remains pending until evidence supports a terminal transition.

## 06 — Architecture Evolution

### V2 — Replicated API
![V2](architecture-v2.png)

A load balancer distributes authenticated requests across stateless API instances. Read replicas serve historical payment views with explicit freshness semantics. Mutation requests and balance decisions use the primary authority. A cache may hold merchant configuration but never serves as the financial source of truth. Rate limits isolate merchants and prevent one integration from exhausting shared capacity.

### V3 — Durable asynchronous processing
![V3](architecture-v3.png)

Persist operation records and outbox events in the same transaction as local state. Workers dispatch processor operations with stable identifiers. A durable broker carries committed events to webhook and reconciliation consumers. The broker is at-least-once: consumers must deduplicate, and an outbox relay can safely republish after a crash. No broker acknowledgement alone proves money moved.

### V4 — Specialized financial architecture
![V4](architecture-evolved.png)

Payment orchestration, processor adapters, ledger posting, settlement and reconciliation become explicit responsibilities. For this educational design the authoritative payment state and ledger share a transactional financial store, even if separate service interfaces expose them. This avoids claiming atomic commits across independent databases. Refund and payout reservations are persisted before external submission. Webhook delivery and analytics remain asynchronous projections. Processor credentials are isolated from general API workers.

### V5 — Global architecture
![V5](architecture-global.png)

Route financial mutations to a home-region shard with a quorum-backed leader and fencing epoch. Regional API replicas can accept reads and forward writes. A failover requires proof that the new leader owns the shard; otherwise pause mutations. Replicated historical reads may lag. External operations in flight are reconciled before resuming uncertain actions. A regional outage cannot justify creating a fresh capture identifier for an already pending operation.

## 07 — Components

| Component | Responsibility | ID |
|---|---|---|
| Load balancer | Route requests to healthy API instances | CMP-001 |
| Merchant API | Authentication, validation, idempotency | TBD |
| Payment orchestrator | Intent and operation state transitions | TBD |
| Processor adapter | External authorization, capture and refund calls | TBD |
| Financial store | Authoritative operations, journals and reservations | TBD |
| Outbox relay and broker | Durable event distribution | TBD |
| Webhook workers | Signed delivery and retry scheduling | TBD |
| Settlement service | Pending to available balance and payout reservations | TBD |
| Reconciliation worker | Compare external evidence with local records | TBD |
| Risk review | Flag suspicious or disputed operations for review | TBD |

### Data model

PaymentIntent(intent_id, merchant_id, amount_minor, currency, status, version); Operation(operation_id, intent_id, kind, amount_minor, processor_ref, status); Idempotency(merchant_id, endpoint, key, request_hash, response_ref); Journal(journal_id, operation_id, currency, posted_at); Entry(journal_id, account_id, side, amount_minor); Outbox(event_id, aggregate_id, version, payload); Delivery(event_id, endpoint_id, attempt, status); Payout(payout_id, merchant_id, amount_minor, currency, status). Unique operation-to-journal mapping prevents duplicate posting. Foreign keys and tenant-aware queries protect ownership. Amounts are positive integers and currency is immutable within an operation. A request hash binds an idempotency key to its original parameters; a mismatch returns a conflict.

### Ledger example

For a $100 capture with a hypothetical $3 platform fee, debit processor receivable 10,000 cents; credit merchant pending payable 9,700 and fee revenue 300. When processor funds arrive, debit cash 10,000 and credit processor receivable 10,000. When merchant funds become available, debit merchant pending payable 9,700 and credit merchant available payable 9,700. A payout of 9,700 debits merchant available payable and credits cash once confirmed; while pending, a reservation prevents a second payout spending the same amount. This simplified example excludes taxes, processor fees and disputes. A $20 refund before payout, with fees retained under the example policy, debits merchant payable 2,000 and credits cash or processor clearing 2,000 according to actual settlement evidence. If insufficient merchant funds exist, route to a defined receivable or review policy rather than silently allowing an unsupported negative balance. Corrections use compensating journals, never edits to posted entries.

## 08 — Data Flow

Create intent: authenticate merchant, validate amount and currency, look up idempotency key, commit intent and response reference. Confirm: validate token ownership, create authorization operation, call adapter, persist confirmed or pending outcome. Capture: reserve authorized amount with a conditional transition, persist operation, submit with stable processor reference, reconcile uncertain responses, atomically post journal and outbox when confirmed. Refund: reserve remaining refundable amount, submit external operation, post refund journal only on confirmed outcome; release reservation on definitive failure. Payout: reserve available funds, submit payout, reconcile and post final journal or release reservation. Webhook: relay outbox event, sign payload, deliver, retry on transient failures, record acknowledgement. Receiver retrieves current state when event versions are out of order.

### API contracts

| Method and path | Contract |
|---|---|
| POST /v1/payment-intents | amount, currency, idempotency key; returns intent ID |
| POST /v1/payment-intents/{id}/confirm | token reference; returns authorization state |
| POST /v1/payment-intents/{id}/capture | idempotency key; returns operation state |
| GET /v1/payment-intents/{id} | merchant-scoped current state and version |
| POST /v1/refunds | intent ID, amount, key; returns refund ID |
| POST /v1/payouts | amount, currency, key; returns payout ID |

These are proposed educational endpoints, not exact Stripe API contracts. Pending operations return an explicit pending state. A client retry with identical key and parameters resolves to the same operation. A different key does not bypass the capture state guard. Authentication-required outcomes expose a provider-hosted next action without collecting sensitive authentication data locally.

## 09 — Failure Scenarios

| Failure | Recovery | Invariant |
|---|---|---|
| Processor timeout | Query original reference; await evidence | No second capture |
| Crash after external success | Reconciliation posts missing journal | One journal per operation |
| Broker unavailable | Retain outbox and retry relay | Committed events retained |
| Webhook endpoint unavailable | Bounded backoff and replay | Stable event identity |
| Refund race | Lock or compare-and-set refundable balance | Reserved plus refunded ≤ captured |
| Database leader loss | Quorum election and fencing | Single writer authority |
| Processor report mismatch | Exception queue and human review | No fabricated balancing entry |
| Payout timeout | Keep reservation until definitive result | No double spend |

Recovery runbooks distinguish safe replay of local events from external money-moving requests. The latter require processor-supported idempotency or confirmed absence of the prior effect. Reconciliation compares amount, currency, operation reference and status; mismatches are quarantined rather than automatically overwritten. An operator correction requires approval and a traceable compensating journal.

## 10 — Scaling

Partition intents by merchant and intent identifier, keeping operations for a payment together. Ledger accounts need a consistent authority for balance reservations. A large merchant can have multiple receiving subaccounts, but a payout must reserve against a consistent consolidated authority or explicit allocated balances. Arbitrary independent shards cannot each spend the same aggregate balance. Use bounded queues and backpressure for hot accounts; preserve correctness before optimizing throughput.

Scale read replicas and webhook workers independently. Webhook destinations have per-endpoint concurrency limits so a slow merchant does not block others. Retry scheduling uses durable timestamps and jitter, with dead-letter review after a configured retry horizon. The 2,500 attempts/s model covers delivery only; processor capacity, database commit latency and reconciliation throughput must be measured separately. Batch historical reports and use incremental reconciliation checkpoints. Load tests should use synthetic processor responses and test duplicate, delayed and ambiguous outcomes as well as ordinary success.

## 11 — Trade-offs

| Decision | Benefit | Cost or limitation |
|---|---|---|
| Shared transactional financial store | Atomic local state and journal | Scaling boundary and operational coupling |
| Asynchronous webhooks | Isolate merchant failures | Delayed and duplicate delivery |
| Stable operation IDs | Safe replay where supported | Retention and conflict handling |
| Quorum ownership | Prevent conflicting writes | Reduced availability during partitions |
| Hosted tokenization | Reduce sensitive data exposure | Provider dependency |
| Immutable journals | Auditable corrections | More storage and reconciliation complexity |

A distributed saga coordinates external operations but cannot roll back a card network action like a database transaction. Compensation is a new financial operation with its own outcome. Prefer explicit pending states over pretending distributed exactly-once execution exists. Read models may be eventually consistent, but financial decisions require authoritative state.

## 12 — Cost

| Item | Assumption | Monthly estimate |
|---|---|---:|
| API compute | 40 instances × $100 | $4,000 |
| Financial database | 12 nodes × $400 | $4,800 |
| Webhook workers | 10 × $100 | $1,000 |
| Journal hot storage | 612 GB × $0.10 | $61.20 |
| Webhook storage | 630 GB × $0.10 | $63 |
| Broker and reconciliation | fixed illustrative allowance | $2,000 |
| Monitoring and security | fixed illustrative allowance | $2,000 |
| Total | partial monthly model | $13,924.20 |

These are hypothetical unit prices, not vendor quotes. Excludes payment network fees, processor charges, taxes, egress, backups, long-term ledger retention, compliance staffing and disaster recovery capacity. Storage charges are steady-state examples for the stated windows, not a complete retention budget. Compute counts are planning placeholders requiring benchmarks. Cost optimization must not remove reconciliation or audit controls.

## 13 — Security

Use merchant-scoped credentials, least privilege, encrypted transport and storage, secret rotation and audited administrative access. Hosted tokenization reduces exposure to raw payment credentials; actual PCI DSS scope requires professional assessment. Never log card numbers, security codes, tokens or secrets. Sign webhook payloads and verify signatures and freshness at receivers. Protect webhook destination configuration against server-side request forgery using controlled outbound networking and destination validation. Require independent approval for manual financial adjustments and sensitive payout changes. Apply risk controls with human review and appeal where appropriate; do not expose private customer data to unrelated merchants. Retain audit records according to applicable obligations and restrict access. Use synthetic data in all educational demonstrations.

## 14 — Observability

Track intent creation latency, authorization outcomes, capture pending age, processor error rates, ledger posting lag, unbalanced journal rejection count, reconciliation exceptions, payout reservation age, webhook queue depth and delivery success. Alert on any invariant violation immediately. Separate processor declines from infrastructure failures. Measure latency percentiles by operation and provider; do not aggregate away a failing provider. Use correlation IDs across API, operation, journal and event without logging payment secrets. Monitor outbox oldest age and per-merchant delivery backlog. Reconciliation reports compare expected and actual settlement totals per currency and date. Define incident ownership and document recovery evidence before declaring financial incidents resolved.

## 15 — Simulation

The companion simulation uses synthetic operations and one-second queue ticks. Default webhook arrivals are 1,911 attempts/s and capacity is 2,500. A 30-second outage yields 57,330 queued attempts and 98 seconds ideal recovery. The state panel demonstrates one capture, refund reservation, duplicate requests, unknown processor outcomes and balanced journal posting. It is independent of the delivery queue. No actual processor integration or payment credentials are needed. Show authoritative state separately from delayed webhook delivery. A pending capture cannot become successful merely because a simulated delivery queue drains. Test every scenario against explicit invariants in simulation-spec.md.

## 16 — Design Challenge

Design a merchant payment platform handling the stated workload while a processor intermittently times out. Explain how a customer can retrieve a pending payment, how a merchant avoids duplicate fulfillment, how a refund race is serialized and how reconciliation repairs a missing local journal. Draw the transactional boundary and identify which events may be duplicated. Calculate webhook capacity after doubling arrivals and explain why adding workers cannot resolve a processor outage. Discuss regional failover when the old leader may still be active. Deliver a data model, API contract, failure table and cost assumptions. Acceptance requires balanced journals, one capture effect per intent under the stated processor contract, bounded refund reservations and no payout from stale balance.

## 17 — AI Interview

1. Why separate authorization from capture? Authorization reserves funds; capture initiates collection.
2. Why is an HTTP timeout ambiguous? The external effect may already have occurred.
3. How does idempotency work? Bind merchant, endpoint and key to request hash and operation.
4. Why use integer minor units? Avoid binary floating-point rounding errors.
5. How prevent concurrent refunds exceeding capture? Atomically reserve refundable amount.
6. Why use double-entry journals? Preserve balanced and auditable financial movements.
7. What if the broker duplicates an event? Deduplicate by stable event identity.
8. How handle out-of-order webhooks? Use version checks and retrieve authoritative state.
9. Why not pay out from a read replica? Lag can expose already reserved funds.
10. How recover after external success and local crash? Reconcile original operation and post once.
11. How prevent split brain? Quorum ownership and fencing, pausing uncertain writes.
12. What does the cost estimate omit? Processor fees, compliance, retention and other listed exclusions.

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Payment lifecycle and merchant journeys |
| Scalability | 15 | Workload, partitioning and queue capacity |
| Reliability | 15 | Reconciliation and failure recovery |
| Latency and performance | 10 | API targets and external latency separation |
| Data design and consistency | 15 | Journal balance, reservations and idempotency |
| Security | 10 | Tokenization, isolation and audit |
| Cost efficiency | 10 | Explicit partial cost model |
| Trade-off justification | 10 | Transaction boundaries and alternatives |
| Observability and operations | 5 | Metrics and runbooks |
| **Total** | **100** | |

Score each dimension from 0 to 4: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(score / 4 × weight). Human reviewers should record evidence and comments rather than treating the rubric as an automatic certification.
