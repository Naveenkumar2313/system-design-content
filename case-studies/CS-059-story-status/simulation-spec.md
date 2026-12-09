# CS-059 — Story/Status Simulation Specification

## Goal

Demonstrate upload, processing, tray, privacy, view dedup, TTL expiry, CDN, highlight, and lifecycle cleanup.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| stories_per_day | Stories/day | Slider | 30000000 | 1 | 1000000000 |
| photo_share | Photo share | Slider | 0.70 | 0 | 1 |
| average_photo_mib | Average photo MiB | Slider | 3 | 0.1 | 100 |
| average_video_mib | Average video MiB | Slider | 20 | 0.1 | 10000 |
| story_views_per_day | Story views/day | Slider | 5000000000 | 1 | 100000000000 |
| ttl_hours | Story TTL | Slider | 24 | 1 | 720 |
| privacy_block_share | Privacy block share | Slider | 0.01 | 0 | 1 |
| cdn_hit_ratio | CDN hit | Slider | 0.95 | 0 | 1 |

## Required scenarios

1. Upload photo/video.
2. Transcode/thumbnail failure.
3. Story tray eligibility/privacy.
4. View/reaction/reply.
5. Duplicate view.
6. TTL expire/lifecycle delete.
7. Highlight retention.
8. CDN stale after delete.
9. Idempotent reupload.
10. Hidden/mute/block.
11. View event backlog.
12. Region/CDN failure.

## Acceptance checks

- Expired item is hidden before CDN.
- Private/hide/block policy holds.
- View duplicates are deduped.
- Highlight retains intended item.
- Object delete not before TTL unless policy.
