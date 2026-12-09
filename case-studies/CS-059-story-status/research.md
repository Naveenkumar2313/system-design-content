# CS-059 — Design Story/Status System

> **Content status:** Educational reference design. This case proposes a large-scale story/status platform and does not claim to describe a named product's private implementation.
>
> **Source alignment:** The catalogue identifies this as Case 59 in Category C: Social Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-059 |
| System name | Story/Status System |
| Real-world reference | Instagram Stories, WhatsApp Status, Facebook Stories are product examples, not asserted architectures |
| Category | Social Media |
| Category number | C |
| Case number | 59 |
| Difficulty | Intermediate |
| Short description | A scalable temporary-media platform for uploading photos/videos/text, fan-out story feeds, privacy-aware viewer lists, reactions/replies, view tracking, CDN delivery, TTL expiry, highlights, and multi-device access. |
| Primary users | Story creators, followers/contacts, viewers, operators |
| Key concepts | TTL, object storage/CDN, story session/items, fan-out, viewer tracking, media processing, privacy, reaction/reply, highlights |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-09 |

### Scope and assumptions

- A story session is a creator's group of items posted within a bounded period.
- An individual story item has creator, media/text, created/expire time, privacy, order, and lifecycle state.
- Stories are typically 24-hour, configurable per policy or product.
- Media bytes are stored in private/expiring object storage and delivered through signed/CDN paths.
- Feed, view, reaction/reply, and expiration are eventual for some derived states but privacy/existence must be enforced authoritatively.
- All sizes/SLAs are illustrative.

---

## 01 — Story

A user opens a story composer and uploads a photo or short video. The client requests a scoped upload session, sends media directly to object storage, and confirms completion. A media worker scans/transcodes/generates thumbnails and publishes story metadata.

The Story Feed Service builds eligible story trays for followers/contacts using relationship/privacy data. A viewer opens a tray, receives a viewer-ordered item, and can react/reply. View events are aggregated for creator summaries and not necessarily exposed in real time.

After TTL expires, the story becomes inaccessible and lifecycle workers delete objects/derivatives according to retention/highlight policy.

### Actors

1. **Client:** Upload/view/react/reply/manage stories/highlights.
2. **API Gateway/load balancer:** Auth/rate/control routing.
3. **Authentication/social graph:** Identity, follow/contacts/privacy.
4. **Story upload service:** Session, media grant, metadata.
5. **Media processing:** Scan, transcode, thumbnail, text rendering.
6. **Story feed service:** Active story tray and eligible viewers.
7. **Story metadata DB:** Session/item/viewer/privacy state.
8. **Object storage/CDN:** Temporary media/derivatives.
9. **View/reaction/reply:** Analytics and interaction.
10. **Expiration worker:** TTL, hide, delete, highlight.
11. **Notification/push:** New story or reply.

### Core journey

1. Creator requests upload session.
2. Client uploads media direct to object storage.
3. Worker validates/transcodes/thumbnails.
4. Story item becomes `ACTIVE` with TTL.
5. Feed service resolves eligible viewers.
6. Viewer opens story and receives media URL.
7. View event is deduped/aggregated.
8. Reaction/reply is validated and delivered.
9. Expiry hides item and lifecycle deletes object/data.

### Problem boundaries

This case covers temporary media upload, story/feed, view/reaction/reply, privacy, TTL, deletion, highlights, CDN, and scale. It does not implement full chat, social graph, media codec internals, or named provider architecture.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Upload photo/video/text story items | Must |
| FR-02 | Group items into story session/tray | Must |
| FR-03 | View eligible stories and navigate items | Must |
| FR-04 | React/reply to story | Should |
| FR-05 | Track unique and repeat view events | Must |
| FR-06 | View story-viewer list | Should |
| FR-07 | Hide stories from selected users | Must |
| FR-08 | Delete story before expiry | Must |
| FR-09 | Automatic expiry/TLL | Must |
| FR-10 | Support highlights/saved stories | Should |
| FR-11 | Mute story account/tray | Should |
| FR-12 | Multi-device view/resume | Should |
| FR-13 | Transcode/thumbnails/CDN | Must |
| FR-14 | Audit/privacy/moderation | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Upload latency | Illustrative p95 < 5 seconds control; bytes provider-dependent |
| NFR-02 | Story feed latency | Illustrative p95 < 300 ms warm |
| NFR-03 | Media delivery | CDN and adaptive playback |
| NFR-04 | Expiration | Hide within a bounded TTL window |
| NFR-05 | Availability | 99.95% API/feed; object/CDN target provider-defined |
| NFR-06 | Privacy | Eligible viewers only; hide/block/timestamp |
| NFR-07 | Scale | Millions of upload/active viewers |
| NFR-08 | Storage | Temporary object lifecycle/derivative cleanup |
| NFR-09 | Consistency | Privacy/expiry strongly policy-checked; view aggregate eventual |
| NFR-10 | Reliability | Outbox/retry/idempotent worker/view |

