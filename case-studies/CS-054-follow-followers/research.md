# CS-054 — Design Follow/Followers System

> **Content status:** Educational reference design. This case proposes a scalable follow/follower relationship system and does not claim to describe a named social platform's private architecture. Capacity, latency, and storage figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 54 in Category C: Social Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-054 |
| System name | Follow/Followers System |
| Real-world reference | Instagram/X/LinkedIn-style followers and subscriptions are product examples, not asserted architectures |
| Category | Social Media |
| Category number | C |
| Case number | 54 |
| Difficulty | Intermediate |
| Short description | A scalable directional relationship system that creates and removes follows, manages private follow requests, returns follower/following/mutual lists, protects privacy and blocks, updates counts, and publishes relationship notifications. |
| Primary users | End users, private-account owners, content creators, moderators, operators |
| Key concepts | Directed edges, private follow requests, unique constraints, cursor pagination, counters, mutual sets, graph traversal, fan-out, privacy |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-09 |

### Scope and assumptions

- `A follows B` is a directed edge `A -> B`; following does not imply reciprocal friendship.
- Public accounts create an active edge immediately. Private accounts create a pending follow request.
- A user can have no duplicate active/pending edge for the same target, unless product policy explicitly supports restorable history.
- Blocks remove/disable relevant relationships and prevent future follow/request interactions.
- Relationship authorization and visible state are strongly checked; lists/counters/notifications may be eventually consistent.
- Counter, mutual, and recommendation caches are derived, not authoritative.

---

## 01 — Story

User A follows public User B. The client sends a follow request to the relationship service. The service checks authentication, A/B privacy, block state, account status, and existing edge. For a public B, it atomically creates an active `A -> B` relationship and updates follower/following count events.

For a private B, it creates a pending request rather than an active edge. B accepts or rejects the request. Acceptance atomically creates the active edge and resolves pending state. Rejection leaves no active relationship and returns a terminal request state.

The system caches relationship status/lists/counters, publishes relationship events to notifications/recommendations/feed systems, and invalidates affected caches. Followers/following lists use cursor pagination rather than unstable offsets.

### Actors

1. **Client:** Follow/unfollow/request/cancel/accept/reject/block/list UI.
2. **API Gateway/load balancer:** Auth, routing, rate, validation.
3. **Authentication/authorization:** Identity and policy.
4. **Follow relationship service:** Active relationship state and transitions.
5. **Follow request service:** Pending request lifecycle.
6. **Followers/following query:** Cursor lists and status.
7. **Mutual connection service:** Set intersection/common users.
8. **Block/privacy service:** Visibility and relationship invalidation.
9. **Counter service:** Follower/following counts and reconciliation.
10. **Notification service:** Follow/request acceptance events.
11. **Recommendation service:** Suggestions/discovery.
12. **Database/cache/broker:** Durable state, hot reads, events.

### Core user journey

1. A requests follow of B.
2. Service checks self-follow, block, privacy, existing edge/request.
3. Public B creates active edge; private B creates pending request.
4. State/counters/outbox update atomically or in an explicit reliable workflow.
5. Notification event is delivered/deduplicated.
6. A/B clients receive relationship status/list/count updates.
7. Block/unfollow/cancel/accept/reject changes state and derived counters.

### Problem boundaries

