# CS-116 — Design Fraud Detection System

> **Content status:** Educational reference design. This document proposes a generic defensive payment risk assessment platform, not a vendor's private production architecture. All workloads, costs and evaluation results are illustrative.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 116 in Category F: Payments & Financial Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-116 |
| System name | Fraud Detection System |
| Real-world reference | Generic payment risk assessment platforms |
| Category | Payments & Financial Systems |
| Category number | F |
| Case number | 116 |
| Difficulty | Advanced (proposed) |
| Short description | Assess synthetic payment events and support accountable risk decisions and investigation. |
| Primary users | Payment services, risk analysts, model operators, customer support |
| Key concepts | Event streaming, feature stores, model serving, review, calibration, audit |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-14 |

### Scope and assumptions

The platform provides risk recommendations to a separate payment authority. It never moves money. All examples use invented records and abstract model inputs; no operational detection thresholds or evasion techniques are supplied. The design includes synchronous assessment, asynchronous feedback, model governance and appeals. Real deployment would require independent legal, privacy, security and financial review.

## 01 — Story

Imagine a fictional marketplace receiving millions of payment requests. A customer expects a timely response, while the marketplace needs to identify potentially unauthorized activity without unfairly interrupting legitimate purchases. A manual team cannot inspect every event. A risk assessment service helps prioritize cases and records the basis of each recommendation. It is not a judge of a person's character, and a model output is not proof of wrongdoing.

A payment service submits a tokenized transaction reference and receives a recommendation: proceed to ordinary payment checks, request review, or report that assessment is unavailable. The payment service remains responsible for the actual payment decision. An analyst can inspect authorized evidence and record an independently reviewed outcome. A customer can challenge an incorrect restriction through support. Later confirmed outcomes become carefully governed evaluation data. The architecture must protect both the customer and the institution, including during outages.

## 02 — Requirements

| ID | Functional requirement |
|---|---|
| FR1 | Accept authenticated assessment requests with stable identifiers. |
| FR2 | Validate schemas and minimize sensitive data. |
| FR3 | Retrieve versioned, authorized model inputs. |
| FR4 | Serve an approved model and return a recommendation. |
| FR5 | Persist the recommendation and provenance before acknowledging it. |
| FR6 | Create review cases idempotently. |
| FR7 | Support analyst decisions and customer appeals. |
| FR8 | Ingest verified outcome labels with provenance. |
| FR9 | Evaluate and deploy approved model versions. |
| FR10 | Provide operational and model-quality dashboards. |

| ID | Non-functional requirement (proposed target) |
|---|---|
| NFR1 | Assessment p95 latency below 150 ms under planned load. |
| NFR2 | Assessment availability target 99.9% monthly. |
| NFR3 | No duplicate authoritative assessment per request revision. |
| NFR4 | No silent substitution of missing inputs with trusted values. |
| NFR5 | Audit every model promotion and review override. |
| NFR6 | Encrypt data in transit and at rest. |
| NFR7 | Recover committed decisions without losing acknowledged records within the modeled quorum failure boundary. |
| NFR8 | Measure false positives, calibration and appeal outcomes on mature labels. |

Availability is not synonymous with approval. A timely unavailable response can satisfy the API contract but must be counted separately from a completed assessment. The payment authority owns its documented contingency policy. The risk platform cannot silently return a favorable result when its evidence is incomplete.

## 03 — Scale

Assume 10 million assessments per day, 20 million feedback and lifecycle events per day, and 5 million status reads per day. A peak multiplier of five gives ceil(10,000,000 / 86,400 × 5) = 579 assessments/s, 1,158 events/s and 290 reads/s. These are planning estimates, not measurements. Provision independently for synchronous and asynchronous paths because the latter can accumulate a backlog without immediately blocking requests.

At 2 KB per assessment, raw decision storage is 20 GB/day. Thirty days with three replicas requires 1.8 TB before indexes and backups. At 1 KB per event, the stream produces 20 GB/day; seven days with three replicas requires 420 GB. Use decimal units throughout. Longer retention is subject to purpose and privacy review, not an automatic requirement.

Assume each inference replica sustains 100 requests/s in a synthetic load test. Eight replicas provide 800/s, leaving 221/s spare at peak. Losing two leaves 600/s, only 21/s spare; this is a narrow margin and warrants load shedding and additional capacity testing. A separate event consumer pool of eight workers at 200 events/s each offers 1,600/s. With 10% delivery overhead, provision ceil(1,158 × 1.1) = 1,274 attempts/s. Spare capacity is 326/s. A 30-second total consumer outage creates 38,220 attempts of backlog, drained in approximately 118 seconds under constant peak traffic. This is an ideal fluid approximation; actual recovery depends on partition skew and storage throughput.