### Out of scope

Full social graph, permanent post pipeline, DM implementation, codec internals, highlights social archive policy, or provider-private architecture.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Daily active users | 300 million |
| Stories uploaded/user/day | 0.1 |
| Stories uploaded/day | 30 million |
| Photo/video ratio | 70% / 30% |
| Average photo | 3 MiB |
| Average video | 20 MiB |
| Story views/day | 5 billion |
| Peak concurrent viewers | 50 million |
| Story TTL | 24 hours |
| Active story sessions | ≈30 million × 24h average |

Daily original media:

- Photos: `21 million × 3 MiB ≈ 60.1 TiB/day`.
- Videos: `9 million × 20 MiB ≈ 171.7 TiB/day`.
- Combined ≈232 TiB/day before thumbnails, transcoded variants, replicas, and retention.

Views:

- `5 billion / 86,400 ≈ 57,870` story views/second average.
- 10× peak ≈578,700 view deliveries/second.
- View events and CDN egress can dwarf metadata API load.

### Sizing questions

- Photo/video ratio and average duration.
- Derived variants/thumbnail count.
- Highlight retention.
- Privacy audience distribution.
- Story tray fetch frequency.
- Exact expiration propagation.

---

## 04 — Naive Architecture

### Simplest viable design

Upload files to one application server and store URL + expiry in SQL. Feed queries all followed users and files.

**Components**
- App server
- Local/object disk
- Metadata DB
- Viewer

**Flow**
1. Upload media.
2. Store row.
3. Feed fetches every followed account.
4. Expiration cron deletes old rows/files.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

It is understandable but couples bytes to app server, cannot scale CDN/view, lacks TTL precision, privacy/feed indexing, and reliable expiry.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| App-server media bytes | Capacity/bandwidth | Direct upload/object/CDN |
| Feed scans all followed users | Hot read | Story tray/index |
| Expiry cron drift | Late hide/delete | TTL, lifecycle, eligibility query |
| View event storms | Metadata write | Aggregate/dedup |
| Private story leak | Privacy violation | Current policy filter before URL |
| CDN stale after delete | Deleted media accessible | Expiry URL/deny/origin/lifecycle |
| Duplicate upload | Extra object | Idempotent session/object key |
| Missing transcode | Playback failure | Worker/outbox/retry |
| Long source video | Storage/processing | Size/duration limit |
| Offline viewer | Repeated fetch | Sync/tray cursor/cache |
| User mutes story | Extra visibility | Feed/filter index |
| View privacy abuse | Unauthorized summary | Viewer auth/aggregate |

---

## 06 — Architecture Evolution

### V1 — App-server upload

App server receives media and stores metadata locally. It couples bytes and app capacity.

### V2 — Object storage/CDN

Client uploads direct to private storage. CDN serves eligible/approved media and thumbnails.

### V3 — Story session/item metadata

Separate story session and items with expiry, order, privacy, status.

### V4 — Story tray/feed

Eligibility/active story index resolves followed/allowed creators efficiently.

### V5 — Views/reactions/replies

Viewer events are deduped/aggregated; interactions use separate durable pipelines.

### V6 — TTL, highlights, multi-region

Lifecycle and expiry workers hide/delete; highlights copy retained objects under policy.

### Proposed evolved architecture

1. Client requests upload session.
2. Upload service verifies user/privacy/quota.
3. Object storage stores quarantine/original.
4. Media worker scans/transcodes/thumbs.
5. Story metadata becomes active with expiry and sequence.
6. Story feed index adds eligible creator/story.
7. Viewer receives active tray and CDN media URL.
8. View/reaction/reply event writes.
9. Expiry worker hides/deletes data after TTL.

### Story/session data model

`story_session`: session_id, creator_id, created_at, updated_at, status.

`story_item`: item_id, session_id, creator_id, media_key, thumbnail_key, type, position, created_at, expires_at, status, privacy.

`story_view`: item_id, viewer_id, device_id, viewed_at, aggregation_key.

`story_reaction/reply`: story item, user, payload, created_at.

`story_highlight`: item/session saved under archive policy.

### TTL and expiry

At request time:

`eligible = status=ACTIVE and expires_at > now and viewer passes privacy`

