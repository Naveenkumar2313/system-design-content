# CS-123 — Design Lyft

> **Content status:** Educational reference design. This document proposes a generic ride-hailing service and does not claim to describe Lyft's private production architecture. All workloads, fares and costs are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 123 in Category G: Mobility, Maps & Logistics. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-123 |
| System name | Lyft |
| Real-world reference | Lyft (reference product only) |
| Category | Mobility, Maps & Logistics |
| Category number | G |
| Case number | 123 |
| Difficulty | Advanced (proposed) |
| Short description | Coordinate riders, drivers and trip records using real-time location and durable assignment |
| Primary users | Riders, drivers, support and operations teams |
| Key concepts | Geospatial index, dispatch, leases, state machines, streaming, consistency |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

Use fictional riders, drivers, coordinates and road networks. No real bookings, live tracking, payments or provider connections are required. The design covers on-demand single-party rides, not pooling, delivery, autonomous vehicles or driver onboarding. A routing adapter supplies synthetic travel times. Fare estimates are informational; payment settlement belongs to a separate service. Location is sensitive and must not be exposed to unrelated users.

## 01 — Story

A rider requests a trip from a pickup point to a destination. The platform estimates the route and fare, finds eligible available drivers, and sends a time-limited offer. A driver accepts; the platform records the assignment before notifying either party. The driver arrives, the trip begins and eventually ends. The final trip record is durable even if either device temporarily loses connectivity.

The central challenge is coordinating fast-changing observations with strongly consistent commitments. A map marker is an observation, not a promise that a driver is available. Two riders may see the same nearby driver, but only one active assignment may commit. The location stream can tolerate bounded staleness; the assignment authority cannot tolerate conflicting commitments.

Actors include a rider client, driver client, dispatch service, trip authority, routing adapter and support team. A rider should see a clear searching state rather than an invented assignment. A driver who reconnects should recover the committed trip from the authority instead of relying on a lost notification. Support must distinguish an expired offer from a canceled trip and a completed trip from a payment awaiting confirmation.

### Marketplace coordination emphasis

In this reference design, a fictional city has two pickup districts with different demand patterns. During a concert-like demand burst, district A has many waiting requests while district B has spare drivers. The marketplace coordinator observes aggregate demand, eligible supply and waiting age, but cannot assign a driver merely by changing a dashboard counter. It passes bounded dispatch work to the trip authority. The system uses fictional locations and does not direct real drivers or riders.

A request carries a pickup ETA range, an estimate version and a maximum search deadline. If the deadline expires without an assignment, the authority closes the search and publishes a clear outcome. The rider can initiate a new request with a new key; a delayed offer from the previous search cannot reopen it. A reconnecting client obtains the current state before displaying a new offer or assignment. This distinction between marketplace observations and commitments is the main learning objective that differentiates CS-123 from the general ride lifecycle in CS-121 and category policies in CS-122.

## 02 — Requirements

| ID | Functional requirement |
|---|---|
| FR1 | Accept a pickup and destination and return a versioned estimate. |
| FR2 | Create one ride request per rider idempotency key. |
| FR3 | Accept authenticated, sequenced driver location updates. |
| FR4 | Retrieve eligible nearby candidates using a spatial index and bounded marketplace queues. |
| FR5 | Generate expiring offers and atomically commit one assignment. |
| FR6 | Enforce valid trip lifecycle transitions. |
| FR7 | Support cancellation and release assignments consistently. |
| FR8 | Publish authorized trip status and location updates. |
| FR9 | Record final fare evidence and emit a completion event. |
| FR10 | Provide audited support lookup and recovery. |

| ID | Non-functional requirement (proposed target) |
|---|---|
| NFR1 | Ride creation p95 below 300 ms excluding external routing. |
| NFR2 | Candidate retrieval p95 below 150 ms under planned load. |
| NFR3 | Location projection lag p95 below 3 seconds under normal load. |
| NFR4 | Trip mutation availability target 99.95% monthly. |
| NFR5 | No conflicting active driver assignments. |
| NFR6 | No loss of acknowledged trip commits within a surviving quorum. |
| NFR7 | Restrict precise location access to authorized purposes. |
| NFR8 | Recover read projections from durable events and snapshots. |

