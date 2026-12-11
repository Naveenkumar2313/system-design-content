# CS-068 — Video Streaming Platform Simulation Specification

## Goal

Demonstrate ingest/transcode/packaging, catalog/licensing, entitlement/DRM, CDN/ABR, recommendation/watch history, billing/download, and regional failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_viewers | Concurrent viewers | Slider | 30000000 | 100 | 100000000 |
| average_bitrate_mbps | Average Mbps | Slider | 5 | 0.5 | 100 |
| catalog_titles | Catalog titles | Slider | 100000 | 100 | 10000000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.99 | 0 | 1 |
| region_count | Regions | Slider | 50 | 1 | 100 |
| playback_starts_per_second | Playback starts/s | Slider | 500000 | 1 | 10000000 |
| transcoding_titles_per_day | Transcode titles/day | Slider | 1000 | 1 | 100000 |
| drm_failure_probability | DRM failure probability | Slider | 0 | 0 | 1 |
| watch_events_per_second | Watch events/s | Slider | 1000000 | 1 | 100000000 |

## Required scenarios

1. Ingest/transcode/package title.
2. Add subtitles and alternate audio.
3. Publish region/license window.
4. HLS/DASH/CDN/ABR playback.
5. Entitlement/subscription/profile failure.
6. Concurrent stream limit.
7. DRM license failure/retry.
8. Hot release/CDN prewarm.
9. Origin/CDN miss/failover.
10. Continue watching/history sync.
11. Recommendation outage.
12. Download/license expiry/revoke.
13. Region/licensing takedown.
14. Billing renewal failure.
15. Regional service outage.

## Output metrics

- Ingest/transcode/packaging success.
- Catalog/index/license freshness.
- Playback startup/rebuffer/seek/quality.
- CDN hit/miss/origin/latency.
- Entitlement/DRM/license success.
- Concurrent session count/revocation.
- Watch-progress lag/duplicates.
- Recommendation fallback/filter count.
- Download/license expiry/revoke.
- Billing renewal success.
