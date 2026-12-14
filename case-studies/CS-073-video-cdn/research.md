# CS-073 — Design Video CDN

> **Content status:** Educational reference design. This case proposes a video CDN and does not claim to describe the private infrastructure of YouTube, Netflix, Twitch, or another named provider.
>
> **Source alignment:** The catalogue identifies this as Case 73 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-073 |
| System name | Global video content delivery network |
| Real-world reference | YouTube, Netflix, Twitch, and other large video providers are illustrative comparisons |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 73 |
| Difficulty | Intermediate |
| Short description | A global CDN for manifests, segments, subtitles, thumbnails, live windows, offline assets, and origin shielding, with routing, caching, ABR, prewarm, failover, authorization, observability, and capacity controls. |
| Primary users | Viewers, players, streamers, origin/media systems, operators |
| Key concepts | Edge cache, origin shield, cache key, HTTP range, HLS/DASH, manifest, segments, prewarm, purge, live window, failover |
| Related component IDs | CMP-001 (Load Balancer); CMP-008 CDN |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- This case owns delivery from origin to player, not source upload or codec generation.
- VOD objects are immutable segments/manifests/artwork/subtitles.
- Live media uses short-lived rolling manifests/segments and different cache TTL behavior.
- The control plane decides route, entitlement, origin, cache policy, purge, and edge state.
- The data plane serves HTTP/HTTPS range requests and realtime/live contribution remains upstream.
- All values are illustrative.

---

## 01 — Story

A publisher finishes a video rendition and registers its immutable manifest and segment objects with origin/CDN control. For a major release, the control plane prewarms popular manifests and segments in selected regions. A viewer requests playback through DNS/anycast or a regional playback API.

Routing selects a CDN edge region based on network state, geography, capacity, device, policy, and cache affinity. The edge serves manifest/segment cache hits immediately. On miss, the edge requests object storage or an origin shield. The shield deduplicates misses and protects origin storage.

The player receives an HLS/DASH manifest and fetches audio/video/subtitle segments. Segment keys are immutable and cacheable. Manifest keys have short TTL for live and longer TTL for VOD. Range requests, cache partitioning, request coalescing, stale-while-revalidate, and compression where appropriate reduce origin load and startup latency.

CDN authorization verifies account, region, license, signed URL, and DRM state before delivery where required. Public artwork and segments may use signed or policy-aware URLs; private media uses short-lived scope and edge policy. Stream/watch telemetry reports startup, hit ratio, rebuffer, route, and origin health.

### Actors

1. **Viewer/player:** Manifest/segment/range/ABR/telemetry.
2. **DNS/edge routing:** Region/PoP/route/capacity.
3. **CDN control:** Cache policy, purge, prewarm, origin, signed URL.
4. **Edge cache:** Manifest/segment/artwork/subtitle delivery.
5. **Origin shield:** Cache miss deduplication/origin protection.
6. **Object origin:** Immutable media artifacts.
7. **Live origin:** Rolling manifests/segments/low-latency state.
7. **Entitlement/DRM:** Authorization/license/key.
8. **Publisher:** Asset publish/purge/region availability.
9. **Telemetry:** CDN hit/latency/rebuffer/egress.
10. **Operations:** Capacity, route, purge, failover.

### Core journey

1. Publisher registers versioned manifest/assets.
2. Control applies region/license/cache policy.
3. Optional prewarm populates edge/shield.
4. Player resolves route and requests manifest.
5. Edge serves cache or retrieves through shield.
6. Player requests segment/range/audio/subtitle.
7. Edge/ABR delivery adapts playback.
8. Telemetry updates health/routing.
9. Purge/takedown invalidates public/private caches.
10. Live origin advances rolling manifest.

### Problem boundaries

