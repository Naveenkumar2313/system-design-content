# CS-029 — Design Push Notification System

> **Content status:** Educational reference design. This document proposes a scalable, highly available push notification system supporting device token management, real-time and scheduled notification delivery, priority-based processing, user preferences, provider integration, automatic retries and delivery tracking; it does not claim to describe any vendor's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 29 in Category B: Communication & Collaboration. The required structure follows the 18-section case-study template.

## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-029 |
| System name | Push Notification System |
| Real-world reference | FCM, APNs, Web Push |
| Category | COMMUNICATION & COLLABORATION |
| Category number | B |
| Case number | 29 |
| Difficulty | Advanced |
| Short description | Reliable, preference-aware delivery of notifications to devices |
| Primary users | Application developers, application users, operations teams |
| Key concepts | Device tokens, fan-out, queues, TTL, retries, provider quotas, deduplication |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-10 |

### Scope and assumptions
Design a notification orchestration service using external mobile and browser push providers. It does not replace OS-level delivery infrastructure. Excludes SMS and email. All capacity, cost and SLO numbers are illustrative, not provider guarantees.

## 01 — Story

A school app publishes a timetable change. Its backend requests a notification for opted-in students. The service finds their registered devices, checks preferences, queues delivery and sends via the appropriate provider. An offline phone may receive the alert later if it has not expired. Opening the app retrieves authoritative timetable data; a push is only a hint. A revoked device token is removed without affecting other devices.

### Actors and responsibilities

The application backend decides that a business event warrants a notification. The orchestration service owns durable scheduling, eligibility and provider dispatch; the external provider and device operating system own the final transport and presentation. A user may register several devices, disable a category, or sign out of one device without changing the other registrations. An operations administrator monitors aggregate outcomes rather than reading notification contents.

### End-to-end journey

1. The application records the timetable change in its own authoritative database and submits a notification request with a stable event identifier.
2. The notification API authenticates the application, validates its tenant and stores the request and dispatch intent together. The caller receives a request ID, not a delivery promise.
3. The scheduler releases the request when due. Fan-out expands the intended audience into individual eligible device jobs, which are independently tracked.
4. A worker checks current consent, token version, expiry and provider capacity before sending. An offline device may receive a later notification, depending on provider policy and remaining lifetime.
5. The application fetches current timetable information when opened. If two timetable changes arrive out of order, the current resource version determines what to display.

The design therefore separates business truth from notification delivery. Losing a push should not lose the timetable change itself. A notification is a convenience channel, not the sole record of a critical business event.

---

## 02 — Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR01 | Register, rotate and revoke device endpoints | Must |
| FR02 | Accept authenticated idempotent send requests | Must |
| FR03 | Expand users and topics into eligible device jobs | Must |
| FR04 | Honor consent, preferences, quiet hours and expiry | Must |
| FR05 | Route to FCM, APNs or Web Push | Must |
| FR06 | Schedule notifications and retry transient errors | Must |
| FR07 | Track provider acceptance separately from client receipt | Must |
| FR08 | Cancel pending campaigns and expose aggregate status | Should |

Targets: 99.95% submission API availability; p95 durable acceptance under 200 ms; p95 first attempt within 5 seconds for eligible immediate jobs under healthy capacity. No guaranteed device receipt. Durable acceptance requires replicated persistence.

### Non-functional requirements

| ID | Requirement | Proposed target or invariant |
|---|---|---|
| NFR01 | Availability | 99.95% monthly submission availability |
| NFR02 | Acceptance latency | p95 below 200 ms, excluding audience expansion |
| NFR03 | Dispatch latency | p95 first attempt within 5 seconds for eligible immediate jobs at design load |
| NFR04 | Durability | Accepted requests survive a single storage replica failure under the chosen quorum policy |
| NFR05 | Consistency | Unique request and device job identities; conditional token updates |
| NFR06 | Isolation | Tenant-scoped authorization and fair capacity allocation |
| NFR07 | Privacy | Minimal payloads, encrypted endpoint storage and consent enforcement |
| NFR08 | Recoverability | Persist attempts, expiry and retry schedules across worker restarts |