Targets are design objectives, not measured guarantees. Matching time depends on supply and driver responses; it is not equivalent to API latency. Define separate service-level indicators for system latency and marketplace outcomes.

## 03 — Scale

Assume 2 million ride requests/day, 10 million trip status reads/day, and 200,000 simultaneously online drivers at peak. Each online driver reports one location every five seconds in the classroom model. Assume 8 million trip lifecycle events/day and a 5x peak multiplier for daily totals. The location peak is calculated directly from concurrent drivers rather than applying the multiplier again.

| Workload | Calculation | Peak |
|---|---|---:|
| Ride requests | ceil(2M / 86400 x 5) | 116/s |
| Status reads | ceil(10M / 86400 x 5) | 579/s |
| Location updates | 200000 / 5 | 40000/s |
| Lifecycle events | ceil(8M / 86400 x 5) | 463/s |
| Event attempts | ceil(463 x 1.1) | 510/s |

For location storage assume an average 50,000 online drivers throughout the day: 10,000 updates/s or 864 million/day. At 100 bytes per compact record this is 86.4 GB/day before overhead. Retaining one day at three replicas requires 259.2 GB; do not retain raw history indefinitely. A latest-position table with 200,000 records at 256 bytes is 51.2 MB raw, excluding indexes and replication. These are different datasets and must not be confused.

Trip records at 2 KB each require 4 GB/day, or 360 GB for 30 days with three replicas. Lifecycle events at 500 bytes require 4 GB/day and 84 GB for seven days at three replicas. At peak, location payload alone is 4 MB/s (32 Mbps); protocol overhead and fan-out add to that. With 20 location partitions at 3,000 updates/s each, nominal capacity is 60,000/s. Uneven geographic demand can exhaust a partition despite spare aggregate capacity.

## 04 — Naive Architecture

![V1](architecture.png)

A single application accepts location reports and ride requests, queries a relational database for nearby drivers, records trips and sends notifications. A database transaction can protect assignment uniqueness, making this a useful prototype. Start with a small fictional city and an indexed driver table. Use a routing stub and deterministic test fixtures rather than real devices.

A simple query over all drivers is easy to understand but becomes expensive as location writes compete with trip transactions. A crash after commit but before sending a notification leaves the rider unaware of the assignment. A crash before commit must not be reported as success. A local process timer cannot be the only record of an offer deadline because restarting the process would lose the timer.

## 05 — Problems

| Problem | Consequence | Required response |
|---|---|---|
| Frequent location writes | Contention with trip records | Separate observation pipeline |
| Stale candidate | Driver no longer available | Revalidate at commit |
| Concurrent acceptances | Double assignment | Atomic uniqueness constraint |
| Lost notification | Client sees stale state | Durable outbox and status recovery |
| Hot city cell | Queue delay | Partition and bound candidate search |
| Routing outage | Estimate unavailable | Explicit degraded state |
| Reordered GPS reports | Marker moves backward | Session and sequence validation |
| Regional split | Conflicting ownership | Quorum and fencing |

A cache lock alone cannot protect assignment correctness: its lease may expire while a process is paused. A durable authority must validate the operation and enforce uniqueness. Likewise, retrying a ride creation without an idempotency key can create two requests. A stale position should reduce candidate eligibility, not overwrite the trip's authoritative state.

## 06 — Architecture Evolution

### V2 — Replicated API

![V2](architecture-v2.png)

Place stateless API instances behind CMP-001. Keep trip writes on an authoritative database with synchronous quorum replication where supported. Store request idempotency and trip state in the same transaction. Read replicas can serve historical trips, but active assignment confirmation requires an authoritative read or a verified version. Replication improves availability; it does not remove the need for concurrency control.

