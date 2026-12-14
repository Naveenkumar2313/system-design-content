# CS-080 — Design Image Processing Pipeline

> **Content status:** Educational reference design. This case proposes an image-processing pipeline and does not claim to describe the private infrastructure of Cloudinary, Imgix, ImageKit, AWS, or another provider.
>
> **Source alignment:** The catalogue identifies this as Case 80 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-080 |
| System name | Distributed image processing pipeline |
| Real-world reference | Cloudinary, Imgix, ImageKit, and serverless/object-storage processors are illustrative comparisons |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 80 |
| Difficulty | Intermediate |
| Short description | A scalable image pipeline covering upload validation, malware/format/security checks, metadata/extraction, thumbnail/responsive/format optimization, object storage, CDN caching, transform DSL, worker scale, and replay. |
| Primary users | Uploading applications, marketers, ecommerce, social users, operators |
| Key concepts | Safe image decode, resize/crop, format, EXIF, ICC, thumbnail, transform URL, CDN cache, on-demand/preprocess, worker queue |
| Related component IDs | CMP-001 (Load Balancer); CMP-008 CDN |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Inputs include JPEG, PNG, WebP, AVIF, GIF, HEIC/HEIF, TIFF, SVG with policy, PDF/rasterization where allowed.
- Processing supports resize/crop/rotate/strip/redact/watermark/compress/format/quality/face/object-aware transforms.
- Delivery supports preprocessed presets and on-demand URL transformations.
- Workers decode untrusted images in sandbox/resource-limited environments.
- All values are illustrative.

---

## 01 — Story

An application uploads a profile, product, social, or marketing image. The control plane creates an upload session, validates owner/type/quota, and issues a signed object URL. The source is transferred directly to private object storage.

An ingest worker confirms MIME/container, decodes dimensions/frame/color metadata, strips or preserves metadata by policy, scans malware, and writes a canonical source. If the image is not allowed or cannot be safely decoded, it enters quarantine or returns a processing error.

For each preset, workers create thumbnails, responsive sizes, format variants, crop variants, quality levels, and preview assets. Operations are represented in a signed transform DSL or a versioned preset catalog. On-demand delivery can request `width=...&height=...&crop=...&format=...&quality=...&signature=...`.

A CDN edge caches manifest/preset/derivative. A cache miss calls an origin transform worker or shield. The worker validates the request, fetches canonical source, executes transform, writes derivative, returns bytes, and records the artifact checksum.

Batch jobs prewarm popular presets. Cold on-demand jobs are bounded and deduplicated. EXIF/ICC/GPS/redaction policy prevents sensitive metadata leakage.

### Actors

1. **Client/application:** Upload/request transform/display.
2. **Upload control:** Session/quota/type/signed URL.
3. **Object storage:** Canonical/original/derivative.
4. **Ingest worker:** Decode/validate/metadata/quarantine.
5. **Transform workers:** Resize/crop/format/compress/watermark.
6. **Preset/catalog:** Versioned transform definitions.
7. **CDN/origin shield:** Cache, miss collapse, delivery.
8. **Security/rights:** MIME, tenant, redaction, signed URL.
9. **Job ledger/DLQ:** Retry/checkpoint/replay.
10. **Analytics:** Source/derivative/QoE/cache/cost.

### Core journey

1. Authenticate and create upload.
2. Object storage receives source.
3. Ingest validates and extracts metadata.
4. Preset/transform manifest expands.
5. Worker generates/resolves derivative.
6. Artifact is checksum-verified and cached.
7. CDN serves responsive/format image.
8. On-demand miss executes transform.
9. Worker/event updates status/cache/analytics.
10. Replay/lifecycle handles failures.

### Problem boundaries

This case covers image intake, validation, metadata/security, transforms, derivatives, CDN/origin caching, on-demand and batch processing, worker scaling, and failure. It does not cover general DAM workflow or complete document/video pipelines.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Resumable image upload | Must |
| FR-02 | MIME/container/dimension/size validation | Must |
| FR-03 | Safe image decode in sandbox | Must |
| FR-04 | Resize/crop/rotate/flip/pad | Must |
| FR-05 | Format conversion JPEG/PNG/WebP/AVIF | Must |
| FR-06 | Quality/compression/progressive/lossless | Must |
| FR-07 | Thumbnail/sprite/responsive variants | Must |
| FR-08 | EXIF/ICC/GPS metadata strip/redact | Must |
| FR-09 | Watermark/overlay/redaction/face policy | Should |
| FR-10 | Preset/version/signed transform URL | Must |
| FR-11 | Preview/animation/frame selection | Must |
| FR-12 | CDN cache/purge/prewarm | Must |
| FR-13 | Malware/quarantine/replay | Must |
| FR-14 | Audit/usage/lifecycle | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Upload | 99.95% resumable control |
| NFR-02 | Thumbnail latency | p95 below 1 s warm |
| NFR-03 | Origin hit | 95–99% cache after warm |
| NFR-04 | Scale | millions images/day |
| NFR-05 | Safety | untrusted decode/resource limits |
| NFR-06 | Durability | source/variant/checksum |
| NFR-07 | Determinism | source/preset/library/version |
| NFR-08 | Cost | cache/format/variant optimization |
| NFR-09 | Privacy | EXIF/GPS/redaction |
| NFR-10 | Observability | upload/process/cache/cost/error |

