# CS-091 — Design Order Management System

> **Content status:** Educational reference design. This case proposes an order management system and does not claim to describe the private infrastructure of a named provider.
>
> **Source alignment:** The catalogue identifies this as Case 91 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-091 |
| System name | Distributed order management system |
| Real-world reference | Large direct-retail and marketplace order systems are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 91 |
| Difficulty | Intermediate |
| Short description | A durable order platform for idempotent checkout, immutable snapshots, payment/fulfillment coordination, split shipments, modification/cancel, returns/refunds, reconciliation, and customer/seller events. |
| Primary users | Customer, seller, payment, inventory, warehouse, carrier, support |
| Key concepts | Order ledger, state machine, outbox, idempotency, saga, split shipment, cancel, return, refund, reconciliation |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Order service owns confirmed order state and line lifecycle.
- Cart, inventory, payment, fulfillment, carrier, and return are dependent systems.
- Distributed transitions use saga/outbox and idempotent commands.
- One order may split into shipments/line fulfillment and partial cancel/refund.
- All values are illustrative.

---

## 01 — Story

Checkout creates an idempotent order intent from a server-verified quote. Inventory reserves each SKU/location and payment provider authorizes/captures. Order service validates dependencies and creates a durable order with immutable customer/item/price/tax/address/seller snapshot.

Order state transitions append to an order ledger. A state machine prevents invalid transitions, and outbox emits payment, inventory, fulfillment, notification, analytics, and fraud events. Fulfillment allocates lines to warehouses/sellers and creates shipments.

A customer or seller can modify/cancel eligible lines before shipment. Carrier tracking updates shipment/ETA/delivery. Partial shipment/delivery/cancel/refund creates line-level outcomes instead of changing the whole order arbitrarily.

Payment capture/refund and carrier/WMS events arrive asynchronously. Reconciliation compares order, inventory, payment, shipment, and return ledgers. Discrepancy enters review or compensating action.

### Actors

1. **Customer:** Create/cancel/modify/track/return.
2. **Seller:** Fulfill, ship, cancel, restock, dispute.
3. **Checkout:** Quote/intent/idempotency.
4. **Order:** State/line/ledger/outbox.
5. **Inventory:** Reserve/confirm/release.
6. **Payment:** Auth/capture/refund/reconcile.
7. **Fulfillment:** Allocate/pick/pack/split.
8. **Carrier:** Label/hub/tracking/delivery.
9. **Returns:** RMA/inspect/restock/refund.
10. **Ops/support:** Reconcile/review/compensation.

### Core journey

1. Checkout intent/quote.
2. Inventory reserve and payment authorization.
3. Confirm durable order snapshot.
4. Emit fulfillment/payment/notification.
5. Fulfillment allocation/shipment.
6. Carrier tracking/delivery.
7. Partial cancel/modify/return/refund.
8. Compensation/reconciliation.
9. Order completion.
10. Analytics/audit/payout.

### Problem boundaries

This case covers order creation/state/line, payment/fulfillment coordination, split shipment, cancel/modify/return/refund, notification, reconciliation, and audit. It does not own catalog/cart/inventory/payment internals.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Idempotent checkout and order create | Must |
| FR-02 | Immutable order/line/price/tax/address snapshot | Must |
| FR-03 | State machine/line state/partial state | Must |
| FR-04 | Payment auth/capture/refund coordination | Must |
| FR-05 | Inventory reserve/confirm/release | Must |
| FR-06 | Fulfillment allocation/pick/pack/split | Must |
| FR-07 | Shipment/label/tracking/delivery | Must |
| FR-08 | Cancel/modify eligible lines before shipment | Must |
| FR-09 | Return/refund/replacement/restock | Must |
| FR-10 | Seller/marketplace settlement | Must |
| FR-11 | Notifications and customer history | Must |
| FR-12 | Reconciliation/compensation/retry | Must |
| FR-13 | Fraud/risk/hold/review | Must |
| FR-14 | Audit/export/support operations | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Place order | p95 below 2 s |
| NFR-02 | Availability | 99.95% order/control |
| NFR-03 | Consistency | strong order/line; eventual fulfillment |
| NFR-04 | Idempotency | duplicate request no duplicate |
| NFR-05 | Scale | millions orders/day |
| NFR-06 | Durability | no lost order/payment transition |
| NFR-07 | Reconciliation | provider/event discrepancy |
| NFR-08 | Security | account/payment/address/seller |
| NFR-09 | Regionality | tax/currency/address |
| NFR-10 | Observability | state/outbox/provider/WMS |

### Out of scope

