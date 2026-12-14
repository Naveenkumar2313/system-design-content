# CS-083 — Design eBay

> **Content status:** Educational reference design. This case proposes an eBay-like global marketplace and does not claim to describe eBay's private infrastructure.
>
> **Source alignment:** The catalogue identifies this as Case 83 in Category E: E-Commerce. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-083 |
| System name | Global auction and fixed-price marketplace |
| Real-world reference | eBay and other auction marketplaces are illustrative comparisons |
| Category | E-Commerce |
| Category number | E |
| Case number | 83 |
| Difficulty | Intermediate |
| Short description | A global seller/buyer marketplace supporting listing/search, fixed-price checkout, competitive auctions, proxy bidding, real-time updates, auction closing, reputation, payments, shipping, and disputes. |
| Primary users | Buyers, sellers, moderators, operators, payment/shipping providers |
| Key concepts | Listing, auction, bid, proxy max, serialization, countdown, close/outcome, fixed price, reputation, buyer protection |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Listings can be fixed-price, auction, Buy-It-Now, or mixed.
- Auctions use monotonic bid order and a single authoritative deadline.
- Proxy bidding stores a maximum and places the smallest advancing bid allowed.
- Concurrent bids are serialized per auction and persisted as immutable bid history.
- Winner and payment/checkout are separate durable transitions.
- All values are illustrative.

---

## 01 — Story

A seller creates a listing with title/category/condition/quantity, gallery, auction or fixed-price form, reserve/minimum, increment schedule, shipping, currency, region, and end time. Listing service validates seller and catalog category; search indexes the item.

A buyer opens an auction. Auction service reads current price, next minimum, bidder state, end time, and reserve status. The buyer places a proxy maximum. Bid service serializes the bid against the auction state, validates auction status/account/amount, and computes the next winning bid and second-highest-based price.

Concurrent bids are ordered at a single authoritative auction service/state store. Bid history is append-only. Realtime gateway publishes accepted, outbid, and closing events. A countdown is server-time derived; late requests are evaluated against persisted deadline and closing state.

At close, close service determines the winner according to type/reserve/Buy-It-Now, atomically marks closed, emits auction-won/payment event, and creates an invoice/order. If no eligible winner or reserve is unmet, the listing remains unsold or is offered for relist.

Fixed-price buyers create orders and reserve inventory. Payment, seller reputation, shipping, condition/counterfeit disputes, refunds, and buyer protection integrate through ledger/outbox workflows.

### Actors

1. **Buyer:** Search, watch, bid, proxy, Buy-It-Now, checkout, dispute.
2. **Seller:** List, stock, reserve, ship, reputation, refund.
3. **Listing/catalog:** Item, category, media, condition, SKU.
4. **Auction:** State, bid, proxy, increment, deadline, close.
5. **Search/recommend:** Browse, filter, rank, watch, local.
6. **Realtime:** Bid/outbid/countdown/close push.
7. **Order/payment:** Invoice, checkout, auth/capture/refund.
8. **Shipping:** Carrier, label, tracking, customs.
9. **Reputation:** Seller/buyer score/risk/review.
10. **Protection/moderation:** Fraud, counterfeit, dispute, appeal.

### Core journey

1. Seller publishes listing.
2. Search/catalog exposes listing.
3. Buyer requests auction state.
4. Bid service serializes proxy bid.
5. Realtime event informs buyers.
6. Close scheduler closes deadline.
7. Winner/payment/checkout is created.
8. Seller ships and tracking closes.
9. Buyer confirms/refunds/disputes.
10. Reputation/fraud updates.

### Problem boundaries

