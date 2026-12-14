# CS-078 — Design Music Streaming Platform

> **Content status:** Educational reference design. This case proposes a music streaming platform and does not claim to describe the private infrastructure of Spotify, Apple Music, Amazon Music, YouTube Music, or another named provider.
>
> **Source alignment:** The catalogue identifies this as Case 78 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-078 |
| System name | Global music streaming platform |
| Real-world reference | Spotify, Apple Music, Amazon Music, YouTube Music are illustrative comparisons |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 78 |
| Difficulty | Intermediate |
| Short description | A large-scale music service covering artist ingestion, audio processing, catalog/rights, search/playlists, device playback, offline, streaming CDN, recommendations, social features, ads, and analytics. |
| Primary users | Listeners, artists, labels, curators, advertisers, moderators, operators |
| Key concepts | Audio catalog, ingest, transcode, CDN, rights, playback queue, cross-device sync, offline, playlist, recommendation, listening events |
| Related component IDs | CMP-001 (Load Balancer); CMP-008 CDN |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Listeners stream from mobile, web, desktop, TV, speakers, and offline devices.
- Catalog includes artist/album/track/podcast/audiobook/playlist metadata and regional rights.
- Audio objects are prepared in multiple quality/codec/container variants where needed.
- Playback and entitlement are separate from catalog and recommendation.
- All values are illustrative.

---

## 01 — Story

An artist or label uploads a track. The ingestion service validates ownership, catalog metadata, rights, source file, duration, loudness, codec, and region. Processing transcodes audio, extracts fingerprints/features, generates previews/artwork, and publishes an eligible catalog record.

A listener signs in and selects a profile/device. Catalog/search retrieves tracks, albums, artists, playlists, podcasts, or audiobooks. Entitlement service verifies subscription/free/advertising plan, region, device, copyright, offline lease, and availability.

Playback service returns audio asset/CDN URL or cached/offline state. Device loads a small buffer, reports position/skip/complete events, and synchronizes queue/playback across devices. Playlist state, likes/follows, listening history, and session context feed recommendation and analytics.

Free listeners may receive ads and limited controls. Premium/offline listeners receive playback and download entitlement. Cross-device, smart-speaker, car, and TV clients need protocol-independent queue/state.

### Actors

1. **Listener/client:** Search/play/queue/cache/device/profile.
2. **Artist/label:** Upload/metadata/rights/release/analytics.
3. **Identity/account:** Profile/session/device/plan.
4. **Catalog/search:** Track/album/artist/playlist/index.
5. **Ingest/audio:** Validate/transcode/loudness/fingerprint.
6. **Rights/entitlement:** Region/plan/download/offline.
7. **Object/CDN:** Encoded audio/artwork/lyric/cache.
8. **Playback/queue:** Device state, position, shuffle, repeat.
9. **Playlist/social:** Create/follow/collaborate/share.
10. **Recommendation:** Home/mixes/radio/next track.
11. **Ads/analytics:** Free tier, campaign, listening, creator.

### Core journey

1. Artist uploads source and metadata.
2. Audio processing creates variants/features/previews.
3. Rights/catalog publish eligible track.
4. Listener authenticates/device/profile.
5. Search/browse/recommend returns catalog.
6. Entitlement selects plan/region/asset.
7. CDN/cache/offline supplies audio.
8. Queue/playback state synchronizes.
9. Listening events update history/recommendation.
10. Analytics/ads/creator reports aggregate eligible events.

### Problem boundaries

