# CS-025 — Simulation Specification

## Goal
Teach beginners why a community platform separates durable text delivery from low-latency voice/video. Use deterministic one-second simulation ticks, visible queues, and plain-language explanations. No real user data or network traffic.

## Controls
| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| sends | Text messages/sec | Integer | 5787 | 0 | 50000 |
| recipients | Online recipients/message | Integer | 20 | 1 | 1000 |
| sockets | Concurrent connections | Integer | 400000 | 0 | 2000000 |
| gateways | Gateway count | Integer | 30 | 1 | 200 |
| socketCapacity | Sockets/gateway | Integer | 20000 | 1000 | 50000 |
| writeCapacity | Durable writes/sec | Integer | 10000 | 0 | 100000 |
| brokerCapacity | Events/sec | Integer | 10000 | 0 | 100000 |
| deliveryCapacity | Recipient deliveries/sec | Integer | 150000 | 0 | 1000000 |
| voiceUsers | Voice participants | Integer | 50000 | 0 | 200000 |
| roomSize | Participants/room | Integer | 10 | 1 | 100 |
| bitrate | Audio kbps/stream | Integer | 32 | 8 | 128 |
| sfuCapacity | Total SFU egress Gbps | Number | 20 | 0 | 500 |
| brokerDown | Broker outage | Boolean | false | — | — |
| sfuDown | SFU outage | Boolean | false | — | — |
| allowed | Sender authorized | Boolean | true | — | — |

## Derived equations
Each tick: accepted = allowed ? min(sends, writeCapacity) : 0; rejected = sends - accepted. Durable acknowledgment occurs only for accepted writes. OutboxAvailable = priorOutbox + accepted. Published = brokerDown ? 0 : min(outboxAvailable, brokerCapacity). NextOutbox = outboxAvailable - published. DeliveryAvailable = priorDeliveryQueue + published × recipients. Delivered = min(deliveryAvailable, deliveryCapacity). NextDeliveryQueue = deliveryAvailable - delivered. Socket utilization = sockets / (gateways × socketCapacity). Excess sockets = max(0, sockets - gateways × socketCapacity).

Voice: fullRooms = floor(voiceUsers / roomSize); remainder = voiceUsers mod roomSize. Ingress Gbps = voiceUsers × bitrate / 1e6. Requested egress Gbps = (fullRooms × roomSize × (roomSize-1) + remainder × max(0,remainder-1)) × bitrate / 1e6. Available egress = sfuDown ? 0 : min(requestedEgress,sfuCapacity). Shortfall = requestedEgress - availableEgress. Model all streams active, no protocol overhead, audio only. Do not convert bandwidth shortfall into invented latency or packet-loss measurements.

## Outputs
Show architecture animation with accepted/rejected sends, outbox backlog, delivered recipient events, delivery backlog, socket utilization, voice ingress/egress and capacity shortfall. Explain that delivered events are not unique messages. Display text and media independently. Track cumulative acknowledgments and deliveries; reset counters on reset. Use queue growth as congestion indicator, not measured p95 latency.

## Scenarios
| Scenario | Settings | Expected lesson |
|---|---|---|
| Normal | Defaults | 5,787 writes/s; 115,740 deliveries/s; 14.4 Gbps voice egress |
| Viral guild | recipients=200 | Delivery backlog grows by 1,007,400 events/s |
| Broker outage | brokerDown=true for 10 ticks | Outbox grows by 57,870; acknowledged writes remain durable |
| Recovery | brokerDown=false | Outbox drains at 4,213 events/s while new traffic continues |
| Voice surge | roomSize=30 | Egress exceeds default SFU capacity |
| SFU failure | sfuDown=true | Media unavailable; text continues |
| Permission denial | allowed=false, empty queues | No new accepted messages |
| Gateway loss | gateways=15 | 100,000 excess sockets; reconnect pressure |

## Acceptance checks
- Default socket utilization is 66.67%; default audio ingress is 1.6 Gbps.
- A room with one participant requests zero forwarded egress.
- All queues remain nonnegative and conserve events.
- No durable acknowledgment for rejected writes; no new publish during broker outage.
- Previously queued events can drain even when new sends are denied; recipient authorization must be rechecked in the conceptual flow.
- SFU failure does not alter text counters.
- Zero traffic produces zero new work; reset clears queues.
- Explain that the model omits retries, per-recipient access distribution, network jitter, video and actual vendor capacity. Gateway overflow is displayed separately and does not automatically modify offered text load.
