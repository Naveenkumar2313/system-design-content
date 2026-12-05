# CS-024 — Simulation Specification

## Goal
Teach the distinction between durable message acceptance, live delivery, search indexing and offline history. Use synthetic workspaces and messages only.

## Controls
| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| send_rps | Offered sends/sec | Slider | 2315 | 0 | 100000 |
| gateways | Gateway instances | Stepper | 15 | 1 | 100 |
| failed | Failed gateways | Stepper | 0 | 0 | gateways |
| gateway_capacity | Sends/sec per gateway | Slider | 250 | 50 | 5000 |
| db_capacity | Durable commits/sec | Slider | 3000 | 0 | 100000 |
| recipients | Online recipients/message | Slider | 8 | 0 | 10000 |
| relay_capacity | Outbox events/sec | Slider | 4000 | 0 | 100000 |
| delivery_capacity | Live events/sec | Slider | 25000 | 0 | 1000000 |
| index_capacity | Indexed messages/sec | Slider | 3000 | 0 | 100000 |
| broker_up | Broker available | Toggle | true | — | — |
| db_latency | Commit latency ms | Slider | 30 | 1 | 1000 |

## Derived values
One-second deterministic ticks. Initialize queues to zero. H=max(0,gateways-failed). A=min(send_rps,H×gateway_capacity,db_capacity). Rejected=send_rps-A. Append A messages to durable outbox Q. Publish P=min(Q,relay_capacity) if broker_up, otherwise zero; subtract P from Q. Each published message contributes its captured recipient count to live queue L and one event to index queue I. Maintain FIFO batches so changing recipient count never changes earlier messages. Deliver D=min(L,delivery_capacity) if broker_up and H>0, otherwise zero; subtract D. Index X=min(I,index_capacity) if broker_up, otherwise zero; subtract X. Track oldest pending event age using batch timestamps. Estimated send latency=10+db_latency+20×(A/max(1,H×gateway_capacity))² ms when A>0; not a measured percentile. No latency value if no sends accepted.

Offline clients read committed history on reconnect; do not model offline users as pending live copies. In a separate reconnect scenario, read up to a fixed 500 history records/sec per simulated client; deduplicate by message ID. Live queue represents expected delivery attempts, not guaranteed receipt; if a recipient disconnects, remove its pending attempts and count them as skipped, with history still available. Membership revocation scenario blocks delivery and search results for that user.

## Outputs
Accepted/rejected sends, healthy gateways, durable outbox depth and age, published events, live backlog and deliveries, index backlog and age, estimated ACK latency, history recovery count, authorization denials. Animate message tokens and highlight bottlenecks; label units and show queues independently.

## Scenarios
1. Baseline: A=2315, P=2315, D=18520, X=2315; no backlog after first tick.
2. 10× traffic: database or gateway caps acceptance; rejected sends rise.
3. Broker outage for 10 seconds then restore: outbox grows by 23150 at baseline; no acknowledged message disappears; relay drains when capacity exceeds new arrivals.
4. Large channel: set recipients=1000; live backlog grows independently of message commits.
5. All gateways failed: zero accepted sends and no live delivery.
6. Slow search: index_capacity=500; index backlog grows while chat remains available.
7. Reconnect after offline interval: retrieve committed history without duplicate display.
8. Revoke membership: deny subsequent search and delivery even if an old index entry remains.

## Acceptance checks
- Accepted sends never exceed healthy gateway or database capacity.
- Cumulative accepted = cumulative published + current outbox depth.
- Published fan-out = delivered + skipped + pending live events.
- Published messages = indexed + pending index events.
- No private message content is exposed after authorization denial.
- Same inputs and schedule yield identical metrics; reset clears all state.
- Simulation labels all assumptions and does not claim actual Slack performance.