This case covers end-to-end music ingest, catalog/rights, playback/CDN/offline, queue/device synchronization, playlists/social, recommendation, ads, analytics, and operations. It does not claim named-provider internals or a complete podcast/video implementation.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | User/profile/account/device/session | Must |
| FR-02 | Artist/label upload/metadata/rights | Must |
| FR-03 | Search/browse track/album/artist/playlist | Must |
| FR-04 | Stream/pause/seek/shuffle/repeat/queue | Must |
| FR-05 | Cross-device playback synchronization | Must |
| FR-06 | Offline download/license/cache | Should |
| FR-07 | Playlist/public/private/collaborative | Must |
| FR-08 | Save/like/follow/share | Must |
| FR-09 | Personalized radio/mixes/discovery | Must |
| FR-10 | Regional/plan/asset entitlements | Must |
| FR-11 | Free/premium/ad delivery | Must |
| FR-12 | Lyrics/chapters/chapter? captions | Should |
| FR-13 | Listening history/analytics | Must |
| FR-14 | Moderation/report/takedown/review | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Playback startup | p95 below 1 s warm |
| NFR-02 | Availability | 99.95% control; 99.99% playback |
| NFR-03 | Audio continuity | minimal rebuffer/interrupt |
| NFR-04 | Scale | hundreds millions listeners |
| NFR-05 | Regional rights | plan/region/track authoritative |
| NFR-06 | Offline | encrypted/expiring entitlement |
| NFR-07 | Search latency | p95 below 300 ms |
| NFR-08 | Recommendation | batch/nearline hybrid |
| NFR-09 | Privacy/security | listening/account/device |
| NFR-10 | Observability | playback/CDN/queue/rights/events |

### Out of scope

Named-provider architecture, exact audio codec internals, DRM vendor, complete video/podcast, ad exchange.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 1 billion |
| DAU | 300 million |
| Concurrent streams | 100 million |
| Catalog tracks | 100 million |
| Listening events/s | 10 million |
| Average audio bitrate | 160 kbps |
| Search RPS | 500,000 |
| Playlist changes/s | 100,000 |
| Regions | 50 |

### Back-of-envelope calculations

- Peak audio downstream = `100 million × 160 kbps = 16 terabits/s`.
- 10 million listening events/s require partitioned streams and bounded reconcile.
- 100 million tracks × metadata/audio variants requires catalog and object scale.
- 500,000 search RPS requires distributed index/cache.
- 300 million DAU × queues/history/playlists requires sharded stores.

### Capacity implications

CDN/audio object delivery dominates egress. Catalog/search/rights run regionally. Queue/playback state is low-latency. Listening events feed batch/nearline. Offline and ad entitlement require separate services.

---

## 04 — Naive Architecture

One app server streams source MP3 from local storage and stores users/catalog/playlists in one database.

**Problems**

- App server origin bottleneck.
- No quality/codec/device variants.
- One catalog/rights region.
- Queue/history inconsistency.
- No offline/DRM/ads.
- Search and recommendation overload.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Origin proxy | bandwidth | object/CDN/cache |
| Poor codec | device/bandwidth | asset ladder |
| Rights mismatch | unauthorized playback | authoritative entitlement |
| Cross-device conflict | wrong queue/position | sequence/device state |
| Offline expiration | unavailable | renewal/revoke |
| Hot track | origin/CDN spike | cache/prewarm |
| Search stale | poor discovery | outbox/index |
| Queue hot key | write contention | partition/sequence |
| Skip/stale event | bad recommendation | dedup/reconcile |
| Free ad gap | monetization | ad session policy |
| Private playlist leak | privacy | scoped key/authorization |
| Region catalog stale | compliance | region replica/policy |

---

## 06 — Architecture Evolution

### V1 — Catalog and direct playback

One catalog and source asset.

### V2 — Audio processing/CDN

Variants, loudness, fingerprints, object/CDN.

### V3 — Entitlement/offline

Plan/region/device/rights and offline lease.

### V4 — Playback/queue cross-device

Player state, queue, shuffle, repeat, position.

### V5 — Playlist/search/recommendation

Catalog index, social playlist, recommendations.

### V6 — Regional ad/analytics resilience

Regional catalog/rights/CDN/cache, event/ad/analytics recovery.

### Proposed architecture

