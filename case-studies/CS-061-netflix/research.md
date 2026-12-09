# CS-061 — Design Netflix

> **Content status:** Educational reference design. This case proposes a Netflix-like video-on-demand platform and does not claim to describe Netflix's private architecture.
>
> **Source alignment:** The catalogue identifies this as Case 61 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-061 |
| System name | Netflix-like Video Streaming Platform |
| Real-world reference | Netflix, Prime Video, Disney+, Hulu are product examples, not asserted architectures |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 61 |
| Difficulty | Intermediate |
| Short description | A global video-on-demand system covering ingestion/transcoding, HLS/DASH packaging, DRM, CDN delivery, entitlement, search/recommendation, profiles/watch history, and offline policy. |
| Primary users | Viewers, creators/licensors, encoding, catalog, recommendation, operations |
| Key concepts | VOD, ingest, transcode, HLS/DASH, segments/manifests, CDN, origin, DRM/license, recommendation, watch history |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-09 |

### Scope and assumptions

- Baseline is subscription video-on-demand, not live streaming.
- Original masters enter an ingest/transcode pipeline.
- HLS/DASH manifests reference encrypted multi-bitrate segments.
- CDN serves segments/manifests/artwork; origin stores immutable assets.
- Playback requires authentication/entitlement and region/license policy.
- All traffic/storage figures are illustrative assumptions.

---

## 01 — Story

A viewer opens the app, authenticates, chooses a profile, browses/retrieves catalog metadata, and selects a title. Playback service validates subscription, device, region, and license window, then returns a manifest and DRM/license policy.

The client fetches segments from CDN, selects bitrate based on ABR, and reports playback/QoE/watch progress. The watch-history service updates continue-watching and recommendation events.

Content teams upload masters. Ingestion validates and queues transcoding to multiple codecs/resolutions, subtitles/audio tracks, DRM packaging, manifests, thumbnails, and metadata. CDN prewarm and origin replication prepare popular releases.

### Actors

1. **Viewer/client:** Browse/search/play/pause/seek/profile/watch.
2. **API gateway:** Auth/control/catalog/playback requests.
3. **Catalog/search/recommendation:** Metadata/discovery/ranking.
4. **Subscription/entitlement:** Plan/region/device/availability.
5. **Playback/watch history:** Manifest/session/position.
6. **Ingest/transcode:** Master processing/variants.
7. **Object storage/origin:** Masters/renditions/segments/manifests.
8. **CDN:** Global segment/manifest delivery.
9. **DRM/license:** Encryption keys/license.
10. **Analytics:** QoE/playback/recommendation.

### Core journey

1. Authenticate and choose profile.
2. Browse/search/recommendation loads catalog.
3. Playback API validates entitlement/region.
4. Client receives manifest/license URL.
5. CDN serves HLS/DASH segments.
6. ABR adapts.
7. Playback progress updates watch history.
8. Recommendation pipeline uses allowed viewing events.

### Problem boundaries

This case covers VOD ingest/transcode/packaging, catalog/search/recommendation, entitlement, playback/CDN/DRM, watch history, and operations. It does not claim named provider internals or implement live streaming/codecs.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Register/authenticate/profile/subscription | Must |
| FR-02 | Browse/search catalog | Must |
| FR-03 | Personalized recommendation | Must |
| FR-04 | Stream HLS/DASH adaptive renditions | Must |
| FR-05 | Subtitles/audio tracks and parental controls | Must |
| FR-06 | Continue watching/watch history | Must |
| FR-07 | Region/license/entitlement validation | Must |
| FR-08 | Download/offline policy | Should |
| FR-09 | Ingest/transcode/package content | Must |
| FR-10 | DRM/license secure playback | Must |
| FR-11 | QoE/playback analytics | Must |
| FR-12 | Multiple devices/concurrent sessions | Should |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Startup latency | Illustrative p95 < 2 s warm CDN |
| NFR-02 | Playback availability | 99.99% edge/manifest |
| NFR-03 | Rebuffering | Measured by QoE |
| NFR-04 | Scale | Millions concurrent |
| NFR-05 | CDN efficiency | High hit and origin offload |
| NFR-06 | Security | DRM/signed/entitlement |
| NFR-07 | Region | Licensing and residency |
| NFR-08 | Storage/cost | Tiered encoding/origin/CDN |
| NFR-09 | Catalog consistency | Entitlement strong for playback |
| NFR-10 | Observability | Playback/CDN/recommendation |

### Out of scope

Live streaming, codec implementation, named provider private architecture, and exact proprietary recommendation formula.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 500 million |
| Daily active users | 100 million |
| Peak concurrent viewers | 20 million |
| Average stream bitrate | 5 Mbit/s |
| Median viewing | 60 minutes |
| Titles | 50,000 |
| Source hours/title | 2 |
| Playback API RPS peak | 2 million |
| Catalog reads/day | 1 billion |

