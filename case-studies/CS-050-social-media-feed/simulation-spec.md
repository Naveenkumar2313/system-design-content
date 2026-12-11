# CS-050 — Simulation Specification

## Learning objective
Compare materialized, pull and hybrid feeds using synthetic workload and deterministic candidate fixtures. No real user data or production hardware assumptions.

## Controls
| Control | Default | Range |
|---|---:|---|
| Posts/day | 4000000 | 100000–10000000 |
| Ordinary share | 0.9 | 0–1 |
| Eligible recipients | 200 | 0–1000 |
| Peak multiplier | 5 | 1–10 |
| Retry overhead | 0.1 | 0–0.5 |
| Workers | 50 | 0–200 |
| Attempts/worker/s | 1200 | 100–3000 |
| Worker outage seconds | 0 | 0–120 |
| Broker outage seconds | 0 | 0–120 |
| Outbox release limit/s | 60000 | 1000–200000 |
| Page size | 20 | 1–50 |
| Policy available | true | true/false |

## Equations and tick order
Unique U = ceil(posts/day × ordinary share × recipients × peak multiplier / 86400). Attempts A = U + ceil(U × retry overhead). Capacity C = workers × attempts/worker/s. Start Q=0, O=0. Each one-second tick: add A to O; if broker available move min(O, release limit) from O to Q; if workers available drain min(Q,C). Record all values. Retry overhead is modeled as attempt-equivalent work, not literal duplicate broker messages. Default U=41667, A=45834, C=60000. Spare=14166. With 30 seconds of worker outage and normal broker, Q=1375020; ideal drain ceil(Q/14166)=98 seconds. Broker release limit can constrain recovery. Track oldest age using FIFO cohorts, not queue depth divided by current rate when rates vary.

## Scenarios and acceptance tests
| Scenario | Expected result |
|---|---|
| Default | Q=0 and O=0 after each tick |
| 30-second worker outage | Q=1375020 then drains in 98 ticks |
| Broker outage | O grows by A each tick; Q drains if nonempty |
| Double posts | A exceeds C; backlog grows |
| Pull-only | U=0; no materialized jobs |
| Duplicate candidate | One logical post in response |
| Deleted candidate | Excluded despite stale reference |
| Policy unavailable | No uncertain candidates returned |
| Cursor refresh | Newer posts excluded until refresh |

## Candidate fixture
Materialized: P3 at time 30, P2 at 20, P1 at 10. Pull: P3 at 30, P4 at 25. P2 deleted; P4 follower-only without approval. Authorized result P3,P1. Page size one returns P3 then P1; cursor scans denied candidates without repeating them. If policy unavailable, return explicit unavailable state and no uncertain items. New P5 at time 40 appears only after refresh. Use stable ID tie-break for equal timestamps.

## UI and validation
Show two lanes (publication and read), queue/outbox counters, capacity and freshness indicators, candidate merge table, policy decisions and cursor state. Use deterministic ticks and reset. Validate nonnegative finite integer counts, fraction ranges and page limits. Preserve conservation: cumulative arrivals = processed + Q + O. Display overload rather than silently dropping jobs. This specification is not an implemented simulation.
