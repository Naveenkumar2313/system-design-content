# CS-053 — Design Comment System

> **Content status:** Educational reference design. This case proposes a scalable comment platform and does not claim to describe a named provider's private implementation. Capacity, latency, and ranking figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 53 in Category C: Social Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-053 |
| System name | Comment System |
| Real-world reference | Instagram, YouTube, Facebook, Reddit, and article/e-commerce comments are product examples, not asserted architectures |
| Category | Social Media |
| Category number | C |
| Case number | 53 |
| Difficulty | Intermediate |
| Short description | A scalable comment platform for creating, replying, sorting, liking, paginating, moderating, notifying, and broadcasting threaded discussions across posts, videos, articles, and products. |
| Primary users | Commenters, content owners, moderators, administrators, viewers |
| Key concepts | Threaded replies, adjacency/materialized/nested-set models, cursor pagination, counters, moderation, spam detection, realtime updates |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-09 |

### Scope and assumptions

- Comments attach to a typed content target and may have direct replies.
- Deep nested threads are rendered with bounded nesting/UI flattening policy.
- Comment text is untrusted user content and must pass authorization, size, mention, spam, and moderation policy.
- Read models are eventually consistent for sorting/count/realtime; comment ownership and state transitions have stronger authoritative checks.
- Soft deletion preserves thread identity and audit; hard deletion follows retention/legal policy.
- Illustrative values are teaching assumptions.

---

## 01 — Story

A user reads a video/article/post and submits a comment. The API authenticates and authorizes the action, validates comment length/target/parent, runs spam and moderation policy, and stores an immutable or versioned comment row.

The comment service assigns a stable ID and optionally updates a parent thread summary/counter. It publishes an event to notification/realtime/moderation pipelines. Other clients receive the new comment or refetch an affected page. Replies are associated with a parent and may be nested in the product UI, while storage/order remains bounded and queryable.

### Actors

1. **Web/mobile client:** Create/edit/delete/reply/like/comment, pagination, realtime.
2. **API Gateway/load balancer:** Auth, rate, routing.
3. **Authentication/authorization:** Identity, target/comment permissions.
4. **Comment service:** Validate, create/edit/delete, status.
5. **Thread/reply service:** Parent/child relationship, depth, sorting.
6. **Comment query service:** Cursor pagination and read models.
7. **Like/counter service:** Comment likes and comment counts.
8. **Moderation/spam:** Policy checks, review, hide/delete.
9. **Notification service:** Reply/mention/content-owner notifications.
10. **Realtime update:** WebSocket/SSE/broker broadcast.
11. **Database/cache/archive:** Durable comments, hot threads, retention.

### Core user journey

1. Client submits comment text and optional parent/mention metadata.
2. Gateway authenticates, rate-limits, and routes request.
3. Comment service validates target/permission/parent/length.
4. Moderation/spam processing may synchronously reject or asynchronously hold.
5. Comment row and idempotency/outbox event are stored.
6. Counters, thread summaries, search, and notification receive events.
7. Realtime service broadcasts to active viewers.
8. Client displays the comment with loading/pending/visible status.

### Problem boundaries

