# CS-117 — Simulation specification

Offline synthetic model; no real cards or financial connections.

| Control | Default | Range |
|---|---:|---|
| Confirmed authorization | 10000 | 0–100000 |
| Capture A | 7000 | 1–100000 |
| Capture B | 4000 | 1–100000 |
| Release request | 3000 | 0–100000 |
| Events/sec | 579 | 0–2000 |
| Delivery overhead % | 10 | 0–100 |
| Workers | 8 | 1–30 |
| Capacity per worker | 100 | 1–200 |
| Outage seconds | 30 | 0–120 |
| Capture evidence | success | success/unknown/failure |
| Clearing evidence | matched | matched/mismatch/late |
| Quorum | available | available/unavailable |

Attempts = ceil(events × (1 + overhead/100)); capacity = workers × capacity per worker, zero during outage. Q(t+1)=max(0,Q(t)+attempts−capacity). Recovery = ceil(backlog/(capacity−attempts)) if spare capacity positive; otherwise no finite recovery under steady load. Defaults: 637 attempts/s, 800 capacity, 19110 backlog, 118 seconds recovery.

Available = authorized − reserved − captured − released. Reserve atomically only when amount <= available and quorum available. Success converts reserved to captured once; definitive failure removes reservation; unknown retains it. Release only unused capacity with confirmed evidence. Clearing and settlement update separate stage records. Duplicate operation identity returns original record; mismatched payload rejected.

| Scenario | Acceptance criterion |
|---|---|
| Normal | A succeeds, captured 7000, release 3000, available zero |
| Concurrent capture | B rejected while A reserved |
| Duplicate request | Same operation ID, unchanged counters |
| Unknown response | Reservation remains 7000 |
| Definitive failure | Reservation released once |
| Duplicate success | Captured remains 7000 |
| Clearing mismatch | Exception visible, capture unchanged |
| Quorum loss | No authoritative mutations |
| Worker outage/overload | Default backlog 19110 and recovery 118s; doubled events exceed capacity |

Display timeline, counters, queue depth, stage evidence and invariant status. Reset clears synthetic state. Check nonnegative counters and sum <= authorized after every transition. Specification only; no runtime implementation included.
