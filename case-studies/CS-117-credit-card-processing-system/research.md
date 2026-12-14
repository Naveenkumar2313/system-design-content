# CS-117 — Design Credit Card Processing System

> **Content status:** Educational reference design. This document proposes a generic card-processing architecture using fictional transactions and simulated institutions. It does not claim to describe any network's private production architecture. Numerical workload and cost values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 117 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-117 |
| System name | Credit Card Processing System |
| Real-world reference | Generic issuer, acquirer and card network ecosystem |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 117 |
| Difficulty | Advanced (proposed) |
| Short description | Coordinate card authorization, capture, clearing and settlement evidence. |
| Primary users | Merchant operators, customers, financial institutions and support teams |
| Key concepts | Authorization holds, tokenization, capture, idempotency, clearing, disputes, reconciliation |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

Offline educational system with synthetic tokens, integer minor currency units and simulated external institutions. No real credentials, card numbers or financial connections. Model a single currency, online authorization and one or more partial captures within an approved amount. Actual network rules, deadlines, authentication requirements and settlement arrangements vary. Exclude credit underwriting, interest billing, physical terminal protocols and live network integration.

## 01 — Story

A fictional customer buys an item priced at 10,000 units. The merchant asks its payment service to authorize the purchase. The acquirer represents the merchant in the card ecosystem; a network routes messages between institutions; the issuer manages the cardholder account and decides whether to approve the authorization. Approval reserves spending capacity in the simplified issuer model but does not establish that the merchant has received funds.

When the item ships, the merchant captures 7,000 units. The remaining authorization may be captured later if permitted or released. Clearing communicates financial obligations and settlement transfers funds between participating institutions. Merchant payout is a separate operation and can occur on a different schedule. The customer sees a pending purchase before a posted purchase appears.

A lost response illustrates the main engineering challenge. If the issuer approved the authorization but the merchant service did not receive the response, the service cannot safely infer that nothing happened. It must preserve an uncertain state and obtain evidence. Similar ambiguity arises during capture and clearing. The architecture treats each stage as an independently evidenced operation rather than one boolean payment flag.

The design differs from CS-107, which covers general payment processing across methods, by emphasizing card-specific authorization and capture semantics and the institutional boundaries between merchant, acquirer, network and issuer. CS-112 addresses settlement itself; CS-113 handles refunds; CS-116 addresses risk assessment. This case integrates their conceptual interfaces without reimplementing their internals.

## 02 — Requirements

### Functional requirements

| ID | Requirement |
|---|---|
| FR1 | Accept synthetic token and create a payment identity. |
| FR2 | Request and record issuer authorization evidence. |
| FR3 | Support partial captures within confirmed authorization capacity. |
| FR4 | Release unused authorization through a confirmed reversal or expiry. |
| FR5 | Deduplicate requests and external events. |
| FR6 | Track clearing evidence separately from capture. |
| FR7 | Track settlement and merchant payout evidence separately. |
| FR8 | Record refunds and disputes as linked operations. |
| FR9 | Reconcile discrepancies and support human review. |
| FR10 | Expose authorized status history and audit evidence. |

### Non-functional requirements

| ID | Proposed target |
|---|---|
| NFR1 | 99.95% monthly availability for internal API, excluding partner dependencies |
| NFR2 | p95 internal admission latency under 150 ms at design load |
| NFR3 | Zero duplicate logical capture effects in deterministic tests |
| NFR4 | No capture reservation beyond confirmed capacity |
| NFR5 | Durable acknowledged writes within the modeled quorum failure tolerance |
| NFR6 | Recover asynchronous backlog within 120 seconds in default outage model |
| NFR7 | Tenant isolation and least privilege on all operations |
| NFR8 | Traceable state transitions and versioned evidence |

The latency target is for internal admission, not end-to-end issuer response. Availability is measured by valid requests receiving correct responses within the internal deadline; returning an invented approval is never acceptable. Financial correctness takes precedence over availability when authoritative state is unavailable.

## 03 — Scale

Assume 5 million authorization requests, 4 million capture requests, 20 million status reads and 10 million asynchronous events per day. A fivefold peak multiplier is applied independently to each average; this is a planning simplification rather than a measured traffic distribution.

| Workload | Daily | Peak per second (rounded up) |
|---|---:|---:|
| Authorization | 5,000,000 | 290 |
| Capture | 4,000,000 | 232 |
| Status | 20,000,000 | 1,158 |
| Events | 10,000,000 | 579 |