This case covers listings/search/fixed price/auction/proxy bidding/countdown/close/payment/shipping/reputation/disputes. It does not claim proprietary eBay infrastructure or legal marketplace terms.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Seller and buyer account/reputation/verification | Must |
| FR-02 | Listing create/edit/category/condition/media | Must |
| FR-03 | Fixed-price and auction listing | Must |
| FR-04 | Real-time bid updates/watch/outbid | Must |
| FR-05 | Proxy/automatic bidding | Must |
| FR-06 | Bid increment/minimum/reserve rules | Must |
| FR-07 | Auction countdown/deadline extension policy | Must |
| FR-08 | Reliable close/winner determination | Must |
| FR-09 | Buy-It-Now/checkout | Must |
| FR-10 | Payment/refund/dispute/buyer protection | Must |
| FR-11 | Shipping/address/customs/tracking | Must |
| FR-12 | Seller reputation/ratings/fraud | Must |
| FR-13 | Search/filter/recommendation/watchlist | Must |
| FR-14 | Global currency/region/category | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Bid latency | p95 below 300 ms |
| NFR-02 | Bid correctness | linearizable per auction |
| NFR-03 | Close correctness | exactly one winner/outcome |
| NFR-04 | Auction availability | 99.95% bid/control |
| NFR-05 | Realtime fanout | millions live auction watchers |
| NFR-06 | Search | p95 below 300 ms |
| NFR-07 | Consistency | strong bid/close; eventual search/reputation |
| NFR-08 | Security | account/bid/payment/shipping |
| NFR-09 | Currency | currency/price/fee accurate |
| NFR-10 | Observability | bid/close/fanout/payment |

### Out of scope

Proprietary auction formula, exact eBay architecture, legal auction terms, and complete tax/customs.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 300 million |
| Active listings | 1 billion |
| Daily auctions closing | 50 million |
| Peak concurrent bidders | 50 million |
| Bids/s peak | 1 million |
| Watchers/listing | 1,000 average |
| Search RPS | 5 million |
| Realtime events/s | 10 million |

### Back-of-envelope calculations

- 50 million auction closes/day ≈579/s average and peak 10×.
- 1 million bids/s requires per-auction serialization and partitioned state, not global lock.
- Auction watcher fanout can reach 10 million events/s; realtime partitions and batching.
- 1 billion listing search index requires regional sharding and cache.
- Winner state/payment creates an order event per close.

### Capacity implications

Auctions partition by listing ID. Bid history and state use strongly consistent stores. Close scheduler partitions deadlines. Realtime uses room shards. Search/reputation/review are eventual.

---

## 04 — Naive Architecture

One table stores current bid and all bids. Any request updates it after an application read; close job scans auctions.

**Problems**

- Lost concurrent bid.
- No proxy max.
- Deadline close scan race.
- Realtime single broker.
- Payment/winner inconsistent.
- Search/reputation stale.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Concurrent bid lost | wrong winner | per-auction transaction/lease |
| Bid after close | invalid | deadline/check state |
| Proxy wrong price | unfair | increment/max algorithm |
| Close scan miss | no winner | partitioned delay queue |
| Double close | wrong outcome | CAS/closed state |
| Realtime burst | broker lag | room partition/batch |
| Search stale | wrong listing | outbox/index |
| Seller fraud | loss | reputation/risk/review |
| Reserve hidden | bidder confusion | reserve-met state |
| Currency mismatch | wrong fee | currency snapshot |
| Buy-It-Now race | oversell | listing stock/CAS |
| Payment timeout | winner uncertain | order/reconcile |

---

## 06 — Architecture Evolution

### V1 — Listing and fixed price

Catalog, cart, payment.

### V2 — Auction state/bid history

Per-auction state, bid ledger, increment.

### V3 — Proxy and close

Maximum bid and deadline close worker.

### V4 — Realtime/search/watch

Bid room fanout and search/watch index.

### V5 — Payment/shipping/reputation

Winner checkout, shipping, feedback/dispute.

### V6 — Regional resilience

Auction regional partition, cross-region replay, search/fraud regional.

### Proposed architecture

1. Listing/catalog/search publishes auction.
2. Auction state stores current/highest/proxy/deadline.
3. Bid service serializes each bid per auction.
4. Increment/proxy algorithm creates new winning bid.
5. Immutable bid history/outbox and realtime.
6. Close scheduler/worker selects winner.
7. Closed state and invoice/payment event commit.
8. Seller/shipping/tracking fulfills.
9. Reputation/dispute/analytics update.
10. Regional/worker replay prevents double close.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Listing/bid/checkout routing |
| TBD | Listing/Catalog | Item/category/condition/media |
| TBD | Auction State | Price/max/deadline/status |
| TBD | Bid Ledger | Immutable bid history/idempotency |
| TBD | Proxy Engine | Maximum bids/increment/winner |
| TBD | Close Scheduler | Deadline partition/outbox |
| TBD | Realtime Gateway | Bid/outbid/close rooms |
| TBD | Fixed-Price Checkout | Quantity/cart/payment |
| TBD | Search/Watch | Listing/search/watchlist |
| TBD | Identity/Reputation | User/risk/feedback |
| TBD | Payment/Fraud | Auth/capture/refund/hold |
| TBD | Shipping/Tracking | Label/carrier/customs |
| TBD | Protection/Dispute | Claim/refund/moderation |
| TBD | Analytics/Audit | Seller/buyer/bid/close |

