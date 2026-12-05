# CS-032 — Design a Presence System

> **Content status:** Educational reference design. This document proposes a scalable presence architecture for communication applications; it does not claim to describe the private implementation of any named product. Capacity, latency, and TTL figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 32 in Category B: Communication & Collaboration. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-032 |
| System name | Presence System |
| Real-world reference | Chat, collaboration, social, gaming, conferencing, and support platforms use presence patterns |
| Category | Communication & Collaboration |
| Category number | B |
| Case number | 32 |
| Difficulty | Intermediate |
| Short description | A low-latency, highly concurrent service that tracks online, offline, idle, away, busy, and Do Not Disturb status across distributed devices and delivers subscribed updates. |
| Primary users | Chat users, contacts/groups, applications, operations, privacy administrators |
| Key concepts | Heartbeats, TTL, WebSocket, device/session aggregation, subscriptions, fan-out, Redis, message broker, eventual consistency |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-05 |

### Scope and assumptions

- The primary example is a messaging application, but the design applies to collaboration and gaming systems.
- Presence is approximate and may be stale. Strong consistency is not required for all subscribers.
- A user may have several active devices. The account-level state must aggregate multiple sessions.
- Heartbeats detect unexpected disconnection. Graceful disconnect removes one session immediately.
- Privacy settings determine whether a viewer receives full, coarse, last-seen, or no presence.
- Redis or another distributed in-memory store holds hot state; persistent storage stores privacy/configuration and optional last-seen history.

---

## 01 — Story

A messaging user opens the application on a phone and laptop. The system authenticates both devices, registers active sessions, receives periodic heartbeats, aggregates the sessions into an account-level online state, and delivers updates only to authorized contacts or group subscribers.

When a network fails, the client may not send a graceful disconnect. The server relies on missed heartbeats and a TTL/lease expiration to mark the session stale. If another device remains active, the account stays online. Only the last active session may cause a transition to offline.

### Actors

1. **Client application:** Connects, authenticates, sends heartbeats/activity, receives presence updates.
2. **API Gateway/load balancer:** Routes REST subscriptions/bulk queries and routes persistent connections.
3. **Connection Gateway:** Terminates WebSockets and owns active session state.
4. **Presence Service:** Aggregates session state and publishes account-level transitions.
5. **Session Manager:** Maps user/device/session to gateway and lease.
6. **Heartbeat Manager:** Processes heartbeats and expires missed leases.
7. **Presence State Store:** Stores hot state and TTL, backed by Redis or equivalent.
8. **Subscription Manager:** Finds authorized subscribers and privacy policy.
9. **Fan-out service:** Sends state changes to interested WebSocket/notification clients.
10. **Persistent database:** Stores privacy preferences, last-seen policy, and audit/configuration.
11. **Message broker:** Carries heartbeats and presence transitions across distributed components.
12. **Monitoring service:** Measures freshness, connection, expiration, and fan-out health.

### Core user journey

1. Client authenticates and establishes a WebSocket.
2. Connection Gateway registers a device/session and heartbeat lease.
3. Presence Service records the session as online or resumes the existing account state.
4. Authorized subscribers receive an online update.
5. Client sends heartbeats and application activity signals.
6. Presence Service converts sustained inactivity to idle/away under policy.
7. Graceful disconnect removes one session and recalculates account state.
8. Network loss leaves the lease unrefreshed; expiration removes the stale session.
9. When no active session remains, the account may become offline and a last-seen timestamp is stored.
10. Subscriber viewers receive only privacy-permitted presence data.

### Problem boundaries

