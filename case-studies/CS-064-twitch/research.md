# CS-064 — Design Twitch

> **Content status:** Educational reference design. This case proposes a Twitch-like live-streaming platform and does not claim to describe Twitch's proprietary architecture.
>
> **Source alignment:** The catalogue identifies this as Case 64 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-064 |
| System name | Twitch-like live streaming platform |
| Real-world reference | Twitch and other live-stream platforms are illustrative comparisons |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 64 |
| Difficulty | Intermediate |
| Short description | A low-latency live-video platform with ingest, transcode/ABR, global delivery, realtime chat, discovery, subscriptions/donations, clips/VOD, moderation, and analytics. |
| Primary users | Streamers, viewers, moderators, operators, advertisers |
| Key concepts | RTMP/SRT/WebRTC ingest, transcode, HLS/DASH/LL-HLS, CDN, chat, moderation, VOD/clip, subscriptions |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

- Streamers ingest live transport protocols and broadcasters receive an origin/region assignment.
- Transcode generates renditions and segments; viewers consume via low-latency ABR/CDN.
- Chat is separate from media and uses room partitions/realtime ordering.
- VOD/clip services derive recordings and ranges.
- All capacity figures are illustrative.

---

## 01 — Story

A streamer starts a live channel. The platform authenticates the stream key and assigns an ingest region. Media is received, validated, transcoded into renditions, segmented, published to origin/CDN, and watched by a large viewer pool.

Viewers join chat. Chat gateway validates identity/moderation, assigns a room partition, publishes ordered messages, and applies slow mode/ban/moderator rules.

Clips and VOD recordings derive from live segments. Discovery/recommendation ranks live channels. Monetization and subscriptions update creator/reward state.

### Actors

1. **Streamer:** Stream key/start/settings/moderation.
2. **Viewer:** Watch/chat/follow/sub/donate/clip.
3. **Ingest:** Authenticate/receive stream.
4. **Transcode/CDN:** Rendition/segment/distribution.
5. **Chat:** Room/sequence/moderation.
6. **Discovery:** Live category/search/rank.
7. **VOD/clip:** Recording/range/highlight.
8. **Moderation:** Chat/video report/enforcement.
9. **Monetization:** Subscription/donation/ad.
10. **Analytics:** Viewer/bitrate/chat/creator.

### Core journey

1. Streamer auth/start.
2. Ingest assigns region.
3. Transcode/segments.
4. CDN playback.
5. Chat joins/moderates.
6. Discovery lists channel.
7. VOD/clip generated.
8. Reconnect/failover/analytics.

### Problem boundaries

This case covers live ingest/transcode/CDN/chat/VOD/clip/discovery/moderation/monetization. It does not claim proprietary Twitch infrastructure or implement every exact protocol.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Streamer auth/channel/start/end | Must |
| FR-02 | RTMP/SRT/WebRTC-style ingest | Must |
| FR-03 | Transcode/ABR/live segments | Must |
| FR-04 | Global live playback | Must |
| FR-05 | Real-time chat/room/emotes | Must |
| FR-06 | Viewer/follow/sub/notification | Must |
| FR-07 | Clip/VOD | Must |
| FR-08 | Moderation/ban/timeout/report | Must |
| FR-09 | Discovery/category/search/trending | Must |
| FR-10 | Donation/subscription/ad | Should |
| FR-11 | Creator analytics | Must |
| FR-12 | Stream health/reconnect | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Live latency | 2–10 s typical LL mode |
| NFR-02 | Chat latency | p95 < 1 s |
| NFR-03 | Availability | region/edge failover |
| NFR-04 | Scale | millions concurrent viewers |
| NFR-05 | Chat order | room sequence/practical consistency |
| NFR-06 | Reliability | ingest backup/reconnect |
| NFR-07 | VOD/clip durability | object storage |
| NFR-08 | Security | stream key/chat/moderation |
| NFR-09 | Cost | bandwidth/compute/storage |
| NFR-10 | Observability | ingest, edge, chat, QoE |

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Concurrent channels | 100,000 |
| Average viewers/channel | 5,000 |
| Peak viewers | 500 million |
| Source bitrate | 6 Mbit/s |
| Average delivered bitrate | 3 Mbit/s |
| Chat messages/s | 1 million |
| Clip/VOD jobs | 100,000/day |

Simplified:

- Peak media downstream = `500 million × 3 Mbit/s = 1.5 Tbit/s`.
- Source ingest across 100,000 channels × 6 Mbit/s = 600 Gbit/s before backup/regions.
- Chat 1 million messages/s requires room partition, moderation, and fan-out.

---

## 04 — Naive Architecture

One ingest server receives stream and pushes to all viewers. Chat uses one broker.

**Problems**
- ingest/egress single host
- no ABR
- no chat fan-out moderation
- no VOD/clip

### Naive architecture diagram

See `architecture.png`.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Ingest outage | Stream stops | backup region/reconnect |
| Hot channel | Origin/edge overload | prewarm/region/partition |
| Chat burst | broker/room overload | room partition/rate/filter |
| Moderation lag | Harmful message | async + prefilter/DLQ |
| VOD/clip loss | Missing replay | segment recording/outbox |
| Stream key leak | Unauthorized stream | rotate/revoke |
| Donation abuse | Fraud | idempotent/payment |
| CDN stall | Buffer | alternate edge/ABR |

---

## 06 — Architecture Evolution

### V1 — Direct ingest/egress

One host.

### V2 — Region ingest/transcode/ABR

Receive, transcode, package, CDN.

### V3 — Chat broker partition

Channel room/sequence/moderation.

### V4 — VOD/clip

Segment recording, range clip, object/CDN.

### V5 — Discovery/monetization

Catalog, recommendation, subscription/donation.

### V6 — Multi-region resilience

Backup ingest, edge failover, chat and VOD.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | API/chat/control distribution |
| TBD | Streamer Client | Ingest protocol/key/settings |
| TBD | Ingest | Auth/receive/region |
| TBD | Transcode | Renditions/segments |
| TBD | Origin/CDN | Live/ABR delivery |
| TBD | Chat Gateway/Broker | Room/messages/moderation |
| TBD | Discovery | Live/search/category |
| TBD | VOD/Clip | Record/highlight/replay |
| TBD | Moderation | Chat/video/report |
| TBD | Subscription/Donation | Monetization |
| TBD | Analytics | QoE/viewer/creator |

---

## 08 — Data Flow

### Stream start

1. Auth stream key.
2. Assign ingest region.
3. Transcode renditions.
4. Publish manifest/segments.
5. Discovery/live state.

### Viewer

1. Fetch channel/discovery.
2. Join manifest/chat.
3. ABR/CDN.
4. Reconnect.

### Chat

1. Send message.
2. Validate/moderate.
3. Partition room sequence.
4. Broker fan-out.

### VOD/clip

1. Record segments.
2. Object storage.
3. Clip range or replay.
4. CDN.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Ingest fail | heartbeat/transport | backup/reconnect |
| Transcode fail | job/health | alternate worker |
| CDN edge | QoE/health | regional edge |
| Chat broker | lag/health | reconnect/partition |
| VOD segment | manifest | retry/rebuild |
| Hot channel | load | partition/prewarm |
| Donation fail | payment status | idempotent retry |

---

## 10 — Scaling

- Regional ingest/edge.
- Transcode pool.
- Chat room partitions.
- CDN and VOD.
- Discovery cache.
- Autoscale by viewers/ingest/chat.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| HLS/DASH | CDN/ABR | latency |
| LL-HLS/WebRTC | low latency | complexity |
| Chat broker | realtime | ordering/scale |
| VOD recording | replay | storage |

---

## 12 — Cost

Ingest/transcode, CDN egress, chat broker, VOD storage, moderation, payments, analytics.

---

## 13 — Security

Stream key, auth, chat access, moderation, CDN rights, payment, privacy.

---

## 14 — Observability

Ingest health, transcode, segment, CDN, QoE, chat lag, VOD, moderation, subscriptions.

---

## 15 — Simulation

Demonstrate ingest, ABR, chat, moderation, VOD, hot channel, CDN failover.

---

## 16 — Design Challenge

Build Twitch-like platform for 500 million peak viewers and 100,000 concurrent streams.

---

## 17 — AI Interview

Cover ingest, CDN, chat, ABR, VOD, failover, moderation.

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Ingest/CDN/ABR | 25 | Live pipeline |
| Chat/moderation | 20 | Room/broker |
| VOD/clips | 15 | Recording |
| Discovery/monetization | 10 | Catalog/sub |
| Scaling/reliability | 20 | Region/fail |
| Security/observability | 10 | QoE/audit |
| **Total** | **100** | |
