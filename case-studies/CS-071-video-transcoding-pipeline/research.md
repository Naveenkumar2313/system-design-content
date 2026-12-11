# CS-071 — Design Video Transcoding Pipeline

> **Content status:** Educational reference design. This case proposes a large-scale media processing pipeline and does not claim to describe YouTube, Netflix, Meta, TikTok, or another provider's private infrastructure.
>
> **Source alignment:** The catalogue identifies this as Case 71 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-071 |
| System name | Global video transcoding and packaging pipeline |
| Real-world reference | YouTube, Netflix, Instagram, TikTok are illustrative comparisons |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 71 |
| Difficulty | Intermediate |
| Short description | A fault-tolerant media pipeline that validates masters, schedules distributed transcoding, produces codec/resolution/bitrate ladders, subtitles/thumbnails/previews, packages HLS/DASH, verifies quality, and publishes immutable artifacts. |
| Primary users | Upload systems, media operators, catalog/CDN, support |
| Key concepts | Transcode DAG, ABR ladder, GPU/CPU, codec, segmentation, packaging, checkpoint, retry, quality validation |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

- The source master already exists in private object storage.
- Processing creates validated renditions, thumbnails, sprites, captions, audio variants, manifests, and encrypted/package assets where needed.
- The pipeline can split long assets into chunks and merge/validate outputs.
- Playback delivery and upload transport are downstream boundaries.
- All values are illustrative and not provider benchmarks.

---

## 01 — Story

Upload completes and a media job receives source object, title/configuration, output region, codec policy, subtitles, audio tracks, DRM policy, and desired publish deadline. An orchestrator verifies source metadata and derives a processing DAG.

The DAG may start cheap probes, damage scanning, loudness analysis, scene detection, thumbnail extraction, and source normalization. It then schedules several encode branches in priority/region partitions. Workers transcode across resolutions and bitrates, using GPU/CPU/SIMD and bounded resource profiles.

For long assets, distributed split/merge may process temporal chunks. Workers write immutable intermediate and final artifacts to object storage. Segmenters package outputs into HLS/DASH manifests and optional DRM. Automated quality jobs compare duration, bitrate, resolution, frame rate, audio, captions, black frames, freeze, and visual similarity.

Only completed, verified outputs enter a publish manifest. Catalog/CDN/downstream services consume a durable publish event. Failures are retried at stage granularity, unresolved jobs enter DLQ/review, and completed checkpoints are reused.

### Actors

1. **Source/upload system:** Master/object/configuration.
2. **Orchestrator:** DAG, priorities, leases, checkpoint, retry.
3. **Probe/analyze:** Codec/container/duration/quality/audio.
4. **Media workers:** Encode/decode/audio/video transform.
5. **Chunk/split workers:** Temporal segments for distributed processing.
6. **Packaging:** HLS/DASH, subtitles, audio, encryption.
7. **QC:** Automated visual/audio/format/duration tests.
8. **Object storage:** Inputs, intermediate artifacts, output.
9. **Catalog/CDN:** Publish manifest and prime.
10. **Operations:** Replay/DLQ/capacity/alerts.

### Core journey

1. Receive source/master and policy.
2. Probe and validate.
3. Create rendition DAG.
4. Partition/split long media.
5. Encode/audio/thumbnail branches.
6. Write immutable outputs/checkpoints.
7. Package/segment/DRM where required.
8. Run QC and compare expected invariants.
9. Publish complete manifest.
10. Retry/replay failed stages and clean intermediates.

### Problem boundaries

