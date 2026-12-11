# CS-049 — Design Threads-like Social Platform

> **Content status:** Educational reference design. This document proposes a text-centric social conversation platform inspired by Threads; it does not claim to describe Meta's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 49 in Category C: Social Media. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-049 |
| System name | Threads-like Social Platform |
| Real-world reference | Threads (product inspiration only) |
| Category | Social Media |
| Category number | C |
| Case number | 49 |
| Difficulty | Advanced (proposed) |
| Short description | Text-centric public conversations and personalized discovery |
| Primary users | Readers, authors, moderators |
| Key concepts | Conversation graph, hybrid fan-out, ranking, policy, outbox, federation |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-11 |

### Scope and assumptions

Support local accounts, follows, text posts with optional images, replies, quotes, reposts, likes, Following and discovery feeds, reporting and private profiles. Direct messages, advertisements and video streaming are excluded. Optional ActivityPub federation is isolated from the local availability objective. Ranking is a synthetic educational model, not a reconstruction of Threads. All sizes use decimal units. The local platform is the authority for local content; remote servers control their own copies.

## 01 — Story

A student posts a question about a programming project. A follower replies with a suggestion, another quotes the original with a different explanation, and a third follows the conversation. The reader sees a compact preview in discovery, opens the thread and loads more replies. A private account can participate only within its permitted audience. If the original author restricts replies, the next reply attempt must respect that change even if an earlier screen still displays the old setting.

The central product problem is not simply distributing individual posts. A conversation has a root, branches, references to other posts and a changing audience. A quote is a new post with a reference, whereas a repost is a distribution action. A reply has a parent and root; it cannot become an unrelated root merely because the parent is deleted. A tombstone can preserve the shape of a discussion without exposing removed text. Discovery can surface a useful reply with context rather than ranking every item as an isolated document.

A beginner should be able to follow three distinct paths: durable publication, asynchronous distribution and authorized reading. Publication succeeds when the canonical post and outbox commit. Feed insertion may happen later. A user who opens the post directly should not have to wait for every follower's feed to be updated. If the feed worker fails, the durable post remains available. This distinction drives the design.

## 02 — Requirements

| ID | Functional requirement | Priority |
|---|---|---|
| FR01 | Create profiles and follow or request access to private accounts | Must |
| FR02 | Publish, edit and delete text posts with optional media | Must |
| FR03 | Create replies with parent and root identifiers | Must |
| FR04 | Repost, quote and like with idempotent mutations | Must |
| FR05 | Read Following and personalized discovery feeds | Must |
| FR06 | Page conversation branches and display context | Must |
| FR07 | Enforce blocks, visibility and reply permissions | Must |
| FR08 | Report content and process moderation decisions | Must |
| FR09 | Search authorized public content and accounts | Should |
| FR10 | Exchange eligible public activities with remote servers | Optional |

| ID | Non-functional target (proposed) |
|---|---|
| NFR01 | 99.95% monthly availability for local feed reads |
| NFR02 | p95 local feed latency below 300 ms at healthy load |
| NFR03 | p95 post commit latency below 250 ms, excluding media upload |
| NFR04 | p95 ordinary fan-out freshness below 5 seconds |
| NFR05 | No duplicate logical like or repost for the same actor and target |
| NFR06 | Fail closed when current authorization cannot be established |
| NFR07 | Regional recovery target RTO 15 minutes, RPO 60 seconds for asynchronous replicas |
| NFR08 | Bounded pagination, queues and retry budgets |

These are design objectives, not measured results. Availability is measured as successful eligible requests divided by eligible requests. Invalid requests are excluded but dependency failures are counted. Feed freshness is measured from canonical commit to eligible candidate visibility, not from client clock time. Privacy checks take precedence over latency. A feed response with fewer items may be valid when some candidates are no longer accessible. The RPO target is not a guarantee of zero lost writes during regional catastrophe; synchronous cross-region durability would be required for that stronger guarantee.

## 03 — Scale

Assume 20 million daily active accounts, 200 million feed reads, 40 million conversation reads, 4 million root posts, 8 million replies, 2 million quote posts, 6 million repost actions and 40 million like mutations per day. Use a peak factor of five and 86,400 seconds/day. The 14 million authored objects include roots, replies and quotes; reposts and likes are separate actions. Avoid adding quotes twice to root counts.

