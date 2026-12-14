# CS-116 — Simulation specification

Local deterministic educational simulation; no live integrations, real credentials or operational detection rules.

| Control | Default | Range |
|---|---:|---|
| Assessment arrivals/s | 579 | 0–1000 |
| Inference replicas | 8 | 1–12 |
| Capacity per replica/s | 100 | 50–200 |
| Event arrivals/s | 1158 | 0–2500 |
| Delivery overhead % | 10 | 0–30 |
| Consumer workers | 8 | 0–16 |
| Capacity per worker/s | 200 | 50–400 |
| Outage seconds | 30 | 0–120 |
| Duplicate delivery toggle | off | on/off |
| Missing snapshot toggle | off | on/off |
| Model available toggle | on | on/off |
| Quorum available toggle | on | on/off |

Each one-second tick: attempts = ceil(event arrivals × (1 + overhead/100)); capacity = workers × capacity per worker (zero during outage); backlog = max(0, previous backlog + attempts − capacity). Assessment capacity = replicas × capacity per replica. If arrivals exceed capacity, record explicit overload, not fabricated recommendations. Recovery = ceil(backlog / spare capacity) when spare capacity is positive; otherwise no finite recovery under constant load. Default outage backlog 38,220 and recovery 118 seconds.

| Scenario | Acceptance criterion |
|---|---|
| Normal | Stable queue and one committed decision per synthetic request |
| Worker outage | Default backlog and recovery match equations |
| Double traffic | Queue grows when capacity is exceeded |
| Duplicate request | Same decision returned |
| Duplicate event | One logical review case |
| Missing snapshot | Explicit incomplete evidence |
| Model unavailable | Explicit unavailable or governed review |
| Concurrent review | Stale version rejected |
| Quorum loss | No authoritative mutation |

Use fixed synthetic confusion matrix TP=80, FN=20, FP=120, TN=9780; display precision 40%, recall 80%, false-positive rate 1.21%, accuracy 98.6%. No real scoring inputs or thresholds. Reset clears all state. Display queue length, unavailable count, duplicate count, review state and provenance. This is a specification, not an implemented application.
