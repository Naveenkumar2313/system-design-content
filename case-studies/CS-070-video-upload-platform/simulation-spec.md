# CS-070 — Video Upload Platform Simulation Specification

## Goal

Demonstrate resumable multipart upload, integrity, validation/dedup, processing DAG, moderation, publish, replay, lifecycle cleanup, and regional failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| uploads_per_day | Uploads/day | Slider | 100000000 | 1000 | 1000000000 |
| concurrent_uploads | Concurrent uploads | Slider | 10000000 | 100 | 100000000 |
| average_source_mib | Source MiB | Slider | 50 | 1 | 100000 |
| chunk_mib | Chunk MiB | Slider | 8 | 1 | 64 |
| processing_jobs_per_upload | Jobs/upload | Slider | 20 | 1 | 100 |
| duplicate_ratio | Duplicate ratio | Slider | 0.1 | 0 | 1 |
| moderation_hold_ratio | Moderation hold ratio | Slider | 0.01 | 0 | 1 |
| transcode_failure_probability | Transcode failure | Slider | 0.001 | 0 | 1 |

## Required scenarios

1. Create/resume/complete multipart upload.
2. Reupload missing or corrupt chunk.
3. Reject wrong size/checksum.
4. Detect exact/perceptual duplicate.
5. Reject corrupted/unsupported media.
6. Fail transcode stage and replay.
7. Publish complete approved output.
8. Hold/reject moderation or rights.
9. Catalog/outbox/CDN publish failure.
10. Aborted upload cleanup.
11. Region failover/replay.
12. Queue hot spot/throttle.

## Output metrics

- Session create/resume/complete/abort.
- Chunk success/retry/checksum mismatch.
- Source byte volume and storage.
- Validation/dedup result.
- Queue age/attempt/checkpoint/DLQ.
- Transcode/artifact success and duration.
- Moderation hold/rejection.
- Catalog/outbox/CDN publish lag.
- Replay reuse and storage cleanup.
