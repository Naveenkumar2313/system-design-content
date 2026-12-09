# CS-058 — Design Social Media Notification System

> **Content status:** Educational reference design. This case proposes a social notification platform and does not claim to describe a named provider's private implementation. Capacity, latency, and delivery figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 58 in Category C: Social Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-058 |
| System name | Social Media Notification System |
| Real-world reference | Instagram/Facebook/X/LinkedIn-style notification use cases are examples, not asserted architectures |
| Category | Social Media |
| Category number | C |
| Case number | 58 |
| Difficulty | Intermediate |
| Short description | An event-driven notification platform that generates, rules-processes, deduplicates, aggregates, stores, prioritizes, and delivers in-app/push/email/SMS notifications at social-media scale. |
| Primary users | End users, social interaction services, notification administrators, operators |
| Key concepts | Transactional outbox, fan-out, at-least-once, deduplication, aggregation, preferences, push gateway, WebSocket/SSE, DLQ |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-09 |

### Scope and assumptions

- Social interaction services publish immutable notification events after durable state changes.
- Notification processing separates event ingestion, recipient/rules, storage, fan-out, aggregation, and channel delivery.
- In-app notifications are stored/read via API/WebSocket/SSE.
- Push uses APNs/FCM-style provider integrations. Email/SMS are optional low-frequency/high-policy channels.
- Delivery is at-least-once; duplicate protection and idempotent delivery are required.
- All volumes/SLAs are illustrative assumptions.

---

## 01 — Story

User A likes User B's post. The interaction service stores the like and writes an outbox event. Notification ingestion validates the event and publishes it to a broker.

A notification processor resolves recipients (B and maybe group/mention rules), evaluates preferences, privacy, mute/block, priority, and channel, then creates a notification record and delivery jobs. An aggregator coalesces repeated like events into a bounded notification or suppresses duplicates.

An in-app/WebSocket channel updates B immediately; push provider delivery alerts another device; email/SMS is optional. Delivery acknowledgments, provider failures, retries, and DLQ outcomes are recorded.

### Actors

1. **Social interaction services:** Like/comment/follow/message/live events.
2. **Event ingestion:** Validates/version/event ID/outbox.
3. **Broker:** Durable event fan-out.
4. **Notification processor:** Recipient/rule/template/aggregation.
5. **Preference service:** Channel/type/mute/privacy settings.
6. **Notification store:** Readable notification feed/history.
7. **Realtime gateway:** WebSocket/SSE in-app updates.
8. **Push/email/SMS gateways:** External delivery providers.
9. **Retry/DLQ:** Recoverable and permanently failed work.
10. **Monitoring/analytics:** Delivery, latency, dedupe, preferences.

### Core user journey

1. Social interaction persists state and outbox event.
2. Broker delivers event to notification processor.
3. Processor validates actor/recipient/type/version.
4. Preferences/privacy/block/mute are checked.
5. Aggregation/dedup key identifies existing notification.
6. Notification record is created/updated.
7. Channel jobs are scheduled.
8. In-app/push/email/SMS delivery occurs.
9. User reads/dismisses notification.
10. Delivery status/retry/receipt updates are stored.

### Problem boundaries

This case covers notification event ingestion, recipient/rules, storage, fan-out, aggregation, channels, preference, retries, and observability. It does not implement social interaction services, provider internals, or complete push platform SDK behavior.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Generate notifications for likes/comments/replies/mentions/follows/messages/live | Must |
| FR-02 | Resolve recipients and notification type/version | Must |
| FR-03 | Apply mute/block/privacy/channel preferences | Must |
| FR-04 | Store in-app notification history/status | Must |
| FR-05 | Mark read/unread/dismiss/delete | Must |
| FR-06 | Deliver push/WebSocket/email/SMS channels | Channel-dependent |
| FR-07 | Aggregate repeated notifications | Must |
| FR-08 | Deduplicate at-least-once events | Must |
| FR-09 | Support notification pagination/preferences | Must |
| FR-10 | Retry provider failures/DLQ/visibility | Must |
| FR-11 | Support multi-device push | Must |
| FR-12 | Emit delivery/read/audit events | Must |
| FR-13 | Prioritize/quiet/throttle notifications | Should |
| FR-14 | Support template/localization/timezone | Should |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | In-app delivery latency | Illustrative p95 < 5 seconds |
| NFR-02 | Push latency | Illustrative p95 < 30 seconds |
| NFR-03 | Availability | 99.95% notification API/storage |
| NFR-04 | Delivery guarantee | At-least-once event; provider duplicates are deduplicated |
| NFR-05 | Throughput | Horizontal ingest/process/channel scale |
| NFR-06 | Consistency | Durable notification state; realtime/read eventual |
| NFR-07 | Security | Auth, token privacy, payload redaction |
| NFR-08 | Preferences | Quiet/mute/block honored before expensive delivery |
| NFR-09 | Storage | TTL/archive and hot feed retention |
| NFR-10 | Fault tolerance | Outbox/broker/retry/DLQ and provider failover |

