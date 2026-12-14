# CS-092 — Design Order Tracking System

> **Content status:** Educational reference design. This case proposes an order tracking platform and does not claim to describe the private infrastructure of a named commerce provider.
>
> **Source alignment:** The catalogue identifies this as Case 92 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-092 |
| System name | Real-time order and shipment tracking platform |
| Real-world reference | Large e-commerce/carrier tracking platforms are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 92 |
| Difficulty | Intermediate |
| Short description | A tracking system aggregating order, fulfillment, carrier, GPS, hub, delivery, delay, ETA, proof, timeline, notifications, support, and operational monitoring events. |
| Primary users | Customers, sellers, warehouse, carrier, support, operations |
| Key concepts | Tracking timeline, carrier event, normalization, ETA, delivery proof, webhook/poll, dedup, replay, notification, geotracking |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Order and OMS own order/payment/line lifecycle.
- Tracking system aggregates fulfillment, carrier, hub, and delivery events.
- Raw carrier events are normalized into canonical milestones.
- ETA is derived from carrier, location, route, weather/holiday/age, and model confidence.
- All values are illustrative.

---

## 01 — Story

When an order confirms and a shipment is created, tracking service registers shipment, carrier, tracking number, origin/destination, and customer visibility. It subscribes to carrier webhooks or polls APIs and stores provider event IDs.

Carrier events arrive through different schemas and names. Ingest normalizes them into canonical milestones: label created, picked, dispatched, hub received/departed, in transit, out for delivery, delivered, exception, return, or canceled.

Tracking engine appends immutable raw and normalized events, deduplicates provider duplicates, repairs sequence/out-of-order timestamps, and derives shipment and order timelines. ETA service combines carrier promise, route signals, hub progress, cutoffs, delays, weather, and historical data.

Customer UI reads a durable timeline and ETA. Push/SMS/email/websocket notifications fire only for meaningful transitions or ETA changes. Support and sellers receive operational views with raw evidence and exception state.

### Actors

1. **Customer:** Timeline/ETA/notify/return/support.
2. **Seller/warehouse:** Shipment/create/dispatch/exception.
3. **OMS:** Order/line/shipment state.
4. **Carrier adapter:** Provider webhook/poll/auth/normalize.
5. **Tracking ingestion:** Raw event/dedup/version/sequence.
6. **Timeline:** Canonical milestone/shipment/order.
7. **ETA:** Carrier/history/route/weather/holiday.
8. **Notification:** Push/SMS/email/websocket.
9. **Proof/reconcile:** POD/GPS/signature/photo/exception.
10. **Support/ops:** Search/replay/dispute/monitor.

### Core journey

1. OMS creates shipment/tracking registration.
2. Carrier adapter receives/polls events.
3. Raw event persists with provider ID.
4. Normalize/dedup/sequence canonical milestone.
5. ETA/timeline update.
6. Notification/operational alert.
7. Proof/delivery/exception.
8. Customer/seller/support reads timeline.
9. Out-of-date/corrected events reconcile.
10. Historical tracking/analytics.

### Problem boundaries

This case covers shipment registration, carrier integration, event normalization/dedup, timeline/ETA, notification, proof/exception, support/reconciliation, privacy, and scale. It does not own OMS or carrier fulfillment internals.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Shipment/tracking number registration | Must |
| FR-02 | Carrier webhook/poll/API ingestion | Must |
| FR-03 | Canonical milestone normalization | Must |
| FR-04 | Raw event retention/evidence | Must |
| FR-05 | Customer/seller timeline | Must |
| FR-06 | ETA/promise/delay/exception | Must |
| FR-07 | Push/SMS/email/websocket notification | Must |
| FR-08 | Proof of delivery/signature/photo | Must |
| FR-09 | Out-of-order/retried/corrected event | Must |
| FR-10 | Hub/location/route/geotracking | Should |
| FR-11 | Support search/replay/manual correction | Must |
| FR-12 | Carrier failover/provider health | Must |
| FR-13 | Privacy/account/shipment authorization | Must |
| FR-14 | Returns/RTO/multi-shipment | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Timeline read | p95 below 300 ms |
| NFR-02 | Event ingestion | p95 below 1 s |
| NFR-03 | Availability | 99.95% tracking/control |
| NFR-04 | Correctness | monotonic effective timeline |
| NFR-05 | Scale | millions shipments/events |
| NFR-06 | Carrier diversity | provider-specific adapter |
| NFR-07 | ETA freshness | provider/hour/route update |
| NFR-08 | Privacy | tracking/auth/address |
| NFR-09 | Reconciliation | duplicate/missing/late |
| NFR-10 | Observability | event/ETA/notification/carrier |

### Out of scope