Availability is measured at the submission boundary, not by whether a phone displays a notification. A 30-day month contains 43,200 minutes, so 99.95% corresponds to 21.6 minutes of unavailability in a time-based approximation. A request-based SLI should instead count valid requests that receive durable acceptance divided by eligible valid requests. Define exclusions and measurement windows before evaluating the target.

### Scope boundaries

Provider acceptance, client receipt, display and user interaction are distinct outcomes. Receipt instrumentation is optional and incomplete; absence of a receipt is not proof of failure. No fixed device delivery deadline or exactly-once display is promised. SMS, email and implementation of operating-system push infrastructure remain outside scope.

---

## 03 — Scale

Assume 10 million daily active users, 20 million registered devices, 30 million logical user notifications/day and 1.5 eligible devices per notification. Device jobs = 45 million/day; average 521/s; peak multiplier 10 gives 5209/s (rounded up). Assume 1 KB/job: 45 GB/day or 315 GB for seven days, 945 GB with three replicas, excluding indexes. At 5% transient failure probability and at most three attempts, expected attempts/job = 1 + 0.05 + 0.0025 = 1.0525 under independent failures; peak about 5483 attempts/s. Correlated outages require separate backlog modeling.

### Capacity worksheet

| Quantity | Calculation | Result |
|---|---|---:|
| Average logical requests/s | 30,000,000 / 86,400 | 347.22 |
| Peak logical requests/s | ceil(347.22 × 10) | 3,473 |
| Average device jobs/s | 45,000,000 / 86,400 | 520.83 |
| Peak device jobs/s | ceil(520.83 × 10) | 5,209 |
| Expected peak attempts/s | 5,209 × 1.0525 | 5,482.47 |
| Peak job payload ingress | 5,209 × 1 KB | 5.209 MB/s |
| Seven-day raw job storage | 45 GB × 7 | 315 GB |
| Three replicated copies | 315 × 3 | 945 GB |

Decimal units are used throughout. The simulation generates floor(3473 × 1.5) = 5209 jobs per tick at its default consent fraction. This is a discrete model of peak traffic, not a daily average. The independent failure model counts the first attempt, a second attempt with probability 0.05 and a third with probability 0.0025. It excludes expiry and assumes every retry is eligible; correlated failures invalidate that expectation.

At the simulation quota of 6000 attempts/s, the expected spare attempt capacity is about 517.5/s under the independent failure assumption. Fan-out capacity of 7000 jobs/s leaves 1791 jobs/s above baseline. Neither number proves the latency target: queueing, provider response time, database contention and uneven provider traffic must be measured. Registered devices are not equivalent to simultaneously active devices. Registry storage should be estimated separately from job retention using measured endpoint record size and index overhead.

### Outage sizing

With no dispatch during a 30-second interruption, 5209 new jobs/s would create 156,270 jobs before expiry or cancellation. At a restored quota of 6000 and continuing arrivals of 5209/s, an ideal no-retry drain rate is 791/s. Clearing that entire backlog would take approximately 198 seconds, which exceeds the simulation's default 60-second lifetime. Thus a realistic recovery must count expired jobs rather than promise to deliver every queued item. This example assumes dispatch is paused; the simulator's providerDown mode instead consumes attempts and schedules retries.

---

## 04 — Naive Architecture

One API process reads device tokens from a database and calls providers synchronously. A small application can start here, but provider latency and bulk fan-out block requests. A crash after a provider call can leave delivery status ambiguous.

### Initial design and diagram

See `architecture.png`. A single application receives a send request, reads endpoint records and calls the relevant provider. A small registry and status table may share a relational database. This is useful for demonstrating registration and provider integration before adding distributed queues.

The synchronous request duration depends on audience size and external response times. Even if a provider call succeeds, the process may crash before recording the outcome. Retrying the entire request can repeat already accepted notifications. Adding more HTTP threads does not eliminate this uncertainty or enforce a shared provider quota. The first architectural improvement should therefore separate durable acceptance from external dispatch rather than simply increase the server size.

A prototype should still authenticate callers, scope endpoints to the application tenant, enforce expiry and distinguish provider responses from device receipts. These are correctness requirements, not optional optimizations for later versions.

---

## 05 — Problems

