# CS-031 — Simulation Specification

## Goal
Teach the difference between durable inbox storage and transient live hints, asynchronous fan-out, idempotency and read synchronization. Use synthetic users and one-second ticks.

## Controls
| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| events | Events/sec | Integer | 2315 | 0 | 20000 |
| recipients | Recipients/event | Integer | 3 | 1 | 100 |
| eligible | Eligible fraction | Number | 1 | 0 | 1 |
| duplicate | Duplicate job fraction | Number | 0.1 | 0 | 1 |
| fanoutCap | Jobs expanded/sec | Integer | 10000 | 0 | 100000 |
| writeCap | Write attempts/sec | Integer | 10000 | 0 | 100000 |
| online | Online recipient fraction | Number | 0.4 | 0 | 1 |
| sessions | Sessions/online user | Integer | 2 | 1 | 5 |
| hintCap | Hints/sec | Integer | 10000 | 0 | 100000 |
| reads | Read actions/sec | Integer | 2000 | 0 | 100000 |
| brokerDown | Broker outage | Boolean | false | — | — |
| storeDown | Inbox store outage | Boolean | false | — | — |
| gatewayDown | Gateway outage | Boolean | false | — | — |
| reconnect | Reconnect action | Boolean | false | — | — |

## Derived equations and tick order
Initialize all queues, counters and item IDs to zero. Each tick generate floor(events × recipients × eligible) unique recipient jobs in the durable source outbox, plus floor(unique × duplicate) replay jobs referencing those same IDs. If broker healthy, transfer up to fanoutCap jobs FIFO into the durable write queue. If store healthy, process up to writeCap attempts FIFO; insert only previously unseen IDs and increment unread once per new item. Duplicate attempts consume capacity but not storage. For new items, generate floor(newItems × online) × sessions live hints. If gateway down, drop all hints; otherwise deliver min(hints, hintCap), drop remainder. Hints are not durable. Apply min(reads, unread) distinct unread-to-read transitions if store healthy. Repeated reads of the same ID are no-ops in the interactive single-item mode. On reconnect, fetch durable state for a selected synthetic user; do not create items or increment counters. Maintain per-user state in detailed mode; aggregate controls represent independent recipient jobs. No retention expiry is modeled in this short-run simulation.

## Outputs
Show animated producer, outbox, broker, fan-out, inbox, gateway and client. Display source backlog, write backlog, attempts, unique commits, duplicate suppressions, unread count, delivered/dropped hints and oldest queue age. Provide a two-device detail view with item IDs, read state and cursor.

## Scenarios
| Scenario | Setup | Expected outcome |
|---|---|---|
| Healthy | Defaults | 6945 unique items, 694 duplicate attempts, 5556 hints, 4945 unread increase per tick |
| Write bottleneck | writeCap=2000 | Write backlog grows by 5639 jobs/tick under defaults |
| Broker outage | brokerDown=true | Source outbox grows; no new transfer |
| Store outage | storeDown=true | No new commits or read changes; jobs retained |
| Gateway outage | gatewayDown=true | Durable items still created; hints dropped |
| Preferences | eligible=0 | No new recipient jobs |
| Offline recovery | online=0 then reconnect | No live hints while offline; persisted items recoverable |
| Duplicate read | Read same item twice | Counter decreases once |
| Read-all race | Capture watermark then insert new item | New item remains unread |

## Acceptance checks
Unique commits + duplicate suppressions = processed attempts. Generated jobs = pending source + pending write + processed attempts. Unread = unique commits minus successful read transitions in the no-expiry model. Counts never negative. Delivered hints + dropped hints = generated hints. Gateway failure cannot prevent durable commits. Reconnect does not create duplicate items. A read-all watermark never includes a later sequence. Reset clears all state and produces deterministic replay.
