# CS-041 — Design Instagram

> **Content status:** Educational reference design. This case proposes an Instagram-like social platform and does not claim to describe Meta's private architecture. Capacity, latency, and provider figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 41 in Category C: Social Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-041 |
| System name | Instagram-like social media platform |
| Real-world reference | Instagram-like posts, stories, reels, profiles, discovery, and direct messaging |
| Category | Social Media |
| Category number | C |
| Case number | 41 |
| Difficulty | Intermediate |
| Short description | A globally distributed photo/video social platform combining social graph, media upload and processing, fan-out/hybrid feeds, stories, reels, engagement, messaging, discovery, notifications, moderation, and CDN delivery. |
| Primary users | Creators, followers, private/public account owners, advertisers, moderators, operators |
| Key concepts | Social graph, media pipeline, object storage/CDN, feed fan-out, hybrid ranking, stories, reels, search, DMs, notifications, moderation |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-05 |

### Scope and assumptions

- The system supports public/private profiles, follow approval, posts, stories, reels, likes, comments, saves, shares, mentions, hashtags, search, Explore, direct messages, notifications, and live video.
- Content media is served through CDN/object storage; application servers do not proxy durable media bytes.
- Feed generation combines candidate retrieval, ranking, deduplication, author privacy, and block/mute filters.
- Social graph and feed state are intentionally eventually consistent for ranking/recommendation, while authentication, relationship authorization, and media ownership remain policy-authoritative.
- Illustrative values are not Meta/Instagram benchmarks.

---

## 01 — Story

A creator uploads a photo. The client requests an upload grant, sends original bytes to object storage, and sends metadata to the post service. Workers validate/scan media, generate derivatives, extract metadata, update moderation state, and publish a post-created event.

Followers' feeds may be updated through fan-out on write for ordinary accounts, while celebrities and unpopular or inactive users use fan-out on read and hybrid retrieval. A feed service merges precomputed and ranked candidates, filters privacy/blocks, returns a page, and records analytics.

Stories remain a short-lived graph over an active story index. Reels use a separate ranking and video delivery pipeline. Likes/comments increment engagement and can trigger notifications. Direct messages use a separate chat pipeline. Search and Explore use indexes/recommendation services.

### Actors

1. **Mobile/web client:** Profile, upload, feed, story, reels, DMs, notifications.
2. **API Gateway/load balancer:** TLS, auth, routing, rate/quota.
3. **Identity/user service:** Account, profile, privacy, follow approval.
4. **Social graph service:** Following/followers/blocks/restrictions.
5. **Post/service:** Captions, hashtags, media references, lifecycle.
6. **Upload/media pipeline:** Validation, scan, resize/transcode, thumbnail.
7. **Object storage/CDN:** Durable media and edge delivery.
8. **Feed service:** Candidate merge/ranking/filter/pagination.
9. **Fan-out workers/queues:** Precompute timelines or process hybrid feed.
10. **Stories/reels:** Temporary media and short-video discovery.
11. **Engagement:** Likes/comments/saves/shares.
12. **Search/Explore/recommendation:** Indexing, ranking, recommendations.
13. **Messaging/notification:** Direct messages and push/in-app alerts.
14. **Moderation/observability:** Policy, review, abuse, metrics.

### Core journey

1. User authenticates and opens feed.
2. Feed service reads followed candidates and ranking data.
3. Client uploads photo/video directly to private object storage.
4. Media worker validates, scans, transforms, and publishes processed assets.
5. Post service atomically creates post metadata and outbox event.
6. Fan-out publishes post ID to eligible follower timelines or marks it eligible for read-side retrieval.
7. Feed service merges/paginates/ranks candidates and filters privacy/blocks.
8. Likes/comments update engagement state and trigger notifications.
9. Stories expire through TTL/lifecycle; reels enter separate discovery ranking.
10. Direct messages use durable chat delivery separate from feed.

### Problem boundaries

