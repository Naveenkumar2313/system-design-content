# CS-066 — Design Instagram Reels

> **Content status:** Educational reference design. This case proposes an Instagram Reels-like short-video feature and does not claim to describe Meta/Instagram proprietary infrastructure.
>
> **Source alignment:** The catalogue identifies this as Case 66 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-066 |
| System name | Instagram Reels-like short-video platform |
| Real-world reference | Instagram Reels is an illustrative product reference |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 66 |
| Difficulty | Intermediate |
| Short description | A vertical short-video system for recording, editing, resumable upload, adaptive playback, personalized ranking, remix/audio discovery, social engagement, notifications, moderation, and creator analytics. |
| Primary users | Creators, viewers, followers, advertisers, moderators, operators |
| Key concepts | Vertical video, CDN, resumable upload, ABR, social graph, personalized ranking, remix, licensed audio, engagement, notification |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

- Reels are short vertical videos available in profiles, Explore, the dedicated viewer, shares, feeds, and direct messages.
- Upload, processing, catalog, ranking, delivery, engagement, and notification are separate planes.
- The feed combines followed creators, interests, trends, freshness, and session context.
- Public/private account, block/restrict/mute, age, safety, and music-rights policies are policy-authoritative.
- Reels share identity/social graph with Instagram but use separate media and ranking pipelines.
- All scale and latency values are illustrative.

---

## 01 — Story

A creator records or imports a Reel, trims it, chooses filters/effects/captions, adds licensed or original audio, hashtags, location, cover, and privacy. The app saves a draft and creates an upload session. Source bytes are sent directly to private object storage in resumable chunks, avoiding application-server media proxy.

Media workers validate format/hash/size, generate vertical renditions and manifests, extract thumbnails/captions, and run safety/audio checks. Once approved, Reel metadata enters the catalog and outbox. Search indexes caption/hashtags/audio, the recommendation store receives an eligible candidate, followers receive eligible updates, and CDN can serve variants.

A viewer enters the Reels player. Feed candidates come from followed accounts, interests learned from prior activity, fresh creators, trends, and local/session context. Privacy, block/restrict, safety, age, and regional audio filters run before ranking. A ranker scores predicted watch completion, relevance, engagement quality, freshness, and diversity, then returns a bounded page.

The client starts playback and preloads a small lookahead. Like/comment/save/share/remix/follow/skip/watch events are buffered and sent with idempotency IDs. Engagement updates counters and notifications; watch events update rank features and creator analytics.

### Actors

1. **Creator/viewer:** Record/edit/upload/watch/search/remix/share/save.
2. **Mobile/web client:** Draft, player, cache, upload chunks, prefetch, event batches.
3. **API gateway/load balancer:** TLS, auth, routing, quota, abuse control.
4. **Identity service:** Account/profile/session/privacy.
5. **Social graph:** Follow/block/restrict/mute/private approval.
6. **Upload service:** Resume/checksum/metadata/draft/lifecycle.
7. **Media pipeline:** Scan/transcode/segment/thumbnail/caption.
8. **Object storage/CDN:** Durable source/variants and edge delivery.
9. **Reel catalog/search:** Caption/hashtag/audio/creator/privacy.
10. **Recommendation/feed:** Candidate retrieval/ranking/diversity/cursor.
11. **Engagement:** Like/comment/save/share/remix/report.
12. **Audio/music:** Track/original audio/rights/region.
13. **Moderation/rights:** Safety/age/copyright/region/appeal.
14. **Notification/DM:** Push/in-app/social sharing.
15. **Analytics:** QoE/creator/ranking/abuse metrics.

### Core journey

1. Authenticate and create a Reel draft.
2. Create resumable signed upload session.
3. Upload/checksum source chunks.
4. Generate vertical renditions, manifest, cover, and captions.
5. Apply moderation and rights decisions.
6. Add eligible metadata to catalog/search/candidates.
7. Retrieve followed/interest/fresh/trending candidates.
8. Apply privacy/safety/rights/block filters.
9. Rank/deduplicate/diversify a feed page.
10. CDN serve adaptive media and bounded prefetch.
11. Engagement/watch events update counters, notifications, rank, and analytics.

