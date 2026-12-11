# CS-067 — Design YouTube Shorts

> **Content status:** Educational reference design. This case proposes a YouTube Shorts-like short-video experience and does not claim to describe YouTube or Google proprietary infrastructure.
>
> **Source alignment:** The catalogue identifies this as Case 67 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-067 |
| System name | YouTube Shorts-like short-video platform |
| Real-world reference | YouTube Shorts is an illustrative product reference |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 67 |
| Difficulty | Intermediate |
| Short description | A vertically integrated short-video experience for YouTube channels, combining creation/editing, resumable upload, transcoding/CDN, personalized continuous feed, subscriptions, remixes, audio discovery, comments, copyright, analytics, and monetization. |
| Primary users | Viewers, creators, subscribers, advertisers, moderators, operators |
| Key concepts | Vertical UGC, Shorts feed, ABR, HLS/DASH, CDN, watch history, recommendations, subscriptions, remix/audio, copyright, channel monetization |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

- Shorts are short vertical/portrait videos integrated with channel, search, subscriptions, comments, playlists, analytics, and monetization.
- Upload/transcode/catalog/feed/playback use the broader YouTube ecosystem but isolate short-video feed behavior.
- Feed combines subscriptions, topic/interest, watch history, trending/fresh candidates, and session feedback.
- Public/private/unlisted and copyright/region/age/monetization policy is policy-authoritative.
- Playback uses HLS/DASH-style adaptive manifests delivered by a CDN.
- All capacities and latency targets are illustrative.

---

## 01 — Story

A creator records or imports a Short, trims it, adds licensed or eligible audio, captions, text, filters, effects, title, description, and hashtags, and saves a draft. The app creates a resumable upload session and sends source bytes directly to object storage. The upload service validates checksum, duration, channel quota, and metadata.

Media workers inspect and transcode the source into vertical renditions and segments, create thumbnails/captions, and calculate quality and policy signals. Moderation, copyright, music eligibility, age, region, monetization, and public/unlisted/private checks determine publish state. Published Shorts become catalog/search candidates and may appear in subscriptions, search, Browse, audio pages, or a personalized Shorts feed.

A viewer enters the full-screen player. Feed service merges subscribed channels, interest/topic candidates, fresh/trending candidates, watch-history features, and session feedback. Mandatory privacy/age/copyright/region filters run before ranking. Ranker scores predicted engagement/watch-through, relevance, diversity, freshness, and channel/session signals, then returns a bounded page.

The player autoplay advances on swipe and preloads bounded upcoming Shorts. Watch progress, view quartiles, likes/dislikes, comments, subscriptions, shares, saves, remix, and report events return asynchronously. Ranking uses session feedback for the next candidates while slower batch features update watch history and creator analytics.

### Actors

1. **Viewer:** Search/watch/swipe/engage/subcribe/save/share.
2. **Creator:** Record/edit/upload/manage Shorts/channel/analytics.
3. **Mobile/web/TV client:** Draft/upload/feed/player/prefetch/watch history.
4. **API gateway/load balancer:** Auth/routing/quota/traffic.
5. **Identity/channel service:** Account/profile/channel/subscriptions/privacy.
6. **Upload service:** Resumable source/checksum/draft/lifecycle.
7. **Media pipeline:** Transcode/segment/thumbnail/caption/audio.
8. **Object storage/CDN:** Source/variant storage and edge delivery.
9. **Catalog/search:** Title/description/hashtags/audio/channel/index.
10. **Shorts feed/ranker:** Candidate retrieval/rank/filter/diversity/cursor.
11. **Engagement:** Like/dislike/comment/share/save/subscription/remix/report.
12. **Audio rights/copyright:** Eligibility, claims, region, monetization.
13. **Moderation:** Safety/age/appeal/quarantine.
14. **Notifications/analytics:** Push, watch, creator, revenue, QoE.

### Core journey

1. Creator authenticates/channel/draft.
2. Upload session receives source/resume/checksum.
3. Transcode generates ABR renditions, manifests, captions, thumbnail.
4. Policy/copyright/rights determine visibility/monetization.
5. Catalog/search/index/candidate stores publish eligible Short.
6. Viewer requests feed/search/channel/Explore.
7. Candidate sources merge subscriptions/interest/history/fresh/trending.
8. Mandatory filters remove unauthorized/restricted/blocked items.
9. Ranker/diversity/pagination create bounded page.
10. CDN serves adaptive manifests/segments.
11. Watch/engagement events update history, ranking, notifications, analytics.