Slow providers exhaust request workers; a large campaign starves transactional alerts; token rotation produces stale endpoints; retries amplify overload; duplicate requests create repeated alerts; an outage can leave expired notifications queued. Provider acceptance does not establish device receipt.

### Bottleneck analysis

| Problem | Mechanism | Improvement |
|---|---|---|
| Request saturation | External calls hold application workers | Asynchronous durable dispatch |
| Campaign starvation | Bulk jobs occupy the same capacity as urgent jobs | Priority lanes and reserved quota |
| Token rotation race | Old response arrives after a new token is registered | Conditional update on token version |
| Retry amplification | Many workers retry a shared failing dependency | Backoff, jitter, shared rate limits |
| Partial fan-out | Worker crashes after writing some device jobs | Unique keys and durable page checkpoints |
| Expired backlog | Queue retains jobs past their useful lifetime | Check TTL in scheduler and worker |
| Ambiguous status | Provider response or local commit is lost | Explicit uncertain outcome and bounded retry |

A queue is not an unlimited buffer. When arrival rate exceeds sustainable service rate, queue age grows until jobs expire or storage fills. Admission control should protect the durable store, and campaign producers should receive explicit throttling rather than silent loss. A large audience should be processed in pages so that a single expansion cannot monopolize memory or prevent smaller requests from progressing.

---

## 06 — Architecture Evolution

V1 synchronous API and token database. V2 load-balanced stateless API replicas with shared registry. V3 transactional outbox, scheduler, fan-out and durable queues with separate provider workers. V4 preference checks, priority lanes, provider-specific rate limits, retry scheduler, status store and optional client receipts. V5 regional ingress, home-region job ownership, replicated state and fenced failover; provider quotas coordinated across regions.

### V1 — Single application (`architecture.png`)

The first version demonstrates the endpoint registry and provider adapter. It has low operational overhead but no independent delivery capacity. A slow external dependency directly affects API latency.

### V2 — Replicated ingress (`architecture-v2.png`)

A load balancer routes requests to stateless API replicas. Shared registry and request state replace local memory. Replicas improve API availability, but synchronous provider calls and shared quota contention remain. Health checks should test readiness without making every health probe depend on a remote provider.

### V3 — Durable asynchronous dispatch (`architecture-v3.png`)

The API commits the request and outbox record in one transaction. A relay publishes pending work, the scheduler releases due requests, and fan-out creates unique jobs. Workers lease jobs independently. The queue can redeliver work, so a job's durable state and attempt identity determine whether it is still eligible. Acknowledging the queue only after persisting the result prevents a worker crash from silently losing retry intent.

### V4 — Preference-aware provider orchestration (`architecture-evolved.png`)

Separate provider adapters translate the common request into provider-specific payloads and classify responses. Priority queues isolate urgent and bulk traffic. A shared quota allocator prevents replicas from independently consuming the full provider allowance. The registry and preference service are checked again before dispatch; cancellation and expiry can stop pending jobs. Status aggregation is asynchronous so campaign reporting does not block delivery.

### V5 — Regional resilience (`architecture-global.png`)

Assign each request a home region with one authoritative writer. Regional ingress forwards requests to that owner; provider workers use allocated quota budgets. Replication and fencing prevent two regions from independently advancing the same job state. Promotion requires a verified replication position and a new ownership epoch. Asynchronous replication can lose recent acknowledged writes in a full regional disaster, even when single-node durability holds. Define and test a regional RPO and RTO separately. External provider calls already in flight cannot be undone by fencing, so duplicate attempts remain possible.

The diagram filenames follow the existing companion package. The architecture descriptions are proposed design stages, not claims about provider internals.

---

## 07 — Components

| Component | Responsibility |
|---|---|
| API gateway | Authenticate tenants, enforce quotas and request limits |
| Registry | Store tenant/user/device mapping, provider token version and consent |
| Job store/outbox | Atomically persist request and dispatch intent |
| Scheduler | Release due jobs, enforce cancellation and TTL |
| Fan-out service | Paginate audience expansion; create unique device jobs |
| Preference service | Apply category consent and quiet hours at dispatch |
| Priority queues | Isolate transactional and bulk traffic |
| Provider workers | Translate payloads, enforce quotas, classify responses |
| Retry scheduler | Delayed exponential backoff with jitter and bounded attempts |
| Status service | Track accepted, queued, provider accepted, failed, expired and optional received |

