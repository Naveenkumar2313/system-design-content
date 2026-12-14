# CS-077 — Design Podcast Platform

> **Content status:** Educational reference design. This case proposes a podcast platform and does not claim to describe the private infrastructure of Spotify, Apple Podcasts, YouTube, or another named provider.
>
> **Source alignment:** The catalogue identifies this as Case 77 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-077 |
| System name | Global podcast publishing and listening platform |
| Real-world reference | Spotify Podcasts, Apple Podcasts, YouTube, and RSS-based podcast systems are illustrative comparisons |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 77 |
| Difficulty | Intermediate |
| Short description | A podcast platform covering creator ingestion, episode metadata, RSS/native publishing, audio processing, CDN delivery, discovery, subscriptions/follows, playback progress, offline downloads, notifications, ads, and analytics. |
| Primary users | Podcasters, publishers, listeners, advertisers, moderators, operators |
| Key concepts | RSS, podcast feed, episode lifecycle, resumable playback, progress sync, subscriptions, downloads, CDN, chapters, transcripts |
| Related component IDs | CMP-001 (Load Balancer); CMP-008 CDN |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Creators publish through native upload or an external RSS feed.
- Episodes are long-form assets with title/description/artwork/season/number/enclosure/duration/chapter/transcript metadata.
- RSS and native catalog are synchronized through versioned ingestion.
- Playback uses range/CDN download for long audio and cross-device progress.
- Downloads, premium/paid episodes, subscriptions, ads, and analytics may apply.
- All values are illustrative.

---

## 01 — Story

A creator registers a show, validates artwork/category/description, and adds an RSS URL or initiates native upload. The ingestion service verifies feed reachability, parses podcast namespace fields and episode enclosures, validates ownership, and stores a canonical show/episode snapshot.

Native uploads create a resumable audio session. Source is validated, normalized, transcoded to supported formats/bitrates, and scanned for malware, duration, copyright/advertising policy, chapters, and transcripts. The publish pipeline creates immutable episode metadata and audio objects, updates search/discovery, and regenerates the public RSS feed where required.

A listener follows/subscribes to a show, receives new-episode notifications, and opens an episode. Catalog/playback service validates visibility/rights/plan, returns CDN audio URL or signed offline asset, and records position. Listening across devices reconciles latest profile-specific progress; the client supports seek, chapter navigation, speed, queue, sleep timer, and downloads.

RSS ingestion polls external feeds and handles additions/edits/deletes, enclosure redirects, GUID stability, duplicate detection, and feed retry. Native/hosted changes produce RSS snapshots without allowing external feeds to overwrite protected platform fields.

### Actors

1. **Creator/publisher:** Show/episode/upload/RSS/ownership/analytics.
2. **Listener:** Discover/follow/download/play/subscribe/review.
3. **Native publisher:** Draft/upload/audio/process/feed/catalog.
4. **RSS ingestion:** Poll/parse/dedup/version/retry.
5. **Catalog/search:** Show/episode/creator/category/transcript.
6. **Audio processing:** Transcode/loudness/chapters/transcript.
7. **Object/CDN:** Enclosure/audio/artwork/partial range.
8. **Playback/progress:** Position/queue/speed/chapter/offline.
9. **Subscriptions/notifications:** Follow, premium, new episode, push.
10. **Ads/analytics:** Episodes, downloads, listen-through, revenue.
11. **Moderation/rights:** Report, takedown, privacy, copyright.

### Core journey

1. Creator registers show and ownership.
2. Native/RSS publish creates show/episode source.
3. RSS/ingest validates GUID/feed/metadata/enclosure.
4. Audio processor validates/transcodes/chapters/transcript.
5. Catalog/search publishes eligible episode.
6. Listener follows/show/episode discovers.
7. Playback requests audio/range/CDN/download.
8. Progress sync reconciles cross-device position.
9. Notifications/subscriptions fire on release.
10. Analytics/ads/creator reports aggregate eligible events.

### Problem boundaries

