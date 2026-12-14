# CS-088 — Design Shopping Cart

> **Content status:** Educational reference design. This case proposes a shopping-cart service and does not claim to describe the private infrastructure of a named commerce provider.
>
> **Source alignment:** The catalogue identifies this as Case 88 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-088 |
| System name | Distributed shopping cart service |
| Real-world reference | Amazon, Flipkart, eBay, and other commerce cart systems are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 88 |
| Difficulty | Intermediate |
| Short description | A highly available cart service for guest/authenticated customers, add/remove/quantity/save-for-later, cross-device synchronization, cart merge, stale price/offer handling, and checkout quotes. |
| Primary users | Shoppers, customer identity, catalog, inventory, pricing/promo, checkout |
| Key concepts | Guest cart, identity merge, optimistic state, quantity, save-later, quote, checkout intent, reservation, idempotency |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Cart stores item/SKU/offer/quantity/saved state and not a payment or confirmed order.
- Guest and authenticated carts are distinct until explicit merge/login.
- Catalog, inventory, pricing/promo are consulted at read/quote time and may become stale.
- Checkout creates a server-verified quote/intent and reserves inventory separately.
- All values are illustrative.

---

## 01 — Story

A shopper opens an app or browser. A guest cart ID is created in a cookie/device key or session. Add item writes an idempotent cart mutation with SKU/offer/quantity/region/currency. Cart service stores source intent and notifies catalog/pricing for enrichment.

An authenticated shopper loads a persistent cart. If a guest cart exists, merge policy combines SKU/offer quantities, seller/fulfillment attributes, save-for-later, and cart metadata. Merge is conflict-aware and audit logged.

Cart retrieval returns item snapshots plus current catalog/price/promo/stock status. The system never silently commits stale price or inventory to checkout. On checkout, cart/quote service verifies the current server price/promo/tax/address/region and creates a checkout intent. Inventory reserve and payment occur downstream.

Cross-device mutations use cart state version/operation ID and conflict resolution. Two devices may add quantities concurrently; each mutation is ordered or merged semantically. Remove/save-later must not be overwritten by stale add.

### Actors

1. **Guest/auth shopper:** Add/remove/quantity/save/checkout.
2. **Identity/session:** Guest/an account/device/merge.
3. **Cart service:** Cart state/items/mutations/version.
4. **Catalog/SKU:** Product/variant/offer metadata.
5. **Pricing/promo:** Current price/discount/coupon.
6. **Inventory:** Available/limit/replenish.
7. **Checkout:** Immutable quote/intent/reservation.
8. **Order/payment:** Confirmed purchase/outbox.
9. **Notification/analytics:** Abandonment/merge/ops.

### Core journey

1. Create guest or account cart.
2. Mutate item/quantity/save.
3. Store operation ID/state version.
4. Merge guest/auth at login.
5. Enrich catalog/price/availability.
6. Read valid cart/invalid item.
7. Checkout creates quote/intent.
8. Inventory/payment/outbox follow.
9. Clear only confirmed/committed items.
10. Abandonment/expiry/analytics.

### Problem boundaries

This case covers cart state/identity/mutation/merge/enrichment/validation/checkout handoff. It does not own order/payment/inventory implementation or catalog/search internals.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Add/remove/update quantity | Must |
| FR-02 | Save for later/remove/restore | Must |
| FR-03 | Guest/cart session | Must |
| FR-04 | Authenticated persistent cart | Must |
| FR-05 | Cross-device state sync | Must |
| FR-06 | Guest-to-account merge | Must |
| FR-07 | Multiple offer/seller/fulfillment variants | Must |
| FR-08 | Merge concurrent quantity mutations | Must |
| FR-09 | Product/price/promo/availability enrichment | Must |
| FR-10 | Checkout quote/intent/idempotency | Must |
| FR-11 | Cart expiry/retention/abandonment | Must |
| FR-12 | Cart sharing/gift/wishlist | Should |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Cart mutation | p95 below 100 ms |
| NFR-02 | Cart read | p95 below 200 ms |
| NFR-03 | Availability | 99.95% cart |
| NFR-04 | Durability | no confirmed lost cart |
| NFR-05 | Consistency | strong mutation; eventual enrichment |
| NFR-06 | Scale | millions carts/updates |
| NFR-07 | Merge | idempotent/no lost operation |
| NFR-08 | Security | account/session/cart isolation |
| NFR-09 | Privacy | PII/address data minimized |
| NFR-10 | Observability | mutation/merge/quote/expiry |

### Out of scope

