# CS-078 — Music Streaming Platform Simulation Specification

## Goal

Demonstrate artist ingest, catalog/rights, playback/CDN/offline, queue/device sync, playlist/search/recommendation, ads/listening analytics, and failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| registered_users | Registered users | Slider | 1000000000 | 10000 | 5000000000 |
| concurrent_streams | Concurrent streams | Slider | 100000000 | 100 | 1000000000 |
| catalog_tracks | Catalog tracks | Slider | 100000000 | 10000 | 1000000000 |
| listening_events_per_second | Listening events/s | Slider | 10000000 | 1 | 100000000 |
| search_rps | Search RPS | Slider | 500000 | 1 | 50000000 |
| audio_bitrate_kbps | Audio kbps | Slider | 160 | 32 | 3200 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.98 | 0 | 1 |
| region_count | Regions | Slider | 50 | 1 | 100 |

## Required scenarios

1. Artist upload/process/publish.
2. Search/rights/region filter.
3. Play/seek/shuffle/repeat/queue.
4. Cross-device state conflict.
5. Offline download/renew/revoke.
6. CDN edge/origin failure.
7. Popular track cache spike.
8. Playlist collaborative conflict.
9. Recommendation/ranker fallback.
10. Free tier ad provider fail.
11. Listening event duplicate/lag.
12. Region catalog/rights takedown.

## Output metrics

- Artist ingest/process/publish.
- Catalog/search/rights region.
- Playback startup/rebuffer/quality.
- CDN hit/miss/origin/egress.
- Queue conflict/sequence.
- Offline lease/download/revoke.
- Listening duplicate/lag.
- Ad fill/recommendation fallback.
