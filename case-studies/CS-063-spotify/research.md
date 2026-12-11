# CS-063 — Design Spotify

> **Content status:** Educational reference design. This case proposes a Spotify-like music streaming platform and does not claim to describe Spotify's proprietary architecture.
>
> **Source alignment:** The catalogue identifies this as Case 63 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-063 |
| System name | Spotify-like music streaming platform |
| Real-world reference | Spotify, Apple Music, Amazon Music, YouTube Music are product examples |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 63 |
| Difficulty | Intermediate |
| Short description | A global music streaming platform supporting catalog/search/playlists/offline/ads/recommendations/podcasts/audiobooks, with low-latency audio playback and synchronized state. |
| Primary users | Listeners, artists, creators, publishers, advertisers, operators |
| Key concepts | Audio catalog, transcoding, CDN, adaptive/offline playback, playlists, search, recommendation, listening events, subscriptions |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

- Supports user/auth/profile/free/premium, catalog/search/play/queue/playlist, collaboration, social listening, podcast/audiobook, recommendation, offline.
- Control plane manages catalog/account/playlist/preferences/subscription; data plane streams audio objects/CDN.
- Offline DRM/download entitlement and device sync are policy-dependent.
- All figures are illustrative.

---

## 01 — Story

A listener opens the app, authenticates, and selects a playlist or album. The catalog/search service returns track metadata and the playback service validates region/entitlement/device. It returns a short-lived audio manifest/URL or cached local track for offline.

The client streams or plays cached segments, reports position/skip/complete events, and synchronizes queue/playback across devices. Playlist changes, collaborative edits, likes, follows, and listening events feed catalog/search/recommendation.

### Actors

1. **Client:** Web/mobile/desktop playback/cache.
2. **API gateway:** Auth/control/rate.
3. **Catalog/search:** Track/album/artist/podcast.
4. **Playback/entitlement:** Manifest/device/offline DRM.
5. **Playlist:** Create/edit/follow/collaborate.
6. **Recommendation:** Home/mixes/discovery.
7. **Listening/event pipeline:** Events/watch/skip/replay.
8. **Object/CDN:** Encoded audio/artwork.
9. **Social/presence:** Listening activity/friends.
10. **Subscription/ad:** Free/premium/ad delivery.

### Core journey

1. Authenticate/profile.
2. Search/browse.
3. Request playback.
4. Entitlement/region validates.
5. Manifest/CDN URL/license.
6. Stream/cache/seek.
7. Listen event updates history/recommendation.
8. Playlist/social/offline sync.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | User registration/auth/profile/session | Must |
| FR-02 | Browse/search catalog | Must |
| FR-03 | Stream/pause/seek/shuffle/repeat | Must |
| FR-04 | Playlists/public/private/collaborative | Must |
| FR-05 | Save/follow/like | Must |
| FR-06 | Podcast/audiobook episodes/progress | Should |
| FR-07 | Offline download entitlement/protection | Should |
| FR-08 | Cross-device playback sync | Must |
| FR-09 | Recommendation/mixes/discovery | Must |
| FR-10 | Social listening/friends/activity | Should |
| FR-11 | Free/premium/ad delivery | Must |
| FR-12 | Analytics/listening history | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Playback startup | p95 < 1 s warm cache |
| NFR-02 | Availability | 99.95% control/99.99% playback |
| NFR-03 | Audio continuity | minimal interruption, adaptive cache/buffer |
| NFR-04 | Scale | millions concurrent |
| NFR-05 | Regional rights | catalog/entitlement |
| NFR-06 | Offline | verify entitlement and expiry |
| NFR-07 | Search latency | p95 < 300 ms |
| NFR-08 | Recommendation freshness | batch/nearline hybrid |
| NFR-09 | Privacy/security | profile/listening/offline token |
| NFR-10 | Fault tolerance | cache/CDN/session fallback |

### Out of scope

Exact proprietary catalog/recommendation/CDN/offline architecture.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 1 billion |
| Daily active users | 300 million |
| Concurrent listeners | 50 million |
| Tracks catalog | 100 million |
| Plays/day | 10 billion |
| Avg audio bitrate | 160 Kbps |
| Listening hours/DAU | 1.5 |
| Search RPS peak | 1 million |
| Playlist operations/day | 500 million |

Approximate streaming:

- `50 million × 160 Kbps ≈ 8 Tbit/s` active downstream.
- `10 billion × 30` minute etc. is separate duration estimate.
- 100 million tracks × metadata/replicas require catalog/search/index and licensing partition.

---

## 04 — Naive Architecture