Complete order/payment/inventory/catalog implementations and proprietary cart UX.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered customers | 1 billion |
| DAU | 300 million |
| Active carts | 500 million |
| Cart mutations/s | 2 million |
| Cart reads/s | 5 million |
| Items/cart | 20 average |
| Checkout RPS | 500,000 |
| Guest share | 30% |

### Back-of-envelope calculations

- 5 million reads/s and 2 million mutations/s require stateless API and sharded low-latency state.
- 500 million carts ×20 items is a large key/value or partitioned database footprint.
- 500,000 checkout RPS requires quote/quote+inventory handoff with bounded retries.
- Guest/merge creates write bursts after login.

### Capacity implications

Cart partition by account or guest/cart ID. Device mutation uses version/operation ID. Hot cart can be partitioned or use atomic conditional updates. Item enrichment is cacheable.

---

## 04 — Naive Architecture

One relational row stores serialized cart JSON. All updates read, modify, and write it.

**Problems**

- Lost updates across devices.
- JSON row hot key.
- Guest/account merge hard.
- Price/inventory not revalidated.
- One item corrupts whole cart.
- Checkout snapshot unclear.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Lost concurrent update | quantity wrong | conditional/operation ID |
| Guest merge duplicate | qty wrong | merge ledger/idempotency |
| Stale price | wrong checkout | server quote |
| Inventory unavailable | bad cart | status/quote reserve |
| Cart hot key | latency | shard/line item |
| Remove stale add | item resurrection | mutation sequencing |
| Checkout timeout | uncertain | intent/outbox |
| Cart clear wrong | lost purchase | clear committed items only |
| Cookie theft | account cart access | signed guest token |
| Region mismatch | wrong offer | region/currency view |
| Expiry | lost user items | retention/save later |
| Promotion conflict | wrong discount | quote rule snapshot |

---

## 06 — Architecture Evolution

### V1 — Serialized cart JSON

Account/guest row.

### V2 — Line-item mutations

Cart/item/quantity/version.

### V3 — Guest/account merge

Merge token and operation ledger.

### V4 — Enrichment/quote

Catalog/price/promo/inventory views.

### V5 — Checkout intent

Snapshot, quote, reservation, order handoff.

### V6 — Regional resilient

Regional carts, idempotent merge, replay, expiration.

### Proposed architecture

