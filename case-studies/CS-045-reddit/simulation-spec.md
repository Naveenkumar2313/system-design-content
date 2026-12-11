# CS-045 — Simulation Specification

## Goal
Teach asynchronous vote projection, duplicate suppression, queue recovery and authorization-safe community feed serving. Synthetic one-second ticks; no real user data, score values or measured latency.

## Controls
| Key | Default | Range |
|---|---:|---|
| vote_rps | 5788 | 0–50000 |
| duplicate_pct | 10 | 0–100 |
| workers | 8 | 0–100 |
| failed_workers | 0 | 0–workers |
| worker_capacity | 1000 | 1–10000 |
| feed_rps | 11575 | 0–100000 |
| candidates_per_read | 100 | 1–500 |
| cache_hit_pct | 90 | 0–100 |
| denied_pct | 5 | 0–100 |
| broker_available | true | boolean |
| policy_available | true | boolean |
| ranker_available | true | boolean |

## Deterministic model
All numeric inputs are integers. Clamp failed workers to workers. Start with empty outbox and FIFO and zero cumulative counters. Each tick computes U=vote_rps, D=floor(U×duplicate_pct/100), C=(workers−failed_workers)×worker_capacity. Append a batch of U unique attempts followed by D duplicate attempts to durable outbox. If broker available, transfer all batches to FIFO in order. Process up to C attempts from FIFO, preserving partial batches. Unique attempts increment applied, duplicates increment suppressed. This abstraction assumes duplicate deliveries follow their original event; it does not simulate identity, vote values or actual score changes. Store arrival tick for oldest age if displayed.

I=feed_rps×candidates_per_read; misses=I−floor(I×cache_hit_pct/100); denied=I if policy unavailable, otherwise floor(I×denied_pct/100); allowed=I−denied. Ranker available selects ranked mode; otherwise chronological. These are logical inspections, not returned posts or physical database requests. Feed simulation is independent of projection queue. No latency prediction.

## Default outputs
U=5788; D=578; attempts=6366; C=8000; spare=1634; backlog=0; I=1157500; misses=115750; denied=57875; allowed=1099625.

## Scenarios and acceptance checks
| Scenario | Expected outcome |
|---|---|
| Baseline | 5788 applied and 578 suppressed per tick |
| No duplicates | 5788 attempts, zero suppressed |
| All workers fail 30 ticks | 190980 backlog; restore and drain in 117 ticks |
| Broker outage | Outbox grows; restore transfers batches without loss |
| Cache disabled | 1157500 logical misses per tick |
| Policy outage | Zero allowed candidates |
| Ranker outage | Chronological mode; allowed count unchanged |
| Viral spike: vote_rps=12000 for 60 ticks | 312000 backlog; baseline recovery in 191 ticks |

Conservation: cumulative generated = applied + suppressed + FIFO remaining + outbox remaining. No negative counters. Reset clears all state. Identical controls and tick order yield identical outputs. UI: nodes for outbox, broker, workers, score projection, feed cache, ranker and policy; sliders, pause/step/reset, scenario presets and counters. Thread traversal, moderation decisions, regional replication and real network latency are not modeled. Runtime implementation remains pending.
