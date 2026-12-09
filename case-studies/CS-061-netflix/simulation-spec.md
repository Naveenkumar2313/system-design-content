# CS-061 — Netflix-like Simulation Specification

## Goal

Demonstrate ingest/transcode, HLS/DASH, CDN, ABR, entitlement/DRM, recommendation, watch history, and region failure.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_viewers | Concurrent viewers | Slider | 20000000 | 100 | 100000000 |
| average_bitrate_mbps | Average Mbps | Slider | 5 | 0.5 | 100 |
| cdn_hit_ratio | CDN hit | Slider | 0.99 | 0 | 1 |
| transcoding_titles_per_day | Titles/day | Slider | 100 | 1 | 100000 |
| region_count | Regions | Slider | 10 | 1 | 100 |
| drm_failure_probability | DRM failure | Slider | 0 | 0 | 1 |

## Required scenarios

1. Ingest/transcode/publish.
2. HLS/DASH/CDN/ABR playback.
3. Region/license entitlement.
4. Segment/origin miss.
5. DRM failure.
6. Peak release traffic.
7. Watch history sync.
8. Recommendation outage.
9. Region/CDN failover.
10. Offline download/license.

## Acceptance checks

- Segment/manifest asset state consistent.
- Playback requires entitlement/license.
- CDN origin miss/failure modeled.
- Watch progress is idempotent.
- Values are estimates.