This case covers relationship state, private requests, block/privacy, lists, counters, mutuals, notifications, and recommendation/discovery hooks. It does not implement a complete social feed, DM, profile, or graph recommendation algorithm.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Follow and unfollow public accounts | Must |
| FR-02 | Create/cancel pending requests for private accounts | Must |
| FR-03 | Accept/reject follow requests | Must |
| FR-04 | Remove followers and prevent re-follow according to privacy/block policy | Must |
| FR-05 | Block/unblock users and remove/disable relevant relationships | Must |
| FR-06 | Retrieve followers/following lists with cursor pagination | Must |
| FR-07 | Check relationship status/mutual status | Must |
| FR-08 | Calculate follower/following counts | Must |
| FR-09 | Calculate mutual followers/common following | Should |
| FR-10 | Notify follow/request/accept/reject events | Should |
| FR-11 | Suggest accounts | Should |
| FR-12 | Prevent duplicate edge/request and self-follow | Must |
| FR-13 | Privacy controls and hidden lists | Must |
| FR-14 | Audit relationship changes | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Relationship mutation latency | Illustrative p95 < 100 ms normal |
| NFR-02 | List read latency | Illustrative p95 < 300 ms warm |
| NFR-03 | Availability | 99.95% relationship API |
| NFR-04 | Consistency | Strong edge/request state; eventual derived counters/lists |
| NFR-05 | Scale | Billions of directed edges |
| NFR-06 | Read/write | Often read-heavy; celebrity/unfollow hotness |
| NFR-07 | Privacy | No hidden relationship/blocks leak |
| NFR-08 | Fault tolerance | Outbox/retry/idempotent state |
| NFR-09 | Abuse | Rate-limit follow/unfollow/request/block |
| NFR-10 | Efficiency | Avoid full graph scan for ordinary list/status |

### Out of scope

Full social feed, recommendation ML, profile data implementation, private platform architecture, or two-way friendship semantics.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 1 billion |
| Daily active users | 300 million |
| Average follows/user | 500 |
| Directed relationship edges | 500 billion |
| Follow/unfollow writes/day | 5 billion |
| Peak relationship writes/s | 300,000 |
| List reads/day | 10 billion |
| Peak list/status reads/s | 5 million |
| Notification events/s | 50,000 peak |

Calculations:

- `500 billion` directed edges at 16–64 bytes/edge plus indexes may require many PB at scale; exact storage depends on SQL row/graph representation/replication.
- `5 billion / 86,400 ≈ 57,870` relationship writes/second average.
- A 5× peak assumption is ≈289,350 writes/second.
- `10 billion / 86,400 ≈ 115,741` list/status reads/second average.
- A 10× peak is ≈1.16 million reads/second before cache/read service multipliers.

This is a relationship graph and counter problem: writes create hot-follower and celebrity cases, while reads make lists/mutual/count cache important.

### Sizing questions

- Public/private ratio.
- Follower distribution (power-law).
- Mutual/fan-out query latency.
- List sort order and privacy.
- Counter/cache reconciliation.
- Region and graph partition.

---

## 04 — Naive Architecture

### Simplest viable design

One SQL table stores `(follower_id, following_id)`. The client queries it directly for lists and counts.

**Components**
- User API
- Follow table
- SQL count/list queries

**Flow**
1. Insert follow edge.
2. Query outgoing/incoming lists.
3. `COUNT(*)` counts followers/following.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

It is correct for a small graph but becomes slow for hot accounts, large list pagination, mutual intersections, counter updates, and private/blocked policy.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Duplicate edge/request | Wrong count/state | Unique constraints/idempotency |
| Self-follow | Invalid graph | Explicit validation |
| Hot celebrity | Lock/partition/list load | Sharded/cached counters and read model |
| Private approval race | Pending/active conflict | CAS/request state transition |
| Accept/reject simultaneous | Ambiguous result | Compare-and-set terminal state |
| Block race | Hidden forbidden edge | Transaction/policy invalidation |
| List offset drift | Missing/duplicate | Cursor `(sort_key, id)` |
| Count drift | Wrong counters | Event/reconcile/materialized state |
| Graph traversal | High DB fan-out | Cache/graph/materialized mutual |
| Cache stale | Wrong status/list | Version/invalidation/bounded stale |
| Unfollow notification duplicate | Noise | Event dedup |
| Deleted account | Orphan data | Tombstone/cleanup/policy |

---

## 06 — Architecture Evolution

### V1 — Relational edge table

SQL stores directed unique edges. Simple initial model.

### V2 — Request and privacy state

