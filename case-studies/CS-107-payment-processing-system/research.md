# CS-107 — Design Payment Processing System

> **Content status:** Educational reference design. This document proposes a generic payment processing system; it does not claim to describe any provider's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 107 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-107 |
| System name | Payment Processing System |
| Real-world reference | Generic card payment processor and acquiring integration |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 107 |
| Difficulty | Advanced (proposed) |
| Short description | Processes merchant payment operations and tracks their financial lifecycle through settlement. |
| Primary users | Merchants, customers, payment operations teams, finance teams |
| Key concepts | Authorization, capture, clearing, settlement, idempotency, reconciliation, durable orchestration |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

The baseline is a single-currency, card-like payment processor with synthetic tokens and simulated external partners. It supports one full capture per authorization and multiple partial refunds. Partial capture, currency conversion, chargeback adjudication and alternative payment rails are extensions. No real card details or money are required. The processor is not a deposit-taking bank and does not maintain consumer wallet balances. CS-108 and CS-109 can explore ledger and accounting internals independently; this case focuses on the orchestration of financial operations and external outcomes.

## 01 — Story

A customer purchases an item from a merchant. The merchant requests authorization for 100 fictional units using an opaque payment token. The processor records an operation before contacting its acquiring partner. An approval indicates that the issuer has authorized the amount; it does not establish that the merchant has received money. The merchant later requests capture. The processor submits the capture and, after authoritative confirmation, records the corresponding financial obligation. Clearing exchanges transaction records with the partner, while settlement transfers funds according to the agreed schedule. The merchant receives a notification and can inspect the transaction history.

Suppose the partner approves capture but its response is lost. A naive system might send another capture using a new identifier. Instead, the processor retains the original operation in an unknown state and queries or reconciles the outcome using the original reference. The customer sees a pending status rather than an unsupported success or failure. The merchant can fulfill the order according to its own policy once capture is confirmed. A later refund is a separate operation linked to the original capture, not a deletion of payment history.

The central learning objective is that payment correctness spans several independent organizations. A database transaction can make local changes atomic but cannot roll back a remote issuer. The system therefore combines local atomicity, durable operation identifiers, explicit uncertainty, and evidence-based reconciliation. Notifications and dashboards are useful projections, not authorities for movement of money.

## 02 — Requirements

| ID | Functional requirement | Acceptance criterion |
|---|---|---|
| FR1 | Create payment | Persist merchant, amount, currency and token reference with unique ID |
| FR2 | Authorize | Record confirmed approval or decline; preserve unknown outcomes |
| FR3 | Capture | Allow one full capture against valid authorization |
| FR4 | Void | Release unused authorization only after confirmed partner outcome |
| FR5 | Refund | Permit partial refunds within remaining captured amount |
| FR6 | Status | Return operation state and version with merchant authorization |
| FR7 | Clearing | Match partner clearing records to confirmed operations |
| FR8 | Settlement | Record confirmed funds movement and merchant payable allocation |
| FR9 | Notifications | Deliver versioned events with retry and deduplication |
| FR10 | Reconciliation | Identify unmatched records and route exceptions for review |

| ID | Non-functional requirement | Proposed target |
|---|---|---|
| NFR1 | API availability | 99.95% monthly for accepted requests |
| NFR2 | Local API latency | p95 under 200 ms excluding external completion |
| NFR3 | Status latency | p95 under 150 ms for local reads |
| NFR4 | Financial integrity | No unbalanced committed journal or duplicate logical posting |
| NFR5 | Durability | RPO zero for acknowledged writes within quorum failure model |
| NFR6 | Recovery | Regional failover target 15 minutes when quorum survives |
| NFR7 | Notification freshness | p95 under 60 seconds in normal operation |
| NFR8 | Security | Tenant isolation, encrypted transport, audited privileged actions |

Availability is measured at the API boundary, not as a promise that every issuer approves every payment. Declines are valid business outcomes. Pending operations are counted separately from completed operations. The latency target covers durable acceptance of a command; external completion has a separate histogram and partner-specific timeout budget. The recovery objective assumes a surviving quorum and tested routing changes. If the quorum is lost, safety takes precedence over accepting new financial writes.

## 03 — Scale

Assume 500,000 active merchants, 12 million authorizations, 9 million captures, 300,000 refunds, 60 million status reads and 24 million notification jobs daily. Use decimal storage units and a peak factor of five. Divide daily volume by 86,400 seconds and round peak rates upward for planning.

