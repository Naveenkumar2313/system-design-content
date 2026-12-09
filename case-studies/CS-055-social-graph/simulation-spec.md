# CS-055 — Social Graph Simulation Specification

## Goal

Demonstrate directed/undirected/weighted edges, mutual/FoF, shortest path, block/privacy, partition, cache, graph event, and recommendations.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| users | Users | Slider | 1000000000 | 1000 | 10000000000 |
| average_out_degree | Out degree | Slider | 500 | 0 | 100000 |
| traversal_depth | Traversal depth | Slider | 2 | 1 | 10 |
| graph_query_rps | Graph query RPS | Slider | 1000000 | 1 | 100000000 |
| edge_writes_per_second | Edge writes/s | Slider | 300000 | 1 | 5000000 |
| cache_hit_ratio | Cache hit | Slider | 0.90 | 0 | 1 |
| privacy_filter_ratio | Privacy filter ratio | Slider | 0.05 | 0 | 1 |
| graph_partition_count | Partitions | Slider | 1024 | 1 | 100000 |

## Required scenarios

1. Directed follow.
2. Undirected friendship.
3. Weighted interaction.
4. Mutual/FoF.
5. Shortest path.
6. Block/privacy.
7. Hot celebrity.
8. Partition split.
9. Cache stale.
10. Graph event replay.
11. Recommendation candidate.
12. Traversal timeout.

## Acceptance checks

- Privacy/block removes restricted nodes/edges.
- Traversal depth/node limit holds.
- Cache cannot bypass authorization.
- Mutual set contains no duplicates.
- Event replay converges projections.
