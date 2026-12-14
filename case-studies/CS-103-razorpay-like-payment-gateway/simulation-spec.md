# CS-103 — Simulation Specification

Synthetic-only simulation; no live financial transactions. One-second ticks. Separate financial state and notification queue.

| Control | Default | Range |
|---|---:|---|
| Events/day | 24000000 | 0–48000000 |
| Peak multiplier | 5 | 1–10 |
| Extra attempt ratio | 0.10 | 0–0.5 |
| Workers | 8 | 0–32 |
| Capacity per worker/sec | 250 | 1–500 |
| Outage duration/sec | 30 | 0–120 |
| Order amount/paise | 100000 | 1–1000000 |
| Refund amount/paise | 30000 | 1–1000000 |
| Rail | immediate debit | card / immediate debit / net banking |
| Provider result | success | success / definitive failure / unknown |
| Duplicate operation | false | true / false |
| Valid ownership | true | true / false |

Unique jobs = ceil(events/day × peak / 86400); attempts = ceil(unique jobs × (1 + extra ratio)); capacity = workers × worker rate (zero during outage). Processed = min(backlog + attempts, capacity); next backlog = backlog + attempts − processed. Default 1389 unique, 1528 attempts, 2000 capacity, 472 spare. Outage backlog 45840; recovery ceil(45840/472)=98 seconds. If capacity <= arrivals and backlog > 0, no finite recovery. Model counts attempt jobs rather than unique events.

Financial state: CREATED, SUBMITTED, UNKNOWN, AUTHORIZED (card only), CAPTURED, FAILED. A synthetic confirmed immediate debit transitions directly to CAPTURED. Unknown requires reconciliation evidence; no second attempt while unresolved. Card capture requires authorization. Duplicate operation returns original result; changed payload conflicts. Refund reservations plus completed refunds cannot exceed captured amount. Invalid ownership prevents mutation. Journal debit equals credit in each currency. Webhook delivery does not change financial state.

| Scenario | Expected result |
|---|---|
| Normal | Backlog zero |
| Worker outage | 45840 backlog after 30 ticks; recovery 98 ticks |
| Double events | 3056 attempts/sec; queue grows at 1056/sec |
| Unknown provider | Pending reconciliation, no new charge |
| Duplicate capture | One journal |
| Definitive failure | No capture journal |
| Concurrent refunds | Two 60000 requests against 100000 cannot both reserve |
| Invalid ownership | No financial mutation |
| Late callback | Older state cannot regress captured payment |

UI: show queue depth, arrivals, processed jobs, worker capacity and recovery estimate. Separate panel shows order, rail, operation status, captured and reserved refund amounts, journal debit and credit totals. Use synthetic IDs. Reset restores defaults and clears all state. Pause and single-step must preserve tick determinism. Acceptance: queue conservation each tick, no negative backlog, balanced journals, no duplicate financial posting, no over-refund, no mutation under invalid ownership. These are specification tests, not executed application tests.