| Operation | Daily count | Peak per second |
|---|---:|---:|
| Authorization | 12,000,000 | 695 |
| Capture | 9,000,000 | 521 |
| Refund | 300,000 | 18 |
| Status | 60,000,000 | 3,473 |
| Notification | 24,000,000 | 1,389 |

These are operation counts, not unique customers. Authorization and capture may occur at different times. Void and settlement traffic are excluded from the simplified sizing baseline and need separate headroom before deployment. A partner experiencing slow responses increases concurrency even if arrival rate stays constant. At 695 authorization requests per second and two seconds mean partner latency, Little's law gives approximately 1,390 concurrent authorization calls. At ten seconds the estimate rises to 6,950, motivating bounded per-partner concurrency rather than unlimited threads.

Assume notification attempts are 10% higher than unique jobs: ceil(1,389 × 1.1) = 1,528 attempts/s. Eight workers at 250 attempts/s provide 2,000 attempts/s and 472 attempts/s spare. A 30-second total worker outage accumulates 45,840 attempt-equivalent jobs. With constant arrivals and restored capacity, ideal recovery takes ceil(45,840 / 472) = 98 seconds. This fluid approximation does not model delayed retries or destination-specific limits; the simulator makes that simplification explicit.

Assume two 400-byte ledger entries for each confirmed capture and refund, conservatively treating all listed operations as confirmed for storage sizing. Daily journal storage = 9.3 million × 800 bytes = 7.44 GB. Thirty days with three replicas requires 669.6 GB before indexes, backups and overhead. Notification records at 1 KB each require 24 GB/day or 504 GB for seven days with three replicas. Status responses averaging 2 KB imply 120 GB/day of response payload. Peak payload bandwidth is 3,473 × 2,000 × 8 = 55.568 Mbps, excluding protocol overhead. Clearing files, authorization metadata and audit storage must be estimated separately.

## 04 — Naive Architecture

![V1](architecture.png)

A single application exposes payment endpoints, stores payment and operation rows in a relational database, and communicates with a simulated acquiring partner. A local transaction inserts the operation before the network call. A second transaction records the result and any journal entries. This is adequate for demonstrating a complete payment lifecycle with low traffic. Even the prototype must use stable operation IDs and must not hold database locks across network calls. The prototype uses a recovery scan for operations left pending after a process restart. Direct notifications are best effort at this stage; financial records remain durable even if a notification fails.

A single database makes it straightforward to enforce uniqueness and inspect transaction history. However, the application, partner connection pool and database share a failure domain. Slow status queries or notification requests can interfere with payment acceptance. The prototype has limited independent scaling and does not provide a credible regional recovery plan.

## 05 — Problems

| Problem | Consequence | Design response |
|---|---|---|
| Lost partner response | Unknown financial outcome | Durable operation and status inquiry |
| Duplicate client request | Repeated operation | Scoped idempotency and payload comparison |
| Concurrent refunds | Refund exceeds capture | Atomic reservation of refundable amount |
| Slow partner | Exhausted request resources | Bounded isolated connection pools |
| Database commit before notification | Missing event | Transactional outbox |
| Duplicate event | Repeated downstream effects | Consumer deduplication |
| Clearing mismatch | Incorrect settlement allocation | Reconciliation exception workflow |
| Regional partition | Conflicting writes | Quorum and fenced ownership |

An important distinction is between a transport failure and a business decline. A timeout is evidence that a response was not received, not evidence that the partner rejected the request. Similarly, a notification arriving twice does not mean that money moved twice. The system should expose these distinctions in its data model and monitoring. Operators must not manually mark unknown payments successful solely because a customer provides a screenshot; authoritative partner evidence and audited exception handling are required.

## 06 — Architecture Evolution

### V2 — Replicated API

![V2](architecture-v2.png)

A load balancer distributes traffic across stateless API replicas. A primary database remains the financial authority; read replicas serve historical queries where staleness is acceptable. Partner calls use separate bounded pools so one slow partner cannot consume all resources. The status endpoint reads the authority when a caller requires a current operation state. API replicas share durable idempotency records, not local memory. This removes the single application bottleneck but still couples notification delivery and partner execution to application processes.

### V3 — Durable orchestration

![V3](architecture-v3.png)

A transaction persists a command and outbox record together. A relay publishes committed records to a durable broker. Workers claim commands with leases, execute partner operations outside database transactions, and persist results using version checks. A recovery scanner identifies abandoned or unknown operations. The broker provides at-least-once delivery; the operation ID and journal uniqueness constraint prevent repeated local financial effects. A lease alone cannot guarantee that a previous worker stopped contacting a partner, so stable partner references and explicit unknown handling remain essential.

### V4 — Specialized processor