Formula: peak = ceil(daily × 5 / 86,400). With 10% event delivery overhead, attempts = ceil(579 × 1.1) = 637/s. Eight workers at 100 attempts/s provide 800/s; spare capacity is 163/s. A 30-second outage creates 19,110 queued attempts, requiring ceil(19,110 / 163) = 118 seconds of ideal recovery. This assumes steady arrival rate, homogeneous jobs and no partner bottleneck. A queue cannot compensate for a permanently overloaded downstream dependency.

At 1 KB per authorization and capture record, 9 million operations generate 9 GB/day, 810 GB over 30 days with three replicas, and 3.285 TB/year raw. At 500 bytes per event, seven days of replicated event storage is 105 GB. These decimal units exclude indexes, backups, compression and evidence attachments. Status reads averaging 1 KB produce 20 GB/day of response payload. Load tests must include skew toward a popular merchant, slow partner responses and replay bursts, not just uniformly distributed requests.

## 04 — Naive Architecture

![V1](architecture.png)

A merchant calls one application, which stores payment state in a relational database and communicates with a simulated card ecosystem. A single transaction protects local state but cannot include an external institution's independent database. The simplest implementation can use a durable operation record before dispatch and a recovery process after timeout.

A prototype is valuable for teaching state transitions and validating arithmetic before introducing queues and distributed ownership. A local transaction can atomically reserve capture capacity, create the operation and record an event. It cannot prove the external operation completed. A synchronous request handler that keeps a database lock while waiting for a remote response increases contention and still cannot eliminate uncertainty.

The initial architecture has limited throughput and a single application failure domain. A database backup helps recovery but is not a substitute for replication or verified restoration. The prototype should already enforce stable operation identity, authorization limits and evidence provenance so later versions preserve the same invariants.

## 05 — Problems

| Problem | Consequence | Design response |
|---|---|---|
| Lost external response | Outcome unknown | Persist operation and reconcile |
| Concurrent captures | Capacity oversubscription | Atomic reservation |
| Duplicate messages | Repeated effects | Stable IDs and unique constraints |
| Out-of-order evidence | Incorrect state regression | Versioned transitions |
| Slow issuer | Thread exhaustion | Bounded concurrency and deadlines |
| Clearing mismatch | Incorrect financial reporting | Independent reconciliation |
| Regional split | Conflicting writes | Quorum and fencing |
| Sensitive data exposure | Privacy and compliance risk | Synthetic tokens, isolation, minimization |

An approval, capture confirmation, clearing record and settlement receipt are different facts. Collapsing them into a single status hides discrepancies. For example, a capture can be confirmed while clearing evidence is still absent. A late event should not overwrite a more authoritative confirmed state merely because it arrived last. Preserve evidence and evaluate transitions against the current operation version.

A cache can reduce read traffic but cannot authorize new financial mutations. Stale cached capacity is unsafe for concurrent capture decisions. The authoritative database must serialize competing updates for the same payment. A read replica may show older history; the API should expose freshness or use an authoritative read when correctness depends on the latest state.

## 06 — Architecture Evolution

### V2 — Replicated API
![V2](architecture-v2.png)

Introduce a load balancer and stateless API replicas. All replicas use a common payment authority. Replication improves availability but requires a defined write leader and durable commit policy. Requests carry a tenant-scoped operation identity; retries can reach any replica without creating another logical operation.

### V3 — Durable event processing
![V3](architecture-v3.png)

Store operation changes and outbox records in one transaction. A relay publishes committed records to a broker; consumers deduplicate by event identity. Workers dispatch simulated partner operations and report evidence to the authority. Broker acknowledgement is not financial confirmation. A crash after publication but before relay checkpoint can cause redelivery, which consumers must tolerate.

### V4 — Specialized card processing
![V4](architecture-evolved.png)

Separate authorization/capture authority, simulated institutional adapter, reconciliation and accounting consumers. Clearing and settlement evidence are ingested independently. A review console exposes unresolved operations with provenance and access controls. This decomposition allows slow evidence ingestion to scale independently of merchant API traffic.

### V5 — Multi-region ownership
![V5](architecture-global.png)

