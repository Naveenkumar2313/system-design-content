# CS-022 — Simulation Specification
## Goal
Demonstrate durable messaging, connection scaling, fan-out and offline recovery.
## Controls
| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| send_rps | Incoming sends/sec | Slider | 5000 | 0 | 50000 |
| connections | Active connections | Slider | 100000 | 0 | 1000000 |
| gateways | Gateway instances | Stepper | 5 | 1 | 100 |
| connections_per_gateway | Connection capacity | Slider | 25000 | 1000 | 50000 |
| gateway_rps | Send capacity per gateway | Slider | 1500 | 100 | 10000 |
| failed_gateways | Failed gateways | Stepper | 0 | 0 | gateways |
| store_capacity | Durable commits/sec | Slider | 6000 | 0 | 50000 |
| fanout | Mean online/offline recipient devices | Slider | 4 | 1 | 1000 |
| online_pct | Online fraction (%) | Slider | 75 | 0 | 100 |
| workers | Delivery workers | Stepper | 8 | 1 | 100 |
| worker_capacity | Tasks/sec per worker | Slider | 2500 | 100 | 10000 |
| broker_available | Broker available | Toggle | true | — | — |
| pull_mode | Channel pull mode | Toggle | false | — | — |
## Derived values
One-second deterministic ticks; fractional rates are fluid approximations.
- Healthy gateways = max(0, gateways − failed_gateways).
- Connected devices = min(connections, healthy gateways × connections_per_gateway).
- Commits = min(send_rps, healthy gateways × gateway_rps, store_capacity); assume offered sends originate from connected devices, and zero commits if no devices connected.
- Rejected sends = send_rps − commits.
- Push tasks = commits × fanout × online_pct/100; in pull mode use zero push tasks and model history reads separately.
- Outbox backlog increases by commits when broker is down; when healthy relay up to 10,000 events/sec from accumulated outbox, including current commits.
- Delivery queue increases by relayed events × fanout × online_pct/100 (zero in pull mode); drain up to workers × worker_capacity when broker is healthy.
- Offline sync demand = commits × fanout × (1 − online_pct/100); this is a demand estimate, not a persistent per-device queue.
- Hold fanout and online fraction constant during each run or snapshot them per event. Reset state when switching push/pull modes.
## Output metrics
Committed/rejected sends, connected/disconnected devices, outbox and delivery backlog, delivered tasks, estimated offline sync demand and utilization.
## Required scenarios
1. Baseline.
2. 10× traffic.
3. Gateway failure and reconnect.
4. Store outage.
5. Broker outage and recovery.
6. Large channel push versus pull.
7. Offline recipient sync.
## Acceptance checks
- No commit exceeds healthy gateway or store capacity.
- No negative queues or deliveries exceeding queued work.
- Broker outage preserves committed outbox events.
- Duplicate client IDs do not create new messages in a separate correctness test.
- Reconnect retrieves ordered missing messages in a separate cursor test.
- Identical inputs and initial state yield identical results.
- Pull mode shifts load to history reads; it does not imply free delivery.
