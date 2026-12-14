# CS-090 — Design Inventory Management System

> **Content status:** Educational reference design. This case proposes a distributed inventory platform and does not claim to describe the private infrastructure of a named provider.
>
> **Source alignment:** The catalogue identifies this as Case 90 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-090 |
| System name | Multi-warehouse inventory management system |
| Real-world reference | Large retail/marketplace supply-chain platforms are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 90 |
| Difficulty | Intermediate |
| Short description | A distributed inventory platform for real-time stock visibility, reservations, order allocation, replenishment, transfers, adjustments, returns, channels, reconciliation, and low-stock alerting. |
| Primary users | Retailers, sellers, warehouses, purchasing, operations, sellers/orders |
| Key concepts | On-hand, available-to-promise, reservation, ledger, allocation, replenishment, transfer, adjustment, WMS, cycle count |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Inventory is tracked at SKU/warehouse/seller/channel/location granularity.
- On-hand, allocated/reserved, damaged, inbound, and available quantities are separate states.
- Reservations are short-lived and reconciled through order/payment/shipment/cancel/return.
- WMS events can lag or arrive out of order.
- All values are illustrative.

---

## 01 — Story

Seller or retailer receives stock into a warehouse. Inventory service records receipt/expected/inbound/on-hand/damaged adjustments. A cycle count or WMS event reconciles physical count.

Customer checkout creates a reservation request with SKU, warehouse/seller, quantity, order intent, and expiry. Inventory service atomically deducts available and creates a reserved ledger entry. Reservation can be confirmed after payment/order or released on timeout/cancel.

Multiple sales channels and orders can compete for stock. Allocation engine chooses warehouse by region, promise, cost, capacity, and seller. WMS creates pick/pack tasks and sends picked/shipped events. Fulfillment confirmation moves reserved to sold/shipped and updates available.

Replenishment and transfers move stock between locations. Purchase order receipt, inter-warehouse transfer, return, damage, loss, and cycle count produce ledger adjustments. Outbox and reconciliation detect missing, duplicate, or late events.

### Actors

1. **Catalog/SKU:** Item/SKU/variant/barcode.
2. **Seller/retailer:** Own inventory/purchase.
3. **Warehouse:** On-hand/location/receipt/pick.
4. **Inventory API:** Balance/reserve/confirm/release/adjust.
5. **Allocation:** Order/region/SLA/warehouse.
6. **WMS:** Receipt/cycle/pick/ship/return.
7. **Checkout/order:** Reservation owner/confirm/cancel.
8. **Replenishment:** Forecast/threshold/purchase/transfer.
9. **Channel:** Marketplace/store/retail/ERP.
10. **Analytics/audit:** Ledger, delay, discrepancy.

### Core journey

1. SKU/warehouse stock setup.
2. Purchase/receipt/inbound event.
3. Available-to-promise calculation.
4. Reservation by checkout/order.
5. Allocation to warehouse.
6. WMS pick/ship confirmation.
7. Reserved→sold/shipped ledger.
8. Cancel/return/adjustment.
9. Replenishment/transfer.
10. Reconciliation/alert/audit.

### Problem boundaries

This case covers inventory state, reservation, allocation, warehouse, replenishment, transfer, adjustment, return, reconciliation, low-stock, and channel sync. It does not own catalog, checkout/payment, order, or complete WMS robotics.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | SKU/seller/warehouse/location stock | Must |
| FR-02 | On-hand/reserved/damaged/inbound/available | Must |
| FR-03 | Reserve/confirm/release by order | Must |
| FR-04 | Multi-warehouse allocation | Must |
| FR-05 | Channel/seller/region availability | Must |
| FR-06 | Replenishment thresholds/PO/transfer | Must |
| FR-07 | Purchase receipt/inbound | Must |
| FR-08 | WMS pick/ship/receipt/return | Must |
| FR-09 | Cycle count/adjustment/approval | Must |
| FR-10 | Batch import/ERP sync | Must |
| FR-11 | Low stock/oversell/backorder alerts | Must |
| FR-12 | Idempotency/reconciliation/audit | Must |
| FR-13 | Returns/restock/quarantine | Must |
| FR-14 | Historical snapshot/analysis | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Reservation | p95 below 100 ms; atomic |
| NFR-02 | Visibility | p95 below 300 ms read |
| NFR-03 | Availability | 99.95% inventory |
| NFR-04 | Accuracy | ledger reconciled per event |
| NFR-05 | Scale | billions SKU-location |
| NFR-06 | Consistency | strong local balance; eventual channels |
| NFR-07 | Idempotency | duplicate event no double update |
| NFR-08 | Durability | ledger no lost movement |
| NFR-09 | Security | warehouse/seller/role/audit |
| NFR-10 | Observability | balance/reservation/reconcile |