### Problem boundaries

This case covers Reel creation/upload/transcode/CDN, personalized feed, remix/audio/hashtag/search, engagement, notifications, privacy, moderation/rights, analytics, and failover. It does not claim proprietary Meta infrastructure or a complete advertising system.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Account/profile/follow/private account/privacy | Must |
| FR-02 | Record/import/trim/edit Reel/save drafts | Must |
| FR-03 | Music/effects/captions/hashtags/location | Must |
| FR-04 | Resumable upload/idempotent publish/delete/archive | Must |
| FR-05 | Adaptive vertical playback/CDN | Must |
| FR-06 | Infinite scroll/preload/pause/mute/seek | Must |
| FR-07 | Personalized/followed Reel feed | Must |
| FR-08 | Like/comment/reply/save/share/remix/report | Must |
| FR-09 | Search creator/hashtag/audio/Reel | Must |
| FR-10 | Licensed/original audio and regional rights | Must |
| FR-11 | Direct-message/external Reel share | Must |
| FR-12 | Likes/comments/follows/mentions/share notifications | Must |
| FR-13 | Block/restrict/mute/moderation appeals | Must |
| FR-14 | Creator analytics and privacy controls | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Feed response | p95 below 500 ms warm |
| NFR-02 | Video startup | p95 below 1 s warm CDN |
| NFR-03 | Rebuffer ratio | below 1% |
| NFR-04 | Availability | 99.95% core API; edge-dependent playback |
| NFR-05 | Scale | hundreds millions DAU; tens billions views/day |
| NFR-06 | Consistency | eventual feed/ranking/analytics; strong policy |
| NFR-07 | Durability | source/variants/metadata survive failure |
| NFR-08 | Privacy | private/block/restrict/age enforced per read |
| NFR-09 | Security | signed transfer/playback, malware scan, abuse controls |
| NFR-10 | Observability | upload, transcode, feed, CDN, engagement, moderation |

### Out of scope

Exact proprietary ranking, ad auctions, complete editing SDK, Meta infrastructure, and legal licensing terms.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered accounts | 2 billion |
| DAU | 500 million |
| Reel uploads/day | 100 million |
| Reel views/day | 10 billion |
| Peak concurrent viewers | 100 million |
| Average source size | 50 MiB |
| Average delivered bitrate | 3 Mbit/s |
| Peak feed RPS | 2 million |
| Engagement events/s | 3 million |

### Back-of-envelope calculations

- Average views/s = `10 billion / 86,400 ≈ 115,740`.
- Peak 10× = approximately `1.16 million` views/s.
- Aggregate playback = `100 million × 3 Mbit/s = 300 terabits/s`.
- Source intake = `100 million × 50 MiB ≈ 4.66 PiB/day`, before variants, replicas, retries, and retention.
- 2 million feed RPS needs regional stateless services, candidate caches, ranker capacity, and bounded pages.
- 3 million engagement events/s needs partitioned streams, sharded counters, async notification/ranking.

---

## 04 — Naive Architecture

One app server receives uploads and source bytes. One database stores Reel metadata and serves a global feed query. One CDN or origin serves full source files.

**Problems**
- App-server media proxy and single origin.
- No adaptive playback or thumbnail pipeline.
- Feed table scans and ranking bottlenecks.
- Viral Reels overload origin/counters.
- Private/blocked/rights policy is inconsistent.
- Transcoding/moderation/notification blocks the core path.

### Naive architecture diagram

