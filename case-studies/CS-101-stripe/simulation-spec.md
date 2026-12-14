# CS-101 — Simulation Specification

Synthetic data only; one-second ticks. No real payment operations.

| Control | Default | Range |
|---|---:|---|
| Unique webhook jobs/s | 1737 | 0–10000 integer |
| Extra attempt fraction | 0.10 | 0–1 |
| Workers | 10 | 1–100 integer |
| Capacity/worker/s | 250 | 1–1000 integer |
| Outage seconds | 30 | 0–300 integer |
| Capture amount cents | 10000 | 1–100000 integer |
| Fee cents | 300 | 0–capture amount |
| Refund amount cents | 2000 | 1–capture amount |
| Duplicate capture | off | on/off |
| Processor outcome | success | success/failure/unknown |
| Duplicate event | off | on/off |
| Valid ownership | yes | yes/no |

A=ceil(jobs×(1+extra)); C=workers×capacity; outage C=0. Qnext=max(0,Q+A−C); completed=min(Q+A,C). Defaults A=1911, C=2500, spare=589, backlog=57330, recovery=98 ticks. Recovery undefined if C≤A. Use decimal arithmetic.

State panel starts authorized with no journal. Valid owner reserves capture and creates stable operation. Success posts debit receivable amount, credit merchant pending amount minus fee and credit fee revenue; failure releases reservation; unknown remains pending. Reconciliation may resolve unknown with explicit synthetic evidence. Duplicate requests return existing operation. Refund reservation allowed only after capture and if reserved plus refunded plus requested ≤ captured. Confirmed refund posts balanced journal under stated fee policy; duplicate event cannot post again. Queue and state panel are independent demonstrations.

| Scenario | Acceptance |
|---|---|
| Normal queue | Q stays zero |
| Worker outage | 57330 backlog; drains in 98 ticks |
| Double jobs | A=3822; Q grows 1322/tick |
| Duplicate capture | one operation and journal |
| Unknown outcome | pending; no capture journal until evidence |
| Definitive failure | no capture journal |
| Refund race | total reserved plus refunded ≤ captured |
| Duplicate event | no duplicate journal |
| Invalid ownership | no mutation |

UI: show queue, capacity, state timeline, journal entries and invariant indicators. Reset clears state; step advances one tick; pause stops progression. Assert queue conservation, balanced journals per currency, unique operation posting and refund bound. Runtime implementation and tests pending.
