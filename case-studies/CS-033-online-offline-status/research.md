# CS-033 — Design an Online/Offline Status System

> **Content status:** Educational reference design. This document proposes an online/offline status architecture for messaging and collaboration applications. It does not describe a named private implementation. Latency, TTL, and workload figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 33 in Category B: Communication & Collaboration. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-033 |
| System name | Online/Offline Status System |
| Real-world reference | Messaging, collaboration, social, support, and conferencing platforms use similar connectivity models |
| Category | Communication & Collaboration |
| Category number | B |
| Case number | 33 |
| Difficulty | Intermediate |
| Short description | A low-latency distributed system that detects authenticated device connections, heartbeat liveness, graceful/abnormal disconnects, multi-session status, last-seen state, privacy, and real-time fan-out. |
| Primary users | Mobile/web clients, contacts, chat/group services, operations, privacy administrators |
| Key concepts | WebSocket, heartbeat, TTL leases, session aggregation, last-seen, event fan-out, Redis, broker, eventual consistency |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-05 |

### Scope and assumptions

- The primary example is a messaging application.
- Online means at least one authorized active device/session is connected and recently heartbeating.
- Offline means no active session remains or heartbeat lease expires.
- Last-seen is updated only on meaningful transitions and restricted by privacy policy.
- Presence updates are eventually consistent and may be stale for tens of seconds.
- Multiple devices are aggregated into account-level state.

---

## 01 — Story

A user opens a messaging application on a phone and establishes an authenticated WebSocket. The connection gateway registers a device session and its heartbeat lease. The status service marks the account online and publishes an update to authorized subscribers.

If the phone closes normally, a disconnect event removes the session. If connectivity is lost, the application cannot send that event. Heartbeat TTL then expires the session. The account becomes offline only after no active device session remains.

### Actors

1. **Client:** Opens sessions, authenticates, sends heartbeats, sends graceful disconnect, receives status.
2. **API Gateway/load balancer:** Routes REST and persistent connection traffic.
3. **Authentication:** Validates device/account/session credentials.
4. **WebSocket gateway:** Terminates device connections and owns socket state.
5. **Connection manager:** Maps user/device/session/gateway/epoch.
6. **Status service:** Computes online/offline aggregate state.
7. **Heartbeat manager:** Refreshes leases and expires missed sessions.
8. **Redis cluster:** Stores hot sessions, leases, aggregate status, and bulk lookups.
9. **Broker:** Carries status transition events.
10. **Fan-out service:** Delivers updates to authorized subscribers.
11. **Persistent database:** Stores last-seen policy, privacy, and audit.
12. **Monitoring:** Measures freshness, disconnect, fan-out, and resource health.

### Core user journey

1. Client authenticates and opens WebSocket.
2. Gateway registers user/device/session and epoch.
3. Status service creates or refreshes account online state.
4. Redis stores session lease with TTL.
5. Authorized subscribers receive online status.
6. Client sends heartbeats and reconnects without duplicate online events.
7. Graceful disconnect removes one session and recalculates account state.
8. Unexpected disconnect leaves a lease that expires.
9. Last session creates offline/last-seen transition.
10. Bulk contact query returns privacy-filtered statuses.

### Problem boundaries

This case covers connection registration, heartbeat failure detection, session aggregation, status distribution, privacy, bulk queries, and recovery. It does not implement chat message delivery, an identity system, social graph storage, or a named private product architecture.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Detect authenticated connection and mark online | Must |
| FR-02 | Process graceful disconnect | Must |
| FR-03 | Detect unexpected network/app/device loss | Must |
| FR-04 | Track multiple sessions/devices | Must |
| FR-05 | Mark offline only after no active session remains | Must |
| FR-06 | Maintain privacy-controlled last-seen | Should |
| FR-07 | Deliver status changes to authorized subscribers | Must |
| FR-08 | Return status for bulk contact lists | Must |
| FR-09 | Prevent duplicate connect/disconnect events | Must |
| FR-10 | Recover status after gateway/Redis/broker failure | Must |
| FR-11 | Support reconnection and session epoch changes | Must |
| FR-12 | Apply stale-status freshness bounds | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Status update latency | Illustrative p95 < 1 second for local subscribers |
| NFR-02 | Heartbeat failure detection | Bounded by heartbeat TTL and network margin |
| NFR-03 | Availability | 99.95% for status API/subscription |
| NFR-04 | Consistency | Eventual; stale states may temporarily occur |
| NFR-05 | Connection scale | Millions of concurrent sessions per gateway cluster |
| NFR-06 | Memory efficiency | Compact TTL-bounded session state |
| NFR-07 | Privacy | Viewer authorization before status data is exposed |
| NFR-08 | Duplicate safety | Epoch/session/message de-duplication |
| NFR-09 | Reconnect efficiency | New epoch and cursor, no full state rebuild |
| NFR-10 | Observability | Freshness, heartbeats, fan-out, stale and failure metrics |