The case covers comment CRUD, thread models, counts/likes, sorting/pagination, spam/moderation, notifications, realtime, storage, reliability, and privacy. It does not implement a full social graph, recommendation feed, or moderation ML model.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Create/edit/soft-delete comments on content types | Must |
| FR-02 | Reply to comments and associate parent | Must |
| FR-03 | Retrieve nested or flattened thread pages | Must |
| FR-04 | Sort newest/oldest/relevant | Must |
| FR-05 | Paginate/infinite scroll with stable cursor | Must |
| FR-06 | Like/unlike comments and show own state | Must |
| FR-07 | Update/show comment counts | Must |
| FR-08 | Mention/reply notification | Must |
| FR-09 | Report inappropriate comments | Must |
| FR-10 | Content-owner/admin moderation/visibility | Must |
| FR-11 | Disable comments and hide/delete threads | Must |
| FR-12 | Realtime comment updates | Should |
| FR-13 | Prevent duplicate submissions | Must |
| FR-14 | Spam/abuse rate and content controls | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Availability | 99.95% comment write/read API |
| NFR-02 | Create latency | Illustrative p95 < 300 ms normal moderation |
| NFR-03 | Read latency | Illustrative p95 < 200 ms for first thread page |
| NFR-04 | Consistency | Strong ownership/status; eventual counts/realtime/ranking |
| NFR-05 | Durability | Accepted comment survives node failure |
| NFR-06 | Scalability | Partition by content/thread and scale query/worker layers |
| NFR-07 | Security | Authz, input limits, mention/privacy, moderation |
| NFR-08 | Fault tolerance | Outbox/retry/DLQ/idempotent state |
| NFR-09 | Storage | Efficient hot thread and archive/cold lifecycle |
| NFR-10 | Abuse | Spam/abuse limit and review |

### Out of scope

Full NLP moderation, social graph, global search, private provider architecture, and content-specific DRM.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Daily active users | 300 million |
| Comments created/day | 500 million |
| Peak comment writes/s | 20,000 |
| Average comment size | 300 bytes |
| Read/write ratio | 100:1 |
| Comment likes/day | 2 billion |
| Concurrent live threads | 10 million |
| Peak realtime viewers | 50 million |

Calculations:

- `500 million / 86,400 ≈ 5,787` comments/second average.
- A 5× peak assumption is about `28,935` writes/second; attachment/moderation can raise worker and queue load.
- 300 bytes × 500 million ≈ 139.7 GiB/day text before indexes/replicas/retention.
- 100:1 read/write means most capacity is retrieval/cache, not creation.
- A viral post with 10 million comments needs partitioning, cursor pages, counter cache, and thread summary caching.

### Sizing questions

- Nest depth and UI flatten limit.
- Comment retention and deletion.
- Realtime fan-out volume.
- Moderation latency/policy.
- Region and residency.
- Like breakdown and relevant sorting.

---

## 04 — Naive Architecture

### Simplest viable design

Store comments in one SQL table and recursively query children.

**Components**
- Comment API
- SQL table
- Recursive client/thread query

**Flow**
1. Insert comment.
2. Increment content counter.
3. Recursively fetch replies.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

The design is understandable but recursive DB queries, hot viral comments, deep threads, duplicate writes, and repeated count queries become slow and unsafe.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Recursive reply query | Deep latency/DB load | Read model/materialized summary/cursor |
| Unlimited nesting | UI/DB complexity | Bounded nesting/flattened replies |
| Duplicate submit | Duplicate comments | Idempotency key/message ID |
| Hot thread | DB/cache overload | Partition/thread summary/cache |
| Count drift | Wrong counts | Event/transaction and reconciliation |
| Delete parent | Orphan/confusing thread | Soft delete, tombstone, preserve reply |
| Offset pagination drift | Missing/duplicate comments | Cursor based on `(target, time/id)` |
| Relevance sorting | Expensive ranking | Precomputed score/read model |
| Spam burst | Abuse/storage | Rate/content/moderation |
| Realtime broadcast explosion | Broker/socket overload | Target-room partition/coalesce |
| Event publish failure | Missing notification/realtime | Outbox/retry |
| Moderation race | Hidden/visible leak | Authoritative status and cache invalidation |

---

## 06 — Architecture Evolution

### V1 — Single comments table

Stores each comment with `parent_comment_id`. It is easy to write but deep reads are expensive.

### V2 — Thread summary and cursor query

Store top-level and reply aggregates, hot thread summary, and cursor pages.

### V3 — Moderation and spam layer

Asynchronous/synchronous policy returns visible/pending/rejected state.

### V4 — Event-driven notifications/realtime

