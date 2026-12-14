# CS-098 — Design Black Friday Sale System

> **Content status:** Educational reference design. This document proposes a generic large-scale retail sale platform; it does not describe any retailer's private production architecture. Numerical workload, pricing and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 98 in Category E: E-Commerce. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-098 |
| System name | Black Friday Sale System |
| Real-world reference | Large online retailers during seasonal sales (reference scenario only) |
| Category | E-Commerce |
| Category number | E |
| Case number | 98 |
| Difficulty | Advanced (proposed) |
| Short description | Coordinate platform-wide promotions and high-volume retail purchases while preserving stock and payment correctness. |
| Primary users | Shoppers, merchants, fulfillment teams, support agents, operators |
| Key concepts | Admission control, inventory reservations, sagas, idempotency, transactional outbox, cache, sharding, reconciliation |
| Related component IDs | CMP-001 (Load Balancer); additional mappings pending component catalogue confirmation |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

Physical goods, multiple campaigns, one currency per checkout, a single payment authorization per order, and warehouse-backed inventory are in scope. Split shipments are supported after purchase, but the initial checkout requires all requested lines to be reserved. Tax calculation and card processing are delegated to external services. Marketplace settlement, auctions and recommendation model training are outside scope. The baseline uses a single write region; global browsing and regional inventory ownership are evolution topics. All capacity targets are proposed, not benchmark results.

## 01 — Story

At the start of a seasonal sale, millions of customers arrive to browse discounted products. Some seek a popular console, others buy ordinary items from several departments. Traffic is correlated by advertisements, campaign clocks and notifications. A site that serves product pages quickly may still fail when shoppers simultaneously submit orders against the same stock or payment provider.

Consider a shopper with two products in a cart. The catalog advertises a discount, but adding to a cart does not reserve stock. When checkout starts, the system creates a versioned quote, obtains a short-lived inventory reservation for both lines and requests payment authorization. The shopper sees a confirmed order only after the inventory commitment and order record are durable. Payment capture is subsequently reconciled before fulfillment. If the provider times out, the interface shows pending rather than instructing the shopper to pay again.

The operator must keep ordinary browsing available even when checkout capacity is exhausted. A virtual waiting room admits shoppers at a controlled rate, and the system protects essential status and cancellation operations independently of browsing traffic. Merchants publish scheduled campaigns with bounded quantities and versioned terms. Support staff can explain an order using durable transitions rather than reconstructing state from logs.

Black Friday differs from a single flash sale: many promotions overlap, customers buy multiple products, and scarce resources include warehouse allocations, coupon budgets, tax services and payment throughput. The architecture must isolate hot campaigns without starving the rest of the store.

## 02 — Requirements

### Functional requirements

| ID | Requirement | Acceptance condition |
|---|---|---|
| FR1 | Browse catalog and search | Cached results show campaign and price versions |
| FR2 | Schedule campaigns | Server time and immutable published rules govern eligibility |
| FR3 | Manage cart | Versioned updates; cart is not a stock guarantee |
| FR4 | Control checkout admission | Bounded admission with signed expiring grants |
| FR5 | Quote price and promotions | Integer minor units, deterministic discount rules and expiry |
| FR6 | Reserve stock | All lines reserved or compensated; no negative availability |
| FR7 | Authorize and capture payment | Stable operation IDs and reconciliation of unknown outcomes |
| FR8 | Create and track orders | Durable order ID and explicit pending/confirmed states |
| FR9 | Expire or cancel holds | Conditional transitions release stock exactly once |
| FR10 | Operate and reconcile sale | Audited campaign controls, order/payment/stock mismatch reports |

### Non-functional requirements

| ID | Proposed target | Measurement |
|---|---|---|
| NFR1 | Browse p95 under 250 ms | Edge-to-API latency excluding client network |
| NFR2 | Admitted checkout initiation p95 under 500 ms | Durable pending checkout acknowledgement, not payment completion |
| NFR3 | No overselling | Stock invariant checked after every committed mutation |
| NFR4 | No duplicate logical charge | Provider and local operation uniqueness; reconciliation |
| NFR5 | Browse availability 99.95% monthly | Successful eligible requests / eligible requests |
| NFR6 | Checkout admission availability 99.9% monthly | Valid admission/status requests, excluding intentional waiting |
| NFR7 | Recover within 15 minutes from tested regional outage | RTO target; no acknowledged stock commitment lost under synchronous quorum assumption |
| NFR8 | Auditable order transitions | Correlation IDs and restricted immutable audit records |