Route payment mutations to a fenced partition leader backed by quorum replication. Regional API replicas may accept reads but must not independently mutate the same payment. Failover restores committed operation records and outbox progress before new writes. During quorum loss, report unavailable or pending rather than allowing conflicting financial effects. The proposed topology trades some cross-region latency for a single authoritative history.

## 07 — Components

| Component | Responsibility | Authority |
|---|---|---|
| Load balancer | Route healthy API replicas | No financial state |
| Payment API | Authenticate, validate, admit requests | Request contract |
| Payment authority | Reserve capacity and apply evidence | Local payment state |
| Token boundary | Accept opaque synthetic references | Token reference only |
| Partner adapter | Simulate issuer/acquirer/network responses | External evidence interface |
| Outbox and broker | Durable asynchronous delivery | Delivery, not payment outcome |
| Clearing ingestion | Normalize independent reports | Source evidence |
| Reconciliation | Compare operation and report records | Exception records |
| Ledger consumer | Record balanced accounting effects | Accounting records |
| Review console | Investigate discrepancies | Governed review decisions |

### Logical schema

| Entity | Important fields and constraints |
|---|---|
| Payment | tenant_id, payment_id, currency, authorized, reserved, captured, released, version |
| Operation | operation_id, payment_id, kind, amount, state, version, external_ref |
| Request identity | tenant_id, key, canonical payload hash, operation_id; unique tenant/key |
| Evidence | source, source_event_id, operation_id, observed outcome, timestamp; unique source/event |
| Outbox | event_id, aggregate_id, version, event_type, payload; unique event_id |
| Clearing item | report_id, item_id, amount, currency, operation_ref |
| Exception | exception_id, evidence links, state, reviewer, resolution version |

Use integer minor units with checked arithmetic. Currency is immutable for a payment. The operation record and reservation are committed together. Store evidence append-only and derive a current projection from valid transitions. Tenant identity comes from the authenticated context, not a client-supplied field alone. External identifiers are scoped to the issuing source because different sources may reuse values.

The core invariant is reserved + captured + released <= authorized, with all counters nonnegative. Authorization capacity is usable only after confirmed approval. An unknown capture retains its reservation; a confirmed failure releases the reservation; a confirmed success converts it into captured amount exactly once. A reversal of unused capacity must not consume capacity already reserved for unresolved captures.

## 08 — Data Flow

See [data-flow.md](data-flow.md) for sequence diagrams.

### API contracts (conceptual, offline)

| Operation | Input | Output |
|---|---|---|
| Create authorization | synthetic token, amount, currency, request identity | operation ID and pending state |
| Request capture | payment ID, amount, request identity | capture ID or capacity rejection |
| Read payment | payment ID | versioned status and stage evidence |
| Submit simulated evidence | source event identity, operation reference, outcome | accepted or duplicate |
| Review exception | exception ID, expected version, evidence reference | updated review state |

A request identity reused with a different canonical payload is rejected. A repeated identical request returns the existing operation. The service commits the local intent before dispatching a simulated operation. A worker reports evidence, and the authority applies a valid state transition under a transaction. The external simulator is separate from the local database; the model deliberately permits lost responses.

Worked example: confirmed authorization 10,000; reserve capture A for 7,000; available capacity becomes 3,000. A concurrent capture B for 4,000 is rejected. A successful A moves 7,000 from reserved to captured, leaving capacity 3,000. A confirmed release of 3,000 leaves no available capacity. Clearing and settlement receipts are tracked separately; they do not create another capture. A refund is a linked operation, not a rewrite of captured history.

For accounting illustration only, a confirmed capture of 7,000 can produce a balanced journal of debit processor receivable 7,000 and credit merchant payable 7,000 in a simplified intermediary book. A later settlement receipt can debit cash and credit receivable. Fees and payout are excluded from this example; actual account mappings depend on the institution's accounting policy.

## 09 — Failure Scenarios

| Failure | Expected recovery |
|---|---|
| API crash before local commit | No acknowledged operation; retry same identity |
| API crash after commit | Return existing operation on retry |
| Partner response lost | Retain unknown state and reconcile |
| Duplicate confirmation | Apply terminal transition once |
| Worker crash after event delivery | Replay with stable event ID |
| Clearing report late | Keep clearing status pending |
| Amount or currency mismatch | Create review exception |
| Database leader failure | Recover committed state under new fenced leader |
| Quorum unavailable | Stop authoritative mutations |

