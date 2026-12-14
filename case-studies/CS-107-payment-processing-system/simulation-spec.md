# CS-107 — Simulation specification

Educational deterministic model only; no real payments, credentials or external connections. Queue and financial state are independent panels.

## Controls

| Control | Default | Range / options |
|---|---:|---|
| Unique notification jobs/s | 1389 | 0–4000 integer |
| Retry overhead percent | 10 | 0–100 integer |
| Worker count | 8 | 0–32 integer |
| Attempts per worker/s | 250 | 1–500 integer |
| Outage duration seconds | 30 | 0–120 integer |
| Simulation duration seconds | 180 | 1–600 integer |
| Capture amount | 100 | 1–10000 fictional units |
| Refund A | 70 | 1–10000 units |
| Refund B | 50 | 1–10000 units |
| Partner outcome | success | success / decline / unknown |
| Replay count | 1 | 1–10 integer |
| Ownership valid | true | true / false |

## Queue model

Use one-second ticks. A = ceil(unique jobs × (1 + retry percent/100)); C = workers × attempts per worker, or zero during outage. Start Q=0. Completed=min(Q+A,C); Q_next=Q+A-completed. Track cumulative arrivals, completions and backlog. Outage starts at tick zero for the outage scenario; otherwise duration is zero. Recovery estimate ceil(backlog/(C-A)) only if C>A. Defaults: A=1528, C=2000, spare=472, outage backlog=45840, recovery=98 seconds. This is an attempt-equivalent fluid model, not a retry scheduler.

## Financial model

Start with authorized payment and zero journals. Commands carry stable IDs; replay returns the existing result. Capture claims one slot, success posts a balanced journal, decline releases slot subject to authorization validity, unknown retains slot. Refunds require confirmed capture and reserve against remaining amount. Resolve unknown only with synthetic authoritative evidence. Settlement import identity is unique. Invalid ownership rejects mutations. Display operation state, journal count, debit and credit totals, confirmed and reserved refunds, settlement allocations and queue metrics. Use integer amounts. Assert debit=credit per journal, confirmed+reserved refunds <= captured amount, one capture journal, unique settlement allocation and queue conservation after each step.

## Scenarios and acceptance tests

| Scenario | Inputs / action | Expected result |
|---|---|---|
| Normal | defaults, no outage | queue stays zero |
| Worker outage | 30 seconds outage | 45840 backlog, clears after 98 restored ticks |
| Overload | 2778 unique jobs/s, no outage | 3056 attempts/s, queue grows 1056/tick |
| Duplicate capture | replay same successful command twice | one capture journal |
| Unknown capture | partner unknown | pending, no capture journal, slot retained |
| Declined capture | partner decline | no capture journal |
| Concurrent refunds | capture 100, reserve 70 then 50 | first accepted, second rejected |
| Clearing replay | import same confirmed record twice | one allocation |
| Invalid ownership | ownership false, submit capture | no mutation |

Reset restores defaults and clears all state. Show why each rejected action failed. Do not treat queue completion as payment confirmation. Test zero workers, zero arrivals, exact capacity, invalid amounts and replay with changed payload. The specification is not an implemented simulator.
