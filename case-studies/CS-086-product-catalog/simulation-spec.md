# CS-086 — Product Catalog Simulation Specification

## Goal

Demonstrate canonical/variant/SKU modeling, dynamic schemas, seller listings, bulk imports, locale/media, search/cache, lifecycle, replay, and isolation.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| canonical_products | Canonical products | Slider | 500000000 | 10000 | 10000000000 |
| skus | SKUs/variants | Slider | 5000000000 | 10000 | 100000000000 |
| seller_listings | Seller listings | Slider | 50000000000 | 10000 | 1000000000000 |
| bulk_records_per_hour | Bulk records/hour | Slider | 100000000 | 1000 | 1000000000 |
| detail_rps | Product detail RPS | Slider | 10000000 | 1 | 500000000 |
| search_rps | Search RPS | Slider | 5000000 | 1 | 50000000 |
| region_count | Regions | Slider | 20 | 1 | 100 |
| cache_hit_ratio | Cache hit | Slider | 0.95 | 0 | 1 |

## Required scenarios

1. Canonical product/category/schema.
2. Variant/SKU/barcode creation.
3. Seller listing mapping.
4. Bulk CSV/API validation/diff.
5. Locale/region media.
6. Search lag/replay.
7. Cache stampede/version.
8. GTIN collision.
9. Seller overwrite/hold.
10. Retire/tombstone.
11. Bulk partial/rollback.
12. Tenant/cross-region isolation.

## Output metrics

- Canonical/variant/SKU/listing count.
- Schema/attribute validation/reject.
- Bulk staged/commit/reject/replay.
- Search index lag/facet/error.
- Cache hit/miss/stampede/freshness.
- Locale/media/region.
- Retire/tombstone/purge.
