# CS-123 — Simulation specification

Use deterministic fictional driver IDs, cells and trips. No real booking, GPS or payment connection. Time step: one second.

| Control | Default |
|---|---:|
| Online drivers | 200000 |
| Location interval seconds | 5 |
| Location partitions | 20 |
| Capacity per location partition/s | 3000 |
| Lifecycle arrivals/s | 463 |
| Delivery multiplier | 1.1 |
| Lifecycle workers | 4 |
| Worker capacity/s | 200 |
| Outage seconds | 30 |
| Freshness limit seconds | 15 |
| Offer expiry seconds | 20 |
| Candidate limit | 20 |

Location arrival rate = drivers / interval. Lifecycle attempts = ceil(arrivals x multiplier). Capacity = workers x worker capacity. Queue next = max(0, queue + arrivals - available capacity). During outage capacity is zero. Recovery time = ceil(backlog / spare capacity) when spare capacity is positive; otherwise backlog cannot drain. Default lifecycle backlog 15300, recovery 53 seconds. Model location coalescing separately and count discarded stale observations.

| Scenario | Expected result |
|---|---|
| Normal | Stable queues |
| Duplicate create | One ride |
| Concurrent acceptance | One active assignment |
| Expired offer | Rejected |
| Reordered location | Older sequence ignored |
| Stale candidate or expired search | Not committed without revalidation |
| Lost response | Original result recovered |
| Quorum loss | Mutations blocked |
| Worker outage | Backlog and recovery as calculated |

Invariants: at most one active assignment per ride and driver; terminal states cannot reopen; location observations cannot mutate trip state; acknowledged lifecycle events remain durable. Display queue depths, assignment conflicts, stale observations, committed versions and recovery time. This is a specification, not an implemented simulator.

### Marketplace extension
Use two fictional district queues with 80 and 36 arrivals/s and shared capacity 140/s. Compare fixed equal shares (70/s each) with work-conserving scheduling. Under fixed shares district A grows by 10 jobs/s; under shared capacity both can remain stable in the ideal model. These are fixed scenario inputs, not additional controls. Display oldest search age and expired search count. Set a fixed synthetic search deadline of 60 seconds; acceptance must validate both offer expiry and search deadline. Evaluate ETA absolute error against fixture arrival times, not real GPS.
