# CS-066 — Instagram Reels Simulation Specification

## Goal

Demonstrate Reel upload/transcoding, personalized ranking, CDN playback, engagement, remix/audio/hashtags, notifications, moderation/rights, privacy, and failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 500000000 | 10000 | 2000000000 |
| reel_uploads_per_day | Reel uploads/day | Slider | 100000000 | 1000 | 1000000000 |
| reel_views_per_day | Reel views/day | Slider | 10000000000 | 100000 | 100000000000 |
| concurrent_viewers | Concurrent viewers | Slider | 100000000 | 100 | 500000000 |
| feed_rps | Peak feed RPS | Slider | 2000000 | 1 | 50000000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.98 | 0 | 1 |
| lookahead_count | Prefetched Reels | Slider | 4 | 1 | 10 |
| engagement_events_per_second | Engagement events/s | Slider | 3000000 | 1 | 100000000 |
| private_account_ratio | Private account ratio | Slider | 0.2 | 0 | 1 |

## Required scenarios

1. Create/edit/draft/publish imported Reel.
2. Resume interrupted upload chunks.
3. Generate renditions/thumbnail/captions.
4. Hold Reel for safety or rights.
5. Publish public/private/follower-only Reel.
6. Merge followed/interest/fresh/trending candidates.
7. Filter block/mute/restrict/private/age/region.
8. Warm/cold CDN playback.
9. Fail CDN edge/origin/ranker.
10. Remix licensed/original audio.
11. Create hot likes/comments/shares/remixes.
12. Replay duplicate engagement events.
13. Search hashtags/audio/creators.
14. Generate/deliver/rate-limit notifications.
15. Region-restrict/takedown Reel.

## Output metrics

- Draft/save/upload/resume success.
- Transcode queue age/rendition success.
- Feed latency/empty pages/fallback.
- Candidate/policy/ranking counts.
- Startup/rebuffer/completion/CDN hit.
- Prefetch bytes and overage.
- Engagement success/duplicates/counter drift.
- Search/index freshness.
- Rights restriction propagation.
- Moderation backlog/takedown.
- Notification send/delivery/delay.
