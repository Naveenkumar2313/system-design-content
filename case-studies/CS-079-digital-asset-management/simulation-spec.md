# CS-079 — Digital Asset Management Simulation Specification

## Goal

Demonstrate tenant-resumable upload, ingest/derivatives, metadata/search, version/approval/rights, share/CDN, audit/provenance, and lifecycle/purge.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| tenants | Tenants | Slider | 100000 | 1 | 1000000 |
| assets_per_tenant | Assets/tenant | Slider | 1000000 | 10 | 100000000 |
| assets_per_day | Assets/day | Slider | 10000000 | 100 | 1000000000 |
| average_source_mib | Source MiB | Slider | 20 | 1 | 100000 |
| derivative_factor | Derivatives/asset | Slider | 10 | 1 | 100 |
| search_rps | Search RPS | Slider | 500000 | 1 | 50000000 |
| delivery_rps | Delivery/transform RPS | Slider | 1000000 | 1 | 50000000 |
| region_count | Regions | Slider | 20 | 1 | 100 |

## Required scenarios

1. Resumable tenant upload.
2. Chunk checksum mismatch.
3. Malware/quarantine.
4. Metadata/extract/preview.
5. Version approval/race.
6. Tenant/role search.
7. Rights expiry/denial.
8. Partner share/revoke/watermark.
9. CDN cache/transform miss.
10. Cross-tenant access test.
11. Archive/restore/legal hold.
12. Purge index/object/derivative.

## Output metrics

- Upload session/part/resume/checksum.
- Ingest/scan/preview/derivative.
- Search tenant/role/latency/index lag.
- Version/approval/current pointer.
- Rights/share/download/revoke.
- CDN transform/hit/egress.
- Audit/provenance completeness.
- Archive/hold/purge state.
