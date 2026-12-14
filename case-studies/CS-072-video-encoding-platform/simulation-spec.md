# CS-072 — Video Encoding Platform Simulation Specification

## Goal

Demonstrate codec/profile selection, rate control, HDR/audio handling, chunk/parallel encoding, GPU/CPU fallback, quality gates, caching, replay, and cost.

## Controls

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

## Required scenarios

1. Probe source metadata/color/frame/audio/scene.
2. Select H.264/HEVC/AV1/VP9 policy.
3. Compare CBR/capped-VBR/CRF behavior.
4. Split/merge chunked source.
5. Trigger GPU OOM and CPU fallback.
6. Preserve/tonemap HDR.
7. Detect audio drift/frame drops.
8. Validate GOP/keyframe/segment alignment.
9. Cache exact source/profile/library result.
10. Reject cache mismatch by policy version.
11. Replay failed profile/task only.
12. Apply regional hardware failover.

## Output metrics

- Jobs/tasks/profile throughput.
- CPU/GPU FPS and utilization.
- Target/average/peak bitrate.
- Duration/frame count/PTS/audio offset.
- Objective/perceptual QC.
- Chunk merge and manifest validity.
- Cache hit/miss and work avoided.
- Storage/compute/cost and DLQ.