Outbox publishes comment/reply/mention events to broker.

### V5 — Cache, counters, and read models

Redis caches thread pages/count/like state and read replicas serve sorted pages.

### V6 — Sharding and archive

Partition by content/thread and archive old/deleted comments.

### Proposed evolved architecture

1. API validates auth/content/parent/permission/rate.
2. Comment service writes authoritative comment/outbox transaction.
3. Spam/moderation result determines visible/pending/rejected.
4. Counter/thread summary updates.
5. Broker sends notification/realtime/search/events.
6. Realtime gateway broadcasts to visible target room.
7. Query service returns top-level/reply cursor pages.
8. Deleted parent remains tombstone; replies remain in thread.

### Thread models

| Model | Strength | Limitation |
|---|---|---|
| Adjacency list | Simple insert/update | Recursive/large-depth retrieval |
| Materialized path | Fast subtree/order | Path rewrites/depth limits |
| Nested set | Range queries | Complex insert/delete |
| Parent-child only | Flexible and portable | Requires indexed retrieval and summarized read model |

For a general system, use `parent_comment_id` with materialized parent-thread/root depth fields and bounded UI depth. Use a read model for paginated top-level/replies.

### Database structure

Users, content, comments, comment_likes, comment_counts, reports, moderation.

Core comments fields:

- `comment_id`
- `content_id`
- `user_id`
- `root_comment_id`
- `parent_comment_id`
- `depth`
- `comment_text`
- `status`
- `is_deleted`
- `created_at`
- `updated_at`
- `sort_score`

Indexes:

- `(content_id, root_comment_id, created_at, comment_id)`
- `(parent_comment_id, created_at, comment_id)`
- `(content_id, status, sort_score)`
- `(user_id, created_at)`

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes API/realtime traffic |
| TBD | API Gateway | Auth/routing/rate/request validation |
| TBD | Comment Service | Create/edit/delete/status |
| TBD | Reply/Thread Service | Parent/root/depth/pages |
| TBD | Comment Query | Sorted/cursor read model |
| TBD | Comment Like Service | Like/count/own state |
| TBD | Counter Service | Content/thread/comment count |
| TBD | Moderation/Spam | Policy, report, queue |
| TBD | Notification | Reply/mention owner notifications |
| TBD | Realtime | WebSocket/SSE room broadcast |
| TBD | Comment DB | Authoritative comment data |
| TBD | Redis | Thread/count/like/page cache |
| TBD | Broker | Comment/events/realtime/moderation |
| TBD | Archive/Object Store | Cold/deleted/retention |
| TBD | Monitoring/Audit | Metrics, logs, traces |

---

## 08 — Data Flow

### Flow A: Comment creation

1. Client submits comment/parent/idempotency key.
2. Gateway authenticates/rate-limits.
3. Comment service validates target/parent/depth/text.
4. Spam/moderation synchronously rejects or sets pending.
5. Comment DB writes comment and outbox in one transaction.
6. Counter/thread summary updates.
7. Broker fan-out notification/realtime/search/moderation.
8. Realtime gateway broadcasts if visible.

### Flow B: Reply

1. Client identifies parent/root.
2. Service validates parent belongs to target.
3. It assigns depth according to policy.
4. Reply is stored and root/reply count updated.
5. Parent owner/replied/mentioned users are notified.

### Flow C: Edit/delete

1. Author/admin authorizes mutation.
2. Comment status/text/update is persisted.
3. Soft delete retains a tombstone and replies.
4. Realtime event replaces/withdraws visible comment.
5. Hard delete/archive follows retention policy.

### Flow D: Retrieval

1. Query receives target and cursor/sort.
2. Cache/page read model is checked.
3. DB fetches bounded top-level/reply page.
4. Visibility/moderation/like state is filtered.
5. Cursor and next page are returned.

### API examples

`POST /v1/comments`