This case covers media probing, DAG scheduling, distributed transcoding, ladder generation, segment/manifest packaging, QC, retry, replay, regional capacity, and cost. It does not cover live ingest or end-user playback internals.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Validate master/container/codec/duration/tracks | Must |
| FR-02 | Generate configurable resolution/bitrate/codec ladder | Must |
| FR-03 | Transcode H.264/H.265/AV1/VP9-style outputs | Must |
| FR-04 | Preserve/transform audio tracks and loudness | Must |
| FR-05 | Extract thumbnails/sprites/previews/chapter images | Must |
| FR-06 | Burn or sidecar subtitles/captions | Must |
| FR-07 | Split long files and merge deterministic segments | Must |
| FR-08 | Package HLS/DASH/MP4/other delivery formats | Must |
| FR-09 | Apply content encryption/DRM packaging policy | Should |
| FR-10 | Perform automated visual/audio/format QC | Must |
| FR-11 | Retry/checkpoint/replay/delete intermediates | Must |
| FR-12 | Publish complete immutable manifest | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Processing success | 99.9% media job target |
| NFR-02 | Throughput | millions source minutes/day |
| NFR-03 | Latency | priority short video minutes; VOD hours |
| NFR-04 | Durability | source and output survive worker loss |
| NFR-05 | Determinism | same policy/artifact/config reproducible |
| NFR-06 | Isolation | sandbox media parsers and tenant resources |
| NFR-07 | Quality | invariant and perceptual QC thresholds |
| NFR-08 | Cost | GPU/CPU/storage lifecycle optimized |
| NFR-09 | Security | private objects, signed access, encrypted content |
| NFR-10 | Observability | stage, worker, frame, queue, cost |

### Out of scope

Named-provider codec internals, live transcoding, editor effects, and playback client behavior.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Source minutes/day | 100 million |
| Peak concurrent jobs | 500,000 |
| Average source duration | 10 minutes |
| Renditions/video | 20 |
| Worker GPU utilization | 70% target |
| Chunk duration | 30 seconds |
| Replication | 2–3 regions for outputs |

### Back-of-envelope calculations

- 100 million source minutes/day ≈ 69,444 source minutes/minute average.
- Peak 10× ≈694,444 source-minutes/minute aggregate.
- 20 renditions × 100 million source minutes = 2 billion processed minute-jobs before reuse/pruning.
- 30-second chunks create 20 chunks per 10-minute source.
- 100 million × 20 = 2 billion encode artifacts/chunks/jobs depending on chunk strategy.
- Queue priority and autoscaling must distinguish interactive short video from archival masters.

### Capacity implications

CPU probe/analyze pools handle low-cost work. GPU/CPU encode pools are partitioned by codec and resolution. Split jobs need transfer bandwidth and shared object reads. Output storage and egress dominate for dense ladders.

---

## 04 — Naive Architecture

A worker downloads a source, runs one command, uploads every output, and reports success. A database stores job status.

**Problems**

- One failure restarts full source.
- Worker disk and memory bottleneck.
- No ladder/QC/DRM/caption.
- Queue head of line and no priority.
- No replica/region/checkpoint.
- Worker crash loses intermediate artifacts.

### Naive architecture diagram

See `architecture.png`.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Worker crash | lost work | lease/checkpoint/object artifacts |
| Long source | one task failure | split/chunk/merge |
| Codec parser exploit | worker compromise | sandbox/quarantine |
| GPU memory fail | encode crash | safe ladder/profile retry |
| Queue overload | deadline miss | partition/priority/autoscale |
| Output drift | broken playback | manifest/QC invariants |
| Frame drop | quality loss | frame/timestamp validation |
| Audio desync | poor experience | duration/audio offset QC |
| HDR/SDR conversion | wrong quality | display metadata/policy |
| Duplicate transcode | cost | cache by config/source hash |
| Partial publish | broken asset | complete manifest gate |
| Storage leak | cost | lifecycle/checkpoint cleanup |

---

## 06 — Architecture Evolution

### V1 — Single worker

Probe/encode/upload in one process.

### V2 — Queue and workers

Separate jobs, retries, object storage, status database.

### V3 — Rendition ladder DAG

Independent resolution/codec/audio branches and packaging.

### V4 — Split/merge

Chunk long assets; parallel encode and deterministic merge.

### V5 — QC and publish manifest

Automated quality gate and complete artifact manifest.

### V6 — Region/codec/cost optimization

Regional queues, spot/preemptible pools, caching, codec-aware scheduling.

### Proposed architecture

1. Orchestrator receives source/config and probes master.
2. Source hash/config generate deterministic DAG or cache lookup.
3. Cheap stages run on CPU; encode stages run GPU/CPU pools.
4. Long sources split and use independent chunk jobs.
5. Workers write immutable artifacts and stage checkpoints.
6. Audio/caption/thumbnail branches complete independently.
7. Packager/segmenter creates HLS/DASH manifests.
8. QC validates duration/tracks/frames/audio/format.
9. Publish manifest becomes atomic after all gates pass.
10. DLQ/replay/cleanup manage failure and lifecycle.

