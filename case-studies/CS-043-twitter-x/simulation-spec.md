# CS-043 — Simulation Specification

## Goal
Explain hybrid timeline fan-out, queue conservation, cache pressure and policy-safe fallback using synthetic one-second ticks. No real X data or measured latency.

## Controls
| Key | Default | Range |
|---|---:|---|
| distribution_rps | 1389 | 0–10000 |
| ordinary_pct | 90 | 0–100 |
| recipients | 150 | 1–1000000 |
| workers | 120 | 0–300 |
| failed_workers | 0 | 0–workers |
| worker_capacity | 2000 | 1–10000 |
| duplicate_pct | 10 | 0–100 |
| timeline_rps | 23149 | 0–100000 |
| candidates_per_read | 100 | 1–500 |
| cache_hit_pct | 90 | 0–100 |
| denied_pct | 5 | 0–100 |
| broker_available | true | boolean |
| policy_available | true | boolean |
| ranker_available | true | boolean |

## State and deterministic tick
Initialize durable outbox and FIFO queue empty, cumulative generated, inserted and suppressed counters zero. Clamp failed workers to workers. All numeric controls are integers. Each tick computes U = floor(distribution_rps × ordinary_pct × recipients / 100), D = floor(U × duplicate_pct / 100), C = (workers − failed_workers) × worker_capacity. High-audience event estimate = distribution_rps × (100 − ordinary_pct) / 100; fractional values are expected rates, not individual events. Represent each tick as a batch of U unique attempts followed by D duplicates. Append to outbox; if broker available, move all outbox batches to FIFO in order. Process up to C attempts from FIFO head; preserve partially processed batches. Unique attempts increment inserts, duplicate attempts increment suppression only. No individual graph or ID simulation is implied. Store arrival tick per batch if displaying oldest age.

Inspections I = timeline_rps × candidates_per_read. Misses = I − floor(I × cache_hit_pct / 100). Denied = I if policy unavailable, else floor(I × denied_pct / 100). Allowed = I − denied. Ranking mode is ranked if ranker available, chronological otherwise. These are logical candidate inspections, not returned posts or database calls. High-audience merge is represented by candidate inspections, not a separate graph model. Search and trends are described in research but not numerically simulated.

## Default outputs
U=187515; D=18751; attempts=206266; C=240000; spare=33734; backlog=0; I=2314900; misses=231490; denied=115745; allowed=2199155.

## Scenarios and acceptance checks
| Scenario | Expected outcome |
|---|---|
| Baseline | 187515 inserts and 18751 suppressed per tick |
| Pure write fan-out (ordinary_pct=100) | U=208350, D=20835; total 229185 |
| All workers fail for 30 ticks | 6187980 queued attempts; restore and drain in 184 ticks |
| Broker outage | Outbox grows; restoration moves batches without loss |
| Cache disabled | 2314900 misses per tick |
| Policy outage | Zero allowed candidates |
| Ranker outage | Chronological mode; allowed count unchanged |
| Larger audience | Increase recipients to 1000; sustained backlog at default capacity |

Cumulative generated attempts = inserts + suppressed + FIFO remaining + outbox remaining. No negative counters; no duplicate increments inserts. Reset clears state. Identical inputs and tick order yield identical outputs. Display no invented latency; age is measured in ticks only if arrival timestamps are tracked. Use synthetic accounts and no external service calls. UI: architecture nodes, sliders, pause/step/reset, queue and cumulative counters, cache/policy indicators, scenario presets. Implementation and runtime testing remain pending.