Data model: endpoint(tenant,user,device,provider,token_version,consent); request(tenant,idempotency_key,payload_ref,send_at,expires_at); job(request,device,token_version,state,attempt,next_attempt); receipt(job,event_type,time). Unique request key per tenant and unique job per request/device. Do not log raw tokens.

### Component identifiers and contracts

Only CMP-001 (Load Balancer) is confirmed in the supplied catalogue mapping. All other component identifiers remain TBD rather than assigning unverified IDs. The load balancer distributes authenticated API traffic to healthy replicas; it does not implement notification deduplication or provider quota coordination.

| Boundary | Input | Output / guarantee |
|---|---|---|
| Registry | Authenticated device registration | Versioned endpoint scoped to tenant and user |
| Request store | Valid request and idempotency key | Durable request plus outbox |
| Fan-out | Due request and audience cursor | Unique device jobs and checkpoint |
| Queue | Job identifier | Renewable lease; possible redelivery |
| Provider adapter | Eligible job and current endpoint | Accepted, retryable, permanent or uncertain outcome |
| Status store | Attempt result and state version | Conditional transition and aggregate event |

### Data ownership and consistency

Use a unique constraint on (tenant_id, idempotency_key) and store a canonical request hash. Reusing the key with a different payload is a conflict. A job is uniquely identified by request ID and stable device ID, not by the mutable provider token. Store the token version used for each attempt so an invalid-token response cannot delete a newer registration. A device registration must also be scoped to its application and provider environment.

Request metadata and outbox intent share a transactional boundary. Queue messages can carry identifiers instead of private payloads. Workers acquire a lease and use conditional state updates to avoid competing local transitions; a lease cannot guarantee exactly-once external side effects. Status counters may lag the authoritative job records and should be repairable by replay or reconciliation. Store receipt events independently so a delayed receipt cannot reopen a terminal job or double-count acceptance.

---

## 08 — Data Flow

POST /notifications validates tenant and payload, commits request and outbox, then returns 202 with request ID. Scheduler releases due requests. Fan-out resolves endpoints and writes jobs idempotently. Workers recheck consent, current token and TTL, then call provider. A successful response records provider acceptance, not delivery. Transient errors schedule retries; permanent token errors invalidate only the matching token version. Optional authenticated client receipts update status independently.

### Flow A — Device registration

The device obtains an endpoint from its push provider and submits it through an authenticated registry API. The registry verifies the application and user context, records consent, and upserts a new token version. Signing out or revoking a device disables that endpoint without affecting unrelated devices. Raw tokens are sensitive routing credentials and should not appear in logs.

### Flow B — Submission and fan-out

Example proposed API request:

```json
{
  "idempotency_key": "timetable-change-42",
  "audience": {"topic": "class-updates"},
  "category": "timetable",
  "priority": "transactional",
  "payload": {"resource_id": "schedule-42", "version": 3},
  "ttl_seconds": 60
}
```

The tenant is derived from authentication, not trusted from the body. The API validates the payload and commits the request and outbox before returning HTTP 202 with a request ID. This response means accepted for asynchronous processing. Fan-out pages through the audience and writes each batch with unique job identities and a durable checkpoint. Replaying a page does not create additional jobs. Scheduled requests use a documented audience evaluation policy; current consent is always rechecked before dispatch.

### Flow C — Delivery and retry

A worker leases a job, checks cancellation, quiet hours, current token and expiry, then obtains a provider quota permit. If quiet hours apply, defer only if the job can still be useful before expiry. On acceptance, persist provider acceptance and acknowledge the queue. On a temporary error, persist the next attempt and release the lease. On a permanent endpoint error, conditionally invalidate the matching version. An ambiguous timeout is not proof of rejection; retry policy must allow for possible duplicates.

### State model

Scheduled → queued → attempting → provider accepted / retry waiting / failed / expired / cancelled. Retry waiting returns to queued when due. Optional receipt is a separate event. Cancellation prevents new attempts when observed before dispatch; already in-flight or accepted pushes may still arrive. Expiry is checked before every attempt and remaining lifetime is passed to the provider where supported. The application should use a stable event ID or resource version for deduplication where the platform permits it.