Waiting time is reported separately from service latency. An availability target is not permission to confirm an order when inventory authority is unavailable. Correctness takes precedence over accepting new purchases. Payment-provider completion time is an external dependency and is measured separately.

## 03 — Scale

Use decimal storage units and a 24-hour sale day (86,400 seconds). Assume 20 million active shoppers, 400 million browse requests, 40 million cart mutations, 8 million checkout attempts and 4 million confirmed orders. Each admitted checkout has three distinct SKU lines on average. A peak multiplier of 10 represents a short burst, not a sustained full-day rate.

| Operation | Daily count | Average/s | Peak/s (ceiling) |
|---|---:|---:|---:|
| Browse | 400,000,000 | 4,629.63 | 46,297 |
| Cart mutations | 40,000,000 | 462.96 | 4,630 |
| Checkout attempts | 8,000,000 | 92.59 | 926 |
| Confirmed orders | 4,000,000 | 46.30 | 463 |

Assume the admission controller allows 800 checkout starts/s at peak. This is below the offered 926/s; excess arrivals wait or abandon. With three lines per admitted checkout, reservation demand is 2,400 line operations/s. A normalized 10% retry overhead gives 2,640 attempts/s. Twelve workers at 250 attempts/s provide 3,000 attempts/s, leaving 360/s spare. These workers represent simulation capacity, not measured database throughput. The actual controller must also consider the hottest SKU, provider quotas and database contention. A single hot key cannot be accelerated merely by adding workers.

If the authorization provider allows 900 new authorization requests/s, 800 starts/s with 10% retry overhead would produce at most 880 authorization attempts/s under the simplified one-authorization-per-start assumption. Capture and status lookup have separately budgeted quotas; if the provider shares limits, reduce admission accordingly. Never retry an unknown charge with a new operation ID.

At 90% browse cache hit ratio, origin browse demand is approximately 4,630 requests/s. A 20 KB average browse response gives 8 TB/day delivered and 7.41 Gbps at peak. This excludes product images and video. Cache hits reduce origin transfer, not total client transfer.

Order records average 4 KB: 4 million × 4 KB = 16 GB/day. Checkout audit events average 500 bytes, with 12 events per attempt: 8 million × 12 × 500 = 48 GB/day. Combined 64 GB/day, or 5.76 TB for 30 days with three copies, before indexes and backups. Reservation records and cart storage require separate sizing. With 800 starts/s and a 300-second hold, at most 240,000 active checkout holds can accumulate under steady maximum admission and no early release; three lines each gives 720,000 active line holds. This is a sizing bound, not a promise that all requested stock exists.

## 04 — Naive Architecture

![V1 — Naive architecture](architecture.png)

A single web application serves catalog pages, updates carts, checks stock, calls a payment provider and writes orders to one relational database. This is a useful baseline because transactions and constraints are easy to understand. A conditional inventory update within a transaction is already safer than reading stock and later writing a calculated value.

For a small retailer, the database can atomically update several SKU rows and create an order. However, an external payment call cannot participate in the same local database transaction. Holding database locks during that call creates long lock durations and cascading timeouts. The baseline should commit a pending order and reservation before invoking the provider, even if all application logic lives in one process.

A typical incorrect implementation reads available=1 for two shoppers, then both proceed to payment. A correct implementation uses an atomic predicate such as `available >= requested` and checks the affected row count. The losing transaction returns unavailable. A successful payment does not itself prove that stock was reserved.

## 05 — Problems

| Bottleneck | Failure mechanism | Consequence |
|---|---|---|
| Shared application pool | Browse surge consumes checkout threads | Essential operations starve |
| Hot SKU | Concurrent writes serialize on one row | Lock waits and timeout retries |
| Stale catalog cache | Displayed stock or price lags authority | Checkout surprises |
| Provider timeout | Result is unknown, not necessarily failed | Duplicate charge risk |
| Cross-SKU purchase | Partial reservation succeeds | Stranded holds |
| Campaign boundary | Many clients refresh at once | Cache stampede |
| Queue backlog | Arrival exceeds service rate | Expired work and poor user experience |
| Regional outage | Two writers claim same stock | Overselling if ownership is not fenced |