See `architecture.png`.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| App-server proxy | startup/cost | direct upload/CDN |
| Viral Reel | origin surge | edge cache/prewarm |
| Mobile interruption | incomplete upload | resumable chunks |
| Transcode backlog | delayed publish | queue/workers/autoscale |
| Feed table scan | latency | candidate stores/ranker |
| Cold creator | low discovery | fresh/explore/interest candidates |
| Hot counter | write contention | shard/aggregate |
| Private race | unauthorized view | authoritative graph/fail closed |
| Regional music | rights violation | region-aware rights filter |
| Unsafe publish | policy risk | hold/quarantine |
| Prefetch waste | bandwidth cost | bounded lookahead |
| Remix cascade | metadata fan-out | canonical source/audio references |

---

## 06 — Architecture Evolution

### V1 — Upload and playback

Direct object upload, metadata database, source playback, and basic CDN.

### V2 — Media pipeline

Object storage, transcode, vertical renditions, manifests, thumbnails, captions, origin shield.

### V3 — Social catalog

Reel/creator/caption/hashtag/audio/rights metadata, privacy, remix graph.

### V4 — Personalized ranking

Candidate sources, feature cache, policy filter, ranker, diversity, cursor, fallback.

### V5 — Engagement and discovery

Likes/comments/saves/shares/remix, search/Explore/audio/hashtag, notifications, analytics.

### V6 — Regional resilience

Regional API/feed/control planes, replicas, CDN, origin, moderation/rights, and failover.

### Proposed architecture

1. Client obtains signed upload and creates draft.
2. Source bytes enter private object storage.
3. Workers generate variants, manifest, cover, and captions.
4. Moderation/rights decide publish state.
5. Catalog/search/candidates accept eligible Reels.
6. Feed merges followed/interest/fresh/trending candidates.
7. Policy/ranker/diversity produce page.
8. CDN and bounded prefetch deliver media.
9. Engagement/watch events feed counters/notifications/rank/analytics.

