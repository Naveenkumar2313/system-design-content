# CS-069 — Design Live Streaming Platform

> **Content status:** Educational reference design. This case proposes a Twitch-like/YouTube Live-like platform and does not claim to describe any provider's proprietary architecture.
>
> **Source alignment:** The catalogue identifies this as Case 69 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-069 |
| System name | Global live streaming platform |
| Real-world reference | Twitch, YouTube Live, Instagram Live are illustrative comparisons |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 69 |
| Difficulty | Intermediate |
| Short description | A low-latency live platform combining creator ingest, transcode/packaging, global CDN, realtime chat, discovery, moderation, subscriptions, VOD/clips, analytics, and failover. |
| Primary users | Streamers, viewers, moderators, advertisers, operators |
| Key concepts | RTMP/SRT/WebRTC ingest, LL-HLS/DASH, live origin/CDN, realtime chat, moderation, VOD/clip, subscriptions, viewer spike |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

- Creators use RTMP/SRT/WebRTC-style contribution protocols and receive a stream key or signed session.
- Media is transcoded into renditions and segmented for low-latency HLS/DASH or real-time WebRTC delivery.
- Chat is a separate ordered, partitioned realtime service rather than being carried by media transport.
- VOD and clips are derived from live segments and use ordinary object/CDN storage.
- All capacities and latency targets are illustrative.

---

## 01 — Story

A creator starts a broadcast. Identity validates the account and stream key, creates an ingest session, selects an ingest region, and provides a reconnect token. The encoder sends source frames through RTMP/SRT/WebRTC. Ingest normalizes protocol data, validates stream state, and sends the source to transcoding.

Workers generate multiple resolutions/frame rates/codecs, produce live manifests and segments, and publish them to origin/CDN. Viewers discover the channel and join with a short-lived playback session. CDN serves the chosen LL-HLS/DASH/WebRTC path. The client adjusts latency/quality and receives chat/host/subscription events over separate realtime channels.

Chat gateways authenticate viewers, identify room partitions, apply slow mode/ban/timeout/emote/restriction policy, and fan out ordered messages. Moderation combines synchronous filters and asynchronous review. Popular channels can experience rapid viewer spikes, so discovery, CDN prewarm, room partitions, and origin capacity must scale independently.

The stream ends or disconnects. Recording is finalized into VOD/segments, clips are extracted from time ranges, replay rights are applied, and analytics summarize viewers, bitrate, rebuffer, chat, and revenue.

### Actors

1. **Streamer/encoder:** Stream key/session/control/settings.
2. **Viewer/client:** Watch/chat/follow/subcribe/donate/report/clip.
3. **Ingest:** Authenticate/receive/contribute/reconnect.
4. **Transcode/package:** Renditions/segments/manifests/recording.
5. **Live origin/CDN:** Segment/manifest and realtime distribution.
6. **Channel/catalog/discovery:** Status/category/search/recommendation.
7. **Chat gateway/broker:** Room, sequence, fan-out, moderation.
8. **Moderation:** Message/video/report/ban/timeout/appeal.
9. **VOD/clip service:** Recording/range/highlight/export.
10. **Monetization:** Subscription/donation/ad/gift.
11. **Analytics:** Ingest, bitrate, QoE, chat, revenue.

### Core journey

1. Streamer authenticates stream key and starts ingest.
2. Ingest assigns region/session and validates source.
3. Transcoder creates renditions and live segments/manifests.
4. Origin/CDN publishes edge media.
5. Viewer receives entitlement/category/playback/session.
6. Viewer joins CDN playback and chat room.
7. Chat/reactions/gifts/notifications deliver separately.
8. Moderation, discovery, and monetization consume live events.
9. Stream end creates VOD/clip/recording state.
10. Recording/media is replayable under rights/privacy.

### Problem boundaries

