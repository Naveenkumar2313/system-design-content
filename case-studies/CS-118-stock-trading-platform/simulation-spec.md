# CS-118 — Simulation specification

Status: design only; isolated classroom replay, no real trading or external connections.

## Controls

| Control | Default | Range / choices |
|---|---|---|
| Scenario seed | 42 | 0–999 |
| Command rate | 116/s | 0–500 |
| Event rate | 232/s | 0–1000 |
| Retry overhead | 10% | 0–50% |
| Workers | 4 | 1–12 |
| Worker rate | 100/s | 1–200 |
| Outage duration | 30 s | 0–120 |
| Duplicate delivery | off | on/off |
| Missing delta | off | on/off |
| Replay pause | off | on/off |
| Quorum available | yes | yes/no |
| Trace | partial then cancel | fixed normal / partial / unknown |

## Equations

A = ceil(event_rate × (1 + retry_overhead)); C = workers × worker_rate. Queue next = max(0, queue + arrivals − processed), with processed limited by available work and capacity per tick. Outage backlog = A × duration. Drain time = ceil(backlog/(C−A)) if C>A, otherwise no finite drain under constant load. Default A=256, C=400, backlog=7680, drain=54 s. All rates are synthetic.

## Nine scenarios

| Scenario | Expected result |
|---|---|
| Normal | Contiguous committed sequence, balanced counters |
| Partial then cancel | Original 10 = filled 4 + canceled 6 |
| Duplicate command | One accepted order |
| Duplicate event | One projection effect |
| Missing delta | Stale indicator then snapshot recovery |
| Unknown result | Reservation retained |
| Quorum loss | No authoritative mutation |
| Worker outage | 7680 backlog and ideal 54 s drain |
| Double event traffic | 512 attempts/s, growth 112/s |

## Interface and acceptance

Show authoritative sequence, delivery queue, projection version, fictional resource counters and settlement journal in separate panels. Use a deterministic one-second tick for queue calculations and a fixed event trace for state changes. Reset creates a new isolated scenario. Never display real symbols, prices, account details or returns. Verify nonnegative counters, quantity conservation, unique execution effects, balanced journals and no writes without quorum. Tests are specified but not executed against an implementation.