The case covers connection lifecycle, heartbeat leases, session aggregation, privacy subscriptions, fan-out, bulk retrieval, failure recovery, and capacity. It does not implement a full chat protocol, identity provider, social graph, or physical device battery algorithm.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Establish an authenticated presence WebSocket session | Must |
| FR-02 | Mark a user online when a valid session becomes active | Must |
| FR-03 | Detect unexpected disconnect with missed heartbeats/TTL | Must |
| FR-04 | Aggregate multiple devices and sessions into account state | Must |
| FR-05 | Mark sustained inactivity idle or away | Should |
| FR-06 | Allow manual availability such as busy or Do Not Disturb | Should |
| FR-07 | Subscribe/view authorized user/group presence | Must |
| FR-08 | Retrieve bulk presence for contacts | Must |
| FR-09 | Return last-seen according to privacy policy | Should |
| FR-10 | Add/remove subscriptions and prevent unauthorized fan-out | Must |
| FR-11 | Rebuild presence after gateway or network failure | Must |
| FR-12 | Distinguish connection presence, activity state, and desired status | Must |
| FR-13 | Handle stale, duplicate, and out-of-order presence events | Must |
| FR-14 | Emit presence metrics/audit while minimizing sensitive data | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Presence update latency | Illustrative p95 < 1 second for an authorized subscriber |
| NFR-02 | Heartbeat freshness | Heartbeat TTL based on interval plus network/jitter margin |
| NFR-03 | Availability | 99.95% for presence query and subscription APIs |
| NFR-04 | Consistency | Eventual; stale states must be bounded and eventually reconcile |
| NFR-05 | Connection concurrency | Hundreds of thousands to millions of sessions per gateway cluster |
| NFR-06 | Memory | State per session is compact and TTL-bounded |
| NFR-07 | Privacy | Viewer authorization and hidden/last-seen policy apply before fan-out |
| NFR-08 | Scalability | Partition state and subscriptions by user/group |
| NFR-09 | Network efficiency | Coalesce churn and use bulk/delta updates |
| NFR-10 | Recovery | Gateway replacement reconstructs or expires leased sessions |

### Out of scope

A complete social graph, mobile OS heartbeat scheduling, group chat delivery, identity provider, or verified private product implementation.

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
| Idle threshold | 5 minutes |
| Average subscriptions/user | 500 |
| Online state fan-out | 20 average subscribers/user |
| Presence update peak | 10 million transitions/second at extreme assumption |

At 100 million sessions, each 30-second heartbeat produces approximately `3.33 million heartbeats/second` without jitter. At 20 subscribers per update, 10 million state transitions could create 200 million fan-out deliveries before subscription privacy/deduplication.

### Capacity implications

- Redis/session state should hold compact device/session and user aggregate records.
- Heartbeat traffic is dominated by the number of devices, not users.
- Connection gateways must reserve memory for sockets and heartbeat indexes.
- Subscription fan-out is often larger than heartbeat traffic.
- Coalesce duplicate online/offline transitions to avoid status flapping.
- Bulk contact retrieval should be batched rather than performing one Redis command per user.
- Historical last-seen writes should be sampled or updated only on meaningful transitions.

### Production sizing questions

- Is presence global or region-local?
- How precise must idle/typing/last-seen be?
- What fan-out fan-in policy is used for groups?
- How are privacy and shadow/bot accounts handled?
- What stale window is acceptable?
- Is Redis cluster or distributed KV preferred?

---

## 04 — Naive Architecture

### Simplest viable design

One server maps user ID to a boolean online status. Clients open WebSocket connections; the server sets online on connect and offline on disconnect.

**Components**
- Client
- WebSocket server
- In-memory user-to-status map

**Flow**
1. Client connects.
2. Server sets status online.
3. Server sends status to subscribers.
4. Client disconnects.
5. Server sets status offline.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

The model explains connection-to-status updates but fails with multiple devices, node loss, missed heartbeats, distributed gateways, privacy, subscriptions, and high fan-out.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Multiple devices | One disconnect marks user offline while another remains active | Device/session aggregation |
| No heartbeat | Crash or network loss looks like eternal online | TTL lease + expiry worker |
| Flapping | Connect/disconnect churn | Hysteresis/debounce/grace period |
| Hot user | High subscriber fan-out | Partition, coalesce, group sharding |
| Redis failure | Presence state unavailable | Replicas, local cache, degrade |
| Cross-region divergence | Conflicting online state | Region-local ownership + reconciliation |
| Privacy leak | Restricted viewer sees presence | Authorization before fan-out |
| Subscription explosion | Memory/network cost | Reverse index, limits, delta/bulk updates |
| Stale last-seen | Incorrect privacy data | Coarse TTL/meaningful transition |
| Heartbeat amplification | Gateway/broker overload | Jitter, batching, broker partition |
| Gateway split brain | Two servers own session truth | Lease/epoch and session registry |
| Idle ambiguity | Incorrect away state | Activity signal plus policy threshold |
| Event replay | Duplicate updates | Event version/session/lease checks |
| Bulk fan-out | Contact-list query overload | Pipeline/mget and bounded pagination |