Bandwidth:

- `20 million × 5 Mbit/s = 100 Tbit/s` simplified peak downstream.
- CDN/edge must absorb media. Origin serves misses and control, not normal segment traffic.
- 2 million playback control RPS must include manifest/license/session/history, not only media.

Storage:

- Source, renditions, codecs, audio, subtitles, DRM/segments, thumbnails, manifests, and replicas.
- 50,000 × 2 source hours is 100,000 source hours; each title receives many derived assets.
- Retention must account for licensing and archive.

---

## 04 — Naive Architecture

### Simplest viable design

Store one MP4 and stream it from one origin.

**Components**
- Web/mobile
- MP4 origin
- Playback API

**Flow**
1. Fetch title.
2. Stream MP4.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

It is simple but cannot device-adapt, seek efficiently, region/license, CDN scale, or handle segments/DRM.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Single MP4 | Device/seek/bandwidth | HLS/DASH renditions |
| Origin all traffic | Cost/scale | CDN/edge |
| No ABR | Rebuffer | Multi-bitrate manifest |
| DRM bypass | Unauthorized | License/DRM |
| Region/license | Wrong availability | Entitlement |
| Catalog hot | Control latency | Cache/search |
| Watch write hot | DB overload | Batch/upsert/partition |
| Cold release | CDN stampede | Prewarm/region |
| Segment missing | Playback failure | Integrity/version |
| Subtitle/audio mismatch | UX/availability | Track validation |

---

## 06 — Architecture Evolution

### V1 — Single origin MP4

Simple but low scale.

### V2 — HLS/DASH multi-bitrate

Encode renditions and segment playback.

### V3 — CDN/origin

Cache segment/manifest/artwork globally.

### V4 — Entitlement/DRM

Validate profile/subscription/region/device and issue license.

### V5 — Catalog/recommend/watch history

Discovery and continue watching.

### V6 — Regional resilience

Replicate origin/catalog/cache and route by health/license.

### Proposed evolved architecture

1. Ingest master.
2. Transcode/segment/package subtitles/audio.
3. Encrypt/DRM and publish immutable asset.
4. Catalog/search stores metadata/licensing.
5. Playback API validates entitlement.
6. Manifest/license issued.
7. Client fetches CDN segment.
8. ABR adapts.
9. Watch history and analytics update.
10. Recommendations rank titles.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | API/control/edge routing |
| TBD | Client | Manifest/ABR/DRM/watch |
| TBD | API Gateway | Auth/control/rate |
| TBD | User/Profile/Subscription | Identity/plan/profile |
| TBD | Catalog/Search | Metadata/index/license |
| TBD | Playback | Manifest/license/session |
| TBD | Ingest/Transcode | Master/rendition/segment |
| TBD | Object Storage/Origin | Content/manifest |
| TBD | CDN | Edge delivery |
| TBD | DRM/License | Content key/license |
| TBD | Watch History | Progress/continue |
| TBD | Recommendation | Candidate/rank |
| TBD | Analytics | QoE/playback |
| TBD | Broker | Async events |

---

## 08 — Data Flow

### Ingest

1. Upload master.
2. Validate/checksum/provenance.
3. Transcode renditions/codecs.
4. Segment audio/video/subtitles.
5. Package/encrypt DRM.
6. Publish catalog/manifest/assets.

### Playback

1. Auth/profile/subscription/region.
2. Get title entitlement.
3. Return manifest/license.
4. CDN serves segments.
5. ABR adapts.
6. Progress event updates history.

### Recommendation

1. Watch/search/rating events.
2. Feature pipeline.
3. Candidate/rerank.
4. Catalog metadata/artwork.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Origin/CDN outage | Health/QoE | Region/fallback/prewarm |
| Missing segment | Player/request 404 | Republish/multi-origin |
| DRM/license failure | License error | Reauth/key/region retry |
| Entitlement stale | Playback denied | Authoritative subscription |
| Catalog outage | API health | Cache/read replica |
| Transcode failure | Job status | Retry/alternate worker |
| Watch history loss | Sync mismatch | Idempotent upsert |
| Region licensing | Content availability | Deny/region route |
| Cold release | CDN miss spike | Prewarm/cache |

---

## 10 — Scaling

- CDN edge is primary media scale.
- Origin/region immutable assets.
- Catalog/search/cache independent.
- Transcode queue/worker scale.
- Watch history partition/batch.
- Recommendation batch/online split.
- Prewarm releases and regional caches.
- Load balancer API/control independent.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| HLS/DASH | ABR/device | Packaging/version |
| DRM | Security | License/latency |
| CDN | Low latency/offload | Regional/egress |
| Multi-origin | Failover | Replication/storage |
| Download | Offline | DRM/storage/license |
| Batch recommendation | Cost | Stale |
| Online recommendation | Fresh | Serving/latency |