Separate pending/request tables/edges represent private-account behavior.

### V3 — Index/cache/list read model

Indexes both directions and cache/count/list pages.

### V4 — Counters and events

Counter service/outbox/reconciliation updates follower/following values and notifications.

### V5 — Mutual/recommendation

Precompute or on-demand set intersections and account suggestions.

### V6 — Sharding/graph evolution

Shard relationship partitions and add graph or distributed graph indexes for measured traversal needs.

### Proposed evolved architecture

1. Client calls follow/relationship/list API.
2. API gateway authenticates/rate-limits.
3. Relationship service checks privacy/blocks/existing state.
4. Public follow writes active edge/outbox; private follow writes pending request.
5. Request service atomically accepts/rejects/cancels.
6. Accepted request writes active edge and outbox.
7. Counter/list/cache services derive counts and pages.
8. Notification/recommendation consume events.
9. Mutual query uses cached sets/partitioned intersection or graph DB.

### Follow request states

`NONE → PENDING → ACCEPTED/REJECTED/CANCELLED`

Accept and reject use compare-and-set on `PENDING`. A second accept/reject returns the existing terminal state and never creates duplicate relationships.

Privacy change from public→private does not retroactively convert active edges unless product policy removes hidden visibility; active follow edges remain unless the target removes followers or product policy changes.

### Relationship models

**SQL directed edge**
- Unique `(follower_id, following_id)`.
- Index outgoing by follower and incoming by following.
- Simple initial choice.

**Graph DB**
- Useful for multi-hop traversal, mutual, recommendations.
- Replication/sync and write consistency are additional architecture.

**Hybrid**
- SQL authoritative edge/request/counter.
- Graph/cache read model for measured traversal/recommendation.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes relationship API and list traffic |
| TBD | Client | Follow/request/list/status UI |
| TBD | API Gateway | Auth/routing/rate |
| TBD | Authentication/Authorization | Identity/account/role policy |
| TBD | Follow Relationship | Active edge state |
| TBD | Follow Request | Pending accept/reject/cancel |
| TBD | Block/Privacy | Visibility/block/pending invalidation |
| TBD | Followers Query | Incoming list |
| TBD | Following Query | Outgoing list |
| TBD | Mutual Service | Set intersections/common connections |
| TBD | Counter Service | Follower/following/materialized counts |
| TBD | Notification | Follow/request/accept notification |
| TBD | Recommendation | Suggested accounts |
| TBD | Redis/Cache | State/list/count/mutual cache |
| TBD | Database/Graph | Authoritative edge/request and optional traversal |
| TBD | Broker | Relationship events |
| TBD | Monitoring/Audit | Metrics, privacy, failures |

---

## 08 — Data Flow

### Flow A: Public follow

1. A calls follow B.
2. API verifies A/B/block/self/existing state.
3. Relationship DB atomically inserts edge and event/outbox.
4. Counters are incremented or event-driven.
5. Cache invalidation/notification event occurs.
6. Relationship status returns `FOLLOWING`.

### Flow B: Private follow request

1. A calls follow private B.
2. Service checks existing PENDING/ACTIVE/blocks.
3. It inserts pending request.
4. Notification goes to B.
5. B accepts/rejects/cancel races use compare-and-set.
6. Accept creates active edge and terminal request.
7. Reject/cancel leaves no active edge.

### Flow C: Remove follower

1. B removes A.
2. Edge `A -> B` is deleted/disabled.
3. Counters and caches are updated.
4. A is not automatically notified unless product policy allows.
5. Audit event persists.

### Flow D: Block

1. B creates block against A.
2. Transaction removes relevant outbound/inbound relationship edges.
3. Pending requests are canceled/rejected.
4. Future follows/requests are denied.
5. List/status/cache invalidates B/A relevant views.
6. Unblock does not restore removed relationships automatically unless explicitly chosen.

### Flow E: Mutual/list