## 04 — Naive Architecture

![V1](architecture.png)

A single application validates a request, reads a database, invokes a local model and stores a recommendation. A basic analyst interface reads the same database. This is useful for teaching the request lifecycle because it has few moving parts. A transactional uniqueness constraint prevents repeated requests from creating duplicate decisions. The model is packaged with the application and changed only through a reviewed release.

The prototype has a single failure domain and couples model computation to API resources. Slow investigations compete with online assessment queries. A deployment may interrupt both services. Historical inputs can become inconsistent with the model if the application reads mutable data without recording provenance. The prototype should remain a synthetic exercise rather than a production financial service.

## 05 — Problems

The first problem is latency: multiple remote lookups and inference can exceed the payment service deadline. The second is data freshness: an input may arrive after the request or be missing altogether. Third, duplicate deliveries can create inconsistent review cases or count the same outcome repeatedly. Fourth, labels are delayed and incomplete; a transaction without a complaint is not automatically a confirmed legitimate transaction. Fifth, model changes can alter customer outcomes without an obvious infrastructure failure.

A further problem is fairness. Aggregate accuracy can hide unequal error rates and poor appeal outcomes. Analysts need controlled access to evidence, but unrestricted access would introduce privacy risk. The system must separate operational telemetry from customer information. Finally, an unavailable model is a distinct condition from an unfavorable assessment. Conflating them creates unjustified restrictions or unsafe assumptions.

## 06 — Architecture Evolution

### V2 — Replicated API

![V2](architecture-v2.png)

A load balancer distributes requests among stateless API replicas. The decision database remains authoritative, with unique request identities and transactional commits. Model serving becomes a separate bounded service so API and inference resources can scale independently. Read-only dashboards use a projection instead of competing with decision writes. The model registry records approved artifacts and compatibility metadata.

### V3 — Durable event processing

![V3](architecture-v3.png)

Introduce a transactional outbox and broker. A committed assessment and its publication intent share a database transaction. A relay publishes events at least once; consumers deduplicate by event identity. Stream workers build versioned input projections and process verified outcome events. The online path reads a bounded snapshot rather than scanning historical data. Offline analytics consume governed copies and never update the online decision record directly.

### V4 — Specialized risk platform

![V4](architecture-evolved.png)

Separate the assessment API, input service, model serving, decision authority, review workflow and evaluation pipeline. The authority persists the input snapshot reference, model version, policy version and recommendation. A review case is linked to that record rather than replacing it. The offline pipeline creates candidate artifacts, which enter the registry only through approval. A rollback changes the approved version for future requests, not the history of prior assessments.

### V5 — Regional resilience

![V5](architecture-global.png)

Regional API and model replicas serve nearby clients. Each decision partition has a quorum-backed write authority and fenced ownership. A minority partition cannot create competing authoritative records. A regional failover requires a confirmed ownership transition; stale replicas may provide clearly labeled read-only information. Model artifacts are replicated and verified before activation. Regional data residency and deletion obligations constrain replication. A global architecture is not permission to copy all customer data everywhere.

## 07 — Components

| Component | Responsibility | Consistency |
|---|---|---|
| Load balancer | Distribute authenticated API traffic | Health-aware routing |
| Assessment API | Validate requests and deadlines | Stateless |
| Input service | Retrieve approved snapshot | Versioned, freshness-aware |
| Model serving | Execute approved artifact | Immutable version per request |
| Decision authority | Persist recommendation and outbox | Transactional uniqueness |
| Broker | Deliver lifecycle events | At least once |
| Stream workers | Build input projections | Idempotent updates |
| Review service | Assign cases and record outcomes | Versioned state transitions |
| Evaluation pipeline | Evaluate mature labels | Reproducible snapshots |
| Registry | Store approved artifacts and metadata | Controlled promotion |

### Logical data model

| Table | Key fields and constraints |
|---|---|
| assessment | tenant_id, request_id, revision, payload_digest, model_version, snapshot_id, recommendation; unique tenant/request/revision |
| input_snapshot | snapshot_id, schema_version, observed_at, provenance_ref, completeness_state |
| review_case | case_id, assessment_id, state, version; unique assessment_id |
| review_action | action_id, case_id, actor_ref, reason_ref, timestamp |
| outcome | outcome_id, assessment_id, label_version, source_ref, observed_at |
| model_registry | model_version, artifact_digest, schema_version, approval_ref, state |
| outbox | event_id, aggregate_id, version, payload_ref, publication_state |

