# CS-023 — Design Signal

> **Content status:** Educational reference design for a Signal-like service; not a description of private production infrastructure.

> **Source alignment:** Public Signal protocol specifications and product documentation inform the security model. Catalogue category and difficulty are proposed.

## A. Basic information

| Field | Value |
| --- | --- |
| Case Study ID | CS-023 |
| System name | Signal |
| Real-world reference | Signal Messenger |
| Category | Messaging & Communication Systems |
| Category number | Unverified |
| Case number | 23 |
| Difficulty | Intermediate to advanced |
| Short description | Private messaging with client-side encryption and asynchronous delivery |
| Primary users | Senders, recipients, linked-device users, operators |
| Key concepts | End-to-end encryption, prekeys, ratchets, queues, WebSocket, device fan-out, privacy |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-05 |


### Scope and assumptions

- Text and encrypted attachments, one-to-one and group messaging, linked devices and offline delivery.
- Clients use maintained, audited protocol implementations; no custom cryptography.
- Voice/video calls, payments and contact discovery internals are outside the baseline.
- All workload values are illustrative.

## 01 — Story

A sender wants to communicate privately even when the recipient is offline. Unlike ordinary server-side chat, the service relays ciphertext and cannot normally read message contents.
### Actors
- Sender: encrypts and submits messages.
- Recipient: decrypts locally and acknowledges receipt.
- Linked device: maintains its own cryptographic session and inbox.
- Operator: maintains availability without inspecting message content.
### Core user journey
1. Alice registers a device and publishes public key material.
2. Bob obtains Alice’s public prekey bundle and establishes a secure session using a maintained Signal protocol library.
3. Bob encrypts a message for each authorized destination device.
4. The service durably queues ciphertext and acknowledges acceptance.
5. Alice reconnects, receives and decrypts the message, then acknowledges delivery.
### Problem boundaries
The service cannot recover plaintext from server queues; endpoint compromise and malicious recipients remain outside the guarantees of transport encryption.

## 02 — Requirements

### Functional requirements
| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | Register and revoke devices | Must |
| FR-02 | Publish and retrieve public prekeys | Must |
| FR-03 | Encrypt and decrypt on clients | Must |
| FR-04 | Durably accept encrypted envelopes | Must |
| FR-05 | Deliver online and offline messages | Must |
| FR-06 | Deduplicate retries per destination device | Must |
| FR-07 | Support linked devices | Should |
| FR-08 | Support encrypted groups and membership changes | Should |
| FR-09 | Upload encrypted attachments | Should |
| FR-10 | Support delivery receipts and optional read receipts | Should |
| FR-11 | Expire undelivered envelopes | Must |
### Non-functional requirements
| ID | Requirement | Initial target / policy |
| --- | --- | --- |
| NFR-01 | Latency | p95 acceptance < 200 ms in region |
| NFR-02 | Availability | 99.9% monthly acceptance target |
| NFR-03 | Durability | Acknowledged envelopes survive ordinary node failure |
| NFR-04 | Consistency | Atomic device inbox insertion and prekey consumption |
| NFR-05 | Scalability | Independent gateway and delivery capacity |
| NFR-06 | Security | No plaintext or private keys on server |
| NFR-07 | Observability | Aggregate privacy-preserving metrics |
| NFR-08 | Maintainability | Versioned interfaces and audited libraries |
### Out of scope for the initial version
Voice/video calls, payments, full private contact discovery and exact vendor group protocol replication.

## 03 — Scale

### Workload assumptions
| Metric | Illustrative value | Reasoning |
| --- | --- | --- |
| Daily active users | 1 million | Teaching scenario |
| Messages/day | 20 million | 20 per active user |
| Average send RPS | 231.5 | 20M / 86400 |
| Peak send RPS | 2,000 | Illustrative peak |
| Mean destination devices/message | 2 | Includes group/device fan-out |
| Peak envelope writes/sec | 4,000 | 2,000 × 2 |
| Envelope size | 1 KB | Excludes attachments |
| Raw envelope ingress | 40 GB/day | 40M × 1 KB |
| Offline retention | 7 days | Proposed maximum |
| Worst-case raw queued storage | 280 GB | Before replication and indexes |
| Concurrent connections | 100,000 | Illustrative |
| Availability | 99.9% | Target |
### Capacity notes
Three replicas imply up to 840 GB raw queued storage at worst-case retention. Media is separate: 100,000 uploads/day × 2 MB = 200 GB/day.
### Questions for a production sizing exercise
Measure group sizes, device counts, reconnect spikes, delivery lag, attachment sizes and retention.