Expiry worker marks `EXPIRED`, revokes download authorization, submits object lifecycle cleanup, and removes story tray/feed index. CDN must not serve deleted item via stale cache; use private/short TTL URL and object deny/purge where needed.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | API/upload/control/realtime distribution |
| TBD | Client | Capture/upload/view/react/reply/highlight |
| TBD | API Gateway | Auth/rate/routing |
| TBD | Upload Service | Session/quota/signed URL |
| TBD | Object Storage | Original/derivative temporary media |
| TBD | Media Worker | Scan/transcode/thumbnail |
| TBD | Story Service | Session/item lifecycle |
| TBD | Story Feed | Eligible tray/index |
| TBD | Social Graph | Follow/privacy/hide |
| TBD | View Tracking | Dedup/aggregate |
| TBD | Reaction/Reply | Story interactions |
| TBD | Expiry Worker | Hide/delete/lifecycle |
| TBD | CDN | Media delivery |
| TBD | Metadata DB | Session/item/privacy/view aggregates |
| TBD | Broker/Outbox | Events |
| TBD | Cache | Tray/media/view state |
| TBD | Monitoring | Upload/view/expiry/CDN |

---

## 08 — Data Flow

### Flow A: Upload

1. Client requests upload.
2. Upload service checks user/quota/privacy.
3. Object session/url generated.
4. Client uploads bytes.
5. Completion verifies object/size/checksum.
6. Media worker scans/transcodes/thumbs.
7. Story item becomes active and outbox event publishes.

### Flow B: Story tray

1. Viewer requests story tray.
2. Service resolves followed/allowed creators and privacy.
3. Cache/index reads active items.
4. Expired/hidden items are excluded.
5. Tray is ordered and paged.
6. Media URLs are short-lived/authorized.

### Flow C: View

1. Viewer requests story item.
2. Auth/privacy/expiry checks run.
3. CDN/object serves media.
4. View event is deduped `(item, viewer, device/window)`.
5. Aggregate view list/counter updates.

### Flow D: Reaction/reply

1. Viewer sends reaction/reply.
2. Service verifies active item and permission.
3. Reaction/reply stored and event published.
4. Creator receives notification if allowed.

### Flow E: Expiry

1. Expiry worker evaluates `expires_at <= now`.
2. Marks item EXPIRED and removes from tray.
3. Revokes CDN/download access or uses short TTL.
4. Lifecycle deletes original/derivatives unless highlight retention.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Upload failure | Upload/checksum status | Retry/abort/cleanup |
| Media worker failure | Job/heartbeat/lag | Retry/DLQ/reprocess |
| Object/CDN outage | Health/origin/edge | Multi-region/CDN fallback |
| Expiry worker failure | TTL item scan lag | Query-time expiry and replay |
| Social graph privacy stale | Account/relationship mismatch | Fail closed/revalidate |
| View storm | Event queue/DB | Dedup/batch/cache |
| Duplicate view | Stable key | Idempotent aggregate |
| Replay expired URL | 403/origin/TTL | No media; refresh tray |
| Deleted story stale cache | Cache/list mismatch | Remove from tray/purge |
| Highlight cleanup conflict | Policy/retention | Separate retained object |

---

## 10 — Scaling

- Direct upload to object storage.
- CDN for media delivery.
- Partition story metadata by creator/tenant/time.
- Cache active tray and item URLs.
- Batch/dedup view events.
- Scale media workers by queue/bytes.
- Scale expiration by partitioned TTL index.
- Retention lifecycle handles object cleanup.
- Region storage based on residency/latency.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| App-proxy upload | Central control | Bandwidth/capacity |
| Direct upload | Scale | Signed URL lifecycle |
| SQL metadata | Integrity | Hot tray/partition |
| TTL index | Query efficiency | Maintenance/lag |
| Exact views | Precise | Storage/write |
| Aggregated views | Cheap | Less exact |
| CDN cache | Low latency | Delete/expiry propagation |
| Short media URL | Revocation | URL refresh/latency |

### Required decision record

Context, alternatives, selected option, expiry/privacy/cost consequence, revisit trigger.

---

## 12 — Cost

### Cost categories

Object media, CDN egress, transcoding, upload control, metadata, tray cache, view events, notifications, expiry/storage lifecycle, replicas.

### Estimation worksheet

Let:

- `S` = stories/day
- `P` = average photo bytes
- `V` = average video bytes
- `PV` = story views/day
- `TTL` = retention hours

`daily_original_media ≈ S × (photo_ratio×P + video_ratio×V)`

`active_media ≈ daily_original_media × TTL/24`

`cdn_egress ≈ story_views × average_delivered_bytes`

Exclude replica/thumbnail/transcoding/retention until separately modeled.

---

## 13 — Security