A timeout is a transport observation, not a financial outcome. Recovery distinguishes definitive rejection from uncertainty. The system must not automatically release a capture reservation simply because a worker lease expired. A lease controls work ownership, not whether an external financial action occurred.

If clearing reports a different amount from confirmed capture, preserve both records and create an exception. Do not silently alter the capture to make totals match. A human reviewer can request an independently authorized correction through a separate accounting workflow, with evidence and approval history. Duplicate report ingestion must not duplicate exception records or accounting effects.

Disaster recovery exercises should include restoring a backup and replaying durable logs, comparing aggregate counters with operation records and checking outbox delivery. A restored system must establish current ownership before accepting mutations. Recovery time and recovery point objectives require measurement; replication alone does not establish them.

## 10 — Scaling

Partition by payment identity so authorization and capture reservations share one transactional boundary. Merchant-wide reporting can use asynchronous projections rather than cross-partition locks. A popular merchant may still generate many independent payments; distribute those payments across partitions while retaining tenant-level access controls.

Use bounded worker pools and backpressure for simulated partner operations. When downstream latency rises, cap concurrent requests and preserve durable work rather than spawning unlimited tasks. Separate status reads, evidence ingestion and financial mutation workloads to prevent a reporting burst from starving payment authority. Read replicas and caches can serve historical views with explicit freshness semantics.

The default event capacity is 800 attempts/s against 637 attempts/s. Losing one of eight workers leaves 700/s and only 63/s spare; losing two leaves 600/s and backlog grows. This illustrates why normal headroom and failure headroom are different. Autoscaling should consider oldest queue age, processing latency and downstream capacity, not only CPU. A hot payment remains serialized even if the system adds more shards; scaling cannot remove the correctness boundary for one aggregate.

For global deployment, partition ownership can be distributed across regions while each payment has one active write authority. Rebalance only after committed state and pending operations are transferred safely. Use versioned routing and fencing to reject stale writers.

## 11 — Trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Strong consistency for capture capacity | Prevents over-capture | Higher write latency |
| Asynchronous evidence processing | Isolates slow dependencies | Pending states visible longer |
| Append-only evidence | Auditability | Storage and retention complexity |
| Per-payment partitioning | Local atomicity | Merchant reports need projections |
| Quorum ownership | Prevents split-brain mutations | Reduced availability during partitions |
| Human review | Handles ambiguity | Operational workload |

Exactly-once delivery is not assumed. The objective is one logical effect through stable identities, atomic local updates and evidence-based recovery. A distributed transaction spanning independent institutions is not assumed available. Local ACID transactions protect local invariants; external outcomes require independent evidence.

A synchronous design is easier to understand but exposes the request path to partner latency. An asynchronous design introduces operational complexity and requires clear customer-facing pending states. Choose the latter for long-running or uncertain work, while keeping admission and capacity checks synchronous. A single region may be sufficient for a prototype; multi-region ownership is an extension justified by resilience requirements, not a default necessity.

## 12 — Cost

Illustrative monthly partial infrastructure estimate, not vendor pricing:

| Item | Assumption | Monthly USD |
|---|---|---:|
| API replicas | 6 × 100 | 600 |
| Event workers | 8 × 80 | 640 |
| Database nodes | 3 × 300 | 900 |
| Broker nodes | 3 × 120 | 360 |
| Metadata storage | 810 GB × 0.10 | 81 |
| Event storage | 105 GB × 0.10 | 10.50 |
| Monitoring | fixed assumption | 150 |
| Total | sum | 2,741.50 |

This excludes network charges, institutional fees, backups, evidence storage, security tooling, staffing, taxes and extra regional capacity. It is a partial teaching estimate, not a production budget. Compare designs using cost per successful logical operation and per retained evidence record, while measuring reliability and latency. Reducing storage by deleting unresolved evidence would be a false economy. Retention should be governed by policy and legal requirements rather than a universal number.

## 13 — Security

Use synthetic opaque tokens only. Do not store real card numbers, security codes, PINs or authentication secrets in the educational implementation. In production, PCI DSS scope and controls require qualified assessment; tokenization alone does not guarantee compliance. Minimize sensitive data, isolate the card-data boundary, encrypt data in transit and at rest, and use managed key access with rotation and audit controls.

Authenticate merchant operators and enforce tenant-scoped authorization for each payment. Separate operational support, financial approval and administrative roles. Require evidence-backed review and independent approval for exceptional corrections. Redact logs and traces; do not include credentials or full payment payloads. Restrict access to evidence reports and define retention and deletion policies consistent with applicable obligations.