Keep identifiers tenant-scoped. Store references to controlled evidence rather than copying sensitive payloads into every table. A request digest detects conflicting reuse of an identifier. Model artifacts are immutable; promotion pointers are mutable only through audited authorization. Review actions are append-only, and the case row is a projection of the current state.

## 08 — Data Flow

The payment service submits `POST /v1/assessments` with a synthetic request ID, revision and tokenized reference. The API validates authorization and schema, checks whether a committed decision already exists, retrieves an approved snapshot, and calls the pinned model version. The authority commits the recommendation and outbox record atomically. A retry with the same identity and digest returns the stored result; a conflicting digest returns a conflict. A new revision is explicitly authorized and linked to the previous assessment.

`GET /v1/assessments/{id}` returns the authorized status and a limited explanation. `POST /v1/reviews/{id}/actions` records an analyst action with expected case version. A stale version produces a conflict rather than overwriting another analyst's decision. `POST /v1/outcomes` accepts verified outcome events from authorized internal sources. These are conceptual interfaces for a mock service, not live payment endpoints.

A broker consumer creates a review case only when requested by the committed recommendation. The analyst sees permitted evidence and records a reasoned outcome. An appeal can reopen the review through a new action. Outcome labels are versioned because later evidence can correct an earlier classification. The offline evaluation job joins labels to the original assessment snapshot, not to present-day inputs. This prevents accidental use of future information in historical evaluation.

## 09 — Failure Scenarios

| Failure | Defensive response | Invariant |
|---|---|---|
| Duplicate request | Return committed decision | One decision per revision |
| Lost response after commit | Read by stable identity | No duplicate effect |
| Model unavailable | Return unavailable or review under approved policy | No fabricated assessment |
| Input unavailable | Record incomplete evidence | No silent trusted default |
| Broker outage | Retain outbox for replay | Committed intent survives |
| Duplicate event | Deduplicate consumer effect | One logical review case |
| Concurrent review | Compare expected version | No lost update |
| Model regression | Pause promotion or roll back | Historical provenance unchanged |
| Quorum loss | Reject authoritative writes | No split-brain decisions |

A timeout is not proof that a request failed. The caller can query the authoritative record before deciding whether to retry. A worker crash after processing but before acknowledgment is handled by a durable deduplication record in the same transaction as its local effect. A review backlog should trigger staffing and prioritization decisions rather than silently converting unresolved cases into final judgments.

## 10 — Scaling

Partition decision records by tenant and stable request identity. Partition streams by aggregate where ordered updates matter. A large tenant may need multiple partitions; do not assume tenant hashing alone distributes traffic evenly. Keep synchronous inference separate from batch evaluation and use bounded concurrency to protect latency. Scale consumers using lag and measured processing time, not CPU alone.

A latency budget of 20 ms for ingress and validation, 35 ms for snapshot retrieval, 45 ms for inference, 30 ms for durable commit and 20 ms reserve totals 150 ms. These are design allocations, not independently additive measured percentiles. End-to-end tracing and load tests must verify the actual p95. Batching may improve inference throughput but introduces waiting; online and offline workloads should use different batching policies.

Use point-in-time joins for evaluation and explicit schema compatibility for deployment. Cache immutable artifacts, not mutable authorization decisions. When a projection is stale, expose its freshness state to the assessment authority. The system should preserve backpressure and avoid unbounded queues, which turn overload into prolonged latency and memory exhaustion.

## 11 — Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Synchronous assessment | Immediate recommendation | Tight latency budget |
| Asynchronous review | Human judgment and accountability | Delayed resolution |
| Versioned snapshots | Reproducibility | Storage and privacy overhead |
| Transactional outbox | Durable event intent | Relay and deduplication complexity |
| Quorum authority | Consistent decision identity | Reduced write availability during partition |
| Simple baseline model | Easier evaluation and explanation | May capture fewer relationships |
| More complex model | Potential quality improvement | Higher validation and serving cost |

Evaluate models using a synthetic confusion matrix rather than accuracy alone. For a fictional set of 10,000 mature labeled cases, assume 80 true positives, 20 false negatives, 120 false positives and 9,780 true negatives. Precision is 80/200 = 40%; recall is 80/100 = 80%; false-positive rate is 120/9,900 ≈ 1.21%. Accuracy is 98.6%, which illustrates how a seemingly high accuracy can coexist with substantial review burden. These are invented evaluation results, not a deployed classifier or decision policy. Report uncertainty and label coverage alongside metrics. Never infer an individual's intent from a statistical score.