### Out of scope

Social interaction implementation, APNs/FCM internal systems, SMS/email provider internals, exact named platform ranking or private architecture.

---

## 03 — Scale

### Capacity assumptions

| Input | Assumption |
|---|---:|
| Daily active users | 300 million |
| Social interactions/day | 10 billion |
| Notification-eligible share | 30% |
| Notification events/day | 3 billion |
| Average payload | 1 KiB |
| Peak/average factor | 10× |
| Push devices/user | 2 |
| Push share | 70% |
| Email share | 5% |
| SMS share | 0.1% |

Calculations:

- `3 billion / 86,400 ≈ 34,722` notification events/second average.
- A 10× peak assumption ≈347,220 events/second.
- `2× device × 70%` push fan-out implies roughly 4.2 billion push jobs/day for 3 billion notifications before grouping/dedup.
- 1 KiB × 3 billion ≈ 2.79 TiB/day event payload before envelope/replication.
- In-app feed writes and push jobs can differ significantly by recipient and aggregation.

Read/write:

- Notification writes/events are write-heavy.
- In-app users create high fan-out read bursts.
- Cache feeds and unread state to avoid hot DB reads.

### Sizing questions

- Engagement eligibility and recipient fan-out.
- Aggregation window and max group size.
- Channel preference and provider limits.
- Notification retention.
- Regional/real-time delivery.
- Push invalid-token cleanup.

---

## 04 — Naive Architecture

### Simplest viable design

A social interaction service directly calls recipient notification APIs and writes records synchronously.

**Components**
- Interaction service
- Notification DB
- Push/email/SMS provider calls

**Flow**
1. Interaction writes state.
2. Interaction service creates notification.
3. It calls external providers synchronously.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

It is easy to explain but couples interaction latency to recipient/preferences/providers, loses events on process failure, duplicates retries, and cannot scale priority/aggregation/fan-out.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Notification storm | Recipient/provider overload | Aggregate/group/rate/priority |
| Duplicate event | Duplicate notification | Event ID/dedup/outbox |
| Interaction coupled to delivery | Slow social writes | Durable outbox/broker |
| Provider outage | Lost/delayed channel | Retry/DLQ/provider fallback |
| Preference drift | Wrong delivery | Authoritative preference cache |
| Block/mute | Undesired notification | Check before generation/delivery |
| Read hot feed | DB overload | Cache/page partition |
| Invalid push token | Waste/provider errors | Token lifecycle cleanup |
| Message broker outage | Event loss/lag | Durable broker/outbox |
| Worker crash | Incomplete processing | Visibility timeout/idempotent |
| Fan-out explosion | Queue/storage cost | Write/read/hybrid fan-out |
| Unread count drift | UI wrong | Conditional aggregate/cache |

---

## 06 — Architecture Evolution

### V1 — Synchronous direct notification

Interaction service writes and calls provider immediately. It couples availability and retry.

### V2 — Durable event/outbox

Interaction state and notification event publish atomically. Broker retries and decouples.

### V3 — Notification processing rules

Recipient/preferences/privacy/template/priority/aggregation are separate from social action.

### V4 — Storage and realtime

Notification store and unread feed are cached; WebSocket/SSE update in-app recipients.

### V5 — Multi-channel delivery

Push/email/SMS workers share a delivery record but provider credentials and retry policy differ.

### V6 — Fan-out aggregation and reliability

Hot recipients use batching and grouped records. DLQ, replay, provider fallback, and reconciliation complete.

### Proposed evolved architecture