### Out of scope

Social graph implementation, chat delivery, exact mobile OS power behavior, verified private provider architecture.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 500 million |
| Daily active users | 200 million |
| Peak concurrent sessions | 100 million |
| Average devices/account | 2 |
| Heartbeat interval | 30 seconds |
| Heartbeat TTL | 75 seconds |
| Average subscribers/user | 500 |
| Reconnect share | 10% of devices/hour |

Heartbeat RPS is approximately `100 million / 30 ≈ 3.33 million heartbeats/second`, before jitter and reconnect traffic.

A status transition to 500 subscribers yields 500 status deliveries. One million account transitions per second can theoretically require 500 million fan-out updates/second before coalescing, privacy filtering, or digest batching. The design must not assume a direct N×M push pattern at peak.

### Sizing questions

- Is status region-local or global?
- How stale can status be?
- How many devices/account are typical?
- How frequent are subscribe/bulk queries?
- How much of last-seen is retained?
- What privacy and region residency constraints apply?

---

## 04 — Naive Architecture

### Simplest viable design

One WebSocket server stores `user_id -> online/offline` in memory. It sets online on connect and offline on disconnect.

**Components**
- WebSocket server
- User status map
- Subscribers

**Flow**
1. User connects.
2. Status becomes online.
3. Subscriber receives update.
4. User disconnects.
5. Status becomes offline.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

This design is easy to explain but fails on crashes, network loss, multi-device users, distributed gateways, privacy, and high subscriber fan-out.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Multi-device disconnect | One device marks account offline while another is active | Session count/aggregate state |
| Crash/network loss | Status remains online | Heartbeat lease and TTL |
| Flapping | Subscribers receive noisy updates | Grace/debounce/hysteresis |
| False offline | Slow heartbeat due to network jitter | TTL margin and jitter |
| Stale gateway state | Delayed reconnect and events | Epoch/session version |
| Redis outage | Status unavailable | Replica/degrade/cached fallback |
| Hot subscriber | Fan-out overload | Partition/coalesce/digest |
| Privacy leak | Restricted viewer sees status | Policy check before fan-out |
| Last-seen storm | Database write amplification | Coarse/meaningful transition writes |
| Broker delay | Status update lag | Partition/metrics/replay |
| Duplicate event | Duplicate UI updates | Event ID/epoch dedup |
| Cross-region split | Conflicting account state | Regional ownership/reconciliation |

---

## 06 — Architecture Evolution

### V1 — Boolean status

One server stores online/offline. It cannot survive distributed gateway failure.

### V2 — Session registry

Each device/session has a state and gateway identity. Account status derives from active session count.

### V3 — Heartbeat lease

Heartbeat refreshes lease TTL. Missed heartbeats expire stale sessions.

### V4 — Distributed state

Redis or equivalent stores sessions and account aggregates. A broker carries transitions.

### V5 — Privacy and fan-out

Subscription and privacy policy filter every delivered status.

### V6 — Regional recovery

Region-local gateways and Redis/broker clusters reconcile stale state, with bounded freshness.

### Proposed evolved architecture

1. Client authenticates and establishes WebSocket.
2. Gateway registers session/device/epoch and heartbeat lease.
3. Redis stores session and account aggregate state.
4. Status service recomputes only account-level transitions.
5. Broker publishes versioned status event.
6. Subscription manager finds authorized viewers.
7. Fan-out sends delta/coalesced update.
8. Heartbeat manager refreshes/expires leases.
9. Graceful disconnect removes session immediately.
10. Bulk status API performs authorized batched lookup.