This case covers profile, social graph, posts/media, feed, stories/reels, engagement, messaging, search, moderation, and operations. It does not implement every ad system, private ranking model, or product-specific ML/infrastructure.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Register/authenticate/profile/follow/private account | Must |
| FR-02 | Upload carousel/photo/video and edit/delete posts | Must |
| FR-03 | Generate follower timeline and ranked feed | Must |
| FR-04 | Like/unlike/comment/reply/save/share | Must |
| FR-05 | Upload/view/expire stories | Must |
| FR-06 | Upload/play rank reels | Must |
| FR-07 | Search users/hashtags/posts and Explore | Must |
| FR-08 | Send direct/group messages/media | Should |
| FR-09 | Push/in-app notifications | Must |
| FR-10 | Follow approval/block/restrict/private account | Must |
| FR-11 | Report/moderate/hide restricted content | Must |
| FR-12 | Live streaming/status | Should |
| FR-13 | Cache/read recommendation candidates | Must |
| FR-14 | Auditing and abuse/rate controls | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Feed latency | Illustrative p95 < 500 ms warm; ranking-dependent |
| NFR-02 | Availability | 99.95% core read/write APIs |
| NFR-03 | Feed consistency | Eventual; privacy/authorization must be current |
| NFR-04 | Media durability | Selected object store replication/durability |
| NFR-05 | Scale | Billions of relationships and high read ratio |
| NFR-06 | CDN efficiency | Cache derivatives; origin offload |
| NFR-07 | Privacy | Private account/DM/block/restrict policies |
| NFR-08 | Security | Auth, media validation, malware/abuse controls |
| NFR-09 | Moderation | Async quarantine, review, appeals, audit |
| NFR-10 | Real-time | Chat/presence/notification latency independent of feed |

### Out of scope

Advertising auction, exact proprietary ranking, private vendor infrastructure, full creator analytics, or a complete live-transport service.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Monthly active users | 1 billion |
| Daily active users | 300 million |
| Peak concurrent | 50 million |
| Posts/day | 100 million |
| Images/day | 140 million |
| Videos/day | 20 million |
| Average image | 3 MiB original |
| Average video | 50 MiB |
| Feed reads/day | 10 billion |
| Likes/day | 10 billion |
| Comments/day | 1 billion |
| DMs/day | 500 million |
| Story views/day | 5 billion |
| Reel views/day | 10 billion |

Post/storage:

- Images: `140 million × 3 MiB ≈ 400 TiB/day` original before derivatives/retention/replicas.
- Videos: `20 million × 50 MiB ≈ 953 TiB/day` original, plus transcoded derivatives.
- Both content types require storage class/retention/lifecycle and CDN policy.

Read/write:

- `10 billion feed reads/day ≈ 115,741` reads/second average.
- A 10× peak assumption gives about `1.16 million` feed reads/second before cache multipliers.
- Feed and reels are read-heavy; likes/comments/DMs are write-heavy event streams.
- Social graph contains potentially billions of follow edges and must support user privacy/relationship lookup quickly.

### Sizing questions

- Public/private account ratio.
- Follower/interaction distribution.
- Feed page size and prefetch.
- Media derivative count/size.
- Reel ranking index size.
- Story TTL and replica retention.
- Search/Explore index freshness.

---

## 04 — Naive Architecture

### Simplest viable design

Store user, follow edges, posts, and comments in a relational database. On feed read, fetch all followed users and all recent posts.

**Components**
- Mobile/web client
- App server
- SQL database
- File server

**Flow**
1. User follows account.
2. Post is stored.
3. Feed reads all follows and recent posts.
4. Client receives chronological list.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

