# CS-052 — Design a Like/Reaction System

> **Content status:** Educational reference design. This case proposes a social reaction system and does not claim to describe a named platform's private implementation. Capacity, latency, storage, and ranking figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 52 in Category C: Social Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-052 |
| System name | Like/Reaction System |
| Real-world reference | Instagram/Facebook/YouTube-style reaction counters are product examples, not asserted architectures |
| Category | Social Media |
| Category number | C |
| Case number | 52 |
| Difficulty | Intermediate |
| Short description | A scalable reaction platform that stores exactly one active reaction per user and content target, changes/removes reactions, aggregates total/by-type counts, avoids duplicate events, broadcasts realtime updates, and handles viral traffic. |
| Primary users | End users, content owners, moderators, operators, feed/search services |
| Key concepts | Idempotency, unique reaction state, sharded counters, event outbox, aggregation, cache, realtime fan-out, notifications, hot targets |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-09 |

### Scope and assumptions

- A user has at most one active reaction per `(target_type, target_id, user_id)`.
- Supported reactions are `LIKE`, `LOVE`, `HAHA`, `WOW`, `SAD`, `ANGRY`, or a tenant-configurable set.
- Reactions apply to posts, comments, messages, and other target types behind a generic target reference.
- User-specific reaction state is strongly consistent for the latest visible state.
- Total/by-type counters are eventually consistent and may lag briefly.
- Reaction events are immutable/auditable; notification and realtime effects are at-least-once.
- Illustrative figures are not vendor benchmarks.

---

## 01 — Story

A user taps a Like button on a viral post. The client sends a toggle or explicit add request with an idempotency key. The reaction API authenticates the user and target, validates target policy, and atomically updates a unique `(target, user, reaction)` state.

If the user has not reacted, an active LIKE row is created and counters increment. If the user changes from LIKE to LOVE, the transaction removes LIKE and adds LOVE atomically. If it is a duplicate retry, the API returns the same authoritative state and emits no duplicate effect.

The same state transition publishes an immutable reaction event. Counter workers update cached/durable aggregates and can use sharded counters for viral targets. Realtime gateways broadcast a normalized delta; notifications are deduplicated and preference-filtered. Cached count reads eventually converge, while a direct read of the user's own state is authoritative.

### Actors

1. **Client:** Toggle/change/remove reaction and display local optimistic state.
2. **API Gateway/load balancer:** TLS, auth, rate, routing.
3. **Reaction API:** Accepts idempotent add/change/remove/toggle/query operations.
4. **Reaction management service:** Applies authorization and state transition.
5. **Reaction database:** Stores unique user-target active state.
6. **Counter store:** Stores total/by-type/sharded aggregate state.
7. **Reaction event store/outbox:** Emits durable immutable state-change events.
8. **Aggregation workers:** Updates counters and derived query models.
9. **Realtime update service:** Broadcasts reaction deltas to connected clients.
10. **Notification service:** Groups/deduplicates reaction notifications.
11. **Abuse/analytics:** Detect abuse and measure engagement.

### Core user journey

1. User opens a reaction-enabled post.
2. Client fetches user's active reaction and aggregate counts.
3. User clicks LIKE or selects LOVE.
4. Client sends idempotent mutation with target/user/reaction/request ID.
5. API validates auth/target/privacy/abuse policy.
6. Database atomically compares current state and writes new state.
7. Exactly one state transition/outbox event is recorded.
8. Aggregation updates total/by-type counters and cache.
9. Realtime service broadcasts a compact delta.
10. Notification service creates/deduplicates owner notification.
11. Other clients apply delta or refresh aggregate.

### Problem boundaries

