# CS-080 — Image Processing Pipeline Simulation Specification

## Goal

Demonstrate upload/validation, safe decode, transforms, format optimization, CDN cache, on-demand origin, worker scale, replay, redaction, and purge.

## Controls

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

## Required scenarios

1. Resumable upload/checksum.
2. Decoder bomb/quarantine.
3. SVG script/MIME reject.
4. EXIF/GPS/ICC policy.
5. Resize/crop/format/quality.
6. Preprocessed/on-demand delivery.
7. CDN cache stampede.
8. Origin shield/coalesce.
9. Worker crash/retry/replay.
10. Preset/asset cache mismatch.
11. Purge stale derivative.
12. Regional failover/quota.

## Output metrics

- Upload/ingest/validation/quarantine.
- Decode dimensions/pixels/memory.
- Transform/preset/worker/latency.
- Cache hit/miss/stampede/purge.
- Origin egress/resize throughput.
- EXIF/GPS/redaction.
- Derivative checksum/storage.
