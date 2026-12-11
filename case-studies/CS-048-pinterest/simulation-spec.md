# CS-048 — Simulation specification

## Goal
Teach durable image processing, duplicate suppression, visual retrieval and privacy enforcement using synthetic data. One tick = one simulated second. No real image inference or production traffic.

## Controls

| Control | Default | Range |
|---|---:|---|
| Pins per second | 116 | 0–500 |
| Jobs per Pin | 4 | 1–8 |
| Retry overhead | 10% | 0–50% |
| Workers | 12 | 0–50 |
| Attempts per worker/sec | 50 | 1–100 |
| Broker available | true | boolean |
| Workers available | true | boolean |
| Review approved | true | boolean |
| ANN available | true | boolean |
| Policy available | true | boolean |
| Candidate private/deleted | false | boolean |
| CDN byte hit ratio | 95% | 0–100% |

## Tick equations

Unique arrivals U = pins × jobs. Duplicate attempts D = ceil(U × retry fraction). Total A = U + D. Capacity C = workers × attempts per worker if available, otherwise 0. If broker unavailable, append A to outbox; otherwise release up to 2,000 pending attempts per tick in addition to new arrivals. Queue Q_next = max(0, Q + delivered attempts − C). Process FIFO up to C. Each attempt carries (pin_id, version, job_type); duplicates repeat existing identities and do not advance unique completion. Generate duplicates deterministically after their original attempts. Use integer IDs and stable ordering. Outbox release cap is a teaching assumption. No random arrivals.

Default U=464, D=47, A=511, C=600, spare=89. A 60-tick worker outage from empty queue creates 30,660 attempts; ceil(30,660/89)=345 ticks to drain with continuing arrivals. Double input gives U=928, D=93, A=1,021, backlog growth=421/tick. CDN origin bytes = 150 TB/day × (1−hit ratio).

## Publication and retrieval

DRAFT → PROCESSING → READY when all required unique jobs finish → PUBLISHED only with approval. REJECTED and DELETED are nonservable. For simplicity all configured jobs are required in the simulation; production text indexing may proceed without an embedding. Index publication is a separate tick event. Candidate score = 0.5 text + 0.3 visual + 0.2 explicit interest, each 0–1. Example (0.8,0.9,0.5) = 0.77. Filter private/deleted candidates and deny uncertain candidates if policy unavailable. ANN outage uses text candidates for hybrid queries; visual-only query returns unavailable. A save table keyed by board and Pin demonstrates duplicate suppression; repeated save leaves version unchanged.

## Scenarios and acceptance

| Scenario | Expected result |
|---|---|
| Normal 60 ticks | Queue remains zero |
| Worker outage 60 ticks | 30,660 queued; drain in 345 ticks |
| Broker outage 60 ticks | 30,660 in outbox; no loss; bounded replay |
| Double input | 421 additional queued attempts per tick |
| Duplicate completion | No second unique completion |
| Review pending | No publication |
| ANN outage | Safe text fallback or visual-only unavailable |
| Policy outage | Unverified candidate omitted |
| Private/deleted candidate | Never returned even with stale index |

## UI and testing

Display queue/outbox charts, attempts and unique completions separately, Pin state, board edge/version table, candidate score and policy decision, and origin bandwidth. Provide pause, step, reset and scenario presets. Reset clears state and restores defaults. Assert nonnegative queues, unique completion count never exceeds unique jobs, no publication before readiness/approval, no unauthorized result, and exact default arithmetic. The specification is not an implemented simulator; runtime acceptance tests remain pending.
