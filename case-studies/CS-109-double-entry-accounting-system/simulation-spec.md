# CS-109 — Simulation specification

Educational deterministic model; no real funds or external integrations. One tick = one second. Initial queue zero, book OPEN, epoch 1. Story journals are synthetic.

| Control | Default | Range/options |
|---|---|---|
| Journal arrival rate | 174/s | 0–600 |
| Retry allowance | 10% | 0–50% |
| Worker count | 4 | 0–12 |
| Worker capacity | 75/s | 1–150 |
| Outage duration | 30 s | 0–120 |
| Traffic multiplier | 1 | 1–3 |
| Debit amount | 100 | 1–1000 |
| Credit amount | 100 | 1–1000 |
| Economic key mode | new | new/replay/changed |
| Period state | OPEN | OPEN/CLOSING/CLOSED |
| Request epoch | 1 | 0–2 |
| Failure mode | none | none/precommit/lost response |

Attempts = ceil(arrival × multiplier × (1 + retry allowance)); capacity = workers × worker capacity; queue_next = max(0, queue + attempts − capacity). During outage capacity is zero. Default attempts 192, capacity 300, spare 108; 30-second backlog 5760; recovery 54 ticks. Queue represents attempt-equivalent workload, not distinct journals.

Posting transition: check existing key and hash first; matching replay returns original ID. For new keys require current epoch, OPEN period, positive balanced lines and approved payload. Precommit failure changes nothing; lost response commits but hides acknowledgment. Projection deduplicates event IDs and advances only contiguous watermark. Close records cutoff under period guard and publishes only after reconciliation and complete projection. Correction creates a new linked balanced journal in an authorized open period.

| Scenario | Steps | Acceptance |
|---|---|---|
| Normal | Default controls; post balanced journal | Queue zero; one journal |
| Worker outage | Capacity zero for 30 ticks; restore | Backlog 5760; drains in 54 ticks |
| Overload | Multiplier 2 | Attempts 383 > 300; queue grows 83/tick |
| Duplicate | Replay committed key | Count and totals unchanged |
| Unbalanced | Debit 100, credit 90 | Reject; no mutation |
| Lost response | Commit then retry same key | One journal only |
| Close race | Serialize posting and close in both orders | Post before cutoff or reject |
| Correction | Post linked inverse in open period | Original preserved; totals offset |
| Stale leader | Request epoch 0 | Reject new posting |

Display authoritative journals, debit/credit totals, period state, cutoff, report watermark, queue and event log. Reset restores initial state. Assertions: equal debit/credit per journal; no duplicate economic key; no ordinary post after cutoff; report watermark cannot skip gaps. No implementation or runtime test is claimed.
