# CS-074 — Video Recommendation Engine Simulation Specification

## Goal

Demonstrate candidate retrieval, feature/ranking cascade, policy/diversity, event feedback, cold start, training, experimentation, drift, and failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 500000000 | 10000 | 2000000000 |
| recommendation_rps | Recommendation RPS | Slider | 5000000 | 1 | 50000000 |
| candidates_per_request | Candidates/request | Slider | 2000 | 100 | 100000 |
| catalog_videos | Catalog videos | Slider | 10000000000 | 10000 | 100000000000 |
| interaction_events_per_second | Interaction events/s | Slider | 5000000 | 1 | 100000000 |
| feature_miss_ratio | Feature miss ratio | Slider | 0.01 | 0 | 1 |
| ranker_timeout_probability | Ranker timeout | Slider | 0 | 0 | 1 |
| diversity_weight | Diversity weight | Slider | 0.2 | 0 | 1 |

## Required scenarios

1. Cold user/feed fallback.
2. Cold video/fresh candidate.
3. Follow/ANN/trending merge.
4. Policy/age/license/region filter.
5. Deep ranker timeout.
6. Feature store miss.
7. Impression-bias/double event.
8. Negative feedback/hidden creator.
9. Diversity/creator/topic cap.
10. Nearline session feedback.
11. Model drift/experiment rollback.
12. ANN index stale.
13. Event pipeline lag/replay.
14. Safety outage/fail closed.

## Output metrics

- Candidate source/count/dedup/filter.
- Feature hit/miss/freshness.
- Rank stage count/latency/model.
- Diversity/novelty/repetition.
- Policy/safety rejection.
- Impression/interaction/duplicate.
- Event lag/training freshness.
- Experiment variant/guardrail.