See `data-flow.md` for the three sequence diagrams and edge-case contracts. The examples above elaborate those flows without changing their ordering.

---

## 09 — Failure Scenarios

| Failure | Response |
|---|---|
| API crash after commit | Same idempotency key returns existing request |
| Broker unavailable | Outbox retains pending dispatch; alert on age |
| Provider 429 or temporary error | Respect retry hints, reduce rate and retry before TTL |
| Invalid endpoint | Conditional token invalidation; no retry of invalid version |
| Worker crash after provider acceptance | Retry may duplicate; client deduplication where supported |
| Preference revoked | Recheck before attempt; already accepted pushes cannot be recalled |
| Regional outage | Fence old owner before replay; acknowledge possible duplicate attempts |

### Additional recovery cases

| Failure | Detection and recovery |
|---|---|
| Fan-out crash mid-page | Replay from committed cursor; unique job keys prevent duplicate creation |
| Quiet hours exceed TTL | Mark expired rather than delivering stale information |
| Status consumer lag | Rebuild aggregates from durable job events; do not resend solely to repair reporting |
| Quota coordinator unavailable | Pause or use a bounded preallocated budget; avoid uncontrolled sending |
| Receipt arrives late | Authenticate and deduplicate receipt; preserve original provider outcome |

### Recovery timeline

Suppose a worker receives provider acceptance but fails before updating its job record. The queue lease eventually expires and another worker sees an unresolved attempt. The new worker cannot infer whether the device received the first push. It checks expiry and policy, records the uncertainty and may retry within the attempt budget. This can repeat the external side effect, even if internal state transitions are idempotent. The correct promise is durable local processing with bounded retries, not exactly-once device presentation.

During a store outage, the service must not return successful acceptance for requests that cannot be committed. Existing jobs remain durable; on recovery, expire stale jobs before dispatch. A broker outage differs from a store outage because the outbox can still retain dispatch intent if the store is healthy. Monitor oldest pending age and apply admission limits before durable capacity is exhausted.

---

## 10 — Scaling

Shard registry by tenant/user and jobs by request/device hash. Paginate large audiences and checkpoint fan-out. Separate provider and priority queues, reserve transactional capacity, and use weighted fair scheduling. Scale workers by queue age and provider quota, not queue depth alone. Use bounded concurrency, circuit breakers and backpressure. At 5209 jobs/s and 100 attempts/s per worker, at least 55 workers handle expected peak attempts; 70 gives illustrative headroom if quotas allow.

### Scaling roadmap

| Growth | Peak jobs/s (approx.) | Main design response |
|---|---:|---|
| Baseline | 5,209 | Shared registry, independent provider workers |
| 10× | 52,090 | Partitioned jobs, parallel fan-out, quota allocation |
| 100× | 520,900 | Tenant placement, isolated provider pools and regional cells |
| 1,000× | 5,209,000 | Independent cells, automated placement and negotiated provider capacity |

These are workload extrapolations, not guaranteed provider capacity. At baseline, ceil(5482.47 / 100) = 55 workers is a theoretical minimum. Seventy workers provide 7000 attempts/s of compute capacity, but a 6000/s provider quota still limits dispatch. Increasing worker count beyond that limit cannot improve sustained throughput unless quota or traffic distribution changes.

A large tenant should not occupy every partition. Use bounded audience pages, fair scheduling across tenants, and per-provider capacity budgets. A cell can isolate registry, queues and workers for a subset of tenants. Monitor partition skew, queue age and the fraction of jobs that expire before their first attempt. Scale consumers only when downstream capacity permits; otherwise defer or throttle producers. A shared provider quota is a distributed resource, not a per-worker configuration value.

---

## 11 — Trade-offs

At-least-once processing favors recovery but can duplicate provider calls. Exactly-once display cannot be promised. Strict global ordering reduces throughput; most notifications need only per-entity versioning. Collapsing replaceable updates saves traffic but is inappropriate for distinct events. Storing minimal payloads protects privacy but requires app fetches. Topic fan-out is efficient but individual preference enforcement may require explicit endpoint expansion.