See `architecture-evolved.png`.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Scheduler/control/API distribution |
| TBD | Media Job API | Job create/status/config/replay |
| TBD | Orchestrator | DAG/scheduling/checkpoints/leases |
| TBD | Job Queue | Priority/region/codec partition |
| TBD | Probe/Analyzer | Container/codec/duration/audio metadata |
| TBD | Split Worker | Chunk planning/time ranges |
| TBD | Encode Worker | Resolution/codec/bitrate |
| TBD | Audio Worker | Transcode/loudness/remux |
| TBD | Thumbnail/Sprite | Scene/cut/preview assets |
| TBD | Caption Worker | Extract/convert/burn/sidecar |
| TBD | Packager | HLS/DASH/segments/manifests |
| TBD | QC | Visual/audio/format/duration |
| TBD | Object Storage | Source/intermediate/output |
| TBD | Job Ledger/DLQ | State/output/retry/replay |
| TBD | Catalog Publish | Manifest/outbox/CDN priming |

### Rendition ladder example

| Profile | Resolution | Video bitrate | Codec | Audio |
|---|---:|---:|---|---|
| ultra | 3840×2160 | 14–16 Mbps | HEVC/AV1/H.264 | 192 kbps |
| high | 1920×1080 | 5–8 Mbps | HEVC/AV1/H.264 | 128–192 kbps |
| medium | 1280×720 | 2.5–4 Mbps | H.264/HEVC/AV1 | 128 kbps |
| standard | 854×480 | 800–1200 kbps | H.264 | 96 kbps |
| low | 426×240 | 300–500 kbps | H.264 | 64 kbps |
| audio | source-mapped | n/a | AAC/Opus | track-preserving |

The exact ladder, codec, and quality modes are policy/configuration rather than universal standards.

### Illustrative job configuration

```json
{
  "jobId": "job-123",
  "source": "object://private/master.mp4",
  "ladder": "long-form-v2",
  "codecs": ["h264", "hevc", "av1"],
  "audio": ["aac-128", "opus-96"],
  "captions": ["webvtt", "imsc"],
  "segments": {"durationSeconds": 6},
  "delivery": ["hls", "dash"],
  "quality": {"frameDrop": true, "audioOffsetMaxMs": 80},
  "priority": "premium-launch",
  "region": "us-east"
}
```

### Illustrative data model

**media_jobs**

| Field | Type | Purpose |
|---|---|---|
| job_id | UUID | Root job |
| source_key | opaque | Immutable master |
| policy/version | ID | Ladder/config |
| state | enum | Queued/running/succeeded/failed/DLQ |
| priority | enum | Queue policy |
| region | region | Residency/routing |
| deadline | timestamp/null | Processing target |

**stage_jobs**

| Field | Type | Purpose |
|---|---|---|
| stage_id | UUID | DAG node |
| job_id | ID | Root |
| stage | enum | Probe/encode/package/qc |
| lease_owner | opaque/null | Worker |
| attempt | integer | Retry |
| checkpoint | JSON | Stage state |
| output_key | opaque/null | Artifact |

**artifacts**

| Field | Type | Purpose |
|---|---|---|
| artifact_id | UUID | Immutable output |
| job_id | ID | Owner |
| profile | ID | Rendition |
| codec/resolution/bitrate | fields | Manifest |
| duration_ms | integer | QC |
| checksum | hex | Integrity |

---

## 08 — Data Flow

### Job creation

1. Media API validates source/config/version/account.
2. Probe source key and extract metadata.
3. Orchestrator expands policy into a DAG.
4. Queue partitions stages by region/priority/resource.
5. Cache lookup reuses source/config identical outputs.

### Encoding

1. Worker claims stage lease and downloads/streams source.
2. Worker applies profile and writes chunk/artifact.
3. Worker verifies checksum and duration.
4. Job ledger checkpoints output and closes lease.
5. Downstream stage becomes eligible.

### Split and merge

1. Splitter creates time ranges avoiding edit/audio discontinuity.
2. Encode jobs process ranges independently.
3. Packager/merge combines segments in timeline order.
4. QC validates total duration, keyframe boundaries, and continuity.

### Packaging and publish

1. Segmenter creates HLS/DASH audio/video/segments.
2. Caption/subtitle and thumbnail branches attach.
3. QC verifies manifest references and media invariants.
4. Publish manifest records artifact IDs/checksums.
5. Catalog/CDN/downstream consume outbox.

