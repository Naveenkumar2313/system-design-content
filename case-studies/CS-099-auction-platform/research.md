# CS-099 — Design Auction Platform

> **Content status:** Educational reference design. This document proposes a generic online auction marketplace; it does not claim to describe any vendor's private production architecture. Numerical workload, performance and cost values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 99 in Category E: E-Commerce. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-099 |
| System name | Auction Platform |
| Real-world reference | eBay-style auctions (reference product, not an asserted architecture source) |
| Category | E-Commerce |
| Category number | E |
| Case number | 99 |
| Difficulty | Advanced (proposed) |
| Short description | A marketplace that accepts competing bids and determines a winner through an authoritative, auditable auction state machine. |
| Primary users | Buyers, sellers, marketplace operators and support staff |
| Key concepts | Serialization, proxy bidding, deadlines, idempotency, event streams, settlement, fencing |
| Related component IDs | CMP-001 (Load Balancer); additional IDs pending catalogue mapping |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

English ascending auctions for ordinary lawful merchandise, one item per listing, fixed closing time, optional hidden reserve and optional proxy maximum. Monetary values are integer minor units in a single currency per auction. No wagering, paid bids, financial instruments or regulated goods. Shipping and tax are downstream concerns. A bid is a purchase commitment subject to marketplace terms, not a payment capture. The platform does not extend deadlines in its baseline design. All traffic and service objectives are proposed, not observed.

## 01 — Story

A seller lists a collectible book with a starting price of 100 units, an increment of 10 and a closing deadline. Several buyers watch the listing. Alice enters a maximum of 160 and Bob enters a maximum of 140. The service records their commitments, determines the leader and displays a price of 150. Alice's unused maximum is not published. At the deadline, the authoritative auction service determines whether the reserve was met and records a single winner. The winner receives a payment request; the seller receives a settlement status only after payment confirmation.

The central challenge is not broadcasting a price quickly; it is ensuring that the price, winner and closing decision derive from the same serialized history. A cached page can be slightly behind without invalidating a bid, but an acknowledged bid must never disappear from the final decision. A buyer whose network request times out needs a reliable way to discover whether the bid was accepted rather than accidentally submitting another commitment.

Actors include sellers who configure listings, bidders who submit maxima, watchers who consume public updates, support staff who inspect evidence, and payment providers that report asynchronous outcomes. The platform distinguishes public auction state from private commitments and financial records. A watcher does not require access to either the bidder's maximum or payment information.

## 02 — Requirements

| ID | Functional requirement | Acceptance criterion |
|---|---|---|
| FR1 | Create listing | Validate currency, starting price, increment and deadline |
| FR2 | Discover listings | Search and filter active listings with pagination |
| FR3 | Submit bid | Return accepted/rejected outcome with authoritative version |
| FR4 | Proxy bidding | Resolve highest maximum and second-price rule deterministically |
| FR5 | Watch auction | Deliver public versioned price updates |
| FR6 | Close auction | Exactly one terminal result per auction |
| FR7 | Reserve handling | No winner if highest maximum is below reserve |
| FR8 | Settlement | One logical order and payment intent per winning result |
| FR9 | Bid history | Authorized users can retrieve relevant audit evidence |
| FR10 | Reconciliation | Recover missing events and ambiguous payment outcomes |

| ID | Non-functional requirement | Proposed objective |
|---|---|---|
| NFR1 | Bid latency | p95 below 250 ms at admitted load |
| NFR2 | Browse latency | p95 below 200 ms |
| NFR3 | Availability | 99.95% monthly bid API target; safety takes precedence |
| NFR4 | Durability | No acknowledged bid lost within stated synchronous quorum failure model |
| NFR5 | Consistency | Linearizable per-auction bid and close transitions |
| NFR6 | Update freshness | p95 public projection lag below 2 seconds |
| NFR7 | Recovery | Regional recovery target 15 minutes, conditional on quorum and fencing |
| NFR8 | Privacy | Never expose private maximum or payment credentials to watchers |

These objectives require load tests and fault injection before production adoption. A request received by an edge server is not an accepted bid. Acceptance occurs only when the authoritative transaction commits. Browse and notification availability can be higher than bidding availability because stale reads can be labeled while unsafe writes must stop.