Treat external evidence as untrusted until source authenticity and schema validity are established. Use replay-resistant event identity, version checks and bounded input sizes. A security incident response plan should cover credential revocation, isolation, evidence preservation and recovery. Fraud assessment is a separate governed service; this case does not provide live risk rules or ways to circumvent card controls.

## 14 — Observability

| Metric | Purpose |
|---|---|
| Admission latency p50/p95/p99 | Internal service performance |
| Unknown operation age | Detect unresolved outcomes |
| Capture invariant violations | Critical correctness signal |
| Duplicate event count | Delivery behavior |
| Clearing discrepancy count and age | Reconciliation health |
| Queue depth and oldest age | Worker capacity |
| Quorum and leader changes | Ownership health |
| Ledger posting lag | Accounting integration |

Use correlation IDs across local operations and evidence without exposing sensitive data. Distinguish internal availability from external institution availability. Alert on any invariant violation, sustained queue growth or unresolved evidence beyond a governed review window. Dashboards should show rates with denominators, not just counts. A rising duplicate count may reflect retries rather than repeated financial effects; compare logical operations with delivery attempts.

Run synthetic end-to-end checks that create fictional authorization and capture records, inject duplicate evidence and verify final counters. Operational runbooks should identify the authoritative source for each stage and specify when to stop mutations. Incident reviews should document impact, evidence and corrective actions without inventing a successful outcome.

## 15 — Simulation

See [simulation-spec.md](simulation-spec.md). The offline simulator exposes 12 controls and nine scenarios. It models capacity reservations, independent external evidence and a deterministic event queue. A timeline distinguishes authorization, capture, clearing and settlement. Learners can inject lost responses and duplicate events and observe why the local state remains pending until evidence arrives.

Default queue arrival is 637 attempts/s, service capacity 800/s, and outage 30 seconds. The simulator checks nonnegative counters and the authorization capacity invariant after every transition. No real card details, network access or money movement are used. The specification is not an implemented application.

## 16 — Design Challenge

Design a card processing service for the stated workload. Start with a single database and explain the boundary between local commit and external evidence. Then introduce replicated APIs, asynchronous processing, partitioned ownership and regional recovery. Provide a schema, state transition table, capacity calculations and failure tests.

Acceptance criteria: two competing captures cannot exceed confirmed authorization; duplicate requests return the same logical operation; unknown outcomes retain reservations; clearing discrepancies remain visible; settlement evidence does not repeat capture; quorum loss prevents conflicting writes. Explain which requirements can be satisfied by a prototype and which require production validation. Compare synchronous and asynchronous approaches and justify the chosen trade-offs. Use only synthetic records.

## 17 — AI Interview

| Question | Expected reasoning |
|---|---|
| 1. How do issuer and acquirer differ? | Cardholder versus merchant institutional roles. |
| 2. Does authorization imply settlement? | No; distinct evidence stages. |
| 3. How do partial captures work? | Atomic capacity reservation and confirmed conversion. |
| 4. What happens on timeout? | Unknown state, independent evidence. |
| 5. How are retries deduplicated? | Stable scoped identity and payload binding. |
| 6. Why use an outbox? | Atomic local state and event intent. |
| 7. How is clearing mismatch handled? | Preserve evidence and review exception. |
| 8. Why partition by payment? | Local consistency boundary. |
| 9. How does failover stay safe? | Quorum, fencing and replay. |
| 10. What does tokenization achieve? | Data minimization, not automatic compliance. |
| 11. How is capacity calculated? | Peak rate, retry overhead and spare capacity. |
| 12. How do refunds differ from reversals? | Linked post-capture operation versus release of unused authorization. |

## 18 — Architecture Score

| Criterion | Weight |
|---|---:|
| Requirements completeness | 10 |
| Scalability | 15 |
| Reliability | 15 |
| Latency and performance | 10 |
| Data design and consistency | 15 |
| Security | 10 |
| Cost efficiency | 10 |
| Trade-off justification | 10 |
| Observability and operations | 5 |
| Total | 100 |

Score each criterion from 0 to 4: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(weight × score / 4). A design violating the authorization capacity invariant must be revised regardless of aggregate score. Reviewers should distinguish a documented target from a measured result. See [references.md](references.md) for suggested public background reading.