This case covers content routing, caching, origins, shielding, manifests/segments, live/VOD TTL, authorization, purge, prewarm, failover, and observability. It does not own encode/upload or end-user playback ranking.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Deliver manifest/segment/range/subtitle/artwork | Must |
| FR-02 | VOD immutable cache keys and validation | Must |
| FR-03 | Live rolling manifest/segment cache | Must |
| FR-04 | DNS/anycast/regional edge routing | Must |
| FR-05 | Origin shield/request coalescing | Must |
| FR-06 | Cache prewarm/popular release | Must |
| FR-07 | Cache purge/takedown/TTL invalidation | Must |
| FR-08 | Signed URL/token/entitlement validation | Must |
| FR-09 | Alternate origin/edge failover | Must |
| FR-10 | HTTP range/partial cache support | Must |
| FR-11 | Live low-latency and stale-window policy | Must |
| FR-12 | Telemetry/routing health/QoE | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Startup latency | p95 below 1 s warm edge |
| NFR-02 | Segment availability | 99.99% edge/data-plane |
| NFR-03 | Cache hit | 95–99% for long-tail VOD |
| NFR-04 | Origin protection | shields, coalescing, rate limits |
| NFR-05 | Scale | millions concurrent / terabits/s |
| NFR-06 | Purge | seconds–minutes depending scope |
| NFR-07 | Live freshness | manifest seconds, segment bounded |
| NFR-08 | Security | signed URL, TLS, authorization, purge |
| NFR-09 | Consistency | immutable VOD; eventual live/dns health |
| NFR-10 | Observability | hit/egress/origin/rebuffer/error/route |

### Out of scope

Transcode, upload, end-user ranking, proprietary named-CDN implementation, and live ingest contribution protocol.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Concurrent viewers | 50 million |
| Average bitrate | 4 Mbit/s |
| Requests/s | 20 million |
| Segment size | 1–4 MiB |
| Segment length | 2–6 seconds |
| Edge sites | 100–300 |
| VOD catalog objects | billions |
| Live channels | 100,000 |

### Back-of-envelope calculations

- Peak media throughput = `50 million × 4 Mbit/s = 200 terabits/s`.
- 20 million segment/range requests/s require request parsing, cache partition, and origin coalescing.
- 6-second segments at 4 Mbit/s average 3 MiB per segment.
- 100 billion views/day create significant egress but popular objects receive high edge reuse.
- Live 100,000 channels × renditions/manifests create many small/short-lived objects.

### Capacity implications

Edge disk/SSD and memory are tiered by manifest, segment, subtitle, and artwork. Origin shields aggregate misses. DNS/anycast/routing must account for health and capacity. Live and VOD need different TTLs.

---

## 04 — Naive Architecture

Viewer requests video bytes from one origin server. The server stores/serves the whole file.

**Problems**

- Origin bandwidth bottleneck.
- Whole-file and range delivery inefficiency.
- One region/PoP outage.
- Popular content cache stampede.
- Live manifest stale or too small cache.
- No purge/entitlement/route/telemetry.

### Naive architecture diagram

See `architecture.png`.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Origin overload | stalls/egress | shield/cache/coalesce |
| Cache stampede | miss burst | request collapse/stale |
| Popular release | cold edge | prewarm/prefetch |
| Live TTL wrong | latency/error | live window policy |
| Long TTL private | stale unauthorized | short URL/policy/purge |
| Range miss | poor cache | range-aware cache |
| Edge outage | playback fail | alternate edge/DNS |
| DNS stale | wrong route | health low TTL |
| Origin mismatch | wrong asset | immutable/versioned key |
| Purge failure | stale policy | purge token/audit/retry |
| Hot key | disk/CPU | partition/replica/rate |
| Fragmentation | low cache efficiency | segment ladder/key policy |

---

## 06 — Architecture Evolution

### V1 — Origin proxy

One server forwards objects to clients.

### V2 — Edge cache

Static segment/object cache near viewers.

### V3 — Origin shield and regional tier

Miss coalescing protects origin and improves reuse.

### V4 — Routing and entitlement

DNS/anycast/geo/capacity routing and signed token/license policy.

### V5 — Live/VOD optimization

Rolling manifests, short TTL, stale window, range cache, prewarm.

### V6 — Multi-origin and autonomous failover

Multiple origins/regions, edge health, route failover, purge/audit.

### Proposed architecture