### HLS vs DASH

HLS and DASH both use manifests/segments/ABR. Device/codecs, packaging, encryption, and ecosystem determine selection.

---

## 12 — Cost

### Cost categories

Source/storage/renditions/encoding/CDN egress/origin/DRM/catalog/recommendation/watch history/analytics.

### Estimation worksheet

Let:

- `C` = concurrent viewers
- `B` = Mbps
- `H` = hours/day

`peak_gbps = C × B / 1000`.

Storage and encoding must include source, renditions, subtitle/audio, replicas, and lifecycle.

---

## 13 — Security

- Auth/profile/subscription/region.
- Signed short-lived manifest/license/download.
- DRM key isolation.
- Private origin and CDN access.
- TLS/control.
- Audit entitlement/payment/license.
- Device/concurrency and offline limits.

---

## 14 — Observability

### Metrics

Startup, rebuffer, bitrate, segment failure, CDN hit, origin, license, entitlement, playback success, watch progress, recommendation, catalog, QoE.

### Alerts

- Segment/manifest missing.
- CDN/origin/license failure.
- Rebuffer/QoE spike.
- Entitlement/catalog outage.
- Transcode backlog.

---

## 15 — Simulation

### Learning objective

Demonstrate ingest/transcode, HLS/DASH, CDN, ABR, entitlement/DRM, recommendations, watch history, and release traffic.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_viewers | Viewers | Slider | 20000000 | 100 | 100000000 |
| average_bitrate_mbps | Mbps | Slider | 5 | 0.5 | 100 |
| cdn_hit_ratio | CDN hit | Slider | 0.99 | 0 | 1 |
| transcoding_titles_per_day | Titles/day | Slider | 100 | 1 | 100000 |
| region_count | Regions | Slider | 10 | 1 | 100 |
| drm_failure_probability | DRM failure | Slider | 0 | 0 | 1 |

### Required scenarios

1. Ingest/transcode/publish.
2. Playback/CDN/ABR.
3. Region/license.
4. Segment/origin miss.
5. DRM failure.
6. Peak release.
7. Watch history sync.
8. Recommendation outage.
9. Region/CDN failure.
10. Offline download.

### Acceptance checks

- Segment/manifest asset state consistent.
- Playback requires entitlement/license.
- CDN origin miss/failure modeled.
- Watch progress idempotent.
- Values labeled estimates.

---

## 16 — Design Challenge

Build a global VOD platform with multi-bitrate ingest, CDN, DRM, entitlement, catalog, recommendation, watch history, and 20 million concurrent viewers.

**Requirements**
- Ingest/transcode/packaging.
- HLS/DASH/CDN/ABR.
- DRM/region/subscription.
- Search/recommend/watch.
- Reliability/cost.

**Deliverables**
1. Architecture.
2. Ingest/playback flow.
3. Catalog/entitlement.
4. CDN/DRM.
5. Recommendation/history.
6. Failure/cost.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Why segment video? | Seek/ABR/device |
| Q02 | Beginner | Origin vs CDN? | Durable source vs edge |
| Q03 | Intermediate | How is ABR selected? | Bandwidth/buffer/device |
| Q04 | Intermediate | What is DRM? | Key/license protected playback |
| Q05 | Intermediate | How is entitlement enforced? | Subscription/region/device |
| Q06 | Advanced | How is cold release handled? | Prewarm/multi-region |
| Q07 | Advanced | How is watch history scaled? | Partition/batch/upsert |
| Q08 | Advanced | How are recommendations updated? | Event/features/batch/online |
| Q09 | Advanced | How is manifest consistency maintained? | Immutable asset/version |
| Q10 | Advanced | How does CDN origin fail over? | Health/multi-origin/region |
| Q11 | Advanced | How are downloads secured? | DRM/offline/license |
| Q12 | Advanced | How are subtitles packaged? | Tracks/manifests/locales |
| Q13 | Advanced | How is startup low? | Cache/manifest/edge |
| Q14 | Advanced | How is region/license queried? | Catalog entitlement service |
| Q15 | Advanced | How is storage tiered? | Source/rendition/lifecycle |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Users, bitrate, storage |
| Ingest/transcode | 15 | Master/variants |
| Playback/CDN/ABR | 20 | HLS/DASH/edge |
| Entitlement/catalog | 15 | Region/subscription |
| Recommendation/history | 15 | Profile/events/rank |
| Security/reliability | 15 | DRM, origin, failover |
| Cost/observability | 10 | QoE, storage, CDN |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