---

## 06 — Architecture Evolution

### V1 — Connection boolean

A server maps each connection to online/offline. It is simple but cannot aggregate devices or survive a crash.

### V2 — Session and user aggregation

Each device/session has a lease. Account state is derived from active session count and desired status.

### V3 — Heartbeat and TTL

Connection heartbeat refreshes a lease. A missed lease is expired and session removal is reconciled.

### V4 — Distributed presence store

Gateways publish session updates to Redis/State Store. The store supports partitioning, TTL, bulk reads, and subscription indexes.

### V5 — Subscription and privacy fan-out

The subscription manager checks visibility and coalesces updates for authorized subscribers.

### V6 — Multi-region and degraded operation

Region-local presence and globally replicated privacy/last-seen state are separated. Missing remote updates are bounded/stale rather than strongly blocked.

### Proposed evolved architecture

1. Client authenticates and establishes a WebSocket through a load balancer.
2. Connection Gateway creates a session record and gateway/epoch lease.
3. Session Manager registers device and account with a heartbeat TTL.
4. Presence Service computes account state: offline, idle, online, busy, etc.
5. State Store persists hot session/account state with TTL.
6. Subscription Manager loads authorized viewer relationships or privacy policy.
7. Broker carries presence transition events.
8. Fan-out Service updates authorized connections or queues digest updates.
9. Expiry worker removes stale session and rechecks account state.
10. Bulk API reads a bounded set of user states using batch cache operations.

### Presence lifecycle

**Connect**
- Authenticate.
- Register gateway, device, session, epoch, and TTL.
- Publish online if no active session existed.
- Notify authorized subscribers.

**Heartbeat**
- Validate session lease and epoch.
- Refresh TTL and last-heartbeat timestamp.
- Do not publish if user aggregate state is unchanged.

**Idle**
- Track recent meaningful activity.
- After configured inactivity, publish idle/away once.
- Activity resumes and the state returns online.

**Disconnect**
- Graceful disconnect removes session immediately.
- Abnormal disconnect waits for TTL expiration.
- Account state remains online if another valid session exists.
- Last session becomes offline and stores coarse last-seen.

### Heartbeat model

- Client sends every 30 seconds with jitter.
- Server TTL is 75 seconds to absorb network delay.
- Missed lease expiry removes session.
- Heartbeat and activity updates are versioned to reject stale old-gateway events.
- Graceful disconnect has lower delay than lease expiry.

### Privacy states

| Viewer policy | Returned data |
|---|---|
| Everyone | Online/offline/idle and allowed last-seen |
| Contacts | Coarse presence and approved last-seen |
| Nobody | No presence, offline placeholder or hidden |
| Custom | Per-contact/group rules |

Privacy is evaluated at fan-out and bulk-read time. Hidden status must not leak through timing, error, or separate last-seen endpoints.

### State model

| Key concept | Example fields |
|---|---|
| Session | session_id, user_id, device_id, gateway_id, epoch, heartbeat_at, expires_at, activity_at |
| Account presence | user_id, state, active_session_count, last_seen_at, manual_status, version |
| Subscription | subscriber_id, target_id, scope, privacy_version |
| Event | event_id, user_id, from_state, to_state, device/session source, sequence, timestamp |

