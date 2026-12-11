# CS-065 — Design TikTok Video Platform

> **Content status:** Educational reference design. This case proposes a TikTok-like short-video platform and does not claim to describe TikTok or ByteDance proprietary infrastructure.
>
> **Source alignment:** The catalogue identifies this as Case 65 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-065 |
| System name | TikTok-like short-video platform |
| Real-world reference | TikTok, Instagram Reels, YouTube Shorts are illustrative comparisons |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 65 |
| Difficulty | Intermediate |
| Short description | A vertical short-video platform combining upload/transcode/CDN, infinite personalized feed, social engagement, sound/hashtag search, moderation, live, and creator analytics. |
| Primary users | Viewers, creators, advertisers, moderators, operators |
| Key concepts | Short video, vertical ABR, preload, CDN, recommendation, For You feed, engagement, sound/hashtag, moderation |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

- Vertically oriented short videos are delivered in a full-screen infinite feed.
- Upload ingest separates source storage from transcoded renditions and metadata.
- Playback uses HLS/DASH-style manifests and adaptive bitrate segments delivered through CDN.
- Recommendation combines retrieval, ranking, safety, policy, and freshness.
- Social interactions generate durable event streams for ranking and analytics.
- Search covers captions, hashtags, sounds, and creator profiles.
- All scale numbers and latency targets are illustrative.

---

## 01 — Story

A creator selects a short vertical video, optional sound, filters, captions, and a hashtag, then uploads it. The platform authenticates the creator and starts an upload session. The source object is stored durably while transcoding produces resolutions and bitrates, thumbnails are extracted, and moderation, rights, and metadata checks begin.

After publication checks succeed, the catalog stores searchable metadata and makes the media available through origin/CDN. The video can appear in following feeds and recommendation candidates immediately or after a staged safety review.

A viewer opens the app. The API/feed service retrieves a personalized page and ranks candidates for the current country, account, age, privacy setting, session context, and policy state. The client preloads the next several videos. Swipe-up requests another page or uses locally buffered candidates. Video startup and smoothness remain critical because the player occupies the whole screen.

Likes, shares, comments, follows, watch completion, rewatches, pauses, and skips become events. Ranking can use immediate session feedback for the next candidates while slower features are updated from batch and streaming pipelines.

Discovery includes hashtags, sounds, creator pages, search, comments, trends, and live content. Moderation can remove or restrict videos while preserving evidence and appeal workflows. Creator analytics summarize views, watch time, follows, shares, and revenue.

### Actors

1. **Viewer:** Swipe, watch, preload, search, interact.
2. **Creator:** Upload, edit, publish, reuse sound, review analytics.
3. **Mobile/web client:** Auth, paging, cache, metrics, ABR.
4. **API gateway/load balancer:** Authentication, routing, quotas, traffic management.
5. **Upload service:** Session, source integrity, resumability, idempotency.
6. **Transcode pipeline:** Renditions, thumbnails, captions, segment packaging.
7. **Catalog/search:** Metadata, hashtags, captions, sounds, creator index.
8. **Recommendation service:** Candidate retrieval, ranking, policy/safety filtering.
9. **Engagement service:** Like, comment, share, save, follow.
10. **CDN/origin:** Segment/manifest/image delivery.
11. **Moderation/rights service:** Safety, age, copyright, claim, appeal.
12. **Live service:** Optional live ingest/chat/delivery.
13. **Analytics/ad service:** Events, creator metrics, campaign reporting.

### Core journey

1. Creator authenticates and creates an upload.
2. Client uploads source to signed storage through direct or multipart transfer.
3. Transcode creates ABR renditions and metadata.
4. Safety/rights checks complete.
5. Catalog publishes video/creator/hashtag/sound relationships.
6. Viewer requests feed; gateway routes to feed service.
7. Candidate retrieval and ranking generate an ordered ID page.
8. Client fetches manifest/segments from CDN and preloads a bounded lookahead.
9. Playback and interactions emit deduplicated events.
10. Streaming/batch updates refine ranking and analytics.

### Problem boundaries