| Operation | Daily volume | Average/s | Peak/s (ceiling) |
|---|---:|---:|---:|
| Feed reads | 200,000,000 | 2,314.81 | 11,575 |
| Conversation reads | 40,000,000 | 462.96 | 2,315 |
| Root posts | 4,000,000 | 46.30 | 232 |
| Replies | 8,000,000 | 92.59 | 463 |
| Quotes | 2,000,000 | 23.15 | 116 |
| Reposts | 6,000,000 | 69.44 | 348 |
| Likes | 40,000,000 | 462.96 | 2,315 |

Only root posts, quotes and reposts are eligible for ordinary follower fan-out in this model. Replies are discovered through conversation retrieval and ranking rather than pushed to every follower. Assume 80% of 12 million distribution actions use write-time fan-out and average 100 eligible recipients. This yields 960 million references/day, or 55,556 peak unique references/s after rounding up. The simulation uses 695 peak distribution actions/s (ceiling of 12 million × 5 / 86,400), so its rounded workload is 55,600 unique references/s. With 10% extra duplicate attempts, it processes 61,160 attempts/s. At 1,000 attempts/s per normalized worker, 80 workers offer 80,000 attempts/s and 18,840 spare capacity. These are logical operations, not measured machine throughput.

At 64 bytes per feed reference, daily materialized storage is 61.44 GB. Seven days with three replicas requires 1,290.24 GB. At 1 KB per authored object, metadata is 14 GB/day, or 15.33 TB for one year with three replicas. If 10% of authored objects include one 500 KB image including derivatives, media grows by 700 GB/day, or 511 TB/year with two copies. This excludes indexes, backups, vote records, graph edges and compression. A separate event retention budget is needed because a mutation log can exceed the canonical object count.

Assume 100 million image fetches/day at 200 KB transferred per fetch. Delivery is 20 TB/day and peak payload throughput is 9.26 Gbps. At a 95% byte cache hit ratio, origin delivery is 1 TB/day, excluding uploads and cache fill duplication. A cache hit ratio based on requests cannot substitute for byte hit ratio when image sizes differ. Capacity tests should use skewed account popularity, deep threads and bursty posting, not uniform synthetic traffic alone.

## 04 — Naive Architecture

![V1 — Single application](architecture.png)

A single application handles profile mutations, posts, likes, thread reads and feed generation against one relational database. Images reside on local disk. Following feed requests join the follower table with posts and sort by creation time. A thread request recursively retrieves replies. A transaction can insert a post and its parent reference, making the early implementation understandable and testable.

For a small community this design is useful: one database makes uniqueness constraints and foreign keys straightforward. The team can learn what queries users actually perform before introducing distributed systems. Add indexes on author and creation time, parent and creation time, and actor and target for likes. Bound every result set even in the first version. Do not load a full discussion tree into memory.

The limitation is that application availability, disk durability and database capacity are coupled. A popular author forces many readers to repeat the same joins. A large discussion may compete with post creation for connections. Adding a second application instance without moving local images produces inconsistent reads. The next version separates stateless request handling from persistent state.

## 05 — Problems

| Problem | Consequence | Design response |
|---|---|---|
| Repeated follower joins | Read amplification | Materialized candidate references and hybrid retrieval |
| Popular authors | Fan-out bursts | Read-time merge for high-cost authors |
| Viral reply branches | Hot partitions and slow traversal | Bounded child pages and cached public candidate IDs |
| Duplicate events | Inflated counters or repeated cards | Stable mutation IDs and unique projection keys |
| Stale visibility | Unauthorized content disclosure | Current-policy check before hydration |
| Ranking dependency outage | Discovery unavailable | Safe chronological fallback |
| Remote server outage | Local requests blocked | Independent federation queue |

A feed cache is not an authorization system. A private-profile change can invalidate thousands of candidate lists; waiting for every invalidation before denying access is unsafe. Store references in the cache and check policy at read time. For high-volume public content, a versioned policy cache can reduce repeated lookups, but only within an explicit freshness contract; uncertain private access must be denied.

Counters also create contention. Updating one post row for every like can serialize traffic for viral content. Keep the actor's canonical like state separately and project aggregate counts asynchronously. A displayed count can lag, but the actor should see their own acknowledged mutation. Do not promise exactly-once network delivery; design for at-least-once delivery with idempotent effects.