### Failure and replay

1. Lease timeout or worker failure leaves stage running/retryable.
2. Retry creates a new worker using checkpoint/config.
3. Stage attempts are bounded.
4. Permanent failure enters DLQ and operator evidence.
5. Replay starts only required downstream stages.

See `data-flow.md`.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Worker crash | lease timeout | retry/checkpoint |
| GPU OOM | exit/resource event | smaller profile/CPU fallback |
| Corrupt master | probe/decode fail | quarantine/reject |
| Object read fail | checksum/timeout | retry origin |
| Split discontinuity | timestamp/frame QC | adjust overlap/keyframe |
| Audio desync | offset QC | reprofile/remix |
| Missing artifact | manifest check | rebuild stage |
| Packaging fail | manifest invalid | retry packager |
| QC false failure | evidence threshold | human review/release policy |
| Queue overload | age/depth | autoscale/priority/throttle |
| Region outage | health/queue | replay region/origin |
| Partial publish | manifest gate | block catalog/CDN |
| Storage cleanup too early | artifact dependency | lifecycle reference gate |

---

## 10 — Scaling

### Worker pools

Separate probe/cheap CPU/transcode/GPU/audio/packaging/QC pools. Codec/resolution pools reduce binary and resource mixing. Priority queues distinguish launch and normal jobs.

### Parallelism

Independent renditions run concurrently. Split long media creates temporal chunks while preserving resource bounds. Merge/packaging waits for all required branches.

### Caching

Cache probe metadata and exact source/config artifact manifests. Chunk-level cache helps retries. Avoid cache reuse across rights/security/config-policy versions.

### Storage

Intermediate objects use lifecycle TTL and reference counts. Final outputs use immutable keys. Regional replicas and origin shielding protect publish.

### Cost optimization

Use adaptive ladder decisions, spot/preemptible capacity with checkpointing, codec/quality-aware routing, CRF/ABR policies, dedup, and artifact reuse.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| GPU | throughput | cost/vendor/codec |
| CPU | compatibility | slower/cost |
| Dense ladder | quality/device | storage/transcode |
| AV1/HEVC | bandwidth | encode/compatibility |
| H.264 | compatibility | bandwidth/storage |
| Split/merge | parallel latency | discontinuity complexity |
| Long chunks | continuity | less parallel |
| Strict QC | quality/safety | latency/reject |
| Spot workers | cost | interruption |
| Deep ladder caching | reuse | cache/retention |

---

## 12 — Cost

### Cost drivers

- Source reads and intermediate writes.
- GPU/CPU encode minutes.
- Storage and replication.
- Audio/caption/thumbnail/packaging.
- QC and frame analysis.
- Network cross-region transfer.
- Queue/ledger/CDN priming.

### Estimation worksheet

Let `M` = source minutes/day, `R` = renditions, `C` = average complexity factor, `V` = output size, `H` = retention replicas.

- Encode work ≈ `M × R × C`.
- Output storage/day ≈ `M × average_output_bitrate × R × seconds × H`.
- GPU/CPU cost ≈ encode_minutes × rate × priority mix.
- Chunk/network cost ≈ split/reread/merge bytes.
- Cross-region cost = replicas × transfer × region.

Use provider GPU, storage, transfer, and queue pricing.

---

## 13 — Security

- Run media parsers in isolated/sandboxed workers.
- Restrict source/output bucket access to signed/least-privilege identities.
- Encrypt source/intermediate/output and rotate keys.
- Sign artifact manifests and preserve checksums.
- Pin worker/container/codec libraries and patch vulnerabilities.
- Prevent source/config version tampering.
- Apply quota/size duration/frame limits.
- Audit config, replay, publish, and operator actions.
- Quarantine malformed or security-sensitive media.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Job | age/depth/attempt/success/failed/DLQ |
| Probe | duration/format/tracks/error |
| Encode | frame/s, CPU/GPU, OOM, bitrate |
| Split/merge | chunks, overlap, continuity |
| Audio | loudness, drift, language, missing |
| Package | manifest/segment/checksum |
| QC | frame/audio/duration/false reject |
| Storage | bytes, reads, replicas, lifecycle |
| Cost | source minute, rendition, GPU, region |

