# CS-073 — Video CDN Simulation Specification

## Goal

Demonstrate VOD/live delivery, edge cache, origin shielding, range caching, routing, prewarm/purge, entitlement, stampede protection, and failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_viewers | Concurrent viewers | Slider | 50000000 | 100 | 500000000 |
| average_bitrate_mbps | Average Mbps | Slider | 4 | 0.5 | 100 |
| edge_request_per_second | Edge requests/s | Slider | 20000000 | 1 | 500000000 |
| segment_size_mib | Segment size MiB | Slider | 3 | 0.1 | 100 |
| segment_seconds | Segment seconds | Slider | 6 | 1 | 60 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.98 | 0 | 1 |
| live_channel_count | Live channels | Slider | 100000 | 1 | 1000000 |
| edge_count | Edge sites | Slider | 200 | 1 | 1000 |

## Required scenarios

1. VOD manifest/segment cache hit.
2. Cold origin/edge cache stampede.
3. Range request cache.
4. Origin shield miss collapse.
5. Hot-key viral release.
6. Prewarm launch.
7. Purge/takedown propagation.
8. Live rolling manifest TTL.
9. Live segment missing/failover.
10. Signed URL/region denial.
11. Edge/PoP outage.
12. DNS/routing stale.
13. Origin shield failure.
14. Alternate origin recovery.

## Output metrics

- Edge hit/miss/stale/404/5xx.
- Shield/origin egress and coalesce.
- Startup/rebuffer/range/seek.
- Live manifest age/segment 404.
- Routing region/PoP/failover.
- Purge propagation/failure.
- Entitlement/signed URL/region denial.