### Connection lifecycle

**User comes online**
- Authentication succeeds.
- Session/gateway/epoch record is registered.
- Redis TTL starts.
- Account aggregate becomes online.
- Online event is published once.

**User remains online**
- Client sends heartbeat.
- Server refreshes TTL and heartbeat timestamp.
- Account status remains unchanged.

**Graceful disconnect**
- Client sends disconnect.
- Session is removed.
- Remaining session count determines account state.

**Unexpected disconnect**
- Heartbeats stop.
- TTL expires.
- Last session removal marks offline.
- Last-seen updates only on accepted transition.

### Heartbeat model

Example:

- Heartbeat interval: 30 seconds.
- TTL: 75 seconds.
- Jitter: ±5 seconds.
- Grace period: 10 seconds after disconnect TTL.

A 75-second TTL tolerates 1–2 missed heartbeats and brief network loss. Frequent heartbeats increase Redis/broker/gateway load and battery cost.

### Session record

| Field | Purpose |
|---|---|
| session_id | Unique socket/session |
| user_id | Account |
| device_id | Device |
| gateway_id | Owning gateway |
| epoch | Reconnect generation |
| heartbeat_at | Last refresh |
| expires_at | TTL deadline |
| status_version | State de-duplication |

Use `(session_id, epoch)` for stale-event validation.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes persistent connection and API traffic |
| TBD | Client | Auth, WebSocket, heartbeat, reconnect |
| TBD | API Gateway | REST status/bulk/subscription APIs |
| TBD | Authentication | Validates user/device/session |
| TBD | WebSocket Gateway | Terminates sockets |
| TBD | Connection Manager | Session/epoch/gateway mapping |
| TBD | Status Service | Aggregate account online/offline |
| TBD | Heartbeat Manager | Lease refresh/expiry |
| TBD | Redis Cluster | Session/account/TTL/bulk cache |
| TBD | Message Broker | Status transition event |
| TBD | Status Processor | Receives/reconciles transitions |
| TBD | Fan-out | Authorized viewer delivery |
| TBD | Persistent DB | Privacy/last-seen/audit |
| TBD | Monitoring | Freshness, churn, queue, sockets |

---

## 08 — Data Flow

### Flow A: Connect

1. Authenticated client establishes WebSocket.
2. Gateway registers session.
3. Redis writes session lease and account aggregate.
4. Status service emits online event if transition is new.
5. Subscription/fan-out sends update to viewers.

### Flow B: Heartbeat

1. Client sends heartbeat.
2. Gateway validates session/epoch.
3. Redis TTL refreshes.
4. Heartbeat timestamp updates.
5. Account status remains online; no fan-out.

### Flow C: Graceful disconnect

1. Client sends disconnect.
2. Gateway removes session.
3. Status service recalculates.
4. Other active session keeps account online.
5. Last session emits offline.

### Flow D: Unexpected disconnect

1. Socket drops or application crashes.
2. Heartbeats stop.
3. TTL expires.
4. Session manager removes stale session.
5. Status becomes offline after last-device removal.

### Flow E: Subscriber/bulk status

1. Viewer subscribes or queries contacts.
2. Status service loads privacy policy.
3. Redis pipeline/mget retrieves statuses.
4. Response includes only permitted status/last-seen.
5. Status events are streamed with coalescing.

### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant G as WebSocket Gateway
    participant S as Status Service
    participant R as Redis
    participant B as Broker
    participant V as Viewer
    C->>G: Authenticate + connect
    G->>R: Register session + TTL
    G->>S: Recompute account state
    S-->>B: Online transition
    B-->>V: Authorized online status
    loop Heartbeats
        C->>G: Heartbeat
        G->>R: Refresh TTL
    end
    C--xG: Unexpected disconnect
    R-->>S: Lease expires
    S-->>B: Offline transition
    B-->>V: Authorized offline/last-seen