Use TTL and version checks. A state transition is valid only if its session/epoch is still active or it is a new authoritative lease version.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes API and persistent connection traffic |
| TBD | Client Application | Maintains connection, heartbeat, activity, and privacy UI |
| TBD | API Gateway | REST/bulk subscription endpoints and auth |
| TBD | Authentication | Validates user/device/session |
| TBD | Connection Gateway | Terminates WebSocket and owns session sockets |
| TBD | Session Manager | Maps session/device/gateway/epoch |
| TBD | Presence Service | Aggregates devices and publishes transitions |
| TBD | Heartbeat Manager | Refreshes and expires session leases |
| TBD | Presence State Store | Redis/cluster hot state |
| TBD | Subscription Manager | Viewer/subscription/privacy matching |
| TBD | Fan-out Service | Coalesces and dispatches updates |
| TBD | Message Broker | Distributes presence events |
| TBD | Persistent DB | Privacy, last-seen policy, audit/config |
| TBD | Monitoring | Health, freshness, churn, fan-out, queue |

### Component interactions

- Client → load balancer → connection gateway → authentication/session manager.
- Gateway/heartbeat → presence service/session state.
- Presence state → broker → subscription/fan-out.
- Subscriber WebSocket → fan-out.
- Bulk API → state store/persistent privacy policy.
- Gateway failure → lease expiration/reconciliation.

---

## 08 — Data Flow

### Flow A: Connect

1. Authenticated client opens WebSocket.
2. Gateway registers session and epoch.
3. Session store writes user/session lease.
4. Presence service recomputes account state.
5. Privacy/subscription service identifies viewers.
6. Broker/fan-out sends online update.

### Flow B: Heartbeat

1. Client sends heartbeat every 30 seconds.
2. Gateway validates session/epoch.
3. Lease TTL refreshes to 75 seconds.
4. Presence account state remains unchanged.
5. No subscriber update is emitted unless activity state changes.

### Flow C: Idle and manual status

1. Activity signal arrives or inactivity timer expires.
2. Presence service evaluates user desired/manual and connection state.
3. Transition online→idle or state override.
4. Versioned event is emitted once.
5. Manual busy/Do Not Disturb may supersede idle until cleared.

### Flow D: Disconnect

1. Graceful disconnect removes session.
2. Session count is recalculated.
3. If a second session remains, state stays online.
4. Last session triggers offline/last-seen.
5. Unexpected disconnect waits for TTL expiration.

### Flow E: Subscription and bulk retrieval

1. Viewer subscribes to users/groups.
2. Subscription manager stores reverse index and privacy policy.
3. On event, fan-out checks authorization/version.
4. Bulk API uses Redis pipeline/mget and privacy policy for 1–N users.
5. Response is bounded, delta-friendly, and degrades on cache miss.

### Flow F: Gateway failure

1. Gateway heartbeat lease stops.
2. Heartbeat expiry worker removes stale sessions.
3. Presence recomputes account state.
4. Broker emits state change or no-op if another session remains.
5. Reconnection obtains a new epoch; stale events with old epoch are ignored.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Gateway crash | Socket close/lease expiry | TTL expiry and state reconciliation |
| Redis outage | Command/cluster health | Replicas/read fallback; bounded stale/unavailable |
| Broker outage | Publish/lag errors | Local notification or replay durable event |
| Network partition | Heartbeats missing | Lease expiry in partition; reconcile epoch |
| Heartbeat storm | Gateway/broker load | Jitter, batching, coalescing |
| Subscription fan-out hot spot | Queue/connection latency | Partition, sampling, digest, rate limit |
| Privacy policy stale | Policy version mismatch | Reject update until policy refresh |
| Stale state event | Sequence/epoch mismatch | Drop or reconcile |
| Presence flapping | Rapid transitions | Hysteresis/debounce grace |
| Last-seen write storm | DB/write metrics | Sample/coarse timestamp, async write |
| Bulk query hot list | Query latency/cache miss | Pipeline/mget, pagination, cache |
| Manual status race | Desired status/version conflict | Latest accepted version wins |

---

## 10 — Scaling

- Partition sessions/accounts by user hash and gateways by region/hash.
- Scale connection gateways for active sockets and heartbeat CPU.
- Scale Redis by cluster shard and replica.
- Partition broker topics by user hash for fan-out locality.
- Coalesce rapid transitions and heartbeats.
- Bulk retrieve in pipelines and paginate long lists.
- Keep subscription reverse indexes bounded and sharded.
- Use regional presence for low latency and global reconciliation for cross-region visibility.
- Store last-seen in TTL/history tier rather than an eager write for every heartbeat.