Named-provider architecture, complete tax/carrier/payment, warehouse robotics, and proprietary seller policy.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Orders/day | 100 million |
| Peak order RPS | 100,000 |
| Average lines/order | 3 |
| Peak provider events/s | 2 million |
| Fulfillment nodes | 10,000 |
| Carriers | 500 |
| Return orders/day | 5 million |

### Back-of-envelope calculations

- Average order/s = `100 million/86,400 ≈1,157`; peak 10–100×.
- 3 lines ×100 million = 300 million line transitions/day.
- 2 million external events/s requires partitioned outbox/reconciliation.
- 10,000 fulfillment nodes and carriers require provider pool and retry.

### Capacity implications

Order ledger partitions by order/customer/region. State and outbox transactions co-locate. Provider events partition and reconcile. Search/history uses read stores.

---

## 04 — Naive Architecture

Checkout calls payment, inventory, and fulfillment synchronously then writes a database order.

**Problems**

- Partial failure uncertain.
- No compensation.
- Duplicate order.
- Invalid state.
- Split/cancel/refund impossible.
- Provider delayed.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Duplicate checkout | duplicate order | intent/idempotency |
| Payment success timeout | uncertain | reconcile/outbox |
| Inventory timeout | stranded | lease/compensation |
| Fulfillment partial | wrong state | line/shipment |
| Cancel race | shipped paid | state/line guard |
| Refund duplicate | loss | capture/refund ID |
| Return before shipment | invalid | policy/state |
| Provider out-of-order | wrong state | sequence/version |
| Payout wrong | seller loss | ledger/reconcile |
| Address change | wrong ship | snapshot/eligibility |
| Carrier stale | ETA wrong | event/retry |
| Hold/release | stuck | expiry/fraud review |

---

## 06 — Architecture Evolution

### V1 — Monolithic order record

Payment/fulfillment synchronous.

### V2 — Durable order state

Ledger/line/state/outbox.

### V3 — Saga/compensation

Inventory/payment/fulfillment.

### V4 — Split shipment/partial

Line/shipment/cancel/refund.

### V5 — Returns/reconciliation

RMA/inspect/restock/refund.

### V6 — Regional resilience

Regional ledger/event/provider reconciliation.

### Proposed architecture

1. Checkout creates intent/quote.
2. Inventory reserve and payment auth.
3. Order commits snapshot/state.
4. Outbox emits fulfillment/payment/notification.
5. Fulfillment creates shipment/line state.
6. Carrier updates tracking.
7. Cancel/modify/refund apply state guards.
8. Return/restock/refund events.
9. Reconciler detects provider/ledger diff.
10. Completion/payout/audit.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Order/checkout/customer/control |
| TBD | Checkout/Intent | Quote/intent/idempotency |
| TBD | Order Ledger | State/line/snapshot/outbox |
| TBD | Inventory | Reserve/confirm/release |
| TBD | Payment | Auth/capture/refund |
| TBD | Fraud/Risk | Hold/review/allow |
| TBD | Fulfillment | Allocate/pick/pack/split |
| TBD | Carrier | Label/tracking/delivery |
| TBD | Return/Refund | RMA/inspect/restock/refund |
| TBD | Notification | Customer/seller/status |
| TBD | Reconciliation | Ledger/provider/WMS diff |
| TBD | Settlement/Payout | Seller/fee/refund |

### Order state machine

```text
INTENT
  -> RESERVED -> AUTHORIZED -> CONFIRMED
  -> FULFILLING -> PARTIALLY_SHIPPED -> DELIVERED
  -> RETURN_REQUESTED -> RETURNED -> REFUND_PENDING -> CLOSED

Any non-shipped state may -> CANCELED or CANCEL_PENDING.
Any paid line may -> REFUND_PENDING -> REFUNDED.
Terminal: CLOSED, CANCELED, REJECTED.
```

Line states:

- `pending`, `reserved`, `confirmed`, `cancel_pending`, `canceled`
- `allocated`, `picking`, `packed`, `shipped`, `delivered`
- `return_pending`, `returned`, `refunded`