```json
{
  "content_id":"post_01J...",
  "parent_comment_id":null,
  "text":"Great launch!",
  "idempotency_key":"req_01J..."
}
```

`GET /v1/comments?content_id=...&sort=NEWEST&cursor=...`

`POST /v1/comments/{commentId}/likes`

`DELETE /v1/comments/{commentId}`

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| DB write fail | Commit error | No accepted comment; retry idempotently |
| Outbox publish fail | Event backlog | Replay durable event |
| Duplicate submission | Idempotency key | Return original comment |
| Moderation unavailable | Health timeout | Pending/quarantine or reject per policy |
| Parent deleted | Parent status check | Tombstone/reply still visible |
| Counter drift | Reconcile mismatch | Rebuild target/thread count |
| Realtime broker outage | Lag/health | Pull refresh/reconnect |
| Notification fail | Delivery status | Retry/DLQ/group |
| Deep thread abuse | Depth/size limit | Flat/bounded UI |
| Cache stale | Version mismatch | Refresh/authoritative read |
| Hot thread | DB/cache latency | Partition/cache/read replica |
| Spam burst | Rate/moderation | Throttle/quarantine/ban |

---

## 10 — Scaling

- Partition comments by `content_id/root_comment_id`.
- Cache first thread pages/top-level/reply summary/count.
- Use cursor pagination.
- Batch counter updates and reconcile.
- Partition realtime rooms by content.
- Queue moderation/notifications separately.
- Shard SQL/NoSQL only after measured partition need.
- Archive cold/deleted comments.
- Limit nesting/UI depth but retain root/parent fields.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| Adjacency list | Simple | Recursive reads |
| Materialized path | Fast subtree | Path update/depth |
| Nested set | Range query | Complex writes |
| Parent/root fields | Flexible | Read model needed |
| Offset | Simple | Drift/deep cost |
| Cursor | Stable | Key set complexity |
| SQL | Integrity | Scale/partition |
| NoSQL | Scale | Query/index complexity |
| Sync moderation | Immediate reject | Latency |
| Async moderation | Low latency | Pending/hide policy |
| Soft delete | Preserve context/audit | Storage/tombstones |
| Hard delete | Cleanup | Relationship/audit risk |

---

## 12 — Cost

### Cost categories

API/DB, Redis/cache, broker, realtime sockets, moderation/spam, notifications, object/archive storage, search, analytics, replicas.

### Estimation worksheet

Let:

- `C` = comments/day
- `S` = average comment bytes
- `R` = read/write ratio
- `L` = replicas/archive lifetime

`comment_text_daily ≈ C × S`

`storage_month ≈ C × 30 × (text + indexes + metadata) × L`

`read_ops/day ≈ C × R`

`realtime_fanout/day ≈ visible_comment_events × viewers_per_thread`

Actual pricing depends on DB indexes, cache, broker, moderation, sockets, and retention.

---

## 13 — Security

- Authenticate comment create/edit/delete/like/report.
- Authorize target, parent, owner, and moderation role.
- Validate length, HTML/control chars, mention, URL/media policy.
- Prevent cross-target parent reference.
- Rate-limit per user/content/IP.
- Hide pending/reported/deleted from unauthorized viewers.
- Use soft deletion and audit.
- Redact private/unsafe content in logs.
- Secure report/moderation/admin APIs.

---

## 14 — Observability

### Metrics

Comment create/retrieve latency, RPS, failure, queue lag, notification success, cache hit, DB latency, realtime connections, spam detection, report/moderation backlog, thread depth, and duplicate submissions.

### Logs/traces

Propagate request/comment/content/parent/trace IDs. Redact comment text/mentions/private data. Trace validation/moderation/persistence/outbox/realtime/notification.

### Alerts

- Comment API p95/failure.
- Queue/outbox lag.
- Counter drift.
- Cache hit drop.
- Spam/moderation backlog.
- Realtime room/socket failure.
- Deep thread abuse.

---