## 04 — Naive Architecture

### Simplest viable design
One relay application manages authenticated connections, public prekeys and a durable ciphertext inbox database. Clients perform encryption and decryption.
**Components:** Client devices, relay server, database.
**Send flow:** Fetch public bundle, encrypt locally, persist envelope, acknowledge acceptance.
**Receive flow:** Authenticate, fetch pending ciphertext, decrypt locally, acknowledge and remove envelope.
### Naive architecture diagram
See `architecture.png`.
### Why begin here?
It isolates the fundamental privacy and offline-delivery requirements before distributed complexity.

## 05 — Problems

| Problem | Why it occurs | User/system impact | Likely improvement |
| --- | --- | --- | --- |
| Single server | All sockets and writes share one process | Outage or saturation | Replicate gateways |
| Offline backlog | Recipients disconnect | Storage growth | TTL and quotas |
| Duplicate delivery | Retries after lost ACK | Repeated envelopes | Idempotent IDs |
| Prekey race | Concurrent bundle requests | One-time key reuse | Atomic consumption |
| Group fan-out | Many destination devices | Write amplification | Bounded parallel fan-out |
| Metadata exposure | Operational logs | Privacy loss | Minimize and expire logs |
| Reconnect storm | Regional disruption | Queue pressure | Backoff and admission control |
| Device revocation | Stale device lists | Incorrect recipients | Versioned device roster |


## 06 — Architecture Evolution

### V1 — Single application and database
Client encryption, one relay and durable inbox. See `architecture.png`.
### V2 — Replicated application behind a load balancer
Multiple connection gateways share inbox and device directory; reconnect to any healthy gateway. See `architecture-v2.png`.
### V3 — Durable asynchronous delivery
Persist envelopes and transactional outbox together; broker triggers delivery workers; inbox remains source of truth. See `architecture-v3.png`.
### V4 — Separate services and encrypted media
Separate public prekey service, inbox shards, delivery workers and encrypted object storage; use opaque push notifications. See `architecture-evolved.png`.
### Global evolution
Regional gateways route to destination-device home shards; replicate within region and use fenced failover with defined recovery objectives. Avoid uncontrolled active-active inbox writes. See `architecture-global.png`.

## 07 — Components

| Component ID | Component | Responsibility | Required? |
| --- | --- | --- | --- |
| CMP-001 | Load Balancer | Route healthy connections | V2 onward |
| TBD | Client | Encryption and decryption | Yes |
| TBD | Gateway | Authenticate and relay envelopes | Yes |
| TBD | Prekey service | Public key bundles and atomic one-time key consumption | Yes |
| TBD | Inbox database | Durable ciphertext per device | Yes |
| TBD | Broker | Delivery notifications | V3 |
| TBD | Delivery worker | Retry and deliver pending envelopes | V3 |
| TBD | Object storage | Encrypted attachments | V4 |
| TBD | Push adapter | Opaque wake-up notifications | V4 |
| TBD | Monitoring | Aggregate metrics | Recommended |
**Component ID policy:** Only CMP-001 is confirmed; remaining IDs TBD.
### Component interactions
Client → gateway → inbox; gateway → prekey service; outbox → broker → worker → gateway; client → encrypted object storage.

## 08 — Data Flow

### Flow A: Send encrypted message
1. Authenticate device and obtain recipient device roster and public prekey bundles.
2. Establish sessions locally using supported protocol libraries; verify identity changes according to client policy.
3. Encrypt separately for destination devices and submit opaque envelopes with idempotency IDs.
4. Validate authorization, size and roster version; commit inbox and outbox atomically.
5. Return acceptance only after durable commit.
### Flow B: Deliver and acknowledge
1. Worker receives notification and reads pending envelope.
2. Deliver via authenticated socket or wait for reconnect; push contains no message content.
3. Recipient decrypts locally, persists and deduplicates before ACK.
4. Server removes acknowledged envelope; retries unacknowledged delivery until expiry.
### Flow C: Encrypted attachments
Client encrypts media locally, uploads ciphertext and sends encrypted key and object reference inside the message. Recipient downloads and decrypts locally; object access and retention are bounded.
### Example envelope record
```json
{"envelope_id":"env_001","destination_device":"dev_42","ciphertext":"<opaque bytes>","expires_at":"2026-12-12T00:00:00Z"}
```
### Example delivery event
```json
{"event_id":"evt_001","envelope_id":"env_001","type":"delivery_pending"}
```
Group design uses authorized membership versions and client-side per-device encryption in the teaching baseline; optimized group protocols require separate review.