### Problem boundaries

This case covers Shorts upload/editing, vertical ABR/CDN, personalized continuous feed, subscriptions/search/trending/audio/remix, engagement, comments, notifications, copyright/moderation, creator analytics, monetization, and integration boundaries with YouTube. It does not claim proprietary YouTube infrastructure or exact ML models.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Account/channel/authentication/subscription/watch history | Must |
| FR-02 | Record/import/trim/edit/filters/text/captions | Must |
| FR-03 | Add title/description/hashtags/location/music/audio | Must |
| FR-04 | Draft/resumable upload/publish/update/delete | Must |
| FR-05 | Vertical adaptive HLS/DASH playback/autoplay | Must |
| FR-06 | Infinite scroll/preload/pause/mute/seek | Must |
| FR-07 | Personalized Shorts feed/subscribed/fresh/trending | Must |
| FR-08 | Like/dislike/comment/share/save/subscription | Must |
| FR-09 | Search Shorts, creators, hashtags, topics, audio | Must |
| FR-10 | Remix using eligible original/audio/video content | Must |
| FR-11 | Copyright/claim/region/monetization | Must |
| FR-12 | Moderation/report/appeal/account controls | Must |
| FR-13 | Creator analytics/revenue/eligibility | Must |
| FR-14 | Notification for uploads/comments/engagement | Should |
| FR-15 | Public/private/unlisted visibility | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Startup latency | p95 below 1 s warm CDN |
| NFR-02 | Feed latency | p95 below 300 ms warm |
| NFR-03 | Rebuffer ratio | below 1% steady state |
| NFR-04 | Availability | 99.95% control; 99.99% CDN playback target |
| NFR-05 | Scale | hundreds millions DAU; billions Shorts views/day |
| NFR-06 | Consistency | eventual feed/analytics/history; strong policy/entitlement |
| NFR-07 | Freshness | new eligible Shorts candidate within minutes |
| NFR-08 | Durability | source/variant/search metadata retention |
| NFR-09 | Security | auth/signed URLs/DRM/copyright/abuse controls |
| NFR-10 | Observability | upload/QoE/feed/ranking/copyright/moderation |

### Out of scope

Proprietary YouTube ranking, exact CDN, DRM vendor, Content ID internals, advertising bidding, and exact revenue formulas.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| DAU | 500 million |
| Peak concurrent Shorts viewers | 100 million |
| Shorts uploads/day | 20 million |
| Shorts views/day | 50 billion |
| Average source size | 30 MiB |
| Average playback bitrate | 2.5 Mbit/s |
| Peak feed RPS | 3 million |
| Engagement events/s | 2 million |
| Prefetch lookahead | 4 Shorts |

### Back-of-envelope calculations

- Average views/s = `50 billion / 86,400 ≈ 578,700`.
- Peak 10× = approximately `5.8 million` views/s.
- Aggregate playback = `100 million × 2.5 Mbit/s = 250 terabits/s`.
- Source upload = `20 million × 30 MiB ≈ 558 TiB/day` before variants/retries/replicas/retention.
- 3 million feed RPS requires regional stateless feed/rank services and candidate caches.
- 2 million engagement events/s requires sharded counters and durable event partitioning.

### Capacity implications

CDN and transcoding dominate; Shorts are smaller and more cache-hot than long-form releases. Candidate stores must retain fresh, subscription, interest, and topic pages. Watch history and session features require low-latency writes but tolerate batch reconciliation.

---

## 04 — Naive Architecture

One app server stores all uploaded bytes and reel-like metadata in a database. It serves a chronological list of Shorts and streams source files directly.

```text
Creator / Viewer
       |
       v
   App Server
    /      \
Database   Files
```

**Problems**

- App server is upload/playback bottleneck.
- No rendition/ABR/CDN cache.
- Chronological feed ignores interests/history/subscriptions.
- Viral Shorts overload origin/database.
- Copyright/private/monetization policy is applied inconsistently.
- Comments/engagement/notifications block core media paths.

### Naive architecture diagram