This case covers user-target reaction state, counts, duplicate/concurrent mutations, viral counter handling, realtime update, notifications, cache, eventing, and abuse. It does not design a feed, comment, message, or social graph implementation beyond target authorization and notifications.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Like/unlike/toggle reaction for supported target types | Must |
| FR-02 | Add/change/remove/replace one active reaction per user-target | Must |
| FR-03 | Prevent duplicate active reaction rows/events | Must |
| FR-04 | Retrieve own active reaction and aggregate counts | Must |
| FR-05 | Retrieve reaction type breakdown and top reacting users | Must |
| FR-06 | Support product-configurable reaction types | Must |
| FR-07 | Broadcast realtime reaction count/delta updates | Should |
| FR-08 | Notify content owner with grouping/deduplication | Should |
| FR-09 | Respect notification and privacy preferences | Must |
| FR-10 | Reject reaction for deleted/private/blocked targets | Must |
| FR-11 | Process retry, timeout, and duplicate requests idempotently | Must |
| FR-12 | Export reaction analytics and abuse signals | Should |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | User-state correctness | Strong at authoritative reaction DB |
| NFR-02 | Count correctness | Eventual after bounded aggregation lag |
| NFR-03 | Mutation latency | Illustrative p95 < 100 ms for normal targets |
| NFR-04 | Availability | 99.95% mutation/query APIs |
| NFR-05 | Write throughput | Horizontally scale hot/sharded targets |
| NFR-06 | Idempotency | Stable result and no duplicate event under retry |
| NFR-07 | Durability | Accepted state/event survives node failure per RPO |
| NFR-08 | Efficiency | Cache/aggregate avoids per-user count scans |
| NFR-09 | Viral content | Sharded counter and queue isolation |
| NFR-10 | Privacy/abuse | Authorization, rate, block/restrict controls |

### Out of scope

Social graph, feed ranking, exact private provider count behavior, analytics warehouse, recommendation engine, and long-term notification data product.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 1 billion |
| Daily active users | 300 million |
| Peak concurrent users | 50 million |
| Total content targets | 10 billion |
| Reactions created/day | 10 billion |
| Reaction changes/day | 1 billion |
| Reaction removals/day | 500 million |
| Peak write RPS | 500,000 |
| Peak aggregate/read RPS | 5 million |
| Average active reactions/target | 1,000 |
| Notification events/second | 100,000 peak |

Average reaction writes:

- `10 billion / 86,400 ≈ 115,741` adds/second.
- A 5× peak is about `578,705` write requests/second.
- 10 million? — [Calculate exactly by workload]

Read/write:

- Count reads can be 10× mutation RPS. A 5 million RPS peak requires Redis/cache and aggregated counters rather than scanning reaction rows.
- A 10 million-reaction post cannot use an atomic single database counter row because a hot row causes contention.
- Sharding a 1 million reaction update stream into 256–4096 counter shards distributes writes while read aggregation sums shards.
- Notification fan-out for high-volume targets must deduplicate/group and avoid one notification per repeated request.

### Storage

A reaction state row is roughly 64–128 bytes before indexes. 10 billion active reaction rows may require hundreds of GB to a few TB plus indexes/replication. The exact value depends on target/user IDs, reaction enum, timestamps, and database encoding.

Event storage, counters, cache, analytics, and notification state must be separately retained and costed.

### Sizing questions

- Active reaction state retention.
- Count accuracy lag and correction/reconciliation.
- Reaction type list and breakdown cardinality.
- Hot target threshold for shard activation.
- Notification grouping window.
- Event retention and replay.

---

## 04 — Naive Architecture

### Simplest viable design

A SQL table stores `(target_id, user_id, reaction_type)` and each API request increments/decrements a counter row.

**Components**
- Reaction API
- SQL database
- Direct counter update
- Count query

**Flow**
1. User likes target.
2. INSERT/UPDATE state.
3. UPDATE target counter.
4. Return count.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

It demonstrates strong state and count correctness for one target, but duplicate toggles, concurrent changes, deadlocks/hot counter rows, retries, and viral fan-out create failures and latency.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Duplicate like | Duplicate state/count | Unique `(target,user)` state and idempotency |
| Toggle race | Lost or wrong final reaction | Conditional/transactional state transition |
| One hot counter row | Lock/contention | Sharded counters |
| Type change undercount | Wrong breakdown | Atomic old/new shard delta |
| Remove and add out of order | Incorrect counts | Event sequence/version |
| Retry after timeout | Duplicate event/notify | Idempotency key/outbox |
| Cache stale | UI temporarily wrong | Eventual cache and own-state direct read |
| Viral notification | Notification storm | Group/deduplicate/coalesce |
| Target delete/privacy | Unauthorized/invalid reaction | Target authorization and tombstone |
| Count drift | Cached/actual mismatch | Reconciliation/compaction |
| Read query scans | DB overload | Cache/by-type counters |
| Hot key cache | Redis bottleneck | Counter shards/replicas |
| Invalid reaction type | State corruption | Enum/product allowlist |
| Abusive bot | Rate/cost/analysis pollution | Per-user/target rate and abuse |