## 06 — Architecture Evolution

### V2 — Replicated API and storage

![V2 — Replicated API](architecture-v2.png)

Place stateless API replicas behind a load balancer. Move images to object storage and use a CDN for eligible public media. Add a cache for candidate IDs and read replicas for non-critical queries. The write primary remains authoritative for relationship changes and post mutations. Read-your-write requests can use a primary read or a minimum-version token; an arbitrary replica may lag. This stage improves request capacity but does not solve synchronous fan-out.

### V3 — Durable asynchronous distribution

![V3 — Event-driven distribution](architecture-v3.png)

Commit the post and outbox record in one local transaction. A relay publishes to a durable broker; consumers process events with stable IDs. Fan-out workers page through eligible followers and insert candidate references. Search and counter projections consume independently. A worker acknowledges only after durable effects. A crash after commit but before acknowledgment causes replay, not a second logical reference. Use a unique key (viewer_id, distribution_action_id) for feed insertion. Keep checkpoints for audience expansion so a million-recipient job does not need to restart from the beginning.

### V4 — Conversation-aware hybrid discovery

![V4 — Evolved architecture](architecture-evolved.png)

Separate canonical posts, graph and policy, thread queries, feed retrieval and ranking. The Following feed merges materialized references with recent posts from high-fan-out authors. Discovery retrieves eligible public candidates from interest and conversation indexes. Ranking operates on bounded candidate sets; the final hydration step checks current visibility and removal status. Conversation previews contain a root and selected reply, each independently authorized. If the root is inaccessible, do not reveal its text through a reply preview. Quotes render a reference only when the viewer can access the referenced object.

The federation adapter is optional and receives only explicitly eligible public activities after local commit. Remote delivery never participates in the local post transaction. Incoming activities are validated, deduplicated and subject to local moderation before entering discovery. This preserves local operation when remote peers are unavailable.

### V5 — Regional ownership

![V5 — Global architecture](architecture-global.png)

Route users to nearby gateways and direct canonical writes to the owning region of the relevant shard. Replicate canonical data and outbox state to a standby region. Read projections can be rebuilt from canonical state and retained events. A failover controller fences the old writer using an ownership epoch before promoting the standby. If the old region cannot be fenced, pause conflicting writes rather than permit split brain. Privacy-sensitive reads require current policy even during failover. Regional caches are disposable; authoritative visibility and deletion versions are not.

## 07 — Components

| Component | Responsibility | Component ID |
|---|---|---|
| Load balancer | Route healthy API requests | CMP-001 |
| Post service | Canonical content, version and outbox | TBD |
| Graph/policy service | Follows, blocks, audience and reply rules | TBD |
| Thread service | Root context and paginated child branches | TBD |
| Feed service | Merge push and pull candidate references | TBD |
| Ranker | Score bounded eligible candidate sets | TBD |
| Broker and relay | Durable asynchronous delivery | TBD |
| Fan-out workers | Paged distribution and deduplication | TBD |
| Search index | Derived public discovery candidates | TBD |
| Moderation service | Reports, decisions and audit trail | TBD |
| Media store/CDN | Image persistence and authorized delivery | TBD |
| Federation adapter | Optional remote activity exchange | TBD |

Canonical storage can be sharded relational or transactional key-value storage. Choose based on access patterns and transaction boundaries rather than a vendor name. The post shard owns post versions and its outbox. The graph shard owns relationship state; cross-shard reads are not automatically atomic. For a reply permission change racing with a new reply, the proposed strict path uses a conversation-owned reply policy version and conditional creation at that owner. Other visibility changes are enforced again on reads. Do not claim a cross-service transaction unless it is actually implemented.

| Entity | Key and important fields |
|---|---|
| Post | post_id; author_id, root_id, parent_id, quote_id, visibility, version, state, created_at |
| Child index | parent_id, created_at, post_id; paginated ordered references |
| Follow | follower_id, followee_id; pending/accepted, version |
| Block | actor_id, target_id; version |
| Reaction | actor_id, post_id, kind; active, version |
| Distribution | action_id; actor_id, post_id, state, version |
| Feed reference | viewer_id, action_id; post_id, created_at |
| Outbox | event_id; aggregate_id, version, type, payload |
| Remote mapping | remote object URI; local ID, origin, version metadata |