## 15 — Simulation

### Learning objective

Demonstrate comment creation, reply thread, duplicate submission, sorting/pagination, likes/counters, moderation, realtime, notification, hot threads, and deleted parent.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| comments_per_second | Comments/s | Slider | 5787 | 1 | 100000 |
| read_per_write_ratio | Read/write ratio | Slider | 100 | 1 | 10000 |
| nested_depth_limit | Nest depth limit | Slider | 5 | 1 | 50 |
| thread_hot_share | Hot thread share | Slider | 0.01 | 0 | 1 |
| duplicate_probability | Duplicate probability | Slider | 0.05 | 0 | 1 |
| moderation_hold_probability | Moderation hold | Slider | 0.01 | 0 | 1 |
| realtime_viewers_per_thread | Realtime viewers | Slider | 1000 | 1 | 1000000 |
| cursor_page_size | Cursor page size | Slider | 20 | 5 | 100 |

### Required scenarios

1. Create top-level/reply comment.
2. Duplicate submission retry.
3. Spam/moderation reject/pending.
4. Parent delete with replies.
5. Cursor pagination.
6. Hot thread cache.
7. Comment like/counter drift.
8. Mention/reply notification.
9. Realtime broker outage.
10. Deep nesting flatten.
11. Edit/delete visibility.
12. Outbox publish failure.

### Acceptance checks

- One idempotent submission creates one comment.
- Reply references an existing same-target parent.
- Deleted parent remains a tombstone.
- Cursor page stable/no duplicate.
- Realtime/moderation are independent.

---

## 16 — Design Challenge

Build a comment platform for Instagram/YouTube-style content with nested replies, likes, counters, pagination, notifications, realtime, moderation, and hot threads.

**Requirements**
- Comment CRUD/reply/like/report.
- Parent/root/depth model.
- Sort/cursor pagination.
- Outbox/realtime/notification.
- Counter/cache/DR.
- Spam/moderation/visibility.
- Scale/observability/security.

**Learner deliverables**
1. Requirements/capacity.
2. Architecture/sequence.
3. Thread model comparison.
4. Database/schema/index.
5. Cursor/pagination/sort.
6. Counter/moderation/realtime.
7. Failure/observability/cost.
8. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | How is a reply stored? | parent/root/depth |
| Q02 | Beginner | What is soft deletion? | Status/tombstone preserves context |
| Q03 | Intermediate | Compare thread models. | Adjacent/path/nested/parent-read model |
| Q04 | Intermediate | Why cursor pagination? | Stable under insert/delete |
| Q05 | Intermediate | How are duplicate comments prevented? | Idempotency key/message ID |
| Q06 | Intermediate | How are counts updated? | Transaction/event/reconcile |
| Q07 | Advanced | How are hot threads scaled? | Partition/cache/read model |
| Q08 | Advanced | How does moderation stay consistent? | Authoritative status/cache invalidation |
| Q09 | Advanced | How are replies delivered realtime? | Room event/broker |
| Q10 | Advanced | How are notifications deduplicated? | Event/request/window keys |
| Q11 | Advanced | How are deep replies displayed? | Bounded nesting/flatten |
| Q12 | Advanced | How are deleted parents handled? | Tombstone + preserved children |
| Q13 | Advanced | How are comments sorted? | Score/time index/read model |
| Q14 | Advanced | How is an event publish failure recovered? | Outbox retry |
| Q15 | Advanced | Strong vs eventual consistency? | State strong, count/realtime eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Writes, reads, threads |
| Architecture/data flow | 15 | API, DB, broker, realtime |
| Thread model/query | 20 | Parent/root/depth/cursor |
| Moderation/security | 15 | Spam, visibility, auth |
| Reliability/counters | 15 | Outbox, idempotency, drift |
| Realtime/notifications | 10 | Room, mention, delivery |
| Scaling/observability/cost | 15 | Partition, cache, metrics |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
