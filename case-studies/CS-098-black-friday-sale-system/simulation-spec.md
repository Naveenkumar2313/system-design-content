# CS-098 — Simulation Specification

Educational deterministic model with synthetic data; no actual payment calls or production benchmark.

| Control | Default | Range |
|---|---:|---|
| Offered checkout starts/s | 926 | 0–2000 |
| Admission cap/s | 800 | 0–1500 |
| Lines per checkout | 3 | 1–10 |
| Retry overhead | 0.10 | 0–0.5 |
| Reservation workers | 12 | 0–30 |
| Attempts/s per worker | 250 | 50–500 |
| Worker outage seconds | 30 | 0–120 |
| Waiting capacity | 10000 | 0–100000 |
| Hold TTL seconds | 300 | 1–600 |
| Initial fixture stock | 5 | 0–100 |
| Broker available | true | boolean |
| Ownership valid | true | boolean |

## Fluid model
One-second ticks; waiting W and attempt queue Q initially zero. Offered O, cap A, lines L, retry r, capacity C=workers×rate. Admitted a=min(W+O,A) when ownership valid and broker available, otherwise zero. Wnext=min(waiting capacity,W+O-a); rejected overflow=max(0,W+O-a-waiting capacity). Attempt arrivals D=a×L×(1+r). Qnext=max(0,Q+D-C), with C=0 during worker outage. Fractional values represent fluid workload, not individual jobs. Queue conservation: processed=min(Q+D,C). Fixed admission during worker outage is an intentional stress test; production should reduce admission. No stock or payment success inferred from processed attempts. Default a=800, D=2640, C=3000, spare=360. Outage 30 seconds yields 79200 attempts and ideal recovery ceil(79200/360)=220 seconds after restoration. Waiting queue grows 126/s until bounded. Recovery unbounded if spare <=0. Broker unavailable pauses admission in this conservative model; previously durable outbox events remain pending, not lost.

## Discrete fixture
Stock starts at 5, held=committed=0. Two distinct checkouts request 3 units each; serialize by event sequence, first succeeds, second fails. Reserve atomically transfers available to held. Release transfers held to available once. Commit transfers held to committed once if not expired. Duplicate events return existing outcome. For equal timestamps process expiry before commit (fixture convention only). Payment operation IDs are unique per checkout and operation type. Timeout remains unknown; success after expiry triggers void, not confirmation. Capture and fulfillment are separate states. Ownership invalid prevents mutations.

## Scenarios and acceptance
| Scenario | Expected |
|---|---|
| Normal | Q=0; waiting grows 126/s until cap |
| Worker outage | Q=79200 after 30 s; recovery 220 s |
| Double offered traffic | Admission remains capped; waiting grows faster |
| Broker outage | New admission zero; durable outbox retained |
| Last-stock race | One hold of 3, available 2 |
| Duplicate release | Available returns to 5 once |
| Expiry versus commit | Exactly one terminal hold transition |
| Late authorization | Void; no confirmed order |
| Invalid ownership | No new admission or inventory mutation |

## UI and test requirements
Show offered/admitted/overflow rates, waiting and attempt queue charts, capacity and recovery, stock counters and checkout state timeline. Controls update deterministically; reset restores defaults and empty queues. Use integer event IDs for fixture ordering. Test zero workers, zero stock, zero admission, duplicate events and waiting capacity zero. Assert nonnegative counters, stock conservation and queue conservation on each tick. No real user data. This is a specification, not implemented software.
