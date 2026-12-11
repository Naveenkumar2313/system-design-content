# CS-063 — Spotify-like Simulation Specification

## Goal

Demonstrate audio playback, CDN, catalog/search, playlist, recommendation, listening events, offline entitlement, ads, and failure.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_listeners | Concurrent listeners | Slider | 50000000 | 100 | 1000000000 |
| plays_per_day | Plays/day | Slider | 10000000000 | 1 | 100000000000 |
| audio_bitrate_kbps | Audio bitrate | Slider | 160 | 32 | 1000 |
| catalog_tracks | Catalog tracks | Slider | 100000000 | 1000 | 1000000000 |
| cdn_hit_ratio | CDN hit | Slider | 0.99 | 0 | 1 |
| offline_share | Offline share | Slider | 0.05 | 0 | 1 |
| recommendation_error_probability | Recommendation error | Slider | 0 | 0 | 1 |

## Required scenarios

1. Search/play/back/offline.
2. Entitlement/region/device.
3. CDN miss/origin failure.
4. Playlist edit/collaboration.
5. Listen event/history.
6. Recommendation refresh.
7. Ad/free-tier fallback.
8. Podcast/audiobook progress.
9. Social activity.
10. Subscription expiry.

## Acceptance checks

- Playback requires active entitlement.
- Offline asset remains access controlled.
- CDN/ABR state does not bypass rights.
- Playback progress idempotent.
- Playlist state converges.