See `architecture.png`.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| App-server proxy | bandwidth/startup | direct upload/CDN |
| Full-source playback | rebuffer/waste | transcode/ABR |
| Viral Short | origin/edge spike | cache/prewarm |
| Upload interruption | retry/duplicate | resume/checksum |
| Feed coldness | poor relevance | candidate retrieval/ranking |
| Copyright claim | distribution risk | claim/region gate |
| Hot engagement key | writes | sharding/aggregation |
| Prefetch waste | cost | bounded lookahead |
| Private/unlisted leak | authorization risk | mandatory policy filter |
| Channel spike | fan-out | subscription/read-side fallback |
| Offline watch history | stale state | buffered idempotent sync |
| Remix rights | invalid reuse | canonical source/audio policy |

---

## 06 — Architecture Evolution

### V1 — Upload and source playback

Direct source object storage and basic metadata/playback.

### V2 — Media pipeline/CDN

Transcode, segments, thumbnails, captions, origin shield, adaptive CDN.

### V3 — Catalog/subscriptions/search

Channel/video/audio/hashtag indexes and subscription timeline candidates.

### V4 — Shorts ranking

Candidate sources, watch-history/session features, policy filter, ranker, diversity, pagination.

### V5 — Social/copyright/analytics

Comments, reactions, notifications, remix/audio, Content-ID-like claims, creator/advertising metrics.

### V6 — Multi-region reliability

Regional feed/control planes, CDN, catalog/rights replicas, origin, moderation, and failover.

### Proposed architecture

1. Client uploads source via signed resumable session.
2. Transcode/segment/thumbnail/caption pipeline creates variants.
3. Moderation/copyright/rights/monetization determine publication.
4. Catalog/search/candidate stores accept eligible Short.
5. Feed service retrieves subscription/interest/fresh/trending/history candidates.
6. Mandatory policy filters remove invalid items.
7. Ranker/diversity/cursor returns bounded page.
8. CDN serves manifests/segments and bounded preload.
9. Watch/engagement events update history/ranking/notifications/analytics.

