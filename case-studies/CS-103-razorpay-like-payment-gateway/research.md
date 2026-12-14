# CS-103 — Design Razorpay-like Payment Gateway

> **Content status:** Educational reference design. This document proposes a generic Razorpay-inspired merchant payment gateway; it does not describe Razorpay's private production architecture. Numerical workload, cost and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 103 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-103 |
| System name | Razorpay-like Payment Gateway |
| Real-world reference | Razorpay (reference product only) |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 103 |
| Difficulty | Advanced (proposed) |
| Short description | Merchant payment acceptance across multiple payment rails |
| Primary users | Merchants, customers, finance and support operators |
| Key concepts | Orders, payment attempts, routing, reconciliation, settlement |
| Related component IDs | CMP-001 (Load Balancer); others pending catalogue mapping |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

All transactions are synthetic INR transactions in integer paise. External UPI, card and net banking providers are simulated. This design does not implement actual bank connectivity, credential collection, lending, foreign exchange or regulatory certification. Merchant settlement is modeled as a separate financial obligation. Provider-specific capabilities must be validated before real deployment.

## 01 — Story

A merchant creates an order for INR 1,000. The gateway records the merchant, amount and currency and returns an opaque order identifier. The customer chooses a supported payment method in a hosted checkout. The gateway creates a payment attempt linked to that order and selects a healthy eligible provider. The customer completes authentication in the provider-controlled environment. A browser redirect alone is not proof of payment: the gateway waits for an authenticated provider result or obtains authoritative status through reconciliation.

For cards, authorization and capture may be separate operations. For a UPI-like immediate debit rail, confirmed success is modeled as a captured payment, without inventing a separate card-style authorization. Net banking may return a pending result after redirect. The gateway presents these differences through a common order status while retaining rail-specific state and provider identifiers. A merchant can query the order when a notification is delayed.

Suppose the provider confirms payment but the response to the gateway times out. The attempt enters UNKNOWN rather than FAILED. The gateway prevents a second attempt while the first can still succeed, and queries the provider through a reconciliation worker. Only a definitive unsuccessful outcome allows another attempt. If a late conflicting success is discovered, it is recorded as an exception and resolved through a controlled refund workflow; the original evidence is never discarded.

After capture, the gateway creates balanced journal entries and a durable event in the same transaction. A merchant webhook may be delivered more than once, so the merchant uses the event identifier to deduplicate fulfillment. Settlement happens later when the provider funds are reconciled and merchant obligations are eligible. A refund changes financial obligations but does not erase the original payment. The customer and merchant can therefore trace the entire lifecycle from order creation through settlement.

## 02 — Requirements

| ID | Functional requirement | Acceptance condition |
|---|---|---|
| FR1 | Merchant onboarding | Only approved synthetic merchants can accept payments |
| FR2 | Order creation | Immutable merchant, amount and currency |
| FR3 | Hosted checkout | Rail selection without gateway storing authentication secrets |
| FR4 | Payment routing | Choose eligible healthy provider before submission |
| FR5 | Payment lifecycle | Explicit pending, unknown and terminal outcomes |
| FR6 | Capture | Never exceed authorized amount |
| FR7 | Refund | Successful plus reserved refunds cannot exceed capture |
| FR8 | Webhooks | Signed, durable, at-least-once events |
| FR9 | Settlement | Reconciled eligible obligations paid once |
| FR10 | Reconciliation | Detect missing, duplicate and conflicting external records |

| ID | Non-functional requirement | Proposed target |
|---|---|---|
| NFR1 | Order API availability | 99.95% monthly |
| NFR2 | Order API latency | p95 under 200 ms excluding external calls |
| NFR3 | Financial integrity | Balanced journals and unique operation references |
| NFR4 | Webhook freshness | p95 first attempt within 10 seconds under normal load |
| NFR5 | Recovery | No acknowledged journal loss within quorum failure model |
| NFR6 | Isolation | Merchant-scoped authorization on every object |
| NFR7 | Auditability | Trace every financial transition to evidence |
| NFR8 | Scalability | Sustain stated peak and isolate unhealthy providers |

These are design targets, not measured service levels. External payment completion is separately measured because customer authentication and bank processing are outside gateway control. A successful HTTP response may mean that an operation was accepted, not that money moved. A status contract must make this distinction explicit to merchants. Availability of order creation is not equivalent to availability of every payment rail.

## 03 — Scale