1. Publisher registers immutable or live asset manifests.
2. Control plane selects origin/region/cache/policy.
3. DNS/anycast routes player to healthy edge.
4. Edge serves cache hit or queries shield.
5. Shield collapses misses and fetches origin.
6. Player requests manifest/segments/ranges.
7. Live manifest/segment policy differs from VOD.
8. Signed/entitlement policy checks at control/edge.
9. Telemetry adjusts route/capacity/cache.
10. Purge/takedown propagates or fails visibly.

See `architecture-evolved.png`.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Control/origin/routing distribution |
| CMP-008 | CDN | Edge caching and origin retrieval |
| TBD | DNS/Anycast Router | Region/PoP/health/capacity route |
| TBD | Edge Cache | Manifest/segment/range cache |
| TBD | Origin Shield | Miss aggregation/origin protection |
| TBD | Object Origin | Immutable VOD assets |
| TBD | Live Origin | Rolling live manifests/segments |
| TBD | CDN Control | Policy, purge, prewarm, origin |
| TBD | Entitlement/DRM | Signed URL/license/account region |
| TBD | Cache Key Service | Key normalization/token/privacy |
| TBD | Telemetry | Hit/latency/egress/rebuffer/route |
| TBD | Purge Service | Invalidate asset/key prefix/global |
| TBD | Alternate Origin | Regional/backup failover |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/cdn/assets` | Register asset manifest/origin |
| PATCH | `/v1/cdn/assets/{id}` | Update cache/region/policy |
| POST | `/v1/cdn/prewarm` | Prime popular objects |
| POST | `/v1/cdn/purge` | Purge URL/key/prefix |
| GET | `/v1/cdn/health/{region}` | Origin/edge state |
| POST | `/v1/cdn/tokens` | Scoped playback URL |
| GET | `/v1/cdn/metrics` | Hit/egress/origin/latency |
| GET | `/v1/edge/{asset}/manifest` | Manifest |
| GET | `/v1/edge/{asset}/segments/{id}` | Segment/range |

### Illustrative cache schema

**asset_policies**

| Field | Type | Purpose |
|---|---|---|
| asset_id/version | ID | Immutable asset |
| content_type | enum | VOD/live/manifest/segment |
| cache_key_template | text | Key normalization |
| ttl | integer | Cache lifetime |
| stale_policy | enum | stale-if-error/revalidate |
| origin_id | ID | Primary origin |
| region_allow | set | Delivery |
| auth_policy | enum | Public/signed/license |

**edge_events**

| Field | Type | Purpose |
|---|---|---|
| edge_id | ID | PoP |
| asset_id | ID | Object |
| cache_status | enum | Hit/miss/stale |
| origin/status/latency | fields | Retrieval |
| bytes | integer | Egress |
| timestamp | timestamp | Telemetry |

**purge_tasks**

| Field | Type | Purpose |
|---|---|---|
| purge_id | UUID | Operation |
| scope | enum | URL/key/prefix/global |
| region | set/null | Scope |
| state | enum | Queued/propagating/done/failed |
| audit/account | fields | Authorization |

---

## 08 — Data Flow

### VOD delivery

1. Client gets manifest URL/region.
2. Edge validates route/token where required.
3. Manifest cache hit/miss is resolved.
4. Shield fetches origin on miss and caches.
5. Segment requests use immutable versioned keys.
6. Range-aware cache returns partial/whole segment.
7. Telemetry updates hit/latency/origin metrics.

### Live delivery

1. Live origin creates rolling manifest and segment.
2. Edge cache TTL is very short and stale window limited.
3. Player requests latest/sliding manifest.
4. Live segment key is short-lived or immutable once published.
5. Alternate live origin/edge available for failover.
6. Realtime telemetry detects lag/404/edge gap.

### Cache miss

1. Edge misses or detects stale policy.
2. Request coalescer creates single shield origin request.
3. Shield fetches origin or alternate origin.
4. Origin response validates object/checksum/status.
5. Edge/shield cache and serve; failure does not stampede.

### Purge/takedown

1. Publisher/control validates purge scope.
2. Purge fan-out reaches edge/region.
3. Edge marks cache entry invalid/blocked.
4. Signed/private delivery checks updated state.
5. Operation reports propagation/failure.

### Failover

1. Health/telemetry detects origin/edge region.
2. Route shifts or returns alternate manifest.
3. Shield/origin uses backup.
4. Player retries alternate edge/segment.
5. Recovered region receives replayed assets/health.

See `data-flow.md`.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Origin outage | 5xx/latency | shield/stale/alternate origin |
| Shield overload | miss/coalesce | regional shields/rate |
| Edge outage | health/route | alternate PoP/DNS |
| DNS stale | health/TTL | low TTL/route invalidate |
| Cache stampede | miss burst | coalesce/stale |
| Purge propagation | task state | retry/audit/deny stale |
| Live manifest stale | version/lag | origin refresh/retry |
| Segment missing | 404/manifest | alternate origin/CDN reupload |
| Signed URL invalid | auth/clock | clock/renew/signed policy |
| Cache hot key | disk/request | partition/replica |
| Origin mismatch | key/version | immutable key/checksum |
| Region takedown | policy | region deny/purge |

---

## 10 — Scaling

### Edge tier

Partition cache by object key and content type. SSD/disk tiers hold popular segments/manifests. Memory tier handles hot metadata/manifests. Range cache can serve partial or whole segment coherently.

### Origin shield

One/multiple shield regions aggregate misses. Request coalescing prevents duplicate origin fetches. Shield cache TTL mirrors edge but has a longer stale window.

### Routing

DNS/anycast/HTTP redirects choose nearest/healthy/capacity route. Route decisions combine geography, network, edge health, cache affinity, region policy, and origin.

### Live scaling

Small live windows and short TTL. CDN shields publish segments quickly. Multi-origin and cross-edge routing protect hot channels. LL-HLS/DASH require segment-window freshness.

### VOD scaling

Immutable versioned keys permit long cache. Prewarm major releases. Popular segments can be replicated or hot-key partitioned. Cold long-tail objects remain origin-shielded.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Large edge cache | hit/latency | cost/disk |
| Long TTL | origin offload | stale/purge risk |
| Short TTL | freshness | origin load |
| Stale while revalidate | resilience | stale policy |
| Prewarm | launch | waste/cost |
| Anycast | simple route | traffic/policy locality |
| DNS routing | controls | cache TTL delay |
| Request coalesce | origin protection | first request latency |
| Range cache | partial efficiency | key/fragmentation |
| Multiple origins | failover | consistency/egress |

---

## 12 — Cost

### Cost drivers

- Egress bytes to viewers.
- Edge capacity/disk/compute.
- Shield and origin retrieval.
- DNS/routing/control.
- Telemetry and log storage.
- Prewarm and purge operations.
- Live segment request volume.
- Cross-region replication/failover.

### Estimation worksheet

Let `V` = views/s, `B` = delivered bytes/s, `H` = edge hit ratio, `R` = range/cache factor, `I` = live manifest request/s.

- Edge egress/s ≈ `V × B`.
- Origin egress/s ≈ `edge_miss_bytes × (1 - H)` plus revalidation.
- Shield miss/day = misses × coalescing factor.
- Live request cost = manifest/segment RPS × edge/control cost.
- Monthly egress cost = egress bytes × provider regional tier.

Use provider CDN, storage, shield, DNS, and origin prices.

---

## 13 — Security

- Use HTTPS/TLS and short-lived signed URLs/tokens for private media.
- Bind token to account/profile/title/region/expiry/device where appropriate.
- Validate entitlements at edge/control; DRM/license remains separate.
- Purge private/blocked/expired assets and cache headers.
- Prevent cache poisoning through normalized keys and strict host handling.
- Do not cache authorization responses in public edge keys.
- Encrypt origin/control and restrict purge/prewarm operations.
- Audit route, purge, origin, and key policy changes.
- Log minimal signed URL/PII and rotate secret keys.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Edge | hit/miss/stale/404/5xx/latency |
| Origin | retrieval, shield miss, throughput, 5xx |
| Live | manifest age, segment 404, live lag |
| VOD | startup, rebuffer, seek/range |
| Routing | region/PoP, health, failover |
| Cache | hot key, disk, eviction, stampede |
| Purge | scope, age, propagation, failure |
| Entitlement | denial, signed URL, region |

Propagate asset/version/edge/region/request/manifest IDs. Redact signed tokens and private paths. Alert on hit drop, origin egress, cache stampede, edge/PoP outage, manifest age, segment 404, purge failure, route mismatch, and startup/rebuffer increase.

---

## 15 — Simulation

### Learning objective

Demonstrate VOD/live edge delivery, origin shielding, cache keys/TTL/range, routing, prewarm/purge, entitlement, and failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_viewers | Concurrent viewers | Slider | 50000000 | 100 | 500000000 |
| average_bitrate_mbps | Average Mbps | Slider | 4 | 0.5 | 100 |
| edge_request_per_second | Edge requests/s | Slider | 20000000 | 1 | 500000000 |
| segment_size_mib | Segment size MiB | Slider | 3 | 0.1 | 100 |
| segment_seconds | Segment seconds | Slider | 6 | 1 | 60 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.98 | 0 | 1 |
| live_channel_count | Live channels | Slider | 100000 | 1 | 1000000 |
| edge_count | Edge sites | Slider | 200 | 1 | 1000 |

### Required scenarios

1. VOD manifest/segment cache hit.
2. Cold origin/edge cache stampede.
3. Range request cache.
4. Origin shield miss collapse.
5. Hot-key/viral release.
6. Prewarm launch.
7. Purge/takedown propagation.
8. Live rolling manifest TTL.
9. Live segment missing/failover.
10. Signed URL/region denial.
11. Edge/PoP outage.
12. DNS/routing stale.
13. Origin shield failure.
14. Alternate origin recovery.

### Acceptance checks

- VOD immutable key and live key differ.
- Shield collapses cache-miss storm.
- Purge cannot be bypassed by stale cache.
- Private asset cannot appear in public key.
- Range request respects cache policy.
- Edge failover preserves entitlement.
- Values are estimates.

See `simulation-spec.md`.

---

## 16 — Design Challenge

Design a video CDN for 50 million concurrent viewers, 200 terabits/s aggregate media, 20 million edge requests/s, 100–300 edge sites, and 100,000 live channels.

**Learner deliverables**

1. Requirements/capacity.
2. Edge/shield/origin architecture.
3. VOD/live cache policy.
4. Routing/health/failover.
5. Manifest/segment/range.
6. Purge/prewarm/token.
7. Stampede/hot key.
8. Security/region.
9. Cost/observability.
10. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | What is an origin shield? | Regional cache tier deduplicating edge misses |
| Q02 | Beginner | Manifest vs segment cache? | Control/window vs immutable media objects |
| Q03 | Intermediate | VOD TTL vs live TTL? | Long immutable versus short rolling |
| Q04 | Intermediate | How does range caching work? | Cache whole/partial segments by normalized key |
| Q05 | Intermediate | How is origin stampede prevented? | Coalescing, stale, retry, rate |
| Q06 | Intermediate | How is edge failover selected? | Health/capacity/network/geography |
| Q07 | Advanced | How does prewarm help? | Removes cold misses before launch |
| Q08 | Advanced | How is purge scoped safely? | Asset/version/key/prefix/region/audit |
| Q09 | Advanced | How are private assets secured? | Signed URL/token/edge policy, no public key |
| Q10 | Advanced | How do live segments remain fresh? | Rolling window/short TTL/alternate origin |
| Q11 | Advanced | How is DNS versus anycast handled? | DNS control vs route-local BGP failover |
| Q12 | Advanced | How are hot segments replicated? | Tier/partition/replica/rate |
| Q13 | Advanced | How are cache key variants controlled? | Normalize auth/query/ABR/device safely |
| Q14 | Advanced | How is stale data prevented for takedown? | Purge, short private TTL, deny policy |
| Q15 | Advanced | Which consistency differs? | VOD immutable; live/routing/purge eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Viewers/egress/request/edge |
| Architecture/data flow | 15 | Edge/shield/origin/routing |
| Cache/range/live/VOD | 25 | Key/TTL/segments/windows |
| Resilience/failover | 20 | Origin/edge/route/purge |
| Security/authorization | 15 | Signed URL/token/DRM boundary |
| Cost/observability | 15 | Egress/hit/latency/alerts |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