The design is understandable but becomes hot and expensive for celebrity fan-out, feed sorting, media, stories, ranking, and billions of edges.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Celebrity fan-out | Massive writes/queue | Read/hybrid fan-out and ranking |
| Feed scan at read | Latency/DB load | Precomputed timeline or candidate index |
| Social graph partition | Relationship bottleneck | Graph/social service and cache |
| Media full app proxy | Bandwidth/cost | Direct upload/CDN |
| Hot post | Engagement spikes | Counter cache/sharded aggregates |
| Story expiration | Index/storage leak | TTL/lifecycle and active story index |
| Private account leak | Unauthorized feed/share | Authorization on read and cache key |
| Recommendation bias/harm | User safety | Policy constraints, ranking/mitigation/audit |
| Comment spam | Abuse workload | Queue, moderation, rate limits |
| Search lag | Stale discovery | Near-real-time/index pipeline |
| DM fan-out | Chat scalability | Separate durable chat pipeline |
| Ranking inconsistency | Feed oscillation | Versioned ranking features/events |

---

## 06 — Architecture Evolution

### V1 — Post CRUD and SQL feed

SQL stores users, follows, posts, and comments. Feed query scans follows and posts.

### V2 — Media pipeline and CDN

Uploads go direct to private object storage; workers process images/videos and CDN serves derivatives.

### V3 — Social graph and read authorization

Social graph service stores followers/follows/blocks/private approval. Feed engine filters by current policy.

### V4 — Feed fan-out

Fan-out on write precomputes timelines for ordinary users. Fan-out on read or hybrid retrieval handles celebrities and inactive users.

### V5 — Stories/reels/search/recommendation

Separate short-lived story index, reel/video pipeline, search index, recommendation/ranking, and notification pipeline.

### V6 — Regional scale/moderation

Regional read/write, CDN, replicas, moderation queues, abuse services, DLQ, audit, and failover.

### Proposed evolved architecture

1. Client loads feed through CDN/API gateway.
2. Auth/social graph/feed services authorize and return ranked post IDs.
3. Media upload goes direct to object storage and outbox.
4. Workers transcode/scan/generate variants.
5. Post service publishes post event.
6. Fan-out stores timeline candidates or marks read-side candidates.
7. Feed ranker merges candidates and filters blocks/privacy/moderation.
8. Engagement service writes likes/comments/saves and updates counters.
9. Stories/reels use TTL/index and video-specific recommendation.
10. Search/Explore indexes text, hashtags, media metadata, and relevance features.
11. DM/notification services deliver separate real-time events.

### Feed fan-out models

**Fan-out on write**
- Creator post fan-out writes post ID to follower timelines.
- Fast reads and simple ranking cache.
- High cost for celebrity/large follower lists.

**Fan-out on read**
- Feed reads follower IDs and recent post IDs.
- Slower read and ranking merge.
- Efficient for celebrities and low-probability inactive followers.

**Hybrid**
- Precompute ordinary/followed timelines.
- Merge celebrity and recent candidate posts at read.
- Apply privacy/blocks/ranking/dedup.

### Stories

- Story media is a short-TTL post-like object.
- Active-story index stores `(viewer/follower, author, expiry)`.
- Views use append/count aggregation and privacy checks.
- Storage lifecycle expires original/derivatives according to policy.

### Reels

- Video service generates variants/adaptive manifest.
- Ranking candidates use interests/engagement/quality/safety features.
- CDN serves video chunks and thumbnails.
- Feedback events feed ranking while respecting privacy/moderation.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes API/feed/media control traffic |
| TBD | Client | Web/mobile feed/media/DM/UI |
| TBD | API Gateway | Auth, routing, rate, API policy |
| TBD | User/Auth | Profiles, login, privacy, device |
| TBD | Social Graph | Follow/blocks/private approval |
| TBD | Post Service | Post metadata/captions/hashtag lifecycle |
| TBD | Media Upload | Signed upload and media metadata |
| TBD | Media Workers | Scan/transcode/resize/thumbnail |
| TBD | Object Storage/CDN | Durable images/videos and edge |
| TBD | Feed Service | Candidate merge/rank/filter/paginate |
| TBD | Fan-out Queue/Worker | Timeline write/read/hybrid |
| TBD | Engagement | Likes/comments/saves/shares |
| TBD | Story Service | Temporary story index/views |
| TBD | Reels Service | Short video index/recommend/rank |
| TBD | Search/Explore | Index/discovery/trending |
| TBD | Recommendation | Candidate/ranker/features |
| TBD | DM/Notification | Chat, push, in-app |
| TBD | Moderation | Review, quarantine, enforcement |
| TBD | Monitoring/Audit | Metrics, abuse, privacy, failures |

