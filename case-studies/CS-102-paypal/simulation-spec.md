# CS-102 — Simulation Specification

## Purpose
Synthetic wallet and notification queue; no real funds or credentials. Integer minor units. One-second queue ticks.

| Control | Default | Range |
|---|---:|---|
| Unique events/s | 1737 | 0–5000 |
| Extra attempt fraction | 0.10 | 0–0.5 |
| Workers | 10 | 0–40 |
| Worker rate/s | 250 | 1–1000 |
| Outage duration/s | 30 | 0–120 |
| Starting wallet | 100 | 0–10000 |
| First debit | 80 | 1–10000 |
| Second debit | 40 | 1–10000 |
| Hold duration/ticks | 5 | 1–60 |
| Duplicate request | off | on/off |
| Provider outcome | unknown | confirmed/failed/unknown |
| Valid owner | yes | yes/no |

A = ceil(unique × (1 + extra)); C = workers × rate, or zero during outage. Qnext = max(0,Q + A − C); processed = min(Q + A,C). Default A=1911, C=2500, spare=589. Outage backlog=57330, recovery=98 seconds. If C ≤ A, backlog cannot drain under constant load.

Wallet state: posted, held, available=posted−held; require available ≥ 0. Reserve only if amount ≤ available. Capture atomically consumes hold and posts balanced debit/credit; release consumes hold without journal. Duplicate operation keys return prior result; conflicting payload rejected. Unknown provider result retains hold. Invalid ownership rejects mutations. Queue state never changes wallet state.

| Scenario | Expected result |
|---|---|
| Normal | Queue remains zero |
| Worker outage | 57330 backlog; drains in 98 ticks |
| Double traffic | A=3822, queue grows 1322/tick |
| Concurrent debits | At most one of 80 and 40 succeeds from 100 |
| Duplicate transfer | One journal |
| Capture versus expiry | One terminal transition |
| Unknown withdrawal | Hold retained |
| Definitive withdrawal failure | Hold released |
| Invalid ownership | No mutation |

Display wallet balances, active holds, operation states, journal lines, queue depth, throughput and recovery time. Provide reset to defaults, deterministic event order and step/run controls. Assert queue conservation, balanced journals per currency, nonnegative available balances, one journal per operation and one terminal hold transition. Implementation and runtime tests remain pending.