This case covers short-video upload, transcoding, catalog/search, personalized feed, vertical CDN playback, engagement, sounds/hashtags, moderation/rights, live, monetization, and analytics. It does not claim the exact proprietary stack or ranking model used by any real platform.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Resumable short-video upload with edit metadata | Must |
| FR-02 | Transcode vertical video and generate thumbnails/captions | Must |
| FR-03 | Adaptive playback through CDN | Must |
| FR-04 | Infinite personalized feed | Must |
| FR-05 | Following feed and discovery feed | Must |
| FR-06 | Like/comment/share/save/follow | Must |
| FR-07 | Search users, captions, hashtags, and sounds | Must |
| FR-08 | Sound/hashtag reuse and rights metadata | Must |
| FR-09 | Moderation/reports/privacy/age controls | Must |
| FR-10 | Creator analytics | Must |
| FR-11 | Live streaming and live chat | Should |
| FR-12 | Ads, gifts, and creator monetization | Should |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Feed response | p95 below 300 ms for warm cache |
| NFR-02 | Video startup | p95 below 1 second warm CDN |
| NFR-03 | Rebuffer ratio | below 1% steady state |
| NFR-04 | Availability | 99.95% control-plane regional, 99.99% CDN-dependent playback |
| NFR-05 | Scale | hundreds millions DAU, billions views/day |
| NFR-06 | Freshness | new creator/content candidates available in minutes |
| NFR-07 | Consistency | eventual for analytics/rank, strong for privacy/rights |
| NFR-08 | Durability | no source loss, segment variants durable |
| NFR-09 | Security | signed transfer/playback, abuse, account controls |
| NFR-10 | Observability | upload, transcoding, rank, CDN, QoE, policy metrics |

### Out of scope

Proprietary ranking signals, exact platform scale, app implementation, and confidential moderation models.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 1 billion |
| DAU | 300 million |
| Peak concurrent viewers | 50 million |
| Average new videos/day | 100 million |
| Average source size | 50 MiB |
| Average playback bitrate | 3 Mbit/s |
| Feed requests/second | 5 million peak |
| Views/day | 100 billion |
| Engagement events/second | 2 million peak |
| Feed lookahead | 5 videos |

### Back-of-envelope calculations

- Source storage = `100 million × 50 MiB ≈ 4.66 PiB/day` before transcoded variants, retries, replicas, or retention.
- Average views/s = `100 billion / 86,400 ≈ 1.16 million`.
- Peak views/s might be `10×` = approximately `11.6 million`.
- Peak downstream media = `50 million × 3 Mbit/s = 150 terabits/s` for aggregate CDN edge traffic.
- 5 million feed RPS creates a need for regional routing, feed caching, candidate stores, and bounded ranking computation.
- Engagement = write fan-out is limited; ranking/notifications consume event streams rather than synchronous fan-out.

### Capacity implications

Object storage and CDN dominate media cost. App/control services need stateless horizontal scaling. Candidate stores and safety indexes require regional replicas. Hot feeds, trending hashtags, and popular sounds need cache partitioning.

---

## 04 — Naive Architecture

The naive design sends video to one app server and stores it in one database. Viewers call the app server for feed and video bytes.

```text
Creator/Viewer
      |
      v
  App Server
   /      \
DB       Local files
```

**Problems**

- One server becomes a transcoding, feed, database, and media bottleneck.
- App-server proxy doubles CDN and origin traffic.
- A hot video causes origin overload and slow startup.
- Feed table scans and synchronous ranking cannot scale.
- Upload retries leave partial objects and duplicate records.
- Safety and rights cannot be verified synchronously.

### Naive architecture diagram

See `architecture.png`.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Origin egress bottleneck | startup/rebuffer | CDN/ABR/edge cache |
| Cold cache/hot video | origin spike | prewarm/popularity cache |
| Large source upload | timeout/duplication | multipart/resumable/signed |
| Transcode backlog | delayed publish | partitioned queues/autoscaling |
| Feed ranking overload | latency | retrieval/ranking cascade/cache |
| Cold-start creator/video | poor discovery | exploration/freshness candidates |
| Engagement hot key | write contention | sharded counters/event queue |
| Unsafe or blocked content | policy exposure | hold/quarantine/rights |
| Prefetch waste | bandwidth/cost | bounded lookahead |
| Region/legal mismatch | data/rights risk | region isolation/policy |
| Live spike | chat/media overload | separate live/control plane |
| Recommendation feedback loop | filter bubble | diversity/exploration |