---

## 06 — Architecture Evolution

### V1 — SQL state and counter

The database stores unique state and updates one counter row. Good for low traffic.

### V2 — Sharded counters

The target counter has a fixed shard set. Writes choose a shard deterministically or random; reads sum shards. Type change decrements/increments separate shard states.

### V3 — Outbox and event pipeline

The reaction state transition and outbox event are committed atomically. Workers aggregate counters/cache/notification/realtime.

### V4 — Cache and read model

Redis or distributed cache stores total/by-type/top-shard metadata. A user-specific key returns authoritative own state.

### V5 — Realtime and notifications

Events are compacted and broadcast to viewers. Notifications are grouped/deduplicated.

### V6 — Viral isolation and reconciliation

Hot targets get dedicated partition/counter pool. Scheduled reconciliation compares state and counters and repairs drift.

### Proposed evolved architecture

1. API/auth/target/abuse policy validates request.
2. State transaction reads current reaction for `(target,user)`.
3. Conditional state transition creates/changes/removes row.
4. Transaction writes exactly one outbox event.
5. Workers update sharded counters/cache/read model.
6. Realtime service sends compact delta.
7. Notification worker groups/deduplicates owner notification.
8. Analytics/monitoring consumes event stream.
9. Reconciler periodically repairs drift.

### Counter model

**Unsharded**
- 1 state row/1 counter row.
- Easy to sum and read.
- Hot lock.

**Sharded**
- Counter `C[target][type][shard]`.
- Add/change/remove delta uses shard.
- Read total = sum shards.
- Shard activation/random salt prevents hot row.

Example:

```text
reaction:total:post:123 = [4,8,7,6,...]
reaction:type:post:123:LOVE = [2,3,1,5,...]
```

A query reads 16–4096 shard values and sums. A batch/summary cache hides most reads.

### Count transition

Old `LIKE` to new `LOVE`:

1. `LIKE` shard decrement.
2. `LOVE` shard increment.
3. Total unchanged.
4. Event carries old/new type.

Remove LOVE:

1. LOVE shard decrement.
2. Total shard decrement.
3. Event carries removal.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes reaction API/realtime traffic |
| TBD | Client | Optimistic toggle/query/own state |
| TBD | API Gateway | Auth/routing/rate |
| TBD | Reaction API | Idempotent add/change/remove/query |
| TBD | Reaction Manager | Target policy/transaction/unique state |
| TBD | Reaction DB | Authoritative active user-target state |
| TBD | Counter Store | Sharded total/by-type state |
| TBD | Outbox/Event Store | Durable state-change event |
| TBD | Aggregator | Cache/read model/correction |
| TBD | Realtime Service | WebSocket/SSE/push delta |
| TBD | Notification Service | Group/dedup owner notification |
| TBD | Abuse/Analytics | Rate/anomaly/metrics |
| TBD | Cache | Own state/count/breakdown |
| TBD | Monitoring/Audit | Metrics, drift, retries |

### Interactions

- Client → API → reaction manager → DB/outbox.
- Outbox → broker → aggregator/counter/cache/realtime/notification.
- Query → cache/counter DB; own state → authoritative state database.
- Reconciler → DB/counter/read model.

---

## 08 — Data Flow

### Flow A: Add/change/remove

1. API receives idempotency key and target/user/reaction.
2. It loads target authorization/abuse policy.
3. Reaction DB transaction compares current state.
4. If unchanged, returns current state and no event.
5. If changed, writes new row/upsert and outbox event in same transaction.
6. Worker updates counters/cache/realtime/notification.

### Flow B: Like toggle

1. `toggle=true` or explicit add-with-LIKE.
2. If current LIKE, remove and emit remove.
3. If none, add LIKE and emit add.
4. If LOVE, toggle LOVE to remove or explicit LIKE replaces LOVE according to API semantics.

### Flow C: Query

1. Own-state query reads reaction DB/cache with bounded TTL.
2. Aggregate query reads cached counter model.
3. Type breakdown reads cached shards/count map.
4. Reacting-user list reads indexed state with privacy policy.

### Flow D: Realtime

1. Event contains target, old/new type, total delta/by-type delta, event sequence.
2. Realtime service normalizes into compact count update.
3. Client on page applies update or refreshes.
4. Late/out-of-order event is sequence/target-version checked.

### API examples

`PUT /v1/reactions`

