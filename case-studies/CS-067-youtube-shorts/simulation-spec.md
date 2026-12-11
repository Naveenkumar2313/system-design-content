# CS-067 — YouTube Shorts Simulation Specification

## Goal

Demonstrate upload/transcoding, personalized Shorts ranking, ABR/CDN prefetch, subscriptions/watch history, engagement/comments, remix/audio rights, copyright/moderation, analytics, monetization, and failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 500000000 | 10000 | 2000000000 |
| shorts_uploads_per_day | Shorts uploads/day | Slider | 20000000 | 1000 | 500000000 |
| shorts_views_per_day | Shorts views/day | Slider | 50000000000 | 100000 | 500000000000 |
| concurrent_viewers | Concurrent viewers | Slider | 100000000 | 100 | 500000000 |
| feed_rps | Peak feed RPS | Slider | 3000000 | 1 | 50000000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.98 | 0 | 1 |
| lookahead_count | Prefetched Shorts | Slider | 4 | 1 | 10 |
| engagement_events_per_second | Engagement events/s | Slider | 2000000 | 1 | 100000000 |
| claimed_short_ratio | Copyright-claimed ratio | Slider | 0.05 | 0 | 1 |

## Required scenarios

1. Record/edit/save/publish a Short.
2. Resume interrupted upload chunks.
3. Generate renditions/segments/thumbnail/caption.
4. Hold for copyright/moderation/age.
5. Publish public/private/unlisted Short.
6. Merge subscribed/interest/fresh/trending candidates.
7. Filter private/blocked/age/copyright/region.
8. Autoplay/pause/mute/swipe and bounded prefetch.
9. Fail CDN edge/origin/ranker.
10. Remix eligible audio/video.
11. Create hot likes/dislikes/comments/shares.
12. Replay duplicate watch/engagement events.
13. Search hashtag/topic/audio/channel.
14. Reconcile watch history online/offline.
15. Update creator analytics/monetization.

## Output metrics

- Upload/resume/publish success.
- Transcode queue age/rendition success.
- Feed latency/empty/fallback/diversity.
- Candidate/policy/ranking counts.
- Startup/rebuffer/completion/CDN hit.
- Prefetch bytes and overage.
- Watch-history reconcile success.
- Engagement success/duplicates/counter drift.
- Copyright claim/region/monetization state.
- Moderation backlog/takedown.
- Notification and analytics delivery.
