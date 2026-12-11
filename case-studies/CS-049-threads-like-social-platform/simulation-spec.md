# CS-049 — Simulation Specification

## Purpose
Teach hybrid fan-out, conversation pagination, durable publication, current authorization and optional federation. Synthetic data only; deterministic one-second ticks. This is a fluid queue model, not a production benchmark.

## Controls
| Control | Default | Range |
|---|---:|---|
| Distribution actions/s | 695 | 0–2000 |
| Push fraction | 0.8 | 0–1 |
| Recipients/push action | 100 | 0–1000 |
| Extra duplicate fraction | 0.1 | 0–0.5 |
| Workers | 80 | 0–200 |
| Attempts/worker/s | 1000 | 100–2000 |
| Broker available | true | boolean |
| Policy available | true | boolean |
| Ranking available | true | boolean |
| Candidate visible | true | boolean |
| Federation enabled | false | boolean |
| Remote peer available | true | boolean |

## Equations and state
Use integer controls for actions, recipients, workers and capacity. U = round(actions × push fraction × recipients); D = round(U × duplicate fraction); A = U + D; C = workers × capacity. Maintain FIFO batches of unique and duplicate attempts, with duplicates referencing an earlier unique job. Each tick adds A to durable outbox if broker unavailable; otherwise transfer outbox and new arrivals to broker queue. Process min(queue, C) attempts, acknowledge after projection; duplicates do not increment logical references. Queue recurrence when broker available and outbox empty: Qnext = max(0,Q+A−C). Track oldest batch age and unique committed keys. A broker recovery transfers all modeled outbox batches before processing (simplification). Federation queue receives one synthetic eligible public activity per distribution action only when enabled; remote capacity equals 1000 activities/tick when available, zero otherwise. Local processing never waits for it.

Default U=55,600, D=5,560, A=61,160, C=80,000. Spare=18,840. 60 ticks with zero workers creates 3,669,600 attempts; recovery ceil(3,669,600/18,840)=195 ticks. Double actions to 1390 gives 122,320 attempts and growth 42,320/tick.

## Ranking and conversation model
For eligible candidates only, score = 0.5 relevance + 0.3 freshness + 0.2 conversation quality, all normalized 0–1. A=(0.8,0.6,0.5) scores 0.68; B=(0.5,0.9,0.8) scores 0.68; tie-break by newer timestamp then ID. Cap one preview per root per page. If ranking unavailable sort by time and ID. If policy unavailable or candidate invisible exclude it. Render a synthetic root and two branches, page two children at a time; a removed parent is a content-free tombstone only if existence is authorized. Demonstrate quote and repost as separate object/action types.

## Scenarios and acceptance checks
| Scenario | Expected result |
|---|---|
| Default | Q=0 after each tick; 55,600 unique effects/tick |
| Worker outage 60 ticks | Q=3,669,600; drain in 195 restored ticks |
| Broker outage 10 ticks | Outbox=611,600 attempts; local commit remains available |
| Double traffic | Q grows 42,320/tick |
| Duplicate replay | No extra logical reference for same key |
| Ranking outage | Authorized chronological fallback |
| Policy outage or visibility revoked | Candidate omitted even with cached ID |
| Remote peer outage | Remote queue grows; local queue unchanged |
| Thread pagination | No duplicate child IDs; bounded page and stable cursor |

## Visualization and testing
Show canonical commit, outbox, broker, worker queue, candidate store, feed and thread panels. Display queue length, oldest age, unique effects, duplicate suppression and remote backlog separately. Provide reset and step controls; identical inputs and steps produce identical outputs. Use stable synthetic IDs and no random external data. Validate numerical examples with unit tests before integrating. No runtime implementation is included in this package.