### Interactions

- Client → CDN/API → auth/user/social graph/post/feed.
- Upload → object storage → media worker → post/CDN.
- Post outbox → fan-out/recommendation/search/notification.
- Engagement → counters/index/notification.
- Follow/story/reel → graph/timeline/search pipelines.
- DM → message store/queue/push.

---

## 08 — Data Flow

### Flow A: Upload and post

1. Client requests an upload grant.
2. Object storage receives original image/video.
3. Media worker validates, scans, resizes/transcodes.
4. Post service creates durable metadata and outbox event.
5. CDN variants become available after moderation policy.
6. Fan-out/search/recommendation/notification consume event.

### Flow B: Feed generation

1. Client requests a ranked feed page/cursor.
2. Feed service loads follow graph and privacy state.
3. Candidate source merges precomputed timeline and read-side candidates.
4. Ranker scores/filters blocks, mute, moderation, freshness, relevance.
5. Dedup/position policy yields a stable page.
6. Page returns post IDs; media URLs/CDN are resolved.

### Flow C: Engagement

1. User likes/comments/saves/shares.
2. Engagement service writes durable event and updates counter state.
3. Notification worker generates owner/follower notification.
4. Feed/ranking features consume approved engagement signals.
5. Private account/block state is rechecked before delivery.

### Flow D: Story

1. Creator uploads story media.
2. Story worker stores short-TTL object/index.
3. Followers query active story author index.
4. Client plays media from CDN.
5. View event is aggregated/privacy-filtered.
6. TTL/lifecycle removes expired story assets.

### Flow E: Reels

1. Creator uploads/reprocesses reel.
2. Moderation and quality checks complete.
3. Reel candidate enters index/ranking feature pipeline.
4. Explore/feed fetches ranked reels.
5. View/like/comment/share events update candidates.
6. CDN streams variants with adaptive playback.

### Flow F: Direct messages

1. Sender sends text/media in conversation.
2. DM service writes durable event and outbox.
3. Recipient delivery/push uses separate connection/queue.
4. Media uses direct storage/CDN policy.
5. Block/restrict settings affect delivery.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Object storage outage | Upload/download health | Retry, regional replica/CDN stale policy |
| Media worker failure | Queue/job lag | Retry, DLQ, quarantine |
| Post DB outage | Transaction errors | No unverified success; retry/outbox |
| Fan-out backlog | Queue age/lag | Scale workers, read-side fallback |
| Celebrity hot post | Counter/traffic spike | Sharded counters/cache/key partition |
| Graph outage | Social lookup health | Cached policy/bounded stale/fail closed |
| Feed cache stale | Version/page mismatch | Rebuild/ranking fallback |
| Private account policy stale | Authorization mismatch | Fail closed/read recheck |
| Search stale | Index lag | Degraded results/reindex |
| Story expiration delay | TTL/lifecycle | Hide by expiry timestamp in query |
| DM queue failure | Delivery backlog | Durable outbox/retry/DLQ |
| Moderation unavailable | Job health | Quarantine; do not publish unsafe content |

---

## 10 — Scaling

- Partition social graph by user, posts by author/time/id, feeds by viewer.
- Use Redis/CDN/distributed cache for hot profiles/posts/relationships.
- Scale feed reads with candidate/timeline caches and read-side fallback.
- Scale media uploads/processing independent of API/feed.
- Use Kafka-like event streams for fan-out, engagement, search, ranking, moderation.
- Shard counters and engagement aggregates.
- Use origin shields/CDN to reduce media egress.
- Scale reels/search/recommendation independently.
- Use region replication and failover with explicit privacy/ranking consistency.