## 09 — Failure Scenarios

| Failure | Detection | Immediate effect | Mitigation / recovery |
| --- | --- | --- | --- |
| Gateway crash | Health check | Socket disconnect | Reconnect with backoff |
| Inbox unavailable | Write errors | Cannot accept | Return retryable error |
| Broker outage | Outbox lag | Delivery delayed | Replay outbox |
| Lost ACK | Retry timer | Duplicate delivery | Client deduplication |
| Prekey exhaustion | Inventory metric | Session setup delayed | Replenish keys; library-defined fallback |
| Device revoked | Roster mismatch | Send rejected | Refresh roster |
| Media outage | Upload errors | Attachment delayed | Retry ciphertext upload |
| Region outage | Health probes | Home shard unavailable | Fenced failover or controlled unavailability |


## 10 — Scaling

### 10× traffic
Scale connection gateways and delivery workers; partition inbox by destination device.
### 100× traffic
Shard inbox and prekey stores, partition broker, apply per-device quotas and isolate media traffic.
### 1,000× traffic
Regional routing, home-shard placement, bounded cross-region traffic and tested failover; separate control and data planes.
### Scaling decision checklist
Measure socket count, fan-out, inbox writes, queue age, reconnect rate, bandwidth, storage and replication lag.

## 11 — Trade-offs

| Decision | Option A | Option B | Considerations |
| --- | --- | --- | --- |
| Delivery | At least once | At most once | Retry plus dedup vs loss |
| Group encryption | Per-device fan-out | Audited group protocol | Simplicity vs amplification |
| Inbox | Relational | Partitioned KV | Transactions vs horizontal scale |
| Routing | Home region | Active-active | Ordering vs availability |
| Retention | Short TTL | Long TTL | Privacy/storage vs offline reach |
| Media | Inline | Encrypted object storage | Simplicity vs bandwidth |
### Required decision record format
Context, options, choice, rationale, gains, sacrifices and revisit conditions.

## 12 — Cost

### Cost categories
| Cost item | Main cost driver | Measurement needed |
| --- | --- | --- |
| Load balancer | Connections and bytes | Concurrent sockets |
| Compute | Instance hours | Gateway and worker capacity |
| Database | Writes, replicas, storage | Envelope rate and retention |
| Broker | Events and retention | Outbox throughput |
| Media | Storage and egress | Upload/download bytes |
| Network | Regional transfer | Cross-region bytes |
| Observability | Aggregate telemetry | Ingest and retention |
### Estimation worksheet
Monthly cost = compute hours × rate + storage GB-month × rate + request charges + egress + replication + monitoring. Select provider, region, currency and dated pricing before estimating.

## 13 — Security

### Threats and controls
| Threat | Mitigation |
| --- | --- |
| Server content exposure | Client-side E2EE using audited libraries |
| Identity substitution | Safety-number verification and identity-change warnings |
| Replay | Protocol replay protection and envelope deduplication |
| Unauthorized device | Authenticated enrollment and revocation |
| Prekey reuse | Atomic one-time prekey consumption |
| Metadata leakage | Minimize routing metadata and retention |
| Spam | Privacy-conscious rate limits and reporting |
| Attachment exposure | Client encryption and authenticated access |
| Endpoint compromise | Device security; acknowledge residual risk |
### Validation rules
Validate envelope size, device authorization, roster version, expiry and protocol version. Never log plaintext, private keys or attachment keys. TLS complements rather than replaces E2EE. Disappearing messages cannot guarantee deletion from recipient-controlled devices.

## 14 — Observability