- Authenticated upload/view/react/reply.
- Social graph/privacy/hide/block checks.
- Private signed media URLs with short TTL.
- Scan malware, content, MIME, size/duration.
- Prevent object-key injection.
- CDN/origin private access.
- Redact view/user data.
- Audit story/share/delete/highlight.
- Rate-limit upload/view/reply.

---

## 14 — Observability

### Metrics

Upload success/latency, processing, story active/expired, tray latency, CDN hit/egress, view events, unique viewers, reaction/reply, expiry lag, lifecycle delete, privacy denial.

### Logs/traces

Propagate story/item/upload/view/creator/tenant IDs. Redact media URLs, private users, and content. Trace upload, process, active, tray, view, expire.

### Alerts

- Upload/processing failure.
- Expiry lag.
- CDN/origin error.
- Privacy denial anomaly.
- View event backlog.
- Storage lifecycle growth.

---

## 15 — Simulation

### Learning objective

Demonstrate upload, process, tray, view, expiry, highlight, reaction/reply, view dedup, privacy, CDN, and lifecycle.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| stories_per_day | Stories/day | Slider | 30000000 | 1 | 1000000000 |
| photo_share | Photo share | Slider | 0.70 | 0 | 1 |
| average_photo_mib | Average photo MiB | Slider | 3 | 0.1 | 100 |
| average_video_mib | Average video MiB | Slider | 20 | 0.1 | 10000 |
| story_views_per_day | Views/day | Slider | 5000000000 | 1 | 100000000000 |
| ttl_hours | Story TTL | Slider | 24 | 1 | 720 |
| privacy_block_share | Privacy block share | Slider | 0.01 | 0 | 1 |
| cdn_hit_ratio | CDN hit | Slider | 0.95 | 0 | 1 |

### Required scenarios

1. Upload photo/video.
2. Transcode/thumb failure.
3. Story tray eligibility/privacy.
4. View/reaction/reply.
5. Duplicate view.
6. Expire and lifecycle delete.
7. Highlight retention.
8. CDN stale after delete.
9. Reupload/idempotency.
10. Hidden/mute/block.
11. View event backlog.
12. Region/CDN failure.

### Acceptance checks

- Expired item hidden before CDN.
- Private/hide/block enforced.
- View duplicate deduped.
- Highlight retains intended item.
- Object delete not before expiry unless policy.
- TTL and CDN propagate correctly.

---

## 16 — Design Challenge

Build a story/status platform for 300 million DAU, 30 million uploads/day, 5 billion story views/day, and 24-hour expiry.

**Requirements**
- Direct upload/object/CDN.
- Story session/item privacy.
- Tray/feed/view/reaction/reply.
- TTL/expiry/highlight.
- Transcode/view analytics.
- Multi-region and observability.

**Learner deliverables**
1. Requirements/capacity.
2. Architecture/data flow.
3. Session/item/model.
4. Upload/transcode/CDN.
5. Tray/privacy/view.
6. TTL/highlight/delete.
7. Failure/cost/observability.
8. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Story vs post? | Temporary session/item/TTL |
| Q02 | Beginner | Session vs item? | Session contains ordered items |
| Q03 | Intermediate | How is upload scaled? | Direct upload/object/CDN |
| Q04 | Intermediate | How is tray generated? | Social graph eligibility/active index |
| Q05 | Intermediate | How are views deduped? | `(item,viewer,window/device)` |
| Q06 | Intermediate | How is privacy enforced? | Check before URL/feed |
| Q07 | Advanced | How is TTL guaranteed? | Query expiry + worker/revocation/lifecycle |
| Q08 | Advanced | How are highlights retained? | Separate archive/policy/object copy |
| Q09 | Advanced | How is CDN delete handled? | Short URL/purge/TTL/origin deny |
| Q10 | Advanced | How are media variants scaled? | Worker/queue/object/CDN |
| Q11 | Advanced | How are view events scaled? | Batch/aggregate/dedup |
| Q12 | Advanced | How are hidden users applied? | Social graph/privacy filter |
| Q13 | Advanced | How is duplicate upload prevented? | Session/key/idempotency |
| Q14 | Advanced | How is multi-device resume? | View cursor/session high-level |
| Q15 | Advanced | How is storage cost bounded? | TTL lifecycle/derivative cleanup |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Upload/views/TTL |
| Architecture/data flow | 15 | Upload/tray/view/expire |
| Temporary lifecycle | 20 | TTL, hide, delete, highlight |
| Privacy/security | 15 | Block/hide/signed URL |
| Media/CDN | 15 | Transcode/object/edge |
| Scaling/reliability | 15 | Queue, cache, region |
| Observability/cost | 10 | Metrics, lifecycle, cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
