# CS-051 — Simulation Specification

Educational deterministic fluid model; no trained ML model or production latency claim. Use synthetic posts only.

| Control | Default | Range |
|---|---:|---|
| Requests/s | 11575 | 0–25000 |
| Lightweight candidates | 500 | 1–1000 |
| Main candidates | 100 | 1–500, capped by lightweight count |
| Main workers | 80 | 0–160 |
| Scores/s per main worker | 20000 | 1000–40000 |
| Feedback ingress/s | 121528 | 0–250000 |
| Feedback workers | 20 | 0–40 |
| Events/s per worker | 8000 | 1000–16000 |
| Outage duration s | 30 | 0–120 |
| Policy available | true | boolean |
| Feature compatible | true | boolean |
| Diversity enabled | true | boolean |

## Equations
Let R be requests/s, L lightweight count, M=min(main count,L), C=main workers × scores/s. Lightweight demand=R×L; fixed lightweight capacity=6,400,000 scores/s. Main demand=R×M. For eligible personalized requests, served=min(R,floor(C/M),floor(6400000/L)); remaining requests use chronological fallback. If features incompatible, personalized served=0. Policy unavailable excludes all uncertain candidates; synthetic fixture assumes all uncertain, so zero returned items. Feedback queue Q starts at zero; each second Q'=max(0,Q+ingress-capacity). During outage capacity=0. Default main demand 1,157,500; capacity 1,600,000; spare 442,500. Feedback capacity 160,000; spare 38,472; 30-second outage backlog 3,645,840; ideal recovery 95 seconds. If spare <=0 and backlog positive, recovery is unbounded.

## Ranking fixture
A=(.8,.5,.9,.1), B=(.7,.9,.6,.05), C=(.9,.4,.8,.4). Score=.6 usefulness+.2 freshness+.2 quality-.5 unwanted. Scores .71,.695,.58. A and B share author; C differs. D is deleted and excluded. Diversity on yields A,C,B; off A,B,C. Policy unavailable yields empty page. Use stable ID tie-break. Explicit chronological mode orders eligible items by timestamp then ID.

## Scenarios and acceptance
| Scenario | Expected |
|---|---|
| Normal | All 11575 requests personalized, queue zero |
| Main outage | All requests fallback |
| Double requests | 16000 personalized at most; lightweight cap reduces to 12800, remainder fallback |
| Feedback outage | 3645840 backlog after 30 s; drains in 95 s |
| Feature mismatch | Chronological fallback |
| Policy outage | No uncertain items returned |
| Diversity toggle | A,C,B versus A,B,C |
| Deleted candidate | D never returned |
| Duplicate feedback | Same event ID changes aggregate once |

## UI and tests
Show candidate funnel, main and lightweight utilization, personalized/fallback counts, queue chart, ranking cards and policy exclusions. Provide reset and single-second step. Test zero workers, zero ingress, capped main count, deterministic tie-break and queue conservation. Duplicate fixture uses a set of event IDs; fluid queue counts incoming events before deduplication. Do not represent simulated scores as real user predictions. No real personal data or external model needed.