### Out of scope

Named-provider internals, creative editor, general OCR/CV model, full video/document pipeline.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Images/day | 100 million |
| Average source size | 5 MiB |
| Avg transformations/request | 3 |
| Peak upload RPS | 100,000 |
| Peak transform RPS | 1 million |
| Derivatives/asset | 10–50 |
| CDN edge hit ratio | 95–99% |
| Regions | 20 |

### Back-of-envelope calculations

- Source intake = `100 million × 5 MiB ≈466 TiB/day`.
- 10 derivatives ×100 million = 1 billion derivative jobs/day.
- Peak transform 1 million RPS requires CDN/dedup and origin protection.
- Each source average 4000×3000 pixels can create CPU/memory spikes.
- 95–99% cache hit leaves 1–5% origin/miss transformation.

### Capacity implications

CDN caches transform artifacts. Origin shielding collapses misses. Worker pools partition by CPU/memory/format. Batch and on-demand queues use quotas. Object storage uses source/derivative tiers.

---

## 04 — Naive Architecture

An app server downloads an uploaded image, processes it synchronously, writes a local result, and returns it.

**Problems**

- App server/memory bottleneck.
- Untrusted decoder DoS.
- No cache/CDN.
- No format/quality policy.
- Metadata leakage.
- One failure restarts work.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Decoder bomb | memory/CPU | dimension/pixel/decode limit |
| Malicious SVG | script/vector | sanitize or disable |
| EXIF/GPS leak | privacy | strip/redact policy |
| Wrong MIME | parser exploit | magic/sniff/container check |
| Hot transform | origin overload | CDN/cache/coalesce |
| Cache stampede | miss burst | request collapse/stale |
| Format unsupported | playback fail | capability/preset |
| Crop wrong | UX | focal/face/subject policy |
| Worker crash | missing derivative | lease/retry/checkpoint |
| Variant explosion | cost | presets/bounds/cache |
| Source/transform mismatch | wrong result | versioned key/checksum |
| Purge stale | wrong asset | version/purge/audit |

---

## 06 — Architecture Evolution

### V1 — Sync app server

Decode and transform in request.

### V2 — Upload/object queue

Source storage and asynchronous worker.

### V3 — Preset derivatives/CDN

Preprocessed variants and cache.

### V4 — On-demand transform

Signed transform URL and origin derivation.

### V5 — Smart/crop/format/metadata

Focal/face/ICC/color/AVIF/WebP policy.

### V6 — Regional cache/sandbox/autoscale

Origin shield, worker isolation, quota, lifecycle.

### Proposed architecture

1. Client uploads source via signed URL.
2. Ingest validates and extracts metadata.
3. Preset engine creates variant jobs.
4. Worker safely decodes/transforms.
5. Artifact checksum writes to object storage.
6. CDN cache serves preprocessed/on-demand.
7. Origin shield collapses misses.
8. Signed/preset policy validates transform.
9. Audit/lifecycle tracks artifact.
10. DLQ/replay handles failure.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Upload/control/origin routing |
| CMP-008 | CDN | Derivative caching/delivery |
| TBD | Upload Control | Session/quota/signed URL |
| TBD | Object Storage | Source/derivative |
| TBD | Ingest Worker | Decode/metadata/security |
| TBD | Preset Engine | Transform catalog/policy |
| TBD | Transform Worker | Resize/crop/format/filter |
| TBD | Origin Shield | Miss collapse/cache |
| TBD | Cache Key Service | Normalize/sign/policy |
| TBD | Malware/EXIF | Scan/redact/ICC/GPS |
| TBD | Job Ledger/DLQ | Stage/retry/replay |
| TBD | Analytics/Lifecycle | QoE/cost/cache/cleanup |

### Illustrative transform surface

| Operation | Example |
|---|---|
| Resize | `w=800&h=600&fit=inside` |
| Crop | `crop=smart&focal=40,60` |
| Format | `format=webp` |
| Quality | `q=82` |
| Rotate | `rotate=90&autorotate=true` |
| Strip | `strip=metadata,gps,icc?` |
| Overlay | `watermark=tenant/logo.png` |
| Redact | `blur=face&region=` |
| Progressive | `progressive=true` |

### Signed/preset example

