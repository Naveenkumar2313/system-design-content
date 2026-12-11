# CS-068 — Design Video Streaming Platform

> **Content status:** Educational reference design. This case proposes a subscription video-on-demand platform and does not claim to describe Netflix, Prime Video, Disney+, or another named provider.
>
> **Source alignment:** The catalogue identifies this as Case 68 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-068 |
| System name | Global subscription video-on-demand platform |
| Real-world reference | Netflix, Prime Video, Disney+, Hulu are illustrative comparisons |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 68 |
| Difficulty | Intermediate |
| Short description | A globally distributed VOD platform covering authentication/profiles, catalog/search, ingest/transcode/packaging, entitlement/licensing, DRM, CDN ABR playback, watch history, downloads, recommendations, billing, and observability. |
| Primary users | Subscribers, profiles/devices, creators/licensors, operators, support |
| Key concepts | VOD, object storage, transcode, HLS/DASH, ABR, CDN, DRM, entitlement, licensing, recommendations, watch history |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

- Baseline is subscription video-on-demand for movies, shows, episodes, and documentaries.
- Masters enter an ingest/transcode pipeline and become segmented manifests, captions, and multiple audio tracks.
- Playback requires profile/account entitlement, subscription state, region/license state, device limit, and DRM policy.
- CDN serves manifests, segments, subtitles, artwork, and offline assets where allowed.
- Control-plane catalog/entitlement and data-plane media delivery are separated.
- All workload figures and latency targets are illustrative.

---

## 01 — Story

A subscriber signs in and chooses a profile. The account service authenticates the session, loads plan/device state, and applies profile preferences and parental controls. Catalog services expose genres, movies, series, episodes, popularity, search, and personalized shelves.

A viewer selects a title. Playback service checks active subscription, region, profile maturity, license window, concurrent-stream limit, and purchase/rental/entitlement rules. It returns a manifest, DRM/license parameters, subtitle/audio options, and CDN routes.

The client fetches a manifest and adapts among encrypted HLS/DASH renditions. It seeks, pauses, switches audio/subtitles, and changes quality. Periodic watch progress updates profile-specific continue-watching and recommendation events. Downloads create an encrypted offline entitlement and remain playable while the license policy permits.

Content operators ingest masters and metadata. Transcode services generate multiple resolutions/codecs, audio tracks, subtitles, thumbnails, chapters, and encrypted manifests. Catalog licensing sets release windows and regions. CDN prewarming prepares expected launches.

### Actors

1. **Subscriber/profile:** Login, browse, play, continue, download, manage account.
2. **Mobile/web/TV/console client:** Catalog, ABR, DRM, subtitles, offline license.
3. **API gateway/load balancer:** TLS, auth, routing, quota, availability.
4. **Identity/account:** User, profile, session, device, parental controls.
5. **Billing/subscription:** Plan, payment, renewal, concurrent entitlement.
6. **Catalog/licensing:** Titles, episodes, genres, regions, windows, metadata.
7. **Search/recommendation:** Text search and personalized shelves.
8. **Ingest/transcode:** Master validation, renditions, segments, captions.
9. **Object origin/CDN:** Media, manifests, artwork, offline assets.
10. **DRM/license:** Decryption key and device license.
11. **Playback/watch history:** Session, position, QoE, continue watching.
12. **Operations/moderation:** Release, remove, support, audit, alerts.

### Core journey

1. Authenticate account and select profile.
2. Load catalog/search/recommendation metadata.
3. Select title and request playback.
4. Validate subscription/profile/region/license/concurrency.
5. Return manifest and DRM/license URL.
6. Client streams from CDN and adapts bitrate.
7. Watch progress writes profile-specific history.
8. Recommendation/search consume permitted viewing events.
9. Download/offline authorization creates expiring device entitlement.
10. Licensing expiry publishes catalog removal or playback denial.

### Problem boundaries