Named-carrier/private implementation, exact route engine, real-time fleet, and complete delivery dispatch.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Active shipments | 500 million |
| Carrier events/day | 10 billion |
| Peak event RPS | 2 million |
| Track page RPS | 10 million |
| Carriers/providers | 500 |
| Notification events/day | 1 billion |
| Regions | 50 |
| ETA recompute/s | 500,000 |

### Back-of-envelope calculations

- 10 billion events/day ≈115,740/s average, peak 10×.
- 10 million timeline reads/s requires cache/page/region.
- 500 million active shipment timelines × events create heavy indexing.
- 500,000 ETA recomputes/s requires model/cache/provider.
- 500 carrier adapters require isolated quotas and schemas.

### Capacity implications

Raw events append partitioned and immutable. Normalized timeline state is one shipment aggregate. Track pages cache timeline/ETA. Carrier provider pools isolate quota/rate.

---

## 04 — Naive Architecture

One database stores shipment status and API calls a carrier at customer read time.

**Problems**

- Carrier outage/latency.
- Provider schema inconsistency.
- No duplicate/out-of-order handling.
- Read-time API throttling.
- No ETA/history/notifications.
- No support evidence/replay.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Carrier event duplicate | timeline duplicate | provider/event ID dedup |
| Out-of-order event | status regression | effective timestamp/monotonic |
| Carrier outage | stale | poll/cache/fallback |
| API throttle | ingestion lag | pool/retry/backoff |
| Schema change | parse fail | adapter/version/DLQ |
| ETA inaccuracy | customer trust | model/history/confidence |
| Notification spam | abuse | dedup meaningful transition |
| Tracking leaked | privacy | account/token/scope |
| Missing event | stale | heartbeat/reconciliation |
| Proof mismatch | dispute | signature/photo/evidence |
| RTO loop | wrong timeline | canonical RTO/exception |
| Split shipment | confusion | shipment/order aggregation |

---

## 06 — Architecture Evolution

### V1 — Direct carrier API

Shipment lookup on read.

### V2 — Event ingest/cache

Webhook/poll, raw/normalized event, timeline.

### V3 — Canonical milestones/ETA

Provider adapter, mapping, ETA model.

### V4 — Notification/proof

Dedup event, push/SMS/email, POD.

### V5 — Reconciliation/support

Missing/late/duplicate, replay/manual.

### V6 — Regional/fleet resilience

Regional timeline, carrier pool, geotracking/ops.

### Proposed architecture

1. OMS creates shipment/tracking registration.
2. Carrier webhook/poll receives provider event.
3. Raw event is immutable/deduped.
4. Adapter normalizes canonical milestone.
5. Timeline state applies monotonic/effective ordering.
6. ETA/reconciliation updates.
7. Notification service emits meaningful transition.
8. Customer/support reads timeline/proof.
9. Missing/corrected events replay.
10. Analytics/carrier health monitors.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Tracking/control/notification routing |
| TBD | Shipment Registration | Order/shipment/carrier/tracking |
| TBD | Carrier Adapter | Webhook/poll/auth/schema |
| TBD | Raw Event Store | Immutable provider events |
| TBD | Event Normalizer | Canonical milestone/sequence |
| TBD | Timeline State | Monotonic shipment/order view |
| TBD | ETA Service | Carrier/history/route/holiday |
| TBD | Notification | Push/SMS/email/websocket |
| TBD | Proof Service | POD/signature/photo |
| TBD | Reconciliation | Missing/duplicate/late/correct |
| TBD | Support/Replay | Search/manual/reprocess |
| TBD | Analytics/Health | Carrier/ETA/notification |

### Canonical milestone model

| Milestone | Meaning |
|---|---|
| label_created | Carrier shipment exists |
| picked_up | Physical custody |
| dispatched | Origin departure |
| hub_received/departed | Facility movement |
| in_transit | Moving |
| out_for_delivery | Final route |
| delivered | Delivered proof |
| exception | Delay/failure |
| return_to_origin | RTO/return |
| canceled | Shipment canceled |