Assume 500,000 active merchants, 12 million orders/day, 10 million payment attempts/day, 8 million captures/day, 400,000 refunds/day, 100,000 settlements/day, 60 million status reads/day and 24 million webhook events/day. Use 5× average as a planning peak and 86,400 seconds/day. These volumes are independent illustrative workload inputs, not a measured conversion funnel.

| Operation | Daily volume | Peak requests/sec (rounded up) |
|---|---:|---:|
| Orders | 12,000,000 | 695 |
| Attempts | 10,000,000 | 579 |
| Captures | 8,000,000 | 463 |
| Refunds | 400,000 | 24 |
| Settlements | 100,000 | 6 |
| Reads | 60,000,000 | 3,473 |
| Webhook events | 24,000,000 | 1,389 |

Assume 10% additional webhook attempts and round up: ceil(1389 × 1.10) = 1528 attempts/sec. Eight normalized workers at 250 attempts/sec provide 2000 attempts/sec, leaving 472 spare. These are benchmark assumptions requiring load testing; endpoint latency and connection limits affect actual throughput. A 30-second total worker outage accumulates 45,840 attempts in the simplified queue model; ideal recovery is ceil(45840/472) = 98 seconds.

Assume two ledger entries per capture, refund and settlement, each 400 bytes. Daily entry storage = (8,000,000 + 400,000 + 100,000) × 2 × 400 = 6.8 GB. Thirty days with three replicas = 612 GB. Webhook payloads at 1 KB each require 24 GB/day and 504 GB for seven days with three replicas. Indexes, backups, provider evidence and additional journal lines are excluded. Decimal units are used throughout. Status reads at 2 KB each transfer 120 GB/day before protocol overhead. Peak read payload bandwidth = 3473 × 2000 × 8 = 55.568 Mbps.

## 04 — Naive Architecture

![V1](architecture.png)

Start with a single application and transactional database. The application authenticates merchants, creates orders, invokes a simulated provider and records outcomes. A single database transaction can update the order, attempt and journal together. This is a useful prototype because constraints and state transitions are easy to inspect. A synchronous webhook call, however, couples merchant endpoint availability to payment completion. A provider timeout can occupy application threads and a restart can lose work held only in memory.

The database should already enforce unique merchant operation keys and balanced journal posting. These correctness rules are not optional optimizations to introduce only at scale. The prototype should use a durable pending record before any external submission. A transaction cannot atomically commit both the local database and an external bank, so the design must explicitly model ambiguous outcomes even in V1.

## 05 — Problems

Provider outages have uneven effects: one bank or payment rail can fail while others remain healthy. A shared connection pool can cause unrelated checkout requests to stall. Blindly retrying a timed-out payment through another provider can create two charges. An order status inferred from a redirect may be forged or stale. Repeated callbacks can create duplicate journal entries if handlers lack durable operation identity.

Large merchants generate hot partitions and webhook bursts. A slow merchant endpoint should not block other tenants. Settlement files can arrive late, omit records or include adjustments. A payment marked successful by a provider is not necessarily already funded in the gateway bank account. A single mutable balance column cannot explain historical changes or distinguish available obligations from funds in transit.

Caching introduces another correctness boundary: a stale read can be acceptable for a dashboard with a timestamp, but not for deciding whether another payment or refund is allowed. The authoritative database must decide financial mutations. The system needs separate failure budgets for API acceptance, external processing, reconciliation and notification delivery rather than hiding them behind a single success metric.

## 06 — Architecture Evolution

### V2 — Replicated API

![V2](architecture-v2.png)

Introduce a load balancer, stateless API replicas, read replicas and a cache for non-authoritative merchant configuration. Separate provider connection pools by rail. The primary database remains the authority for payment and journal changes. Read replicas can serve history but status immediately after mutation must use the primary or a session consistency token. Cache invalidation uses versioned configuration; revoked merchant access is checked against authoritative policy.

### V3 — Durable asynchronous processing

![V3](architecture-v3.png)

Persist an operation before dispatch. A worker claims it with a lease and submits a stable provider reference. The provider result is committed with a journal and transactional outbox record when applicable. A broker transports events to webhook and reconciliation workers. Broker acknowledgement is not proof of financial completion. Consumers deduplicate by event ID and maintain operation versions. A crash after external submission but before local commit produces UNKNOWN and triggers status reconciliation, not a new charge.

### V4 — Specialized gateway

![V4](architecture-evolved.png)

