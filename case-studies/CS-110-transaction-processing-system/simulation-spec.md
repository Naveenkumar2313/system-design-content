# CS-110 — Simulation specification

Educational synthetic quota model; no external services or real funds. Proposed implementation contract, not executable software.

| Control | Default | Range |
|---|---:|---|
| Logical requests/s | 580 | 0–2000 |
| Cross-shard fraction | 0.10 | 0–1 |
| Participants per distributed request | 2 | 2–4 |
| Event retry fraction | 0.10 | 0–1 |
| Workers | 4 | 0–20 |
| Attempts per worker/s | 200 | 1–500 |
| Outage duration (s) | 30 | 0–120 |
| Initial A | 100 | 0–1000 |
| Initial B | 20 | 0–1000 |
| Move quantity | 30 | 1–1000 |
| Failure mode | none | none, before decision, after decision, no vote |
| Quorum available | true | true/false |

Participant rate = R × (1−f+f×n). Event work = R × (1+r). Capacity = workers × worker rate, zero during outage. At each one-second tick queue = max(0, queue + event work − capacity). Use fractional work internally; round only display. Baseline event work 638/s, capacity 800/s, outage backlog 19,140, recovery ceil(19140/162)=119 seconds. Model assumes all arrivals commit for queue sizing; correctness scenarios are separate deterministic operations.

| Scenario | Expected result |
|---|---|
| Baseline | Queue remains zero; A=70, B=50 after move |
| Worker outage | Backlog 19,140; drains in 119 seconds |
| Double traffic | Queue grows 476 attempts/s |
| Duplicate operation | One committed effect and event |
| Concurrent moves 30 and 80 | At most one succeeds; total remains 120 |
| No vote | Durable abort; original values unchanged |
| Crash before decision | Pending until authority recovers; no unilateral abort |
| Crash after commit decision | Replay commit; never abort |
| Quorum loss | No new durable decision or unsafe write |

Display operation ID, participant votes, durable decision, applied acknowledgments, committed snapshot, event count, queue depth and oldest pending age. Reset state and use fixed scenario ordering. Assert conservation, nonnegative values, immutable decisions, unique operation effect and event only after finalization. Do not expose partial application as a committed snapshot. Test duplicate payload mismatch separately as a rejection. Accessibility: keyboard controls, textual state labels, no color-only signals.