1. Artist upload and audio processing.
2. Catalog/rights publish eligible track.
3. Listener auth/profile/device/plan.
4. Search/browse/recommend returns catalog.
5. Entitlement validates plan/region/device/offline.
6. CDN/cache/offline supplies audio.
7. Queue/playback sync state.
8. Listening events feed history/recommendation.
9. Playlist/social/ads consume separate services.
10. Analytics/creator reports aggregate.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | API/playback/playlist/control |
| CMP-008 | CDN | Audio/artwork/asset delivery |
| TBD | Identity/Profile | Account/profile/device/session |
| TBD | Artist Upload | Source/metadata/rights |
| TBD | Audio Processing | Transcode/loudness/fingerprint |
| TBD | Catalog/Rights | Track/album/artist/region/plan |
| TBD | Search/Discovery | Index/category/lyrics/playlist |
| TBD | Entitlement | Plan/region/device/offline |
| TBD | Object/CDN | Encoded audio/artwork |
| TBD | Playback/Queue | Queue/state/position/device |
| TBD | Playlist/Social | Create/follow/collaborate/share |
| TBD | Recommendation | Home/radio/mixes/next |
| TBD | Ads/Monetization | Free tier/ad/session/revenue |
| TBD | Listening Analytics | Events/history/creator |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/auth/sessions` | Device account session |
| GET | `/v1/catalog?q=&type=` | Search/browse |
| GET | `/v1/tracks/{id}/playback` | Entitlement/audio |
| POST | `/v1/playback/state` | Queue/position/playback |
| GET | `/v1/playback/state` | Cross-device state |
| POST | `/v1/playlists` | Create playlist |
| PATCH | `/v1/playlists/{id}` | Edit/collaborate |
| POST | `/v1/tracks/{id}/save` | Save/like |
| POST | `/v1/listening/events` | Play/skip/complete |
| POST | `/v1/downloads` | Offline entitlement |
| GET | `/v1/recommendations/home` | Personalized home |

### Illustrative data model

**catalog_tracks**

| Field | Type | Purpose |
|---|---|---|
| track_id | UUID/ULID | Track |
| artist/album | IDs | Metadata |
| genre/language | fields | Search/recommend |
| duration_ms | integer | Playback |
| state | enum | Draft/held/published |
| audio_asset_key | opaque | CDN asset |
| rights region/plan | fields | Entitlement |

**playback_state**

| Field | Type | Purpose |
|---|---|---|
| listener/profile/device | IDs | Scope |
| queue | ordered list | Queue |
| current_track | ID | Active |
| position_ms | integer | Resume |
| shuffle/repeat | fields | Mode |
| state_seq | integer | Reconcile |
| updated_at | timestamp | Device sync |

**listening_events**

| Field | Type | Purpose |
|---|---|---|
| event_id | UUID | Idempotency |
| listener/profile/device | IDs | Scope |
| track/session | IDs | Attribution |
| action | enum | Play/skip/complete/save |
| played_ms/ratio | fields | Label |
| occurred_at | timestamp | Event |

**playlist_items**

| Field | Type | Purpose |
|---|---|---|
| playlist_id | ID | Playlist |
| track_id | ID | Item |
| position | integer | Order |
| added_by | ID | Collaborator |
| state_seq | integer | Concurrency |

---

## 08 — Data Flow

### Artist publish

1. Artist uploads source and metadata.
2. Ingest validates ownership/file/rights.
3. Audio processing creates variants/features/previews.
4. Rights/catalog publish eligible track.
5. Search/recommendation/index/CDN receive event.

### Playback

1. Listener chooses track/playlist/radio.
2. Entitlement validates plan/region/device/offline.
3. Playback service resolves asset/quality/CDN.
4. Device buffers and streams.
5. Queue/playback state writes sequence updates.
6. Listening events update history/recommendation.

### Cross-device sync

1. Device writes queue/position/action with state sequence.
2. State service resolves latest sequence/active device.
3. Other devices receive state update.
4. Conflicting stale writes are ignored/reconciled.

### Offline

1. Listener requests track/playlist download.
2. Entitlement validates plan/region/device/storage.
3. Device receives encrypted asset/offline lease.
4. Periodic renewal/revoke updates lease.

### Playlist/search/recommendation

1. Playlist/search/recommendation reads catalog/rights.
2. Eligibility filter removes unavailable/blocked.
3. Playlist operations update position/state idempotently.
4. Recommendation consumes listening/session events.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Audio origin loss | 5xx/checksum | alternate/restore/CDN |
| Rights outage | timeout/mismatch | fail closed |
| CDN edge failure | 5xx/latency | alternate edge/origin |
| Queue conflict | state_seq mismatch | latest/active reconcile |
| Device offline stale | heartbeat/lease | renew/reconcile |
| Search stale | index lag | catalog fallback/reindex |
| Event pipeline lag | lag metric | replay/reconcile |
| Playlist hot key | write contention | partition/sequence |
| Recommendation outage | timeout/error | popular/search fallback |
| Offline revoke | lease mismatch | deny/revoke |
| Ad provider fail | timeout/error | no-ad/free fallback |
| Region catalog stale | policy mismatch | authoritative recheck |

---

## 10 — Scaling

### Media plane

Object/CDN serves encoded audio/artwork. Quality ladders support low bandwidth. Client caches reduce repeated egress. Origin shields protect object storage.

### Catalog/rights

Catalog/search/rights are regionally replicated. Track/artist/playlist indexes sharded. Availability policy is versioned.

### Playback/queue

State is partitioned by listener/profile/device. Sequence numbers reconcile stale writes. Queue items use bounded ordered representations.

### Listening/events

Events partition by listener/session/track. Nearline aggregates update recent activity; batch updates recommendation/analytics. Duplicates use event IDs.

### Playlist/recommendation

Playlist writes use MVCC/sequence. Collaborative/recommendation candidates are cacheable with rights/session scope.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| CDN/audio cache | startup | egress/storage |
| Full offline | continuity | DRM/storage |
| Strong queue consistency | predictable | write coordination |
| Eventual listening | throughput | temporary history |
| Multiple quality | device/network | variants/storage |
| Free ads | monetization | latency/provider risk |
| Collaborative playlist | UX | conflict resolution |
| Strict rights | compliance | availability dependency |
| Deep recommendation | relevance | cost/latency |

---

## 12 — Cost

### Cost drivers

- CDN egress and object storage.
- Audio variants/transcode/fingerprints.
- Catalog/search/rights replicas.
- Queue/playback state/listening events.
- Offline storage/license.
- Recommendation/training/analytics.
- Ads/notifications/support.

### Estimation worksheet

Let `C` = concurrent streams, `B` = audio bitrate, `T` = tracks, `V` = variants, `E` = listening events/s.

- Peak downstream = `C × B`.
- Catalog storage = `T × metadata + variants`.
- Audio egress = concurrent-hours × B.
- Event cost = `E × retention × partition`.
- Search/recommendation cost = RPS × feature/index/ranker.

Use provider CDN/storage/audio/ML pricing.

---

## 13 — Security

- Authenticate listener/profile/device and rotate sessions.
- Sign audio/offline/artist upload URLs.
- Enforce region/plan/track/device rights before cache.
- Encrypt source/offline/audio/control and restrict origin.
- Protect playlist/private account/social state.
- Validate uploaded audio/container/hash/ownership.
- Audit rights/catalog/admin/playlist/download actions.
- Detect account/device abuse, bot plays, scraping, credential sharing.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Playback | startup/rebuffer/stall/quality/seek |
| CDN | hit/miss/origin/egress/latency |
| Catalog | freshness/search/index/region |
| Rights | plan/region/device/offline denial |
| Queue | state conflict/latency/sequence |
| Listening | play/skip/complete/duplicate/lag |
| Playlist | write conflict/latency/follow |
| Recommendation | candidate/rank/fallback |
| Ads | fill/error/impression/completion |

Propagate listener/profile/device/track/session/request IDs. Redact credentials and PII. Alert on startup/rebuffer, CDN hit drop, rights mismatch, queue conflict, offline revoke, event lag, search stale, ad fill fail, and origin loss.

---

## 15 — Simulation

### Learning objective

Demonstrate catalog/rights/audio, playback/CDN/offline, queue/cross-device, playlist/search/recommendation, ads/listening analytics, and failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| registered_users | Registered users | Slider | 1000000000 | 10000 | 5000000000 |
| concurrent_streams | Concurrent streams | Slider | 100000000 | 100 | 1000000000 |
| catalog_tracks | Catalog tracks | Slider | 100000000 | 10000 | 1000000000 |
| listening_events_per_second | Listening events/s | Slider | 10000000 | 1 | 100000000 |
| search_rps | Search RPS | Slider | 500000 | 1 | 50000000 |
| audio_bitrate_kbps | Audio kbps | Slider | 160 | 32 | 3200 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.98 | 0 | 1 |
| region_count | Regions | Slider | 50 | 1 | 100 |

### Required scenarios

1. Artist upload/process/publish.
2. Search/rights/region/filter.
3. Play/seek/shuffle/repeat/queue.
4. Cross-device state conflict.
5. Offline download/renew/revoke.
6. CDN edge/origin failure.
7. Popular track cache spike.
8. Playlist collaborative conflict.
9. Recommendation/ranker fallback.
10. Free tier ad provider fail.
11. Listening event duplicate/lag.
12. Region catalog/rights takedown.

### Acceptance checks

- Playback denied without plan/region/device/rights.
- Queue sequence resolves stale writes.
- Offline asset/lease cannot outlive entitlement.
- CDN hit and event duplicate are measurable.
- Search/catalog reflects takedown.
- Private playlist cannot leak.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design a music streaming platform for 300 million DAU, 100 million concurrent streams, 100 million tracks, 10 million listening events/s, 50 regions, and 160 kbps audio.

**Learner deliverables**

1. Requirements/capacity.
2. Artist ingest/audio.
3. Catalog/rights/search.
4. CDN/playback/offline.
5. Queue/cross-device.
6. Playlist/social.
7. Recommendation/ads.
8. Listening analytics.
9. Security/reliability/cost.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Why separate playback from catalog? | Media control and asset/data planes |
| Q02 | Beginner | How is audio cached? | Variant/CDN/client cache |
| Q03 | Intermediate | How are rights enforced? | Region/plan/device/track at entitlement |
| Q04 | Intermediate | How is queue sync reconciled? | Device/state sequence and latest active |
| Q05 | Intermediate | How is offline secure? | Encrypted asset plus expiring lease |
| Q06 | Intermediate | How are playlists versioned? | Ordered items and state sequence |
| Q07 | Advanced | How does CDN fail? | Alternate edge/origin/shield |
| Q08 | Advanced | How is a popular track scaled? | Prewarm/cache/partition/rate |
| Q09 | Advanced | How are listening events used? | History/ranking/analytics dedup |
| Q10 | Advanced | How are free ads handled? | Ad session/seat/fill/fallback |
| Q11 | Advanced | How are cross-device conflicts resolved? | Intent active-device/time/sequence |
| Q12 | Advanced | How is search freshness maintained? | Catalog outbox/index pipeline |
| Q13 | Advanced | How are track variants chosen? | Device/network/plan/offline |
| Q14 | Advanced | How are regional takedowns applied? | Catalog/CDN/search entitlement purge |
| Q15 | Advanced | Which consistency differs? | Rights strong; history/recommendation eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Users/tracks/streams/events |
| Architecture/data flow | 15 | Ingest/catalog/playback/events |
| Catalog/rights/search | 15 | Region/plan/track/index |
| Audio/CDN/offline | 20 | Variants/cache/download/entitlement |
| Queue/device/playlist | 15 | Sync/conflict/collaboration |
| Recommendation/ads/analytics | 15 | Mix/radio/ad/listening |
| Security/reliability/cost | 10 | Rights/audit/failover/cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
