# CS-072 — Design Video Encoding Platform

> **Content status:** Educational reference design. This case proposes a global video encoding platform and does not claim to describe the private infrastructure of YouTube, Netflix, Meta, TikTok, or another named provider.
>
> **Source alignment:** The catalogue identifies this as Case 72 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-072 |
| System name | Global video encoding platform |
| Real-world reference | YouTube, Netflix, Instagram, TikTok are illustrative comparisons |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 72 |
| Difficulty | Intermediate |
| Short description | A codec-aware encoding platform that converts source masters into optimized, compressed device-compatible outputs using encoding profiles, bitrate control, quality optimization, GPU/CPU scheduling, parallel passes, and deterministic artifact generation. |
| Primary users | Upload/transcode orchestration, media operators, catalog/CDN, support |
| Key concepts | Codec selection, profile/level, CRF/CBR/VBR, GOP, B-frames, HDR/SDR, parallel encoding, perceptual quality, ABR ladder |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Upload and segment packaging are upstream/downstream boundaries; this case focuses on compression and encoding decisions.
- Transcoding is broader orchestration; encoding is the codec-level stage that turns decoded or source frames into compressed outputs.
- Encoding profiles cover resolution, frame rate, bitrate, codec, preset, two-pass mode, B-frame/GOP policy, HDR metadata, audio, and quality targets.
- All values are illustrative and not provider benchmarks.

### Boundary from adjacent cases

| Case | Boundary |
|---|---|
| CS-070 Upload Platform | Receives source object and processing request |
| CS-071 Transcoding Pipeline | Orchestrates probe, DAG, packaging, QC, and publish |
| CS-072 Encoding Platform | Chooses codec/profile/parameters and produces encoded representations |

---

## 01 — Story

An encoder request arrives with source object, target profile, codec, resolution, frame-rate policy, output format, HDR/SDR metadata, audio policy, priority, and deadline. The encoding controller probes source dimensions, frame rate, color range, HDR metadata, audio tracks, scene complexity, and duration.

An encoding policy engine chooses a preset, codec, quality mode, GOP/B-frame policy, bitrate, two-pass or look-ahead settings, scaling/filter policy, and hardware target. A scheduler partitions source into temporal chunks or independent render units. GPU/CPU workers encode profiles in parallel while preserving frame and timestamp continuity.

The platform generates an immutable output and encoding report. Reports include codec parameters, bitrate curve, duration, resolution, frame count, dropped frames, audio synchronization, and quality metrics. A quality gate accepts or rejects the result. The downstream package stage creates segments/manifests, while the catalog receives an artifact reference.

### Actors

1. **Job API/client:** Submit profile/source/request/replay.
2. **Encoding policy engine:** Codec, ladder, preset, bitrate, quality.
3. **Source probe:** Metadata, color, scenes, frame rate, audio.
4. **Encoding scheduler:** Partition/worker/priority/region.
5. **CPU/GPU encoder:** Decode/filter/encode/statistics.
6. **Quality evaluator:** PSNR/SSIM/VMAF-style metrics and invariants.
7. **Artifact storage:** Encoded files, stats, logs, reports.
8. **Catalog/package boundary:** Manifest/downstream consume.
9. **Operations:** Capacity, failures, replay, cost.

### Core journey

1. Receive source/profile/quality target.
2. Probe source and validate policy.
3. Select codec/preset/ladder/bitrate.
4. Partition temporal or profile work.
5. Encode independent chunks/profile outputs.
6. Checkpoint encoded artifact and reports.
7. Merge/validate output continuity.
8. QC/quality gate.
9. Publish encoded artifact manifest.
10. Retry/replay stage or reuse cached result.

### Problem boundaries

