# CS-056 — Simulation Specification

## Goal

Demonstrate event ingestion, extraction, normalization, windows, velocity/acceleration, Top-K, geography/language/category, spam, cache, and replay.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| topic_events_per_second | Topic events/s | Slider | 27778 | 1 | 10000000 |
| unique_topics | Unique topics | Slider | 100000000 | 1000 | 1000000000 |
| window_seconds | Window seconds | Slider | 3600 | 60 | 86400 |
| duplicate_event_probability | Duplicate event | Slider | 0.01 | 0 | 1 |
| late_event_probability | Late event | Slider | 0.02 | 0 | 1 |
| spam_share | Spam share | Slider | 0.05 | 0 | 1 |
| region_count | Region count | Slider | 100 | 1 | 1000 |
| top_k | Top-K size | Slider | 50 | 10 | 1000 |

## Required scenarios

1. Consistent popular vs emerging topic.
2. Tumbling vs sliding.
3. Event-time replay/lateness.
4. Duplicate event.
5. Coordinated spam.
6. Country/city/language/category.
7. Personalized ranking.
8. Redis stale.
9. Processor checkpoint recovery.
10. Moderation removal.
11. Count-Min vs exact counter.
12. Hot topic partition.

## Acceptance checks

- Popularity alone does not rank emerging topics.
- Late event updates correct event-time window.
- Duplicate event is not counted twice.
- Unsafe topic is absent from public rank.
- Dimension keys do not leak across region/language/category.