See `architecture-evolved.png`.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | API/feed/upload traffic |
| TBD | Mobile/Web Client | Draft/edit/upload/player/prefetch |
| TBD | API Gateway | Auth/routing/quota/abuse |
| TBD | Identity | Account/profile/session/privacy |
| TBD | Social Graph | Follow/block/restrict/mute |
| TBD | Upload Service | Resume/checksum/draft/lifecycle |
| TBD | Media Pipeline | Scan/transcode/segment/thumbnail/caption |
| TBD | Object Storage/Origin | Durable source/variants |
| TBD | CDN/Origin Shield | Manifest/segment/image edge delivery |
| TBD | Reel Catalog | Reel/creator/caption/hashtag/privacy |
| TBD | Audio/Music | Track/original/rights/region |
| TBD | Search/Explore | Creator/hashtag/audio/Reel index |
| TBD | Candidate Store | Followed/interest/fresh/trending |
| TBD | Feed/Ranker | Filter/rank/diversify/paginate |
| TBD | Engagement | Like/comment/save/share/remix/report |
| TBD | Notification/DM | Push/in-app/Reel sharing |
| TBD | Moderation/Rights | Safety/age/copyright/appeal |
| TBD | Event/Analytics | Watch/QoE/rank/creator metrics |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/reels/upload-sessions` | Create resumable upload |
| PUT | `/v1/reels/upload-sessions/{id}/chunks` | Upload chunk |
| POST | `/v1/reels` | Publish Reel |
| PATCH | `/v1/reels/{id}` | Edit caption/privacy/audio/archive |
| DELETE | `/v1/reels/{id}` | Delete Reel |
| GET | `/v1/reels/feed?cursor=` | Personalized feed |
| GET | `/v1/reels/{id}` | Metadata/media hints |
| POST | `/v1/reels/{id}/events` | Watch/engagement batch |
| POST | `/v1/reels/{id}/like` | Like/unlike |
| POST | `/v1/reels/{id}/comments` | Comment/reply |
| POST | `/v1/reels/{id}/shares` | Share/DM/external |
| POST | `/v1/reels/{id}/remixes` | Create remix |
| GET | `/v1/search?q=&type=` | Creator/hashtag/audio/Reel |
| GET | `/v1/audio/{id}/reels` | Reels using audio |
| POST | `/v1/reels/{id}/reports` | Report violation |

### Illustrative data model

**reels**

| Field | Type | Purpose |
|---|---|---|
| reel_id | UUID/ULID | Primary key |
| creator_id | account ID | Owner |
| source_object_key | opaque | Private source |
| manifest_key | opaque | ABR manifest |
| cover_key | opaque | Thumbnail |
| caption | text | Caption metadata |
| privacy | enum | Public/private/followers |
| audio_id | ID/null | Music/original |
| state | enum | Draft/transcoding/held/published/deleted |
| published_at | timestamp | Freshness |
| region_policy | JSON/set | Rights/localization |

**reel_actions**

| Field | Type | Purpose |
|---|---|---|
| reel_id | ID | Reel |
| account_id | ID | Actor |
| action | enum | View/like/save/share/remix |
| action_id | UUID | Idempotency |
| occurred_at | timestamp | Event time |

**audio_usage**

| Field | Type | Purpose |
|---|---|---|
| usage_id | UUID | Stable usage |
| audio_id | ID | Track/original |
| reel_id | ID | Using Reel |
| region | ISO code | Rights region |
| state | enum | Active/restricted |

**remixes**

| Field | Type | Purpose |
|---|---|---|
| remix_reel_id | ID | New Reel |
| source_reel_id | ID | Original |
| source_audio_id | ID/null | Canonical audio |
| mode | enum | Remix/duet/template |

---

## 08 — Data Flow

### Upload and publish

1. Client creates draft/session.
2. Gateway authenticates and validates quota/metadata.
3. Upload service issues signed multipart object URLs.
4. Client uploads chunks; storage confirms checksum.
5. Media workers generate renditions, manifest, cover, captions.
6. Moderation/rights evaluate media, caption, audio, age, region.
7. Reel service commits metadata and outbox.
8. Catalog/search/candidates consume publish event.
9. CDN primes eligible variants.

### Personalized feed

1. Client requests cursor/context/feed type.
2. Feed service loads identity/privacy/graph/rights.
3. Candidates merge followed/interest/fresh/trending.
4. Catalog enriches metadata and relationship context.
5. Filters remove private/blocked/safety/rights-invalid items.
6. Ranker scores relevance/watch/freshness/quality/diversity.
7. Deduplication/cursor return 10–30 IDs.
8. Client resolves metadata and preloads bounded lookahead.

### Playback

1. Player requests manifest/thumbnail.
2. CDN serves nearest edge segment.
3. ABR chooses resolution/bitrate.
4. Client preloads bounded upcoming Reels.
5. Quartile/watch events are buffered and sent.
6. Ranking/analytics receive approved events.

### Engagement

1. Client sends action ID and action.
2. Engagement service performs idempotent write.
3. Counters update Reel totals.
4. Notification service checks privacy/block/restrict/opt-out.
5. Ranking/analytics consume event asynchronously.

### Search and audio

1. Captions/hashtags/audio enter search index.
2. Query candidates retrieved exactly/fuzzily.
3. Privacy/safety/rights filters remove invalid Reels.
4. Ranker combines relevance/freshness/quality/region.
5. Audio page reverse-indexes eligible usage.

See `data-flow.md`.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Upload interrupted | missing chunk/checksum | resume multipart |
| Source loss | checksum/replica | restore/fail publish |
| Transcoder fail | queue/job lease | bounded retry/DLQ |
| Moderation outage | queue/timeout | hold/fail closed |
| Music rights expiry | rights mismatch | region-restrict |
| CDN edge fail | 5xx/latency | alternate edge/origin |
| Origin outage | cache miss/5xx | standby origin/shield |
| Feed/ranker outage | timeout/error | following/trending/cache |
| Candidate stale | freshness alarm | rebuild/recent cache |
| Graph stale | auth mismatch | authority/fail closed |
| Engagement duplicate | action ID | idempotent merge |
| Notification backlog | lag | partition/retry |
| Search stale | index lag | catalog fallback/reindex |
| Region outage | health | read-only/failover |

---

## 10 — Scaling

### Media plane

Object storage is durable and replicated. Origin shields protect storage; CDN edges serve manifests/segments/thumbnails. Vertical rendition ladders support ABR. Captions/audio cache separately where useful.

### Control plane

Identity, graph, upload, catalog, feed, engagement, search, notification are stateless regional services behind load balancers. Databases/caches partition by account/Reel/audio.

### Feed ranking

Candidate retrieval is broad and inexpensive. Policy filtering is mandatory before ranking. Lightweight ranking removes poor candidates before expensive deep scoring. Diversity/deduplication/cursor apply as final passes.

### Engagement

Action IDs provide application-level exactly-once behavior. Counters use shards and aggregates. Comments use threads/cursors. Notifications use separate event/queue handling.

### Search and trends

Indexes are sharded/replicated. Hashtags/audio/trends use bounded-window aggregation with bot/duplicate suppression. Region/rights apply after retrieval.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| CDN/prefetch | low startup | bandwidth waste |
| Feed cache | low latency | stale/privacy risk |
| Session feedback | responsive | feedback loop |
| Batch features | scalable | slower freshness |
| Deep ranker | relevance | compute/cost |
| Exact counters | accuracy | hot write keys |
| Approximate counters | scale | temporary error |
| Eventual notifications | throughput | delay |
| Strong privacy | safety | graph lookup |
| Strict moderation hold | safer | publish delay |
| Separate Reel plane | isolation | duplicate logic |

---

## 12 — Cost

Cost drivers are CDN egress, source/rendition storage, transcode CPU, moderation ML, ranker/feature compute, graph/search/storage, event analytics, notifications, replication, and logging.

Let `U` = uploads/day, `V` = views/day, `S` = source MiB, `F` = variant factor, `B` = delivered bytes, `H` = CDN hit ratio, `R` = replica count.

- Source storage/day ≈ `U × S × R`.
- Variant storage/day ≈ `U × S × F × R`.
- CDN egress/day ≈ `V × B × (1 - H)`.
- Transcode cost/day ≈ `U × source_seconds × renditions × region_price`.
- Events/day = watch/engagement events × retention/partition cost.
- Notifications/day = eligible notifications × provider cost.

Use provider-specific pricing for production estimates.

---

## 13 — Security

- Scoped sessions protect account operations.
- Signed upload URLs bind account/draft/type/size/expiry.
- Feed/catalog/CDN reads recheck private/block/restrict/age/rights.
- Validate mime/container/hash/codec/size and scan source.
- Encrypt storage, use TLS, restrict origin access, and rotate signed URLs.
- Rate-limit upload/feed/search/comment/share/DM.
- Detect bot engagement, spam, credential abuse, scraping, and fake remix.
- Track licensed audio usage and regional restrictions.
- Audit moderation/privacy/delete/admin actions and redact private content.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Upload | initiation/resume/checksum/publish |
| Transcode | queue age/duration/success/failure/rendition |
| Playback | startup/rebuffer/stall/completion/CDN hit |
| Feed | RPS/latency/empty/fallback/stage |
| Ranking | candidate/filter/diversity/feedback |
| Engagement | success/duplicate/lag/counter drift |
| Search | query latency/index lag/zero result |
| Audio/rights | usage/restriction/license expiry |
| Moderation | queue/quarantine/true-false enforcement |
| Notifications | send/delivery/delay/opt-out |

Propagate Reel, creator, upload, feed, device, and ranking IDs. Redact private captions/DM/tokens. Alert on transcode backlog, stale feed, CDN hit drop, origin egress, rank fallback, privacy failure, moderation backlog, rights mismatch, event lag, and rebuffer increase.

---

## 15 — Simulation

### Learning objective

Demonstrate Reel creation/upload/transcoding, feed ranking, CDN playback, engagement, remix/audio/hashtags, notifications, moderation/rights, privacy, and failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 500000000 | 10000 | 2000000000 |
| reel_uploads_per_day | Reel uploads/day | Slider | 100000000 | 1000 | 1000000000 |
| reel_views_per_day | Reel views/day | Slider | 10000000000 | 100000 | 100000000000 |
| concurrent_viewers | Concurrent viewers | Slider | 100000000 | 100 | 500000000 |
| feed_rps | Peak feed RPS | Slider | 2000000 | 1 | 50000000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.98 | 0 | 1 |
| lookahead_count | Prefetched Reels | Slider | 4 | 1 | 10 |
| engagement_events_per_second | Engagement events/s | Slider | 3000000 | 1 | 100000000 |
| private_account_ratio | Private account ratio | Slider | 0.2 | 0 | 1 |

### Required scenarios

1. Create/edit/draft/publish imported Reel.
2. Resume interrupted upload.
3. Generate renditions/thumbnails/captions.
4. Hold for safety/rights.
5. Publish public/private/follower-only Reel.
6. Merge followed/interest/fresh/trending candidates.
7. Filter blocked/private/restricted/age/rights.
8. Warm/cold CDN playback.
9. Fail edge/origin/ranker.
10. Remix licensed/original audio.
11. Hot likes/comments/shares/remixes.
12. Replay duplicate engagement event.
13. Search hashtag/audio/creator.
14. Deliver/rate-limit notifications.
15. Region-restrict/takedown Reel.

### Acceptance checks

- Private/block/rights are enforced before delivery.
- Upload retry creates one Reel.
- Published Reel is adaptive/CDN reachable.
- Held/deleted/rights-blocked Reel does not appear.
- Prefetch is bounded/measured.
- Duplicate engagement is counted once.
- Remix remains valid as source/audio rights change.

See `simulation-spec.md`.

---

## 16 — Design Challenge

Design Instagram Reels for 500 million DAU, 100 million uploads/day, and 10 billion views/day.

**Learner deliverables**

1. Requirements/capacity.
2. Upload/edit/publish architecture.
3. Media/CDN/transcode sizing.
4. Social graph/privacy.
5. Candidate/ranking.
6. Audio/hashtag/remix/search.
7. Engagement/notifications.
8. Moderation/rights.
9. Failure/scaling/cost.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Why resumable upload? | Mobile networks require chunk/checksum recovery |
| Q02 | Beginner | Why direct media upload? | Avoid app-server proxy/bandwidth |
| Q03 | Intermediate | How do private accounts affect feed? | Authoritative graph policy before delivery |
| Q04 | Intermediate | What creates Reels feed? | Followed/interest/fresh/trending candidates |
| Q05 | Intermediate | How is playback quality selected? | ABR from network/buffer/device manifest |
| Q06 | Intermediate | How is prefetch bounded? | Fixed lookahead plus network/battery/CDN budget |
| Q07 | Advanced | How does remix affect rights? | Canonical usage and regional policy |
| Q08 | Advanced | How is cold start handled? | Fresh/explore/interest/diversity |
| Q09 | Advanced | How are likes counted? | Action IDs/shards/aggregates/replay |
| Q10 | Advanced | How are comments separate? | Partitioned threads/cursors |
| Q11 | Advanced | How does moderation fail safely? | Hold/quarantine/filter/audit/appeal |
| Q12 | Advanced | How does CDN recover? | Alternate edge/origin shield/cache/retry |
| Q13 | Advanced | How is ranking feedback updated? | Watch/engagement event features |
| Q14 | Advanced | How is search fresh? | Outbox/index pipeline/stale fallback |
| Q15 | Advanced | Which consistency differs? | Policy strong; feed/search/rank/analytics eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Accounts/uploads/views/feed |
| Architecture/data flow | 15 | Upload/catalog/feed/CDN/events |
| Social/privacy | 15 | Graph/private/block/restrict |
| Media/CDN/playback | 20 | Upload/transcode/ABR/cache |
| Feed/search/audio | 20 | Ranker/hashtags/audio/trends |
| Moderation/security/reliability | 10 | Rights/safety/audit/failover |
| Cost/observability | 10 | Metrics/cost/alerts |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
