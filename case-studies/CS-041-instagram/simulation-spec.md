# CS-041 — Simulation Specification

## Goal

Demonstrate feed fan-out, media upload, CDN, story TTL, reel ranking, engagement, direct messages, search, moderation, private account, and hot-post behavior.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| daily_active_users | Daily active users | Slider | 300000000 | 1000 | 1000000000 |
| posts_per_day | Posts/day | Slider | 100000000 | 1 | 1000000000 |
| feed_reads_per_second | Feed reads/s | Slider | 115000 | 1 | 5000000 |
| followers_per_creator | Followers/creator | Slider | 100000 | 1 | 100000000 |
| fanout_mode | Fan-out mode | Select | hybrid | write / read / hybrid |
| image_uploads_per_day | Images/day | Slider | 140000000 | 1 | 1000000000 |
| video_uploads_per_day | Videos/day | Slider | 20000000 | 1 | 500000000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.95 | 0 | 1 |
| dm_per_day | DMs/day | Slider | 500000000 | 1 | 10000000000 |
| story_views_per_day | Story views/day | Slider | 5000000000 | 1 | 100000000000 |

## Required scenarios

1. Ordinary creator write fan-out.
2. Celebrity read/hybrid fan-out.
3. Private account follow/post authorization.
4. Image/video media pipeline/CDN.
5. Chronological/ranked feed.
6. Story upload/expiry/view.
7. Reel ranking/upload/play.
8. Hot post likes/comments.
9. Search/Explore stale index.
10. DM/push backlog.
11. Moderation quarantine.
12. Region/cache/CDN failure.

## Acceptance checks

- Private posts are inaccessible without authorization.
- Block/mute/restrict affects feed/DM/notification.
- Fan-out mode changes write/read/latency.
- CDN variants and origin load are measurable.
- Story expires at TTL.
- Unsafe reels never enter public ranking.
- Moderation failure fails closed.