```json
{
  "target_type": "POST",
  "target_id": "post_01J...",
  "reaction": "LOVE",
  "idempotency_key": "req_01J..."
}
```

Response:

```json
{"target_id":"post_01J...","reaction":"LOVE","count":12004,"user_reaction":"LOVE"}
```

`DELETE /v1/reactions/{target_type}/{target_id}` removes the user's reaction.

`GET /v1/reactions/{target_type}/{target_id}` returns own reaction, total, breakdown, and sample.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Retry timeout | Idempotency key lookup | Return original state/no duplicate event |
| DB transaction fail | Commit error | No state/event; client retry |
| Outbox publish fail | Event ledger backlog | Publisher retry; transaction remains source |
| Worker crash | Visibility timeout | Replay event; idempotent counter apply |
| Counter drift | Reconcile mismatch | Rebuild from reaction DB |
| Cache stale | Version/event lag | Bounded stale and refresh |
| Viral key hot | Latency/CPU | Shards/partition/replica |
| Realtime broker outage | Lag/health | Pull counts/reconnect replay |
| Notification duplicate | Delivery key | Dedupe/group key |
| Target deleted/private | Target policy/version | Remove future reactions/hidden list |
| Abuse spike | Rate/anomaly | Throttle/block/quarantine |
| Event out of order | Sequence mismatch | Apply conditional version or reconcile |

Retries must be bounded and idempotent. Notification delivery is at least once; UI count update is eventually consistent.

---

## 10 — Scaling

- Partition reaction state by `(target_type, target_id, user_id)` or target/user composite.
- Use unique constraints for `(target,user)`.
- Shard counters for hot target/type.
- Cache aggregate summary; cache per-user state with target-privacy TTL.
- Scale aggregators based on event lag.
- Use broker partition per target hash for hot target isolation.
- Reconcile counters from authoritative active-state rows.
- Apply per-user/per-target rate limits and anti-abuse.
- Archive events after retention and no longer active notification scope.

For viral posts, partition one target across counter shards and broker partitions, not one hot DB row.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| SQL unique state | Strong correctness | Scale and partition complexity |
| Distributed DB | Global/horizontal state | Transaction and latency |
| Unsharded counter | Simple exact sum | Hot row |
| Sharded counter | Viral scalability | Sum/lag/reconcile |
| Cache count | Fast reads | Stale and eviction |
| Event-driven aggregation | Independent scale | Lag and duplicate handling |
| Push delta | Low latency | Out-of-order and disconnect |
| Poll/refresh | Simple | Latency/load |

### Required decision record

Document context, alternatives, selected state/counter model, correctness, privacy, cost, and revisit trigger.

---

## 12 — Cost

### Cost categories

API/DB compute, state storage/replicas/indexes, counter/cache memory, broker events, realtime connections, notification, analytics, reconciliation, and observability.

### Estimation worksheet

Let:

- `R` = reaction transitions/day
- `H` = hot target share
- `S` = counter shards/target
- `Q` = count read RPS
- `StateBytes` = active reaction row storage

`write_events/day = R`

`shard_writes/day ≈ R × (1 + hot_extra_factor)`

`monthly_state_storage ≈ active_reactions × StateBytes × replicas`

`cache_memory ≈ hot_targets × (shard_count × bytes + summary_metadata)`

Cost exact provider data only after selecting DB, cache, broker, and notification.

---

## 13 — Security

- Authenticate user and target.
- Recheck private/blocked/restricted/target state policy.
- Unique reaction constraint prevents duplicate state.
- Idempotency key scoped to user/target/request payload.
- Rate-limit user, target, and device.
- Validate reaction enum and target type.
- Abuse detection for bots/burst/target manipulation.
- Protect notification preference and user privacy.
- Redact user IDs/content in routine logs.
- Audit moderation/deletion/reaction policy.

---

## 14 — Observability

### Metrics

Mutation RPS/latency, unique-state conflict, idempotent retry, outbox lag, counter drift, shard utilization, cache hit/latency, realtime delta lag, notification grouped/deduped, target hotness, abuse/rate, and DB latency.

### Logs/traces

Propagate request/target/user/event IDs. Redact private target/user content. Log old/new reaction state only if authorized and bounded. Trace mutation/outbox/aggregation/realtime/notification.

### Alerts