This case covers source analysis, codec/profile selection, compression, parallel encoding, quality control, hardware selection, caching, retries, and cost. It does not own file upload transport or final HLS/DASH/CDN delivery.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Create encoding request from source/policy/profile | Must |
| FR-02 | Select codec/container/profile/level/bitrate | Must |
| FR-03 | CBR, VBR, capped-VBR, and CRF-style quality modes | Must |
| FR-04 | Resolution/frame-rate/scale/filter/color conversion | Must |
| FR-05 | H.264/H.265/AV1/VP9-style output | Must |
| FR-06 | HDR/SDR metadata and tonemapping policy | Must |
| FR-07 | GOP/B-frame/lookahead/keyframe control | Must |
| FR-08 | Parallel/chunk/tile/profile encoding | Must |
| FR-09 | Audio normalization and track transformation | Must |
| FR-10 | Encoding statistics and quality reports | Must |
| FR-11 | Replay/checkpoint/cache/dedup | Must |
| FR-12 | Output encryption/downstream metadata | Should |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Encoding success | 99.9% valid-worker target |
| NFR-02 | Quality | Per-profile objective thresholds |
| NFR-03 | Parallel throughput | Millions encoded minutes/day |
| NFR-04 | Determinism | Policy/config/source version reproducibility |
| NFR-05 | Continuity | No frame/time/audio gaps |
| NFR-06 | Resource isolation | CPU/GPU/memory limits |
| NFR-07 | Cost efficiency | Output size/quality/compute |
| NFR-08 | Security | Source/output least privilege and signing |
| NFR-09 | Latency | Priority short/video vs long/VOD |
| NFR-10 | Observability | FPS, size, bitrate, quality, cost |

### Out of scope

Exact proprietary codec tuning, final CDN packaging, live contribution protocols, and named-provider secret profiles.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Source minutes/day | 100 million |
| Concurrent encoding jobs | 500,000 |
| Average duration | 10 minutes |
| Profiles/source | 15 |
| GPU pool utilization | 70% |
| Chunk duration | 30 seconds |
| Quality samples | 5–20 clips/job |

### Back-of-envelope calculations

- Average source workload = `100 million / 1,440 ≈69,444` source-minutes/minute.
- 15 profiles multiplies to approximately `1.04 billion` encoded profile-minutes/day.
- 30-second chunks create 20 chunks per 10-minute source.
- 500,000 concurrent jobs × average 15 profile tasks can generate millions of worker tasks.
- At 2 Mbps average and 100 million source minutes, lower-rendition output is large even before replica storage.

### Capacity implications

Encoding policy determines output size and CPU/GPU demand. Chunking improves parallelism but can increase keyframe/re-encoding complexity. GPU pools accelerate H.264/H.265/AV1 in supported hardware; CPU pools provide compatibility and fallback.

---

## 04 — Naive Architecture

One application worker downloads the source, runs a single encode command for all desired resolutions, uploads output, and returns success.

**Problems**

- Single output or whole-file blocking.
- No profile/quality/bitrate policy.
- Worker resource memory and disk limits.
- No retry/cache/checkpoint.
- HDR/audio/frame continuity not measured.
- GPU/CPU compatibility not managed.

### Naive architecture diagram

See `architecture.png`.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Codec incompatibility | playback failure | compatibility ladder |
| Bitrate spike | ABR/CDN issue | capped-VBR/rate control |
| GOP/keyframe mismatch | seek/segment issue | profile policy/force keyframes |
| Chunk discontinuity | frozen/cut output | overlap/keyframe/merge |
| HDR metadata loss | wrong colors | pass metadata/tonemap |
| Audio drift | poor sync | PTS/audio offset QC |
| GPU OOM | encode failure | chunk/profile fallback |
| Worker crash | lost work | checkpoint/lease |
| Too-low quality | user dissatisfaction | CRF/QC threshold |
| Too-high bitrate | cost/storage | content-aware ladder |
| PSNR false confidence | perceptual issue | VMAF/sample human review |
| Two-pass inconsistency | mismatch | pass state/artifact |

---

## 06 — Architecture Evolution

### V1 — Single encode command

One worker creates one profile.

### V2 — Queue and profile workers

Separate jobs and codec-specific pools.

### V3 — Encoding ladder and parallel profiles

Resolution/bitrate/codec branches run concurrently.

### V4 — Chunked and two-pass encoding

Temporal chunks and lookahead/two-pass work improve parallelism and rate control.

### V5 — Content-aware quality optimization

Scene analysis, complexity model, per-profile bitrate, and objective/perceptual QC.

### V6 — Regional hardware-aware control

Policy selects codec/hardware/region based on demand, compatibility, cost, and availability.

### Proposed architecture

1. Request API validates source/profile/config.
2. Probe extracts format, frame, color, audio, scene, and complexity.
3. Policy engine chooses codec/profile/ladder/quality mode.
4. Scheduler partitions profile/chunk work.
5. Encoding workers use bounded CPU/GPU resources.
6. Workers write immutable outputs and encode reports.
7. Merge/continuity job combines or validates chunks.
8. Quality gate compares thresholds and invariants.
9. Artifact manifest and checksum publish downstream.
10. Cache/replay/DLQ reuse or recover stages.