Provider labels map to one/multiple canonical events; no raw evidence is discarded.

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/shipments/{id}/tracking` | Register carrier/tracking |
| GET | `/v1/orders/{id}/tracking` | Order timeline |
| GET | `/v1/shipments/{id}/tracking` | Shipment timeline |
| POST | `/v1/carriers/webhooks/{provider}` | Carrier event |
| POST | `/v1/shipments/{id}/reconcile` | Force reconcile |
| POST | `/v1/shipments/{id}/proof` | POD/signature/photo |
| POST | `/v1/notifications/preferences` | Tracking preferences |

### Illustrative data model

**shipments**

| Field | Type | Purpose |
|---|---|---|
| shipment_id/order/line | IDs | Scope |
| carrier/provider/tracking | fields | Lookup |
| origin/destination | fields | Route |
| ETA/current state | fields | Customer |
| state/version | fields | Timeline |
| created/updated | timestamp | Lifecycle |

**raw_tracking_events**

| Field | Type | Purpose |
|---|---|---|
| event_id/provider_event_id | IDs | Dedup |
| shipment/carrier | IDs | Scope |
| provider_payload | JSON | Evidence |
| provider timestamp | timestamp | Carrier |
| received_at | timestamp | Ingest |

**normalized_timeline**

| Field | Type | Purpose |
|---|---|---|
| timeline_id | UUID | Shipment |
| milestone | enum | Canonical |
| effective_at | timestamp | Event sequence |
| location/status | fields | Detail |
| evidence/raw IDs | fields | Trace |
| correction/reversal | fields | Audit |

**delivery_proof**

| Field | Type | Purpose |
|---|---|---|
| proof_id | UUID | Stable |
| shipment/event | IDs | Scope |
| proof_type | enum | Signature/photo/GPS |
| asset_hash/recipient | fields | Evidence |
| occurred_at | timestamp | Time |

---

## 08 — Data Flow

### Shipment registration

1. OMS sends order/shipment/carrier/tracking.
2. Tracking service validates owner/region.
3. Carrier adapter registers poll/webhook.
4. Initial timeline created.
5. ETA baseline calculated.

### Event ingestion

1. Webhook/poll receives provider payload.
2. Raw event is stored with provider ID.
3. Adapter maps/canonicalizes.
4. Dedup/checksum/state transaction.
5. Timeline and ETA update.
6. Notification receives milestone.

### Timeline

1. Reader loads current normalized timeline.
2. Effective timestamps produce monotonic sequence.
3. Conflicting/corrected events use evidence/revision.
4. Return/out-for-delivery/delivered state.
5. Proof adds delivery evidence.

### ETA

1. Carrier ETA and promise are normalized.
2. Historical route/hub/holiday/weather features.
3. Confidence bounds and source freshness.
4. Current ETA updates and notify threshold.

### Reconciliation

1. Poller/reconciler checks stale shipment.
2. Missing/duplicate/late event query.
3. Provider state/snapshot merges.
4. Timeline replays corrections.
5. Support gets evidence/reason.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Webhook duplicate | provider/event ID | dedup |
| Out-of-order event | effective timestamp | reorder/correct |
| Carrier outage | health/timeout | poll/fallback/cache |
| Provider throttle | 429/quota | backoff/batch |
| Schema change | parse fail | adapter/DLQ |
| Missing event | stale heartbeat | reconcile/poll |
| ETA stale | source age | carrier/history fallback |
| Notification duplicate | event/transition | dedup |
| Proof mismatch | evidence/hash | hold/support |
| Tracking link leak | auth/token | revoke/expire |
| Split shipment confusion | multiple state | order aggregate |
| Region outage | health | regional replay |

---

## 10 — Scaling

### Event ingestion

Carrier/provider partitions isolate throughput/quota. Raw events are append-only. Adapter pools reuse auth/client. Backpressure prevents provider overload.

### Timeline

Shipment is the aggregate partition key. Normalized state and raw evidence separate. Customer timeline reads cache a bounded derived view.

### ETA

Carrier/historical/route features use cache and scheduled recompute. ETA invalidates on event/holiday/weather. Confidence is bounded.

### Notifications

Meaningful transitions and ETA thresholds reduce fanout. Push/SMS/email are separate queues; dedup/opt-out is mandatory.

### Region

Shipment/tracking region follows order/carrier. Webhook/routing can ingest in one region and publish to canonical regional store.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Raw + normalized | audit/replay | storage |
| Poll vs webhook | resilience | latency/cost |
| Strong timeline | correct | write reconciliation |
| Eventual ETA | scale | stale |
| Exact carrier | accurate | provider limits |
| Historical model | robust | training/drift |
| Push all | immediate | spam/cost |
| Threshold notify | UX | missed event |
| CDN timeline | read | stale |
| Central carrier adapter | control | provider isolation |

---

## 12 — Cost

### Cost drivers

- Raw/normalized event storage.
- Carrier API/poll/webhook.
- Timeline cache/read/index.
- ETA compute/model.
- Push/SMS/email.
- Proof asset storage.
- Reconciliation/support/analytics.

### Estimation worksheet

Let `S` = active shipments, `E` = events/day, `R` = timeline RPS, `N` = notification/day.

- Raw event storage = `E × payload × retention`.
- Timeline storage = `S × bounded state + evidence`.
- Carrier cost = provider poll/API/webhook.
- Read cost = `R × cache/query`.
- Notification cost = `N × provider`.

Use provider/carrier/search/storage/notification pricing.

---

## 13 — Security

- Shipment tracking scoped by account/order/anonymous token.
- Sign webhook, rotate secrets, validate provider IP when possible.
- Encrypt address/location/proof and restrict support.
- Use short tracking links and revoke/expire.
- Redact PII in logs/raw payload.
- Prevent carrier ID enumeration and tracking scraping.
- Audit replay/manual/correction/dispute.
- Retain proof tamper evidence.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Ingestion | webhook/poll/5xx/parse/duplicate |
| Timeline | latency/duplicate/regression/correction |
| Carrier | event gap/429/schema/health |
| ETA | source age/error/confidence |
| Notification | send/delivery/dedup/opt-out |
| Proof | upload/verify/missing |
| Reconcile | stale/missing/late/adjust |
| Read | RPS/latency/cache/privacy |

Trace shipment/order/tracking/provider/raw/event/timeline IDs. Redact address/tracking/recipient/PII. Alert on stale carrier, schema/DLQ, timeline regression, ETA error, notification spam, proof mismatch, webhook signature fail, and read privacy.

---

## 15 — Simulation

### Learning objective

Demonstrate carrier ingest, normalization/dedup, out-of-order/corrected timeline, ETA, notification, proof, reconciliation, split shipment, and failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| active_shipments | Active shipments | Slider | 500000000 | 1000 | 5000000000 |
| carrier_events_per_day | Carrier events/day | Slider | 10000000000 | 1000 | 100000000000 |
| peak_event_rps | Peak event RPS | Slider | 2000000 | 1 | 50000000 |
| track_page_rps | Track page RPS | Slider | 10000000 | 1 | 500000000 |
| carrier_count | Carriers | Slider | 500 | 1 | 10000 |
| notification_events_per_day | Notifications/day | Slider | 1000000000 | 1000 | 100000000000 |
| eta_recompute_per_second | ETA recompute/s | Slider | 500000 | 1 | 50000000 |
| region_count | Regions | Slider | 50 | 1 | 100 |

### Required scenarios

1. Webhook/poll provider event.
2. Duplicate/out-of-order event.
3. Provider schema/adapter change.
4. Carrier outage/throttle.
5. ETA source stale/model.
6. Notification dedup/opt-out.
7. Proof/POD mismatch.
8. RTO/exception loop.
9. Split shipment/order timeline.
10. Missing event reconciliation.
11. Tracking link revoke.
12. Region failover/replay.

### Acceptance checks

- Raw event remains audit evidence.
- Timeline never regresses incorrectly.
- Duplicate event is no-op.
- ETA source and confidence are visible.
- Notification cannot spam.
- Tracking link is scoped.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design order tracking for 500 million active shipments, 10 billion carrier events/day, 2 million peak event RPS, 10 million track-page RPS, 500 carriers, and 50 regions.

**Learner deliverables**

1. Requirements/capacity.
2. Shipment registration.
3. Webhook/poll/adapter.
4. Raw/normalized timeline.
5. Dedup/order/sequence.
6. ETA/notifications.
7. Proof/reconciliation.
8. Split/return.
9. Security/region/cost.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Raw vs normalized event? | Evidence vs canonical milestone |
| Q02 | Beginner | Why poll and webhook? | Resilience and provider support |
| Q03 | Intermediate | How are duplicates handled? | Provider/event ID and state CAS |
| Q04 | Intermediate | How are out-of-order events handled? | Effective time/state/monotonic |
| Q05 | Intermediate | How is ETA calculated? | Carrier/history/route/holiday/confidence |
| Q06 | Intermediate | How are notifications deduped? | Milestone/event/threshold/opt-out |
| Q07 | Advanced | How are schema changes handled? | Adapter/version/DLQ/replay |
| Q08 | Advanced | How is missing tracking detected? | Stale heartbeat/reconcile/poll |
| Q09 | Advanced | How are RTO/exception loops normalized? | Canonical milestone/evidence |
| Q10 | Advanced | How is proof secured? | Hash/signature/asset/role |
| Q11 | Advanced | How are split shipments aggregated? | Shipment + order derived view |
| Q12 | Advanced | How are throttles handled? | Pool/quota/backoff/batch |
| Q13 | Advanced | How is tracking link privacy enforced? | Signed scope/expiry/revoke |
| Q14 | Advanced | How is ETA stale revalidated? | Event/age/weather/route refresh |
| Q15 | Advanced | Which consistency differs? | Timeline strong; ETA/analytics/proof eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Shipments/events/RPS/carriers |
| Architecture/data flow | 15 | OMS/adapter/raw/timeline |
| Event correctness | 25 | Dedup/sequence/correction |
| ETA/notification/proof | 20 | Model/threshold/POD |
| Reconciliation/support | 15 | Stale/late/manual/replay |
| Security/reliability/cost | 15 | PII/audit/carrier/failover |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