### Bid algorithm

Given:

- `current_price` = current winning price
- `minimum_increment` = based on increment table
- `leader_proxy_max` = previous winning proxy maximum
- `new_proxy_max` = incoming proxy maximum

Rules:

1. Reject if auction is closed or bid is below next minimum.
2. Serialize in auction state store.
3. If no leader: set leader to bidder and current price to minimum.
4. If new max is less than leader max: leader stays, but current price advances minimally above new max and below/equal to leader max.
5. If new max is greater: new bidder becomes leader; current price advances minimally above old proxy and below/equal to new max.
6. Equal max may preserve earlier bidder or apply explicit deterministic policy.
7. Return winner/price/outbid events.

Increment examples:

| Current price | Increment |
|---|---:|
| 0–49 | 1 |
| 50–499 | 5 |
| 500–4,999 | 25 |
| 5,000+ | 100 |

Illustrative and policy-configurable.

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/listings` | Create listing |
| GET | `/v1/listings/{id}` | Listing/auction state |
| POST | `/v1/auctions/{id}/bids` | Place proxy bid |
| GET | `/v1/auctions/{id}/bids` | Bid history |
| POST | `/v1/auctions/{id}/watch` | Watch/outbid |
| POST | `/v1/listings/{id}/buy-now` | Fixed/Buy-It-Now |
| POST | `/v1/orders` | Checkout/winner |
| POST | `/v1/payments/{id}/capture` | Payment/refund |
| GET | `/v1/orders/{id}/shipping` | Label/tracking |
| POST | `/v1/disputes` | Claim/protection |
| POST | `/v1/sellers/{id}/reputation` | Feedback |

### Illustrative data model

**listings**

| Field | Type | Purpose |
|---|---|---|
| listing_id | UUID/ULID | Stable |
| seller/account | IDs | Owner |
| sale_type | enum | Auction/fixed/mixed |
| currency/start/reserve/Buy-It-Now | fields | Rules |
| starts_at/ends_at | timestamp | Deadline |
| quantity/state | fields | Inventory/status |

**auction_state**

| Field | Type | Purpose |
|---|---|---|
| listing_id | ID | Auction |
| state | enum | Open/closing/closed |
| current_bid | amount | Visible price |
| leader_bidder_id | ID/null | Winner candidate |
| leader_proxy_max | amount/private | Proxy |
| next_minimum | amount | Bid gate |
| close_version | integer | CAS |
| close_deadline | timestamp | Authoritative |

**bid_ledger**

| Field | Type | Purpose |
|---|---|---|
| bid_id | UUID | Idempotency |
| listing/account | IDs | Bid scope |
| proxy_max | amount/private | Bid max |
| submitted/accepted | timestamps | Audit |
| resulting_price | amount | Visible |
| state | enum | Accepted/outbid/rejected |
| sequence | integer | Auction order |

**auction_outcomes**

| Field | Type | Purpose |
|---|---|---|
| listing_id | ID | Auction |
| winner_bidder_id | ID/null | Winner |
| final_price | amount | Result |
| reserve_met | boolean | Eligibility |
| close_reason | enum | Deadline/BIN/cancel |
| order_id | ID/null | Checkout |
| closed_at | timestamp | Evidence |

---

## 08 — Data Flow

### Listing

1. Seller validates listing/account/category.
2. Listing service stores immutable fields and media.
3. Search index and catalog event publish.
4. Auction state initializes deadline/minimum/reserve.
5. Watch/search/realtime discover listing.

### Bid

1. Buyer submits proxy max with bid ID.
2. Bid service routes auction to partition.
3. State transaction validates deadline/status/currency/account.
4. Increment/proxy engine computes current and leader.
5. Bid ledger and auction state commit.
6. Realtime/outbox notifies bidder/watchers.

### Close

1. Scheduler enqueues deadline partition.
2. Close worker CAS state `open`→`closing`/`closed`.
3. Eligibility verifies reserve/minimum/listing.
4. Winner outcome creates invoice/order event.
5. Loser/watch/reputation events publish.
6. Idempotent replay cannot create second winner.

### Fixed price/Buy-It-Now

1. Buyer requests quantity/payment.
2. Inventory/listing state reserves quantity.
3. Checkout/payment creates order.
4. Auction close cancels or converts remaining sale.

### Shipping/dispute

1. Seller creates label/tracking.
2. Buyer confirms/returns/disputes.
3. Protection holds/release/refund.
4. Reputation/feedback aggregates.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Concurrent bid conflict | state version | retry serialized |
| Bid after close | deadline/state | reject |
| Duplicate bid | bid ID | idempotent |
| Close worker loss | lease timeout | replay CAS |
| Double close | close version | one outcome |
| Proxy state corruption | invariant check | restore/reconcile |
| Realtime outage | connection/lag | poll/reconnect |
| Search stale | index lag | listing fallback |
| Payment timeout | provider state | reconcile/refund |
| Shipping label fail | carrier 5xx | retry/alternate |
| Fraud/seller abuse | risk | hold/review |
| Region outage | health | replay regional auction |

---

## 10 — Scaling

### Auction partition

Auction state partitions by listing ID. No global auction lock. Bid history and state use atomic transaction/CAS. Proxies remain private and never exposed.

### Close scheduler

Deadlines are partitioned in a delay queue/time wheel. Close worker leases listing and CAS closes. Idempotent replay writes one outcome.

### Realtime

Bid room partitions channel by auction. Watchers receive incremental/outbid/close events. Backpressure uses snapshot/fetch after reconnect.

### Search and catalog

Listings/auction status are indexed. Search may lag state and must recheck authoritative auction before bid/checkout.

### Region

Auctions pin to a region or strongly route listing/bid/close to one owner. Search/reputation/payment are regional or replicated.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Per-auction lock | correctness | hot listing/partition |
| Strong bid state | exact winner | availability dependency |
| Proxy max | UX | private state/algorithm |
| Delay close queue | scale | scheduler loss/latency |
| Realtime push | UX | fanout cost |
| Poll reconnect | robust | delayed state |
| Append bid history | audit | storage |
| Reserve/hidden | optional | confusing buyer |
| One close owner | no double | region failover |
| Eventual reputation | scale | stale seller score |

---

## 12 — Cost

### Cost drivers

- Auction state/bid ledger storage.
- Bid/close scheduler/transaction.
- Realtime room/broadcast.
- Search/listing/media/storage.
- Payment/fraud/dispute.
- Shipping/provider/customs.
- Reputation/analytics/audit.

### Estimation worksheet

Let `B` = bids/s, `A` = active auctions, `W` = watchers/auction, `C` = closes/day.

- Bid cost = `B × state_transaction + ledger_event`.
- Close cost = `C × close lease + outcome/order`.
- Realtime cost = `B × W × event fanout`.
- Search cost = listings × index/update.
- Payment cost = winner/checkout/refund.

Use provider database/realtime/payment/region cost.

---

## 13 — Security

- Authenticate/verify seller/buyer and bid eligibility.
- Never expose proxy maximum to bidder/UI.
- Validate bid currency, increment, self-bid, account, deadline.
- Sign bid/close/outcome IDs and immutable history.
- Encrypt payment/address and restrict data.
- Fraud/bot/shill bidding/counterfeit controls.
- Audit seller listing/edit/bid/close/refund.
- Protect watch/realtime room and disconnect replay.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Bid | RPS, reject, accepted, lag, sequence |
| Auction | state, close, reserve, winner |
| Proxy | leader, max, resulting price |
| Close | lease, delay, CAS, outcome |
| Realtime | connection, fanout, lag, drop |
| Search | index freshness, listing availability |
| Payment | auth/capture/refund/reconcile |
| Reputation | feedback/risk/dispute |

Trace listing/auction/bid/close/order/payment IDs. Redact proxy max and bidder private data. Alert on bid reject, close delay, no outcome, proxy invariant, realtime lag, duplicate close, payment mismatch, and search stale.

---

## 15 — Simulation

### Learning objective

Demonstrate listing, fixed price, concurrent proxy bidding, close, winner, payment, shipping, reputation, disputes, and failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| active_listings | Active listings | Slider | 1000000000 | 10000 | 10000000000 |
| bids_per_second | Bids/s | Slider | 1000000 | 1 | 100000000 |
| auctions_closing_per_day | Auctions close/day | Slider | 50000000 | 100 | 1000000000 |
| watchers_per_auction | Watchers/auction | Slider | 1000 | 1 | 1000000 |
| concurrent_bidders | Concurrent bidders | Slider | 50000000 | 100 | 500000000 |
| realtime_events_per_second | Realtime events/s | Slider | 10000000 | 1 | 100000000 |
| search_rps | Search RPS | Slider | 5000000 | 1 | 50000000 |
| close_worker_failure_probability | Close failure | Slider | 0.001 | 0 | 1 |

### Required scenarios

1. Concurrent bids to same auction.
2. Duplicate/idempotent bid.
3. Proxy max tie/equal policy.
4. Bid after close deadline.
5. Reserve unmet unsold.
6. Buy-It-Now race.
7. Close worker loss/replay.
8. Realtime disconnect/snapshot.
9. Search stale auction state.
10. Payment timeout/winner reconcile.
11. Seller shipping/dispute.
12. Region failover.

### Acceptance checks

- Per-auction bid sequence is linearizable.
- Proxy max never becomes visible.
- Exactly one close outcome.
- Winner reserve/payment semantics are correct.
- Duplicate bid/close has no duplicate state.
- Realtime reconnect can recover snapshot.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design an eBay-like marketplace for 1 billion active listings, 1 million bids/s, 50 million auctions closing/day, 1,000 watchers/auction average, and 5 million search RPS.

**Learner deliverables**

1. Requirements/capacity.
2. Listing/search fixed price.
3. Per-auction bid serialization.
4. Proxy/increments/reserve.
5. Deadline close/winner.
6. Realtime reconnect.
7. Payment/shipping/dispute.
8. Reputation/fraud.
9. Region/failover.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Auction vs fixed price? | Bidding state/deadline vs stock/checkout |
| Q02 | Beginner | What is proxy bid? | Private maximum with incremental leader updates |
| Q03 | Intermediate | How are concurrent bids serialized? | Listing-partition transaction/CAS/sequence |
| Q04 | Intermediate | How is late bid rejected? | Authoritative deadline/state check |
| Q05 | Intermediate | How is proxy price determined? | Old/new max and increment schedule |
| Q06 | Intermediate | How is close reliable? | Delay queue/lease/CAS/one outcome |
| Q07 | Advanced | How is double close prevented? | Closed-state CAS and idempotent outcome |
| Q08 | Advanced | How are proxy maxima protected? | Private state, no UI/history exposure |
| Q09 | Advanced | How are realtime watchers scaled? | Auction room partition/batch/reconnect |
| Q10 | Advanced | How is reserve state handled? | Reserve-met state and winner eligibility |
| Q11 | Advanced | How is Buy-It-Now raced? | Quantity/state CAS and close reason |
| Q12 | Advanced | How is close replayed? | Outcome/upsert/order/outbox idempotency |
| Q13 | Advanced | How are equal proxy bids handled? | Earlier bidder/explicit policy |
| Q14 | Advanced | How are currency/fees handled? | Listing snapshot/provider conversion |
| Q15 | Advanced | Which consistency differs? | Bid/close strong; search/reputation eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Listings/bids/closes/watchers |
| Architecture/data flow | 15 | Listing/bid/close/payment |
| Auction correctness | 25 | Proxy/increment/CAS/deadline |
| Realtime/search | 15 | Rooms/outbox/search/reconnect |
| Fixed price/payment/shipping | 15 | Buy-now/order/refund/tracking |
| Reputation/security/reliability | 20 | Fraud/protection/audit/failover |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
