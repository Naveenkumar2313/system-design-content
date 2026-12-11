# CS-044 — Simulation Specification

## Goal
Teach hybrid feed distribution, duplicate suppression, capacity recovery and authorization-safe ranking with synthetic one-second ticks. No real member data, hiring decisions or measured latency.

## Controls
| Key | Default | Range |
|---|---:|---|
| post_rps | 232 | 0–10000 |
| ordinary_pct | 90 | 0–100 |
| recipients | 100 | 1–1000000 |
| workers | 30 | 0–300 |
| failed_workers | 0 | 0–workers |
| worker_capacity | 1000 | 1–10000 |
| duplicate_pct | 10 | 0–100 |
| feed_rps | 11575 | 0–100000 |
| candidates_per_read | 100 | 1–500 |
| cache_hit_pct | 90 | 0–100 |
| denied_pct | 5 | 0–100 |
| broker_available | true | boolean |
| policy_available | true | boolean |
| ranker_available | true | boolean |

## Deterministic model
All numeric inputs are integers. Clamp failed workers to worker count. Start with empty durable outbox and FIFO queue, zero cumulative counters. Each tick computes U=floor(post_rps × ordinary_pct × recipients / 100), D=floor(U × duplicate_pct / 100), C=(workers−failed_workers) × worker_capacity. Append a batch of U unique attempts followed by D duplicates to outbox. If broker available, move all outbox batches to FIFO in order. Process up to C attempts from FIFO, preserving partial batches. Unique attempts increment inserted; duplicates increment suppressed. This is a batch abstraction, not individual identity simulation. Store arrival tick if showing oldest age. High-audience posts are represented in read candidate workload, not separately simulated.

I=feed_rps × candidates_per_read; misses=I−floor(I × cache_hit_pct/100); denied=I if policy unavailable, otherwise floor(I × denied_pct/100); allowed=I−denied. Ranker available selects ranked mode, otherwise chronological. These are logical inspections, not returned posts or physical database requests. Search, graph and applications are discussed in research but not numerically modeled.

## Default outputs
U=20880; D=2088; attempts=22968; C=30000; spare=7032; backlog=0; I=1157500; misses=115750; denied=57875; allowed=1099625.

## Scenarios and acceptance checks
| Scenario | Expected outcome |
|---|---|
| Baseline | 20880 inserts and 2088 suppressed per tick |
| Pure write (ordinary_pct=100) | U=23200; D=2320; total=25520 |
| All workers fail 30 ticks | 689040 backlog; restore and drain in 98 ticks |
| Broker outage | Outbox grows; restore transfers batches without loss |
| Cache disabled | 1157500 misses per tick |
| Policy outage | Zero allowed candidates |
| Ranker outage | Chronological mode; allowed count unchanged |
| Audience increases to 1000 | 229680 attempts/tick; backlog grows by 199680/tick |

Conservation: cumulative generated = inserted + suppressed + FIFO remaining + outbox remaining. No negative counters; duplicates never increment inserted. Reset clears all state. Identical controls and tick order yield identical outputs. Display queue age only if timestamps are tracked. UI: architecture nodes, sliders, pause/step/reset, scenario presets, counters and dependency indicators. Do not display invented latency. Runtime implementation remains pending.