A root has no parent and points to itself as root. A reply inherits the root from its parent, validated by the service rather than trusted from the client. Quotes are independent authored objects. Deleting a quote does not delete the quoted original. A repost is a separate distribution action; undoing it removes that action's candidates, not the original post. These distinctions prevent accidental cascading deletion.

## 08 — Data Flow

Publication begins with an authenticated POST /posts and an idempotency key scoped to the actor and operation. The server validates text, media readiness, parent access and reply policy. Reusing a key with a different payload returns a conflict. The canonical transaction inserts the post, version and outbox event. The response contains the post ID and committed version. The relay publishes later; fan-out and search consumers are independent. A direct read can use the committed version before the feed projection catches up.

For Following, GET /feed?mode=following&cursor=... retrieves materialized IDs and bounded recent candidates from pull-mode authors. Merge using a deterministic creation-time and ID ordering, deduplicate by post ID for display while preserving action attribution, and check policy before returning content. Discovery uses a short-lived ranked candidate snapshot with an opaque cursor; it is not a permanent snapshot of authorization. Removed items are filtered even if they existed when the snapshot was created. A cursor is bound to viewer and query mode and expires; a client must restart when it is invalid.

For GET /threads/{root_id}, return a root and a bounded first page of direct replies. GET /posts/{id}/replies pages a branch with a stable sort key. The client expands branches on demand. A removed parent can appear as a content-free tombstone only when revealing its existence is permitted. Never return inaccessible parent text or media through descendants. Limit depth of expansion per response and total returned nodes. Avoid offset pagination because concurrent inserts shift offsets.

For PUT /posts/{id}/like, set desired state instead of toggling blindly. The reaction owner conditionally changes state and emits a versioned event only when the state changes. The counter projector applies each mutation once and ignores stale versions. The UI can show the actor's canonical state alongside a slightly stale aggregate. A reconciliation job compares projections with canonical state and corrects drift. DELETE /posts/{id} commits a tombstone and new version; read policy denies immediately at the authority, then projections and caches are cleaned asynchronously.

## 09 — Failure Scenarios

| Failure | Recovery and invariant |
|---|---|
| Broker unavailable | Outbox retains committed events; retry with bounded backoff |
| Worker crash after commit | Replay unique projection key; no duplicate effect |
| Ranker timeout | Return authorized chronological candidates |
| Policy unavailable | Exclude uncertain content; never bypass policy |
| Search index lag | Hydrate current versions; filter removed objects |
| Viral conversation | Limit branch pages, isolate thread read pool |
| Region outage | Fence old writer, promote standby, disclose lag |
| Remote peer unavailable | Independent retry queue; local posts remain available |

Suppose workers stop for 60 seconds at 61,160 attempts/s. A fluid approximation yields 3,669,600 queued attempts. With normal capacity restored and arrivals unchanged, spare capacity is 18,840/s, so recovery takes about 195 seconds after restoration. This ignores startup time, uneven partitions and retry overhead beyond the modeled duplicate fraction. The oldest job age is more useful than queue length alone because it directly reflects freshness. During an outage, avoid repeatedly retrying all jobs at once; use backoff, jitter and per-partition concurrency limits.

A poison event must not block an entire partition forever. After a bounded retry budget, quarantine it with event ID, schema version and error class, alert an operator, and preserve the ability to replay after correction. A privacy deletion event requires special monitoring because dropping it silently would leave stale projections; canonical denial remains the safety boundary while repair proceeds.

## 10 — Scaling

Partition posts by stable post ID and maintain author-time indexes. Partition feed references by viewer ID and time bucket to bound retention scans. Partition child indexes by parent ID and time bucket for very large branches; a merge cursor records progress across buckets. Avoid sharding solely by root ID because a viral discussion can concentrate all writes on one shard. Store root metadata separately from individual child rows.

Hybrid fan-out should use estimated cost rather than a fixed celebrity label. Compare follower count, active-reader fraction, recent posting frequency and pull-read cost. A high-follower author with rare posts may be cheaper to push than a smaller account posting constantly. Use hysteresis when switching modes. During migration, read both sources and deduplicate until the old projection window expires; otherwise users may miss posts during a mode change.