### Metrics
| Metric | Type | Why it matters |
| --- | --- | --- |
| accepted_envelopes_total | Counter | Throughput |
| acceptance_latency_ms | Histogram | Send performance |
| delivery_ack_total | Counter | Delivery progress |
| inbox_oldest_age_seconds | Gauge | Offline backlog |
| outbox_lag_seconds | Gauge | Pipeline health |
| active_connections | Gauge | Gateway load |
| prekey_low_inventory_total | Counter | Session readiness |
| expired_envelopes_total | Counter | Retention outcomes |
### Logs and traces
Use short-lived opaque correlation IDs, aggregate counts and restricted access; no message content or contact identifiers in metric labels.
### Example alerts
Acceptance p95 above target, rising outbox lag, unhealthy gateways, low prekey inventory and storage saturation.

## 15 — Simulation

### Learning objective
Observe ciphertext fan-out, durable acceptance, offline queues and failures without implementing cryptography.
### Initial simulation controls
| Control | Default | Suggested range |
| --- | --- | --- |
| Incoming send RPS | 2000 | 10–100000 |
| Destination devices/message | 2 | 1–100 |
| Gateway instances | 5 | 1–100 |
| Send capacity per gateway | 500 | 100–5000 |
| Failed gateways | 0 | 0–app_instances |
| Inbox writes/sec | 6000 | 100–100000 |
| Inbox commit latency | 20 | 1–1000 |
| Online destination ratio (%) | 80 | 0–100 |
| Delivery attempts/sec | 5000 | 100–100000 |
| Broker available | true | —–— |
### Expected outputs
Accepted sends, rejected sends, envelope writes, pending inbox, delivery ACKs, latency and gateway health.
### Experiments
Disable broker, fail gateway, increase fan-out, reduce online ratio, spike traffic, restore delivery.
### Simulation model warning
Synthetic deterministic capacity model; not measured Signal performance. See `simulation-spec.md`.

## 16 — Design Challenge

### Challenge: Build a private messaging service
**Requirements:** Client-side encryption, durable per-device inbox, offline delivery, deduplication and encrypted media.
**Constraints for the exercise:** Begin with one relay, then replicate, add durable outbox and simulate failures.
**Learner deliverables:** Requirements, diagrams, API contracts, data model, sequence flows, capacity estimates, failure analysis, trade-offs and security plan.
**Evaluation prompts:** When is a send accepted? How are duplicate deliveries handled? What can the server see? How does revocation affect delivery?

## 17 — AI Interview

### Interviewer question bank
| ID | Difficulty | Question | What a strong answer should cover |
| --- | --- | --- | --- |
| Q01 | Beginner | What is E2EE? | Only endpoints hold content keys |
| Q02 | Beginner | Why an inbox? | Offline delivery |
| Q03 | Beginner | What is a prekey? | Asynchronous session setup |
| Q04 | Intermediate | How handle retries? | Idempotency and dedup |
| Q05 | Intermediate | How support linked devices? | Per-device sessions and roster |
| Q06 | Intermediate | Why use an outbox? | Atomic acceptance and event replay |
| Q07 | Intermediate | How share media? | Client encryption and encrypted key transport |
| Q08 | Advanced | How scale groups? | Fan-out and audited group protocols |
| Q09 | Advanced | How fail over? | Home shards and fencing |
| Q10 | Advanced | How minimize metadata? | Retention and privacy-aware telemetry |
| Q11 | Advanced | How handle identity changes? | Verification and client policy |
| Q12 | Advanced | How estimate costs? | Writes, sockets, media, replication |
### Follow-up evaluation dimensions
Clarify assumptions, explain privacy boundaries, justify consistency and failure handling, distinguish vendor facts from proposals.

## 18 — Architecture Score

### Proposed evaluation rubric
| Dimension | Weight | Evidence |
| --- | --- | --- |
| Requirements completeness | 10 | User journeys |
| Scalability | 15 | Fan-out and capacity |
| Reliability | 15 | Durability and failover |
| Latency and performance | 10 | Acceptance and delivery |
| Data design and consistency | 15 | Inbox and prekeys |
| Security | 10 | E2EE and metadata |
| Cost efficiency | 10 | Cost model |
| Trade-off justification | 10 | Decision records |
| Observability and operations | 5 | Privacy-safe metrics |
| **Total** | **100** |  |
### Scoring guidance
0 missing; 1 mentioned; 2 partial; 3 justified; 4 detailed and measurable. Weighted score = sum(score / 4 × weight). Human review required.
