# CS-119 — Simulation specification

## Purpose
Deterministic classroom visualization using fixed fictional events, no real assets, trading controls or external connectivity.

## Controls

| Control | Default |
|---|---:|
| Event delivery rate/s | 232 |
| Extra delivery percentage | 10 |
| Workers | 4 |
| Capacity per worker/s | 100 |
| Outage seconds | 30 |
| Run duration seconds | 180 |
| Duplicate injection | off |
| Sequence gap injection | off |
| Evidence mismatch | off |
| Quorum available | yes |
| Projection delay seconds | 0 |
| Cache available | yes |

## Equations
Attempts = ceil(rate × (1 + extra/100)); capacity = workers × capacity per worker when available; queue next = max(0, queue + attempts − capacity). Default attempts 256/s, capacity 400/s, spare 144/s. Outage backlog 7680, ideal recovery 54 seconds. Duplicate injection represents an additional test delivery, not a new logical event.

## Scenarios

| Scenario | Expected result |
|---|---|
| Normal | Stable queue and balanced journal |
| Duplicate | No repeated logical effect |
| Gap | Incomplete watermark flagged |
| Evidence mismatch | Review record |
| Quorum loss | No authoritative writes |
| Worker outage | Backlog then recovery |
| Double rate | Queue grows |
| Cache unavailable | Durable read fallback |
| Projection delay | Stale label |

## Invariants
Per-asset debit equals credit; accepted event identity unique within run; projection watermark never skips a gap; no accepted write without quorum; review preserves original evidence. Reset clears only the isolated run. Display queue, watermark, accepted event count, duplicate count and discrepancy count. No runtime implementation is supplied.