1. Interaction service stores state/outbox atomically.
2. Broker delivers notification event.
3. Processor validates/dedupes and resolves recipients.
4. Preference/rules/privacy remove or adapt channels.
5. Aggregator creates/updates notification record.
6. Notification store publishes read/unread feed.
7. Delivery service creates per-channel jobs.
8. Push/email/SMS gateways deliver.
9. Receipts/retries update delivery status.
10. Realtime gateway pushes in-app update.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes API/realtime/delivery control traffic |
| TBD | Social interaction | Source event/outbox |
| TBD | Event ingestion | Validate/version/dedup |
| TBD | Broker | Durable notification events |
| TBD | Notification processor | Recipient/rule/template |
| TBD | Preference service | Channel/mute/block/privacy |
| TBD | Aggregation | Group/dedupe notification |
| TBD | Notification store | Read/unread/history |
| TBD | Delivery service | Channel jobs/retry/status |
| TBD | Push gateway | APNs/FCM/provider |
| TBD | Email/SMS | Provider integrations |
| TBD | Realtime gateway | WebSocket/SSE |
| TBD | Cache | Preferences/feed/unread |
| TBD | DLQ/replay | Recover permanent/poison work |
| TBD | Monitoring | Delivery/latency/dedup |

---

## 08 — Data Flow

### Event to notification

1. Interaction outbox publishes event.
2. Processor validates event ID/schema/recipient.
3. Preference/privacy/block/mute rules run.
4. Aggregation key finds/creates notification record.
5. Notification store updates unread/history.
6. Channel delivery jobs are enqueued.
7. Realtime gateway pushes in-app update.

### Fan-out

**Fan-out on write**
- Generate recipient notification immediately.
- Fast reads.
- Expensive for high-fan-out or blocked recipient.

**Fan-out on read**
- Store source event and merge at recipient read.
- Reduced writes.
- Slower read/rule changes.

**Hybrid**
- Precompute active users/high-priority; merge at read/for aggregate recipients.

### Delivery

1. Channel worker obtains provider credential/token.
2. Sends with idempotency/delivery ID.
3. Provider success/failure updates status.
4. Retry uses bounded exponential backoff/jitter.
5. Permanent failure moves DLQ/token invalid removes device.

### API

`GET /v1/notifications?cursor=...`

`POST /v1/notifications/{id}/read`

`PUT /v1/notification-preferences`

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Interaction DB/outbox fail | Transaction/queue health | Do not emit success; retry outbox |
| Broker outage | Publish/lag/consumer | Durable replay |
| Duplicate event | Event ID | Dedupe state |
| Preference unavailable | Cache/service health | Default safe policy/fail closed |
| Push invalid token | Provider invalid registration | Remove/refresh token |
| Email/SMS provider outage | API failure | Retry/circuit/DLQ |
| Worker crash | Visibility timeout | At-least-once retry |
| Hot recipient | Queue/read latency | Partition/aggregate/backpressure |
| Realtime disconnected | Socket close | In-app poll/sync |
| Notification unread drift | Counter reconcile | Recompute from store |
| Provider duplicate | Delivery ID | Dedupe provider side/receipt |

---

## 10 — Scaling

- Partition broker and notification store by recipient/tenant/event.
- Scale processor/push/email/SMS independently.
- Cache preference and unread state.
- Aggregate repeated events.
- Use fan-out write/read/hybrid.
- Use per-recipient/per-provider rate limits.
- Store hot notification feed in partitions/cache and cold in archive.
- Scale WebSocket gateway separately.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| In-app only | Simple | No offline/push |
| Multi-channel | Reach | Cost/privacy/retry |
| Fan-out write | Fast reads | Recipient amplification |
| Fan-out read | Lower writes | Read/rule complexity |
| At-least-once | Reliable | Duplicate/aggregate |
| Immediate delivery | Fresh | Provider storm |
| Aggregate | Less noise | Delayed detail |

### Required decision record

Context, alternatives, selected model, delivery/cost/privacy consequence, revisit trigger.

---

## 12 — Cost

### Cost categories

Event broker, notification store/cache, processor compute, WebSocket, push/email/SMS provider cost, analytics, retries/DLQ, retention.

### Estimation worksheet

Let:

- `I` = interactions/day
- `E` = eligible notification share
- `R` = average recipient fan-out
- `P` = push share
- `D` = retained notifications

`notification_events/day = I × E`

`notification_records/day ≈ event × R × aggregation_factor`

`push_jobs/day ≈ records × P × devices`

Cost storage/retention/queue/compute/provider separately.

---

## 13 — Security

- Authenticate in-app/push/email/SMS configuration.
- Redact payload/actor/message in logs.
- Use secure provider credential/token storage.
- Honor block/mute/privacy at generation and delivery.
- Encrypt notification data at rest.
- Validate event source/signature/version.
- Rate-limit delivery and abuse.
- Protect deep-link/unread API.
- Audit preference/notification/admin changes.

---

## 14 — Observability

### Metrics

