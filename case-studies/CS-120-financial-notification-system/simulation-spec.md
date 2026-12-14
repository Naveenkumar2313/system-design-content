# CS-120 — Design Financial Notification System

## Purpose
Deterministic offline educational simulation. No real destinations, financial data or provider connections.

## Controls
| Control | Default |
|---|---:|
| Event arrivals/s | 579 |
| Jobs per event | 1.5 |
| Attempt overhead | 10% |
| Workers | 12 |
| Capacity per worker/s | 100 |
| Provider capacity/s | 1200 |
| Outage duration/s | 30 |
| Duplicate event injection | off |
| Duplicate callback injection | off |
| Unknown response injection | off |
| Destination revocation | off |
| Quorum available | yes |

## Equations
J = ceil(events × fanout); A = ceil(J × (1 + overhead)); C = min(workers × worker capacity, provider capacity). During outage C = 0. Q(t+1) = max(0,Q(t)+A−C). At default J=869, A=956, C=1200; 30-second backlog=28680; recovery=ceil(28680/244)=118 seconds. If C ≤ A, recovery is unbounded while arrivals persist. Use a separate event identity set for duplicate injections; overhead represents aggregate attempt traffic, not a policy for unknown outcomes.

## Scenarios
| Scenario | Expected result |
|---|---|
| Normal | Stable queue |
| Worker outage | Backlog and recovery |
| Double traffic | Growing queue |
| Duplicate event | No new logical job |
| Duplicate callback | No additional state effect |
| Unknown response | Hold for reconciliation |
| Revocation | Suppress new submission |
| Quorum loss | Stop authoritative writes |
| Provider throttling | Capacity bounded by provider |

## UI and checks
Show queue depth, oldest job age, logical jobs, attempts, accepted, delivered, unknown and suppressed counts. Use fixed synthetic event IDs and a one-second tick. Reset clears all state. Assert uniqueness and guarded state transitions after each tick. Show acceptance and delivery separately. This is a specification, not an implemented simulator.
