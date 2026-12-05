# CS-026 — Simulation Specification

## Goal
Teach how enterprise chat, meetings and shared documents use separate services while enforcing organization permissions. Deterministic one-second ticks; synthetic data only.

## Controls
| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| sends | Messages/sec | Integer | 4630 | 0 | 50000 |
| recipients | Online recipients/message | Integer | 12 | 1 | 1000 |
| sockets | Connected clients | Integer | 300000 | 0 | 2000000 |
| gateways | Gateway count | Integer | 30 | 1 | 200 |
| socketCapacity | Sockets/gateway | Integer | 15000 | 1000 | 50000 |
| writeCapacity | Writes/sec | Integer | 8000 | 0 | 100000 |
| brokerCapacity | Events/sec | Integer | 8000 | 0 | 100000 |
| deliveryCapacity | Deliveries/sec | Integer | 80000 | 0 | 1000000 |
| participants | Meeting participants | Integer | 40000 | 0 | 200000 |
| subscriptions | Remote streams/participant | Integer | 4 | 0 | 25 |
| bitrate | Mbps/stream | Number | 1 | 0.1 | 5 |
| mediaCapacity | SFU egress Gbps | Number | 200 | 0 | 2000 |
| brokerDown | Broker outage | Boolean | false | — | — |
| mediaDown | Media outage | Boolean | false | — | — |
| tenantAllowed | Chat authorization | Boolean | true | — | — |
| guestAdmitted | Guest admitted | Boolean | true | — | — |
| fileAllowed | Provider file permission | Boolean | true | — | — |
| providerDown | Document provider outage | Boolean | false | — | — |

## Derived equations
Each tick accepted = tenantAllowed ? min(sends, writeCapacity) : 0; rejected = sends - accepted. Acknowledge only accepted durable writes. OutboxAvailable = priorOutbox + accepted; published = brokerDown ? 0 : min(outboxAvailable, brokerCapacity); nextOutbox = outboxAvailable - published. Model recipient count at publication as a fixed scenario parameter; deliveryAvailable = priorDeliveryQueue + published × recipients; delivered = min(deliveryAvailable, deliveryCapacity); nextDeliveryQueue = deliveryAvailable - delivered. Socket utilization = sockets / (gateways × socketCapacity); excess = max(0, sockets - gateways × socketCapacity).

Media ingress Gbps = participants × bitrate / 1000; requested egress = participants × subscriptions × bitrate / 1000; available egress = mediaDown ? 0 : min(requested egress, mediaCapacity); shortfall = requested egress - available egress. Assume enough peers per meeting for chosen subscriptions, equal bitrate, no overhead. Guest admission is a separate sample join, not a multiplier on existing participants. File open succeeds only if tenantAllowed and fileAllowed and not providerDown. Distinguish denial from temporary provider outage.

## Outputs
Animate client, gateway, policy, store, outbox, broker, delivery workers, meeting control, SFU and document provider. Display acknowledgments, rejected writes, queue sizes, delivered events, socket utilization, media bandwidth, guest admission and file access state. Track cumulative acknowledgments and deliveries. Do not infer measured latency from queue size or packet loss from bandwidth shortfall.

## Scenarios
| Scenario | Settings | Expected lesson |
|---|---|---|
| Normal | Defaults | 4,630 writes/s; 55,560 deliveries/s; 160 Gbps media egress |
| Busy channel | recipients=120 | Delivery backlog grows 475,600 events/tick |
| Broker outage | brokerDown=true for 10 ticks | Outbox grows 46,300; no acknowledged loss |
| Recovery | brokerDown=false | Outbox drains 3,370/tick while writes continue |
| Meeting surge | subscriptions=8 | 320 Gbps demand; 120 Gbps shortfall |
| Media outage | mediaDown=true | Media unavailable; chat continues |
| Gateway loss | gateways=15 | 75,000 excess sockets |
| Cross-tenant attempt | tenantAllowed=false | No new accepted writes; file denied |
| Guest lobby | guestAdmitted=false | Sample guest receives no media credentials |
| File revoked | fileAllowed=false | File denied despite existing chat link |
| Provider outage | providerDown=true | File temporarily unavailable; chat continues |

## Acceptance checks
- Reset restores defaults and clears queues/counters.
- Queues never become negative; cumulative accepted equals cumulative published plus outbox backlog.
- Cumulative generated delivery events equal delivered plus delivery backlog.
- Broker failure does not erase durable acknowledgments.
- Media failure does not change chat capacity.
- Denied guest receives no credentials; denied file returns no content.
- Zero traffic and zero media capacity produce finite values.
- All scenario results are reproducible; label assumptions and units.