---

## 06 — Architecture Evolution

### V1 — Upload and playback

Direct signed upload to object storage, metadata database, and origin playback.

### V2 — Transcode and CDN

Async transcode/ABR, thumbnail/caption generation, CDN origin shield, signed playback.

### V3 — Catalog and discovery

Search index, hashtag/sound indexes, profiles, and following feed.

### V4 — Recommendation

Candidate retrieval, feature cache, ranker, policy filters, and bounded feed cache.

### V5 — Social and live

Durable engagement, comment fan-out, live ingest/chat, notification, and analytics.

### V6 — Multi-region reliability

Regional feed/control planes, replicated catalog/metadata, CDN, rights policy, failover, and origin cross-region durability.

### Proposed architecture

1. Client uses CDN for static media and API gateway for control traffic.
2. Load balancer routes upload/feed/playback-control requests to regional services.
3. Upload service creates resumable sessions and stores source objects.
4. Transcode queue generates renditions, thumbnails, captions, and segment manifests.
5. Moderation/rights/policy gates determine publish state.
6. Catalog/search indexes published video, creator, hashtag, caption, and sound.
7. Feed service retrieves candidates, ranks, filters, and returns a bounded page.
8. CDN serves manifests/segments/images; client preloads a small lookahead.
9. Event pipeline stores engagement/watch/search events.
10. Batch/stream jobs update rank features, analytics, trends, and policy decisions.

See `architecture-evolved.png`.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | API/feed/upload routing and health |
| TBD | Mobile/Web Client | Feed, upload, ABR, prefetch, metrics |
| TBD | API Gateway | Auth, routing, quotas, abuse protection |
| TBD | Upload Service | Session, source, resume, dedupe |
| TBD | Transcode Pipeline | Renditions, segments, thumbnails, captions |
| TBD | Object Storage/Origin | Source/variant durability |
| TBD | CDN/Origin Shield | Manifest/segment/image delivery |
| TBD | Video Catalog | Video, creator, privacy, rights state |
| TBD | Candidate Store | Retrieval keys and recent/fresh candidates |
| TBD | Recommendation/Ranker | Candidate merge and personalized ranking |
| TBD | Engagement Service | Like/comment/share/save/follow |
| TBD | Search/Hashtag/Sound | Text/media/creativity index |
| TBD | Moderation/Rights | Safety, copyright, age, region |
| TBD | Live Service | Live ingest, chat, segment delivery |
| TBD | Event/Analytics Platform | Watch/engagement/trending/reports |
| TBD | Ads/Monetization | Campaign, billing, creator payout |

---

## 08 — Data Flow

### Upload and publish flow

1. Client asks upload service for a session.
2. Gateway authenticates and validates metadata/quota.
3. Upload service creates upload ID and signed multipart URLs.
4. Client uploads source; hash and final size are validated.
5. Transcode job extracts thumbnail/caption, creates renditions and segments.
6. Moderation/rights checks analyze text/media and return policy state.
7. Catalog marks publish eligibility and creates search records.
8. CDN origin/index and cache are primed for published media.

### Feed flow

1. Client requests candidates with account/session/context.
2. Feed service loads follow, recent, local, and ranking candidates.
3. Safety, privacy, rights, and region filters remove invalid items.
4. Ranker scores candidates and applies diversity/diversity/exploration.
5. Feed service returns IDs, version, cursor, and prefetch hints.
6. Client fetches metadata and selected manifests.

### Playback flow

1. Client requests manifest for a video.
2. CDN serves manifest and closest edge segments.
3. Player selects bitrate based on viewport/network/battery.
4. Client preloads next 3–5 videos only within an overage budget.
5. Watch events record start, quartiles, completion, rewatch, and errors.

### Engagement flow

1. User action receives an idempotency key.
2. Engagement service updates durable state and writes event.
3. Notification/social services consume selected events.
4. Ranking feature pipeline updates counters and session features.
5. Duplicate retries are ignored through action IDs.