Read-heavy feed, media delivery, reels, and search require separate capacity. A global platform also needs privacy policy, graph, and account state consistent across regions.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| Fan-out write | Fast feed read | Celebrity/inactive follower fan-out cost |
| Fan-out read | Cheap post fan-out | Slower/ranking merge |
| Hybrid | Balanced | Complexity/inconsistency |
| Chronological | Simple/predictable | Less relevance |
| Ranked | Relevance/engagement | ML/policy/bias/latency |
| CDN cache | Low latency/offload | Purge/expiration/private content |
| SQL social metadata | Integrity | Hot graph and scale |
| Graph DB/service | Relationship queries | Consistency/operational cost |
| Separate reel index | Specialized ranking | Duplicate pipeline |

### Required decision record

Record context, alternatives, selected architecture, consistency, privacy, cost, and revisit trigger.

---

## 12 — Cost

### Cost categories

API/edge, compute, feed ranking, graph storage, post DB, Redis, message/broker, media storage/egress/CDN, transcoding, search, recommendations, moderation, DM, notifications, replication, and observability.

### Estimation worksheet

Let:

- `P` = posts/day
- `I` = images/day
- `V` = videos/day
- `RS` = reel/feed views/day
- `CF` = cache hit ratio
- `R` = replicas/lifetime

`original_image_storage/day = I × average_image_size`

`video_storage/day = V × average_video_size × processed_variant_factor × R`

`cdn_egress/day = media_views × average_delivered_bytes × (1 - cache_hit_ratio?)`

Monthly cost is storage × retention + CDN egress + transcoding + compute + graph/feed/search + notifications.

Use provider pricing for exact storage/egress/egress tiers.

---

## 13 — Security

- Strong authentication, MFA/device/session, account recovery.
- Public/private account authorization at feed/story/profile/DM.
- Block/restrict/mute policy in feed and notification.
- Signed upload URLs scoped to object/key/type/size.
- Malware/hash/content validation for media.
- TLS, encryption at rest, least privilege storage/CDN.
- DM privacy and abuse controls.
- Search metadata and hashtag authorization.
- Rate limits for follows, posts, likes, comments, DMs, upload.
- Audit account, moderation, post/delete, privacy, and admin actions.
- Recommendations and moderation are monitored for bias and abuse.

---

## 14 — Observability

### Metrics

Feed read latency/RPS, cache hit/miss, candidate count, ranking latency, post publish, fan-out backlog, media upload/transcode, CDN hit/egress, story/reel views, engagement RPS, DM latency, notification success, search latency, moderation queue, graph latency, privacy denials, and abuse.

### Logs/traces

Propagate request/post/feed/ranking/DM IDs. Redact private content, DMs, tokens, precise location, and user-sensitive metadata. Trace upload, post, fan-out, feed, recommendation, and notification.

### Alerts

- Feed p95 latency and cache hit drop.
- Fan-out queue age.
- Media worker backlog/failed transcoding.
- CDN/origin outage/egress.
- Privacy/graph authorization failure.
- Moderation backlog or unsafe publish.
- DM/notification backlog.

---

## 15 — Simulation

### Learning objective

Demonstrate feed fan-out, media processing, story TTL, reel ranking, engagement counters, DMs, search, moderation, private account behavior, CDN hit, and hot-post load.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| daily_active_users | Daily active users | Slider | 300000000 | 1000 | 1000000000 |
| posts_per_day | Posts/day | Slider | 100000000 | 1 | 1000000000 |
| feed_reads_per_second | Feed reads/s | Slider | 115000 | 1 | 5000000 |
| followers_per_creator | Followers/creator | Slider | 100000 | 1 | 100000000 |
| fanout_mode | Fan-out mode | Select | hybrid | write / read / hybrid |
| image_uploads_per_day | Images/day | Slider | 140000000 | 1 | 1000000000 |
| video_uploads_per_day | Videos/day | Slider | 20000000 | 1 | 500000000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.95 | 0 | 1 |
| dm_per_day | DMs/day | Slider | 500000000 | 1 | 10000000000 |
| story_views_per_day | Story views/day | Slider | 5000000000 | 1 | 100000000000 |