A retry storm can turn a small latency increase into an outage. Clients should use bounded retries with jitter and stable idempotency keys. Internal services need deadlines, concurrency limits and separate pools. A waiting room must not simply move an unlimited queue into a database: bound queue size, expire inactive sessions and expose a clear status. Protect status polling with backoff and caching where safe.

## 06 — Architecture Evolution

### V1 — Single application

Use one transactional store for orders and stock. Keep payment outside stock transactions. This is the simplest teaching baseline and may be adequate at low load. It has a single failure domain and limited isolation.

### V2 — Replicated browsing and checkout

![V2 — Replicated architecture](architecture-v2.png)

Introduce CDN, load balancer, stateless API replicas, catalog cache and read replicas. Separate browse and checkout pools. Catalog images are served from object storage through CDN. Cached availability is advisory only. Price quotes and reservations consult authoritative services. Use request coalescing and randomized cache expiry to prevent synchronized cache misses. Read replicas can serve catalog data but cannot authorize stock mutations.

### V3 — Asynchronous checkout

![V3 — Asynchronous architecture](architecture-v3.png)

Introduce admission control, a durable checkout record, transactional outbox, broker and saga workers. Each local transaction writes its state change and an outbox event together. A relay publishes events at least once. Consumers deduplicate by event ID or enforce a unique business operation key. The saga records progress and compensates partial holds. Payment calls occur outside database transactions; an unknown outcome remains pending until reconciliation.

### V4 — Evolved sale architecture

![V4 — Evolved architecture](architecture-evolved.png)

Separate campaign and quote services, cart storage, admission, checkout orchestration, inventory ownership, payment adapter, order storage and fulfillment. Admission is dynamically bounded by downstream capacity. Hot campaigns have isolated budgets and queues. The inventory service is authoritative for stock, and the order service is authoritative for order state. Payment adapter owns provider operation mapping. A reconciliation worker compares durable records with provider outcomes and repairs interrupted workflows. Fulfillment consumes captured-order events only after validating order state.

### V5 — Global architecture

![V5 — Global architecture](architecture-global.png)

Serve browsing at regional edges. Assign each inventory pool a write owner, normally near its warehouse. Route checkout mutations to the owner; replicate read views asynchronously. A quorum-backed ownership service grants monotonically increasing epochs, and storage rejects stale writer epochs. A failover must establish a new epoch before admitting writes. If stock is split into regional quotas, the sum of allocations must never exceed physical stock; quota transfers require a durable debit before credit. A region that cannot prove ownership stops new reservations. Existing status reads can continue from explicitly labeled stale views.

## 07 — Components

| Component | Responsibility | State/consistency |
|---|---|---|
| Load balancer (CMP-001) | Health-aware routing | Stateless routing configuration |
| CDN/catalog cache | Browse acceleration | Eventual; versioned content |
| Campaign/quote service | Evaluate immutable promotion versions | Strong quote creation and coupon budget claims |
| Cart service | User selections | Optimistic version checks |
| Admission controller | Bound checkout starts | Expiring grants and rate budgets |
| Checkout orchestrator | Durable saga progress | Conditional state transitions |
| Inventory service | Reserve, commit, release | Strong per-pool transactions |
| Payment adapter | Provider operation IDs and outcomes | Durable unique operations |
| Order service | Order lifecycle | Strong order transitions |
| Broker/outbox | Reliable asynchronous delivery | At-least-once, deduplicated effects |
| Fulfillment | Dispatch captured orders | Idempotent shipment creation |
| Reconciler | Repair interrupted workflows | Audited conditional actions |

### Data model and invariants

`Inventory(pool_id, sku_id, available, held, committed, version, epoch)` has a composite primary key. For a fixed allocation, available + held + committed = allocation. All counters are nonnegative. Replenishment and cancellation adjustments are separately audited. `Reservation(checkout_id, pool_id, sku_id, qty, expires_at, state)` has a unique checkout/pool/SKU key. Reserve moves available to held; commit moves held to committed; release moves held to available. Each transition updates both records in the same local transaction. Expiry and commit race on the same conditional state, so only one wins.

`Quote(quote_id, cart_version, campaign_version, amount_minor, currency, expires_at)` freezes terms. `Checkout(checkout_id, user_id, idempotency_key, request_hash, state, version)` has a unique user/key constraint. `PaymentOperation(order_id, operation_type, operation_id, provider_ref, status)` has unique operation ID and order/type constraints for the single-payment scope. `Order(order_id, checkout_id, state, total_minor, currency)` has unique checkout ID. `Outbox(event_id, aggregate_id, aggregate_version, payload, published_at)` is written with the state transition. `Inbox(consumer, event_id)` supports deduplication within the consumer's transaction.

