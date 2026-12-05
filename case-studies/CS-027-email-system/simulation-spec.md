# CS-027 — Simulation Specification

## Goal
Teach durable acceptance, asynchronous delivery, domain isolation, retry behavior and mailbox synchronization using synthetic email and one-second deterministic ticks.

## Controls
| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| sends | Submissions/sec | Integer | 1158 | 0 | 10000 |
| recipients | Recipients/submission | Integer | 2 | 1 | 20 |
| writeCapacity | Durable submissions/sec | Integer | 1500 | 0 | 20000 |
| relayCapacity | Recipient attempts/sec | Integer | 3000 | 0 | 50000 |
| slowShare | Slow domain fraction | Number | 0.25 | 0 | 1 |
| slowDown | Slow domain temporary outage | Boolean | false | — | — |
| retryDelay | Retry delay seconds | Integer | 10 | 1 | 120 |
| maxAttempts | Maximum attempts | Integer | 5 | 1 | 10 |
| permanentRate | Permanent rejection fraction | Number | 0 | 0 | 1 |
| inbound | Inbound messages/sec | Integer | 579 | 0 | 10000 |
| mailboxCapacity | Local deliveries/sec | Integer | 1000 | 0 | 20000 |
| indexCapacity | Index updates/sec | Integer | 1000 | 0 | 20000 |
| indexDown | Index outage | Boolean | false | — | — |
| durableDown | Durable store outage | Boolean | false | — | — |

## Derived equations and tick order
Accepted = durableDown ? 0 : min(sends, writeCapacity); rejected = sends - accepted. Create accepted × recipients jobs, with floor(jobs × slowShare) assigned to slow domain and remainder healthy. Maintain per-domain ready FIFO queues and delayed retry buckets. At each tick release due retries, append new jobs, and alternate between nonempty domain queues until relayCapacity is exhausted. Each attempt increments its job counter. Slow-domain outage causes temporary failure; schedule at tick + retryDelay unless maxAttempts reached, then expire. For other attempts, use a deterministic fractional accumulator for permanentRate per domain; remaining attempts succeed. No job is attempted twice in one tick. For teaching, remote responses are immediate and unambiguous; real SMTP may duplicate on ambiguous outcomes.

Inbound accepted = durableDown ? 0 : inbound (separate staging capacity assumed). Local available = priorLocalQueue + inboundAccepted; localDelivered = durableDown ? 0 : min(localAvailable, mailboxCapacity); nextLocalQueue = localAvailable - localDelivered. Index available = priorIndexQueue + localDelivered; indexed = indexDown ? 0 : min(indexAvailable, indexCapacity); nextIndexQueue = indexAvailable - indexed. Pause relay attempts during durableDown so job state remains recoverable. Outbound jobs model external recipients only.

## Outputs
Animate submission, durable store, domain queues, DNS, relay, remote MX, inbound staging, mailbox and search. Display accepted/rejected submissions, attempts, remote accepted, permanent failures, expired jobs, ready and delayed queue counts, local delivery and index lag in items. Track cumulative counters. Show message status separately from read status.

## Scenarios
| Scenario | Setup | Expected result |
|---|---|---|
| Healthy | Defaults | 1158 accepted, 2316 remote accepted, 579 local deliveries per tick; no backlog |
| Slow domain | slowDown=true | Healthy domain continues; slow jobs wait for retry or expire |
| Relay saturation | relayCapacity=1000 | Ready backlog grows by 1316/tick with healthy domains |
| Storage outage | durableDown=true | No new durable acceptance; existing jobs retained |
| Search outage | indexDown=true | Inbox delivery continues; index backlog grows by 579/tick |
| Permanent failure | permanentRate=1 | All attempted jobs fail permanently without retry |

## Acceptance checks
- All counters nonnegative; attempted jobs never exceed relayCapacity.
- Cumulative created jobs = remote accepted + permanent failures + expired + ready + delayed jobs at tick end.
- Cumulative inbound accepted = cumulative local delivered + local backlog.
- Cumulative local delivered = cumulative indexed + index backlog.
- No retry before due tick; no attempt beyond maxAttempts.
- Restore index capacity above arrival rate and verify backlog drains.
- Reset clears queues, accumulators and counters. Do not claim measured latency or real spam accuracy from this model.