### V3 — Event-driven location and dispatch

![V3](architecture-v3.png)

Separate high-volume location ingestion from trip commands. A broker distributes observations to spatial index workers. Each driver session has a monotonic sequence; an older report is ignored. Store server receipt time and client observation time separately. Reject implausible timestamps or mark them uncertain rather than trusting the device clock. Use short retention and bounded queues for replaceable observations.

Trip transitions emit outbox records in the same commit. A relay publishes them at least once. Consumers deduplicate by event ID and maintain aggregate versions. A gap triggers replay or an authoritative snapshot. Unlike location observations, trip completion events cannot be discarded to reduce backlog.

### V4 — Specialized ride-hailing architecture

![V4](architecture-evolved.png)

A dispatch coordinator queries the spatial index, filters stale or ineligible candidates, and obtains route estimates for a bounded shortlist. The index may use hierarchical cells or a spatial database. Search neighboring cells to avoid boundary errors. Straight-line distance is only a shortlist heuristic; road-network travel time is different.

An offer records ride ID, driver ID, expiry and version. In this reference design, one city authority owns both ride and driver assignment rows. On acceptance, a transaction locks the relevant rows in a deterministic order, verifies the offer is live and the ride and driver are eligible, then creates an assignment and outbox event. Unique active assignment constraints protect both rider request and driver. If another acceptance wins, return a conflict and refresh state. Never notify a successful assignment before commit.

The routing adapter has bounded timeouts and returns an explicit unavailable estimate if it cannot calculate a route. The fare service stores the estimate version and final calculation inputs. The notification service is a downstream consumer, not the trip authority. A trip completion can be committed even if a downstream payment service is unavailable; payment status remains separate.

### V5 — Regional ownership

![V5](architecture-global.png)

Assign each city to a single logical write authority backed by a quorum. A global directory maps city to owner and epoch. Clients may enter through any edge but mutations route to the owner. A failover requires a new fenced epoch accepted by the storage authority. An isolated former owner cannot commit writes. During loss of quorum, pause new assignments and show an explicit unavailable state. Existing clients may retain last known trip details with a stale indicator.

Cross-city trips retain their original authority until completion. Driver transfer between cities requires releasing the old active assignment and establishing ownership in the new city; do not silently create independent active records. A read-only regional replica is not a substitute for the write quorum.

## 07 — Components

| Component | Responsibility | Consistency |
|---|---|---|
| API gateway/load balancer | Authentication, routing, quotas | Stateless |
| Trip authority | Requests, offers, assignments, transitions | Transactional |
| Location intake | Validate driver session and sequence | Ordered per driver session |
| Spatial index | Candidate lookup | Bounded stale |
| Dispatch coordinator | Shortlist and offer orchestration | Revalidate at authority |
| Routing adapter | Synthetic route and ETA | Versioned estimate |
| Fare service | Estimate and final fare evidence | Versioned inputs |
| Outbox relay/broker | Durable event delivery | At least once |
| Projection/notification workers | Status views and authorized updates | Idempotent |
| Support audit | Authorized investigation | Append-only evidence |

### Logical schema

| Table | Key fields and constraints |
|---|---|
| ride | ride_id PK, rider_id, city_id, state, version, estimate_id |
| driver | driver_id PK, city_id, availability, version |
| offer | offer_id PK, ride_id, driver_id, expires_at, state, version |
| assignment | assignment_id PK, ride_id, driver_id, active; unique active ride and driver |
| location_latest | driver_id PK, session_id, sequence, observed_at, received_at, cell |
| estimate | estimate_id PK, route_version, pricing_version, expiry, amount_minor |
| idempotency | actor_id, key unique pair, request_hash, result_id |
| outbox | event_id PK, aggregate_id, version, payload, published_at |

The assignment table is authoritative; availability in the spatial index is advisory. A partial unique index can enforce active uniqueness in a relational database. Store monetary values in integer minor units with currency. A changed request body using the same idempotency key must return conflict, not silently reuse an unrelated result.

