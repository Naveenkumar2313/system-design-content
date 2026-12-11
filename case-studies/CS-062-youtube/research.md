# CS-062 — Design YouTube

> **Content status:** Educational reference design. This case proposes a YouTube-like video platform and does not claim to describe YouTube's proprietary implementation.
>
> **Source alignment:** The catalogue identifies this as Case 62 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-062 |
| System name | YouTube-like video platform |
| Real-world reference | YouTube; other streaming/video platforms are illustrative, not asserted architectures |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 62 |
| Difficulty | Intermediate |
| Short description | A global UGC video platform that ingests and transcodes uploads, streams adaptive media through a CDN, discovers/searches/ranks videos, supports channels/comments/shorts/live/creators, and delivers notifications. |
| Primary users | Viewers, creators, advertisers, moderators, operators |
| Key concepts | UGC upload, object storage, transcode, HLS/DASH, ABR, CDN, search/recommendation, live, Shorts, watch history, monetization |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

- Creators upload arbitrary videos; platform validates, encodes, packages, indexes, moderates, and publishes.
- Viewers discover content through search, home, subscriptions, related, Shorts, and watch history.
- Playback is HLS/DASH/ABR through CDN; origin/CDN do not serve unapproved or private uploads.
- Live streaming uses ingest/transcode/low-latency distribution and chat, distinct from VOD.
- Illustrated figures are not actual YouTube numbers.

---

## 01 — Story

A creator uploads a 4K video. The upload service creates a durable session and a scoped object-storage URL. The client uploads chunks/directly and completion triggers transcoding.

The processing pipeline creates multiple resolutions/codecs, subtitles, thumbnails, audio, manifests, and moderation checks. Published videos become searchable and receive a candidate catalog entry.

A viewer searches or opens a recommended video. Playback API validates visibility/entitlement, returns the best manifest and CDN path, and records watch progress. Watch/search/interaction events feed recommendation/ranking.

### Actors

1. **Client:** Upload, search, watch, interact, live chat.
2. **API Gateway:** Auth/control/routing/rate.
3. **Channel/user:** Identity/profile/subscription.
4. **Upload service:** Session/metadata/quota.
5. **Ingest/transcode:** Validate/encode/segment/thumbnail.
6. **Catalog/search:** Title/description/metadata/index.
7. **Recommendation:** Home/related/Shorts ranking.
8. **Playback/CDN/DRM:** Manifest/segments/cache.
9. **Moderation/rights:** Policy, copyright, regional availability.
10. **Analytics/notification:** Views, watch time, events, alerts.

### Core journey

1. Creator initiates upload.
2. Bytes go direct to object storage.
3. Transcode worker creates renditions/subtitles/thumbnails.
4. Moderation/policy/rights validate publication.
5. Catalog/search indexes approved video.
6. Viewer requests title/recommendation/search.
7. Playback API returns manifest/CDN/entitlement.
8. Client streams via ABR.
9. Watch/search/interaction events feed ranking.
10. Live and Shorts use separate ingestion/recommendation patterns.

### Problem boundaries

This case covers upload, transcode, VOD/live/Shorts, search/recommendation, channels/subscriptions/comments, watch history, notifications, CDN/DRM, moderation, and monetization. It does not claim proprietary YouTube architecture or implement provider-specific DRM.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Authenticate/manage channels/profiles | Must |
| FR-02 | Upload/schedule/edit/delete videos | Must |
| FR-03 | Generate rendition/subtitle/thumbnail/manifest | Must |
| FR-04 | Stream HLS/DASH with ABR | Must |
| FR-05 | Search/categorize/recommend | Must |
| FR-06 | Like/dislike/comment/share/subscribe/playlists | Must |
| FR-07 | Watch history/continue/position | Must |
| FR-08 | Live ingest/chat/viewer count/replay | Should |
| FR-09 | Shorts short-video feed | Should |
| FR-10 | Notifications for uploads/live/comments | Should |
| FR-11 | Creator analytics/monetization | Should |
| FR-12 | Rights/region/age/moderation | Must |
| FR-13 | Offline/download policy | Should |
| FR-14 | Captions/multiple audio/quality | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Video startup | Illustrative p95 < 2 s warm CDN |
| NFR-02 | Upload durability | Uploaded bytes survive upload failure |
| NFR-03 | Availability | 99.99% playback/data-plane target |
| NFR-04 | Scale | Billions of views/uploads |
| NFR-05 | Search latency | Illustrative p95 < 300 ms |
| NFR-06 | Recommendation freshness | Batch and online hybrid |
| NFR-07 | Security | DRM/signed URL/rights/authorization |
| NFR-08 | Cost | Tiered storage/CDN/transcode |
| NFR-09 | Moderation | Pre/post policy/event pipelines |
| NFR-10 | Live latency | Product-specific 2–10 s target |

### Out of scope

