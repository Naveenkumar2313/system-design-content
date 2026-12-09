# CS-057 — Simulation Specification

## Goal

Demonstrate hashtag extraction, normalization, exact/prefix search, posting lists, ranking, privacy/deletion, cache, index lag, and hot-hashtag scaling.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| posts_per_day | Posts/day | Slider | 100000000 | 1 | 1000000000 |
| hashtags_per_post | Hashtags/post | Slider | 2 | 0 | 100 |
| search_requests_per_second | Search RPS | Slider | 11574 | 1 | 10000000 |
| unique_hashtags | Unique hashtags | Slider | 100000000 | 1000 | 1000000000 |
| index_lag_seconds | Index lag | Slider | 60 | 0 | 3600 |
| cache_hit_ratio | Cache hit | Slider | 0.90 | 0 | 1 |
| hot_hashtag_share | Hot hashtag share | Slider | 0.01 | 0 | 1 |
| delete_event_probability | Delete event probability | Slider | 0.01 | 0 | 1 |

## Required scenarios

1. Exact hashtag and prefix autocomplete.
2. Multiple hashtags/post.
3. Unicode/case normalization.
4. Recent/popular ranking.
5. Deleted/private post.
6. Hot hashtag posting list.
7. Index lag.
8. Search cache stale.
9. Cursor pagination.
10. Duplicate hashtag extraction.
11. Broker retry.
12. Reindex rebuild.

## Acceptance checks

- Canonical exact hashtag resolves.
- Prefix autocomplete excludes moderated hashtags.
- Deleted/private posts absent.
- Duplicate post-hashtag relation no duplicate.
- Cursor stable under insert.
- Index lag is visible/bounded.