```text
/assets/{asset}/{version}/w_800,h_600,c_fill,q_82,f_webp,sig_<signature>
```

### Illustrative data model

**images**

| Field | Type | Purpose |
|---|---|---|
| tenant/asset/version | IDs | Isolation |
| source_key/checksum | fields | Integrity |
| mime/width/height/frames | fields | Decode |
| color/icc/exif policy | fields | Privacy |
| state | enum | Quarantine/ready/removed |

**transform_jobs**

| Field | Type | Purpose |
|---|---|---|
| transform_id | UUID | Idempotency |
| source_key/version | fields | Input |
| preset/version/signature | fields | Policy |
| state | enum | Queued/running/succeeded/failed/DLQ |
| derivative_key/checksum | fields | Output |
| worker/attempt | fields | Lease/retry |

**derivatives**

| Field | Type | Purpose |
|---|---|---|
| tenant/asset/version | IDs | Scope |
| preset/config hash | fields | Cache key |
| format/width/height/size | fields | Artifact |
| ttl/policy | fields | Cache/lifecycle |

---

## 08 — Data Flow

### Upload and ingest

1. Client requests signed upload.
2. Object storage stores source.
3. Ingest worker fetches with resource limits.
4. Magic/container/dimension/frame checks.
5. Metadata and EXIF/GPS policy apply.
6. Canonical source/checksum stores.
7. Preset jobs queue.

### Batch processing

1. Preset catalog expands variants.
2. Workers decode source once or bounded.
3. Resize/crop/format/quality/watermark apply.
4. Derivative is checksum-verified.
5. Artifact registered and CDN prewarm.

### On-demand delivery

1. Request arrives to CDN/origin shield.
2. Cache key normalized and signature/rights checked.
3. Cache hit returns.
4. Miss collapses/coalesces at shield.
5. Transform worker fetches source/transforms.
6. Artifact stores/caches and returns.

### Failure/replay

1. Decode/worker fails or lease expires.
2. Retry bounded stage with same config.
3. Permanent failure enters DLQ/quarantine.
4. Operator replay uses source/preset version.
5. CDN stale variant is purged/versioned.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Decoder bomb | resource/pixel limits | quarantine/fail |
| SVG script | policy parser | reject/sanitize |
| Wrong MIME | magic/container | reject |
| EXIF leakage | metadata scan | strip/redact |
| Worker crash | lease timeout | retry/replay |
| Cache stampede | miss burst | coalesce/stale |
| Origin loss | 5xx/health | shield/alternate |
| CDN stale | purge mismatch | version/purge |
| Transform flood | RPS/quota | throttle/queue |
| Checksum mismatch | output check | rerun |
| Codec unsupported | worker error | fallback preset |
| Storage leak | lifecycle | archive/purge |

---

## 10 — Scaling

### Worker pools

Separate low/medium/heavy memory pools. Format-specific pools isolate decoder/encoder. CPU worker autoscale from queue age/RPS. GPU optional for ML face/object transforms.

### Cache

CDN caches normalized versioned derivative. Origin shield protects object storage. Request coalescing prevents duplicate transforms. Stale-while-revalidate policies differ by source state.

### Presets

Preset bounds prevent arbitrary dimensions/operations. Popular presets prewarm. Cold variants are on-demand. Variant/lifecycle policy removes unused derivatives.

### Regional

Tenant source/derivative region follows residency. Regional cache and worker reduce cross-region egress. Cross-region source failover follows policy.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Preprocess | low latency | storage/variant |
| On-demand | flexibility | cold origin |
| High quality | visual | size/CPU |
| AVIF/WebP | bandwidth | compatibility |
| JPEG/PNG | compatibility | size/features |
| Smart crop | UX | ML/fail false |
| Strip metadata | privacy | edit/history loss |
| Preserve ICC | color | metadata/size |
| CDN cache | scale | purge/TTL |
| Serverless | autoscale | cold/limits |

---

## 12 — Cost

### Cost drivers

- Source/derivative storage.
- Decode/encode worker CPU/memory.
- Optional GPU/ML/crop.
- CDN egress and cache.
- Origin shield/transform.
- Upload/queue/audit.
- Metadata/lifecycle.

### Estimation worksheet

Let `I` = images/day, `S` = source MiB, `D` = derivatives, `T` = transform RPS, `H` = CDN hit.

- Source/day ≈ `I × S`.
- Derivative/day ≈ `I × D × average_derivative_size`.
- Transform work ≈ `I × D × pixels × preset cost`.
- Origin miss = `T × bytes × (1 - H)`.
- CDN cost = edge egress × region tier.

Use provider worker/storage/CDN pricing.

---

## 13 — Security