1. Query reads incoming/outgoing partition.
2. Cursor fetches bounded set.
3. Cache/authorization filters hidden/blocked users.
4. Mutual service intersects cached sets or graph traversal.
5. Response includes status and next cursor.

### REST examples

`POST /users/{userId}/follow`

Response public:

```json
{"relationship":"FOLLOWING","status":"ACTIVE","follower_count":1002}
```

Private:

```json
{"relationship":"REQUESTED","status":"PENDING","request_id":"req_01J"}
```

`POST /follow-requests/{requestId}/accept`

`GET /users/{userId}/followers?cursor=...&limit=20`

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Duplicate follow | Unique constraint/request state | Return existing state/no duplicate event |
| Concurrent accept/reject | CAS/version conflict | One terminal state wins |
| DB write fail | Commit error | No edge/request success; retry idempotently |
| Counter drift | Reconcile mismatch | Rebuild/count event correction |
| Cache stale | Version mismatch | TTL/invalidate/authoritative fallback |
| Notification fail | Delivery status | Retry/DLQ/group |
| Block race | Transaction/edge conflict | Final deny edge and invalidate |
| Privacy change | Account state version | Recheck visibility and cache |
| Deleted account | Account tombstone | Disable edges/list; cleanup |
| Outbox fail | Event backlog | Publisher retry |
| Mutual query timeout | Traversal latency | Cache/limit/async or return partial |

---

## 10 — Scaling

- Partition relationship DB by follower/outgoing and create reverse index for following/incoming.
- Cache counts and top follower/following pages.
- Shard counters for highly followed users.
- Precompute mutual only for hot/profile-query patterns.
- Use cursor pagination.
- Partition broker by actor/target.
- Scale list/mutual services independently.
- Use graph DB only for measured multi-hop traversal.
- Apply per-user and anti-abuse rate limits.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| SQL | Integrity/index/transaction | Hot graph/traversal |
| Graph DB | Multi-hop traversal | Sync/consistency/operations |
| Directed edge table | Simple directional model | Two indexes |
| Offset pagination | Simple | Drift/deep query |
| Cursor | Stable | Cursor key design |
| Direct counters | Correct but hot | Celebrity write contention |
| Cached counters | Fast | Drift/event lag |
| Sharded counters | Hot scale | Sum/reconcile |
| Precomputed mutual | Fast | Storage/invalidation |
| On-demand mutual | Fresh | Expensive |

### Required decision record

Document context, alternatives, selected design, privacy/consistency/cost consequences, revisit trigger.

---

## 12 — Cost

### Cost categories

Relationship DB/storage/indexes, counter/cache, graph traversal, API/gateway, broker/notifications, list read replicas, mutual precompute, recommendations, and observability.

### Estimation worksheet

Let:

- `U` = users
- `A` = average following/user
- `E` = directed edges
- `W` = relationship writes/s
- `Q` = list/status reads/s

`E = U × A`.

Storage includes edge rows, both indexes, pending requests, counters, cache, and replicas.

Cost grows fastest under celebrity follower distribution and mutual/intersection reads.

---

## 13 — Security

- Auth every follow/request/block/list policy.
- Prevent self-follow and duplicate edge.
- Validate private account/request ownership.
- Remove hidden/blocked relationships from list/status.
- Use CAS for accept/reject/cancel.
- Rate-limit follow/unfollow/request/block.
- Audit relationship/privac/administrative changes.
- Redact private relationship metadata.
- Notification preference and account deletion.

---

## 14 — Observability

### Metrics

Follow/unfollow/request RPS/latency, accept/reject/cancel, edge count, follower/following count drift, cache hit, list p95, mutual latency, block/privacy denials, notification success, broker lag, and duplicate state.

### Logs/traces

Propagate request/user/target/request/trace IDs. Redact private list data and notification content. Trace follow, request, block, count, cache, notification.

### Alerts

- Relationship DB p95/error.
- Counter drift.
- Request accept/reject race.
- Cache stale/privacy leak.
- Notification backlog.
- Hot account partition/latency.
- Block/removal inconsistency.