Propagate job/stage/artifact/source/config IDs. Redact source PII and signed credentials. Alert on queue age, worker crash, GPU OOM, codec false fail, QC drift, missing segment, publish gate, storage leak, and regional capacity.

---

## 15 — Simulation

### Learning objective

Demonstrate probe/DAG, split/merge, ladder encoding, audio/caption/thumbnail, packaging, QC, retry/replay, cost, and region failover.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| source_minutes_per_day | Source minutes/day | Slider | 100000000 | 1000 | 1000000000 |
| concurrent_jobs | Concurrent jobs | Slider | 500000 | 1 | 5000000 |
| renditions_per_video | Renditions/video | Slider | 20 | 1 | 100 |
| chunk_seconds | Chunk seconds | Slider | 30 | 2 | 600 |
| gpu_utilization_target | GPU utilization | Slider | 0.7 | 0 | 1 |
| worker_failure_probability | Worker failure | Slider | 0.001 | 0 | 1 |
| qc_rejection_probability | QC rejection | Slider | 0.002 | 0 | 1 |
| region_count | Regions | Slider | 10 | 1 | 100 |

### Required scenarios

1. Probe a valid and corrupt master.
2. Expand ladder policy into DAG.
3. Split/encode/merge long video.
4. Generate HLS/DASH manifests.
5. Encode audio tracks/captions.
6. Extract thumbnails/sprites.
7. GPU OOM/CPU fallback.
8. Worker lease loss/retry.
9. Frame/audio/duration QC failure.
10. Reuse exact source/config cache.
11. Replay only failed stages.
12. Regional replay/storage outage.

### Acceptance checks

- No partial publish.
- Split/merge duration matches source.
- Rendered manifest references existing checksums.
- Retries reuse checkpoint/artifacts.
- Worker loss does not duplicate published state.
- Values are estimates.

See `simulation-spec.md`.

---

## 16 — Design Challenge

Design a pipeline processing 100 million source minutes/day with 20 renditions, chunked 30-second jobs, QC, 500,000 concurrent jobs, and 10 regions.

**Learner deliverables**

1. Requirements/capacity.
2. Probe/DAG/ladder.
3. Worker pool/scheduling.
4. Split/merge.
5. HLS/DASH packaging.
6. QC/policy.
7. Checkpoint/retry/DLQ/replay.
8. Cost/cache/storage.
9. Security/region.
10. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | What is a rendition? | One resolution/codec/bitrate output |
| Q02 | Beginner | Why segment video? | Cacheable ABR startup/seek delivery |
| Q03 | Intermediate | How do you scale long VOD? | Split temporal chunks and merge |
| Q04 | Intermediate | GPU vs CPU? | GPU throughput; CPU compatibility/reliability |
| Q05 | Intermediate | How are retries safe? | Immutable artifacts, lease, idempotency |
| Q06 | Intermediate | What does QC check? | Duration/frame/audio/format/manifests |
| Q07 | Advanced | How is a DAG partitioned? | Queue/region/resource/policy stage dependencies |
| Q08 | Advanced | How do codecs differ? | Compression compatibility/license/power/quality |
| Q09 | Advanced | How is HDR handled? | Preserve/display metadata/tonemap policy |
| Q10 | Advanced | How do you control cost? | Adaptive ladders/spot/checkpoint/cache/lifecycle |
| Q11 | Advanced | How do you prevent partial publish? | Complete manifest gate/outbox |
| Q12 | Advanced | How are interrupted chunks handled? | Reclaim lease/write/checkpoint/reuse |
| Q13 | Advanced | How is replay limited? | Stage ledger replays failed downstream only |
| Q14 | Advanced | How are media parsers secured? | Sandbox/container/resource/patch/quarantine |
| Q15 | Advanced | Which consistency differs? | Job ledger strong; catalog/analytics eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Source/jobs/renditions/region |
| Architecture/data flow | 15 | Probe/DAG/split/encode/package |
| Codec/quality | 20 | Ladder/audio/HDR/QC |
| Reliability/replay | 20 | Lease/checkpoint/DLQ/merge |
| Security/cost | 15 | Sandbox/private/artifact/cache |
| Packaging/publish | 10 | HLS/DASH/checksum/outbox |
| Observability | 10 | Metrics/traces/cost/alerts |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
