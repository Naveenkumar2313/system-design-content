# CS-087 — Product Search Simulation Specification

## Goal

Demonstrate indexing, query parsing, autocomplete, typo/synonym, facets, ranking, personalization, freshness, reindex, and regional failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| catalog_skus | Catalog SKUs | Slider | 5000000000 | 10000 | 100000000000 |
| updates_per_day | Index updates/day | Slider | 500000000 | 1000 | 10000000000 |
| search_rps | Search RPS | Slider | 5000000 | 1 | 50000000 |
| autocomplete_rps | Autocomplete RPS | Slider | 10000000 | 1 | 100000000 |
| query_term_count | Average terms/query | Slider | 3 | 1 | 20 |
| facets_per_query | Facets/query | Slider | 20 | 0 | 100 |
| region_count | Regions | Slider | 50 | 1 | 100 |
| index_replica_count | Index replicas | Slider | 3 | 1 | 10 |

## Required scenarios

1. Exact/phrase/prefix/fuzzy search.
2. Synonym/stopword/locale.
3. Typo/did-you-mean.
4. Facet/filter/sort/pagination.
5. Catalog update/index lag.
6. Shard/replica outage.
7. Autocomplete cache/cold.
8. Merch boost/pin/bury/blacklist.
9. Personalization/fallback.
10. Zero-result relaxation.
11. Dual-index reindex rollout.
12. Region/rights/availability stale.

## Output metrics

- Search RPS/latency/zero/result.
- Index lag/docs/shard/segment.
- Autocomplete latency/cache/suggestion.
- Facet count/latency/cardinality.
- Rank stage/model/merch.
- Eligibility region/rights/availability.
- Reindex quality/rollback.
