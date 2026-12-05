# CS-030 — Simulation Specification

## Goal
Teach durable acceptance, segment-based capacity, consent, retries and the distinction between carrier acceptance and handset delivery. Use synthetic data only.

## Controls
| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| arrivals | Logical messages/sec | Integer | 2315 | 0 | 10000 |
| segments | Segments/message | Integer | 1 | 1 | 5 |
| eligible | Consent fraction | Number | 1 | 0 | 1 |
| quota | Segment attempts/sec | Integer | 3500 | 0 | 50000 |
| transient | Definite transient fraction | Number | 0.05 | 0 | 1 |
| ambiguous | Unknown outcome fraction | Number | 0.01 | 0 | 1 |
| retryDelay | Retry delay seconds | Integer | 5 | 1 | 120 |
| maxAttempts | Maximum attempts | Integer | 3 | 1 | 5 |
| ttl | Pending lifetime seconds | Integer | 120 | 1 | 600 |
| receiptDelay | Receipt delay seconds | Integer | 3 | 1 | 120 |
| delivered | Delivered fraction | Number | 0.95 | 0 | 1 |
| providerDown | Provider outage | Boolean | false | — | — |
| storeDown | Store outage | Boolean | false | — | — |
| revoke | Revoke pending consent | Boolean | false | — | — |

## Derived equations and tick order
One tick = one second. Start empty. If storeDown, reject new requests and freeze durable processing; time continues. Otherwise eligible arrivals = floor(arrivals × eligible), suppressed = arrivals minus eligible arrivals. Create logical jobs with integer segment cost, expiry and attempt counter. Revoke suppresses all pending jobs and new arrivals until disabled. Expire jobs before dispatch and release due retries. FIFO dispatch while remaining quota covers the next job's segment cost. ProviderDown produces definite transient rejection in this simplified model. Otherwise classify floor(dispatched × transient) jobs as transient, then floor(dispatched × ambiguous) capped by remaining jobs as unknown; others accepted. Rotate classification order for deterministic fairness. Retry definite transient jobs after retryDelay until maxAttempts or expiry. Unknown jobs are held for manual simulated reconciliation, never automatically resent. Accepted jobs schedule a synthetic receipt after receiptDelay; floor(due × delivered) logical jobs become delivered, remainder failed. This model treats multipart receipt outcomes as all-or-none; real partial delivery is covered in data-flow.md. Count attempts in segments, states in logical jobs. Backlog growth = incoming eligible segments minus dispatched segments, adjusted for retries and expiry. Ideal drain time = backlog segments / (quota − incoming segments/sec), only when positive spare capacity exists.

## Outputs
Animate API, outbox, queue, consent check, provider and receipt path. Display durable acceptance, suppressed, pending, delayed retry, unknown, provider accepted awaiting receipt, delivered, failed, expired, segment attempts, quota utilization and oldest pending age. Keep cumulative provider acceptance separate from current states.

## Scenarios
| Scenario | Expected outcome |
|---|---|
| Healthy capacity | Bounded backlog, receipts lag acceptance |
| Quota below demand | Queue grows; expiry eventually removes old work |
| Provider outage | Bounded retries and expiry; no successful acceptance |
| Ambiguous response | Unknown state without automatic retry |
| Consent revoked | Pending work suppressed, submitted work unaffected |
| Store outage | No new durable acceptance |
| Longer messages | Higher segment consumption at same logical rate |

## Acceptance checks
- With arrivals=100, segments=2, quota=100, no failures, first tick dispatches 50 jobs and leaves 50 pending.
- With quota=0 and ttl=3, a job created at tick 0 expires at tick 3.
- With ambiguous=1 and transient=0, dispatched jobs become unknown and are not retried.
- With receiptDelay=3, accepted jobs cannot become delivered before three ticks.
- With revoke=true, no new provider attempts occur.
- Accepted eligible jobs equal the sum of pending, retry, unknown, awaiting receipt, delivered, failed, expired and post-acceptance suppressed states. No state counted twice.
