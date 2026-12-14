# CS-108 — Simulation Specification

Educational deterministic model only; no real financial connections. One-second queue ticks, integer fictional currency units. Initial queue zero, four workers, 100 attempts per worker per second. Journal state and queue state are independent.

## Controls

| Control | Default | Range / options |
|---|---:|---|
| Unique events/s | 232 | 0–1000 integer |
| Retry allowance | 10% | 0–50% |
| Worker count | 4 | 0–20 integer |
| Attempts/worker/s | 100 | 1–500 integer |
| Outage duration | 30 s | 0–120 s |
| Capture amount | 100 | 1–10000 units |
| Fee | 3 | 0–capture amount |
| Duplicate event | off | on/off |
| Changed replay payload | off | on/off |
| Inject precommit failure | off | on/off |
| Lose commit response | off | on/off |
| Valid leadership epoch | yes | yes/no |

## Model

A = ceil(unique events × (1 + retry allowance)); C = workers × attempts per worker, or zero during outage. Each tick: processed = min(queue + A, C); next queue = queue + A − processed. At defaults A=256, C=400, spare=144. After 30 outage ticks queue=7680; recovery takes ceil(7680/144)=54 ticks. This is attempt-equivalent workload, not a count of unique journals. Queue events are synthetic aggregate traffic; the separate accounting panel models individual journals.

For the accounting panel start all balances at zero. Capture posts debit receivable amount, credit payable amount minus fee, credit revenue fee (omit zero-value entries). Settlement and payout are separate explicit scenario steps. Reject nonpositive amounts, invalid fee, unequal debit/credit totals and stale leadership. Atomic commit changes journal list, economic key map, account totals and outbox together. Identical replay returns original ID; changed payload conflicts. A failed precommit leaves all state unchanged. Lost response hides acknowledgment but does not undo commit. A correction reverses a selected journal once using a new unique key. Projection delivery applies each journal ID at most once; display lag separately.

## Scenarios and acceptance criteria

| Scenario | Setup | Expected result |
|---|---|---|
| Normal | Defaults; capture, settle, payout | Queue zero; cash and revenue 3, payable and receivable zero |
| Outage | Zero capacity for 30 ticks | Queue 7680; drains in 54 ticks |
| Overload | Unique events 464/s | A=511; queue grows 111/tick |
| Duplicate | Replay same capture | One journal, unchanged balances |
| Changed replay | Same key, different amount | Conflict, no mutation |
| Rollback | Inject precommit failure | No journal, balances or outbox change |
| Lost response | Commit then hide response; retry | Original ID, one journal |
| Correction | Reverse capture before settlement | New linked journal, net zero balances, original retained |
| Stale leader | Invalid epoch | No new posting |

## UI and checks

Show five architecture stages, queue chart, journal table, debit and credit totals, authoritative and projected balances, and event trace. Reset restores initial state and default controls. Use deterministic ordering and no network. Assert nonnegative queue, queue conservation, balanced journals, unique economic keys, atomic rollback and immutable original entries. Projection replay must not change totals twice. A stale view must be labeled. This specification is not implemented or runtime-tested.