This case covers live ingest/transcode/LL-CDN, realtime chat/moderation, discovery, VOD/clip, subscriptions/donations, analytics, failover, and viewer spikes. It does not claim proprietary Twitch/YouTube/Instagram internals or specify provider-specific codec/DRM.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Streamer auth/start/stop/reconnect/region | Must |
| FR-02 | RTMP/SRT/WebRTC-style ingest | Must |
| FR-03 | Live transcoding/rendition/manifest/ABR | Must |
| FR-04 | Global low-latency playback | Must |
| FR-05 | Realtime chat/rooms/emotes/reactions | Must |
| FR-06 | Follow/subscription/donation/notification | Must |
| FR-07 | Discovery/category/search/trending | Must |
| FR-08 | VOD replay/recording/clip/highlight | Must |
| FR-09 | Moderation/ban/timeout/report/appeal | Must |
| FR-10 | Stream health/reconnect/backup ingest | Must |
| FR-11 | Creator analytics/QoE/revenue | Must |
| FR-12 | Offline VOD/privacy/region/rights | Should |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Live latency | 2–10 s LL-HLS/DASH; WebRTC lower |
| NFR-02 | Chat latency | p95 below 1 s |
| NFR-03 | Playback availability | 99.95%+ edge-dependent |
| NFR-04 | Scale | millions concurrent viewers |
| NFR-05 | Ingest reliability | reconnect/backup/record |
| NFR-06 | Chat consistency | per-room ordered practical |
| NFR-07 | Moderation safety | prefilter plus durable async review |
| NFR-08 | VOD durability | immutable segment/object storage |
| NFR-09 | Security | stream key/chat/account/key/rights |
| NFR-10 | Observability | ingest, transcode, CDN, chat, QoE |

### Out of scope

Exact proprietary infrastructure, codec internals, named-provider moderation, exact DRM/vendor, and complete payment integrations.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Concurrent channels | 100,000 |
| Average viewers/channel | 5,000 |
| Peak live viewers | 500 million |
| Source bitrate/channel | 6 Mbit/s |
| Average delivered bitrate | 3 Mbit/s |
| Chat messages/s | 1 million |
| VOD/clip jobs/day | 100,000 |
| Regions | 30 |

### Back-of-envelope calculations

- Peak media downstream = `500 million × 3 Mbit/s = 1.5 terabits/s`.
- Source ingest = `100,000 × 6 Mbit/s = 600 Gbit/s`, before backup/region.
- Chat 1 million messages/s requires room partitions, moderation pipeline, and bounded fan-out.
- 100,000 concurrent channels × 4 renditions is tens thousands transcode jobs/streams.
- A viral channel can exceed normal home/discovery/CDN capacity; prewarm and local routing help.

---

## 04 — Naive Architecture

One ingest server receives a stream and pushes bytes to every viewer. One chat broker serves all rooms. One database stores channels.

**Problems**

- No transcode/ABR or latency mode.
- Ingest and fan-out host bottlenecks.
- Chat hot rooms overload broker/database.
- No reconnect/backup/record/VOD.
- Discovery/CDN/origin cannot handle spikes.

### Naive architecture diagram

See `architecture.png`.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Ingest outage | stream stops | backup region/reconnect |
| Source disconnect | lost/live continuity | reconnect buffer/record |
| Hot channel | origin/edge spike | prewarm/partition/CDN |
| Chat burst | broker/lag | room partition/rate/moderation |
| Moderation delay | harmful message | prefilter/quarantine/DLQ |
| Stream-key leak | unauthorized stream | rotate/revoke/boundary |
| Donation abuse | fraud | idempotent/payment |
| CDN stall | rebuffer | alternate edge/ABR |
| Transcode failure | blank ladder | retry/redundant |
| VOD/clip loss | missing replay | segment ledger/object |
| Discovery stale | poor channel state | heartbeat/cache |
| Regional outage | viewers disconnect | geo-DNS/edge failover |

---

## 06 — Architecture Evolution

### V1 — Direct ingest/playback

One ingest, source egress, chat broker.

### V2 — Regional ingest/transcode/CDN

Authenticated ingest, renditions, segments, origin shield, edge.

### V3 — Chat partition/moderation

Room partition, sequence, fan-out, filters, moderator controls.

### V4 — Discovery/engagement

Channel status, category/search/rank, follows/subscriptions/notifications.

### V5 — VOD/clip/recording

Segment recording, replay catalog, range extraction, object/CDN.

### V6 — Multi-region resilience

Backup ingest, origin/edge failover, chat and VOD regional recovery.

### Proposed architecture

1. Streamer authenticates and creates signed ingest session.
2. Regional ingest receives source and forwards healthy ingest to transcode.
3. Transcoder creates renditions/segments and origin publishes manifests.
4. CDN edge serves low-latency playback.
5. Viewer joins channel/chat/discovery and receives policy.
6. Chat gateway validates, partitions, orders, and fans out.
7. Moderation applies filters, bans, timeouts, and review.
8. Recording/VOD/clip pipeline stores live segments.
9. Monetization/analytics consume events separately.
10. Failover routes ingest/playback/chat between regions.