## 12 — Cost

Illustrative monthly infrastructure estimate, not a cloud quotation:

| Resource | Assumption | Monthly USD |
|---|---|---:|
| API replicas | 6 × 80 | 480 |
| Inference replicas | 8 × 150 | 1200 |
| Stream workers | 8 × 80 | 640 |
| Decision storage | 1800 GB × 0.12 | 216 |
| Broker storage | 420 GB × 0.10 | 42 |
| Observability and registry | Fixed allowance | 300 |
| Total | Partial estimate | 2878 |

This excludes database compute, networking, backups, training, analyst staffing, support, taxes and compliance. In practice human review can be a substantial cost. Reducing unnecessary review through better validation and clearer evidence is preferable to suppressing appeals or ignoring errors. Benchmark resource consumption before committing to capacity.

## 13 — Security

Authenticate service callers, enforce tenant-scoped authorization and use least-privilege roles for analysts, model operators and administrators. Separate model promotion from model development. Protect evidence with encryption, controlled access, retention schedules and audited deletion. Do not store raw card credentials or secrets in logs. Use synthetic identifiers in development and demonstrations.

Sign and verify model artifacts and maintain a provenance record. Treat externally supplied events as untrusted data. Validate schemas, limit payload sizes and isolate malformed messages for controlled investigation. Customer-facing explanations should support meaningful appeals without exposing confidential detection logic. The system must not be used to infer sensitive personal characteristics or automatically deny essential services without appropriate safeguards. NIST AI RMF 1.0 provides a voluntary governance reference for evaluating reliability, privacy, fairness and accountability; it is not a certification of this design.

## 14 — Observability

Track assessment latency, completed assessment rate, unavailable responses, commit errors, duplicate requests, stream lag, snapshot freshness, model version distribution and review age. Separate infrastructure health from model quality. Use mature labeled cohorts to measure precision, recall, false-positive rates and calibration. Monitor label coverage and appeal reversals. Where lawful and appropriate, evaluate disparities with privacy safeguards and uncertainty estimates.

Trace a request using a pseudonymous correlation ID across API, input service, inference and decision commit. Avoid logging raw evidence. A model quality regression requires investigation even if CPU and latency are normal. Define owners for incident response, customer remediation and model rollback. A dashboard should distinguish missing measurements from zero values.

## 15 — Simulation

See [simulation-spec.md](simulation-spec.md). The simulation uses invented outcomes and abstract model results, not real payment data or actionable fraud rules. It demonstrates capacity, duplicate prevention, model availability, review concurrency and evaluation metrics. The learner can observe queue recovery and compare a confusion matrix without changing a real payment decision. All state is local and resettable.

## 16 — Design Challenge

Design a platform that handles 579 peak assessments per second while maintaining a 150 ms p95 target and preserving an auditable decision record. Explain how the platform responds to missing inputs, duplicate requests, a broker outage and a model regression. Propose a review and appeal workflow that does not treat model output as proof. Calculate the capacity needed after losing two inference replicas and explain the assumptions behind the estimate. Submit a component diagram, data model, failure table, evaluation plan and cost estimate. No real customer data or live financial integration is required.

## 17 — AI Interview

| Question | Expected reasoning |
|---|---|
| 1. Why separate risk assessment from payment authority? | Independent responsibilities and no direct movement of funds. |
| 2. Why use a stable request ID? | Retry safety and conflict detection. |
| 3. Why persist model version? | Reproducibility and accountability. |
| 4. What is a point-in-time join? | Historical evaluation without future information. |
| 5. Why is accuracy insufficient? | Class imbalance and error costs. |
| 6. How do precision and recall differ? | Different denominators and meanings. |
| 7. How does an outbox help? | Atomic publication intent. |
| 8. How do you handle missing evidence? | Explicit uncertainty and governed review. |
| 9. How do concurrent analysts avoid overwrites? | Optimistic version checks. |
| 10. What happens during quorum loss? | No competing authoritative writes. |
| 11. How do you roll back a model? | Approved version pointer; preserve history. |
| 12. Why provide appeals? | Correct errors and preserve accountability. |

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

Score each criterion from 0 to 4: 0 missing or incorrect; 1 mentioned without explanation; 2 partially explained; 3 correct and reasonably justified; 4 detailed, measurable and handles edge cases. Weighted score = sum(score / 4 × weight). The reference design is not automatically awarded full marks; assess the learner's actual submission and evidence.