### Decision records

| Decision | Selected option | Benefit | Cost / revisit condition |
|---|---|---|---|
| Acceptance | Durable asynchronous | Fast API and recoverable work | Extra storage and queue operations |
| Audience | Explicit device jobs | Per-device consent and status | Fan-out amplification; revisit for very large topics |
| Scheduling | Priority lanes with reserve | Urgent traffic protected | Bulk delay; tune from measured age |
| Delivery | Bounded at-least-once attempts | Recover transient errors | Possible duplicates |
| Payload | Minimal resource reference | Less lock-screen exposure | Requires authenticated fetch |
| Regional writes | Single owner per request | Simpler local consistency | Remote latency and failover coordination |

Collapsing is suitable for replaceable state updates, such as a newer timetable version, but not for distinct events that each need user attention. Provider-native topics may reduce explicit fan-out, but their membership and delivery reporting semantics must be checked against consent requirements. The proposed design chooses explicit jobs for auditable eligibility and per-device outcomes. Revisit this decision when measured audience expansion cost dominates and the provider can satisfy the same policy constraints.

---

## 12 — Cost

Illustrative monthly model: 70 workers × $0.05/hour × 730 = $2555; 945 GB replicated queue/job storage × $0.10/GB-month = $94.50; 1.35 billion jobs/month × 1 KB = 1350 GB payload traffic before retries; at $0.09/GB = $121.50. Subtotal $2771/month, excluding API, registry, monitoring, provider charges, backups and cross-region replication. These are hypothetical unit prices, not a quote.

### Cost assumptions and sensitivity

The original subtotal is correct: $2,555 + $94.50 + $121.50 = $2,771 per month. It combines a 730-hour compute month with 30-day traffic estimates and a seven-day steady-state job footprint. These are simplified modeling conventions, not current prices.

| Cost driver | Quantity | Exclusion / sensitivity |
|---|---:|---|
| Worker compute | 51,100 worker-hours | Actual CPU, memory and provider latency |
| Job storage | 945 GB replicated | Indexes, backups, registry and outbox overhead |
| Base payload transfer | 1,350 GB/month | Protocol headers, retries and receipts |
| Expected retry-adjusted payload | 1,420.875 GB/month | Independent failure assumption only |

At the hypothetical $0.09/GB rate, retry-adjusted payload costs about $127.88, raising the modeled subtotal to $2,777.38. Do not add both base and retry-adjusted transfer costs. If storage pricing already includes replication, use the billed logical footprint instead of multiplying it again. Provider fees, monitoring, API instances, database operations and cross-region traffic must be priced separately. The cost per accepted device job and per provider attempt are useful operational ratios, but neither measures actual user receipt.

---

## 13 — Security

Use tenant-scoped authorization, TLS, encrypted token storage, managed provider credentials, secret rotation and audit logs. Require authenticated endpoint registration and deletion. Avoid sensitive lock-screen content; use minimal payloads and authenticated app fetches. Enforce consent, retention and deletion. Restrict campaign permissions and rate-limit abuse. Validate payload size and prevent cross-tenant token access.

### Threat and control matrix

| Risk | Control |
|---|---|
| Cross-tenant endpoint access | Derive tenant from authenticated principal; scope every lookup |
| Unauthorized campaigns | Role-based campaign permission, audit and rate limits |
| Credential leakage | Managed secrets, restricted access and rotation |
| Sensitive notification preview | Minimal payload and user-configurable previews |
| Stale consent | Recheck before dispatch; record policy version |
| Forged receipt | Authenticated device context and job ownership validation |
| Replay or duplicate request | Tenant-scoped idempotency and payload hash |

Provider credentials must be separated by application and environment. A registration token is not a substitute for authenticating the user or proving authorization to send a campaign. Logs should contain opaque request and job IDs, not raw tokens or notification bodies. Deletion workflows should remove or disable endpoints and expire unnecessary job data according to policy. A notification already accepted by a provider cannot reliably be recalled; communicate this limitation when implementing consent revocation and cancellation. Public provider documentation and the candidate evidence register in `references.md` should be checked before selecting concrete payload limits, authentication mechanisms or retry rules.