Invalid transitions are rejected or routed to support/reconciliation.

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/orders/intents` | Idempotent checkout intent |
| POST | `/v1/orders` | Confirm order |
| GET | `/v1/orders/{id}` | State/line/shipment |
| POST | `/v1/orders/{id}/cancel` | Cancel eligible |
| POST | `/v1/orders/{id}/lines/{line}/cancel` | Partial cancel |
| PATCH | `/v1/orders/{id}/address` | Eligible modify |
| POST | `/v1/orders/{id}/shipments` | Fulfillment shipment |
| POST | `/v1/orders/{id}/returns` | RMA/refund |
| POST | `/v1/orders/{id}/reconcile` | Provider reconcile |
| POST | `/v1/orders/{id}/compensations` | Manual/approved compensation |

### Illustrative data model

**orders**

| Field | Type | Purpose |
|---|---|---|
| order_id/intent_id | IDs | Idempotency |
| customer/account | ID | Owner |
| snapshot | JSON | Quote/address/items/tax |
| state/version | fields | State machine |
| payment/fraud | IDs/states | Dependencies |
| outbox_id | UUID | Event |
| created/updated | timestamp | Lifecycle |

**order_lines**

| Field | Type | Purpose |
|---|---|---|
| line_id | UUID | Stable |
| SKU/seller/offer | IDs | Product |
| quantity/price/tax | fields | Snapshot |
| line_state/version | fields | Lifecycle |
| reservation/shipment | IDs | Dependency |
| refund/return | IDs | Return |

**shipment**

| Field | Type | Purpose |
|---|---|---|
| shipment_id | UUID | Shipment |
| order/line/warehouse | IDs | Scope |
| carrier/label/tracking | fields | Logistics |
| state/ETA/actual | fields | Status |

**outbox**

| Field | Type | Purpose |
|---|---|---|
| outbox_id | UUID | Event |
| order/state/line | IDs | Aggregate |
| event_type | text | Fulfillment/payment/return |
| payload | JSON | Transaction |
| published_at | timestamp/null | Delivery |

---

## 08 — Data Flow

### Create order

1. Checkout sends intent/quote/payment ID.
2. Inventory reserves each line.
3. Payment/fraud authorizes/captures.
4. Order commits snapshot/state/outbox.
5. Failure compensates inventory/payment.
6. Fulfillment and notification consume outbox.

### Fulfillment

1. Fulfillment allocates warehouse/seller/lines.
2. Shipment line state becomes allocated/picking.
3. Packing/label updates shipment.
4. Carrier tracking updates out-of-band.
5. Shipped/delivered state closes eligible line.

### Cancel/modify

1. Customer/seller submits request ID.
2. Order validates state/line/shipment/payment.
3. CAS updates line/order.
4. Inventory release/payment refund outbox.
5. Notifications and payout adjust.

### Return/refund

1. RMA validates delivered/line/return window.
2. Return/shipment updates.
3. Inspection restocks/quarantines.
4. Payment refund and payout adjust.
5. Order closes or remains partial.

### Reconciliation

1. Provider/WMS events compare order/ledger.
2. Missing/delayed/duplicate detection.
3. Safe compensation or human review.
4. Replay writes one idempotent state.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Duplicate order | intent ID | idempotent |
| Payment timeout | provider state | reconcile/refund |
| Inventory timeout | lease/reservation | release/reject |
| Fulfillment fail | outbox/lease | retry/reallocate |
| Carrier outage | event/5xx | provider pool |
| Shipped cancel race | state mismatch | deny/return |
| Refund duplicate | refund ID | idempotent |
| Return lost | RMA/tracking | hold/investigate |
| Outbox loss | checkpoint/lag | replay |
| Address change | line state | deny/recompute |
| Region outage | health | regional replay |
| Reconciliation drift | snapshot diff | hold/compensate |

---

## 10 — Scaling

### Order ledger

Partition by order ID and region. State/outbox transaction co-locate. Read history uses read-store/cache. Search and analytics are eventual.

### Lines and shipments

Each line/shipment has independent state. Partial operations use CAS and outbox. Aggregated order state derives from line/shipment.

### Provider events

Partition by order/provider. Event ID dedup and sequence. Reconciliation batch/watermark.

### Saga

Short saga steps use durable outbox. Compensation is explicit and auditable. Long shipping/return use event-triggered state.

### Region

Order region follows customer/order and payment/tax. Cross-region support uses event/reconciliation.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Strong order ledger | exact state | transaction cost |
| Eventual provider | throughput | delay/reconcile |
| Central order | consistency | region latency |
| Split line | partial support | complex state |
| Outbox | atomic event | poll/replay |
| Compensation | recover | external side effect |
| Immutable snapshot | audit | address/offer update |
| Short saga | low latency | uncertainty |
| Long state | shipping | provider lag |
| Exact refund | accounting | provider delay |

---

## 12 — Cost

### Cost drivers

- Order/line/shipment ledger storage.
- Outbox/event/reconciliation.
- Payment/refund/fraud provider.
- Fulfillment/carrier/WMS.
- Return/refund/restock.
- Notification/analytics/support.
- Regional replication/audit.

### Estimation worksheet

Let `O` = orders/day, `L` = lines/order, `S` = shipments/order, `E` = provider events/s.

- Ledger writes ≈ `O × L × state transitions`.
- Outbox cost = order events × delivery/retention.
- Reconciliation = provider events × diff snapshot.
- Carrier/return = shipments/return × provider.
- Storage = order/line/shipment/return × retention.

Use provider/carrier/payment/storage pricing.

---

## 13 — Security

- Authenticate customer/seller/support and MFA sensitive.
- Scope order/line/address/payment/return.
- Encrypt PII/payment/address and restrict support.
- Sign provider/webhook and verify idempotency.
- Fraud hold/return/seller controls.
- Audit all state/cancel/refund/compensation.
- Prevent cross-account order event/enumeration.
- Retain legal/tax/payment evidence.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Order | create/cancel/modify/state/lag |
| Line | pending/reserve/ship/return/refund |
| Payment | auth/capture/refund/reconcile |
| Inventory | reserve/confirm/release |
| Fulfillment | allocate/pick/pack/ship |
| Carrier | label/tracking/delivery/ETA |
| Outbox | lag/publish/retry/DLQ |
| Reconcile | diff/missing/late/hold |

Trace order/intent/line/payment/reservation/shipment/return. Redact address/payment/PII. Alert on duplicate order, provider mismatch, outbox lag, invalid transition, cancel race, refund duplicate, fulfillment delay, reconciliation drift.

---

## 15 — Simulation

### Learning objective

Demonstrate intent/order ledger, inventory/payment saga, split fulfillment, carrier, cancel/modify, return/refund, reconciliation, and region failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| orders_per_day | Orders/day | Slider | 100000000 | 1000 | 1000000000 |
| peak_order_rps | Peak order RPS | Slider | 100000 | 1 | 50000000 |
| average_lines_per_order | Lines/order | Slider | 3 | 1 | 100 |
| provider_events_per_second | Provider events/s | Slider | 2000000 | 1 | 100000000 |
| fulfillment_nodes | Fulfillment nodes | Slider | 10000 | 1 | 100000 |
| carrier_count | Carriers | Slider | 500 | 1 | 10000 |
| return_orders_per_day | Return orders/day | Slider | 5000000 | 1 | 100000000 |
| region_count | Regions | Slider | 50 | 1 | 100 |

### Required scenarios

1. Idempotent order create.
2. Inventory/payment timeout.
3. Partial/split shipment.
4. Cancel before/after shipment.
5. Address/line modify.
6. Carrier event out of order.
7. Refund duplicate.
8. Return/inspect/restock.
9. Outbox loss/replay.
10. Reconciliation drift.
11. Fraud hold/release.
12. Region failover.

### Acceptance checks

- Duplicate intent creates one order.
- Invalid state transition rejected.
- Split/partial state correct.
- Cancel and refund cannot duplicate.
- Carrier event cannot regress state.
- Reconciliation produces one compensation.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design an OMS for 100 million orders/day, 100,000 peak order RPS, 3 lines/order, 2 million provider events/s, 10,000 fulfillment nodes, and 500 carriers.

**Learner deliverables**

1. Requirements/capacity.
2. Intent/order state.
3. Inventory/payment saga.
4. Split shipment.
5. Cancel/modify.
6. Return/refund.
7. Outbox/reconciliation.
8. Carrier/fraud/settlement.
9. Security/region/cost.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Cart vs order? | Mutable intent vs durable snapshot |
| Q02 | Beginner | Why order state machine? | Valid transitions/line/shipment |
| Q03 | Intermediate | How is duplicate order prevented? | Checkout intent/idempotency |
| Q04 | Intermediate | How is payment timeout handled? | Provider reconcile/refund |
| Q05 | Intermediate | How are split shipments modeled? | Line/shipment independent state |
| Q06 | Intermediate | How is cancel raced with ship? | CAS/state and compensation |
| Q07 | Advanced | How does outbox help? | Atomic state/event publication |
| Q08 | Advanced | How are sagas compensated? | Explicit release/refund/reallocate |
| Q09 | Advanced | How are out-of-order carrier events handled? | Sequence/state monotonic |
| Q10 | Advanced | How are partial refunds calculated? | Line/payment/fee/tax ledger |
| Q11 | Advanced | How is reconciliation designed? | Snapshot/event/provider diff |
| Q12 | Advanced | How is fulfillment retry safe? | Shipment/event idempotency |
| Q13 | Advanced | How is address change constrained? | Snapshot/state/eligibility |
| Q14 | Advanced | How is seller payout reconciled? | Delivered/return/refund/fee ledger |
| Q15 | Advanced | Which consistency differs? | Order/line strong; provider/fulfillment eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Orders/lines/events/providers |
| Architecture/data flow | 15 | Intent/state/outbox/saga |
| State/transaction/reliability | 25 | CAS/line/partial/refund |
| Fulfillment/carrier/return | 20 | Allocate/ship/track/RMA |
| Payment/reconciliation/settlement | 15 | Auth/capture/refund/ledger |
| Security/cost/observability | 15 | PII/audit/alerts/cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