This case covers podcast creator publishing, RSS/native synchronization, audio processing, catalog/search/discovery, playback/download/progress, follows/subscriptions/notifications, monetization/ads, creator analytics, and rights. It does not claim proprietary provider infrastructure or a complete ad auction system.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Creator/show/ownership/verification | Must |
| FR-02 | Native episode upload and resumable transfer | Must |
| FR-03 | RSS feed submission/sync/poll/retry | Must |
| FR-04 | Episode metadata/GUID/enclosure/season/number | Must |
| FR-05 | Audio validation/transcode/loudness/chapters/transcripts | Must |
| FR-06 | Catalog/search/category/show/episode discovery | Must |
| FR-07 | Stream/play/pause/seek/speed/chapter/sleep | Must |
| FR-08 | Follow/subscription and new-episode notifications | Must |
| FR-09 | Cross-device progress/continue/mark complete | Must |
| FR-10 | Offline download and entitlement | Should |
| FR-11 | Premium/paid/private episodes | Should |
| FR-12 | Reviews/ratings/comments/report | Should |
| FR-13 | Dynamic/static ads/analytics | Should |
| FR-14 | Creator analytics/download/listen-through/revenue | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Episode publishing | minutes for native; RSS poll interval |
| NFR-02 | Playback startup | p95 below 1 s warm CDN |
| NFR-03 | Range/download | resilient HTTP range and resume |
| NFR-04 | Availability | 99.95% catalog/control; 99.99% media |
| NFR-05 | Scale | millions shows/episodes; billions downloads |
| NFR-06 | RSS consistency | GUID/idempotent/outbox version |
| NFR-07 | Progress consistency | eventual; last-write/sequence reconcile |
| NFR-08 | Durability | source/audio/feed snapshot |
| NFR-09 | Security | signed URL/ownership/rights/privacy |
| NFR-10 | Observability | ingestion/playback/progress/feed/CDN |

### Out of scope

Exact proprietary infrastructure, complete RSS client ecosystem, ad exchange, DRM vendor, and copyright contract terms.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Shows | 5 million |
| Episodes | 500 million |
| Active listeners | 300 million |
| RSS feeds polled/day | 5 million |
| New episodes/day | 2 million |
| Average episode size | 100 MiB |
| Peak downloads/streams/s | 2 million |
| Average audio bitrate | 128 kbps |
| Progress events/s | 1 million |

### Back-of-envelope calculations

- 2 million episodes/day ×100 MiB ≈186 TiB/day raw audio.
- Peak streams/downloads × average 128 kbps may be hundreds Gbit/s to Tbit/s aggregate.
- RSS poll 5 million feeds/day averages 58 polls/s plus peak scheduled spikes.
- 500 million episodes require search, catalog, range/CDN, and lifecycle indexing.
- 1 million progress events/s requires partitioned event streams and bounded reconcile.

### Capacity implications

RSS polling uses per-feed scheduling and retry/dead-letter state. Audio/CDN dominates bytes. Episode metadata/search is catalog-heavy. Progress is high write volume but often reconciles by profile/episode. Transcripts and chapters require index/storage.

---

## 04 — Naive Architecture

A creator uploads an MP3 to app servers. App server stores the file and writes one database row. Listener downloads it directly.

**Problems**

- App server proxies audio.
- RSS/external updates conflict.
- No resume/progress sync.
- No retranscode/loudness/transcript.
- Popular episode origin overload.
- Duplicate GUID/enclosure creates duplicates.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| RSS unreachable | stale catalog | scheduler/retry/backoff |
| GUID changes | duplicate | canonical GUID/enclosure dedup |
| Malformed XML | failed parse | staged parser/quarantine |
| Redirect enclosure | wrong asset | redirect resolve/checksum |
| Long MP3 | startup/download | range/CDN/transcode |
| Origin overload | stalls | CDN/shield/cache |
| Progress conflict | wrong position | monotonic/sequence reconcile |
| Offline expiration | unavailable | entitlement/renew/revoke |
| New episode flood | notifications | fan-out/partition/rate |
| Transcript staleness | bad search | async versioned job |
| RSS/native conflict | overwrite | ownership/source precedence |
| Chapter drift | wrong navigation | media/timestamp validation |

---

## 06 — Architecture Evolution

### V1 — Native file upload

One app server stores MP3 and episode metadata.

### V2 — Resumable native and RSS

Multipart source, external feed parser, canonical IDs.

### V3 — Audio processing/CDN

Transcode/loudness/chapters/transcripts and range/CDN.

### V4 — Catalog/search/subscriptions

Show/episode index, follows, new-episode outbox.

### V5 — Progress/offline/ads

Cross-device position, downloads, entitlement, ad markers/analytics.

### V6 — Regional reliability

Regional catalog/RSS/audio/CDN, retries, replay, rights.

### Proposed architecture