Exact proprietary infrastructure, codec internals, DRM vendor, live contribution protocols, exact private ranking.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 2 billion |
| Daily active users | 500 million |
| Peak concurrent viewers | 100 million |
| Videos uploaded/day | 500,000 |
| Average source size | 500 MiB |
| Video views/day | 10 billion |
| Average stream bitrate | 5 Mbit/s |
| Search RPS peak | 2 million |
| Comment/interaction RPS peak | 1 million |

Calculations:

- `500,000 × 500 MiB ≈ 238.42 TiB/day` source upload.
- `100 million × 5 Mbit/s = 500 Tbit/s` simplified peak downstream.
- `10 billion views/day` require CDN edge, origin offload, manifest/metadata, and recommendation scale.
- Average video delivery is not equal to source storage; store original plus renditions/segments/subtitles.

---

## 04 — Naive Architecture

### Simplest viable design

One app server receives upload and MP4 file, stores it, and streams bytes to clients.

**Components**
- Web/mobile
- App server
- Local disk/database

**Flow**
1. Upload MP4.
2. Store metadata.
3. Stream whole file.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

It demonstrates upload/playback but cannot ABR, device formats, CDN, concurrent viewers, transcoding, moderation, search/recommendation, or live.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| App-proxy media | Bandwidth/capacity | Direct object/CDN |
| One format/bitrate | Rebuffer/device fail | ABR renditions |
| Original only | Slow seek/legacy | Segment/manifest |
| Metadata hot | Search/catalog delay | Cache/index |
| Source/master failure | Lost upload | Upload session/checksum |
| Copyright/licensing | Abuse/legal risk | Rights metadata/claims |
| Hot upload/release | CDN/origin spike | Prewarm/region |
| Live vs VOD | Mixed queue | Separate live ingest |
| Moderation backlog | Unsafe content | Async queue/policy |
| Recommendation hot | Compute/cold | Batch/online hybrid |

---

## 06 — Architecture Evolution

### V1 — Single origin MP4

Upload/app stream/metadata. Low scale.

### V2 — Object storage/transcode

Direct upload, worker pipeline, renditions.

### V3 — HLS/DASH/CDN

Segments/ABR/manifests and edge delivery.

### V4 — Catalog/search/recommendation

Metadata/search/index/ranking.

### V5 — Live/Shorts/comments/subscriptions

Specialized live ingest/Shorts ranking/social features.

### V6 — Regional/multi-CDN/resilience

Replicated origin/catalog/moderation/recommendation and edge capacity.

### Proposed evolved architecture

1. Creator uploads via session/direct object.
2. Ingest/transcode produces renditions/segments/subtitles.
3. Moderation/rights/metadata publishes video.
4. Catalog/search/index.
5. Playback API validates region/rights/subscription.
6. CDN serves manifest/segments.
7. Watch events update history/recommendation.
8. Live uses separate ingest/edge.
9. Shorts uses specialized short-video pipeline.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | API/control/CDN routing |
| TBD | Client | Upload/watch/ABR/notifications |
| TBD | API Gateway | Auth/routing/rate |
| TBD | User/Channel | Identity/profile/subscription |
| TBD | Upload/Ingest | Session/metadata/quota |
| TBD | Transcode | Renditions/segments/thumbnails |
| TBD | Catalog/Search | Metadata/index |
| TBD | Recommendation | Candidate/rank |
| TBD | Playback API | Manifest/entitlement/position |
| TBD | Object/Origin/CDN | Video segment storage/edge |
| TBD | DRM/License | Key/entitlement |
| TBD | Live | RTMP/WebRTC ingest/LL-HLS/SRT |
| TBD | Chat/Notification | Live chat/subscriptions |
| TBD | Moderation/Rights | Policy/license/content |
| TBD | Analytics | QoE/watch/revenue |

---

## 08 — Data Flow

### Upload

1. Upload session.
2. Direct object upload.
3. Outbox/processing event.
4. Validate/transcode/thumbnail.
5. DRM/package.
6. Metadata/index/publish.

### Playback

1. Search/watch selection.
2. Playback entitlement.
3. Manifest/license.
4. CDN segments.
5. ABR.
6. Watch progress event.

### Live

1. Live ingest server receives stream.
2. Transcode/layer/segment.
3. Chat/participant/notification.
4. Recording archives VOD.

### Recommendation

1. Watch/search/engagement events.
2. Feature pipeline.
3. Candidate/rank.
4. Catalog/rights filter.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Upload failure | Checksum/session | Resume/retry/abort |
| Transcode fail | Job/health | Retry/DLQ alternate |
| Segment missing | CDN/player/manifest | Republish/multi-origin |
| CDN outage | Edge health | Region/DNS/origin fallback |
| DRM failure | License error | Reauth/key/region |
| Catalog outage | API health | Cache/read replica |
| Recommendation outage | Latency | Popularity fallback |
| Live ingest outage | Stream health | Backup ingest/record |
| Moderation backlog | Queue age | Scale/quarantine |
| Watch history loss | Sync mismatch | Idempotent upsert |