---

## 14 — Observability

Measure submission latency, outbox age, fan-out lag, oldest eligible job, provider acceptance rate, throttling, retry count, expiry and invalid token rate by provider and priority. Track optional client receipts separately with coverage. Correlate request and job IDs without payloads or raw tokens. Alert on sustained queue age, quota saturation and error spikes.

### Metrics and alerts

| Metric | Type | Interpretation |
|---|---|---|
| submission_latency_ms | Histogram | Durable API response time |
| outbox_oldest_age_seconds | Gauge | Dispatch intent not yet published |
| fanout_pending_jobs | Gauge | Audience expansion pressure |
| eligible_queue_oldest_age_seconds | Gauge | Dispatch delay by priority/provider |
| provider_attempts_total | Counter | Quota consumption |
| provider_accepted_total | Counter | Provider acceptance only |
| job_expired_total | Counter | Work no longer useful |
| client_receipts_total | Counter | Instrumented receipt events only |

Proposed alerts include p95 acceptance above 200 ms for five minutes, sustained first-attempt latency above the five-second objective, and increasing oldest eligible job age near TTL. Alert thresholds must be validated under load. Track retryable and permanent errors separately so invalid endpoints are not mistaken for provider outages. Use bounded-cardinality labels such as provider, region and priority; keep individual device IDs out of metric labels. Trace request acceptance through fan-out and worker attempts using opaque identifiers. Report receipt coverage alongside receipt counts, because unsupported clients make receipt rates incomplete.

---

## 15 — Simulation

Use synthetic devices and one-second ticks. Animate request acceptance, fan-out, priority queues, provider attempts, retry delay and expiry. Let learners vary audience size, quota, outage and consent. Show provider acceptance separately from simulated client receipt. See simulation-spec.md for deterministic rules.

### Existing simulation controls

The following defaults are taken from `simulation-spec.md`; they are not new production settings.

| Control | Default |
|---|---:|
| requests | 3473 |
| devices | 1.5 |
| consent | 1 |
| fanoutCap | 7000 |
| quota | 6000 |
| urgentShare | 0.2 |
| reserve | 0.25 |
| retryShare | 0.05 |
| retryDelay | 5 |
| maxAttempts | 3 |
| ttl | 60 |
| providerDown | false |
| storeDown | false |
| receiptShare | 0.8 |

### Tick order and equations

Initialize queues and counters to zero. Each tick represents one second. If storeDown is true, refuse new requests and freeze processing while wall-clock time advances. Otherwise generate floor(requests × devices × consent) jobs, assign floor(jobs × urgentShare) to urgent and the remainder to bulk. Stamp creation and expiry, append to fan-out FIFO and release up to fanoutCap. Expire jobs in all queues, including delayed retries, when tick >= expiry. Release due retries before dispatch. Reserve floor(quota × reserve) attempts for urgent jobs, then use remaining capacity for bulk and finally unused capacity for urgent. Each job is attempted at most once per tick. When providerDown is true all attempts fail temporarily; otherwise floor(attempts × retryShare) fail transiently using the specified rotating deterministic order. Schedule failures at tick + retryDelay unless maxAttempts is reached. Optional receipts = floor(accepted × receiptShare).

| Experiment | Expected result |
|---|---|
| Healthy, retryShare=0 | 5209 jobs and acceptances; 4167 receipts/tick |
| quota=2000, retryShare=0 | Backlog grows 3209/tick until expiry |
| providerDown=true | No acceptances; bounded retries and failures |
| consent=0 | No new eligible jobs |
| storeDown=true | Refuse new requests; preserve durable state |
| quota=2000, reserve=0.5 | At least 1000 urgent attempts if enough urgent jobs |
| Recovery | Drain only if capacity exceeds arrivals and retry demand |

Acceptance checks: eligible jobs equal queued (including fan-out) plus delayed plus accepted plus terminal failures plus expired at tick boundaries; attempts never exceed quota; no attempts after expiry; attempts per job never exceed maxAttempts; receipts never exceed acceptances; reset clears all counters and queues. The model has one aggregate provider and fixed retry delay, unlike the proposed production design with separate quotas and exponential backoff. Do not derive real latency or delivery guarantees from the synthetic receipt fraction.

