# CS-069 — Live Streaming Platform Simulation Specification

## Goal

Demonstrate ingest/transcode, LL-CDN, chat/moderation, discovery, VOD/clip, monetization, viewer spikes, and failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_channels | Concurrent channels | Slider | 100000 | 1 | 1000000 |
| peak_viewers | Peak viewers | Slider | 500000000 | 100 | 1000000000 |
| source_bitrate_mbps | Source Mbps | Slider | 6 | 1 | 100 |
| chat_messages_per_second | Chat msgs/s | Slider | 1000000 | 1 | 100000000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.99 | 0 | 1 |
| moderation_backlog | Pending moderation | Slider | 100000 | 0 | 10000000 |
| live_latency_seconds | Live latency s | Slider | 5 | 0.5 | 60 |
| vod_record_ratio | Recording ratio | Slider | 0.9 | 0 | 1 |

## Required scenarios

1. Start authenticated ingest.
2. Encoder disconnect/reconnect.
3. Backup ingest region.
4. Transcode failure/retry.
5. CDN edge/origin failover.
6. Hot channel viewer spike.
7. Chat raid/hot room.
8. Moderator ban/timeout.
9. Stream-key leak/revoke.
10. VOD/clip creation.
11. Donation duplicate/fraud.
12. Discovery stale status.
13. Regional live outage.
14. Copyright/privacy takedown.

## Output metrics

- Ingest connection/heartbeat/reconnect.
- Transcode/packaging/frame-drop/latency.
- Playback startup/rebuffer/latency/CDN hit.
- Chat connection/order/drop/moderation.
- Viewer spike prewarm/origin load.
- VOD segment gap/clip duration.
- Moderation backlog/takedown.
- Monetization success/duplicate/chargeback.
