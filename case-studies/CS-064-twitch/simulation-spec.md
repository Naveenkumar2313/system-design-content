# CS-064 — Twitch-like Simulation Specification

## Goal

Demonstrate ingest, transcode, CDN/ABR, chat, moderation, VOD/clip, monetization, and failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| viewers_per_channel | Viewers/channel | Slider | 5000 | 1 | 1000000 |
| concurrent_channels | Concurrent channels | Slider | 100000 | 1 | 1000000 |
| source_bitrate_mbps | Source Mbps | Slider | 6 | 1 | 100 |
| chat_messages_per_second | Chat msgs/s | Slider | 1000000 | 1 | 100000000 |
| cdn_hit_ratio | CDN hit | Slider | 0.99 | 0 | 1 |

## Required scenarios

1. Stream start/playback.
2. Ingest fail/backup.
3. Chat hot room.
4. Moderator ban/timeout.
5. CDN edge failure.
6. Transcode failure.
7. VOD/clip.
8. Donation/subscription.
9. Discovery.
10. Viewer spike.