Separate merchant/order API, payment orchestrator, routing policy, rail adapters, financial authority, reconciliation and settlement. Routing selects only providers supporting the requested rail, currency and merchant configuration. Health signals inform routing before dispatch; once an outcome is ambiguous the original provider reference remains pinned. The financial authority owns payment transitions and journal posting. Settlement uses reconciled records and durable batch identities. Webhook workers operate independently of checkout.

### V5 — Global availability

![V5](architecture-global.png)

Route merchant mutations to an owning region backed by a quorum-replicated financial store. Other regions serve explicitly stale-tolerant reads. Failover requires a new fenced ownership epoch accepted by the database. A disconnected former owner cannot write. External submissions already in flight may still complete, so recovery must reconcile outstanding provider references before releasing ambiguous operations. This design favors consistency over accepting writes during loss of quorum.

## 07 — Components

| Component | Responsibility | ID |
|---|---|---|
| Load balancer | Distribute stateless API traffic | CMP-001 |
| Merchant API | Authentication, orders and status | TBD |
| Hosted checkout | Consent and provider handoff | TBD |
| Orchestrator | Payment state machine and durable operations | TBD |
| Router | Eligibility and health-based provider choice | TBD |
| Rail adapters | Normalize provider results without losing evidence | TBD |
| Financial store | Orders, operations, journals and outbox | TBD |
| Broker | Durable event delivery | TBD |
| Webhook workers | Signed merchant notifications | TBD |
| Reconciliation | Compare provider and bank records | TBD |
| Settlement | Reserve and discharge merchant obligations | TBD |

### Data model

| Entity | Key and important fields |
|---|---|
| Merchant | merchant_id, status, configuration_version |
| Order | order_id, merchant_id, amount_minor, currency, status, version |
| Attempt | attempt_id, order_id, rail, provider_ref, state, version |
| Operation | operation_id, merchant_id, idempotency_key, request_hash, state |
| Journal | journal_id, operation_id unique, currency, effective_at |
| Entry | journal_id, account_id, debit_minor, credit_minor |
| Refund | refund_id, capture_id, amount_minor, state |
| Settlement | settlement_id, merchant_id, amount_minor, state |
| Outbox | event_id, aggregate_id, version, payload, published_at |

Use integer paise and a single currency per journal. The sum of debit entries equals the sum of credit entries. A unique operation ID prevents posting the same journal twice. A merchant-scoped idempotency key binds to a canonical request hash; reuse with different parameters returns conflict. Provider references are unique within their provider namespace. An order permits only one active unresolved attempt and one successful full capture in this simplified design. Partial capture is outside scope, but partial refunds are supported.

## 08 — Data Flow

See `data-flow.md` for sequence diagrams. Create order with `POST /orders`, amount and currency; return order ID and status. Start attempt with `POST /orders/{id}/attempts` and a rail selection. All mutation endpoints require merchant-scoped idempotency. `GET /orders/{id}` returns the current state and version. `POST /payments/{id}/refunds` creates a durable refund reservation. Merchant ownership is checked on every request, not inferred from an opaque identifier.

For a synthetic INR 1,000 capture with no fees, debit provider receivable 100,000 paise and credit merchant payable 100,000. When provider funds arrive, debit cash and credit provider receivable for the same amount. Settlement debits merchant payable and credits cash when the payout is confirmed. A refund before settlement debits merchant payable and credits refund payable; confirmed refund discharges refund payable against cash. After settlement, refund funding requires a separately approved merchant receivable or reserve; do not silently make a payable negative. Each journal is balanced and linked to a distinct operation. The storage estimate uses two-entry journals as a simplified lower bound, not the complete lifecycle total.

The payment state machine is CREATED → SUBMITTED → AUTHORIZED (card only) → CAPTURED, with PENDING/UNKNOWN possible after submission and FAILED only on definitive evidence. Immediate-debit rails can transition directly from SUBMITTED to CAPTURED. A captured order cannot regress to failed because an older callback arrives. Refund and settlement have independent state machines; they do not overwrite the capture. Callback verification precedes deduplication and transition checks. A conflicting terminal result is quarantined for reconciliation.

## 09 — Failure Scenarios

| Failure | Response | Invariant |
|---|---|---|
| Lost provider response | Mark unknown and query original reference | No blind second charge |
| Duplicate callback | Verify and deduplicate | One journal per operation |
| Database commit failure | Reconcile provider result | No false success |
| Broker outage | Retain durable outbox | Financial commit independent of delivery |
| Slow merchant endpoint | Isolate queue and retry with backoff | Other merchants unaffected |
| Concurrent refunds | Reserve under transaction | Total refunds bounded by capture |
| Settlement timeout | Keep obligation reserved pending evidence | No duplicate payout |
| Regional partition | Reject unfenced writes | Single financial authority |

