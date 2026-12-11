# CS-042 — Simulation Specification

## Goal
Teach write amplification, hybrid feed retrieval, queue recovery, cache pressure and privacy filtering with deterministic one-second ticks. Synthetic counts only; no real user data or production latency claims.

## Controls
| Key | Default | Range |
|---|---:|---|
| post_rps | 579 | 0–5000 |
| ordinary_pct | 90 | 0–100 |
| recipients | 200 | 1–1000000 |
| workers | 70 | 0–200 |
| failed_workers | 0 | 0–workers |
| worker_capacity | 2000 | 1–10000 |
| duplicate_pct | 10 | 0–100 |
| feed_rps | 28936 | 0–100000 |
| candidates_per_read | 100 | 1–500 |
| cache_hit_pct | 90 | 0–100 |
| denied_pct | 5 | 0–100 |
| policy_available | true | boolean |
| ranker_available | true | boolean |
| broker_available | true | boolean |

## Deterministic equations
Initialize outbox and FIFO candidate backlog to zero. Each tick generates U = floor(post_rps × ordinary_pct / 100 × recipients) unique jobs and D = floor(U × duplicate_pct / 100) duplicate attempts. Represent jobs as FIFO batches of unique attempts followed by their duplicates; a duplicate never creates another row. If broker unavailable, append batch to durable outbox; otherwise release all pending batches in order plus current batch into FIFO. Effective capacity C = max(0, workers − failed_workers) × worker_capacity. Process min(C, FIFO attempts) from the head, preserving batch order. Count unique processed attempts as inserts and duplicate processed attempts as suppressed. Remaining FIFO and outbox counts persist across ticks. This simplified model assumes every duplicate follows its original; it does not simulate individual IDs or broker throughput limits.

Candidate inspections = feed_rps × candidates_per_read. Cache misses = inspections − floor(inspections × cache_hit_pct / 100). Denied = inspections if policy unavailable, otherwise floor(inspections × denied_pct / 100). Allowed = inspections − denied. Ranking mode = ranked if ranker available, chronological otherwise. These are candidate counts, not returned page counts or actual latency measurements. High-fan-out posts are excluded from materialized jobs; read-time merge cost is represented by the candidate inspection control, not a separate graph model.

## Default checks
U = 104220; D = 10422; C = 140000; total attempts = 114642; baseline backlog = 0; spare capacity = 25358. Inspections = 2893600; cache misses = 289360; denied = 144680; allowed = 2748920.

## Required scenarios
1. Baseline: zero backlog and duplicate suppression 10422/tick.
2. Pure push: ordinary_pct=100 increases unique jobs to 115800/tick.
3. All workers failed: backlog grows by 114642/tick; restore workers and drain at 25358/tick while inputs remain unchanged.
4. Broker outage: outbox grows; restoration releases pending batches without losing jobs.
5. Cache disabled: all 2893600 inspections miss.
6. Privacy revocation: increase denied_pct; policy unavailable must yield zero allowed candidates.
7. Ranking outage: chronological mode, same allowed count.
8. Large audience: increase recipients; demonstrate sustained overload and compare hybrid routing.

## Acceptance checks
- Counts never negative; failed workers clamped to worker count.
- Generated attempts = processed attempts + FIFO backlog + outbox backlog cumulatively.
- Duplicate attempts never increment unique inserts.
- Policy unavailable yields zero allowed candidates regardless of cache or ranking.
- Same controls and tick sequence yield identical outputs; reset clears counters.
- Display queue age only if implementation tracks batch arrival ticks; do not invent latency from throughput.