### API contracts

| Operation | Result |
|---|---|
| POST /estimates | Estimate ID, expiry, synthetic ETA and fare |
| POST /rides | Ride ID and searching state; idempotency key required |
| POST /locations | Accepted sequence or stale report indication |
| POST /offers/{id}/accept | Committed assignment or conflict/expired |
| POST /rides/{id}/transition | New version or conflict; expected version required |
| GET /rides/{id} | Authorized state and version |

These are logical classroom contracts, not actual Lyft endpoints. Authentication and object-level authorization apply to every request. A driver may only accept an offer addressed to that driver. A rider may only access their own ride. Support access is purpose-limited and audited.

### Marketplace queue and ETA evidence

Maintain a city-scoped queue of searching ride IDs, partitioned by pickup district. Each entry includes enqueue time, search deadline and ride version. Queue membership is a projection; the authoritative ride state decides whether work is still eligible. Use round-robin service across nonempty district queues with an age-based escalation policy so that one busy district does not indefinitely starve another. A worker that encounters an already assigned or canceled ride acknowledges the obsolete work without generating another offer. Queue age is a useful operational measure even when the total queue depth is low.

For a fictional dispatch round, assume 20 candidates per request and 116 requests/s. This bounds candidate evaluations to 2,320/s for one round per request. If at most five candidates receive routing estimates, the initial routing workload is at most 580/s. Repeated rounds require a separate capacity budget; at two rounds per request these bounds double. A straight-line shortlist may omit a better road-network candidate, so evaluate shortlist quality using synthetic ground truth. Store the estimate timestamp and routing version with the result. A missing route estimate is an unavailable value, not zero minutes.

A simple ETA interval can be illustrated with a predicted pickup time of six minutes and a synthetic uncertainty allowance of two minutes: display four to eight minutes. This is not a calibrated confidence interval. To evaluate calibration, measure the fraction of completed pickups that fall within their displayed interval and track the interval width. Do not claim that a wide interval is accurate merely because it covers most observations. Keep the estimate separate from actual arrival timestamps and preserve the original estimate for later evaluation.

## 08 — Data Flow

See [data-flow.md](data-flow.md) for sequence diagrams. The rider obtains an estimate and creates a request. The authority writes the ride and outbox atomically. Dispatch consumes the request, retrieves fresh candidates, and persists offers. Acceptance commits one assignment. Clients receive versioned updates and can recover via status lookup.

Trip states: SEARCHING -> ASSIGNED -> ARRIVED -> IN_PROGRESS -> COMPLETED. SEARCHING, ASSIGNED and ARRIVED may transition to CANCELED according to policy; an in-progress trip uses a separately audited termination workflow. SEARCHING may also transition to EXPIRED when its search deadline passes; acceptance validates that deadline in the same transaction as the offer expiry. Terminal states cannot be reopened by a late event. Driver availability is restored only when the active assignment is released in the authoritative transaction.

A location report uses session and sequence to update the latest-position projection. When a driver changes cells, remove the previous index entry and add the new one; temporary duplicates are harmless if candidate IDs are deduplicated and authority checks remain mandatory. A location event never creates a trip transition.

Example: two rides receive offers involving driver D. Both acceptance operations race. The first transaction commits an active assignment. The second observes the unique constraint or updated driver state and returns conflict. The second ride remains searching. If the first response is lost, replaying the same acceptance returns its original result. If cancellation races with acceptance, the authority serializes them: cancellation first prevents acceptance; acceptance first creates an assignment that the subsequent cancellation releases under policy.

## 09 — Failure Scenarios