## 03 — Scale

Use decimal storage units and 86,400 seconds per day. Assume 5 million daily active accounts, 100 million listing reads, 10 million bid submissions, 500,000 new auctions and 500,000 closing auctions per day in steady state. Peak multiplier is 10 for each workload independently; simultaneous peaks are a conservative planning scenario. Assume 100 public update deliveries per accepted bid on average, and conservatively size as if all submissions were accepted.

| Workload | Daily volume | Peak per second (rounded up) |
|---|---:|---:|
| Listing reads | 100,000,000 | 11,575 |
| Bid submissions | 10,000,000 | 1,158 |
| Listing creation | 500,000 | 58 |
| Auction closure | 500,000 | 58 |
| Public update deliveries | 1,000,000,000 | 115,741 |

Peak bid rate = ceil(10,000,000 / 86,400 × 10) = 1,158. For the normalized simulator use the rounded rate and 100 watchers, yielding 115,800 unique delivery jobs/s. With 10% extra attempts, total is 127,380 attempts/s. 80 workers at 2,000 attempts/s provide 160,000 capacity, leaving 32,620 spare. This is a delivery model, not a benchmark of database transactions or WebSocket servers.

Assume a bid audit record including its event consumes 1 KB, and a listing record 4 KB. Daily logical storage = 10 GB + 2 GB = 12 GB. Thirty days with three copies = 1.08 TB, excluding indexes, backups and settlement records. Assume 500 KB of images per listing: 250 GB/day, or 182.5 TB for 365 days with two copies. Listing API responses averaging 10 KB imply 1 TB/day and peak bandwidth of approximately 0.926 Gbps, excluding media and protocol overhead. Public updates averaging 200 bytes imply 200 GB/day before retry overhead.

Averages conceal concentration. If a single auction receives 10% of peak bids, its owner must process approximately 116 transactions/s. At 10 ms serialized service time, one owner supports only 100/s; admission must reject excess demand or reduce transaction service time. Adding partitions does not parallelize conflicting bids on the same item. Measure the actual distribution of bids by auction and separately size the busiest keys.

## 04 — Naive Architecture

![V1](architecture.png)

A browser sends listing, bid and checkout requests to a single application backed by one relational database. The application queries the current highest bid, inserts the new bid and updates the listing. A scheduled job closes auctions and sends notifications. Images reside on local storage. This design is useful for teaching request flow and validating the domain model with a small dataset.

Even the first version must use a transaction with a row lock or conditional version update. A read followed by an unguarded write is not a correct baseline: two bidders can read the same price and overwrite each other. The close job must acquire the same lock as bid submission. Store an immutable accepted-bid record and the derived auction state in the same transaction. Return success only after durable commit. A unique constraint on auction ID in the result table prevents multiple winners.

The initial deployment is easy to operate, but image transfers, browse queries, notifications and serialized writes compete for CPU and database connections. A server restart interrupts scheduled work unless closing deadlines are stored durably. A single database failure may make all auctions unavailable. The design is therefore a correctness prototype rather than a production availability solution.

## 05 — Problems

| Problem | Consequence | Required improvement |
|---|---|---|
| Concurrent bids | Lost updates or inconsistent leader | Serialize state transitions |
| Delayed close task | Late bids accepted if only status checked | Check authoritative deadline on every bid |
| Duplicate requests | Repeated commitments | Scoped idempotency key and payload hash |
| Hot auction | Queue and lock contention | Per-key admission and bounded queues |
| Slow watcher | Bid transaction blocked | Asynchronous public projections |
| Stale replica | Incorrect price displayed | Versioned updates and authoritative validation |
| Payment timeout | Duplicate charge or incorrect settlement | Stable provider key and reconciliation |
| Regional partition | Competing winners | Quorum and fenced ownership |

A deadline race illustrates why a timer alone is insufficient. If a close job runs five seconds late, an auction can still appear open. The bid transaction must check the authoritative clock after acquiring its lock. The baseline defines acceptance as a successful transaction whose deadline check occurs before closing time while holding the serialization lock; a commit can complete just after the deadline. This rule is disclosed to clients and avoids promising that a client-side timestamp determines eligibility. The close transition waits for any already-authorized transaction and then prevents all later bids. Clock uncertainty near the boundary is handled conservatively by rejecting new bids when time cannot be trusted.