- Decode untrusted content in sandbox/resource limits.
- Reject/disable script-capable SVG/embedded active content unless policy.
- Validate MIME, container, dimensions, frames, pixel, compression.
- Strip/redact EXIF/GPS and signed URLs.
- Tenant/RBAC/asset/version checks before transform/share.
- Encrypt source/derivative and restrict origin.
- Sign transform/preset and prevent URL parameter abuse.
- Audit upload/process/transform/share/purge.
- Quarantine malware and parser exploit.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Upload | session/part/checksum/resume |
| Ingest | format/dimension/decode/quarantine |
| Transform | latency/preset/worker/pixel/CPU |
| Cache | hit/miss/stampede/purge |
| Origin | shield miss/retries/egress |
| Metadata | EXIF/ICC/GPS/redaction |
| Security | malicious/mime/resource/quarantine |
| Cost | source/derivative/storage/egress |

Propagate tenant/asset/version/preset/job/cache/request IDs. Redact signed URLs and source PII. Alert on decoder bomb, worker crash, queue age, stampede, cache hit drop, origin miss, malformed format, checksum mismatch, quota abuse.

---

## 15 — Simulation

### Learning objective

Demonstrate upload/validation, transform presets, safe decode, format optimization, CDN/on-demand, cache stampede, worker autoscale, replay, and metadata redaction.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| images_per_day | Images/day | Slider | 100000000 | 1000 | 1000000000 |
| peak_upload_rps | Upload RPS | Slider | 100000 | 1 | 10000000 |
| peak_transform_rps | Transform RPS | Slider | 1000000 | 1 | 50000000 |
| average_source_mib | Source MiB | Slider | 5 | 0.1 | 1000 |
| derivatives_per_asset | Derivatives/asset | Slider | 20 | 1 | 500 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.98 | 0 | 1 |
| worker_failure_probability | Worker failure | Slider | 0.001 | 0 | 1 |
| region_count | Regions | Slider | 20 | 1 | 100 |

### Required scenarios

1. Resumable upload/checksum.
2. Decoder bomb/quarantine.
3. SVG script/MIME reject.
4. EXIF/GPS/ICC policy.
5. Resize/crop/format/quality.
6. Preprocessed and on-demand delivery.
7. CDN cache stampede.
8. Origin shield/coalesce.
9. Worker crash/retry/replay.
10. Preset/asset cache key mismatch.
11. Purge stale derivative.
12. Regional failover/quota.

### Acceptance checks

- Untrusted decode is resource bounded.
- EXIF/GPS policy is applied.
- Signed/preset cache key is deterministic.
- Stampede is collapsed.
- Purge invalidates stale variant.
- Replay reuses source/config.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design an image pipeline for 100 million images/day, 5 MiB source, 20 derivatives/asset, 100,000 upload RPS, 1 million transform RPS, and 20 regions.

**Learner deliverables**

1. Requirements/capacity.
2. Upload/validation.
3. Safe decode/metadata.
4. Transform/preset.
5. CDN/origin/shield.
6. Worker queue/autoscale.
7. Cache/stampede/purge.
8. Security/privacy.
9. Cost/lifecycle.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Why async processing? | Decode/transform is expensive and fault-prone |
| Q02 | Beginner | Original vs derivative? | Immutable source vs generated cache |
| Q03 | Intermediate | How is a decoder bomb prevented? | Pixel/dimension/memory/decompression limits |
| Q04 | Intermediate | Why strip EXIF/GPS? | Privacy/size/security |
| Q05 | Intermediate | How is cache key defined? | Source/version/preset/operation/config |
| Q06 | Intermediate | Preprocess vs on-demand? | Storage/latency versus flexibility/cold |
| Q07 | Advanced | How is stampede handled? | Coalescing, stale, rate, lock |
| Q08 | Advanced | How is SVG handled? | Strict sanitize/reject/disable scripts |
| Q09 | Advanced | How is smart crop safe? | Policy/focal/fallback/subject review |
| Q10 | Advanced | How is format selected? | Capability/policy/quality/size |
| Q11 | Advanced | How are workers isolated? | Sandbox/tenant/resource/container |
| Q12 | Advanced | How is retry idempotent? | Source/config/transform ID/checksum |
| Q13 | Advanced | How is purge scoped? | Version/preset/url/token/audit |
| Q14 | Advanced | How is cost controlled? | Preset bounds/cache/lifecycle/quality |
| Q15 | Advanced | Which consistency differs? | Source/rights strong; derivative/cache eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Images/upload/transform/regions |
| Architecture/data flow | 15 | Upload/worker/cache/origin |
| Safe decode/security/privacy | 20 | Sandbox/MIME/EXIF/GPS |
| Transform/cache/CDN | 25 | Presets/formats/crop/CDN |
| Worker/reliability | 15 | Queue/lease/retry/replay |
| Cost/observability/lifecycle | 15 | Variant/cost/metrics/alerts |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