| Failure | Recovery and invariant |
|---|---|
| Duplicate create | Same request hash returns original ride |
| Concurrent acceptance | At most one active assignment per driver |
| Expired offer | Authority rejects using server time |
| Lost acceptance response | Lookup original result; do not create another assignment |
| Out-of-order location | Ignore older session sequence |
| Stale spatial index | Revalidate availability and freshness |
| Broker outage | Outbox retains committed lifecycle events |
| Routing outage | Return unavailable estimate; avoid fabricated ETA |
| Quorum loss | Pause authoritative mutations |
| Client disconnect | Recover committed state by authorized read |

For lifecycle events, four workers at 200 attempts/s provide 800/s capacity. Peak attempts are 510/s, leaving 290/s spare. A 30-second complete outage creates 15,300 attempts of backlog. Ideal drain time after recovery is ceil(15300/290) = 53 seconds, assuming constant arrivals and no additional bottleneck. Location streams use a different policy: coalesce replaceable reports per driver and prioritize fresh observations. Do not replay every stale marker to a client after a long outage.

## 10 — Scaling

Partition location events by driver ID to preserve per-session order, and spatial indexes by city and cell. A single driver may move between cells, so index updates need explicit old-cell removal. Hot cells can be subdivided; query adjacent subdivisions and deduplicate results. Bound candidate count and routing requests to prevent fan-out explosions. Cache route estimates briefly with route version and freshness metadata.

Trip authority is partitioned by city, keeping competing assignments in one transactional domain. Very large cities may require a more sophisticated ownership model; splitting by arbitrary ride ID without coordinating driver ownership breaks the uniqueness invariant. Scale read projections independently and apply backpressure to noncritical analytics. Load tests should include airport-like hotspots, sudden reconnects and skewed driver distributions, not just uniform random traffic.

### District queue isolation

Suppose two fictional districts receive 80 and 36 new search jobs per second and a shared pool can process 140 jobs/s. Aggregate spare capacity is 24 jobs/s. A fixed equal split would give each district 70 jobs/s, creating a backlog of 10/s in the first district while leaving 34/s idle in the second. A work-conserving scheduler can lend unused capacity while maintaining a minimum share for both districts. These figures model search jobs, not lifecycle event attempts. They exclude repeated dispatch rounds, so the capacity target must be revisited when the retry rate changes.

Track oldest eligible search age per district and avoid using individual sensitive characteristics as dispatch priorities. If a district loses its routing dependency, isolate that dependency failure and report degraded estimates rather than letting its retry traffic consume the entire shared pool. A bounded search deadline limits the lifetime of obsolete work. The authority checks the deadline on acceptance as well as on offer creation, preventing a delayed worker from extending the search accidentally.

## 11 — Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| City-scoped authority | Simple assignment consistency | Hot-city capacity ceiling |
| Eventual spatial index | High write throughput | Stale candidates |
| Bounded candidate shortlist | Predictable routing cost | May miss a better candidate |
| Durable outbox | No commit/publish gap | Relay lag and duplicate handling |
| Quorum writes | Prevent split-brain commitments | Higher latency, reduced availability in partition |
| Short location retention | Privacy and storage savings | Less historical diagnostic detail |

The design favors correctness for assignment and lifecycle, freshness for location, and transparent degradation for estimates. A faster match is not necessarily a better match; measure pickup delay, cancellation and fairness rather than optimizing only request latency.

## 12 — Cost

Illustrative monthly cost, not a vendor quote. Use 730 hours/month and decimal GB.

| Item | Calculation | USD/month |
|---|---|---:|
| API replicas | 8 x 730 x 0.08 | 467.20 |
| Location workers | 20 x 730 x 0.10 | 1460.00 |
| Lifecycle workers | 4 x 730 x 0.10 | 292.00 |
| Authority database | 3 x 730 x 0.25 | 547.50 |
| Broker nodes | 3 x 730 x 0.15 | 328.50 |
| Trip storage | 360 x 0.10 | 36.00 |
| Location storage | 259.2 x 0.10 | 25.92 |
| Event storage | 84 x 0.10 | 8.40 |
| Total partial cost | sum | 3165.52 |