See `architecture-evolved.png`.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Encoding API/control/scheduler distribution |
| TBD | Encoding API | Request/status/replay/profile |
| TBD | Policy Engine | Codec/preset/ladder/quality policy |
| TBD | Source Probe | Metadata/color/frame/audio/scene |
| TBD | Complexity Analyzer | Motion/detail/scene/bitrate estimate |
| TBD | Scheduler | Chunk/profile/worker/region priority |
| TBD | Queue | Partitioned codec/profile/priority work |
| TBD | CPU Encode Worker | General compatibility/tuning |
| TBD | GPU Encode Worker | Hardware-accelerated encoding |
| TBD | Chunk/Merge Worker | Temporal split/merge/continuity |
| TBD | Quality Evaluator | Objective/perceptual/format QC |
| TBD | Artifact Storage | Encoded file/report/stats |
| TBD | Cache/Dedup | Source/config/result reuse |
| TBD | Job Ledger/DLQ | Checkpoint/retry/replay |
| TBD | Artifact Manifest | Publish immutable output set |

### Codec and mode example

| Target | Codec | Profile | Mode | Example use |
|---|---|---|---|---|
| Compatibility | H.264 | High/Constrained baseline policy | CRF/CBR/VBR | Mobile/web/TV |
| Efficiency | HEVC | Main/Main10 | Capped VBR/CRF | 4K/HDR-supported |
| Next-generation | AV1 | Main | Perceptual/quality | Modern browsers |
| Web alternative | VP9 | Profile 0/2 | VBR/quality | Legacy web |
| Audio | AAC/Opus/E-AC-3 | Track-specific | CBR/VBR | Device/audio policy |

This table is an example policy, not a guarantee of universal device support.

### Encoding profile example

```json
{
  "profileId": "1080p-h264-v2",
  "codec": "h264",
  "width": 1920,
  "height": 1080,
  "fpsPolicy": "preserve",
  "mode": "capped-vbr",
  "targetKbps": 5000,
  "peakKbps": 6500,
  "gopSeconds": 4,
  "keyframeAlignment": "segment",
  "bFrames": 3,
  "twoPass": true,
  "lookahead": 40,
  "hdr": "preserve-or-tonemap",
  "quality": {"ssim": 0.98, "vmaf": 90}
}
```

### Illustrative data model

**encoding_jobs**

| Field | Type | Purpose |
|---|---|---|
| encoding_job_id | UUID | Root request |
| source_key | opaque | Master |
| policy_id/version | ID | Encoding policy |
| state | enum | Queued/running/succeeded/failed/DLQ |
| priority | enum | Deadline/normal |
| region/hardware | fields | Routing |
| created_at | timestamp | Lifecycle |

**encoding_tasks**

| Field | Type | Purpose |
|---|---|---|
| task_id | UUID | Chunk/profile task |
| encoding_job_id | ID | Root |
| profile_id | ID | Codec ladder |
| time_range | JSON | Chunk |
| attempt | integer | Retry |
| worker/lease | fields | Execution |
| checkpoint_key | opaque | Reusable state |

**encoding_reports**

| Field | Type | Purpose |
|---|---|---|
| task_id | ID | Task |
| codec/profile/level | fields | Output |
| avg/peak_kbps | integer | Rate control |
| duration/frame_count | fields | Continuity |
| qc_scores | JSON | Quality |
| checksum | hex | Integrity |

---

## 08 — Data Flow

### Encoding request

1. API validates source/profile/request/config.
2. Probe extracts resolution/frame/color/audio/scene.
3. Policy engine expands target ladder.
4. Complexity stage estimates work and bitrate.
5. Scheduler creates chunk/profile tasks.

### Encoding

1. Worker claims task with source/version/lease.
2. Decode/scaling/filter/encode operate in bounded resources.
3. Worker emits encoded artifact/statistics/report.
4. Checkpoint and checksum are written.
5. Merge/continuity or profile completion becomes eligible.

### Quality gate

1. QC compares dimensions, duration, frame count, timestamps, audio offsets.
2. Objective/perceptual samples compute quality.
3. Adaptive bitrate curve and peak are checked.
4. Failed policy enters hold/retry or review.
5. Passing artifact receives immutable ID and manifest.

### Artifact reuse