### Search/trending flow

1. Caption, hashtag, sound, and creator metadata enter search index.
2. Search/fuzzy retrieval combines exact/semantic candidates.
3. Policy filters remove blocked/private items.
4. Query ranking adds freshness/popularity/locality.
5. Trending pipeline aggregates bounded windows and deduplicates bots.

See `data-flow.md`.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Upload interruption | missing multipart part/checksum | resume session/retry |
| Source object loss | checksum/replica alarm | restore/abort publish |
| Transcode backlog | queue age | autoscale/reprioritize/retry |
| Transcoder failure | job heartbeat | lease retry/DLQ |
| CDN edge failure | 5xx/latency | alternate edge/origin fallback |
| Origin outage | health/cache miss | shield/secondary origin |
| Feed/ranker outage | error/timeout | cache/popular/following fallback |
| Candidate store loss | miss/latency | rebuild/recent cache |
| Moderation delay | review age | hold/quarantine/fail closed |
| Engagement duplicate | repeated action ID | idempotent merge |
| Event pipeline delay | consumer lag | backpressure/replay |
| Live ingest failure | health heartbeat | alternate ingest/reconnect |
| Region outage | cross-region health | regional failover/read mode |

---

## 10 — Scaling

### Media plane

Object storage is durable and cross-region replicated. Origin shields protect object storage. CDN edge caches manifests/segments/images. Next manifests and segments are prefetched within a network/battery policy. ABR variants allow each device to choose bandwidth/codec.

### Control plane

Feed, catalog, upload, ranking, engagement, and search run as stateless regional services behind load balancers. Stateful stores are sharded by account/video/query. Regional deployments support high availability and data residency.

### Ranking

Candidate retrieval is a broad phase. Policy filtering is mandatory. A cascade uses lightweight first-stage ranking and expensive deep ranking for fewer items. Feature caches reduce database reads. Feed candidates can be cacheable but must respect privacy and policy.

### Engagement

Counters use write logs and sharded stores rather than synchronous fan-out. Comment threads use partitioned cursors and pagination. Social notifications use separate event streams.

### Storage

Source, generated media, thumbnails, and logs use lifecycle retention. Hot metadata lives in cache/key-value stores. Search indexes are partitioned and replicated. Older analytics use columnar/object storage.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| CDN + prefetch | low startup | prefetch/waste cost |
| Aggressive ranking cache | low latency | stale personalized results |
| Online session feedback | responsive feed | instability/recommendation bias |
| Batch features | scalable cost | delayed feedback |
| Deep ranking | quality | compute/cost |
| Exact counters | accuracy | write hot spots |
| Approximate counters | scale | temporary inaccuracy |
| Fail-open moderation | availability | unsafe content risk |
| Fail closed moderation | safety | missing valid content |
| Strong catalog policy | privacy/rights | publication delays |
| Eventual analytics | throughput | temporary inconsistency |

---

## 12 — Cost

### Cost drivers

- CDN egress and segment cache misses.
- Source and rendition object storage plus replication.
- Transcode CPU, queue retries, and rare high-resolution variants.
- Recommendation candidate retrieval, feature cache, GPU/CPU rankers.
- Search indexing, storage, and query replicas.
- Moderation review, rights verification, and model inference.
- Engagement/events/storage/analytics.
- Live ingest, chat, and recording.

### Cost controls

Use upload deduplication, codec/container efficiency, lifecycle retention, cache-aware renditions, bounded lookahead, ranker batching, tiered search, sampled analytics, and region-aware delivery.

---

## 13 — Security

### Authentication and authorization

OAuth/session/JWT-style access is scoped to account actions. Upload and playback URLs are signed and short-lived. Private/deleted/blocked content is filtered before feed and CDNs.

### Media security

Source objects are private. DRM/content protection can be used for licensed sound or premium live. CDN purge is available for policy takedown. Download protection is defense-in-depth rather than absolute secrecy.

### Abuse controls

Rate-limit upload/feed/search/action APIs. Detect bot bursts, fake engagement, spam comments, credential abuse, and cache bypass. Require reauth/revocation for sensitive operations.

### Safety and privacy