See `architecture-evolved.png`.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | API/upload/feed traffic distribution |
| TBD | Mobile/Web/TV Client | Draft/upload/feed/player/prefetch/history |
| TBD | API Gateway | Auth/routing/quota/abuse |
| TBD | Identity/Channel | Account/channel/profile/subscription |
| TBD | Upload Service | Resumable source/checksum/draft/lifecycle |
| TBD | Media Pipeline | Scan/transcode/segment/thumbnail/caption |
| TBD | Object Storage/Origin | Durable source/variants |
| TBD | CDN/Origin Shield | Manifest/segment/image edge delivery |
| TBD | Shorts Catalog | Short/channel/metadata/visibility |
| TBD | Search/Hashtag/Audio | Creator/topic/hashtag/sound index |
| TBD | Candidate Store | Subscription/interest/fresh/trending/history |
| TBD | Shorts Feed/Ranker | Filter/rank/diversify/paginate |
| TBD | Engagement | Reactions/comment/share/save/subscription/remix |
| TBD | Copyright/Rights | Claims/eligibility/region/revenue |
| TBD | Moderation | Safety/age/report/appeal/quarantine |
| TBD | Event/Analytics | Watch/QoE/rank/creator/revenue |
| TBD | Notification | Upload/comment/reaction/share/subscription |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/shorts/upload-sessions` | Start resumable upload |
| PUT | `/v1/shorts/upload-sessions/{id}/chunks` | Upload chunk |
| POST | `/v1/shorts` | Publish Short |
| PATCH | `/v1/shorts/{id}` | Edit metadata/visibility |
| DELETE | `/v1/shorts/{id}` | Delete Short |
| GET | `/v1/shorts/feed?cursor=` | Personalized feed |
| GET | `/v1/shorts/{id}` | Metadata/playback hints |
| POST | `/v1/shorts/{id}/events` | Watch/engagement batch |
| POST | `/v1/shorts/{id}/reactions` | Like/dislike |
| POST | `/v1/shorts/{id}/comments` | Comment/reply |
| POST | `/v1/shorts/{id}/shares` | Share/save/remix |
| GET | `/v1/search?q=&type=` | Shorts/creator/topic/audio |
| GET | `/v1/audio/{id}/shorts` | Eligible Shorts using audio |
| POST | `/v1/shorts/{id}/reports` | Report policy violation |
| POST | `/v1/channels/{id}/subscriptions` | Subscribe |

### Illustrative data model

**shorts**

| Field | Type | Purpose |
|---|---|---|
| short_id | UUID/ULID | Primary key |
| channel_id | ID | Creator |
| source_key | opaque | Private source |
| manifest_key | opaque | ABR manifest |
| cover_key | opaque | Thumbnail |
| title | text | Search metadata |
| description | text | Search/context |
| hashtags | set | Discovery |
| audio_id | ID/null | Audio/remix |
| visibility | enum | Public/private/unlisted |
| state | enum | Draft/transcoding/held/published/deleted |
| copyright_state | enum | Clear/claim/blocked |
| published_at | timestamp | Freshness |

**watch_events**

| Field | Type | Purpose |
|---|---|---|
| event_id | UUID | Idempotency |
| viewer_id | ID | Viewer/privacy scoped |
| short_id | ID | Watched Short |
| watch_time_ms | integer | Quartile/completion |
| autoplay | boolean | Session source |
| position_ms | integer | Progress |
| occurred_at | timestamp | Event time |

**engagement**

| Field | Type | Purpose |
|---|---|---|
| short_id | ID | Short |
| account_id | ID | Actor |
| action | enum | Like/dislike/save/share/remix |
| action_id | UUID | Idempotency |
| occurred_at | timestamp | Event time |

**copyright_claim**

| Field | Type | Purpose |
|---|---|---|
| claim_id | UUID | Claim |
| short_id | ID | Claimed Short |
| asset_id | ID | Matched asset/audio/video |
| policy | enum | Monetize/block/track |
| region | set/ISO | Regional policy |

---

## 08 — Data Flow

### Upload and publish

1. Creator starts upload/draft.
2. Gateway authenticates channel/quota.
3. Upload service creates resumable object session.
4. Source chunks transfer with checksum.
5. Media worker validates duration/codec and creates renditions/segments/thumbnails/captions.
6. Moderation/copyright/rights/monetization checks complete.
7. Catalog/search/candidates publish eligible Short.
8. CDN origin receives variants and manifest.

### Shorts feed

1. Client requests feed cursor/context.
2. Feed service loads channel/identity/subscriptions/watch-history/session.
3. Candidate sources merge subscribed, interest/topic, fresh, trending, and re-engagement items.
4. Privacy/copyright/age/region/moderation filters remove invalid candidates.
5. Ranker uses watch-through, likes/comments, freshness, diversity, and session features.
6. Cursor/deduplication returns bounded page.
7. Client resolves playback hints and preloads 3–5 candidates.

### Playback

1. Player requests manifest and visibility/copyright state.
2. CDN serves manifest and nearest segments.
3. ABR chooses resolution/codec/bitrate.
4. Video autoplay advances/swipes next.
5. Watch progress and quartile events are buffered.
6. Watch history/ranking/analytics consume events.

### Engagement and comments

1. Client sends idempotent reaction/comment/share/save/subscription.
2. Engagement service updates durable state/event.
3. Counter aggregation updates totals.
4. Notification service checks channel/privacy/rate/opt-out.
5. Ranking consumes eligible feedback asynchronously.
6. Comment thread uses pagination and moderation.

### Copyright/remix

1. Upload/media fingerprint enters rights engine.
2. Match returns claim/block/track/monetize policy.
3. Region and audio eligibility attach to catalog state.
4. Remix service verifies canonical asset and policy.
5. Publication or delivery is denied/modified if rights change.

See `data-flow.md`.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Upload interruption | missing chunk/checksum | resume multipart |
| Source loss | checksum/replica | restore/fail publish |
| Transcoder failure | job lease/queue age | bounded retry/DLQ |
| Copyright engine outage | claim/timeout | hold publish/fail closed |
| Moderation outage | review backlog | quarantine/disable ranking |
| CDN edge failure | 5xx/latency | alternate edge/origin |
| Origin outage | cache miss/5xx | standby origin/shield |
| Feed/ranker outage | timeout/error | subscription/cache/trending fallback |
| Candidate stale | freshness | rebuild/recent cache |
| Watch-history outage | write latency | buffered client/server queue |
| Engagement duplicate | action ID | idempotent merge |
| Notification backlog | consumer lag | partition/retry/rate |
| Search stale | index lag | catalog fallback/reindex |
| Region outage | health | regional failover/read mode |

---

## 10 — Scaling

### Media and playback plane

Object storage holds source/variants; CDN edge serves manifests/segments/thumbnails. ABR rendition ladders reduce startup/rebuffer. Shorts prefetch is limited to preserve bandwidth and storage; origin shields protect object storage.

### Feed and ranking

Candidate retrieval separates subscriptions, interest, fresh, trending, and re-engagement sources. Hard policy filtering runs before expensive rankers. Lightweight ranking removes poor candidates before heavy scoring. Final diversity/dedup/cursor pass bounds output.

### History and engagement

Watch progress writes use short event batches and action IDs. Replay reconciles watch history. Counters aggregate in sharded stores. Comments use cursor pagination. Notifications are separate from feed/engagement critical paths.

### Catalog, search, rights

Catalog/search are replicated regional indexes. Audio/topic/hashtag indexes reverse-map eligible Shorts. Copyright policies are versioned and attached to media/candidate delivery; region changes trigger revalidation.

### Regional deployment

Control and feed services deploy regionally. Candidate stores/search rights use regional replicas. Media is cached globally and origin storage replicated where retention policy permits.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| CDN/prefetch | startup quality | bandwidth cost |
| Session rank feedback | responsive | feedback bias |
| Batch watch features | cheaper | slower freshness |
| Deep ranker | relevance | compute |
| Exact counters | accuracy | hot keys |
| Approximate counters | scale | temporary error |
| Separate Shorts catalog | isolation | ecosystem duplication |
| Broad candidate pool | discovery | filter/ranking cost |
| Strict copyright hold | safety | publish delay |
| Eventual history | throughput | temporary inconsistency |

---

## 12 — Cost

### Cost drivers

- CDN egress, cache fill, origin.
- Source/variant object storage and replication.
- Transcoding, captioning, audio and rights processing.
- Ranker/feature retrieval/GPU or CPU.
- Candidate/cache/search/graph infrastructure.
- Event ingestion, history, analytics, comments, notifications.
- Moderation/copyright review and appeals.
- Monetization/reporting pipelines.

### Estimation worksheet

Let `U` = uploads/day, `V` = views/day, `S` = source MiB, `F` = variant factor, `B` = delivered bytes, `H` = CDN hit ratio, `R` = retention replicas.

- Source storage/day ≈ `U × S × R`.
- Variant storage/day ≈ `U × S × F × R`.
- CDN egress/day ≈ `V × B × (1 - H)`.
- Transcode/day ≈ `U × seconds × renditions × region cost`.
- Event cost/day = watch/engagement events × retention/compute.
- Copyright/moderation cost = eligible jobs × provider/worker cost.

Use provider pricing for production estimates.

---

## 13 — Security

- Authenticate channel/account operations with scoped sessions/tokens.
- Bind signed upload and playback URLs to subject, object, expiry, type, size, region.
- Recheck public/private/unlisted, subscription/entitlement, age, and copyright policy.
- Validate MIME/container/hash/codec/duration and scan upload.
- Encrypt storage/control, restrict origin access, use TLS, rotate keys.
- Protect comments/DM/share/report against abuse, spam, bots, and harassment.
- Rate-limit upload/feed/search/comment/share/remix/subscriptions.
- Audit publish/delete/privacy/copyright/moderation/admin actions.
- Minimize watch-history PII and support deletion/export/privacy controls.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Upload | start/resume/checksum/publish |
| Transcode | queue age/job duration/success/rendition |
| Playback | startup/rebuffer/stall/quality/completion |
| Feed | RPS/p50/p95/p99/empty/fallback |
| Ranking | candidate/filter/rank/diversity/feedback |
| Engagement | action success/duplicate/counter lag |
| Search | query latency/index lag/zero-result |
| Rights | claim/block/region/monetization state |
| Moderation | backlog/quarantine/appeal/error |
| Notifications | send/delivery/delay/opt-out |

Trace upload→media→rights→catalog→feed→CDN→watch. Propagate Short/channel/request/device IDs. Redact watch PII/private metadata and rotate sensitive IDs. Alert on upload backlog, feed fallback, CDN miss, origin egress, rank drift, copyright mismatch, moderation backlog, watch lag, rebuffer increase.

---

## 15 — Simulation

### Learning objective

Demonstrate Shorts upload/transcode, personalized feed, subscription/trending, autoplay prefetch, watch history, engagement/comments, remix/audio rights, copyright/moderation, monetization, and failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 500000000 | 10000 | 2000000000 |
| shorts_uploads_per_day | Shorts uploads/day | Slider | 20000000 | 1000 | 500000000 |
| shorts_views_per_day | Shorts views/day | Slider | 50000000000 | 100000 | 500000000000 |
| concurrent_viewers | Concurrent viewers | Slider | 100000000 | 100 | 500000000 |
| feed_rps | Peak feed RPS | Slider | 3000000 | 1 | 50000000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.98 | 0 | 1 |
| lookahead_count | Prefetched Shorts | Slider | 4 | 1 | 10 |
| engagement_events_per_second | Engagement events/s | Slider | 2000000 | 1 | 100000000 |
| claimed_short_ratio | Copyright-claimed ratio | Slider | 0.05 | 0 | 1 |

### Required scenarios

1. Record/edit/save/publish Short.
2. Resume interrupted upload.
3. Generate renditions/segments/thumbnail/caption.
4. Hold for copyright/moderation/age.
5. Publish public/private/unlisted Short.
6. Merge subscribed/interest/fresh/trending candidates.
7. Filter private/blocked/age/copyright/region.
8. Autoplay and bounded prefetch.
9. Fail CDN edge/origin/ranker.
10. Remix eligible audio/video.
11. Hot likes/dislikes/comments/shares.
12. Replay duplicate watch/engagement events.
13. Search hashtag/topic/audio/channel.
14. Reconcile watch history/offline.
15. Creator analytics and monetization update.

### Acceptance checks

- Resume creates one published Short.
- Held/blocked Shorts do not enter feed/CDN.
- Private/unlisted visibility is enforced.
- Prefetch is bounded.
- Duplicate watch/engagement is not counted twice.
- Copyright change propagates to delivery/remix.
- Feed fallback remains available when ranker fails.

See `simulation-spec.md`.

---

## 16 — Design Challenge

Design YouTube Shorts for 500 million DAU, 20 million uploads/day, and 50 billion views/day.

**Learner deliverables**

1. Requirements/capacity.
2. Upload/edit/publish architecture.
3. Media/CDN/ABR sizing.
4. Channel/subscription/watch-history.
5. Candidate/recommendation ranking.
6. Search/hashtag/audio/remix.
7. Comments/engagement/notifications.
8. Copyright/moderation/monetization.
9. Failure/scaling/cost.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Why is Shorts delivery different from long-form? | Continuous autoplay, low startup, prefetch, short session rank |
| Q02 | Beginner | Why direct upload? | Avoid app-server proxy and support resume |
| Q03 | Intermediate | How do subscriptions affect feed? | Candidate source plus ranking; not necessarily exclusive timeline |
| Q04 | Intermediate | How is watch history used? | Low-latency recent features plus batch reconciliation |
| Q05 | Intermediate | How is vertical playback scaled? | ABR ladder, segments, CDN, bounded prefetch |
| Q06 | Intermediate | How are copyright claims enforced? | Rights match/region/policy gate before publish/delivery |
| Q07 | Advanced | How do you rank a cold-start Short? | Freshness/explore/topic candidates and diversity |
| Q08 | Advanced | How do you avoid repeated feedback loops? | Diversity, exploration, novelty, session cap |
| Q09 | Advanced | How are hot comments/counters handled? | Shards/aggregates/partitioned threads |
| Q10 | Advanced | How are offline watch events reconciled? | Event IDs, timestamps, sequence, idempotent totals |
| Q11 | Advanced | How do private/unlisted Shorts differ? | Authorization in catalog/feed/manifest/CDN |
| Q12 | Advanced | How does ranker fail safely? | Subscriptions/cache/trending fallback with policy filter |
| Q13 | Advanced | How are remix rights resolved? | Canonical source/audio asset and current region policy |
| Q14 | Advanced | How is search kept fresh? | Publish outbox/index pipeline and stale fallback |
| Q15 | Advanced | Which consistency differs? | Policy strong; history/feed/search/ranking eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Upload/views/feed/history scale |
| Architecture/data flow | 15 | Upload/media/catalog/feed/CDN/events |
| Shorts ranking/social | 20 | Subscription/interest/fresh/trending/counters |
| Media/CDN/playback | 20 | Resumable upload/ABR/prefetch/CDN |
| Rights/moderation/security | 15 | Copyright/privacy/region/audit |
| Analytics/monetization | 10 | Creator/revenue/watch/QoE |
| Cost/reliability/observability | 10 | Estimates/failover/metrics |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