This excludes routing licenses, network egress, backups, spatial index compute, support, taxes and production compliance. The location pipeline dominates this simplified estimate. Reducing update frequency can lower cost but harms freshness; adaptive sampling should be evaluated with synthetic movement traces and privacy requirements.

## 13 — Security

Authenticate users and devices; enforce object-level authorization on rides, offers and location streams. Encrypt data in transit and at rest. Restrict precise location to active trip purposes and authorized operational investigation. Avoid exposing driver home locations or unrelated historical routes. Use coarse or redacted data for analytics. Apply retention limits and deletion workflows consistent with applicable obligations. Separate support roles from write authority; audit sensitive reads. Validate input size, coordinates, session ownership and sequence. Rate-limit abusive traffic and protect credentials. Use synthetic fixtures for classroom testing. Do not claim this design satisfies a particular jurisdiction's legal or safety requirements without review.

## 14 — Observability

Track request p95/p99, assignment conflict rate, offer expiry, candidate freshness, location lag, per-cell queue depth, outbox age, broker lag, transition failures and quorum health. Separate no-driver outcomes from system errors. Track ETA error against synthetic ground truth and compare distributions across regions. Alert on any duplicate active assignment as a correctness incident, not merely a latency issue. Correlate events using ride ID and trace ID; avoid logging precise coordinates or personal identifiers in general logs. A recovery drill should verify replay, version convergence and no duplicate assignments after failover.

For marketplace evaluation, report median and tail waiting times, search expiry rate and ETA absolute error per fictional district. Compare these with assignment conflicts and candidate freshness. A change that improves average waiting time while sharply worsening the oldest waiting requests requires investigation. Distinguish a shortage of eligible drivers from a queue processing bottleneck. The former may have low CPU utilization and high search expiry; the latter may have growing queue age even with eligible supply. Use aggregate metrics rather than storing precise routes in monitoring labels.

## 15 — Simulation

See [simulation-spec.md](simulation-spec.md). The classroom model uses fictional cells and deterministic events, no live map or booking service. Learners adjust location frequency, worker capacity, candidate freshness and outage duration. Visualize the location queue separately from the durable lifecycle queue. Display assignment uniqueness, stale candidate counts, and recovery time. A successful run must preserve invariants even when latency worsens. The specification is not a running implementation.

## 16 — Design Challenge

Design a fictional city with 200,000 online drivers and a concentrated pickup hotspot. Explain how to retrieve candidates without scanning all drivers, prevent two active assignments, and recover after a 30-second broker outage. Provide a state machine, partition strategy, latency budget and privacy policy. Then introduce a regional partition and explain why accepting new assignments without quorum is unsafe. Compare the cost and freshness effects of doubling location frequency. Evaluate correctness before optimizing throughput.

## 17 — AI Interview

1. Why is a location index not the assignment authority?
2. How do you prevent two rides from assigning the same driver?
3. What happens if an acceptance response is lost?
4. How do you handle expired offers and clock uncertainty?
5. Why search neighboring spatial cells?
6. How do you handle a driver moving between cells?
7. What is the difference between route ETA and straight-line distance?
8. How do you recover from out-of-order events?
9. Why use an outbox for trip events?
10. How do you handle a hot city partition?
11. What happens when the write quorum is lost?
12. How do you isolate district search queues and evaluate ETA quality without exposing precise locations?

## 18 — Architecture Score

| Criterion | Weight |
|---|---:|
| Requirements completeness | 10 |
| Scalability | 15 |
| Reliability | 15 |
| Latency and performance | 10 |
| Data design and consistency | 15 |
| Security | 10 |
| Cost efficiency | 10 |
| Trade-off justification | 10 |
| Observability and operations | 5 |
| Total | 100 |

Score each criterion 0 (missing or incorrect), 1 (mentioned), 2 (partially explained), 3 (correct and justified), or 4 (detailed, measurable and handles edge cases). Weighted score = sum(score / 4 x weight). Require evidence from the design and simulation; do not assign a perfect score automatically.