Age/region/privacy fields are enforced in ranker and delivery. PII is minimized and encrypted. Moderation evidence must have retention and audit controls.

---

## 14 — Observability

### Critical metrics

| Area | Metrics |
|---|---|
| Upload | initiation, multipart success, retry, source checksum |
| Transcode | queue age, job duration, error/DLQ, rendition |
| Playback | startup, rebuffer, stall, completion, CDN hit |
| Feed | p50/p95/p99, rank latency, empty feed, fallback |
| Ranking | candidate count, stage counts, diversity, feedback |
| Engagement | success, duplicate, hot key, notification lag |
| Search | query latency, zero-result, index freshness |
| Moderation | queue age, false positive/negative, takedown |
| Live | ingest loss, join latency, chat lag |

### Traces

Propagate request/job/video/feed IDs across upload, transcode, catalog, feed, CDN, and event pipeline.

### Alerts

No publish, no feed, CDN cache hit drop, origin egress spike, rank fallback spike, moderation backlog, event lag, and rebuffer rise trigger alerts.

---

## 15 — Simulation

### Goal

Demonstrate upload/transcode/CDN, personalized feed, preload, engagement, search/trending, moderation, live, and failover behavior.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| daily_uploads | New videos/day | Slider | 100000000 | 1000 | 1000000000 |
| dau | DAU | Slider | 300000000 | 10000 | 1000000000 |
| views_per_day | Views/day | Slider | 100000000000 | 100000 | 1000000000000 |
| concurrent_viewers | Concurrent viewers | Slider | 50000000 | 100 | 500000000 |
| feed_rps | Peak feed RPS | Slider | 5000000 | 1 | 50000000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.98 | 0 | 1 |
| lookahead_count | Prefetched videos | Slider | 4 | 1 | 10 |
| engagement_events_per_second | Engagement events/s | Slider | 2000000 | 1 | 100000000 |
| moderation_backlog | Pending moderation | Slider | 100000 | 0 | 10000000 |

### Required scenarios

1. Resumable upload and publish.
2. Transcode queue/retry/DLQ.
3. CDN edge miss/failover.
4. Personalized feed fallback.
5. Cold-start recommendation.
6. Prefetch lookahead overage.
7. Hot engagement counter.
8. Trending hashtag/sound.
9. Moderation/rights takedown.
10. Region outage/read mode.
11. Live join/chat spike.
12. Creator analytics lag.

See `simulation-spec.md`.

---

## 16 — Design Challenge

Design a TikTok-like short-video platform for billions of views and hundreds of millions of active users.

Expected interview outcome:

- justify direct upload and CDN
- describe transcode/ABR and publish workflow
- calculate media and feed capacity
- design candidate retrieval and ranking cascade
- prevent hot-key/write/social fan-out overload
- explain prefetch trade-offs
- enforce privacy, rights, and moderation
- handle region/CDN/ranker/outage failures
- describe events and analytics
- separate live and on-demand media paths

---

## 17 — AI Interview

### Core questions

1. How would you reduce short-video startup latency?
2. How does feed ranking differ from search ranking?
3. Which fields belong in a video catalog?
4. How do you prevent prefetch from wasting bandwidth?
5. How do you update trending hashtags and sounds?
6. How do you combine following and For You candidates?
7. How do engagement counters remain consistent?
8. What must happen before a video is publishable?
9. How do you handle a CDN outage?
10. How do privacy and age filters change ranking?

### Strong answers include

- direct signed upload
- durable source/ABR renditions
- CDN edge/origin shield
- retrieval/rank/filter cascade
- bounded prefetch
- event-derived ranking
- privacy/safety fail-safe
- idempotent engagement
- regional isolation
- observable QoE and policy metrics

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Upload/transcode/CDN | 25 | resumable upload, ABR, origin/CDN |
| Feed/recommendation | 20 | candidate/rank/filter, fallback |
| Engagement/social | 15 | durable idempotent events |
| Search/sound/hashtag | 10 | catalog/search/trending |
| Moderation/rights/security | 15 | policy gates, privacy, signed media |
| Scalability/reliability | 15 | regions, cache, retries, observability |
| **Total** | **100** | |