![V4](architecture-evolved.png)

Separate orchestration, partner adapters, posting authority, clearing and settlement reconciliation, and notification workers. The posting authority owns the payment state and journal transaction boundary. The orchestration service requests transitions but does not directly modify ledger rows. Clearing files are retained with checksums and import identifiers. Reconciliation compares amounts, currency, operation reference and status before matching. Notifications are emitted only from committed outbox records. A merchant status view may lag, but it includes its version and never authorizes a new financial mutation.

### V5 — Multi-region resilience

![V5](architecture-global.png)

A global router sends mutations to the owning region for each payment partition. A quorum-backed authority replicates committed state across failure domains. A new owner receives a higher epoch; the storage authority rejects writes from stale epochs. Partner operations already in flight remain uncertain until resolved. Regional read projections serve historical queries and expose freshness. If a quorum cannot be established, the system rejects new mutations instead of permitting two owners to post conflicting financial changes. Cross-region latency and data residency constraints must be assessed before selecting actual deployment locations.

## 07 — Components

| Component | Responsibility | State or boundary |
|---|---|---|
| Load balancer (CMP-001) | Route healthy API traffic | Stateless routing |
| Merchant API | Authenticate and validate commands | No financial authority |
| Orchestrator | Schedule operations and recovery | Durable operation state |
| Partner adapter | Translate provider protocol | Stable external reference |
| Posting authority | Validate transitions and commit journals | Authoritative relational transaction |
| Outbox relay and broker | Publish committed events | At-least-once delivery |
| Clearing importer | Validate and stage partner records | Immutable import evidence |
| Reconciliation service | Match records and investigate exceptions | Audited match state |
| Settlement service | Allocate confirmed settlement | Unique settlement allocation |
| Notification workers | Deliver signed merchant events | Retry and delivery history |

### Data model

| Entity | Key fields and constraints |
|---|---|
| Payment | payment_id, merchant_id, currency, amount_minor, state, version |
| Operation | operation_id, payment_id, type, amount_minor, state, partner_ref, version; unique partner reference within partner |
| Idempotency | merchant_id, endpoint, key, request_hash, operation_id; unique scoped key |
| Journal | journal_id, operation_id, posting_type; unique operation and posting type |
| Entry | journal_id, account_id, debit_minor, credit_minor, currency |
| Refund reservation | operation_id, capture_id, amount_minor, state |
| Outbox | event_id, aggregate_id, version, payload, publication state |
| Clearing record | partner_id, file_id, line_id, amount, currency, reference; unique import line |
| Settlement allocation | settlement_id, clearing_record_id, amount; unique clearing record allocation in baseline |

Use integer minor units, explicit currency and nonnegative amounts. A journal must balance per currency. The payment row and its operations are colocated in the baseline. Financial journals and state changes commit in the same transaction. A database uniqueness constraint is the final local defense against duplicate journal insertion. Refund reservations count both pending and confirmed refunds against the captured amount; failed reservations release only on definitive failure. Retain operation identity beyond the client retry window to support reconciliation.

### API contracts

| Endpoint | Purpose |
|---|---|
| POST /payments | Create payment with synthetic token reference |
| POST /payments/{id}/authorize | Request authorization |
| POST /payments/{id}/capture | Request full capture |
| POST /payments/{id}/void | Request authorization release |
| POST /payments/{id}/refunds | Request partial refund |
| GET /payments/{id} | Read authorized status and version |

Mutation requests include a scoped idempotency key. An identical retry returns the existing operation; a different payload using the same key returns a conflict. A durable accepted command can return HTTP 202 and an operation reference. A definitive business decline is represented in operation state, not confused with an infrastructure error. Every lookup checks merchant ownership. The API never accepts a client-supplied success flag as proof of partner completion.

## 08 — Data Flow

The companion data-flow.md includes sequence diagrams. Authorization begins with a durable command, followed by an external request using the operation reference. An approved authorization updates the payment state but does not create a capture journal. Capture requires a valid authorization and atomically claims the capture slot before external execution. On confirmed success the authority posts a balanced journal and emits an event. An ambiguous response leaves the slot claimed until resolution. A void cannot race a pending capture into contradictory terminal states.

Example using fictional units: a capture of 100 debits partner receivable 100 and credits merchant payable 100. A confirmed settlement receipt debits settlement cash 100 and credits partner receivable 100. A merchant payout debits merchant payable 100 and credits settlement cash 100. This simplified zero-fee example separates capture, receipt and payout. A refund before settlement can debit merchant payable and credit partner receivable only when the partner confirms that the clearing obligation is netted; otherwise a separate refund payable is used. After payout, a confirmed refund may create a merchant receivable and refund payable, depending on contractual terms. Never erase the original capture. The exact accounting policy requires professional review before real use.

