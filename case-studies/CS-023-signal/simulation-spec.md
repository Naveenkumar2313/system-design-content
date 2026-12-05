# CS-023 — Simulation Specification

## Goal
Demonstrate encrypted envelope delivery, fan-out, capacity and offline backlog.

## Controls

| Key | Label | Type | Default | Min | Max |
| --- | --- | --- | --- | --- | --- |
| send_rps | Incoming send RPS | Slider | 2000 | 10 | 100000 |
| fanout | Destination devices/message | Slider | 2 | 1 | 100 |
| app_instances | Gateway instances | Stepper | 5 | 1 | 100 |
| instance_capacity_rps | Send capacity per gateway | Slider | 500 | 100 | 5000 |
| failed_instances | Failed gateways | Stepper | 0 | 0 | app_instances |
| db_write_capacity | Inbox writes/sec | Slider | 6000 | 100 | 100000 |
| db_latency_ms | Inbox commit latency | Slider | 20 | 1 | 1000 |
| online_ratio | Online destination ratio (%) | Slider | 80 | 0 | 100 |
| delivery_capacity | Delivery attempts/sec | Slider | 5000 | 100 | 100000 |
| broker_available | Broker available | Toggle | true | — | — |

## Derived values
One-second deterministic steps; fractional values are expected rates, not individual messages. H = max(0, app_instances − failed_instances). Accepted sends A = min(send_rps, H × instance_capacity_rps, floor(db_write_capacity / fanout)). Rejected sends = send_rps − A. Envelope arrivals E = A × fanout. Online arrivals O = E × online_ratio / 100; offline arrivals = E − O. Maintain separate online and offline queues; reconnect moves offline envelopes to online queue using a documented fixed scenario schedule. If broker available, delivered = min(online backlog + O, delivery_capacity); otherwise zero. Subtract delivered from online queue; add offline arrivals to offline queue. Expire envelopes at simulated TTL (7 days); count separately. Model successful ACK immediately after delivery; lost ACK scenario retries with dedup. Acceptance latency estimate = 10 + db_latency_ms + 20 × utilization² ms for accepted requests, where utilization = A / max(1,H × instance_capacity_rps). Report no latency when A=0; do not invent p95 from a single mean.

## Output metrics
- Offered and accepted sends/sec; rejected sends/sec.
- Envelope writes/sec and per-gateway distribution.
- Online/offline backlog, delivered and expired envelopes.
- Estimated acceptance latency and gateway health.
- Broker outage duration and pending delivery count.

## Required scenarios
1. Baseline.
2. All recipients offline then reconnect.
3. 10× traffic.
4. One gateway failed.
5. All gateways failed.
6. Database latency spike.
7. Broker unavailable then restored.
8. Large group fan-out and duplicate ACK retry.

## Acceptance checks
- Failed gateways receive no new sends.
- Accepted sends never exceed gateway or inbox capacity.
- Broker failure does not erase accepted ciphertext.
- Arrivals = delivered + expired + backlog change.
- Same inputs and scenario schedule yield identical outputs.
- No real keys or message content are used.