## 06 — Architecture Evolution

### V1 — Transactional prototype

Use one application and relational database with a per-auction lock, bid audit table and durable close schedule. Validate invariants before adding distribution.

### V2 — Replicated read path

![V2](architecture-v2.png)

Introduce load-balanced stateless API instances, CDN and object storage, search index and read cache. Browse reads can use replicas; bid validation always routes to the authoritative writer. Cache entries carry a version and short expiry. Search results are hints, not evidence that an auction remains open. A separate connection pool prevents expensive browse queries from starving bid transactions.

### V3 — Durable asynchronous processing

![V3](architecture-v3.png)

Write the auction update, bid record and outbox event atomically. A relay publishes events to a durable broker; projection workers update public views and push gateways. Consumers deduplicate by event ID and reject older versions. Closing workers use a durable deadline index and retry missed work. Settlement workers consume the final result, never a transient leading-bid event. The broker is not the source of truth for the winner.

### V4 — Evolved architecture

![V4](architecture-evolved.png)

Separate listing discovery, bid authority, closing scheduler, public projections, realtime gateways and settlement. Route by auction ID to the owning database shard. Each shard enforces one serialized state machine per auction. Admission limits protect hot keys and isolate overload. The settlement service creates an order using a unique auction-result ID and coordinates payment with an external provider. Private maxima remain in the authority store; public events contain only visible price, state and version. A reconciliation service compares committed results, orders and provider records.

### V5 — Global architecture

![V5](architecture-global.png)

Regional gateways serve nearby browse requests, but each auction has a single authoritative write region and ownership epoch. Replicate committed state using a quorum configuration whose failure tolerance is explicitly tested. A replacement owner must obtain a higher epoch through a consensus-backed directory; storage rejects writes from obsolete epochs. If quorum is unavailable, stop bids and closing rather than invent a winner. Restore service only after reconciling the committed log. Regional read caches can remain available with a stale-state label.

## 07 — Components

| Component | Responsibility | Consistency |
|---|---|---|
| Load balancer (CMP-001) | Route and health-check API replicas | Stateless |
| Listing service | Listing metadata and images | Authoritative seller edits |
| Search index | Discovery and filtering | Eventual |
| Bid authority | Validate, serialize and commit bids | Strong per auction |
| Deadline scheduler | Trigger close attempts | At-least-once |
| Outbox relay and broker | Durable event distribution | At-least-once |
| Projection workers | Public state and watcher updates | Monotonic versions |
| Realtime gateway | Subscriptions and reconnect | Best effort with resync |
| Settlement service | Order and payment lifecycle | Idempotent transitions |
| Ownership directory | Shard and epoch assignment | Consensus-backed |

### Data model

| Entity | Key and important fields |
|---|---|
| Auction | auction_id, seller_id, currency, start_price, increment, reserve, deadline, state, version, epoch |
| Commitment | auction_id + bidder_id, maximum, priority_sequence |
| BidAudit | auction_id + sequence, bidder_id, submitted_maximum, outcome, timestamp |
| Idempotency | bidder_id + auction_id + key, payload_hash, stored_response |
| Result | auction_id unique, winning_bidder, final_price, result_version |
| Outbox | event_id unique, auction_id, version, public_payload |
| Order | result_id unique, amount, payment_state, provider_reference |

Store monetary amounts as integers and check overflow. Index active auctions by deadline and shard, not by a global scan. A commitment is the bidder's current maximum; the audit log preserves every accepted increase. In the baseline a maximum cannot be decreased. When a bidder raises a maximum, assign a new priority sequence to that commitment. Equal maxima are resolved by the earlier sequence of the current commitment. The sequence is allocated by the authority, not by a client clock.

### Proxy price rule

