# CS-077 — Podcast Platform Simulation Specification

## Goal

Demonstrate native/RSS publishing, audio processing, catalog/search, playback/download, progress sync, subscriptions/notifications, premium/ads, and failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| active_shows | Active shows | Slider | 5000000 | 100 | 100000000 |
| episodes | Episodes | Slider | 500000000 | 1000 | 10000000000 |
| rss_feeds_polled | RSS feeds polled/day | Slider | 5000000 | 1 | 100000000 |
| episodes_per_day | Episodes/day | Slider | 2000000 | 1 | 100000000 |
| peak_streams_per_second | Peak streams/s | Slider | 2000000 | 1 | 50000000 |
| average_episode_mib | Episode MiB | Slider | 100 | 1 | 10000 |
| progress_events_per_second | Progress events/s | Slider | 1000000 | 1 | 100000000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.98 | 0 | 1 |

## Required scenarios

1. Native draft/upload/publish.
2. RSS add/update/delete/duplicate.
3. RSS unreachable/malformed/enclosure.
4. Transcode/loudness/chapter/transcript.
5. Discover/search/follow episode.
6. Stream/seek/speed/chapter.
7. Cross-device progress conflict.
8. Download entitlement/revoke.
9. Premium/private episode.
10. New episode notification fan-out.
11. CDN origin/edge failover.
12. Takedown/cache/purge.

## Output metrics

- RSS fetch/parse/retry/duplicate.
- Native upload/processing/publish.
- Catalog/search freshness.
- CDN hit/range/startup/download.
- Progress reconcile/conflict/lag.
- Follow/notification delivery.
- Premium/ads/entitlement denial.
- Takedown purge/creator analytics.
