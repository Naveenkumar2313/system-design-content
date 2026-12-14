# CS-111 — Simulation specification

Educational synthetic data only. No real payment integration. Fixed one-second ticks; deterministic seed for generated records.

| Control | Default | Range |
|---|---:|---|
| Unique rows/sec | 570 | 0–2000 |
| Retry amplification | 1.1 | 1–2 |
| Workers | 8 | 1–32 |
| Attempts/worker/sec | 100 | 1–500 |
| Outage seconds | 30 | 0–300 |
| Source delay seconds | 0 | 0–7200 |
| Mismatch percent | 1 | 0–20 |
| Duplicate report | false | boolean |
| Ambiguous candidate | false | boolean |
| Concurrent allocation | false | boolean |
| Lost adjustment response | false | boolean |
| Quorum available | true | boolean |

Arrival attempts A = ceil(unique rate × amplification). Capacity C = workers × service rate, or zero during outage. Q(t+1) = max(0,Q(t)+A-C). Baseline A=627, C=800, spare=173; outage backlog=18810; recovery=109 seconds. This queue models processing attempts, not unique records or financial amounts. Source delay gates final matching independently.

| Scenario | Acceptance criterion |
|---|---|
| Normal | Queue stable; complete sources matched |
| Outage | 18810 backlog, 109 seconds recovery at defaults |
| Double traffic | A=1254, queue grows 454/tick |
| Late source | Final run blocked until complete |
| Duplicate report | Unique row count unchanged |
| Amount mismatch | Residual visible; no automatic correction |
| Ambiguous candidate | No automatic allocation |
| Concurrent allocation | Sum never exceeds available amount |
| Lost response / quorum loss | Same operation ID queried; no writes without quorum |

State: manifest REGISTERED → VALIDATING → READY or QUARANTINED; run WAITING → MATCHING → CLASSIFIED → FINALIZED; case OPEN → REVIEW → APPROVED → PENDING_LEDGER → RESOLVED (or returned to review). Finalized report may contain unresolved cases. Keep original evidence immutable. Reset restores synthetic state. Display queue, throughput, source watermark, match count, residual amount, case status and allocation invariant. Tests should assert duplicate delivery does not change unique counts and stale decisions cannot commit. Specification only; implementation not included.
