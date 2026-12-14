# CS-076 — Music Recommendation System Simulation Specification

## Goal

Demonstrate collaborative/audio candidates, session/sequence ranking, playlist/radio, listening feedback, artist discovery, rights, cold start, training, and drift.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 500000000 | 10000 | 2000000000 |
| recommendation_rps | Recommendation RPS | Slider | 10000000 | 1 | 50000000 |
| catalog_tracks | Catalog tracks | Slider | 100000000 | 10000 | 1000000000 |
| candidates_per_request | Candidates/request | Slider | 3000 | 100 | 100000 |
| listening_events_per_second | Listening events/s | Slider | 10000000 | 1 | 100000000 |
| active_sessions | Active sessions | Slider | 200000000 | 100 | 1000000000 |
| region_count | Regions | Slider | 50 | 1 | 100 |
| artist_cap_weight | Artist cap weight | Slider | 0.2 | 0 | 1 |

## Required scenarios

1. Cold listener/seed fallback.
2. Cold track/audio candidate.
3. Skip/replay session update.
4. Region/plan/offline rights deny.
5. Playlist continuity/artist cap.
6. Collaborative/audio source merge.
7. Cross-profile isolation.
8. Hot track/queue overload.
9. Artist discovery.
10. Session/ranker/feature failure.
11. Event pipeline lag/replay.
12. Model drift/experiment rollback.

## Output metrics

- Candidate source/count/dedup/filter.
- Session hit/miss/freshness/queue.
- Sequence/artist/genre rank.
- Play-through/skip/replay/save.
- Rights region/plan/offline rejection.
- Playlist cohesion/diversity.
- Event lag/training/model drift.