Recovery operators should have a read-only evidence view by default. Corrections require an approved compensating journal rather than editing historical entries. Reconciliation compares amount, currency, provider reference and operation type, not merely the number of transactions. Missing records remain open until evidence resolves them; an aged exception is escalated, not automatically treated as a failure.

## 10 — Scaling

Partition order and attempt data by merchant and order identifier, with a directory mapping each order to its financial authority. Large merchants may need multiple order partitions, but a refund must execute against the original capture's authority. Merchant settlement across partitions requires a durable aggregation and reservation protocol; do not assume a cross-shard balance update is atomic. A simpler initial implementation keeps merchant financial obligations on one transactional shard and scales read projections separately.

Webhook workers use per-merchant concurrency limits and fair scheduling. An endpoint that returns errors receives bounded exponential backoff and a dead-letter record for authorized replay. Replay preserves event identity. Provider routing uses separate bulkheads, bounded queues and circuit breakers. A circuit breaker stops new dispatches but does not resolve previously submitted attempts. Capacity planning must include provider quotas and latency distributions; adding API replicas alone cannot increase external rail capacity.

For a hot merchant, isolate webhook traffic from financial writes and split read-only history by time range. Use pagination with stable `(created_at, id)` ordering. Avoid an unbounded scan of pending operations by indexing next reconciliation time. Backpressure should reject new work before durable acceptance when queue limits are reached; accepted operations remain recoverable. Measure queue age, not only count, because a small queue of old unknown payments can be more serious than a large fresh notification queue.

## 11 — Trade-offs

| Decision | Alternative | Rationale |
|---|---|---|
| Hosted checkout | Collect credentials directly | Reduce sensitive data exposure |
| Durable operation before submission | Synchronous stateless call | Recover ambiguous outcomes |
| Single financial authority | Multi-master last-write-wins | Prevent conflicting monetary mutations |
| Async webhook | Inline merchant callback | Isolate merchant outages |
| Versioned state | Arrival-order updates | Prevent stale callback regression |
| Conservative routing | Retry across providers immediately | Avoid duplicate charges |

A strong consistency boundary adds latency and can reduce write availability during partitions. That is acceptable for money movement, while catalog-like merchant configuration and history can use weaker consistency where explicitly labeled. The gateway should expose pending status instead of promising instant success for every rail. A unified API simplifies merchant integration but must preserve rail-specific semantics internally; otherwise a card authorization and a confirmed immediate debit could be incorrectly treated as equivalent.

## 12 — Cost

Illustrative monthly infrastructure assumptions, not vendor quotes:

| Item | Calculation | USD/month |
|---|---|---:|
| API replicas | 20 × 120 | 2400 |
| Webhook workers | 8 × 100 | 800 |
| Financial database | assumed provisioned cluster | 5000 |
| Broker | assumed provisioned cluster | 1500 |
| Ledger storage | 612 GB × 0.10 | 61.20 |
| Event storage | 504 GB × 0.10 | 50.40 |
| Read transfer | 120 GB × 30 × 0.08 | 288 |
| Monitoring and reconciliation | assumed | 1500 |
| Total | partial estimate | 11599.60 |

Provisioned cluster charges are assumed to exclude the separately listed storage. Real costs depend on region, retention, indexes, backup, availability and provider contracts. Payment processing fees, taxes, chargebacks, staffing and compliance costs are excluded. Cost optimization must not weaken journal durability or reconciliation. Batch non-urgent notifications and archive older evidence according to approved retention policy rather than deleting records needed for financial audit.

## 13 — Security

Use hosted provider authentication; never store card security codes, UPI PINs, bank passwords or real credentials in the exercise. Encrypt data in transit and at rest, isolate merchant tenants and restrict service identities to their required operations. Verify callback authenticity using the provider's documented mechanism, preserve raw evidence securely and reject invalid signatures. Outbound merchant events are signed and timestamped; receivers deduplicate stable event IDs. Rotate keys with an explicit overlap policy.

Apply merchant onboarding and risk review before enabling payment acceptance. Risk controls should be explainable and reviewed by authorized personnel; a risk score alone is not proof of fraud. Rate limit abusive requests and protect administrative actions with least privilege and approval workflows. Logs redact tokens, account identifiers and sensitive payloads. PCI DSS and applicable Indian payment rules require independent specialist assessment; this educational design does not establish compliance. Use only synthetic data in demonstrations.