1. Creator native/RSS source enters ingestion.
2. Ownership/feed GUID/version is canonicalized.
3. Audio source stored and processed.
4. Catalog/search receives immutable episode event.
5. RSS/native public feed snapshot is generated.
6. CDN serves range/audio/artwork.
7. Listener follow/subscription receives release notifications.
8. Progress service reconciles position across devices.
9. Download entitlement and premium/private policy apply.
10. Analytics/ads aggregate allowed events.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | API/publishing/playback/control |
| CMP-008 | CDN | Audio/artwork/range delivery |
| TBD | Creator/Ownership | Show/account/verification |
| TBD | Native Upload | Resumable source/draft/status |
| TBD | RSS Ingestion | Poll/parse/normalize/retry |
| TBD | Catalog | Show/episode/season/metadata |
| TBD | Search/Discovery | Index/category/topic/transcript |
| TBD | Audio Processing | Transcode/loudness/chapters |
| TBD | Transcript | Speech/text/chapters/search |
| TBD | Object Storage | Source/audio/artwork/transcript |
| TBD | Playback | Stream/download/progress |
| TBD | Subscription/Follow | Listener show state |
| TBD | Notification | New episode/push/in-app/email |
| TBD | Entitlement/Ads | Premium/private/ad markers |
| TBD | Analytics | Downloads/listen/creator/revenue |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/podcasts/shows` | Create show |
| POST | `/v1/podcasts/{show}/episodes` | Create native episode |
| POST | `/v1/podcasts/{show}/rss` | Register/sync RSS |
| GET | `/v1/podcasts/{show}/episodes` | Episode catalog |
| GET | `/v1/podcasts/episodes/{id}/playback` | Audio/CDN URL |
| PUT | `/v1/progress/{episode}` | Position/progress |
| GET | `/v1/progress/{episode}` | Resume position |
| POST | `/v1/podcasts/{show}/follow` | Follow/subscribe |
| POST | `/v1/podcasts/episodes/{id}/download` | Offline entitlement |
| GET | `/v1/search?q=&type=` | Show/episode/topic |
| POST | `/v1/podcasts/episodes/{id}/reports` | Report/takedown |

### Illustrative data model

**shows**

| Field | Type | Purpose |
|---|---|---|
| show_id | UUID/ULID | Stable show |
| creator/ownership | IDs | Publisher |
| title/category/artwork | fields | Catalog |
| source | enum | Native/RSS |
| rss_url/feed_guid | fields | External source |
| visibility | enum | Public/private/hold |
| updated_at | timestamp | Feed version |

**episodes**

| Field | Type | Purpose |
|---|---|---|
| episode_id | UUID | Canonical episode |
| show_id | ID | Parent |
| guid | text | RSS dedup |
| enclosure_url/hash | fields | Audio source |
| title/description | text | Catalog |
| season/number | fields | Organization |
| duration_ms | integer | Playback |
| publish_at | timestamp | Release |
| audio_key | opaque | CDN asset |
| state | enum | Draft/process/published/removed |

**listener_progress**

| Field | Type | Purpose |
|---|---|---|
| listener/profile_id | ID | Scope |
| episode_id | ID | Episode |
| position_ms | integer | Resume |
| completed | boolean | Finish |
| progress_seq | integer | Reconcile |
| updated_at | timestamp | Last write |

**rss_snapshots**

| Field | Type | Purpose |
|---|---|---|
| snapshot_id | UUID | Feed version |
| show_id | ID | Show |
| source_hash | hex | Change detection |
| fetched_at | timestamp | Poll |
| parse_state | enum | Ok/error/quarantine |
| episodes_seen | count | Sync |

---

## 08 — Data Flow

### Native publish

1. Creator creates show/draft/episode.
2. Native upload creates resumable object session.
3. Audio chunks upload and final checksum validates.
4. Processing normalizes/transcodes/chapters/transcript.
5. Moderation/rights/ownership verify.
6. Catalog creates canonical episode and publish event.
7. RSS/native snapshot/CDN/search update.

### RSS ingest

1. Scheduler polls feed by owner priority.
2. Parser validates XML/iTunes/podcast namespaces.
3. GUID/enclosure/title/date fields canonicalize.
4. Existing episode is compared by version/source hash.
5. New episode enters processing/catalog.
6. Updated episode creates immutable revision.
7. Removed/private episode applies policy.

### Playback and progress

1. Listener requests episode.
2. Entitlement/visibility/region/plan checks.
3. CDN returns audio URL/range and chapters.
4. Player streams/downloads and buffers.
5. Progress event includes episode/device/position/sequence.
6. Progress service reconciles latest valid position.
7. Continue/complete state updates devices.

### Follow and notification

1. Listener follows show.
2. Subscription state and notification preference store.
3. Publish event creates candidate follower notifications.
4. Workers fan out bounded/personalized pushes.
5. Delivery updates deduplicate and respect opt-out.

### Download

1. Listener requests offline/audio range.
2. Entitlement checks subscription/premium/region.
3. CDN/download URL is short-lived or private.
4. Device stores encrypted/complete asset.
5. Renewal/revoke updates entitlement.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| RSS unreachable | fetch timeout | retry/backoff/last snapshot |
| Malformed feed | parse/schema error | quarantine/review |
| GUID change | duplicate/hash | canonical reconcile |
| Enclosure 404 | download fail | retry/notify/remove |
| Upload interrupt | missing chunk | resumable resume |
| Processing failure | job lease/lag | retry/DLQ |
| CDN origin miss | 5xx/latency | shield/alternate |
| Progress conflict | sequence mismatch | monotonic reconcile |
| Notification fan-out | queue lag | partition/retry |
| RSS/native overwrite | source version | source precedence/audit |
| Premium entitlement | license mismatch | deny/renew |
| Takedown stale | cache/index lag | purge/deny |

---

## 10 — Scaling

### RSS and catalog

RSS polling uses weighted partition scheduler. Feed success/failure history changes poll interval. GUID/enclosure/version indexes prevent duplicate episodes. Catalog/search indexes are regionally replicated.

### Audio plane

Object storage holds source/transcoded/audio. CDN caches full/range/audio/artwork. Downloads use resumable ranges and private entitlement. Origin shields protect popular shows.

### Progress

Progress writes are partitioned by listener/profile/episode. Device sequence/writer ID prevents stale updates overriding newer positions. Aggregates update continue/analytics asynchronously.

### Subscriptions

Followers are partitioned; publish fan-out creates notification jobs rather than synchronous fan-out. Push/email/in-app consume separate event streams.

### Analytics

Downloads/listens use sampled and deduplicated event pipelines. Creator aggregates use bounded windows and reconcile against raw event storage.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| RSS pull | ecosystem | polling delay/failure |
| Native publish | speed/control | managed ecosystem |
| Full download | offline | storage/CDN cost |
| Range streaming | low startup | request overhead |
| Strong progress | accuracy | write/sync complexity |
| Eventual progress | scale | temporary stale |
| Full transcript | search/accessibility | processing/cost |
| Dynamic ad | monetization | timing/policy complexity |
| Long retention | analytics | storage/privacy |
| Strict RSS parity | interoperability | source conflict |

---

## 12 — Cost

### Cost drivers

- RSS polling/parser/retry.
- Source/transcoded/object storage.
- CDN/egress/download/range.
- Audio processing/transcript/chapters.
- Search/catalog/notification.
- Progress/events/analytics.
- Ads/premium/rights and support.

### Estimation worksheet

Let `E` = episodes/day, `S` = episode MiB, `F` = RSS feeds, `L` = listen/download, `H` = CDN hit.

- Ingest bytes/day ≈ `E × S`.
- Audio/CDN egress/day ≈ `L × average_listened_bytes × (1 - H)`.
- RSS requests/day ≈ `F × average_polls/day`.
- Transcript/processing cost = duration × provider cost.
- Progress cost = events × retention/partition.

Use provider storage/CDN/transcription/pricing.

---

## 13 — Security

- Verify show/RSS ownership and creator account.
- Scope signed upload/playback/download URLs.
- Encrypt source/audio and signed output.
- Validate RSS URL, redirect, XML size, enclosure type/size.
- Prevent SSRF/private network RSS/enclosure fetch.
- Enforce premium/private/region/rights.
- Audit publish/delete/feed/import/analytics/admin.
- Minimize listener progress and creator PII.
- Moderate spam, copyright, malware, abusive reviews.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| RSS | fetch success, parse, poll, lag, duplicate |
| Native | upload, processing, publish |
| Audio | duration, loudness, codec, chapter, transcript |
| CDN | hit/miss, range, startup, egress |
| Progress | event success, sequence conflict, lag |
| Follow | follow, publish, notification, opt-out |
| Download | start, complete, expire, revoke |
| Ads | impression, completion, policy |
| Analytics | listen, complete, download, creator |

Trace show/episode/feed/upload/playback/profile/notification IDs. Redact RSS credentials and listener PII. Alert on RSS backlog, parse error, duplicate GUID, audio processing backlog, CDN origin, progress conflict, notification lag, download entitlement, and takedown cache.

---

## 15 — Simulation

### Learning objective

Demonstrate native/RSS publishing, processing, discovery, playback, progress, subscriptions, downloads, premium/ads, analytics, and failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| active_shows | Active shows | Slider | 5000000 | 100 | 100000000 |
| episodes | Episodes | Slider | 500000000 | 1000 | 10000000000 |
| rss_feeds_polled | RSS feeds polled/day | Slider | 5000000 | 1 | 100000000 |
| episodes_per_day | Episodes/day | Slider | 2000000 | 1 | 100000000 |
| peak_streams_per_second | Peak streams/s | Slider | 2000000 | 1 | 50000000 |
| average_episode_mib | Episode MiB | Slider | 100 | 1 | 10000 |
| progress_events_per_second | Progress events/s | Slider | 1000000 | 1 | 100000000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.98 | 0 | 1 |

### Required scenarios

1. Native draft/upload/publish.
2. RSS add/update/delete/duplicate.
3. RSS unreachable/malformed/enclosure.
4. Transcode/loudness/chapter/transcript.
5. Discover/search/follow episode.
6. Stream/seek/speed/chapter.
7. Cross-device progress conflict.
8. Download entitlement/revoke.
9. Premium/private episode.
10. New episode notification fan-out.
11. CDN origin/edge failover.
12. Takedown/cache/purge.

### Acceptance checks

- RSS GUID prevents duplicate episodes.
- Native/RSS source conflicts are deterministic.
- Progress sequence cannot overwrite newer event.
- CDN range/resume remains available.
- Premium/private episode is denied without entitlement.
- Takedown propagates to playback/search.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design a podcast platform for 5 million shows, 500 million episodes, 300 million active listeners, 5 million RSS feeds/day, 2 million episodes/day, and 2 million peak streams/s.

**Learner deliverables**

1. Requirements/capacity.
2. Native/RSS publish.
3. Audio processing.
4. Catalog/search.
5. CDN/playback/download.
6. Progress sync.
7. Follow/notification.
8. Ads/premium/rights.
9. Analytics/reliability.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Podcast vs music platform? | Episode/series/feed/long-form/progress lifecycle |
| Q02 | Beginner | Why RSS matters? | Ecosystem interoperability and creator hosting |
| Q03 | Intermediate | How is duplicate feed episode prevented? | GUID/enclosure/source/hash/version |
| Q04 | Intermediate | How is RSS polling scheduled? | Priority, success, age, backoff |
| Q05 | Intermediate | How is progress synchronized? | Profile/episode/sequence/monotonic reconcile |
| Q06 | Intermediate | How are downloads secured? | Scoped entitlement/license/CDN URL |
| Q07 | Advanced | How are native and RSS sources merged? | Ownership/source precedence/versioned snapshot |
| Q08 | Advanced | How is playback range served? | CDN object/range/cache/shield |
| Q09 | Advanced | How are long episodes processed? | Chunk/audio jobs and transcript/chapters |
| Q10 | Advanced | How are notifications fan-out? | Follow store/outbox/partition/workers |
| Q11 | Advanced | How are deleted RSS episodes handled? | Revision/tombstone/cache/rights |
| Q12 | Advanced | How are ads inserted? | Markers/dynamic policy/analytics |
| Q13 | Advanced | How is SSRF prevented for RSS? | URL validation/DNS/IP deny/private network |
| Q14 | Advanced | How is creator analytics accurate? | Dedup/impression/listen/download window |
| Q15 | Advanced | Which consistency differs? | Entitlement strong; progress/feed/recommendation eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Shows/episodes/listeners/RSS |
| Architecture/data flow | 15 | Native/RSS/catalog/audio |
| Publishing/RSS | 20 | Ownership/GUID/feed version/retry |
| Playback/download/progress | 20 | Range/CDN/offline/sequence |
| Discovery/subscription/ads | 15 | Search/follow/notification/analytics |
| Security/reliability/cost | 20 | Entitlement/SSRF/failover/metrics |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