---

## 16 — Design Challenge

A campaign creates 100,000 device jobs while a provider permits 2,000 attempts/s and transactional traffic consumes 500/s. Estimate minimum bulk drain time: ceil(100000/1500)=67 seconds without failures. Design reserved capacity, TTL and cancellation behavior; explain what changes during a 30-second outage.

### Deliverables and evaluation

Assume the 100,000 bulk jobs are immediately eligible, the 500 transactional attempts/s continue, and there are no failures. The bulk service rate is 1500/s, so the ideal drain takes 67 ticks. If dispatch is completely paused for 30 seconds before recovery, the earliest ideal completion becomes 97 seconds from the start. With a 60-second TTL, some jobs necessarily expire; if all bulk jobs were created at tick zero, only the eligible work before expiry can be attempted. This pause example is distinct from the simulation's providerDown mode, which continues attempts and consumes retry budgets.

The learner should submit a requirements table, architecture stage, job schema, queue scheduling policy, capacity worksheet, failure timeline and observability plan. Explain how a cancelled campaign stops pending jobs, why in-flight pushes cannot be recalled, and how to handle a token rotation during a retry. Compare the healthy and outage experiments using attempts, accepted jobs, expired jobs and queue age, not only total notifications sent. Full credit requires respecting quota and consent invariants while explaining any sacrificed delivery coverage.

---

## 17 — AI Interview

1. Why return 202 rather than wait for device delivery? Expected: durable asynchronous acceptance.
2. How do you avoid duplicate fan-out? Expected: unique request/device keys and checkpoints.
3. Why distinguish provider acceptance from receipt? Expected: OS/network behavior is outside service control.
4. How do you handle token rotation? Expected: versioned conditional invalidation.
5. How do you protect urgent alerts from bulk traffic? Expected: reserved capacity and fair queues.
6. What happens after ambiguous provider timeout? Expected: bounded retry and possible duplicate, not exactly-once guarantee.

### Interviewer question bank — additional questions

| ID | Difficulty | Question | Strong answer should cover |
|---|---|---|---|
| Q07 | Beginner | What is a device token? | Provider endpoint, rotation, scoped registration |
| Q08 | Intermediate | How do scheduled jobs survive restart? | Durable due time, leases and idempotent release |
| Q09 | Intermediate | How do you handle quiet hours? | Current preference check, defer or expire |
| Q10 | Advanced | How do multiple regions share quota? | Allocated budgets, coordination, fencing |
| Q11 | Advanced | How do you size retry capacity? | Expected attempts, correlated outages, TTL |
| Q12 | Advanced | How do you protect notification privacy? | Minimal payload, tenant isolation, secure credentials |

Evaluate whether the learner states assumptions, distinguishes local durability from external side effects, quantifies bottlenecks, and explains recovery trade-offs. Ask follow-up questions about a worker crash after acceptance and a campaign whose lifetime is shorter than its drain time. Avoid treating memorized provider names as evidence of architectural understanding.

---

## 18 — Architecture Score



### Proposed evaluation rubric

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Registration, scheduling, preferences and delivery semantics |
| Scalability | 15 | Fan-out sizing, partitions and provider quotas |
| Reliability | 15 | Outbox, retries, expiry and recovery |
| Latency and performance | 10 | Acceptance and first-attempt objectives |
| Data design and consistency | 15 | Unique keys, versioning and state transitions |
| Security | 10 | Tenant isolation, consent and credential protection |
| Cost efficiency | 10 | Transparent compute, storage and transfer model |
| Trade-off justification | 10 | Priority, delivery and regional ownership decisions |
| Observability and operations | 5 | Queue age, attempts, outcomes and alerts |
| **Total** | **100** | |

### Scoring guidance

0 = missing or incorrect; 1 = mentioned without explanation; 2 = partially explained; 3 = correct and justified; 4 = detailed, measurable and handles edge cases. Weighted score = sum(score / 4 × dimension weight). Require reviewer evidence and simulation results. No measured production score is assigned. A design that leaks cross-tenant endpoints, falsely promises device receipt, or acknowledges non-durable requests needs remediation regardless of its numeric score.

---