1. Source and profile hash form cache key.
2. Cache returns only successful compatible artifact.
3. Policy, codec library, hardware, and secret config version must match.
4. Chunk cache reduces retries.
5. Results are never reused across incompatible rights or policy.

### Failure/replay

1. Worker lease expires or task fails.
2. Retry uses checkpoint or restarts bounded chunk.
3. GPU task may fall back to compatible CPU/hardware.
4. Permanent failure goes to DLQ.
5. Replay runs failed task only and merges downstream.

See `data-flow.md`.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| GPU OOM | worker exit/resource | chunk/fallback CPU |
| Unsupported codec | worker/manifest check | compatibility profile |
| GOP/keyframe mismatch | segment/chunk QC | reencode profile |
| Audio drift | PTS offset | remux/reencode |
| Frame drop | frame count | retry/adjust filter |
| HDR metadata loss | metadata check | preserve/tonemap |
| Bitrate spike | report/validator | tighter cap/reencode |
| Quality below threshold | QC | higher preset/bitrate |
| Worker crash | lease timeout | checkpoint/retry |
| Queue overload | age depth | autoscale/priority |
| Cache wrong policy | policy hash | version key/invalidate |
| Storage partial | checksum | retry artifact |
| Output merge issue | timeline QC | reassemble/chunk |

---

## 10 — Scaling

### Hardware-aware pools

GPU pools provide accelerated codecs for supported resolutions. CPU pools provide broad compatibility and fallback. Separate queue partitions prevent one codec/profile from starving others.

### Parallel profiles

Each target profile/chunk is independent. Scheduler limits maximum tasks per source to avoid storage/throttle spikes.

### Adaptive ladder

Not every source needs the dense ladder. Scene/complexity and device usage can choose fewer profiles or content-specific bitrates within policy limits.

### Parallel passes

Two-pass VBR work may run analysis and encoding as separate stages. Chunked two-pass should preserve lookahead and scene boundaries.

### Cost and caching

Cache by source hash + policy/config/library/hardware compatibility. Lifecycle policy cleans temporary chunks. Spot/preemptible workers require checkpoint support.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| CRF | consistent quality | variable bitrate |
| CBR | predictable bandwidth | lower quality/waste |
| Capped VBR | quality/bandwidth balance | peak control complexity |
| H.264 | compatibility | bandwidth/storage |
| HEVC/AV1 | efficiency | encode/compatibility/licensing |
| GPU | throughput | hardware/codec limits |
| CPU | compatibility/control | slower/cost |
| Dense ladder | devices | storage/compute |
| Two-pass | rate control | latency/compute |
| Deep QC | quality | cost/time |

---

## 12 — Cost

### Cost drivers

- Decode/filter/encode GPU/CPU time.
- Source/intermediate/output storage.
- Two-pass/lookahead/scene analysis.
- Quality evaluation and perceptual metrics.
- Chunk/merge transfer.
- Queue/ledger/artifact cache.
- Regional replication and lifecycle.

### Estimation worksheet

Let `M` = source minutes/day, `P` = profile count, `C` = complexity factor, `I` = output MiB/minute, `R` = replica count.

- Encode work ≈ `M × P × C`.
- Output/day ≈ `M × P × I × R`.
- GPU/CPU cost ≈ encode_minutes × hardware_rate.
- Quality cost ≈ sampled minutes × QC_rate.
- Cache savings = repeated source/profile hits × work avoided.

Use provider GPU/CPU/storage pricing.

---

## 13 — Security

- Sandbox media decoders/filters/encoders.
- Use least-privilege source/output identities.
- Encrypt source/intermediate/output and use TLS.
- Sign policy and artifact manifests.
- Pin codec libraries and patch vulnerabilities.
- Limit frame dimensions, duration, bitrate, memory, and jobs.
- Separate tenant profiles and GPU memory.
- Audit policy change, replay, publish, and operator override.
- Reject malformed HDR/color/codec metadata.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Jobs | queue age, attempt, success, failure, DLQ |
| Worker | CPU/GPU, memory, FPS, utilization |
| Source | duration, resolution, color, frame, audio |
| Encode | target/average/peak bitrate, size, codec |
| Quality | SSIM/PSNR/VMAF-like sample, reject |
| Continuity | frame/duration/PTS/audio offset |
| Cache | hit/miss, wrong policy, reuse |
| Cost | source minute, profile, GPU, storage |

