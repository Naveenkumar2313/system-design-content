# CS-095 — Product Recommendation System Simulation Specification

## Goal

Demonstrate candidate retrieval, eligibility, ranking, cold start, diversity, feedback, training, experiment, and failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 300000000 | 10000 | 2000000000 |
| recommendation_rps | Recommendation RPS | Slider | 5000000 | 1 | 50000000 |
| catalog_skus | Catalog SKUs/offers | Slider | 5000000000 | 10000 | 100000000000 |
| candidates_per_request | Candidates/request | Slider | 2000 | 100 | 100000 |
| interaction_events_per_second | Interaction events/s | Slider | 5000000 | 1 | 100000000 |
| cold_anonymous_ratio | Anonymous ratio | Slider | 0.3 | 0 | 1 |
| ranker_timeout_probability | Ranker timeout | Slider | 0 | 0 | 1 |
| diversity_weight | Diversity weight | Slider | 0.2 | 0 | 1 |

## Required scenarios

1. Anonymous cold start.
2. Cold SKU/content.
3. CF/content/cart merge.
4. Stock/region/price filter.
5. Ranker timeout.
6. Feature miss.
7. Duplicate/seller/category cap.
8. Not interested/hidden.
9. Purchase/return feedback.
10. Event lag/replay.
11. Model drift/rollback.
12. Region failover.

## Output metrics

- Candidate source/count/dedup/filter.
- Eligibility stock/region/price/seller.
- Feature hit/miss/freshness.
- Rank stage/model/latency.
- Shelf diversity/duplicate/seller.
- Interaction/return/lag.
- Experiment/guardrail/drift.
