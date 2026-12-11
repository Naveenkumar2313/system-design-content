# CS-071 — Video Transcoding Pipeline Simulation Specification

## Goal

Demonstrate probe/DAG scheduling, split/merge, codec ladders, audio/caption/thumbnail, packaging, QC, retry/replay, cost, and regional failover.

## Controls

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

## Required scenarios

1. Probe valid and corrupt masters.
2. Expand ladder policy into DAG.
3. Split/encode/merge long video.
4. Generate HLS/DASH manifests.
5. Encode audio tracks and captions.
6. Extract thumbnails/sprites.
7. GPU OOM/CPU fallback.
8. Worker lease loss/retry.
9. Frame/audio/duration QC failure.
10. Reuse exact source/config cache.
11. Replay only failed stages.
12. Region failover/storage outage.

## Output metrics

- Probe/encoding/packaging/QC success.
- Queue age/depth/attempt/DLQ.
- Worker CPU/GPU/frame throughput.
- Chunk count/discontinuity/merge duration.
- Manifest/segment/checksum.
- Storage bytes/read/write/lifecycle.
- Replay artifact reuse.
