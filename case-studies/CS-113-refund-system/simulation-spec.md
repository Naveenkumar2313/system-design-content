# CS-113 — Simulation specification

Synthetic, offline educational model; no real financial integrations. Use integer units and deterministic one-second queue ticks.

| Control | Default | Range |
|---|---:|---|
| Captured amount | 10000 | 1–100000 |
| Initial refunded | 0 | 0–captured |
| Request A | 3000 | 1–100000 |
| Request B | 5000 | 1–100000 |
| Request C | 3000 | 1–100000 |
| Jobs/sec | 232 | 0–1000 |
| Retry overhead % | 10 | 0–100 |
| Workers | 4 | 1–20 |
| Capacity per worker | 100 | 1–200 |
| Outage seconds | 30 | 0–120 |
| Partner outcome | success | success/unknown/definitive failure |
| Quorum | available | available/unavailable |

Attempts = ceil(jobs × (1 + overhead/100)); capacity = workers × capacity per worker, or zero during outage. Q(t+1)=max(0,Q(t)+attempts−capacity). Recovery = ceil(backlog/(capacity−attempts)) when spare capacity positive; otherwise no finite recovery under constant load. Default attempts 256, capacity 400, backlog 7680, recovery 54 seconds.

Financial model: available = captured − reserved − refunded. Atomically reserve only if amount <= available and quorum available. Stable key maps to canonical payload and refund ID. Success converts reservation to refunded once; definitive failure releases once; unknown changes neither. Ledger event ID unique per confirmed refund. Accounting receipt changes accounting status only.

| Scenario | Acceptance criterion |
|---|---|
| Normal | A succeeds; refunded 3000, available 7000 |
| Concurrent requests | A and B reserve; C rejected; available 2000 |
| Duplicate request | Same ID and unchanged counters |
| Unknown outcome | Reservation retained |
| Definitive failure | Reservation released once |
| Duplicate success | Single financial effect and ledger event |
| Ledger outage | Success retained; accounting pending until replay |
| Quorum loss | No new reservation or terminal mutation |
| Worker outage/overload | Default backlog 7680; recovery 54s; doubled jobs exceed capacity |

Display counters, state timeline, queue depth, attempts, capacity, accounting status and invariant checks. Reset clears all synthetic state. Reject invalid initial refunded values. Tests must check nonnegative counters and reserved + refunded <= captured after every transition. Specification only; implementation and runtime tests are not included.