See `architecture-evolved.png`.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | API/chat/control/ingest routing |
| TBD | Streamer Client | Encoder/key/health/settings |
| TBD | Viewer Client | Live player/chat/interactions |
| TBD | Ingest Gateway | Protocol/auth/session/region/reconnect |
| TBD | Transcode/Packager | Renditions/segments/manifests/record |
| TBD | Live Origin | Segment/manifests/origin shield |
| TBD | CDN/Edge | Low-latency global playback |
| TBD | Channel Catalog | Channel/status/category/metadata |
| TBD | Discovery | Search/category/recommendation |
| TBD | Chat Gateway/Broker | Room/sequence/fan-out |
| TBD | Moderation | Filter/ban/timeout/report/appeal |
| TBD | VOD/Clip | Replay/record/range/export |
| TBD | Subscription/Donation | Monetization/payment |
| TBD | Analytics | Ingest/viewer/chat/revenue/QoE |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/streams/sessions` | Start authenticated ingest |
| PATCH | `/v1/streams/{id}` | Update/stop stream |
| GET | `/v1/streams/{id}/health` | Ingest/transcode health |
| GET | `/v1/channels/{id}/playback` | Manifest/edge/entitlement |
| GET | `/v1/discovery` | Categories/live/trending |
| POST | `/v1/chat/rooms/{id}/messages` | Send chat |
| GET | `/v1/chat/rooms/{id}/messages` | Resume cursor |
| POST | `/v1/streams/{id}/clips` | Create clip |
| POST | `/v1/streams/{id}/report` | Report stream |
| POST | `/v1/moderation/ban` | Ban/timeout |
| POST | `/v1/subscriptions` | Subscribe/donate/gift |

### Illustrative data model

**streams**

| Field | Type | Purpose |
|---|---|---|
| stream_id | UUID/ULID | Live session |
| channel_id | ID | Broadcaster |
| ingest_region | ISO/region | Routing |
| state | enum | Starting/live/paused/ended |
| source_profile | JSON | Codec/bitrate |
| started/ended | timestamp | Lifecycle |
| manifest_key | opaque | Live manifest |
| recording_key | opaque/null | VOD |

**chat_messages**

| Field | Type | Purpose |
|---|---|---|
| message_id | UUID | Dedup |
| room_id | ID | Channel room |
| account_id | ID | Sender |
| sequence | integer | Room order |
| text | text | Moderated content |
| sent_at | timestamp | Event |
| moderation_state | enum | Visible/hold/remove |

**clips**

| Field | Type | Purpose |
|---|---|---|
| clip_id | UUID | Stable clip |
| stream_id | ID | Source |
| start/end | timestamps | Range |
| creator/account | ID | Clip owner |
| asset_key | opaque | Export |
| rights_state | enum | Eligible/blocked |

---

## 08 — Data Flow

### Stream start

1. Streamer authenticates stream key/session.
2. Ingest service assigns primary/backup region and lease.
3. Encoder sends RTMP/SRT/WebRTC source.
4. Ingest validates source and forwards to transcoder.
5. Transcoder creates renditions/segments/manifests.
6. Origin/CDN publishes media and channel state.
7. Discovery marks channel live.

### Viewer playback

1. Viewer requests channel/playback.
2. Entitlement/privacy/region/age check.
3. Playback service returns manifest/edge/realtime mode.
4. CDN delivers manifests/segments; WebRTC path uses realtime relay.
5. Player reports startup/rebuffer/bitrate/latency.

### Chat

1. Viewer opens WebSocket/SSE realtime connection.
2. Gateway authenticates and joins room partition.
3. Message passes prefilter/rate/moderation policy.
4. Broker assigns room sequence and fans out.
5. Moderator ban/timeout removes or suppresses future messages.

### VOD/clip

1. Recording worker writes live segments into object storage.
2. Stream end closes manifest and media ledger.
3. VOD packaging produces replay index.
4. Clip range reads source segments and creates asset.
5. Rights/privacy remove or publish replay/clip.

### Failover

1. Health checks detect ingest/CDN/chat failure.
2. Active ingest retries backup/region.
3. Playback returns alternate edge/manifest.
4. Chat reconnects to room partition.
5. VOD/replay and live status reconcile.

See `data-flow.md`.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Encoder disconnect | heartbeat/RTMP state | reconnect/release/backup |
| Ingest region loss | health/ingest metric | backup region/rejoin |
| Transcoder failure | job heartbeat | retry alternate/route |
| CDN edge loss | 5xx/latency | alternate edge/origin |
| Origin outage | cache miss/5xx | standby origin/shield |
| Chat broker loss | connection/lag | reconnect/room replay |
| Hot room overload | room fan-out/rate | partition/broker scale |
| Moderation outage | queue/timeout | hold/remove/fail closed |
| Stream-key leak | abuse/alerts | rotate/revoke |
| VOD segment loss | manifest/object check | restore/rebuild reject |
| Donation failure | payment event | retry/idempotent reconcile |
| Discovery stale | heartbeat TTL | offline status fallback |

---

## 10 — Scaling

### Ingest

Ingest points are stateful per stream but horizontally shardable. Primary/backup ingest regions share stream leases and source recording. Use protocol-specific gateways and isolate hot channels.

### Media

Transcoder capacity scales by source stream and ladder. Segment packaging uses independent workers. Origin shield/CDN edge handle fan-out. Low-latency mode uses smaller segment/window but higher request volume.

### Chat

Room partition key = channel/room ID. Broker replicas own sequence/fan-out partitions. Hot rooms split by tenant/shard or use hierarchical fan-out. Messages use bounded replay cursors.

### Discovery/VOD

Channel status uses TTL/heartbeat and regional caches. VOD/clip storage uses object lifecycle and CDN. Recording ledger links segments to stream IDs.

### Regions

Geo-routing sends viewers to edge and correct control region. Streamers stay near ingest. Chat and playback fail independently.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Short live segments | lower latency | request/CDN load |
| LL-HLS/DASH | scalable CDN | less low than WebRTC |
| WebRTC | low latency | relay/state cost |
| Backup ingest | reliability | cost/duplication |
| Ordered chat | predictable | hot room scale |
| Strict moderation | safety | delivery delay |
| CDN chat? | simplicity | unsuitable for scale |
| Exact counters | accuracy | hot key |
| Approximate counters | scale | temporary error |
| Recording all streams | replay/clip | storage |

---

## 12 — Cost

### Cost drivers

- Ingest and backup bandwidth.
- Transcode GPU/CPU per source and rendition.
- CDN egress, segment/cache, origin shield.
- Chat broker, connection, and message fan-out.
- Moderation ML and human review.
- VOD/clip storage and replication.
- Discovery/catalog/databases/analytics.
- Monetization/payment/chargeback.

### Estimation worksheet

Let `S` = source streams, `R` = renditions, `C` = average viewers, `B` = delivered bitrate, `M` = chat messages/s.

- Ingest = `S × source_bitrate`.
- Media downstream = `C × B`.
- Transcode compute = `S × R × duration × render_cost`.
- Chat fan-out = `M × average_viewers_per_room_for active rooms`.
- VOD storage = live hours × bitrate × rendition factor × retention.

Use provider-specific CDN/transcode/broker pricing.

---

## 13 — Security

- Stream keys are secrets; rotate/revoke and use short-lived ingest tokens.
- Authenticate chat, ban/timeout/report, and restrict private/age/region streams.
- TLS/secure protocols protect signaling/control; encrypt storage.
- Sign playback/clip URLs and enforce DRM/licensing where needed.
- Rate-limit chat, follow, donation, account, and stream endpoints.
- Detect bot traffic, ban evasion, credential abuse, raid, spam, and fraud.
- Audit moderation, stream-key creation, ban, donation, and admin actions.
- Minimize chat/profile evidence and support retention/deletion policy.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Ingest | connection, key, codec, bitrate, packet loss |
| Transcode | job, queue, frame drop, rendition, latency |
| Playback | startup, rebuffer, stall, bitrate, edge |
| Chat | connection, lag, message, drop, moderation |
| Discovery | live state, category, search, stale TTL |
| Moderation | backlog, false positive/negative, takedown |
| VOD/clip | recording segment loss, publish lag |
| Monetization | auth, success, chargeback, duplicate |

Trace stream/session/channel/viewer/chat/clip IDs. Redact chat PII and stream key. Alert on ingest loss, frame drop, CDN miss, chat lag, hot-room overload, moderation backlog, recording gap, and donation failure.

---

## 15 — Simulation

### Learning objective

Demonstrate live ingest/transcode, LL-CDN, ABR, chat, moderation, discovery, VOD/clip, subscriptions/donations, viewer spikes, and failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_channels | Concurrent channels | Slider | 100000 | 1 | 1000000 |
| peak_viewers | Peak viewers | Slider | 500000000 | 100 | 1000000000 |
| source_bitrate_mbps | Source Mbps | Slider | 6 | 1 | 100 |
| chat_messages_per_second | Chat msgs/s | Slider | 1000000 | 1 | 100000000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.99 | 0 | 1 |
| moderation_backlog | Pending moderation | Slider | 100000 | 0 | 10000000 |
| live_latency_seconds | Live latency s | Slider | 5 | 0.5 | 60 |
| vod_record_ratio | Recording ratio | Slider | 0.9 | 0 | 1 |

### Required scenarios

1. Start authenticated ingest.
2. Encoder disconnect/reconnect.
3. Backup ingest region.
4. Transcode failure/retry.
5. CDN edge/origin failover.
6. Hot channel viewer spike.
7. Chat raid/hot room.
8. Moderator ban/timeout.
9. Stream-key leak/revoke.
10. VOD/clip creation.
11. Donation duplicate/fraud.
12. Discovery stale status.
13. Regional live outage.
14. Copyright/privacy takedown.

### Acceptance checks

- Stream key never exposed as normal playback URL.
- Reconnect preserves recording/stream identity.
- Chat room ordering is bounded.
- Moderator action propagates.
- CDN fallback does not serve wrong entitlement.
- VOD segments form complete replay/clip.
- Values are estimates.

See `simulation-spec.md`.

---

## 16 — Design Challenge

Design a live streaming platform for 100,000 concurrent channels, 500 million peak viewers, 1 million chat messages/s, 600 Gbit/s source ingest, and 1.5 Tbit/s media delivery.

**Learner deliverables**

1. Requirements/capacity.
2. Ingest/transcode/CDN.
3. Low-latency protocol choice.
4. Chat partition/moderation.
5. Discovery/subscriptions.
6. VOD/clip/recovery.
7. Monetization/analytics.
8. Failover/security.
9. Cost/observability.
10. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | What differs live from VOD? | Real-time ingest, low latency, live chat, segment lifecycle |
| Q02 | Beginner | Why separate chat from video? | Independent protocol, fan-out, moderation, scale |
| Q03 | Intermediate | How is ingest made reliable? | Region, lease, reconnect, backup, recording |
| Q04 | Intermediate | LL-HLS vs WebRTC? | CDN scale versus relay complexity and lower latency |
| Q05 | Intermediate | How are hot channels served? | Prewarm, edge partition, origin shield, discovery cache |
| Q06 | Intermediate | How is chat ordered? | Room partition sequence and broker cursor |
| Q07 | Advanced | How does moderation fail safely? | Prefilter/quarantine/room state and audit |
| Q08 | Advanced | How is VOD created from live? | Segment ledger, manifest closure, object/CDN |
| Q09 | Advanced | How are clips extracted? | Time range/segment mapping and async packaging |
| Q10 | Advanced | How is stream-key abuse prevented? | Short-lived signed ingest and rotate/revoke |
| Q11 | Advanced | How are messages replayed? | Room cursor and bounded broker retention |
| Q12 | Advanced | How does CDN fail? | Alternate edge/origin and manifest reroute |
| Q13 | Advanced | How are donations made idempotent? | Payment ID/outbox/dedup reconciliation |
| Q14 | Advanced | How is discovery kept live? | Heartbeat TTL/status cache/version |
| Q15 | Advanced | Which consistency differs? | Live status/chat practical; VOD/analytics eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Channels/viewers/ingest/chat |
| Architecture/data flow | 15 | Ingest/media/chat/control |
| Live media/CDN | 20 | ABR/LL-HLS/WebRTC/origin |
| Chat/moderation | 15 | Partition/order/filter/moderation |
| Discovery/engagement | 15 | Status/category/follow/subscription |
| VOD/clip/reliability | 15 | Recording/segment/failover |
| Security/cost/observability | 10 | Stream key/metrics/cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