### Required scenarios

1. Ordinary creator write fan-out.
2. Celebrity read/hybrid fan-out.
3. Private account follow/post authorization.
4. Image/video media pipeline/CDN.
5. Chronological versus ranked feed.
6. Story upload/expiry/view.
7. Reel ranking/upload/play.
8. Hot post likes/comments.
9. Search/Explore stale index.
10. DM and push backlog.
11. Moderation quarantine.
12. Region/cache/CDN failure.

### Acceptance checks

- Only authorized followers see private posts.
- Block/mute/restrict policy filters feed/DM/notification.
- Fan-out mode changes write/read/latency behavior.
- CDN hit and media variant output are measurable.
- Story is hidden after TTL.
- Reel/view feedback is not published to unsafe content.
- Moderation failure fails closed for publishing.

---

## 16 — Design Challenge

Design an Instagram-like platform for 300 million DAU, 100 million posts/day, 10 billion feed reads/day, 5 billion story views/day, and 10 billion reel views/day.

**Requirements**
- Profile/social graph/private account.
- Posts/media/CDN.
- Fan-out/hybrid feed/ranking.
- Stories/reels.
- Likes/comments/saves/DM/notifications.
- Search/Explore/moderation.
- Regional failover and observability.
- Transparent cost and privacy.

**Learner deliverables**
1. Requirements/capacity.
2. Architecture/data flows.
3. Social graph/fan-out.
4. Media pipeline/CDN.
5. Feed/ranking/search.
6. Story/reel/engagement.
7. DM/notification/moderation.
8. Database/cache/trade-offs.
9. Failure/recovery.
10. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | What is feed fan-out? | Precompute or retrieve/rank followed posts |
| Q02 | Beginner | Why upload media directly? | Remove app bandwidth and CDN origin load |
| Q03 | Intermediate | Fan-out write vs read? | Read latency versus celebrity write amplification |
| Q04 | Intermediate | How is a private post protected? | Graph/authorization checked on every read |
| Q05 | Intermediate | How are likes counted at scale? | Sharded counters/aggregates/events |
| Q06 | Intermediate | How do stories expire? | TTL/index/lifecycle plus query expiry |
| Q07 | Advanced | How does Explore ranking work? | Candidate, safety, feature, rank, diversity |
| Q08 | Advanced | How are reels delivered? | Object/CDN/adaptive variants/separate ranking |
| Q09 | Advanced | How are DMs kept separate? | Durable chat pipeline and privacy policy |
| Q10 | Advanced | How is moderation fail-safe? | Quarantine/feature disable/audit |
| Q11 | Advanced | How do media CDN hits help? | Origin offload and edge latency |
| Q12 | Advanced | How are hot posts handled? | Cache/counter partition/CDN/queue |
| Q13 | Advanced | How does feed stay fresh? | Hybrid candidate merge/feature stream |
| Q14 | Advanced | How are follow approval races handled? | Transaction graph state and current authorization |
| Q15 | Advanced | What consistency differs by subsystem? | Privacy/ownership strong; feed/search/ranking eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Users, posts, feed, media, stories/reels |
| Architecture/data flow | 15 | Client, API, graph, media, feed |
| Feed/social graph | 20 | Fan-out, privacy, ranking, hot posts |
| Media/CDN | 15 | Upload, transcode, storage, playback |
| Stories/reels/engagement | 15 | TTL, ranking, counters, DM |
| Search/moderation/security | 15 | Index, policy, quarantine, audit |
| Cost/observability/reliability | 10 | Metrics, cost, failover |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
