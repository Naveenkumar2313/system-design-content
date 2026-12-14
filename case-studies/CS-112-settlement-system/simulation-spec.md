# CS-112 — Simulation Specification

Educational synthetic model only. No real payment connection. Deterministic integer arithmetic.

| Control | Default | Range |
|---|---:|---|
| A balance | 100 | 0–1000 |
| B balance | 100 | 0–1000 |
| C balance | 100 | 0–1000 |
| A to B | 100 | 1–1000 |
| B to C | 70 | 1–1000 |
| C to A | 40 | 1–1000 |
| Mode | NET | NET/GROSS |
| Event arrivals/s | 348 | 0–1000 |
| Retry fraction | 0.1 | 0–0.5 |
| Workers | 6 | 0–20 |
| Worker rate/s | 100 | 1–200 |
| Outage seconds | 30 | 0–120 |

Buttons: reset, freeze, attempt settlement, replay same batch, inject lost response, restore quorum. Fault buttons are scenario actions rather than workload controls. Gross mode processes listed obligations in order, stopping at the first unfunded obligation; each committed member is final independently. Net mode commits all or none. Stable IDs and immutable membership are retained across retry. Net positions = incoming minus outgoing; require sum zero and every resulting balance >= 0. Queue attempts = ceil(arrivals × (1+retry fraction)); capacity = workers × rate; Q(t+1)=max(0,Q(t)+attempts−capacity), capacity zero during outage. Drain time = ceil(backlog/(capacity−attempts)) when spare capacity positive, otherwise no finite drain. Queue is independent of ledger state.

| Scenario | Expected result |
|---|---|
| Normal net | 40,130,130; one journal |
| Normal gross | 40,130,130; three journals |
| A balance 50, net | No balance mutation; waiting |
| Duplicate batch | Original journal returned |
| Lost response | Final journal recovered by ID |
| Corrupt vector | Reject before commit |
| Quorum loss | No new financial writes |
| Worker outage | 11,490 backlog, 53s ideal drain |
| Double arrivals | 766 attempts/s, queue grows 166/s |

Display balances, signed positions, membership, journal count, state, queue length and conservation indicator. Test sum of balances before/after, nonnegative balances, unique journal per batch, immutable membership and no final state before commit. A replay after finality cannot change balances. Reset restores initial synthetic state. This is a specification, not implemented software.