For discovery, retrieve a bounded pool from followed authors, topic indexes and recent conversation activity. Rank in batches and cap per-author and per-thread repetition. A simple teaching score can combine normalized relevance, freshness and conversation quality; the exact formula appears in the simulation. Do not optimize only for time spent. Include explicit user controls, diversity, safety eligibility and negative feedback. Feature computation is asynchronous; stale features may lower quality but must not bypass access control.

Scale federation independently with per-domain queues, retry limits and circuit breakers. A slow remote server must not monopolize workers. Remote deletion is best effort: local copies can be removed and delete activities sent, but the platform cannot guarantee deletion on independent servers. Keep local-only and private posts out of the federation export path. Regional scaling must preserve ownership epochs and deletion versions when restoring backups.

## 11 — Trade-offs

| Choice | Benefit | Cost or limitation |
|---|---|---|
| Push fan-out | Fast Following reads | Write amplification and storage |
| Pull fan-out | Avoids mass writes | More read-time merging |
| Hybrid | Adapts to skew | Migration and dedup complexity |
| Ranked snapshot cursor | Stable page ordering | Temporary state and stale relevance |
| Current-policy hydration | Prevents stale index disclosure | Extra dependency and latency |
| Async counters | Absorbs viral traffic | Temporary aggregate lag |
| Optional federation | Interoperability | Remote trust and deletion limitations |

Use strong consistency for canonical post state, actor reaction state and reply policy at its owner. Use eventual consistency for search, feed references and aggregate counts. A chronological feed is simpler and more explainable than discovery ranking, so expose it as a distinct mode rather than treating it only as an emergency fallback. A conversation tree preserves context but requires more complex pagination than a flat comment list. The proposed bounded branch model trades complete one-request retrieval for predictable latency.

## 12 — Cost

Use hypothetical monthly rates, not vendor quotes. The following steady-state estimate includes a year of retained authored metadata and media, seven days of feed references and 30 days of delivery. It excludes several major production expenses.

| Item | Calculation | Monthly USD |
|---|---|---:|
| Feed storage | 1,290.24 GB × $0.10 | 129.02 |
| Authored metadata | 15,330 GB × $0.10 | 1,533.00 |
| Media storage | 511,000 GB × $0.02 | 10,220.00 |
| CDN delivery | 600,000 GB × $0.02 | 12,000.00 |
| Normalized fan-out workers | 80 × $100 | 8,000.00 |
| API, broker, search budget | illustrative allocation | 8,000.00 |
| Total partial estimate | | 39,882.02 |

Do not interpret normalized workers as benchmarked instance sizes. Actual costs depend on compression, retention, regional egress, database IOPS, moderation, model inference, graph storage, backups, support and redundancy. The CDN estimate assumes delivery billing on all transferred bytes; origin transfer is not included separately. A useful sensitivity exercise is to double average media size: media storage and delivery costs approximately double if other assumptions remain unchanged. Reducing feed retention from seven to three days lowers reference storage but increases reconstruction needs for returning users.

## 13 — Security

Authenticate all mutations and authorize by actor, object and current relationship. A client-provided author ID cannot override the authenticated principal. Validate private follow acceptance and blocks in both feed and direct object reads. Enforce reply rules at creation, and separately enforce viewing permissions on existing replies. Sanitize text and links, restrict media types, scan uploads, and use short-lived scoped media grants for restricted images. Public CDN URLs must not be reused for private media. Revocation cannot retract bytes already downloaded; document that boundary.

Apply rate limits to posting, follows, reactions, search and reports. Use accessible reporting and appeal workflows, and separate moderator roles from ordinary accounts. Protect minors through age-appropriate defaults and privacy settings without exposing age or private profile information in ranking features. Keep audit records for administrative decisions and restrict access to them. Encrypt transport and stored data; rotate service credentials and avoid logging private post bodies or tokens.

Federation adds untrusted network inputs. Validate schemas, object sizes and sender identity using an explicitly selected interoperable authentication profile. Restrict outbound fetches to prevent access to internal addresses, apply redirect and timeout limits, and deduplicate remote activity IDs. Treat remote HTML as untrusted. Local moderation can reject remote content regardless of remote acceptance. Never assume a remote server will honor local deletion or audience rules.

## 14 — Observability