```

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Gateway crash | Socket close/heartbeat lease | TTL expiry/reconnect |
| Redis outage | Health/command error | Replica/fallback/bounded stale |
| Broker outage | Publish lag/error | Retry/replay/digest |
| Network partition | Missed heartbeat | Lease expiration/reconcile |
| Stale epoch event | Session/epoch mismatch | Drop/reconcile |
| Heartbeat storm | RPS/latency | Jitter/batching/partition |
| Duplicate disconnect | Idempotency key/session | No-op |
| Multi-device race | Session count mismatch | Atomic session set and version |
| Privacy policy stale | Policy version mismatch | Refuse update/fetch latest |
| Hot user fan-out | Queue/socket backlog | Coalesce/digest/partition |
| Database outage | Last-seen/privacy API error | Cache/fail closed |

---

## 10 — Scaling

- Partition sessions and account state by user hash.
- Partition Redis cluster by status key.
- Scale gateways for socket and heartbeat capacity.
- Scale broker and fan-out by subscriber partition.
- Pipeline bulk status reads.
- Coalesce rapid transitions.
- Apply grace/hysteresis to avoid flap.
- Deploy regional gateways and reconcile cross-region.
- Cache privacy policy with bounded TTL and explicit revocation.

At 100 million sessions, heartbeat RPS, socket memory, Redis operations, broker events, and subscriber sockets must be planned independently.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| Strong consistency | Accurate status | Low availability/latency cost |
| Eventual status | High scale | Temporary stale |
| Per-device state | Correct aggregation | More keys/updates |
| Boolean user key | Fast lookup | Device incorrectness |
| Exact last-seen | Useful | Privacy/write cost |
| Coarse last-seen | Privacy/scale | Less precision |
| Direct fan-out | Immediate | Cost/amplification |
| Digest/batch | Efficient | Delayed updates |

Major decisions record context, alternatives, consequence, fallback, and revisit trigger.

---

## 12 — Cost

### Cost categories

Socket gateway CPU/memory, load balancing, Redis memory/operations, broker events, persistent DB, cross-region traffic, monitoring/logging, and API compute.

### Estimation worksheet

Let `S` = concurrent sessions, `H` = heartbeat interval, `T` = transitions/second, `F` = subscribers/transition.

`heartbeat_rps ≈ S / H`

`fanout_updates/s ≈ T × F × privacy_delivery_ratio`

Monthly cost includes gateways, Redis, broker, database, cross-region traffic, logs, and socket delivery. Values are estimates.

---

## 13 — Security

- Authenticate WebSocket and REST status access.
- Bind session to tenant/user/device and gateway epoch.
- Revoke stale device/session and update status.
- Apply privacy settings before fan-out and bulk retrieval.
- Rate-limit heartbeats, subscribe, and bulk queries.
- Protect Redis/broker credentials and tenant partitions.
- Prevent status enumeration and contact scraping.
- Redact session/device IDs in ordinary logs.
- Audit privacy changes, session revocation, and bulk exports.

---

## 14 — Observability

### Metrics

Active sessions, gateway sockets, heartbeat RPS, missed heartbeats, TTL expirations, online/offline transitions, transition lag, subscriber fan-out, Redis hit/latency, broker lag, stale events, privacy denials, reconnect rate, and last-seen writes.

### Logs and traces

Propagate session/user/tenant/epoch IDs. Redact phone numbers, content, precise location, and device identifiers as appropriate. Sample heartbeat events.

### Alerts

- Heartbeat miss/TTL spike.
- Redis/broker/gateway failure.
- Status transition lag.
- Fan-out backlog.
- Privacy denial anomalies.
- Socket/memory saturation.
- Region split or stale epoch spike.

---

## 15 — Simulation

### Learning objective

Demonstrate connect/heartbeat/disconnect, multi-device aggregation, TTL, stale epoch, privacy, fan-out, flapping, bulk status, Redis/broker failure, and regional recovery.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_sessions | Concurrent sessions | Slider | 100000000 | 100 | 1000000000 |
| devices_per_user | Devices/user | Slider | 2 | 1 | 20 |
| heartbeat_interval_seconds | Heartbeat interval | Slider | 30 | 5 | 300 |
| heartbeat_ttl_seconds | Heartbeat TTL | Slider | 75 | 10 | 900 |
| subscribers_per_transition | Subscribers/transition | Slider | 500 | 0 | 100000 |
| redis_failure_probability | Redis failure probability | Slider | 0 | 0 | 1 |
| broker_failure_probability | Broker failure probability | Slider | 0 | 0 | 1 |
| network_loss_probability | Network loss probability | Slider | 0.01 | 0 | 1 |
| graceful_disconnect_share | Graceful disconnect share | Slider | 0.60 | 0 | 1 |
| flapping_probability | Flapping probability | Slider | 0.01 | 0 | 1 |

### Required scenarios

1. Connect, heartbeat, graceful disconnect.
2. One device disconnect with one remaining.
3. Missed heartbeat and TTL expiry.
4. Reconnect with stale old epoch.
5. Privacy-hidden viewer.
6. Bulk contact retrieval.
7. Redis/broker/gateway failure.
8. Rapid flapping.
9. Subscriber hot spot.
10. Regional partition/reconciliation.
11. Last-seen write storm.
12. Duplicate disconnect event.

### Acceptance checks

- Last session determines offline.
- TTL expiry handles abnormal loss.
- Old epochs are rejected.
- Privacy executes before fan-out.
- Duplicate session removal is no-op.
- Flapping is debounced.
- Simulation values are estimates.

---

## 16 — Design Challenge

Design an online/offline status platform for 200 million active users and 100 million concurrent sessions.

**Requirements**
- Authenticated WebSocket lifecycle.
- Heartbeat and TTL failure detection.
- Multi-device session aggregation.
- Last-seen/privacy/bulk status.
- Broker/fan-out/coalescing.
- Redis/gateway/broker failure recovery.
- Duplicate/stale epoch handling.
- Regional and observability plan.

**Learner deliverables**
1. Requirements and capacity assumptions.
2. Naive/evolved diagrams.
3. Session/state/heartbeat model.
4. Sequence for online/offline.
5. Privacy/bulk/fan-out design.
6. Failure/recovery.
7. Scaling/cost/trade-offs.
8. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | How is a user marked online? | Valid authenticated session plus heartbeat |
| Q02 | Beginner | How is offline detected? | Graceful remove or heartbeat/TTL expiry |
| Q03 | Intermediate | Why can one disconnect leave user online? | Other devices/sessions remain |
| Q04 | Intermediate | Why not mark offline immediately on socket loss? | Network jitter/reconnect grace |
| Q05 | Intermediate | How does status become eventually consistent? | Distributed heartbeat, broker, and cache lag |
| Q06 | Intermediate | How is privacy enforced? | Policy before subscription/fan-out/bulk |
| Q07 | Advanced | How do stale epochs get rejected? | Session/epoch/version validation |
| Q08 | Advanced | How does Redis fail safely? | Replica/fallback bounded stale/degrade |
| Q09 | Advanced | How is fan-out scalable? | Partition/coalesce/digest/privacy batch |
| Q10 | Advanced | How are heartbeats cost-controlled? | Jitter, TTL, batching, partition |
| Q11 | Advanced | How is flapping prevented? | Grace/debounce/hysteresis |
| Q12 | Advanced | How does reconnect preserve status? | New epoch and no aggregate duplicate |
| Q13 | Advanced | How is last-seen accurate? | Meaningful transition/coarse policy |
| Q14 | Advanced | How does region split reconcile? | Region ownership and reconciliation |
| Q15 | Advanced | How is bulk status efficient? | Pipeline/mget/cache/pagination |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements and scale | 10 | Sessions, heartbeat, freshness |
| Architecture/data flow | 15 | Gateway, Redis, broker, fan-out |
| Connection lifecycle | 20 | Connect/disconnect/TTL/multi-device |
| Privacy/security | 15 | Auth, privacy, enumeration, audit |
| Scalability/fan-out | 15 | Partition, coalesce, bulk |
| Reliability/recovery | 15 | Redis/broker/gateway/region |
| Observability/cost | 10 | Metrics, logs, alerts, cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