This case covers VOD ingest/transcode, catalog/search/recommendation, entitlement/licensing, profiles/watch history, billing, CDN/DRM/ABR, downloads, and operations. It does not claim proprietary provider architecture or implement a complete codec/DRM vendor.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Register/login/manage account/session/devices | Must |
| FR-02 | Multiple profiles and parental controls | Must |
| FR-03 | Browse/search catalog by genre/title/person/topic | Must |
| FR-04 | Personalized recommendations and trending | Must |
| FR-05 | Movies/shows/episodes/documentaries metadata | Must |
| FR-06 | HLS/DASH playback with ABR | Must |
| FR-07 | Subtitles and multiple audio languages | Must |
| FR-08 | Play/pause/seek/resume profile-specific history | Must |
| FR-09 | Subscription/billing/plan/concurrent playback | Must |
| FR-10 | Region/license/release window validation | Must |
| FR-11 | DRM/license secure playback | Must |
| FR-12 | Eligible offline downloads | Should |
| FR-13 | Content ingest/transcode/packaging | Must |
| FR-14 | QoE/QoS playback analytics | Must |
| FR-15 | Account/report/support/audit operations | Should |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Startup latency | p95 below 2 s warm CDN |
| NFR-02 | Playback availability | 99.99% manifest/CDN target |
| NFR-03 | Rebuffer ratio | Below 1% product target |
| NFR-04 | Catalog consistency | Entitlement/license strong at playback |
| NFR-05 | Concurrent scale | tens millions |
| NFR-06 | CDN efficiency | high cache hit; origin shield |
| NFR-07 | Security | DRM/signed URLs/device/account controls |
| NFR-08 | Regionality | residency/license/age controls |
| NFR-09 | Durability | masters/renditions/manifests |
| NFR-10 | Observability | playback/CDN/entitlement/recommendation |

### Out of scope

Provider-private infrastructure, exact codec internals, ad auction systems, live streaming, and exact proprietary recommendation formulas.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered accounts | 500 million |
| DAU | 150 million |
| Peak concurrent streams | 30 million |
| Monthly catalog titles | 100,000 |
| Average delivered bitrate | 5 Mbit/s |
| Catalog RPS | 1 million peak |
| Playback starts/s | 500,000 peak |
| Watch progress events/s | 1 million |
| Region count | 50 |
| Renditions/title | 20–40 |

### Back-of-envelope calculations

- Average downstream = `30 million × 5 Mbit/s = 150 terabits/s` peak.
- Playback starts = 500,000/s require entitlement, manifest, CDN route, and DRM capacity.
- A 50-region catalog requires regional replicas or cache partitions.
- 100,000 titles × 20–40 renditions produce significant segment/manifest and storage capacity.
- Watch-progress events at 1 million/s require batch/stream aggregation and idempotency.

### Capacity implications

CDN egress dominates cost. Object storage and replicas dominate archived media. Transcode workers scale by title/release. Catalog/search/entitlement run stateless regionally with caches and replicated metadata. Origin shields protect object storage.

---

## 04 — Naive Architecture

One application server stores catalog metadata and serves source video files. Playback has no entitlement, DRM, segmentation, CDN, or history.

```text
Subscriber
    |
    v
 App Server
  /       \
Catalog   Source Video
```

**Problems**

- App server is origin/proxy bottleneck.
- Full files cause startup/rebuffer.
- No device/profile/subscription/region entitlements.
- No DRM or offline controls.
- One server cannot handle global traffic.
- Catalog/licensing changes are inconsistent.

### Naive architecture diagram

See `architecture.png`.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| App origin proxy | latency/egress | CDN/object origin |
| Full-file delivery | startup/rebuffer | segment/ABR/manifest |
| Stale entitlement | unauthorized playback | authoritative entitlement check |
| License expiration | unauthorized stream/download | short-lived license/entitlement |
| Concurrent stream abuse | cost/policy | device/session limit |
| Hot release | origin/CDN spike | prewarm/regional cache |
| Region mismatch | licensing risk | region-aware catalog/playback |
| Codec incompatibility | device failure | codec ladder/capability |
| Offline license lost | downloaded content unavailable | renew/revoke |
| Watch-history delay | continue stale | batching with idempotency |
| Search stale | poor discovery | outbox/index pipeline |
| Recommendation outage | poor UX | trending/editorial fallback |

