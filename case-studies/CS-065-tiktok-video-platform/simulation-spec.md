# CS-065 — TikTok-like Short Video Simulation Specification

## Goal

Demonstrate short-video upload, transcoding, CDN playback, feed ranking, engagement, search/trending, moderation/rights, live, analytics, and regional failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | Daily active users | Slider | 300000000 | 10000 | 1000000000 |
| views_per_day | Views/day | Slider | 100000000000 | 100000 | 1000000000000 |
| concurrent_viewers | Concurrent viewers | Slider | 50000000 | 100 | 500000000 |
| daily_uploads | New videos/day | Slider | 100000000 | 1000 | 1000000000 |
| feed_rps | Peak feed RPS | Slider | 5000000 | 1 | 50000000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.98 | 0 | 1 |
| lookahead_count | Prefetched videos | Slider | 4 | 1 | 10 |
| engagement_events_per_second | Engagement events/s | Slider | 2000000 | 1 | 100000000 |
| moderation_backlog | Pending moderation jobs | Slider | 100000 | 0 | 10000000 |

## Required scenarios

1. Resume a multipart upload after network interruption.
2. Transcode one source into multiple renditions and segments.
3. Apply moderation/rights hold and later publish.
4. Retrieve following/recent/discovery candidates and rank a feed.
5. Deliver manifest/segments and preload the lookahead.
6. Inject a CDN edge failure and verify fallback.
7. Create an origin cache miss for a viral video.
8. Replay a duplicate like/share/comment action.
9. Simulate a hot hashtag or sound spike.
10. Drain a moderation or transcode backlog.
11. Trigger ranker/candidate-store failure and serve fallback.
12. Fail a region and serve cached/read-only feed mode.
13. Start live ingest/chat during a feed spike.
14. Observe watch-completion and rewatch ranking updates.
15. Remove private/blocked/rights-restricted content.

## Output metrics

- Upload success/percent resumed.
- Transcode queue age and rendition success.
- Feed p50/p95/p99 and empty-feed count.
- Video startup, rebuffer, stall, and completion.
- CDN hit ratio, origin egress, fallback count.
- Candidate count per retrieval stage.
- Duplicate engagement suppression.
- Search/trending freshness.
- Moderation queue age and takedown propagation.
- Live startup/chat lag/recording.
