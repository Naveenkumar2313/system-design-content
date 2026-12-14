# CS-115 — Simulation specification

## Objective
Teach reproducible subscription billing and failure recovery with fictional data only. No live payment API, credentials or real money. This is an implementation specification, not a running simulator.

## Controls
| Control | Default | Range / options |
|---|---:|---|
| Workflow arrival attempts/s | 52 | 0–200 |
| Workflow workers | 4 | 0–16 |
| Worker throughput/s | 25 | 1–100 |
| Outage duration seconds | 30 | 0–300 |
| Renewal burst | 400000 | 0–1000000 |
| Invoice workers | 8 | 1–32 |
| Invoice throughput/s | 10 | 1–50 |
| Usage grace minutes | 60 | 0–1440 |
| Usage quantity | 1700 | 0–10000 |
| Duplicate usage replay | off | on/off |
| Collection outcome | success | success/definitive failure/unknown |
| Quorum available | yes | yes/no |

## Model
Use one-second ticks, integer queue counts, deterministic event ordering and a fixed seed if randomness is introduced. Queue next = max(0, queue + arrivals - capacity). Capacity is workers × throughput, zero during outage. Default backlog 52 × 30 = 1560; spare capacity 100 − 52 = 48; recovery ceil(1560/48) = 33 seconds. If spare capacity is nonpositive, recovery is not finite under constant load. Renewal burst completion is ceil(burst/(invoice workers × throughput)) seconds, conditional on complete evidence; default 5000 seconds. Queue attempts are not unique financial effects.

Rating example: graduated usage cost = 2 × min(max(q−1000,0),500) + max(q−1500,0). Default 1200 units. Base 6000, base discount 600, subtotal 6600, synthetic tax 330, total 6930. Use exact decimal arithmetic and signed half-up rounding. Proration fixture: old 3000, new 6000, 10 of 30 days remaining, net 1000. Keep this separate from the rating fixture.

## Scenarios
| Scenario | Setup | Acceptance |
|---|---|---|
| Normal | Defaults, complete evidence | One invoice, total 6930, one confirmed allocation |
| Duplicate scheduler | Replay same cycle | Same regular invoice identity |
| Duplicate usage | Replay same source event | Quantity unchanged; changed hash rejected |
| Late usage | Event arrives after finalized snapshot | Linked adjustment; original unchanged |
| Upgrade | Proration fixture | Net adjustment 1000 |
| Unknown collection | Timeout then delayed confirmation | No new attempt while unknown; one allocation |
| Cancellation race | Cancel before new authorization | New attempt blocked; in-flight outcome resolved |
| Quorum loss | Disable quorum | No new authoritative writes |
| Outage and overload | 30s outage then restore; separately set arrival 120 | Backlog 1560, recovery 33s; overload grows 20/s |

## UI and acceptance
Show contract timeline, price versions, usage watermark, invoice lines, collection state, queue depth, oldest eligible age and invariant panel. Allow step, run, pause and reset; reset restores fixtures and seed. Distinguish blocked cycles from overdue eligible cycles. Display explicit errors rather than silently changing inputs. Test each scenario independently and in replay. Assertions: one regular invoice per cycle, finalized line hash unchanged, duplicate usage has no effect, invoice totals equal rounded lines, no new attempt during UNKNOWN, unique confirmed allocation, no stale-epoch commit. No actual runtime tests have been performed.