A reservation expiry is evaluated using authoritative database time. A sweeper scans an indexed expiry field in bounded batches. Expiry is not just deletion of a cache key. Once payment authorization is in flight, the saga enters a bounded reconciliation state; it must not extend holds indefinitely. If a hold expires before authorization resolves, a later successful authorization is voided, not converted into an unreserved order. If capture has unexpectedly occurred, initiate an audited refund. Never fulfill an order whose stock commitment is missing.

## 08 — Data Flow

See [data-flow.md](data-flow.md) for sequence diagrams and API contracts.

1. Browse requests go through CDN/cache; misses reach catalog replicas. The displayed campaign version is informational.
2. Cart updates use an expected version. Checkout admission issues a short-lived signed grant bound to account/session and campaign scope.
3. Checkout validates grant, cart version and idempotency key. It creates a durable pending checkout and quote. Repeated requests with the same key and payload return the existing checkout; changed payload returns conflict.
4. Saga reserves each distinct SKU line in a stable order. If any line fails, it releases successful holds and marks checkout rejected. Cross-shard operations are not falsely described as one ACID transaction.
5. Payment adapter authorizes the quoted amount using a stable provider operation ID. Unknown results remain pending. Decline releases holds.
6. On authorization success, commit reservations. If a partial commitment fails, compensate committed lines through an audited cancellation transition and void authorization. Only after all lines commit does the order become confirmed. Capture follows using its own stable operation ID.
7. Fulfillment begins only after capture success is durable. A failed capture leaves a recoverable order state; cancellation releases committed allocation only when fulfillment has not started. Refunds and returns after shipment follow a separate workflow.

### API examples

`POST /v1/checkouts` accepts cart version, quote reference if available, admission grant and `Idempotency-Key`. Return `202 Accepted` with checkout ID and status URL. `GET /v1/checkouts/{id}` returns pending, rejected, confirmed or cancelled plus payment state. `POST /v1/checkouts/{id}/cancel` is conditional on current state. `POST /v1/payment-webhooks` verifies provider signatures and deduplicates event IDs; provider lookup resolves contradictory or out-of-order notifications. Never expose raw payment tokens in status responses.

## 09 — Failure Scenarios

| Failure | Response | Invariant |
|---|---|---|
| API replica crash | Retry same key via healthy replica | One checkout per logical request |
| Broker outage | Retain outbox, throttle admission | No committed event silently lost |
| Worker crash after reserve | Resume saga from durable state | No duplicate hold |
| Partial reservation | Release successful lines | No orphaned hold beyond reconciliation |
| Authorization timeout | Query provider using original operation | No second logical authorization |
| Expiry/commit race | Conditional transition under lock | One terminal reservation transition |
| Capture callback duplicated | Deduplicate and check state | One logical capture |
| Cache stale | Revalidate quote and stock | No stale stock authorization |
| Region partition | Reject writes without valid epoch | No split-brain inventory mutation |
| Fulfillment retry | Unique shipment operation | No duplicate dispatch |

Reconciliation is a first-class workflow. Scan pending payments, expired holds, confirmed orders lacking capture and captured orders lacking fulfillment events. Use age thresholds and bounded batches; alert on growing oldest age. Repair actions must be conditional and auditable, not blind counter edits. Operators should have a documented pause-admission control and a separate emergency stop for campaign publication. A stop must not prevent status, cancellation or reconciliation requests.

## 10 — Scaling

Partition inventory by warehouse pool and SKU. A hot SKU may still serialize; use a bounded per-key queue or preallocated stock buckets whose total allocation is conserved. Buckets trade utilization for concurrency: one bucket can exhaust while another has stock. Rebalancing must debit the donor before crediting the receiver, with idempotent transfer IDs. Do not use eventually consistent global counters to decide whether a unit can be sold.

Partition orders by order ID and maintain a separate user-order index. Cart writes use user/cart keys. Broker partitions preserve ordering for an aggregate where required; no global event ordering is assumed. Separate reservation, payment and fulfillment consumer pools so slow shipping does not block checkout. Apply per-campaign admission budgets and fair scheduling. A signed admission grant is not a reservation and does not promise stock.

