# CS-105 — Simulation Specification

Synthetic educational model; no real funds or provider connections. Separate financial state machine from notification queue.

## Controls

| Control | Default | Range/options |
|---|---:|---|
| Unique events/s | 1158 | 0–5000 |
| Extra attempts percent | 10 | 0–100 |
| Worker count | 6 | 0–30 |
| Worker capacity/s | 250 | 1–1000 |
| Outage duration seconds | 30 | 0–120 |
| Initial A balance | 100 | 0–10000 |
| Initial B balance | 0 | 0–10000 |
| First amount | 80 | 1–10000 |
| Second amount | 40 | 1–10000 |
| Provider outcome | unknown | success/failure/unknown |
| Duplicate request | false | true/false |
| Valid ownership | true | true/false |

## Deterministic rules

At each one-second tick, arrivals = ceil(unique rate × (1 + extra percent/100)); capacity = workers × worker capacity (zero during outage); processed = min(previous backlog + arrivals, capacity); backlog = previous backlog + arrivals − processed. Default arrivals 1274, capacity 1500, spare 226. Outage backlog 38220, recovery ceil(38220/226) = 170 seconds. If capacity is no greater than arrivals, no finite recovery is predicted for positive backlog.

Financial commands execute in a deterministic serial order representing atomic commits. Check ownership, wallet status, amount, currency, idempotency and available funds before mutation. A duplicate returns the stored result. A transfer debits A and credits B atomically. A hold reduces available but not posted. Capture consumes hold and posts journal; release only removes hold. Unknown withdrawal retains hold. No queue tick changes money.

## Scenarios

| Scenario | Expected result |
|---|---|
| Normal | Queue stays zero from empty |
| Worker outage | 38220 backlog, recovery 170 seconds |
| Double event rate | 2548 arrivals/s, growth 1048/s |
| Concurrent debits | 80 succeeds first, 40 rejected, A=20 B=80 |
| Duplicate transfer | One journal, A=20 B=80 |
| Capture/expiry race | Exactly one terminal transition |
| Unknown withdrawal | A posted 100, held 80, available 20 |
| Definitive withdrawal failure | A posted 100, held 0, available 100 |
| Invalid ownership | No new journal or hold |

Reset state between scenarios. Display balances, holds, operation IDs, journal lines, queue depth and processed attempts. Assert nonnegative available balance, held equals active reservations, balanced journals, unique posting per operation/type, conserved internal liability and queue conservation. Show explicit pending state and explain that notification delivery is not financial confirmation. This is a specification, not a running implementation.