### Out of scope

Named-provider architecture, complete WMS, supplier contracts, full warehouse robotics, exact tax.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| SKUs | 5 billion |
| Warehouses/sellers/locations | 100,000 |
| SKU-location records | 100 billion |
| Reservation RPS | 500,000 |
| Inventory events/s | 2 million |
| Channel updates/s | 1 million |
| Adjustment/cycle counts/day | 10 million |
| Regions | 50 |

### Back-of-envelope calculations

- 100 billion SKU-location records require sharded time/ledger storage.
- 500,000 reserve RPS needs atomic per-SKU-location hot sharding.
- 2 million events/s requires partitioned event ledger and reconciliation.
- 1 million channel updates/s requires batching/denormalized availability cache.

### Capacity implications

Shard by SKU/warehouse/seller. Ledger and balance are co-located. Reservation state is strongly transactional. Channel availability cache is regional/eventual.

---

## 04 — Naive Architecture

One table stores SKU quantity. Checkout reads and decrements quantity; WMS updates the same table.

**Problems**

- Oversell race.
- No reserved/on-hand distinction.
- Late/duplicate WMS event.
- No warehouse/lot/location.
- No return/adjustment audit.
- Channel stale.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Oversell race | unavailable | atomic reserve |
| Duplicate event | wrong stock | event ID/ledger |
| Late WMS | sequence mismatch | event time/ordering |
| Reservation leak | stranded | lease/release |
| Return without count | wrong available | inspection/restock |
| Transfer loss | mismatch | transit ledger |
| Cyclic drift | inaccuracy | snapshot/cycle count |
| Hot SKU | lock load | partition/cache |
| Channel stale | wrong sellable | version/event |
| Damaged stock | wrong available | quarantine state |
| Replenishment lag | stockout | threshold/forecast |
| Region mismatch | wrong source | region allocation |

---

## 06 — Architecture Evolution

### V1 — Single stock table

Quantity per SKU.

### V2 — SKU-location balances

On-hand/reserved/inbound/damaged.

### V3 — Ledger/reservation

Append entries and short lease.

### V4 — Allocation/WMS

Warehouse routing and physical events.

### V5 — Transfer/return/replenish

PO/transfer/return/cycle/low stock.

### V6 — Regional/eventual channel

Regional ledger/cache/channel reconciliation.

### Proposed architecture

1. SKU-location balance and ledger.
2. Reservation API atomically updates available.
3. Allocation chooses warehouse.
4. WMS receipts/picks/ship/return events.
5. Ledger confirms/releases/transfers/adjusts.
6. Channel availability cache updates.
7. Replenishment forecasts/thresholds.
8. Reconciliation detects drift.
9. Audit/low-stock events.
10. Regional failover/replay.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Inventory/reservation/control routing |
| TBD | SKU/Location | Product/warehouse/zone/batch |
| TBD | Balance/Ledger | On-hand/reserved/inbound/damaged |
| TBD | Reservation | Lease/confirm/release |
| TBD | Allocation | Region/SLA/warehouse selection |
| TBD | WMS | Receipt/pick/ship/return/cycle |
| TBD | Replenishment | Threshold/PO/transfer/forecast |
| TBD | Channel Availability | Store/marketplace/seller view |
| TBD | Reconciliation | Late/duplicate/drift/diff |
| TBD | Adjustment/Approval | Audit/manual/permission |
| TBD | Low-Stock Alert | Threshold/notify/purchase |

### State model

