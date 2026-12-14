# CS-100 — Simulation Specification

Educational deterministic simulation; no production benchmark. One-second ticks; synthetic records only.

| Control | Default | Range |
|---|---:|---|
| Review mutations/s | 58 | 0–1000 integer |
| Extra attempt fraction | 0.10 | 0–1 |
| Workers | 4 | 1–100 integer |
| Capacity/worker/s | 25 | 1–1000 integer |
| Outage duration/s | 30 | 0–300 integer |
| Summary reads/s | 5788 | 0–50000 integer |
| Summary cache hit fraction | 0.95 | 0–1 |
| Initial stars | 4 | 1–5 integer |
| Edited stars | 5 | 1–5 integer |
| Duplicate event toggle | off | on/off |
| Reverse delivery toggle | off | on/off |
| Visibility authority available | yes | yes/no |

## Equations
A = ceil(mutations × (1 + extra fraction)); C = workers × capacity; during outage C = 0. Qnext = max(0,Q + A − C); completed = min(Q + A,C). Start Q=0. Origin summary reads = ceil(reads × (1 − hit fraction)), using decimal arithmetic. Recovery = ceil(backlog/(C−A)) only when C>A. Default A=64, C=100, spare=36, outage backlog=1920, recovery=54 seconds. No claim of actual worker throughput.

## State model
Review R begins unpublished at version 0. Approve emits v1 with initial stars; approve edit emits v2 with edited stars; hide emits v3 with null. Projector starts with applied version 0 and null contribution. For each event, if version <= applied version ignore; otherwise atomically subtract old non-null contribution, add new non-null contribution, set applied version. Maintain five integer buckets. Count=sum buckets; average=sum(i×bucket_i)/count or null if zero. Helpful vote is a separate boolean keyed by voter/review. Rejected edit leaves public state unchanged. Final list check excludes hidden reviews and all uncertain candidates when authority unavailable.

| Scenario | Input | Acceptance |
|---|---|---|
| Normal queue | defaults, no outage | Q remains zero |
| Worker outage | 30 seconds | Q=1920; drains in 54 ticks |
| Overload | mutations=100 | A=110; Q grows 10/tick |
| Edit | v1=4 then v2=5 | only one five-star contribution |
| Duplicate | deliver v2 twice | count remains one |
| Reverse delivery | v3,v2,v1 | count zero; applied version 3 |
| Rejected edit | approve v1 then reject draft | four-star contribution remains |
| Helpful vote | set true twice | one vote; histogram unchanged |
| Visibility outage | cached published candidate | no uncertain review returned |

## UI and testing
Show queue depth, arrival/capacity lines, origin reads, authoritative versus projected histogram, event timeline, applied version and invariant indicators. Reset restores all defaults and clears events. Step advances exactly one tick; run repeats ticks; pause stops progression. Display no recovery estimate when capacity is insufficient. Assert queue conservation, nonnegative buckets, one contribution per review and monotonic applied version. Compare histograms after all events drain; temporary lag is allowed. The state panel and queue model are independent demonstrations, not a coupled production simulator. Implementation and runtime tests are pending.