Use the measured bottleneck to compute admission: min of checkout capacity, inventory line capacity divided by lines and retry factor, payment quota divided by attempt factor, and policy limits. At default inventory capacity 3,000/(3×1.1) ≈ 909 starts/s; payment quota 900/1.1 ≈ 818 starts/s. The chosen 800/s leaves modest headroom. If the hottest shard cannot sustain its share, lower that campaign's budget independently. Autoscaling workers is useful only when the downstream store has spare capacity.

Load test warm and cold caches, synchronized campaign starts, skewed SKU popularity, provider latency and regional failover. Ramp traffic before the event; prewarm popular catalog pages, verify quotas and test rollback. Do not infer peak capacity from average traffic or a single successful load test.

## 11 — Trade-offs

| Decision | Alternative | Rationale and cost |
|---|---|---|
| Admission before checkout | Accept every request | Protect dependencies; adds waiting and abandonment |
| Strong stock transactions | Eventual counters | Prevent oversell; contention on hot keys |
| Reservation saga | Distributed two-phase commit | Works across independent services; compensation complexity |
| Authorize then capture | Capture immediately | Avoid charging unreserved orders; authorization expiry risk |
| Versioned quote | Recompute silently | Predictable price; short-term price lock cost |
| Cached browsing | Every read authoritative | Absorb surge; advisory availability may be stale |
| Regional ownership | Unrestricted multi-writer | Clear stock authority; cross-region latency |
| At-least-once events | Claim exactly-once network | Practical recovery; requires idempotent effects |

Fairness is not identical to strict global FIFO. A campaign-specific queue can prevent a popular item from blocking unrelated purchases. Publish the policy clearly, preserve queue position across ordinary reconnects where feasible and avoid preferential access that contradicts the advertised rules. Use a bounded admission lease to prevent abandoned sessions consuming capacity.

## 12 — Cost

Illustrative 30-day provisioned capacity, not a vendor quote. Assume the sale-day storage rate persists for all 30 days as a conservative retention example; actual seasonal cost should integrate time-varying traffic. Compute prices are hypothetical normalized instance rates, not a validated sizing plan.

| Item | Calculation | USD |
|---|---|---:|
| Browse/API pool | 40 × 0.10 × 720 h | 2,880 |
| Checkout workers | 12 × 0.20 × 720 h | 1,728 |
| Database nodes | 12 × 0.50 × 720 h | 4,320 |
| Cache nodes | 8 × 0.15 × 720 h | 864 |
| Broker nodes | 6 × 0.25 × 720 h | 1,080 |
| Order/event storage | 5,760 GB × 0.10 | 576 |
| Browse transfer | 8,000 GB/day × 30 × 0.04 | 9,600 |
| **Partial total** | | **21,048** |

Excluded: payment fees, tax services, product media, backups, indexes, reservation/cart storage, observability, cross-region transfer, support and fulfillment. Payment fees may dominate: if a hypothetical fee is 2% of a $50 order plus $0.20, four million orders incur $4.8 million for the sale day. This is a sensitivity example, not an actual provider rate. Reduce cost by caching immutable catalog assets, scaling noncritical pools down after the event and applying retention policies to audit data consistent with obligations. Never save cost by weakening stock or payment correctness.

## 13 — Security

Authenticate account actions and authorize every cart, checkout and order lookup. Bind admission grants to a session and expiry; prevent replay from creating additional checkout starts. Use server-side promotion evaluation, integer currency arithmetic and signed or opaque quote identifiers. Limit account and campaign purchase quantities through authoritative counters. Use rate limits and accessible bot mitigation without relying solely on IP addresses shared by legitimate customers.

Use a payment provider's hosted or tokenized collection flow; do not store card security codes or raw card numbers in this design. Verify webhook signatures, protect secrets, rotate keys and restrict outbound provider access. Encrypt data in transit and at rest. Separate support read access from refund privileges; require audited approval for high-impact manual adjustments. Redact personal data, payment tokens and admission credentials from logs. Apply retention and deletion policies to customer records while preserving legally required financial records. Test authorization on every endpoint and use synthetic customer data in simulations.

## 14 — Observability

Track browse cache hit ratio, origin latency, admission rate, waiting-room depth and age, abandonment, reservation conflict rate, stock invariant violations, payment unknown age, capture failures, outbox lag and fulfillment lag. Break down by campaign and region with bounded cardinality; do not use customer IDs as metric labels. Correlate traces with checkout ID and operation ID in restricted logs. Measure successful checkout completion separately from initial acceptance.