Let S be starting price, I increment, H highest maximum and L second-highest maximum. With one bidder, visible price is S; with two or more, price = min(H, max(S, L + I)). If a reserve R exists and H >= R, price is additionally raised to at least R. If H < R, reserve is unmet and closing produces no sale. With no bids, show S and no leader. A new bidder must submit at least S when no bids exist, otherwise at least visible price + I; the current leader may increase its maximum without this latter minimum but must exceed its existing maximum. This is a proposed rule, not a claim about any marketplace's exact policy. Example: S=100, I=10, H=160, L=140 gives 150. Equal maxima of 160 give price 160 and earlier sequence wins. If reserve is 170, no sale occurs.

## 08 — Data Flow

### Bid submission

1. Client sends auction ID, maximum, currency and idempotency key.
2. Gateway authenticates and applies account and auction admission limits.
3. Authority begins a transaction, locks the auction and checks ownership epoch.
4. Check existing idempotency result before deadline validation so a retry after closure can recover an earlier accepted response. Reject key reuse with a different payload.
5. Validate state, authoritative time, currency, seller exclusion and minimum amount. Update commitment, recompute leader and price, increment version and append audit and outbox records atomically.
6. Commit and return the result. Relay publishes the public event independently.

Example API: `POST /auctions/{id}/bids` with `Idempotency-Key` and body `{"maximum_minor":16000,"currency":"USD"}`. Response includes `accepted`, `auction_version`, `visible_price_minor`, and the caller's own leading status. A timeout is an unknown outcome; retry the same key or query the authenticated bid status. Never infer rejection from a timeout.

### Closing and settlement

The scheduler claims due auctions in bounded batches. Under the same auction lock, verify epoch, deadline and OPEN state, compute the final result, and atomically persist CLOSED_SOLD or CLOSED_UNSOLD plus outbox event. Repeated close attempts return the stored result. Settlement consumes a sold result, creates a unique order and requests payment with a stable provider idempotency key. On ambiguous provider response, query provider state before retrying. Fulfillment starts only after verified payment success. Payment failure does not silently promote the runner-up; any second-chance offer is a separate explicit business workflow outside the baseline.

### Watcher updates

The gateway sends public snapshots with version. A client receiving version 12 after version 10 detects a gap and refreshes from the public projection or authority. A client receiving version 9 discards it. Coalescing intermediate updates is acceptable because the authoritative audit remains intact. A slow client is disconnected with a resync instruction rather than retaining an unbounded queue.

## 09 — Failure Scenarios

| Failure | Detection | Recovery and invariant |
|---|---|---|
| Bid API crashes after commit | Client timeout | Retry same key; return stored outcome |
| Authority crashes before commit | Transaction rollback | No accepted bid or public event |
| Broker unavailable | Outbox age rises | Retain events, replay after recovery |
| Duplicate event | Repeated event ID | Deduplicate; never regress public version |
| Scheduler crashes | Overdue OPEN count | Retry close; deadline guard still applies |
| Payment response lost | Pending intent age | Query provider; no second logical charge |
| Hot auction overload | Per-key queue and lock wait | Reject before transaction, preserve committed history |
| Regional split | Quorum or epoch failure | Fence old owner; stop unsafe writes |

Test these failures at transaction boundaries rather than only by stopping whole services. In particular, inject a crash between provider success and local acknowledgement, and between database commit and HTTP response. The desired behavior is a recoverable unknown state, not an optimistic success or failure. Outbox retention must exceed the expected outage window; if storage approaches its limit, reduce admission before losing committed events.

## 10 — Scaling

Shard authority by auction ID and use a directory for placement. This spreads independent auctions but does not split the serialized history of one auction. Keep transactions short: avoid network calls while holding locks, maintain an index on maximum and priority sequence, and update only affected rows. A per-auction queue can bound contention but cannot guarantee fairness by network arrival; the published rule uses authority serialization order. Rate limits should be transparent and apply consistently to accounts.

Scale public delivery independently. Broker partitions preserve per-auction event ordering where possible, while version checks tolerate replay and reordering. Gateways subscribe to auction topics and broadcast one update to many local sockets. Coalesce rapid price changes, but never coalesce authoritative bid audit records. A reconnecting client obtains a snapshot before applying newer updates. Measure socket memory, connection churn and outbound bytes separately from normalized delivery jobs.