1. Identity assigns account or guest cart.
2. Mutations write line state/operation log.
3. Conditional version prevents lost stale update.
4. Merge guest and account with idempotent semantics.
5. Read enriches product/offer/price/availability.
6. Checkout creates immutable quote/intent.
7. Inventory/payment/order downstream.
8. Clear/mark committed items only.
9. Save-later/expiry/archive policies.
10. Analytics/abandonment consume events.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Cart/check/merge/checkout routing |
| TBD | Identity/Guest | Account/guest/device/merge |
| TBD | Cart API | Add/remove/quantity/save/read |
| TBD | Cart Store | Cart/line/version/mutation |
| TBD | Merge Engine | Guest/account idempotent merge |
| TBD | Catalog Enrichment | Product/title/media/offer |
| TBD | Price/Promo | Current price/discount/coupon |
| TBD | Inventory View | Available/limit/fulfillment |
| TBD | Quote/Checkout | Immutable quote/intent |
| TBD | Mutation Outbox | Cart event/analytics |
| TBD | Expiry/Lifecycle | Guest/account retention/archive |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/carts` | Create guest/auth cart |
| GET | `/v1/carts/{id}` | Read/enriched cart |
| PUT | `/v1/carts/{id}/items/{sku}` | Set quantity/offer |
| DELETE | `/v1/carts/{id}/items/{sku}` | Remove item |
| POST | `/v1/carts/{id}/save/{sku}` | Save for later |
| POST | `/v1/carts/{id}/restore/{sku}` | Restore saved |
| POST | `/v1/carts/merge` | Guest to account merge |
| POST | `/v1/carts/{id}/quotes` | Checkout quote/intent |
| POST | `/v1/carts/{id}/commit` | Mark checkout committed |

### Illustrative data model

**carts**

| Field | Type | Purpose |
|---|---|---|
| cart_id | UUID/ULID | Stable |
| owner_type/id | enum/ID | Guest/account |
| region/currency | fields | Quote |
| state_seq | integer | Conditional update |
| status | enum | Active/merge/checking/out |
| expires_at | timestamp/null | Guest lifecycle |

**cart_lines**

| Field | Type | Purpose |
|---|---|---|
| cart_id/SKU/offer | IDs | Line |
| quantity | integer | Item count |
| saved | boolean | Saved state |
| source/device | fields | Mutation |
| line_seq | integer | Mutation order |
| snapshot | JSON | Immutable/quote hints |

**cart_mutations**

| Field | Type | Purpose |
|---|---|---|
| mutation_id | UUID | Idempotency |
| cart_id/SKU | IDs | Target |
| action | enum | Set/add/remove/save/restore |
| quantity_delta | integer/null | Semantic |
| state_seq | integer | Ordering |
| occurred_at | timestamp | Audit |

**cart_merge**

| Field | Type | Purpose |
|---|---|---|
| merge_id | UUID | Idempotency |
| guest/auth cart | IDs | Source/target |
| result_cart | ID | Owner |
| policy/result | JSON | Conflict outcome |
| completed_at | timestamp | Merge state |

---

## 08 — Data Flow

### Add/update

1. API validates account/guest/cart/SKU/offer.
2. Mutation carries operation ID/state version.
3. Store applies conditional quantity/line action.
4. Duplicate mutation ignores same ID.
5. Outbox sends cart event/analytics.

### Read/enrich

1. Cart store loads active lines.
2. Catalog/price/promo/inventory calls enrich.
3. Invalid/unavailable/saved items marked.
4. Read returns server-enriched result.

### Guest merge

1. Login creates merge request/ID.
2. Cart merge ledger protects duplicate.
3. Merge engine loads both line maps.
4. Policy combines quantity/remove/save/conflict.
5. Account cart becomes authoritative.
6. Guest cart tombstones/deletes.

### Checkout quote

1. Quote request uses cart snapshot/version.
2. Current price/promo/tax/address validate.
3. Inventory availability is checked/reserved downstream.
4. Quote/intent ID is immutable.
5. Order/payment consumes quote.
6. Cart clears committed lines only.

### Cross-device

1. Device mutation carries state/device/operation.
2. Store applies line-semantic or last-write.
3. Push/sync event informs devices.
4. Offline replay reuses mutation IDs.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Lost mutation | state mismatch | retry/operation ID |
| Duplicate mutation | mutation ID | idempotent |
| Merge duplicate | merge ID | replay result |
| Remove vs stale add | line sequence | tombstone precedence |
| Cart store outage | health/timeout | read-only/fail back |
| Catalog stale | version mismatch | show status/retry |
| Price change | quote mismatch | requote |
| Inventory unavailable | quote check | mark item |
| Checkout timeout | intent state | reconcile/reserve |
| Cookie lost | guest key | new guest/policy |
| Cross-region stale | region seq | route/merge |
| Expiry too early | event/retention | grace/save |

---

## 10 — Scaling

### Storage

Partition by account/guest cart. Line items are separate records or bounded arrays. State sequence and mutation ledger provide replay.

### Read enrichment

Catalog/price/promo/inventory use cache and asynchronous/batch enrichment. Read can return known-enriched snapshot with status.

### Merge

Merge writes target account once and marks guest tombstone. Operation ledger prevents duplicate merge and quantity inflation.

### Hot carts

Conditional mutations and per-line keys avoid whole-cart lock. Popular add/remove can use bounded queues.

### Region

Cart region follows account/guest and supports cross-region login merge. Quote remains in checkout region.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Strong mutation | no lost update | latency/lock |
| Eventual enrich | scale | stale status |
| JSON cart | simple | hot/large |
| Line mutation | concurrency | model complexity |
| Merge guest | UX | conflict policy |
| Last-write | simplicity | stale remove race |
| Semantic merge | quantity | policy complexity |
| Long TTL | retention | storage/cost |
| Short TTL | cleanup | lost guest |
| Immutable quote | checkout | reprice/disclaimer |

---

## 12 — Cost

### Cost drivers

- Cart store/replicas/line records.
- Mutation and merge ledger.
- Catalog/price/inventory read calls.
- Quote/checkout intents.
- Guest retention/expiry.
- Push/analytics/abandonment.

### Estimation worksheet

Let `C` = active carts, `M` = mutations/s, `R` = reads/s, `I` = average items.

- Cart records = `C × (cart + I lines)`.
- Mutation cost = `M × store + outbox`.
- Read cost = `R × cache/enrichment`.
- Merge cost = guest cart merge × line count.
- Guest expiry = carts × retention × cleanup.

Use provider key/value/database/cache pricing.

---

## 13 — Security

- Sign guest cart IDs and bind account/region/device.
- Authenticate account mutations and prevent cross-account cart access.
- Use operation IDs, state sequence, and server quantity limits.
- Encrypt address/PII and limit enrichment snapshots.
- Validate SKU/offer/region/quantity on server.
- Audit merge/checkout/clear/delete.
- Protect cookie theft, bot quantity abuse, and cart scraping.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Mutation | add/remove/quantity/save/duplicate |
| Store | latency, conflict, state, hot key |
| Merge | guest/account, quantity, conflict |
| Enrichment | catalog/price/promo/inventory hit |
| Quote | success/failure/stale/expire |
| Checkout | intent, reserve, clear |
| Lifecycle | guest expiry/save/abandon |

Trace cart/guest/account/line/mutation/quote IDs. Redact address/PII and guest token. Alert on conflict spike, merge quantity mismatch, stale quote, enrichment outage, checkout timeout, cart clear after failure, and guest expiry.

---

## 15 — Simulation

### Learning objective

Demonstrate guest/auth cart, concurrent mutations, merge, save-later, stale price/inventory, checkout quote, region, expiry, and failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| active_carts | Active carts | Slider | 500000000 | 1000 | 5000000000 |
| mutations_per_second | Mutations/s | Slider | 2000000 | 1 | 50000000 |
| reads_per_second | Reads/s | Slider | 5000000 | 1 | 50000000 |
| average_items_per_cart | Items/cart | Slider | 20 | 1 | 500 |
| guest_cart_ratio | Guest cart ratio | Slider | 0.3 | 0 | 1 |
| checkout_rps | Checkout RPS | Slider | 500000 | 1 | 50000000 |
| duplicate_mutation_ratio | Duplicate mutation ratio | Slider | 0.01 | 0 | 1 |
| region_count | Regions | Slider | 20 | 1 | 100 |

### Required scenarios

1. Add/remove/update/restore.
2. Duplicate mutation replay.
3. Concurrent quantity devices.
4. Remove vs stale add.
5. Guest-to-account merge.
6. Duplicate merge replay.
7. Stale price/promo.
8. Inventory unavailable.
9. Checkout quote timeout.
10. Quote then order clear.
11. Guest expiry/save-later.
12. Cross-region failover.

### Acceptance checks

- Quantity mutation is not lost or doubled.
- Merge is idempotent.
- Remove/save can resist stale add.
- Checkout revalidates server state.
- Cart clears only committed items.
- Guest/account isolation is enforced.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design shopping cart for 500 million active carts, 2 million mutations/s, 5 million reads/s, 20 items/cart, 500,000 checkout RPS, and 20 regions.

**Learner deliverables**

1. Requirements/capacity.
2. Guest/account identity.
3. Line mutation/version.
4. Merge conflict.
5. Catalog/price/inventory.
6. Checkout quote.
7. Expiry/retention.
8. Region/failover.
9. Security/PII.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Cart vs order? | Mutable intent vs durable purchase |
| Q02 | Beginner | Why operation ID? | Idempotent retry |
| Q03 | Intermediate | How are devices reconciled? | State sequence/line mutation/merge |
| Q04 | Intermediate | How are guest carts merged? | Idempotent merge ledger and conflict policy |
| Q05 | Intermediate | How are stale prices handled? | Server quote/revalidate |
| Q06 | Intermediate | How are remove races solved? | Tombstone/line sequence precedence |
| Q07 | Advanced | How is hot cart scaled? | Per-line partition/bounded mutation |
| Q08 | Advanced | How is quantity merged? | Operation semantics or sum policy |
| Q09 | Advanced | How is checkout timeout handled? | Intent/reconcile/reserve/order |
| Q10 | Advanced | How are confirmed items cleared? | Commit ID/line snapshot |
| Q11 | Advanced | How is region merge handled? | Route/cart owner/merge ledger |
| Q12 | Advanced | How is guest cart secured? | Signed scoped token/expiry |
| Q13 | Advanced | How is abandonment modeled? | Event/freshness/retention |
| Q14 | Advanced | How is save-for-later modeled? | Separate line state/sequence |
| Q15 | Advanced | Which consistency differs? | Line strong; enrichment/analytics eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Carts/lines/mutation/read |
| Architecture/data flow | 15 | Identity/store/merge/quote |
| Mutation/merge consistency | 25 | Operation/state/line/tombstone |
| Enrichment/checkout | 20 | Catalog/price/inventory/intent |
| Guest/region/security | 15 | Scoped guest/account/region |
| Cost/observability/reliability | 15 | TTL/metrics/alerts |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