Horizontal scale for 100 million concurrent sessions requires separate estimates for socket memory, heartbeat RPS, Redis operations, broker fan-out, and subscriber WebSocket bandwidth.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| Strong consistency | Accurate status | Expensive and availability-sensitive |
| Eventual presence | Low latency/high scale | Temporary stale/incorrect status |
| One Redis key/user | Simple lookup | Hot key/fan-out risk |
| Session list key | Accurate multi-device | More update and memory operations |
| Per-subscriber push | Immediate | Fan-out/cost |
| Digest/bulk push | Efficient | Increased freshness delay |
| Last-seen exact | Useful | Privacy/storage/write cost |
| Coarse last-seen | Private/scalable | Less precision |

### Required decision record

Record context, alternatives, selected option, privacy/latency trade-off, revisit trigger, and fallback behavior.

---

## 12 — Cost

### Cost categories

Connection gateway compute/memory, load balancing, Redis cluster/replicas, broker throughput, subscription storage, persistent DB, cross-region networking, monitoring/logging, and notification APIs.

### Estimation worksheet

Let:

- `S` = peak concurrent sessions
- `H` = heartbeat interval seconds
- `U` = account transitions/second
- `F` = average subscribers per transition
- `R` = Redis operations/session event

Approx heartbeat RPS ≈ `S / H`

Fan-out updates/second ≈ `U × F`

Monthly cost includes gateway socket capacity, Redis memory/operations, broker bytes/events, database writes, cross-region traffic, and observability.

These are estimates, not measured vendor or product figures.

---

## 13 — Security

- Authenticate every WebSocket session and attach tenant/user/device claims.
- Revalidate session revocation on reconnect and periodically as policy requires.
- Prevent user/session ID spoofing and stale gateway epoch updates.
- Apply privacy policy before subscription storage and every fan-out.
- Rate-limit heartbeat, subscribe, unsubscribe, and bulk query operations.
- Hide exact last-seen if not permitted.
- Encrypt transport and protect Redis/broker credentials.
- Redact user IDs, device IDs, and relationship data in routine logs.
- Isolate tenants/shards and prevent cross-tenant subscription leakage.
- Audit manual status, privacy changes, session revocation, and bulk export.

---

## 14 — Observability

### Metrics

Active connections/sessions, heartbeat RPS, missed heartbeats, TTL expirations, online/idle/offline transitions, transition lag, fan-out deliveries, subscription count, Redis hit/miss/latency, broker lag, bulk retrieval latency, privacy denials, gateway CPU/memory/sockets, stale-state detections, and reconnect rate.

### Logs and traces

Use session/user/tenant/event IDs. Redact exact location, content, and sensitive privacy fields. Trace connect, heartbeat, state transition, subscription, and fan-out. Keep sampling for high-volume heartbeat events.

### Alerts

- Heartbeat miss and TTL expiry spike.
- Redis/broker/gateway degradation.
- Presence transition lag > target.
- Fan-out queue backlog.
- Subscription privacy denial anomaly.
- Connection or memory saturation.
- Cross-region event lag.

---

## 15 — Simulation

### Learning objective

Demonstrate connection lifecycle, heartbeats, idle/manual status, multi-device aggregation, privacy, subscriptions, fan-out, Redis failure, and gateway network loss.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_sessions | Concurrent sessions | Slider | 10000000 | 100 | 1000000000 |
| heartbeat_interval_seconds | Heartbeat interval | Slider | 30 | 5 | 300 |
| heartbeat_ttl_seconds | Heartbeat TTL | Slider | 75 | 10 | 900 |
| idle_seconds | Idle threshold | Slider | 300 | 30 | 86400 |
| subscriptions_per_user | Subscriptions/user | Slider | 500 | 0 | 100000 |
| state_transitions_per_second | Transitions/s | Slider | 10000 | 1 | 10000000 |
| redis_failure_probability | Redis failure probability | Slider | 0 | 0 | 1 |
| network_loss_probability | Network loss probability | Slider | 0.01 | 0 | 1 |
| graceful_disconnect_share | Graceful disconnect share | Slider | 0.60 | 0 | 1 |
| devices_per_user | Devices/user | Slider | 2 | 1 | 20 |