Use deadline buckets per shard and a periodic overdue scan to recover missed scheduler tasks. Large batches of auctions ending at the same minute require separate close capacity. Close requests share the authority lock but can receive reserved capacity so browse or watcher overload cannot indefinitely delay finalization. For a 30-second delivery-worker outage, backlog is 127,380 × 30 = 3,821,400 attempts. Ideal recovery at 32,620 spare attempts/s is ceil(3,821,400 / 32,620) = 118 seconds. This assumes constant arrivals and capacity and excludes broker replay overhead.

## 11 — Trade-offs

| Decision | Benefit | Cost / alternative |
|---|---|---|
| Single authority per auction | Deterministic winner | Hot-key throughput ceiling |
| Fixed deadline | Simple predictable rule | Late contention; optional disclosed extension policy is a different design |
| Proxy maximum | Fewer manual updates | Private commitment protection and more complex price rules |
| Asynchronous watcher updates | Isolates bid latency | Temporary display staleness |
| Quorum writes | Protects acknowledged history | Higher latency and possible unavailability |
| Separate settlement | External failures do not corrupt winner | Reconciliation and pending states |

A global total order across unrelated auctions is unnecessary and expensive. Per-auction ordering is sufficient for winner determination. Likewise, exactly-once network delivery is not assumed; the design aims for exactly one logical effect using transactions, unique keys and idempotent consumers. A strict close deadline favors predictable rules over maximizing sale revenue. If a product later adopts extensions, deadline changes must be serialized with bids and versioned; the simulator must then change its assumptions.

## 12 — Cost

Illustrative partial monthly model, not vendor quotes. Assume steady 30-day traffic, 730 compute hours, and the full 365-day media retention footprint at steady state.

| Item | Assumption | Monthly USD |
|---|---|---:|
| API and authority compute | 40 instances × 0.12 × 730 | 3,504 |
| Delivery workers | 80 × 0.08 × 730 | 4,672 |
| Database storage | 1,080 GB × 0.10 | 108 |
| Media storage | 182,500 GB × 0.02 | 3,650 |
| API and update egress | 36,000 GB × 0.05 | 1,800 |
| Broker and observability allowance | Assumed | 2,000 |
| Total | Partial estimate | 15,734 |

The egress estimate uses 1.2 TB/day before retry overhead. It excludes image delivery, payment fees, tax, search infrastructure, backup storage, cross-region traffic, support and engineering labor. Worker counts are normalized teaching assumptions, not measured instance performance. Benchmark transactions and socket throughput before selecting machines. Cost optimization should first reduce unnecessary watcher traffic through coalescing and caching rather than weakening durability of bid records. Retention policies must satisfy applicable audit and privacy obligations; the 30-day hot-storage estimate is not a legal retention recommendation.

## 13 — Security

Authenticate every bid and verify auction-specific authorization. Enforce seller exclusion and marketplace eligibility; apply rate limits and review suspicious bidding patterns such as coordinated price manipulation. Do not publish private maxima, payment credentials or personal identifiers in public events. Encrypt transport and stored sensitive records; restrict access to audit data with role-based permissions and access logging. Use provider-hosted payment collection or tokenization rather than storing card details. Verify signed provider callbacks and reconcile against provider records. Validate listing content and uploaded files, enforce lawful merchandise policies and provide reporting and dispute channels.

Idempotency keys are scoped to the authenticated bidder and auction; they are not authentication credentials. Avoid logging request bodies containing maxima or payment tokens. A support operator cannot rewrite an accepted bid; corrections require an auditable administrative workflow with explicit reason and authorization. Privacy deletion must distinguish removable profile data from records retained for legitimate dispute or legal requirements. The public projection is generated from an allowlisted schema so a new private field cannot accidentally leak through generic serialization.

## 14 — Observability

| Metric | Proposed alert or investigation |
|---|---|
| Bid p95 latency | Above 250 ms for 5 minutes |
| Lock wait per auction | Rising contention or admission saturation |
| Public projection lag | p95 above 2 seconds |
| Overdue OPEN auctions | Any persistent overdue backlog |
| Outbox oldest age | Above 60 seconds |
| Duplicate result count | Any invariant violation |
| Payment pending age | Beyond provider-specific reconciliation window |
| Epoch rejection count | Investigate ownership transitions |