| Metric | Purpose |
|---|---|
| Feed p95 latency and error rate | Local read SLO |
| Post commit p95 | Canonical write health |
| Outbox oldest age | Relay health |
| Fan-out oldest age and throughput | Freshness and recovery |
| Duplicate suppression count | Replay behavior |
| Policy denial and timeout rate | Access control health |
| Thread page size and latency | Viral branch pressure |
| Ranking fallback rate | Discovery quality degradation |
| Projection reconciliation drift | Counter correctness |
| Federation queue age by domain | Remote delivery isolation |

Trace a publication through commit, outbox, broker and projection using an event ID. Avoid high-cardinality user IDs as metric labels; use sampled traces with controlled access instead. Define alerts on sustained SLO burn and oldest-job age, not a single transient spike. Run synthetic checks that create a test post, read it, change visibility and verify denial through feed, search and direct access. Record deletion propagation separately from immediate authorization denial. A dashboard should distinguish local availability from optional remote delivery success.

## 15 — Simulation

The deterministic learning model in simulation-spec.md uses one-second ticks and normalized worker capacity. Default 695 distribution actions/s × 80% push × 100 recipients = 55,600 unique jobs/s; 10% extra attempts yields 61,160 attempts/s. With 80 workers × 1,000 attempts/s, the queue is stable. Stop workers for 60 ticks to accumulate 3,669,600 attempts, then restore them and observe recovery after 195 ticks. The simulator is not a load benchmark and does not model real encoding, network or database latency.

Show separate panels for canonical posts, outbox, broker, fan-out queue, feed references, thread branches and policy checks. Learners should see a post become durable before its feed reference appears. A duplicate delivery must not create a second reference. A visibility change should remove a candidate from the rendered feed even when its cached ID remains. The federation toggle demonstrates that remote queue failure does not stop local publication. Use synthetic identities and content only.

## 16 — Design Challenge

A popular author starts a discussion with two million followers and receives a burst of replies. The ordinary fan-out queue is already at 70% capacity. Design a response that protects normal posts, keeps thread reads bounded and avoids exposing restricted replies. Compare write-time fan-out with pull-mode retrieval, specify a migration window and explain how deduplication works when both sources return the same post. Calculate recovery using the simulation's spare capacity rather than assuming unlimited workers.

A second constraint is that the author changes reply permissions while users are composing replies. Explain the conditional policy version at the conversation owner, the conflict response and the independent read-time authorization check. Finally, assume an optional remote server is offline: describe why local commit remains available and why remote deletion cannot be guaranteed. A successful answer includes data models, sequence diagrams, measurable targets and trade-offs rather than naming technologies alone.

## 17 — AI Interview

| Question | Expected reasoning |
|---|---|
| 1. Why separate roots, replies and quotes? | Different ownership, traversal and deletion semantics |
| 2. Why not push every reply to every follower? | Amplification and conversation-specific discovery |
| 3. How does hybrid fan-out handle popular authors? | Pull merge, cost threshold, migration dedup |
| 4. What happens after a worker commits then crashes? | At-least-once replay, unique projection key |
| 5. How is a private post protected from stale search? | Current authorization before hydration |
| 6. How do you paginate a deep thread? | Bounded child pages and stable cursors |
| 7. Why use desired-state likes? | Idempotent retries and conditional transitions |
| 8. What if ranking fails? | Authorized chronological fallback |
| 9. How do reply policy changes race with writes? | Owner version check and conflict handling |
| 10. What is the regional failover invariant? | Fenced single writer and explicit replication lag |
| 11. Can federation guarantee remote deletion? | No; independent servers control copies |
| 12. How long does the modeled outage take to drain? | Backlog divided by spare capacity, rounded up |

Follow-up evaluation should ask the learner to justify assumptions, identify the authority for each state and distinguish measured performance from proposed targets. Accept alternative architectures when they preserve the stated invariants.

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | User journeys and scope |
| Scalability | 15 | Hybrid fan-out, sharding and capacity |
| Reliability | 15 | Outbox, replay and regional recovery |
| Latency and performance | 10 | Bounded retrieval and SLOs |
| Data design and consistency | 15 | Canonical ownership and versioning |
| Security | 10 | Current policy and remote trust |
| Cost efficiency | 10 | Explicit partial cost model |
| Trade-off justification | 10 | Alternatives and decisions |
| Observability and operations | 5 | Metrics, alerts and reconciliation |
| **Total** | **100** | |

Score each dimension from 0 to 4: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(score / 4 × weight). A reviewer should attach evidence and comments. No measured architecture score is claimed.
