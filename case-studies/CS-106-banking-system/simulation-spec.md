# CS-106 — Simulation Specification

Educational deterministic simulator; no real accounts, credentials, integrations or money. This is a specification, not an implemented application.

## Controls

| Control | Default | Range |
|---|---:|---|
| Unique notification arrivals/s | 1158 | 0–3000 |
| Retry overhead | 10% | 0–50% |
| Workers | 6 | 0–20 |
| Attempts/worker/s | 250 | 1–500 |
| Outage duration (s) | 30 | 0–120 |
| Initial payer units | 100 | 0–1000 |
| Initial recipient units | 20 | 0–1000 |
| Transfer amount | 30 | 1–1000 |
| Second debit amount | 80 | 1–1000 |
| External outcome | Unknown | Success/failure/unknown |
| Interest replay count | 2 | 1–10 |
| Valid authority epoch | Yes | Yes/no |

## Model

Use one-second ticks. A = ceil(unique arrivals × (1 + retry overhead)); C = workers × attempts per worker (zero during outage); served = min(Q + A,C); Qnext = Q + A - served. Q counts attempt-equivalents, not unique events. Default A=1274, C=1500, spare=226. After 30 outage ticks Q=38220; drain in 170 ticks. If C <= A, no finite drain time exists while arrivals continue. Use integer money units, atomic transitions, and a map from operation ID to request hash and result. Reject changed payload under same key. No-overdraft balance = posted minus held; reserve only if sufficient available; capture consumes hold and posts balanced entries; definitive failure releases hold; unknown retains hold. For interest, fixed synthetic accrual of one unit per period; duplicate period submission does not post twice. Invalid epoch rejects new financial mutations.

## Scenarios and acceptance criteria

| Scenario | Expected result |
|---|---|
| Normal operation | Q remains zero; transfer 30 yields 70 and 50 |
| Worker outage | Q reaches 38220 after 30 ticks; drains in 170 |
| Double traffic | A=2548; queue grows 1048 per tick |
| Concurrent debits | From 100, two distinct 80-unit debits: only one succeeds |
| Duplicate transfer | Same key and payload yields one journal |
| Unknown withdrawal | Reserve 30 from 100; posted 100, held 30, available 70 |
| Definitive withdrawal failure | Release hold; posted and available 100 |
| Interest replay | One unit credited once for the same period |
| Invalid authority | No new journal or balance mutation |

## UI and tests

Show separate panels for authoritative accounts, holds, journal entries, operation state, and notification queue. Provide reset, single-step and run/pause controls. Label all values synthetic. Display per-tick arrivals, service, queue and oldest age if tracked using FIFO cohorts. Assert queue conservation, balanced journals, nonnegative available funds, unique operation posting and no mutations under invalid authority. Test boundary cases: zero workers, zero arrivals, exact available balance, duplicate changed payload, unknown outcome followed by confirmation, and repeated interest period. Reset clears all state. Do not claim runtime verification until implemented and tested.