Trace request ID, auction ID, committed version and event ID across services without recording private maxima. Separate business rejection (bid too low or closed) from infrastructure errors. Monitor success rates for valid admitted requests rather than treating all rejections as outages. Run periodic invariant checks: at most one result per auction, result version matches terminal state, sold result has one logical order, and public versions never exceed committed versions. A dashboard should show per-shard load and top hot auctions with access controls. Test recovery drills and document actual recovery time rather than assuming the target is achieved.

## 15 — Simulation

The companion simulation-spec.md defines a deterministic teaching model. It separates authority state from delivery queue state. Default normalized bid rate 1,158/s, 100 watchers, 10% extra attempts, 80 workers, 2,000 attempts/s per worker. Queue update per second is max(0, previous backlog + arrivals - available capacity). The model assumes all offered bids are accepted for conservative delivery sizing; the interactive auction state machine separately demonstrates actual rejection rules. The simulator must not imply that a queue worker determines the winner.

Display an auction timeline with accepted sequence, visible price, leader pseudonym and close state. Private maxima may appear only in a clearly labeled instructor/debug view using synthetic data. Display delivery arrivals, capacity, backlog and recovery time separately. Controls and nine scenarios are specified in the companion file. Tests include equal maxima, deadline boundary, duplicate bid key, duplicate close, reserve unmet, stale ownership, delivery outage, duplicate event and ambiguous payment. No real payment or live marketplace integration is required.

## 16 — Design Challenge

Design a marketplace with the workload in Section 03 and explain how it handles a popular auction receiving 116 bid requests/s. Deliver a requirements table, authority schema, transaction pseudocode, closing flow, settlement flow and capacity model. Demonstrate a race between two equal maxima and a close request. Explain what the client sees when the winning bid commits but its HTTP response is lost. Then introduce a regional partition and justify when bidding must stop. Compare a simple row-lock design against a per-auction actor backed by a durable log. The solution must preserve one winner and never use a stale cache to accept a bid. Evaluate with the rubric below and identify what needs benchmarking.

## 17 — AI Interview

| Question | Expected reasoning |
|---|---|
| 1. Why not use the cache for bid validation? | Stale reads cannot serialize commitments |
| 2. How are equal maxima resolved? | Earlier authoritative priority sequence |
| 3. What if the close scheduler is late? | Deadline checked in bid transaction |
| 4. How do retries avoid duplicate bids? | Scoped key, payload hash, atomic stored response |
| 5. What if payment succeeds but response is lost? | Stable provider key and reconciliation |
| 6. Can a hot auction be split across writers? | Conflicting state needs one serialization order |
| 7. Why use an outbox? | Atomic persistence of state and publication intent |
| 8. How do watchers recover gaps? | Versioned snapshot and resync |
| 9. What happens if reserve is unmet? | Closed unsold, no order |
| 10. How is split brain prevented? | Quorum and storage-enforced epoch fencing |
| 11. How do you estimate recovery? | Backlog divided by spare capacity |
| 12. Which data must remain private? | Maxima, payment data and personal identifiers |

A strong answer explains invariants, transaction boundaries and failure handling, quantifies capacity, and distinguishes educational assumptions from measured behavior. The interviewer should ask follow-up questions when a candidate claims exactly-once delivery or unlimited hot-key scaling.

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Bid, close, settlement and watcher journeys |
| Scalability | 15 | Sharding, hot-key limits and capacity math |
| Reliability | 15 | Outbox, reconciliation, fencing and recovery |
| Latency and performance | 10 | Short transactions, isolated read path |
| Data design and consistency | 15 | State machine, unique result and idempotency |
| Security | 10 | Authorization, private maxima and payment protection |
| Cost efficiency | 10 | Transparent partial model |
| Trade-off justification | 10 | Authority, deadline and delivery choices |
| Observability and operations | 5 | Metrics, traces and invariant checks |
| **Total** | **100** | |

Score each dimension 0 (missing or incorrect), 1 (mentioned), 2 (partially explained), 3 (correct and justified), or 4 (detailed, measurable and handles edge cases). Weighted score = sum(score / 4 × weight). Record evidence and reviewer comments; do not assign a verified production score without implementation and tests.
