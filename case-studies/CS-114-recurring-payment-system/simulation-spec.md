# CS-114 — Simulation specification

Offline synthetic model; no real provider integrations. One-second deterministic queue ticks.

| Control | Default | Range |
|---|---:|---|
| Obligation amount | 1000 | 1–10000 |
| Mandate limit | 1000 | 1–10000 |
| Mandate active | yes | yes/no |
| Notice satisfied | yes | yes/no |
| Maximum attempts | 2 | 1–5 |
| Job deliveries before overhead/sec | 112 | 0–1000 |
| Delivery overhead % | 10 | 0–100 |
| Workers | 4 | 1–20 |
| Capacity per worker/sec | 50 | 1–200 |
| Outage seconds | 30 | 0–120 |
| Mock outcome | success | success/unknown/definitive retryable failure |
| Quorum | available | available/unavailable |

Arrivals = ceil(base × (1 + overhead/100)); capacity = workers × capacity per worker, zero during outage. Q(t+1)=max(0,Q(t)+arrivals−capacity). Recovery = ceil(backlog/(capacity−arrivals)) if positive spare capacity, otherwise no finite recovery. Default 124 arrivals, 200 capacity, 3720 backlog, 49 seconds recovery.

State model: unique cycle, at most one unresolved attempt, at most one successful attempt. Authorization requires active mandate, satisfied notice, amount within limit, quorum, no cancellation and remaining attempt budget. Unknown outcome remains pending. Definitive retryable failure permits a new ordinal only after policy delay and fresh eligibility check. Success is terminal. Cancellation blocks new authorization but permits evidence resolution. Duplicate delivery uses same attempt ID. Unique success event feeds mock ledger.

| Scenario | Acceptance criterion |
|---|---|
| Normal | One successful attempt and one success event |
| Duplicate cycle/delivery | One occurrence and same attempt ID |
| Unknown outcome | No new attempt until definitive evidence |
| Definitive retryable failure | New ordinal only after eligibility and delay |
| Cancellation race | No new authorization after cancellation commit |
| Notice or limit failure | No attempt created |
| Duplicate success | One success event and unchanged amount |
| Quorum loss | No new authoritative mutation |
| Worker outage/overload | 3720 backlog, 49s recovery; doubled base exceeds capacity |

Display state timeline, queue depth, attempts, consent, notice, cancellation, success event count and invariant violations. Reset clears all state. Specification only; implementation and runtime testing are not included.
