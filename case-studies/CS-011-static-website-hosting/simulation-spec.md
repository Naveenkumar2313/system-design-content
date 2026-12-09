# CS-011 — Simulation Specification

## Goal

Demonstrate build isolation, queue capacity, immutable artifacts, atomic publish/rollback, CDN caching, custom domain/TLS, origin failure, and request scale.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| deployments_per_day | Deployments/day | Slider | 5000000 | 1 | 100000000 |
| average_deployment_mib | Deployment MiB | Slider | 250 | 1 | 100000 |
| website_requests_per_second | Website requests/s | Slider | 578704 | 1 | 100000000 |
| asset_size_kib | Asset size KiB | Slider | 100 | 1 | 100000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.95 | 0 | 1 |
| concurrent_builds | Concurrent builds | Slider | 50000 | 1 | 1000000 |
| custom_domains | Custom domains | Slider | 50000000 | 1 | 1000000000 |
| retention_deployments | Retained deployments | Slider | 20 | 1 | 1000 |

## Required scenarios

1. Git commit triggers build and preview.
2. Promote preview atomically to production.
3. Roll back to immutable prior deployment.
4. Build worker crash/retry.
5. Artifact hash mismatch.
6. Custom-domain DNS verification.
7. ACME issue/renewal.
8. CDN origin miss and cache fill.
9. Origin/CDN/DNS failure.
10. Build queue saturation.
11. SPA fallback/redirect/404.
12. Retention and active deployment protection.

## Acceptance checks

- Production never mixes two deployment IDs.
- Rollback changes route only.
- Build cannot access cross-project secrets/source.
- Manifest hash/count/size is verified.
- CDN serves hashed immutable assets.
- Custom domain is verified before routing/TLS.