---

## 10 — Scaling

- CDN is primary data plane.
- Origin/segment storage regional/replicated.
- Transcode queue independent.
- Catalog/search/cache/replicas independent.
- Watch history batch/partition.
- Recommendation batch/online split.
- Live ingest/edge separate from VOD.
- Shorts dedicated ranking/feed.

---

## 11 — Trade-Offs

| Choice | Benefit | Limitation |
|---|---|---|
| App upload proxy | Central control | Bandwidth |
| Direct upload | Scale | Signed URL/validation |
| HLS/DASH | ABR/device | Packaging |
| CDN | Low latency | Cost/purge |
| Batch recommendation | Stable/cost | Freshness |
| Online recommendation | Fresh | Serving/compute |
| Live mux | Low latency | Complexity |
| Recording VOD | Replay | Storage/edit |

---

## 12 — Cost

### Cost categories

Upload/storage, transcoding, CDN egress, origin, search/catalog, recommendation, live, moderation, DRM, watch history, notification, analytics.

### Estimation worksheet

Let:

- `V` = views/day
- `B` = average Mbps
- `D` = hours/view
- `U` = uploads/day
- `S` = source bytes/upload

`peak_gbps ≈ concurrent_viewers × bitrate /1000`.

`source_storage/day ≈ U × S`.

`transcoded_storage is source × rendition_factor × replica`.

---

## 13 — Security

- Auth/profile/role/channel.
- Signed upload/download/manifests.
- DRM/license.
- Region/licensing/entitlement.
- Copyright/moderation/privacy.
- CDN/origin private access.
- Audit upload/claim/delete.
- Rate-limit abuse.

---

## 14 — Observability

### Metrics

Upload success/latency, transcoding queue/lag, CDN hit/egress, segment failure, startup/rebuffer, bitrate, watch progress, search, recommendation, live latency, moderation backlog, subscription/entitlement.

### Alerts

- Segment/manifest missing.
- CDN/origin failure.
- Transcode backlog.
- Rebuffer/startup spike.
- DRM/license failure.
- Live ingest/record fail.

---

## 15 — Simulation

### Learning objective

Demonstrate upload/transcode/CDN/ABR/search/recommend/live/rights/watch.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_viewers | Concurrent viewers | Slider | 100000000 | 100 | 1000000000 |
| average_bitrate_mbps | Average Mbps | Slider | 5 | 0.5 | 100 |
| uploads_per_day | Uploads/day | Slider | 500000 | 1 | 10000000 |
| source_mib | Source MiB | Slider | 500 | 1 | 100000 |
| cdn_hit_ratio | CDN hit | Slider | 0.99 | 0 | 1 |
| live_share | Live share | Slider | 0.05 | 0 | 1 |

### Required scenarios

1. Upload/transcode/publish.
2. HLS/DASH/CDN/ABR.
3. Search/recommendation.
4. Region/license.
5. Watch history.
6. Live ingest/replay.
7. CDN/origin fail.
8. DRM failure.
9. Moderation backlog.
10. Shorts ranking.

---

## 16 — Design Challenge

Build YouTube-like VOD/live/Shorts for billions of users.

**Requirements**
- Upload/transcode.
- CDN/ABR.
- Search/recommend.
- Channel/comments/subscriptions.
- Watch history/live/moderation.
- Rights/DRM/analytics.

**Deliverables**
1. Architecture/workflows.
2. Ingest/transcode.
3. Playback/CDN.
4. Search/recommend.
5. Live/Shorts.
6. Rights/moderation.
7. Failure/cost.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Why no app-server MP4? | CDN/seek/ABR |
| Q02 | Beginner | HLS vs DASH? | Manifest/segment ecosystems |
| Q03 | Intermediate | How is upload scaled? | Direct object/checksum/outbox |
| Q04 | Intermediate | How is CDN filled? | Prewarm/on-demand origin |
| Q05 | Intermediate | How is recommendation scalable? | Candidate/rank/batch/online |
| Q06 | Advanced | How is live different? | Low-latency ingest/edge/chat |
| Q07 | Advanced | How is region licensed? | Entitlement/catalog |
| Q08 | Advanced | How is moderation added? | Async pre/post pipeline |
| Q09 | Advanced | How is Shorts distinct? | Short candidate/feed playback |
| Q10 | Advanced | How is DRM enforced? | License/key/entitlement |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Upload, viewers, storage |
| Ingest/transcode | 15 | Master/variants |
| Playback/CDN/ABR | 20 | HLS/DASH/edge |
| Search/recommend | 15 | Catalog/rank/watch |
| Live/Shorts | 10 | Ingest/feed/chat |
| Rights/moderation | 15 | DRM/license/safety |
| Reliability/cost/observability | 15 | QoE, origin, cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