---

## 15 — Simulation

### Learning objective

Demonstrate public/private follow, duplicate/race, block/privacy, list pagination, mutual sets, counters, notifications, cache, and hot accounts.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| registered_users | Registered users | Slider | 1000000000 | 1000 | 10000000000 |
| follow_writes_per_second | Writes/s | Slider | 289000 | 1 | 5000000 |
| list_reads_per_second | List reads/s | Slider | 1160000 | 1 | 100000000 |
| average_follows_per_user | Follows/user | Slider | 500 | 0 | 100000 |
| private_account_share | Private account share | Slider | 0.20 | 0 | 1 |
| duplicate_request_probability | Duplicate probability | Slider | 0.05 | 0 | 1 |
| concurrent_accept_reject | Accept/reject concurrency | Slider | 100 | 1 | 100000 |
| cache_hit_ratio | Cache hit ratio | Slider | 0.95 | 0 | 1 |

### Required scenarios

1. Public follow/unfollow.
2. Private pending/accept/reject/cancel.
3. Accept vs reject race.
4. Block removes relationships.
5. Duplicate follow/request.
6. Cursor list pagination.
7. Counter drift.
8. Mutual followers.
9. Celebrity hot account.
10. Privacy/list cache stale.
11. Notification failure/retry.
12. Deleted account cleanup.

### Acceptance checks

- No duplicate active edge/request.
- Accept/reject has one terminal state.
- Self-follow is rejected.
- Block denies future edge/request.
- List cursor stable.
- Unblock does not restore relationships unless policy says.

---

## 16 — Design Challenge

Build a follow/follower system for 300 million DAU and billions of directed relationships.

**Requirements**
- Public/private follow lifecycle.
- Block/privacy/cancel/remove.
- Cursor lists and mutual.
- Counters and cache.
- Outbox/notification.
- Multi-region/failure/abuse.

**Learner deliverables**
1. Requirements/capacity.
2. Architecture/data flow.
3. Schema/unique constraints.
4. Request state machine.
5. List/counter/mutual.
6. Block/privacy.
7. Cache/broker/graph.
8. Failure/observability/cost.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Public vs private follow? | Immediate edge vs pending request |
| Q02 | Beginner | Why is relationship directional? | Follower/following separate direction |
| Q03 | Intermediate | How prevent duplicate follows? | Unique edge/request constraints |
| Q04 | Intermediate | How handle accept/reject race? | CAS terminal state |
| Q05 | Intermediate | Why cursor pagination? | Stable under inserts/deletes |
| Q06 | Intermediate | How are counts maintained? | Transaction/event/shard/reconcile |
| Q07 | Advanced | How are hot celebrities handled? | Partition/cache/sharded reads |
| Q08 | Advanced | SQL vs graph DB? | Initial SQL; graph only where traversal warrants |
| Q09 | Advanced | How are mutual followers computed? | Set/cache/graph on demand |
| Q10 | Advanced | How does block affect pending requests? | Remove/cancel future deny |
| Q11 | Advanced | Does unblock restore follow? | No unless explicit product policy |
| Q12 | Advanced | How are privacy caches correct? | Version/invalidation/current policy check |
| Q13 | Advanced | How are notification duplicates prevented? | Event/request/dedup key |
| Q14 | Advanced | How are counter drifts fixed? | Reconcile from authoritative edges |
| Q15 | Advanced | Strong vs eventual consistency? | State strong, list/count/mutual eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Users, edges, writes, reads |
| Architecture/data flow | 15 | API, graph, request, cache |
| Relationship correctness | 20 | Unique, self, CAS, block/privacy |
| Lists/counters/mutual | 20 | Cursor, cache, graph/set, reconcile |
| Notification/reliability | 10 | Outbox, retry, dedup |
| Privacy/security | 15 | Block, private, audit |
| Cost/observability | 10 | Metrics, partition, cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