Propagate encoding job/task/profile/source IDs. Redact signed credentials and private metadata. Alert on OOM, queue age, codec mismatch, quality reject, bitrate spike, frame drop, audio drift, cache wrong-policy, storage leak, and replay backlog.

---

## 15 — Simulation

### Learning objective

Demonstrate codec/profile selection, bitrate control, HDR/audio, chunk/parallel encoding, GPU/CPU fallback, cache, quality gates, and replay.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| source_minutes_per_day | Source minutes/day | Slider | 100000000 | 1000 | 1000000000 |
| concurrent_jobs | Concurrent jobs | Slider | 500000 | 1 | 5000000 |
| profiles_per_source | Profiles/source | Slider | 15 | 1 | 100 |
| chunk_seconds | Chunk seconds | Slider | 30 | 2 | 600 |
| gpu_utilization_target | GPU utilization | Slider | 0.7 | 0 | 1 |
| worker_failure_probability | Worker failure | Slider | 0.001 | 0 | 1 |
| quality_rejection_probability | Quality reject | Slider | 0.002 | 0 | 1 |
| region_count | Regions | Slider | 10 | 1 | 100 |

### Required scenarios

1. Probe source color/frame/audio/scene.
2. Select codec/profile ladder.
3. Encode H.264/HEVC/AV1/VP9 policy branches.
4. CBR/capped-VBR/CRF sample.
5. Split/merge chunked source.
6. GPU OOM/CPU fallback.
7. HDR tonemap/preserve.
8. Audio drift/frame drop.
9. Cache exact source/profile result.
10. Replay failed profile only.
11. Quality reject and reencode.
12. Regional hardware failover.

### Acceptance checks

- Profile policy and codec library are versioned.
- Output bitrate/frame/duration satisfy profile.
- Chunk merge has no timeline gap.
- Cache key cannot reuse incompatible policy.
- Quality gate prevents publish.
- Values are estimates.

See `simulation-spec.md`.

---

## 16 — Design Challenge

Design an encoding platform for 100 million source minutes/day, 500,000 concurrent jobs, 15 profiles/source, 30-second chunks, GPU/CPU pools, and 10 regions.

**Learner deliverables**

1. Requirements/capacity.
2. Probe/policy/ladder.
3. Codec/quality/rate control.
4. Parallel/chunk/split merge.
5. GPU/CPU scheduling.
6. Quality gate.
7. Cache/retry/DLQ/replay.
8. Cost/security/region.
9. Downstream manifest boundary.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | What is bitrate control? | Target/peak limits used to allocate compressed bits |
| Q02 | Beginner | CRF vs CBR? | Quality-constant versus bitrate-constant |
| Q03 | Intermediate | Why chunk encoding? | Parallelism and bounded failure |
| Q04 | Intermediate | GOP and keyframes? | Inter-frame structure and seek/segment alignment |
| Q05 | Intermediate | GPU vs CPU? | Throughput versus compatibility/control |
| Q06 | Intermediate | How is HDR handled? | Preserve metadata or tonemap by policy |
| Q07 | Advanced | How does VBR quality vary? | Complex scenes consume more bits |
| Q08 | Advanced | How is AV1 compared to H.264? | Compression efficiency vs encode cost/compatibility |
| Q09 | Advanced | How does quality QC avoid false confidence? | Combine objective/perceptual/synthetic checks |
| Q10 | Advanced | How is parallel chunk merge safe? | Keyframe/PTS/audio/time continuity |
| Q11 | Advanced | How is cache correctness guaranteed? | Versioned source/profile/library/hardware key |
| Q12 | Advanced | How do two-pass outputs improve VBR? | First pass estimates complexity/rate |
| Q13 | Advanced | How is GPU failure handled? | Retry, chunk, compatible CPU fallback |
| Q14 | Advanced | How is cost controlled? | Adaptive ladder/complexity/spot/cache/lifecycle |
| Q15 | Advanced | Which state is durable? | Task/source/profile/output/report/checkpoint |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Source/profiles/jobs/region |
| Architecture/data flow | 15 | Probe/policy/encode/quality |
| Codec/rate/quality | 25 | Codec/GOP/CBR/VBR/CRF/HDR |
| Parallel/reliability | 20 | Chunk/GPU/CPU/retry/cache |
| Cost/security | 15 | Pools/cache/private/audit |
| Packaging boundary/observability | 15 | Manifest/reports/alerts |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
