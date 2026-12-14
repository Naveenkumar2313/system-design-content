# CS-075 — Movie Recommendation System Simulation Specification

## Goal

Demonstrate profile-scoped hybrid recommendations, candidate sources, licensing/maturity, continue watching, ratings/watch feedback, row diversity, cold start, training, and drift.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 500000000 | 10000 | 2000000000 |
| recommendation_rps | Recommendation RPS | Slider | 2000000 | 1 | 50000000 |
| catalog_titles | Catalog titles/episodes | Slider | 100000000 | 10000 | 1000000000 |
| candidates_per_request | Candidates/request | Slider | 3000 | 100 | 100000 |
| interaction_events_per_second | Interaction events/s | Slider | 2000000 | 1 | 100000000 |
| region_count | Regions | Slider | 50 | 1 | 100 |
| cold_profile_ratio | Cold profile ratio | Slider | 0.2 | 0 | 1 |
| diversity_weight | Diversity weight | Slider | 0.2 | 0 | 1 |

## Required scenarios

1. Cold profile/genre defaults.
2. Cold title/content candidate.
3. Collaborative user/item candidate.
4. Region/license/maturity deny.
5. Continue watching/next episode.
6. Cross-profile isolation.
7. Rating and implicit watch feedback.
8. Franchise/genre row saturation.
9. Search/similar title.
10. Ranker/feature/eligibility failure.
11. Expired license/purge.
12. Model drift/experiment rollback.

## Output metrics

- Candidate source/count/dedup/filter.
- Profile feature hit/miss/freshness.
- License/maturity/region rejection.
- Rank stage/model/latency.
- Continue/next episode correctness.
- Shelf diversity/franchise/repetition.
- Rating/watch/list event lag.
- Experiment/guardrail/model drift.