- State DB p95/lock/errors.
- Outbox lag.
- Counter drift.
- Shard hotness imbalance.
- Notification duplicate/rate.
- Cache stale.
- Viral traffic without partition scaling.

---

## 15 — Simulation

### Learning objective

Demonstrate duplicate prevention, concurrent type changes, sharded counters, outbox aggregation, cache, realtime updates, notifications, viral content, and drift reconciliation.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| reaction_writes_per_second | Reaction writes/s | Slider | 115000 | 1 | 5000000 |
| reaction_read_rps | Reaction reads/s | Slider | 1000000 | 1 | 50000000 |
| hot_target_share | Hot target share | Slider | 0.001 | 0 | 1 |
| counter_shards | Counter shards/target | Slider | 256 | 1 | 4096 |
| duplicate_retry_probability | Duplicate retry probability | Slider | 0.05 | 0 | 1 |
| concurrent_user_requests | Concurrent requests/target | Slider | 100 | 1 | 100000 |
| notification_group_window_ms | Notification grouping | Slider | 60000 | 100 | 3600000 |
| cache_hit_ratio | Cache hit ratio | Slider | 0.98 | 0 | 1 |
| drift_probability | Drift/reconciliation chance | Slider | 0 | 0 | 0.1 |

### Required scenarios

1. Add/duplicate/remove like.
2. Concurrent LIKE/LOVE/UNLIKE changes.
3. Hot post with 256–4096 shards.
4. Retry after timeout.
5. Worker/outbox crash.
6. Cache stale or eviction.
7. Realtime delta out of order.
8. Notification grouping/dedup.
9. Private/blocked target reaction.
10. Drift reconciliation.
11. Type-breakdown read.
12. Abuse spike/rate limiting.

### Acceptance checks

- Only one active reaction per user-target.
- Duplicate retry returns same state/no duplicate event.
- Concurrent type change ends in one final state.
- Shard sum matches authoritative state after reconciliation.
- Cache stale is bounded and own-state is direct.
- Notifications are grouped/deduplicated.

---

## 16 — Design Challenge

Build a scalable reaction system for billions of users and viral posts.

**Requirements**
- Unique active user-target state.
- Idempotent add/change/remove/toggle.
- Sharded counters/by-type/breakdown.
- Outbox/event/aggregation.
- Cache/realtime/notification.
- Viral target isolation and reconciliation.
- Privacy/abuse/failure.

**Learner deliverables**
1. Requirements/capacity.
2. Architecture/data flow.
3. State schema/unique constraints.
4. Counter design.
5. Event/outbox/reconciliation.
6. Cache/realtime/notification.
7. Security/observability.
8. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | How is duplicate like prevented? | Unique `(target,user)` and idempotency |
| Q02 | Beginner | What is a reaction state change? | Compare old/new and conditional transaction |
| Q03 | Intermediate | Why sharded counters? | Avoid hot counter lock |
| Q04 | Intermediate | How does LIKE→LOVE count? | Decrement old type, increment new, total unchanged |
| Q05 | Intermediate | Why an outbox? | Atomically couple state and event |
| Q06 | Intermediate | How is own reaction read? | Authoritative state DB |
| Q07 | Advanced | How is a retry after timeout handled? | Idempotency key/original result |
| Q08 | Advanced | How is counter drift repaired? | Reconcile against active state |
| Q09 | Advanced | How are realtime updates ordered? | Target sequence/version filter |
| Q10 | Advanced | How are notifications deduplicated? | Event/request/owner/window/group key |
| Q11 | Advanced | How are viral targets partitioned? | Shard counter and broker/worker |
| Q12 | Advanced | How does cache stale state handle UI? | Delta/version/bounded TTL/direct own state |
| Q13 | Advanced | How is private reaction privacy enforced? | Target/user authorization and count/sample policy |
| Q14 | Advanced | How are mixed old/new events handled? | Event sequence and conditional apply |
| Q15 | Advanced | What consistency is guaranteed? | Strong own state, eventual aggregate |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Users, targets, writes, reads |
| State correctness | 20 | Unique state, idempotency, transitions |
| Counter architecture | 20 | Shards, breakdown, reconciliation |
| Event/aggregation | 15 | Outbox, worker, cache, realtime |
| Viral/reliability | 15 | Hot target, partition, failure |
| Security/privacy | 10 | Auth, abuse, target policy |
| Observability/cost | 10 | Metrics, cost, alerts |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