Proposed alerts: any stock invariant violation pages immediately; unknown payment older than five minutes triggers investigation; outbox oldest age over 60 seconds triggers admission reduction; worker utilization over 85% for five minutes triggers capacity review. These are initial thresholds, not measured production baselines. Dashboards show offered versus admitted traffic and downstream saturation. Runbooks specify who can pause campaigns, lower admission, reconcile payments and restore regional ownership. After the event, compare actual traffic with estimates and document corrective actions.

## 15 — Simulation

See [simulation-spec.md](simulation-spec.md). Use a deterministic one-second fluid queue and a separate discrete inventory/payment fixture. The queue represents reservation attempt workload, not successful orders. Default offered 926/s, admitted 800/s, three lines, 10% retry overhead, 12 workers × 250 = 3,000 attempts/s. Demand is 2,640/s; spare 360/s. A 30-second worker outage accumulates 79,200 attempts if admission remains fixed for the stress test. Ideal recovery is 220 seconds at unchanged arrival and capacity. In production the controller should reduce admission during outage; the fixed-rate test intentionally isolates queue behavior.

A second fixture starts with five units of one SKU and accepts two concurrent requests for three units. Only one can reserve. Release returns stock once; duplicate release has no effect. A payment timeout followed by a success callback after expiry must trigger void rather than confirmation. The simulation exposes stock counters, waiting depth, attempt queue, pending payment state and order transitions. It does not model real payment latency or guarantee throughput.

## 16 — Design Challenge

Design a sale for 100,000 shoppers arriving within one minute for a product with 5,000 units while ordinary checkout traffic continues. Assume each shopper wants one unit. Explain how admission, inventory authority and payment reconciliation prevent oversell without blocking unrelated campaigns. Estimate a safe admission rate using measured downstream limits rather than the arrival count. Include a state diagram for a payment timeout and a region failover plan.

Deliver an architecture sketch, data model, capacity calculation, failure matrix and a test plan. Evaluate the design against stock conservation, bounded queues, fairness, recovery and operational clarity. Extension: support multi-item orders spanning two warehouses and explain how compensation works when one warehouse rejects the hold. A strong answer explicitly separates admission, reservation, payment authorization, confirmation and fulfillment.

## 17 — AI Interview

| ID | Level | Question | Expected evidence |
|---|---|---|---|
| Q01 | Beginner | Why is cart stock not guaranteed? | Advisory reads vs reservation |
| Q02 | Beginner | Why use a waiting room? | Backpressure and bounded admission |
| Q03 | Intermediate | How do you prevent overselling? | Atomic predicate and invariant |
| Q04 | Intermediate | What if two shoppers reserve the last unit? | One conditional winner |
| Q05 | Intermediate | How do you handle a payment timeout? | Unknown state and reconciliation |
| Q06 | Intermediate | Why use an outbox? | Atomic state/event persistence |
| Q07 | Intermediate | How do multi-item holds work? | Saga and compensation |
| Q08 | Advanced | How do you scale a hot SKU? | Ownership or conserved buckets |
| Q09 | Advanced | How do you choose admission rate? | Bottleneck quotas and retry budget |
| Q10 | Advanced | How do you fail over inventory? | Epoch fencing and quorum |
| Q11 | Advanced | How do you test expiry races? | Conditional transitions and fixtures |
| Q12 | Advanced | What costs dominate the sale? | Payment, transfer, capacity sensitivity |

Evaluate whether the learner clarifies assumptions, explains correctness under concurrency, distinguishes external outcomes from local state, justifies trade-offs and identifies measurable operational signals. Do not reward unsupported claims about actual retailer internals.

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Browse, checkout, payment and operations |
| Scalability | 15 | Peak workload, admission, hot SKU handling |
| Reliability | 15 | Saga, reconciliation, failover |
| Latency and performance | 10 | Cache, queue and latency targets |
| Data design and consistency | 15 | Stock invariant, conditional state, idempotency |
| Security | 10 | Authorization, payment tokenization, audit |
| Cost efficiency | 10 | Transparent partial cost and exclusions |
| Trade-off justification | 10 | Alternatives and consequences |
| Observability and operations | 5 | Metrics, alerts and runbooks |
| **Total** | **100** | |

Scoring: 0 missing or technically incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum of (dimension score / 4 × dimension weight). Record evidence and reviewer comments; no automatic architecture quality score is claimed.
