# CS-062 — YouTube-like Simulation Specification

## Goal

Demonstrate upload/transcode, HLS/DASH/CDN, ABR, search/recommend, live/Shorts, watch history, rights/moderation, and failure.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_viewers | Concurrent viewers | Slider | 100000000 | 100 | 1000000000 |
| average_bitrate_mbps | Average Mbps | Slider | 5 | 0.5 | 100 |
| uploads_per_day | Uploads/day | Slider | 500000 | 1 | 10000000 |
| source_mib | Source MiB | Slider | 500 | 1 | 100000 |
| cdn_hit_ratio | CDN hit | Slider | 0.99 | 0 | 1 |
| live_share | Live share | Slider | 0.05 | 0 | 1 |

## Required scenarios

1. Upload/transcode/publish.
2. HLS/DASH/CDN/ABR.
3. Search/recommend/watch.
4. Region/license.
5. Segment/CDN miss.
6. DRM failure.
7. Peak release.
8. Watch history sync.
9. Live/replay.
10. Shorts ranking.
11. Moderation/rights.
12. Transcode backlog.

## Acceptance checks

- Upload completion triggers transcode.
- Playback requires entitlement/license.
- CDN segment miss/failure modeled.
- Watch progress idempotent.
- Live and Shorts use separate workflows.
