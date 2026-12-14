# CS-099 — Simulation Specification

## Purpose
Teach per-auction serialization, proxy price calculation, fixed deadlines and independent asynchronous delivery. Use synthetic merchandise, bidders and money only; no real transactions. This is a specification, not a deployed simulator.

## Controls
| Control | Default | Range / options |
|---|---:|---|
| Offered bids/s | 1158 | 0–5000 |
| Watchers per accepted bid | 100 | 0–500 |
| Extra delivery attempt fraction | 0.10 | 0–0.5 |
| Delivery workers | 80 | 0–200 |
| Attempts/s per worker | 2000 | 100–5000 |
| Worker outage duration (s) | 30 | 0–120 |
| Starting price | 100 | 1–10000 |
| Increment | 10 | 1–1000 |
| Reserve | 0 | 0–10000; 0 means none |
| Closing tick | 60 | 1–300 |
| Ownership valid | true | true/false |
| Payment outcome | success | success/failed/unknown |

## Deterministic model
One-second delivery ticks. A = ceil(offered bids × watchers × (1 + extra fraction)); C = workers × capacity per worker, or zero during outage. Process min(previous backlog + A, C); next backlog = previous backlog + A - processed. All offered bids are assumed accepted for conservative delivery sizing, independent of the interactive auction model. Recovery seconds = ceil(backlog/(C-A)) when C>A; otherwise no finite recovery under constant load. Defaults: 115800 unique jobs/s, 127380 attempts/s, 160000 capacity, 32620 spare; 30 seconds outage yields 3821400 backlog and 118 seconds ideal recovery.

Interactive auction actions are serialized in supplied order at each tick. A bid must have a valid epoch, OPEN state, tick strictly before closing tick, valid currency and eligible bidder. First bid >= starting price; subsequent nonleader bids >= visible price + increment; current leader can raise its maximum without that threshold. Existing maxima can only increase. Check existing idempotency key first; same payload returns stored result, changed payload rejected. Assign new priority sequence to each accepted maximum. Sort maxima descending then priority ascending. With one bidder price is starting price; otherwise min(highest, max(starting, second + increment)); if highest meets reserve, raise price to at least reserve. No bids or unmet reserve means unsold at close. Close at or after closing tick, with valid epoch, creates one result. Repeated close returns that result. Payment unknown stays pending until reconciled; never promote runner-up automatically.

## Scenarios and acceptance tests
| Scenario | Input | Expected |
|---|---|---|
| Equal maxima | A=160, B=160, S=100, I=10 | A wins at 160 |
| Deadline boundary | New bid at tick 60 | Rejected; close allowed |
| Duplicate bid key | Replay accepted bid after close | Original response; no new commitment |
| Duplicate close | Close twice | Same result ID |
| Reserve unmet | Reserve 170, highest 160 | Unsold; no order |
| Stale ownership | Ownership false | New bid and close rejected |
| Delivery outage | Defaults, 30 seconds | Backlog 3821400, recovery 118 seconds |
| Duplicate event | Version 5 twice, then 4 | One logical projection at version 5 |
| Ambiguous payment | Sold result, unknown outcome | Pending payment; no fulfillment |

## Visualization
Show authority timeline, public price, pseudonymous leader, deadline, version and terminal state. Show separate delivery queue chart with arrivals, processed attempts, capacity and backlog. Instructor-only synthetic maximum view is explicitly labeled. Show payment status and invariant indicators. Provide reset and step controls; deterministic replay must reproduce the same state. No real bidding, payment or network integration.