### Required scenarios

1. Connect, heartbeat, and graceful disconnect.
2. One device disconnect with another device remaining.
3. Missed heartbeat and lease expiry.
4. Idle threshold and activity resumption.
5. Manual busy/Do Not Disturb override.
6. Privacy-hidden contact and last-seen.
7. Bulk contact retrieval.
8. Rapid connect/disconnect flapping.
9. Redis or broker outage.
10. Gateway split or stale epoch event.
11. Hot-user fan-out and coalescing.
12. Regional outage and reconciliation.

### Acceptance checks

- Last-device disconnect produces offline.
- Missed heartbeat expires stale session.
- Old epoch events cannot override newer state.
- Privacy denial occurs before fan-out.
- Bulk queries return bounded/coarse data.
- Heartbeat traffic is approximately bounded and jittered.
- Flapping is debounced.

---

## 16 — Design Challenge

Design a presence platform for a 200 million daily active-user messaging service with 100 million concurrent devices, privacy, multi-device aggregation, and global presence subscribers.

**Requirements**
- WebSocket connection and heartbeat lifecycle.
- Session/user aggregate state.
- Idle/manual status and last-seen policy.
- Multi-device and duplicate-epoch handling.
- Subscription, bulk presence, privacy, and fan-out.
- Redis/broker/gateway failure and recovery.
- Stale/freshness boundaries and coalescing.
- Observability, security, cost, and regional scaling.

**Learner deliverables**
1. Requirements, capacity, and assumptions.
2. Naive/evolved architecture.
3. Presence lifecycle and state model.
4. Heartbeat/TTL/epoch design.
5. Subscription/privacy/fan-out design.
6. Multi-region/failure plan.
7. Redis/broker/database trade-offs.
8. Simulation and acceptance checks.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Why use heartbeats? | Detect crashed/network-lost sessions and expire leases |
| Q02 | Beginner | How are multiple devices aggregated? | Account state derives from active session count |
| Q03 | Intermediate | Why may offline be delayed? | TTL, grace, jitter, and multi-device state |
| Q04 | Intermediate | How does presence differ from activity? | Connection state vs idle/activity vs manual status |
| Q05 | Intermediate | Why is exact last-seen sensitive? | Reveals behavior/availability and privacy risk |
| Q06 | Intermediate | How are subscriptions scaled? | Reverse indexes, sharding, fan-out, coalescing |
| Q07 | Advanced | How do old gateway events lose? | Epoch/session/version and lease validation |
| Q08 | Advanced | How does Redis failure degrade? | Regional fallback/cache/bounded stale read |
| Q09 | Advanced | How is hot-user fan-out handled? | Partition, batch/digest, rate and privacy policy |
| Q10 | Advanced | How is presence consistency defined? | Eventual with freshness and reconciliation windows |
| Q11 | Advanced | Why do heartbeats need jitter? | Prevent synchronized broker/Redis spikes |
| Q12 | Advanced | How is privacy enforced? | Policy at subscription, fan-out, and bulk read |
| Q13 | Advanced | How does flapping get reduced? | Hysteresis/debounce grace |
| Q14 | Advanced | How does cross-region presence work? | Region ownership, reconciliation, stale bounds |
| Q15 | Advanced | How is bulk presence efficient? | Pipeline/mget, cache, pagination, privacy batch |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements and scale | 10 | Sessions, heartbeats, fan-out, assumptions |
| Architecture and data flow | 15 | Gateway, session, state, broker, fan-out |
| Heartbeat and state lifecycle | 20 | TTL, grace, idle, multi-device, epoch |
| Privacy and subscriptions | 15 | Authorization, last-seen, bulk/fan-out |
| Scalability and distribution | 15 | Redis, partition, region, coalescing |
| Reliability and failure | 15 | Gateway/Redis/broker, stale state, recovery |
| Observability and cost | 10 | Metrics, logs, alerts, cost model |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