| State | Meaning |
|---|---|
| On-hand | physically counted |
| Available | sellable unreserved |
| Reserved | held for order |
| Inbound | ordered/received not available |
| In-transit | transfer/ship |
| Damaged/quarantine | not sellable |
| Sold/shipped | consumed |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/v1/inventory/{sku}?warehouse=` | Availability |
| POST | `/v1/inventory/reservations` | Reserve |
| POST | `/v1/inventory/reservations/{id}/confirm` | Confirm |
| POST | `/v1/inventory/reservations/{id}/release` | Release |
| POST | `/v1/inventory/adjustments` | Manual/cycle adjust |
| POST | `/v1/inventory/transfers` | Start transfer |
| POST | `/v1/inventory/receipts` | Purchase/return receipt |
| POST | `/v1/inventory/allocations` | Allocate order |
| GET | `/v1/inventory/{sku}/ledger` | Audit/history |

### Illustrative data model

**inventory_balances**

| Field | Type | Purpose |
|---|---|---|
| sku/warehouse/location/seller | IDs | Scope |
| on_hand | integer | Physical |
| available | integer | Sellable |
| reserved | integer | Held |
| inbound/transit/damaged | integers | Other states |
| version | integer | CAS |

**inventory_ledger**

| Field | Type | Purpose |
|---|---|---|
| ledger_id/event_id | IDs | Idempotency |
| sku/location/seller | IDs | Scope |
| movement | enum | Reserve/ship/receipt/adjust |
| quantity | integer | Delta |
| state_before/after | JSON | Reconcile |
| occurred_at/source | fields | Audit |

**reservations**

| Field | Type | Purpose |
|---|---|---|
| reservation_id | UUID | Idempotency |
| order_intent/SKU/location | IDs | Scope |
| quantity | integer | Reserve |
| expires_at | timestamp | Lease |
| state | enum | Held/confirmed/released/expired |

**transfers/returns**

| Field | Type | Purpose |
|---|---|---|
| transfer/return ID | UUID | Operation |
| source/destination | IDs | Transfer |
| quantity/status | fields | Transit/receive |
| event IDs | list | Reconcile |

---

## 08 — Data Flow

### Availability

1. Read SKU-location balance.
2. Compute available/region/channel.
3. Channel cache publishes availability.
4. Allocation/checkout consult authoritative or lease.

### Reservation

1. Order intent sends reservation ID/quantity.
2. Inventory atomically checks available.
3. Available decreases/reserved increases.
4. Lease expiry/release job.
5. Payment/order confirms reservation.

### WMS movement

1. Receipt/pick/ship/transfer/return event.
2. Event ID dedup and state/version validate.
3. Ledger updates physical/reserved/damaged.
4. Channel cache updates.
5. Reconciliation detects missing/delayed.

### Replenishment

1. Forecast/threshold monitors available/inbound.
2. Purchase/transfer suggestion.
3. Approval creates PO/transfer.
4. Receipt/inbound updates ledger.

### Reconciliation

1. Channel/WMS snapshots send expected.
2. Ledger compares location/SKU/batch.
3. Discrepancy holds or adjustment.
4. Approved correction creates ledger entry.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Oversell race | balance conflict | reject/serialize |
| Duplicate event | event ID | idempotent |
| Late WMS event | sequence/snapshot | expected-time reconcile |
| Reservation leak | expiry | release |
| Transfer loss | source/dest mismatch | in-transit hold |
| Return not restocked | state mismatch | inspect/quarantine |
| Cycle drift | snapshot/diff | approved adjust |
| Hot SKU | lock/latency | shard/cache/lease |
| Channel stale | version lag | fallback/reindex |
| Replenishment lag | threshold | alert/manual |
| Damaged stock | state mismatch | quarantine |
| Regional outage | health | regional failover |

---

## 10 — Scaling

### Sharding

Partition by SKU/warehouse/seller/location. Hot SKU can split by location. Ledger and balance partition together or use append/transaction.

### Reservations

Atomic conditional update or transaction. Short leases avoid stranded stock. Confirm/release by owner event.

### Channel

Availability materializes in cache/index per channel/region. Channel updates batch and version; stale reads must fail/mark.

### Replenishment

Forecast/threshold jobs partition SKU/location. Purchase/transfer events use durable ledger and approvals.

### Region

Inventory authoritative region per warehouse. Cross-region transfer is explicit transit. Regional failover replays ledger.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Strong reserve | accuracy | latency/lock |
| Eventual channel | scale | stale availability |
| Ledger | audit/reconcile | storage/compute |
| Snapshot | fast read | drift/rebuild |
| Short lease | recovery | expiry race |
| Central inventory | global view | cross-region latency |
| Regional authority | locality | transfer complexity |
| FIFO lot | traceability | compute |
| Replenish threshold | stock | forecast false |
| Batch WMS | throughput | delay |

---

## 12 — Cost

### Cost drivers

- SKU-location balance/ledger storage.
- Reserve/adjust/transfer transactions.
- WMS/event/reconciliation compute.
- Channel cache/index.
- Forecast/replenishment/analytics.
- Audit/retention/replica.

### Estimation worksheet

Let `L` = SKU-location records, `R` = reserve RPS, `E` = inventory events/s.

- Ledger storage = `E × event size × retention`.
- Balance storage = `L × state/replicas`.
- Reservation cost = `R × transaction/lease`.
- Channel cost = updates × cache/index.
- Reconciliation = snapshots × diff.

Use provider database/cache/event storage pricing.

---

## 13 — Security

- Seller/warehouse/role/RBAC.
- Signed WMS/ERP/channel events.
- Idempotency and audit approval.
- Encrypt inventory/location/supplier PII.
- Prevent cross-seller/warehouse stock access.
- Quarantine damaged/returns and adjust only approved.
- Reconcile manual adjustment.
- Retain ledger evidence.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Balance | on-hand/available/reserved/drift |
| Reservation | hold/release/confirm/expire/conflict |
| Ledger | event/duplicate/late/sequence |
| WMS | receipt/pick/ship/return lag |
| Channel | stale/index/update/error |
| Replenish | stockout/PO/transfer/threshold |
| Reconcile | diff/missing/late/cycle |
| Alert | low-stock/damaged/quarantine |

Propagate SKU/warehouse/seller/order/event/transfer IDs. Redact supplier/seller PII. Alert on oversell conflict, reservation leak, ledger duplicate/late, channel stale, transfer mismatch, cycle drift, low stock, and regional outage.

---

## 15 — Simulation

### Learning objective

Demonstrate balance/ledger/reservation, allocation/WMS, replenishment/transfer, return/adjustment, channel visibility, reconciliation, and failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| sku_location_records | SKU-location records | Slider | 100000000000 | 10000 | 1000000000000 |
| reservation_rps | Reservation RPS | Slider | 500000 | 1 | 50000000 |
| inventory_events_per_second | Inventory events/s | Slider | 2000000 | 1 | 100000000 |
| channel_updates_per_second | Channel updates/s | Slider | 1000000 | 1 | 100000000 |
| warehouses | Warehouses | Slider | 10000 | 1 | 100000 |
| regions | Regions | Slider | 50 | 1 | 100 |
| duplicate_event_ratio | Duplicate event ratio | Slider | 0.01 | 0 | 1 |
| reservation_lease_seconds | Reservation lease s | Slider | 900 | 10 | 86400 |

### Required scenarios

1. Receive/purchase stock.
2. Reserve/confirm/release.
3. Reservation lease expire.
4. Duplicate WMS event.
5. Late shipment/return.
6. Inter-warehouse transfer.
7. Cycle count/adjustment.
8. Damaged/quarantine/restock.
9. Channel stale/refresh.
10. Low-stock/replenishment.
11. Hot SKU oversell.
12. Region failover/replay.

### Acceptance checks

- Available never negative.
- Duplicate event is no-op.
- Reservation lease releases once.
- Transfer in-transit reconciles source/destination.
- Return/restock follows inspection.
- Channel cannot expose stale negative stock.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design inventory for 5 billion SKUs, 100 billion SKU-location records, 500,000 reserve RPS, 2 million inventory events/s, 10,000 warehouses, and 50 regions.

**Learner deliverables**

1. Requirements/capacity.
2. SKU-location balance.
3. Ledger/reservation.
4. Allocation/WMS.
5. Transfer/return/adjust.
6. Replenishment/low stock.
7. Channel/cache.
8. Reconciliation.
9. Region/security/cost.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Available vs on-hand? | Sellable unreserved vs physical |
| Q02 | Beginner | What is reservation? | Short lease reducing available |
| Q03 | Intermediate | How is oversell prevented? | Atomic SKU-location conditional update |
| Q04 | Intermediate | How is duplicate event handled? | Event ID/ledger uniqueness |
| Q05 | Intermediate | How is reservation released? | Cancel/timeout/paid confirm |
| Q06 | Intermediate | How is WMS lag handled? | Sequence/reconcile/expected state |
| Q07 | Advanced | How are transfers modeled? | Source/destination/in-transit ledger |
| Q08 | Advanced | How is cycle count handled? | Snapshot/diff/approved adjustment |
| Q09 | Advanced | How is channel stale prevented? | Version/cache/outbox/recheck |
| Q10 | Advanced | How is hot SKU scaled? | Shard/location/cache/lease |
| Q11 | Advanced | How are returns restocked? | Inspect/quarantine/restock |
| Q12 | Advanced | How is replenishment triggered? | Threshold/forecast/inbound |
| Q13 | Advanced | How is region authority chosen? | Warehouse/region authoritative ledger |
| Q14 | Advanced | How is audit maintained? | Ledger before/after/source/reason |
| Q15 | Advanced | Which consistency differs? | Local ledger strong; channel/forecast eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | SKU/location/lease/events |
| Architecture/data flow | 15 | Ledger/reserve/WMS/channel |
| Accuracy/reservation | 25 | State/ledger/CAS/reconcile |
| Allocation/fulfillment | 15 | Warehouse/SLA/WMS |
| Transfer/return/replenish | 15 | PO/transfer/cycle/low-stock |
| Security/reliability/cost | 20 | RBAC/audit/failover/metrics |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