For a 100-unit capture, two concurrent refund requests of 70 and 50 cannot both reserve funds. The authority locks the capture aggregate, checks confirmed plus reserved refunds, and commits the first valid reservation. The second sees only 30 remaining and is rejected. A timeout does not release the first reservation. This prevents local oversubscription while external outcomes remain uncertain.

Clearing records are staged before matching. A record with the correct reference but wrong currency is an exception, not a match. A settlement batch may contain multiple clearing records and fees; the baseline models zero fees and full allocation. Repeated import of the same file and line cannot allocate funds twice. An unmatched settlement receipt is retained in an exception or suspense workflow rather than assigned to an arbitrary merchant.

## 09 — Failure Scenarios

| Failure | Recovery | Invariant |
|---|---|---|
| API crashes after command commit | Retry returns original operation | One logical command |
| Partner response lost | Query original reference or reconcile | No blind second charge |
| Worker lease expires | Recover operation with stable reference | No new operation identity |
| Journal transaction fails | Roll back state and journal together | Balanced atomic posting |
| Broker redelivers | Deduplicate event ID and version | No duplicate local effect |
| Clearing file repeated | Unique import and allocation keys | No double settlement allocation |
| Refund outcome unknown | Keep reservation | Refund limit preserved |
| Region loses quorum | Reject financial writes | Single authority |

Recovery must distinguish transient errors from definitive failures. A partner that cannot guarantee idempotency or status lookup requires conservative manual reconciliation rather than automatic resubmission. Dead-letter queues are not financial resolution: they indicate that an operation requires attention. A reconciliation operator can attach evidence and request a controlled correction, but the posting authority validates the correction and records a compensating journal. Backups should be restored in isolated environments and compared with partner evidence before reopening writes. Test both crash-before-commit and crash-after-commit boundaries because their correct retry behavior differs.

## 10 — Scaling

Partition by payment ID with merchant-aware routing and keep each payment, its operations and refund reservations together. Merchant-level reports are asynchronous projections, avoiding a single merchant row lock on every transaction. Large merchants may require multiple partitions and fair scheduling to prevent smaller merchants from being starved. A global merchant payable account can be represented by partition-local subaccounts and reconciled totals; the baseline does not claim that arbitrary cross-shard journals are atomic. Cross-partition accounting requires a separate transaction protocol or explicit clearing accounts and reconciliation.

Use bounded queues and admission control before accepting work that cannot be processed within the operational deadline. Once a financial command is accepted, preserve it durably even during overload. Scale partner workers according to latency and contractual limits, not merely CPU. Scale notification workers independently because slow merchant endpoints should not delay financial posting. Historical status queries can use replicas and cursor pagination. A current-state request must read the authority or a projection proven to meet the requested version.

Clearing import can parallelize validation by file chunks, but allocation must enforce unique record identity. Reconciliation joins should be partitioned by partner and settlement date with indexes on external references. Retain unresolved exceptions across reporting windows. Archive immutable history according to approved retention policies while keeping searchable references needed for disputes and audits.

## 11 — Trade-offs

| Decision | Benefit | Cost or limitation |
|---|---|---|
| Relational authority | Atomic constraints and auditability | Write partitioning complexity |
| Asynchronous acceptance | Bounded API latency | Pending states exposed to clients |
| At-least-once events | Durable recovery | Consumer deduplication required |
| Single capture baseline | Simpler financial invariants | No partial shipment captures |
| Strong ownership fencing | Prevents conflicting local writes | Reduced availability during partition |
| Read projections | Scalable history queries | Eventual consistency |
| Conservative unknown handling | Avoids duplicate financial effects | Slower resolution |

Exactly-once delivery across independent organizations is not assumed. Instead, the system aims for one logical effect through durable identifiers, local uniqueness and partner-supported idempotency. The design deliberately prefers correctness over availability for financial writes. This is not a universal prescription for every subsystem: historical reads and notifications can tolerate temporary lag. A multi-provider router can select a healthy partner before submission, but switching after an ambiguous submission risks duplicate charges and is excluded until the original outcome is resolved.

## 12 — Cost

Illustrative monthly infrastructure rates, not vendor quotes:

| Item | Calculation | USD/month |
|---|---|---:|
| API replicas | 12 × 120 | 1,440 |
| Orchestration and partner workers | 12 × 150 | 1,800 |
| Database nodes | 6 × 600 | 3,600 |
| Broker nodes | 3 × 250 | 750 |
| Notification workers | 8 × 100 | 800 |
| Reconciliation workers | 4 × 150 | 600 |
| Journal storage | 669.6 × 0.10 | 66.96 |
| Event storage | 504 × 0.10 | 50.40 |
| Response egress | 120 × 30 × 0.08 | 288 |
| Monitoring allowance | fixed | 500 |
| Total | sum | 9,895.36 |

This partial model excludes payment network fees, taxes, personnel, compliance audits, disaster recovery reserves, backups, clearing storage, and other overhead. Actual cost depends on deployment, partner agreements and retention. Measure cost per confirmed operation alongside cost per accepted command; a surge in unknown outcomes can raise infrastructure expense without increasing successful payments. Reducing duplicate notification attempts through sensible retry scheduling can improve cost without weakening financial durability.

## 13 — Security

Use synthetic tokens in the educational environment. A real implementation would isolate payment data handling, use approved tokenization boundaries, encrypt transport and storage, and minimize retained sensitive data. Never log raw card details or authentication secrets. Authenticate merchant requests and enforce tenant ownership at every resource boundary. Use scoped service identities, key rotation, restricted administrative access and audited changes. Verify partner callback authenticity and replay protections according to the actual partner contract. A callback must match the expected operation, amount and currency before it can advance state.

Separate finance reconciliation roles from unrestricted posting privileges. Require independent approval for exceptional corrections and preserve immutable evidence. Apply rate limits and anomaly monitoring to protect service availability and identify suspicious patterns. Keep synthetic test environments isolated from production credentials and endpoints. PCI DSS and applicable financial regulations require independent assessment; this educational design does not establish compliance or authorize real payment processing.

## 14 — Observability

Track accepted commands, confirmed approvals, declines, unknown outcomes and completion latency separately. Monitor unknown operation age, partner error rates, per-partner concurrency, queue depth, oldest outbox age, journal balance violations, refund reservation age, unmatched clearing records and settlement differences. A journal imbalance is a critical invariant violation and should stop affected posting rather than merely create a dashboard warning. Use correlation IDs across API, operation, partner reference and event records without exposing sensitive tokens. Alert on sustained backlog and reconciliation exceptions according to operational deadlines. Runbooks should identify the authoritative evidence needed before resolving an unknown operation. Synthetic probes must not initiate real charges.

## 15 — Simulation

The companion simulation-spec.md defines a synthetic processor with 12 controls and nine scenarios. It separates a deterministic notification queue from financial state transitions. Learners can compare offered load with worker capacity, observe backlog recovery, and test duplicate commands, unknown outcomes, refund races and settlement import replay. The simulator must assert journal balance and refund bounds after every transition. It is a specification, not an implemented payment service. No external financial endpoints or real credentials are used.

## 16 — Design Challenge

Design a processor that handles twice the baseline notification volume while one partner becomes slow. Explain which resources scale independently and which financial invariants cannot be relaxed. Demonstrate how a lost capture response remains pending, how two concurrent refunds are serialized, and how a repeated clearing file is safely imported. Provide a revised capacity estimate, state transition diagram, recovery plan and cost comparison. Explain why adding API replicas alone cannot solve partner saturation or database contention. Evaluate the proposal using the rubric below and explicitly identify assumptions that would require partner validation.

## 17 — AI Interview

| Question | Expected answer direction |
|---|---|
| 1. Why separate authorization and capture? | Approval is not settlement or captured funds |
| 2. What does a timeout mean? | Outcome unknown, not definitive failure |
| 3. How do retries remain safe? | Scoped idempotency and stable operation identity |
| 4. Why not hold a DB lock during partner calls? | Long contention and remote uncertainty |
| 5. How prevent excessive refunds? | Atomic reservation against captured amount |
| 6. What is clearing? | Exchange and matching of transaction records |
| 7. What is settlement? | Confirmed movement of funds and allocation |
| 8. Why use an outbox? | Atomic state and event persistence |
| 9. How handle duplicate events? | Unique IDs, versions and consumer deduplication |
| 10. How isolate slow partners? | Bounded pools, admission control and recovery |
| 11. What happens on quorum loss? | Reject financial mutations until safe ownership |
| 12. How detect missing financial effects? | Reconcile authoritative records and partner evidence |

## 18 — Architecture Score

| Dimension | Weight |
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

Score each dimension from 0 to 4: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(weight × score / 4). Evaluate the learner's actual design rather than assigning automatic full marks to the reference. Duplicate financial posting, unsupported success claims and unsafe failover are critical correctness issues that must be addressed before a design is considered satisfactory.