## 14 — Observability

| Signal | Proposed alert or investigation |
|---|---|
| Order API p95 | Above 200 ms for sustained window |
| Unknown attempt age | Above rail-specific reconciliation threshold |
| Journal imbalance | Any nonzero imbalance; stop affected posting |
| Duplicate operation conflicts | Unexpected increase by merchant |
| Webhook oldest age | Above delivery objective |
| Provider timeout rate | Elevated by rail and provider |
| Settlement discrepancy | Any unexplained monetary difference |
| Ownership rejection | Investigate unexpected stale epoch |

Trace order ID, operation ID and event ID across services without exposing credentials. Distinguish provider decline, customer cancellation, timeout and internal error. Track successful captures separately from accepted requests. Reconciliation dashboards show unmatched records by age and amount, with restricted access. Run synthetic end-to-end checks and restore drills; verify that recovered journal totals match the authoritative checkpoint. A service-level objective should specify its measurement window and exclusions rather than silently removing inconvenient failures.

## 15 — Simulation

See `simulation-spec.md`. The simulation has two independent panels: a synthetic financial state machine and a webhook queue. The default queue receives 1528 attempts/sec and processes up to 2000/sec. A 30-second worker outage produces 45,840 backlog; recovery takes 98 seconds under constant arrivals and full restored capacity. The queue model uses normalized attempt jobs, not actual provider payment retries.

The financial panel shows a synthetic order, provider outcome, captured amount, reserved refunds and balanced journal totals. A timeout sets UNKNOWN; an explicit reconciliation action supplies synthetic authoritative evidence. Duplicate operations do not add journals. A refund reservation is checked against the remaining captured amount. The panel demonstrates correctness even while notifications are delayed. No external payment endpoints or real financial data are used.

## 16 — Design Challenge

Design a gateway that handles twice the default order traffic while one provider is unavailable. Explain how new eligible attempts are routed, how previously submitted unknown attempts are reconciled and how merchant webhooks remain isolated. Estimate required webhook workers for twice the default attempt load: 3056/sec requires at least 13 workers at 250/sec merely to keep up; 16 workers provide 4000/sec and 944 spare. Explain why this does not establish sufficient payment processing capacity.

Deliver a state diagram, transaction boundaries, partition strategy, capacity calculation and failure recovery plan. Demonstrate duplicate capture, concurrent refunds and a late callback. Evaluation should reject designs that infer success from browser redirects or automatically resubmit ambiguous financial operations. Explain the limitations of the proposed regional failover and identify what would require provider contract verification.

## 17 — AI Interview

1. Why distinguish an order from a payment attempt?
2. How do card authorization and immediate debit differ?
3. Why is a browser redirect insufficient evidence?
4. What happens when a provider response is lost?
5. How does an idempotency key bind to request parameters?
6. How do you prevent two concurrent refunds exceeding capture?
7. Why use double-entry journals instead of mutable balances alone?
8. How does the outbox survive a broker outage?
9. How do you isolate a slow merchant webhook endpoint?
10. What evidence is required before settling a merchant obligation?
11. How does a fenced ownership epoch prevent conflicting writes?
12. Which assumptions must be benchmarked before production deployment?

Expected answers should identify authoritative state, transaction boundaries, evidence and measurable constraints. Candidates should distinguish local commit from external completion, explain safe pending states and justify trade-offs. The interviewer should ask for counterexamples rather than reward terminology alone.

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Order, payment, refund and settlement journeys |
| Scalability | 15 | Peak estimates, partitioning and bulkheads |
| Reliability | 15 | Unknown outcomes, outbox and recovery |
| Latency and performance | 10 | API targets and external latency separation |
| Data design and consistency | 15 | State transitions and balanced journals |
| Security | 10 | Tenant isolation and credential minimization |
| Cost efficiency | 10 | Explicit partial cost model |
| Trade-off justification | 10 | Consistency and routing decisions |
| Observability and operations | 5 | Metrics, reconciliation and audit |
| **Total** | **100** | |

0 = missing or incorrect; 1 = mentioned without explanation; 2 = partially explained; 3 = correct and reasonably justified; 4 = detailed, measurable and handles edge cases. Weighted score = sum of (dimension score / 4 × dimension weight). A human reviewer records evidence and comments; no automatic claim of production readiness is made.