A client calls an app server for MP3 bytes and catalog.

**Flow**
1. Auth.
2. DB lookup.
3. App streams MP3.

**Why fail**
- App bandwidth, no ABR/offline/rights/cache, slow catalog/search/recommendation.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| App proxies audio | Bandwidth | CDN/object |
| Buffer interruption | Poor UX | Cache/prefetch/ABR |
| Offline entitlement stale | Unauthorized | Signed/offline license |
| Hot catalog | DB latency | Cache/search index |
| Playlist hot write | Conflict/load | Partition/versioned list |
| Playback sync conflict | Wrong position | User/device/version upsert |
| Recommendation cold | Poor ranking | Candidate/batch/online |
| Rights region | Illegal delivery | Entitlement/region |

---

## 06 — Architecture Evolution

### V1 — App-server MP3

Simple but not scalable.

### V2 — Object/CDN segmented audio

Direct CDN playback and cache.

### V3 — Catalog/search/playlist

Separate metadata/index/state.

### V4 — Playback state/recommend/watch

Position, queue, history, ranking.

### V5 — Offline/social/live

Entitlement, downloads, sessions, podcasts/live.

### V6 — Regional/global HA

Regional cache/catalog/entitlement, replicated user state.

### Proposed architecture

1. Client auth/catalog/play.
2. Playback validates region/plan/device.
3. CDN delivers cache/offline asset.
4. Search/catalog metadata.
5. Playlist state/queue sync.
6. Listening event pipeline.
7. Recommendation/search refresh.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | API/playback control/distribution |
| TBD | Client | Playback/cache/queue/offline |
| TBD | API Gateway | Auth/routing/rate |
| TBD | Catalog/Search | Metadata/index |
| TBD | Playback/Entitlement | Plan/region/license/asset |
| TBD | Object/CDN | Audio/manifest/cache |
| TBD | Playlist | Track order/version |
| TBD | Recommendation | Candidate/rank/feed |
| TBD | Listening Event | Queue/watch/skip |
| TBD | Social/Presence | Friends/activity |
| TBD | Podcast/Audiobook | Episode/progress |
| TBD | Ads | Free-tier ad |
| TBD | Monitoring | QoE/cache/catalog |

---

## 08 — Data Flow

### Playback

1. User opens track.
2. Playback/entitlement validates.
3. CDN URL/cache/manifest.
4. Client buffers and plays.
5. Position events update history.

### Playlist

1. Create/edit/collaborate.
2. Version/track list persisted.
3. Cache/listeners sync.

### Recommendation

1. Candidate retrieval.
2. History/search/social features.
3. Ranking.
4. Catalog rights/region filter.

---

## 09 — Failure Scenarios

| Failure | Recovery |
|---|---|
| CDN/origin | fallback region/cache |
| Entitlement stale | authoritative recheck |
| Offline expiry | block/refresh |
| Playlist conflict | version/CAS |
| Search stale | replica/rebuild |
| Ad service | free-tier fallback |
| Live social | reconnect/poll |

---

## 10 — Scaling

- CDN primary audio delivery.
- Partition catalog/search/listen.
- Cache hot tracks/playlists.
- Event pipeline for listening/recommend.
- Regional entitlement/catalog.
- Offline/download quota.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| CDN | Low latency/offload | egress/cache |
| Local cache | Offline/startup | storage/expiry |
| SQL catalog | integrity | scale/search |
| Search index | discovery | lag/consistency |
| Live social | engagement | presence cost |

---

## 12 — Cost

Catalog, CDN/audio, search, recommendation, playlist, listening events, ads, DRM/offline, monitoring.

---

## 13 — Security

Auth, signed playback, DRM/offline, rights/region, account/device limits, playlist privacy, ad targeting consent.

---

## 14 — Observability

Startup, buffer/rebuffer, CDN, search, recommendation, playlist, listen events, offline, ad, rights.

---

## 15 — Simulation

Demonstrate playback, ABR/cache/offline, catalog/search, playlist, recommendation, ads, and rights.

---

## 16 — Design Challenge

Build Spotify-like streaming for 300 million DAU and 50 million concurrent listeners.

---

## 17 — AI Interview

Interview questions for playback, catalog, CDN, playlist, recommendations, offline, rights.

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | users, listeners, bitrate |
| Catalog/search | 15 | metadata/index |
| Playback/CDN/offline | 20 | audio delivery |
| Playlist/social | 15 | state/social |
| Recommendation | 15 | candidate/rank |
| Rights/ads | 10 | region/offline |
| Reliability/cost | 15 | cache/scale |
| **Total** | **100** | |