Events ingested, notifications generated, fan-out, dedup, in-app/push/email/SMS success/failure, latency, queue lag, unread count drift, provider retry/DLQ, invalid tokens, and preference suppression.

### Logs/traces

Propagate event/notification/delivery/recipient IDs. Redact content/token/personal data. Trace source/outbox/processor/rule/store/channel/provider.

### Alerts

- Ingest/processor/broker lag.
- Provider failure/invalid token.
- Retry/DLQ growth.
- Realtime socket outage.
- Notification unread drift.
- Preference privacy leak.

---

## 15 — Simulation

### Learning objective

Demonstrate event ingestion, dedupe, aggregation, preference, fan-out, push/email/SMS, retry, DLQ, realtime, and provider failure.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| interactions_per_second | Interactions/s | Slider | 347000 | 1 | 10000000 |
| notification_eligible_share | Eligible share | Slider | 0.30 | 0 | 1 |
| push_share | Push share | Slider | 0.70 | 0 | 1 |
| email_share | Email share | Slider | 0.05 | 0 | 1 |
| sms_share | SMS share | Slider | 0.001 | 0 | 1 |
| duplicate_event_probability | Duplicate event | Slider | 0.01 | 0 | 1 |
| provider_failure_probability | Provider failure | Slider | 0.01 | 0 | 1 |
| aggregation_window_ms | Aggregation window | Slider | 60000 | 100 | 3600000 |
| recipient_fanout | Recipient fanout | Slider | 1 | 1 | 100000 |

### Required scenarios

1. Like creates in-app/push.
2. Duplicate event.
3. Comment reply/mention.
4. Follow/accept/friend.
5. Muted/blocked/preference.
6. Push invalid token.
7. Email/SMS provider outage.
8. WebSocket disconnect.
9. Hot recipient fan-out.
10. Aggregation storm.
11. Worker crash/retry/DLQ.
12. Unread count reconcile.

### Acceptance checks

- Duplicate event no duplicate notification.
- Preference/block/mute honored.
- At-least-once channel may repeat but provider/dedup handles.
- Aggregation output stable.
- Provider failure retries bounded/DLQ.
- Realtime disconnect falls back to polling/feed.

---

## 16 — Design Challenge

Build a social notification platform for billions of events/day across in-app/push/email/SMS.

**Requirements**
- Event/outbox/broker.
- Recipient/rules/preferences.
- Aggregation/dedup.
- In-app/read/unread.
- Push/email/SMS.
- Retry/DLQ/realtime.
- Privacy/security/observability.
- Capacity/cost.

**Learner deliverables**
1. Architecture/data flow.
2. Event schema/outbox.
3. Processor/rules/preference.
4. Storage/fan-out/aggregation.
5. Channel/retry/DLQ.
6. Privacy/security.
7. Capacity/cost.
8. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Generation vs delivery? | Event state/records vs channel provider |
| Q02 | Beginner | At-least-once means? | Possible duplicate; dedup ID required |
| Q03 | Intermediate | How is fan-out implemented? | Write/read/hybrid by recipient |
| Q04 | Intermediate | What does outbox solve? | DB/event consistency |
| Q05 | Intermediate | How are preferences enforced? | Recipient policy before channel |
| Q06 | Intermediate | How are notifications aggregated? | Key/time/template/actors |
| Q07 | Advanced | How are hot recipients handled? | Partition/aggregate/cache/backpressure |
| Q08 | Advanced | How is push duplicate avoided? | Delivery/event ID/provider support |
| Q09 | Advanced | How is unread count correct? | Conditional update/reconcile |
| Q10 | Advanced | How is provider outage handled? | Retry/circuit/DLQ/provider fallback |
| Q11 | Advanced | How are blocked/muted users excluded? | Privacy/rule before record/job |
| Q12 | Advanced | How is realtime disconnected? | In-app poll/sync cursor |
| Q13 | Advanced | How is notification payload secured? | Redact/token/least privilege |
| Q14 | Advanced | How is a dead letter replayed? | Original event/delivery ID/audit |
| Q15 | Advanced | Strong vs eventual consistency? | Store strong; feed/realtime/push eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Event, recipient, channels |
| Architecture/data flow | 15 | Outbox, broker, processor, store |
| Reliability/dedup | 20 | At-least-once, outbox, delivery ID |
| Fan-out/aggregation | 15 | Write/read/hybrid, grouping |
| Channel/realtime | 15 | Push, email, SMS, WebSocket |
| Privacy/security/preferences | 15 | Block/mute/secure/redact |
| Observability/cost | 10 | Metrics, DLQ, cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