---

## 06 — Architecture Evolution

### V1 — Catalog and direct playback

Catalog database, app server, direct video source.

### V2 — Transcode and segment

Masters become renditions, manifests, segments, captions, thumbnails.

### V3 — CDN and origin shielding

Global edge segments/manifests, origin shield, cache warming.

### V4 — Entitlement and DRM

Profile/account/plan/region/license/device checks and short-lived media license.

### V5 — Search/recommendation/history

Catalog/search index, personalization, profile watch history, continue watching.

### V6 — Regional offline/multi-device resilience

Regional control plane, replicated catalog/license, offline entitlement, multi-region failover.

### Proposed architecture

1. Identity loads account/profile/device/parental state.
2. Catalog/search/recommendation exposes region-license-filtered content.
3. Ingest/transcode creates variants/manifests/subtitles/audio.
4. Licensing attaches region/window/DRM/audio policy.
5. Playback validates subscription/profile/concurrency/license.
6. DRM/license returns short-lived key.
7. CDN serves encrypted segments and manifests.
8. Client ABR adapts and sends progress.
9. Watch history/recommendation consume allowed events.
10. Offline license is device/profile bound and expiring.

See `architecture-evolved.png`.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Catalog/playback/control distribution |
| TBD | Client | Browse/play/download/ABR/DRM/subtitles |
| TBD | API Gateway | Auth/routing/quota/abuse |
| TBD | Identity/Profile | Account/profile/parental/device/session |
| TBD | Subscription/Billing | Plan/payment/renewal/concurrency |
| TBD | Catalog/Licensing | Title/episode/region/window/removal |
| TBD | Search/Recommendation | Text/discovery/ranking/shelves |
| TBD | Ingest/Transcode | Master validate/encode/segment/thumbnail |
| TBD | Packaging/DRM | HLS/DASH/encryption/audio/subtitle |
| TBD | Object Origin | Masters/renditions/segments/manifests |
| TBD | CDN/Origin Shield | Edge media/artwork delivery |
| TBD | Entitlement/Playback | Account/profile/license/concurrency |
| TBD | DRM License | Short-lived content key/license |
| TBD | Watch History | Position/continue/completed |
| TBD | Offline Service | Download/license/renew/revoke |
| TBD | Analytics/Monitoring | QoE/views/revenue/failures |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/auth/sessions` | Login/device session |
| GET | `/v1/accounts/{id}/profiles` | Profiles |
| GET | `/v1/catalog?q=&genre=` | Browse/search |
| GET | `/v1/catalog/{title}` | Title/detail |
| GET | `/v1/profiles/{id}/recommendations` | Personalized shelf |
| GET | `/v1/playback/{title}/session` | Entitlement/manifest/license |
| POST | `/v1/playback/sessions/{id}/progress` | Watch position |
| GET | `/v1/profiles/{id}/continue` | Continue watching |
| POST | `/v1/downloads` | Create offline request |
| POST | `/v1/downloads/{id}/license` | Offline license |
| DELETE | `/v1/profiles/{id}/history/{title}` | Remove history |
| GET | `/v1/subscriptions/{account}` | Plan/billing state |

### Illustrative data model

**titles**

| Field | Type | Purpose |
|---|---|---|
| title_id | UUID/ULID | Stable title |
| kind | enum | Movie/series/episode |
| metadata_key | ID | Catalog metadata |
| maturity | enum | Age/parental |
| state | enum | Ingest/held/published/removed |
| original_language | locale | Default |

**licenses**

| Field | Type | Purpose |
|---|---|---|
| license_id | UUID | License |
| title_id | ID | Content |
| region | ISO/set | Availability |
| start_at/end_at | timestamp | Window |
| plan_entitlement | enum/set | Included/purchase/rental |
| drm_profile | ID | Key/license policy |

**profiles/watch_progress**

| Field | Type | Purpose |
|---|---|---|
| profile_id | ID | Profile |
| title_id | ID | Watched title |
| episode_id | ID/null | Episode |
| position_ms | integer | Resume |
| completed | boolean | Completion |
| updated_at | timestamp | Idempotent reconcile |

**playback_sessions**

| Field | Type | Purpose |
|---|---|---|
| session_id | UUID | Stream session |
| account/profile/device | IDs | Entitlement scope |
| title/episode | IDs | Content |
| region | ISO | License |
| started/expires | timestamp | Concurrency lease |

---

## 08 — Data Flow

### Ingest and publish

1. Content team uploads master/checksum to ingestion.
2. Ingest validates codec/container/audio/subtitle/duration.
3. Transcode creates multiple resolutions/codecs/bitrates.
4. Segmenter/packager creates HLS/DASH, thumbnails, manifests, subtitles.
5. DRM packaging encrypts segments and publishes key references.
6. Catalog/licensing creates metadata/region/window/entitlement.
7. CDN prewarm/cache population occurs for launch.
8. Publication atomically exposes catalog and media after checks.

### Playback

1. Client authenticates profile/device.
2. Playback API checks subscription/profile/region/license/concurrency.
3. Manifest and subtitle/audio URLs plus DRM/license parameters return.
4. License server verifies account/device/profile/lease.
5. CDN delivers encrypted manifests/segments.
6. ABR selects rendition based on bandwidth/device/buffer.
7. QoE/watch progress reports return separately.

### Watch history and recommendations

1. Client sends position with session/action IDs.
2. Watch service validates profile/title and writes progress.
3. Continue-watching/ranking consume permitted events.
4. Offline/duplicate events reconcile idempotently.
5. Recommendation pipeline updates allowed profile features.

### Download

1. Client requests eligible title/audio/subtitle/quality.
2. Offline entitlement checks subscription/license/device/storage.
3. Device downloads encrypted segments/assets.
4. License is fetched for offline period.
5. Renewal/revoke removes or denies future playback.

### Catalog/licensing change

1. Licensor updates region/window/price/availability.
2. License service validates and publishes version.
3. Catalog/search cache is invalidated or versioned.
4. Playback rechecks authoritative/current license.
5. Expired content leaves catalog or becomes unavailable by region.

See `data-flow.md`.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Ingest upload loss | checksum/incomplete master | resume/retry/DLQ |
| Transcode worker fail | lease/queue age | retry bounded/DLQ |
| Packaging inconsistency | manifest asset check | block publish/rebuild |
| CDN edge outage | 5xx/latency | alternate route/cache |
| Origin shield fail | cache miss/egress | standby origin/reduced ladder |
| Entitlement outage | auth/latency | cached lease/fail closed |
| DRM license outage | license error | retry/cache where permitted |
| Subscription stale | mismatch | refresh authoritative billing |
| Concurrent stream abuse | session count | revoke/subscribe/limit |
| Region/license mismatch | policy version | deny playback/remove catalog |
| Watch-history delay | event lag | buffered reconcile |
| Search stale | index lag | catalog fallback/reindex |
| Regional outage | health | regional failover/read-only |
| Offline revocation | license poll | revoke encrypted playback |

---

## 10 — Scaling

### Control plane

Identity, catalog, search, recommendation, entitlement, billing, and watch history run stateless regionally behind load balancers. Databases/caches partition by account/profile/title/region. License state is strongly consistent for playback decisions.

### Media plane

Origin shields protect object storage. CDN edges serve manifests/segments/subtitles/artwork. A codec/resolution ladder supports devices. Segment lengths balance startup latency and cache efficiency.

### Transcode

Jobs partition by title/audio/resolution/codec. Priority queues handle premium releases. Autoscaling handles backlog while separate DRM/packaging queues prevent media bottlenecks.

### Recommendations

Candidate retrieval is broad and low cost. Filters remove unavailable/title-licensed/age-restricted content before ranking. Offline batch features and streaming session features combine in a bounded candidate/ranking cascade.

### Offline

Downloads are region/license/device scoped. Expiring licenses are renewed when network becomes available. Revocation updates the device license even if catalog caches remain stale.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| CDN segments | scale/startup | cache/storage/egress |
| Short segments | startup/seek | more manifest requests |
| Long segments | cache efficiency | startup/seek |
| DRM | security/license | key/license dependency |
| Broad codec ladder | device support | storage/transcode |
| Strong entitlement | compliance | availability dependency |
| Cached entitlement | resilience | stale/revocation delay |
| Deep recommendation | relevance | compute/cold start |
| Batch features | cheap/fresh enough | slower feedback |
| Offline license | UX | revocation/renewal |

---

## 12 — Cost

### Cost drivers

- CDN egress, cache fill, origin shield.
- Master/rendition/segment/object storage and replicas.
- Transcode/packaging/subtitle/audio jobs.
- DRM/license infrastructure.
- Catalog/search/feature/recommendation compute.
- Watch history/events/analytics.
- Billing, support, monitoring, regional replication.

### Estimation worksheet

Let `C` = concurrent streams, `B` = average bitrate, `D` = days, `T` = titles, `V` = rendition variants, `S` = storage size, `H` = CDN hit ratio.

- Peak downstream = `C × B`.
- CDN monthly egress ≈ `concurrent-hours × B × (1 - cache?) × 3600 / bytes` with provider pricing.
- Storage/month ≈ `T × V × S × replica_count × retention`.
- Transcode cost ≈ title-minute × codec/rendition × region price.
- Event cost = watch/catalog/recommendation events × retention/index cost.

Use provider-specific pricing for production estimates.

---

## 13 — Security

- Strong account MFA/session/device recovery and secure token rotation.
- Profile authorization rechecked for watch, history, parental, and download.
- Playback requests require subscription/profile/region/device/license/concurrency.
- Use signed URLs/manifests and short-lived DRM licenses.
- Encrypt masters/renditions and restrict origin/storage keys.
- Validate content upload file, malware, codec/container, and checksum.
- Protect search/catalog/admin APIs with least privilege and audit.
- Minimize and encrypt profile/watch/PII data.
- Revoke devices/accounts/licenses and support support-operator audit.
- Monitor credential abuse, password sharing, session, and scraping patterns.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Catalog | RPS, latency, index freshness, region/license cache |
| Ingest | queue age, checksum, job duration, failure/DLQ |
| Transcode | job success, rendition, bitrate, packaging |
| Playback | start, rebuffer, stall, seek, resolution, QoE |
| CDN | hit/miss, 4xx/5xx, origin, byte, latency |
| Entitlement | denial, subscription, region, concurrency |
| DRM | license success/latency/revoke |
| Watch | progress lag, duplicate, reconciliation |
| Recommendation | candidate count, filter, fallback, freshness |
| Billing | renewal failure, decline, reconciliation |

Propagate account/profile/title/session/request/CDN IDs. Redact credentials and personal watch details. Alert on startup/rebuffer, CDN hit drop, origin egress, entitlement denials, DRM failure, license mismatch, catalog lag, watch lag, billing failures, and region outage.

---

## 15 — Simulation

### Learning objective

Demonstrate ingest/transcode/packaging, catalog/licensing, entitlement/DRM, CDN/ABR, recommendations/watch history, billing, downloads, and regional failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_viewers | Concurrent viewers | Slider | 30000000 | 100 | 100000000 |
| average_bitrate_mbps | Average Mbps | Slider | 5 | 0.5 | 100 |
| catalog_titles | Catalog titles | Slider | 100000 | 100 | 10000000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.99 | 0 | 1 |
| region_count | Regions | Slider | 50 | 1 | 100 |
| playback_starts_per_second | Playback starts/s | Slider | 500000 | 1 | 10000000 |
| transcoding_titles_per_day | Transcode titles/day | Slider | 1000 | 1 | 100000 |
| drm_failure_probability | DRM failure probability | Slider | 0 | 0 | 1 |
| watch_events_per_second | Watch events/s | Slider | 1000000 | 1 | 100000000 |

### Required scenarios

1. Ingest/transcode/package title.
2. Add subtitles and alternate audio.
3. Publish region/license window.
4. HLS/DASH/CDN/ABR playback.
5. Entitlement/subscription profile failure.
6. Concurrent stream limit.
7. DRM license failure/retry.
8. Hot release/CDN prewarm.
9. Origin/CDN miss/failover.
10. Continue watching/watch-history sync.
11. Personalized recommendation outage.
12. Download/license expiry/revoke.
13. Region/licensing takedown.
14. Billing renewal failure.
15. Regional service outage.

### Acceptance checks

- Playback is denied without valid entitlement/license.
- CDN segment/manifest miss is modeled.
- Watch progress is idempotent.
- Region and maturity filter catalog/playback.
- Download cannot outlive license.
- Recommendation filter excludes unavailable titles.
- Values are labeled estimates.

See `simulation-spec.md`.

---

## 16 — Design Challenge

Design a global VOD platform for 150 million DAU, 30 million peak concurrent streams, 500,000 playback starts/s, 100,000 catalog titles, and 50 regions.

**Learner deliverables**

1. Requirements/capacity.
2. Ingest/transcode/packaging architecture.
3. Catalog/licensing/entitlement.
4. CDN/ABR/DRM sizing.
5. Profiles/watch history.
6. Search/recommendation.
7. Billing/concurrency/offline.
8. Regional failover/security.
9. Cost/observability.
10. Simulation/failure recovery.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Why segment HLS/DASH media? | Cacheable, retryable, ABR and seek |
| Q02 | Beginner | Why CDN instead of app origin? | Global latency, scale, origin offload |
| Q03 | Intermediate | How is playback authorized? | Account/profile/plan/region/license/device/concurrency |
| Q04 | Intermediate | How do subtitles/audio tracks work? | Separate tracks/manifest languages and client selection |
| Q05 | Intermediate | How is watch progress reconciled? | Idempotent session/event, profile, episode, timestamp |
| Q06 | Intermediate | How does offline playback work? | Device-bound encrypted asset/license with expiry |
| Q07 | Advanced | How are DRMs and licenses separated? | Encrypted segment references short-lived key server |
| Q08 | Advanced | How does region licensing change catalog? | Versioned region license cache and authoritative check |
| Q09 | Advanced | How is a hot release prepared? | Prewarm/CDN/origin/rate and capability ladder |
| Q10 | Advanced | How does recommendation fail safely? | Editorial/trending fallback after licensing filters |
| Q11 | Advanced | How are concurrent streams limited? | Account/device session leases and revocation |
| Q12 | Advanced | How does entitlement fail? | Fail closed for playback unless lease policy allows |
| Q13 | Advanced | How is transcode backlog managed? | Priority queues, autoscale, codec partition |
| Q14 | Advanced | How is search freshness maintained? | Catalog outbox/index pipeline and stale fallback |
| Q15 | Advanced | Which consistency differs? | License/entitlement strong; catalog/recommendation/history eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | DAU/streams/catalog/license scale |
| Architecture/data flow | 15 | Ingest/control/playback/data plane |
| Catalog/search/recommendation | 15 | Regional metadata/rank/filter |
| Media/CDN/ABR/DRM | 25 | Transcode/package/edge/license |
| Profile/history/offline/billing | 15 | Auth/position/download/concurrency |
| Security/licensing/reliability | 10 | Entitlement/regional/audit/failover |
| Cost/observability | 10 | Estimation/metrics/alerts |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
