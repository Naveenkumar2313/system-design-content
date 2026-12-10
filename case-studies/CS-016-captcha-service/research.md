# CS-016 — Design a CAPTCHA Service

> **Content status:** Educational reference design. This document proposes a generic, highly available CAPTCHA service; it does not claim to describe any vendor's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 16 in Category A: Web & Internet Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-016 |
| System name | CAPTCHA Service |
| Real-world reference | reCAPTCHA / hCaptcha (reference products) |
| Category | Web & Internet Systems |
| Category number | A |
| Case number | 16 |
| Difficulty | Beginner (with intermediate extension topics) |
| Short description | Issues and verifies human-verification challenges for protected websites. |
| Primary users | Website visitors, site developers, administrators |
| Key concepts | Challenge lifecycle, accessibility, expiration, verification, atomic state, load balancing |
| Related component IDs | CMP-001 (Load Balancer); additional components TBD |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

- Initial deployment is single-region; global distribution is an extension.
- Verification is one abuse-prevention layer, not identity verification.
- Workload and performance figures are illustrative.

---

## 01 — Story

### Actors
- Visitor completes a verification step.
- Site backend requests a verification decision.
- Administrator manages site registration and policies.
### Core user journey
A visitor submits a protected form, completes an accessible verification challenge, and the website backend checks the resulting proof before accepting the action.
### Problem boundaries
Focus on challenge issuance and server-side verification; CAPTCHA is one abuse-prevention layer, not proof of identity.

### A practical example

Consider a community website that allows visitors to create accounts. The site wants to reduce automated submissions without making ordinary registration unnecessarily difficult. It delegates a verification step to a CAPTCHA service instead of implementing a separate challenge system for every form. The visitor remains a user of the community website; the CAPTCHA service supplies a limited verification decision, not an account or an identity.

1. The developer registers the website and configures the registration action.
2. When verification is required, the website backend requests a challenge reference.
3. The visitor completes the offered interaction or selects an accessible alternative.
4. The website backend sends the resulting proof to the verification service over an authenticated connection.
5. The service checks its authoritative state and returns a decision. The website independently applies its account creation rules.
6. If verification cannot be completed, the site offers a fresh challenge or an appropriate recovery route rather than silently accepting the action.

The distinction between a challenge and a proof is important. A challenge is a temporary verification interaction; a proof represents its completion and must still be checked by the backend. A successful decision does not establish the visitor's identity, intent or future behaviour. The website must retain its own authorization and abuse-prevention policies.


---

## 02 — Requirements

### Functional requirements
| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Register protected sites | Must |
| FR-02 | Issue a short-lived challenge | Must |
| FR-03 | Provide accessible alternatives | Must |
| FR-04 | Verify a submitted proof server-side | Must |
| FR-05 | Bind proof to site and intended action | Must |
| FR-06 | Reject expired or previously consumed proofs | Must |
| FR-07 | Support policy management | Should |
| FR-08 | Collect aggregate service metrics | Should |
### Non-functional requirements
| ID | Requirement | Initial target / policy |
|---|---|---|
| NFR-01 | Latency | p95 verification under 100 ms service-side, illustrative |
| NFR-02 | Availability | 99.9% monthly illustrative |
| NFR-03 | Consistency | Single successful consumption per proof |
| NFR-04 | Security | Authenticated site verification and protected state |
| NFR-05 | Accessibility | Alternative verification and recovery path |
| NFR-06 | Privacy | Minimize collection and retention |
### Out of scope for the initial version
Identity verification, vendor-specific detection models and global active-active state.

### Requirement interpretation and acceptance criteria

Site registration establishes the administrative boundary for the service. A public site identifier identifies an integration, while backend credentials authorize server-side operations. The browser must not receive backend credentials. A site administrator should be able to disable an integration without requiring a new application deployment.

The issuance endpoint returns a reference only after the required state has been recorded. Verification distinguishes a valid decision, an invalid or expired proof, and a temporary service failure. These outcomes must not be collapsed into a single success flag at the website integration layer. In particular, an unavailable dependency cannot justify a positive verification decision.

Accessibility is a functional requirement rather than a cosmetic enhancement. The interaction should support keyboard navigation, clear instructions, compatible assistive technology and a recovery route when the offered interaction is unsuitable. Evaluate the alternative with users instead of assuming that a second challenge modality solves every accessibility problem.

The latency objective measures service processing, not the time a person spends completing an interaction. Availability should be measured for issuance and verification separately; a healthy issuance endpoint cannot compensate for an unavailable verification endpoint. For a thirty-day month, 99.9% time-based availability corresponds to approximately 43.2 minutes of downtime, though a request-based service objective requires a different denominator.


---

## 03 — Scale

### Workload assumptions
| Metric | Illustrative value | Reasoning |
|---|---|---|
| Challenges/day | 1,000,000 | Issuance workload |
| Verifications/day | 800,000 | 80% of issuance |
| Average issue RPS | 11.57 | 1,000,000 / 86,400 |
| Average verify RPS | 9.26 | 800,000 / 86,400 |
| Peak combined RPS | 200 | Planning assumption |
| Challenge lifetime | 300 seconds | Illustrative |
| State size | 1 KB | Excludes indexes |
| Peak live state | ~60 MB | 200 issues/sec × 300 sec × 1 KB upper bound |
### Capacity notes
Account for replicas, expired state cleanup and telemetry. Human completion time is excluded from API latency.
### Questions for a production sizing exercise
Measure completion rates, peak traffic, accessibility outcomes and retention needs.

### Worked capacity estimates

The combined daily volume is 1.8 million issuance and verification requests. Dividing by 86,400 seconds gives approximately 20.83 requests per second on average. The assumed peak of 200 requests per second is about 9.6 times that average. Completion and verification are distinct events: the ratio of verification requests to issuance requests is not necessarily the fraction of visitors who successfully complete a challenge, because retries and abandoned interactions affect the counts.

For an illustrative peak split of 100 issuance and 100 verification requests per second, a five-minute lifetime gives approximately 30,000 unexpired issued records if none is removed early. At 1 KB per record this is about 30 MB of raw state. The table's 60 MB estimate is a conservative bound assuming the entire combined peak consists of issuance. Three full copies of that bound require roughly 180 MB before storage-engine overhead, indexes and any additional retention. These are decimal storage units and planning estimates, not measured database memory requirements.

At a hypothetical sustained processing capacity of 100 requests per second per service instance, three healthy instances provide 300 requests per second. At the 200 RPS peak, utilization is approximately 67%. Losing one instance leaves exactly 200 RPS of nominal capacity and no spare capacity for bursts. Real sizing must include latency distributions and separate measurements for issuance and verification, since they need not consume equal resources.

Expired records should be removed according to a defined retention policy. Cleanup can lag without extending proof validity: the verification service checks the expiry independently of physical deletion. Longer retention of consumed records, where required for audit or retry semantics, must be included in a separate storage estimate.


---

## 04 — Naive Architecture

### Simplest viable design
One application issues challenges and verifies proofs against a single state database. The site backend receives the decision.
### Naive architecture diagram
See `architecture.png`.
### Why begin here?
Establish the lifecycle and verification contract before distributing state.

### Initial request sequence

- The website backend sends an issuance request to the application.
- The application validates the registered site and creates a temporary record in the database.
- The visitor receives the challenge reference through the website integration and completes the interaction.
- The backend submits the proof to the same application, which checks the authoritative record and returns a decision.

A relational database is a reasonable starting point because transactions can protect lifecycle changes and unique constraints can prevent duplicate record identifiers. This is a proposed implementation choice, not a requirement to use a particular database product. The application should keep the temporary state outside process memory so that an ordinary restart does not invalidate every outstanding challenge.

This architecture is suitable for demonstrating correctness at modest traffic. It has no independent service redundancy, and a database outage affects both issuance and verification. Adding more features to the single process does not remove those limitations.


---

## 05 — Problems

| Problem | Why it occurs | User/system impact | Likely improvement |
|---|---|---|---|
| Single server | One process | Outage or saturation | Replicas |
| State contention | Concurrent verification | Slow decisions | Atomic state operations |
| Expired state | Retention overhead | Storage growth | TTL cleanup |
| Dependency outage | State unavailable | Verification unavailable | Redundancy and explicit failure policy |
| Accessibility barriers | Single challenge modality | Excluded visitors | Accessible alternatives |

### Why the problems matter

Issuance and verification share resources in the naive design. A burst of new challenges can delay decisions for visitors who have already completed an interaction. Separating capacity or reserving resources for verification is a possible improvement when measurements show contention. It also introduces scheduling and operational complexity, so it should be justified by observed demand.

A process-local cache is not an authoritative record of whether a proof has already been consumed. Replicas can disagree if they independently update local state. Correctness therefore depends on the shared state transition, even when cached site policies help reduce repeated reads.

A storage cleanup backlog can increase resource consumption and operational cost. Monitor both logical expiration and physical deletion. A visitor should receive a clear recovery option after expiry, while operators should investigate unusual expiration rates for possible usability or service problems.

An additional concern is policy inconsistency during deployment. If different replicas interpret the same interaction under incompatible policy versions, users can receive inconsistent outcomes. Version policies and define how outstanding challenges are handled when an administrator changes a setting.


---

## 06 — Architecture Evolution

### V1 — Single application and database
Issue and verify through one application; `architecture.png`.
### V2 — Replicated application behind a load balancer
Stateless replicas share authoritative state; `architecture-v2.png`.
### V3 — Shared atomic challenge state
Separate verification workers and use atomic lifecycle transitions; `architecture-v3.png`.
### V4 — Separate control and verification planes
Versioned site policies and asynchronous telemetry; `architecture-evolved.png`.
### Global evolution
Regional services route verification to the authoritative home region for each proof; do not accept the same proof independently in multiple regions. See `architecture-global.png`.

### Evolution rationale and limitations

**V1:** Establish a reliable issuance and verification contract before optimizing throughput. Keep the state model small and make the outcome visible to the website backend. The main limitation is that the application and database are single points of failure.

**V2:** Introduce CMP-001 and multiple application replicas. Each replica uses the same authoritative state, so a visitor does not need to return to the instance that issued the challenge. Health checks remove unavailable instances from routing. This improves application availability, but the shared database remains a dependency and may become the bottleneck.

**V3:** Separate verification capacity from issuance capacity and enforce atomic lifecycle transitions in the shared state store. The verification path must remain correct during concurrent requests and service restarts. Partitioning or replication should be considered only with a clearly defined consistency contract. The new operational concern is coordinating independent services and monitoring their dependencies.

**V4:** Move site administration and policy publication into a control plane. Request-serving services use validated policy versions; aggregate telemetry is processed outside the critical path. A temporary reporting outage should not prevent otherwise valid decisions. A policy outage needs an explicit last-known-good policy and revocation strategy; indefinitely using stale authorization settings is not acceptable.

**Global stage:** Place request-serving capacity near users while maintaining authoritative ownership of proof state. A regional outage may require issuing a fresh challenge in a healthy region rather than attempting an unsafe independent verification. The cost of this design includes cross-region latency, replication and operational coordination. Regional deployment does not automatically provide globally consistent writes.


---

## 07 — Components

| Component ID | Component | Responsibility | Required? |
|---|---|---|---|
| CMP-001 | Load Balancer | Route healthy instances | V2 onward |
| TBD | Site backend | Enforce verification decision | Yes |
| TBD | Challenge API | Issue challenges | Yes |
| TBD | Verification service | Validate proof and lifecycle | Yes |
| TBD | State store | Authoritative challenge state | Yes |
| TBD | Policy store | Site settings | V4 |
| TBD | Telemetry worker | Aggregate service metrics | V4 |
### Component interactions
Site backend communicates with the service; verification uses authoritative state. Only CMP-001 is confirmed.

### Responsibility boundaries

The website backend owns the protected business operation. It interprets the verification result together with its own account, session and authorization checks. The challenge API owns issuance and the verification service owns the final decision. Neither service should directly create an account or submit a website form on behalf of the visitor.

The state store owns lifecycle truth, while the policy store owns versioned integration settings. The telemetry worker produces aggregate operational information and is not an authority for verification. The load balancer distributes traffic and observes service readiness; it does not decide whether a visitor has completed verification.

The browser-facing interaction and site administrator are additional actors, not newly assigned catalogue components. Component identifiers remain TBD until the master component index confirms them. This avoids creating conflicting identifiers across case studies.


---

## 08 — Data Flow

### Flow A: Challenge issuance
Site requests a challenge; service validates site registration and records expiry and action binding; visitor receives challenge reference.
### Flow B: Verification
Site backend submits proof; service checks validity and atomically consumes a valid unused proof. Site backend accepts the protected action only after success.
### Flow C: Telemetry
Aggregate issuance, completion and verification outcomes asynchronously without storing challenge answers in logs.
### Example challenge record
```json
{"challenge_id":"example-id","site_id":"site_123","action":"form_submit","status":"issued","expires_at":"2026-11-19T10:05:00Z"}
```
### Example decision event
```json
{"event_id":"evt_001","outcome":"verified","policy_version":1}
```

### Lifecycle and API contract

A proposed lifecycle distinguishes issued, completed, consumed and expired records. Completion means the verification interaction has been accepted by the service; consumption means the backend has obtained a successful final decision for that proof. Expiration is enforced whenever a record is checked. The exact implementation of the interaction is outside this case study.

For the educational API, `POST /v1/challenges` represents issuance and `POST /v1/verifications` represents backend verification. These are illustrative endpoints, not vendor API names. The issuance response contains a challenge reference and expiry metadata. Verification returns a decision category and a request identifier. Invalid, expired and already consumed proofs receive non-success decisions; dependency failure receives an unavailable outcome. Authentication and site/action binding are enforced on the server.

The authoritative store must make the final successful consumption a single atomic operation. A concurrent submission must not produce two independent positive decisions. If a response is lost after consumption, the backend should not assume that an unknown outcome authorizes the protected action. A fresh challenge is a straightforward recovery policy for the initial design. Any future idempotent decision retrieval must be explicitly scoped to the original authenticated operation.

### State model considerations

| Field | Purpose |
|---|---|
| challenge_id | Unique opaque reference |
| site_id | Registered integration boundary |
| action | Intended protected operation |
| status | Authoritative lifecycle state |
| issued_at / expires_at | Server-controlled lifetime |
| policy_version | Policy associated with issuance |
| consumed_at | Optional record of final consumption |

The original example record is a minimal subset of this proposed schema. Sensitive verification material is not included in telemetry or client-facing diagnostic messages. The website's own transaction state remains separate from challenge state.


---

## 09 — Failure Scenarios

| Failure | Detection | Immediate effect | Mitigation / recovery |
|---|---|---|---|
| Replica failure | Health checks | Reduced capacity | Remove unhealthy instance |
| State unavailable | Dependency errors | No reliable decision | Return unavailable; retry safely |
| Expired proof | Expiry check | Verification rejected | Issue fresh challenge |
| Telemetry outage | Backlog | Delayed reporting | Bounded buffering |
| Region outage | Regional health | Home-region proofs unavailable | Reissue after recovery or in healthy region |

### Recovery and validation exercises

| Additional failure | User-visible outcome | Recovery evidence |
|---|---|---|
| Issuance response lost | Visitor cannot start the interaction | Fresh issuance works; unused state expires |
| Verification response lost | Website cannot confirm the decision | Recovery follows the defined unknown-outcome policy |
| Policy update rejected | Existing integration remains on approved policy | Version and audit records show rejected rollout |
| Cleanup delayed | No extension of proof validity | Expiry checks still reject expired records |
| Alternative interaction unavailable | Visitor needs another recovery route | Accessibility incident tracked and recovery restored |

For each exercise record the trigger, expected system state, user-visible outcome, recovery action and metric proving recovery. A service instance returning to a healthy state is not sufficient evidence by itself; issuance and verification must also complete correctly. During an outage, the website should communicate that verification is temporarily unavailable rather than blaming the visitor for an invalid interaction.

Telemetry recovery is different from verification recovery. Bounded buffering may delay or lose some aggregate events according to policy, but it must not change an authoritative decision. Document that distinction in incident reports.


---

## 10 — Scaling

### 10× traffic
Replicate stateless APIs and measure state throughput.
### 100× traffic
Partition state by challenge identifier; separate issuance and verification capacity.
### 1,000× traffic
Deploy regional services with explicit authoritative ownership and disaster recovery.
### Scaling decision checklist
Measure CPU, state latency, availability, completion rates and cost before scaling.

### Capacity progression

At 10× the baseline peak, the service receives 2,000 combined requests per second. At the illustrative 100 RPS per-instance capacity, twenty healthy instances would be required merely to match demand. More capacity is needed for failures and bursts. This calculation assumes linear scaling and does not prove that the state store can sustain the resulting load.

At 100×, the combined peak is 20,000 RPS. Measure state operations per request, storage latency and partition distribution before choosing a partition count. Independent issuance and verification scaling allows resources to follow actual workload rather than a fixed ratio. Monitor each service's latency and error rate separately.

At 1,000×, the illustrative peak is 200,000 RPS. Regional capacity planning must include traffic redistribution during an outage. A healthy region that has no spare capacity cannot absorb another region's traffic simply because global routing is available. Define recovery objectives, data ownership and regional admission limits before enabling failover.

Scale based on sustained resource pressure and service objectives, not request count alone. A slow state dependency can increase in-flight work without increasing throughput. Load tests should use synthetic verification outcomes and measure the actual service contract rather than attempting to reproduce vendor detection behaviour.


---

## 11 — Trade-offs

| Decision | Option A | Option B | Considerations |
|---|---|---|---|
| State | Single database | Partitioned store | Simplicity versus scale |
| Verification | Interactive | Accessible alternative | Friction and inclusion |
| Deployment | Single region | Multi-region | Latency versus consistency |
| Telemetry | Synchronous | Asynchronous | Freshness versus request latency |
### Required decision record format
Context, options, chosen option, rationale, gains, sacrifices and revisit conditions.

### Example decision record: authoritative state

- **Context:** Multiple replicas must agree whether a proof has already been consumed.
- **Options:** Local process state or shared authoritative state with atomic transitions.
- **Chosen option:** Shared authoritative state for the initial replicated design.
- **Rationale:** Correctness must not depend on which replica receives a request.
- **Gain:** Consistent lifecycle decisions across replicas and process restarts.
- **Sacrifice:** Additional dependency latency and availability requirements.
- **Revisit condition:** Measured state throughput or regional latency requires a different ownership model that preserves the same correctness guarantee.

A second decision concerns telemetry. Asynchronous reporting is preferred because the visitor should not wait for aggregate analytics. This sacrifices immediate reporting freshness and requires an explicit buffering and loss policy. A third decision concerns regional deployment: begin in one region for simplicity, then introduce regional ownership when latency or availability requirements justify the extra coordination.


---

## 12 — Cost

| Cost item | Main cost driver | Measurement needed |
|---|---|---|
| Load balancer | Requests and hours | RPS |
| Compute | Instance hours | CPU and memory |
| State | Operations and storage | Live challenges |
| Telemetry | Ingestion and retention | Events/day |
| Network | Transfer | Bytes/request |
### Estimation worksheet
Monthly cost = compute + load balancing + state + network + telemetry. Use selected provider prices, region and date; no fabricated currency estimate.

### Illustrative usage worksheet

Assume a thirty-day month at the baseline daily workload. Issuance produces 30 million requests and verification produces 24 million requests, for 54 million combined requests. Three continuously running service instances account for 2,160 instance-hours. These figures are usage quantities, not a currency quote.

If one abstract state operation is assumed per request, the simulation would represent 54 million operations per month. A real implementation may perform multiple reads, writes or transactions per request, so production storage billing must use measured operation counts. Similarly, network charges depend on actual request and response sizes and the provider's transfer rules.

A complete estimate should include policy storage, backups, redundancy, monitoring retention and operational support. Compare the cost of additional capacity with the reliability objective rather than selecting the cheapest deployment regardless of failure tolerance. Record the provider, region, pricing date, currency and assumptions before presenting a monetary estimate.


---

## 13 — Security

### Threats and controls
Protect site credentials, enforce authorization, use encrypted transport, short-lived proofs and single-use verification. Minimize personal data and provide accessible recovery. Treat verification as one layer rather than an identity guarantee.
### Validation rules
Validate site registration, intended action, expiry and proof status on the server. Return a controlled unavailable result when authoritative state cannot be checked.

### Security and privacy review

| Concern | Design control |
|---|---|
| Unauthorized integration changes | Administrative authentication, authorization and audit records |
| Credential exposure | Keep backend credentials server-side and support rotation |
| Repeated proof submission | Authoritative single-use lifecycle enforcement |
| Cross-site or cross-action misuse | Server-side binding to registered integration and intended action |
| Sensitive diagnostic data | Redacted logs and restricted access |
| Dependency failure | Explicit unavailable decision rather than positive verification |
| Excessive demand | Bounded resource usage and integration-level quotas |

The service should collect only information necessary for the declared verification and operational purposes. Establish retention periods for temporary state, diagnostic logs and aggregate metrics separately. Access to administrative records should follow least privilege. Avoid retaining raw challenge answers or unnecessary personal identifiers in telemetry.

Security review must also consider the website integration: a successful verification is not a substitute for authorization, input validation or transaction integrity. Accessibility recovery should be a supported product workflow with an appropriate policy, not an undocumented exception. The design deliberately does not specify proprietary detection models or methods for defeating verification.


---

## 14 — Observability

| Metric | Type | Why it matters |
|---|---|---|
| challenge_issued_total | Counter | Demand |
| verification_total | Counter | Decision volume |
| verification_latency_ms | Histogram | Performance |
| verification_errors_total | Counter | Reliability |
| completion_ratio | Gauge / derived | Usability |
| healthy_instances | Gauge | Capacity |
### Logs and traces
Use request IDs and outcome classes; exclude secrets and challenge answers.
### Example alerts
High error rate, sustained latency, low healthy capacity or sudden completion-rate changes.

### Operational interpretation

Track issuance and verification latency separately and distinguish invalid decisions from service errors. An increase in invalid outcomes does not necessarily indicate an infrastructure outage. Conversely, a high count of completed API requests does not establish that visitors are successfully completing the interaction.

Useful additional metrics include state operation latency, state capacity saturation, expired record cleanup lag, policy version distribution and telemetry backlog. Measure completion ratios over defined cohorts and time windows so that interactions still in progress are not automatically counted as failures. Use aggregate accessibility feedback to identify barriers without collecting unnecessary sensitive information.

Example alert policies can compare sustained verification latency against the illustrative 100 ms objective and alert when healthy capacity falls below the expected peak. Thresholds and evaluation windows should be tuned using measured behaviour. A dashboard should show demand, capacity, errors and visitor outcomes together, while keeping identifiers out of unbounded metric labels.


---

## 15 — Simulation

### Learning objective
Observe issuance and verification capacity, state pressure and dependency failures using synthetic outcomes.
### Initial simulation controls
See `simulation-spec.md` for defaults and equations.
### Expected outputs
Offered, completed, unavailable requests and modeled latency.
### Experiments
Increase traffic, fail a worker, disable state and restore service.
### Simulation model warning
Synthetic completion outcomes are not a model of CAPTCHA effectiveness.

### Simulator controls and equations

The companion specification uses a deterministic one-second model with synthetic requests. Its defaults are issuance 100 RPS, verification 100 RPS, three instances, 100 RPS per instance, zero failed instances, state capacity 500 operations/sec, state available and state latency 20 ms.

- Offered = issuance RPS + verification RPS.
- Healthy capacity = max(0, instances − failed instances) × per-instance capacity.
- Admitted = min(offered, healthy capacity).
- Completed = min(admitted, state capacity) when state is available; otherwise zero.
- Unavailable = offered − completed.
- Modeled latency = 5 ms + state latency for completed requests; undefined when none complete.

| Experiment | Offered | Completed | Unavailable | Modeled latency |
|---|---:|---:|---:|---:|
| Baseline | 200 | 200 | 0 | 25 ms |
| 10× both traffic inputs | 2,000 | 300 | 1,700 | 25 ms |
| One failed instance | 200 | 200 | 0 | 25 ms |
| All instances failed | 200 | 0 | 200 | Undefined |
| State unavailable | 200 | 0 | 200 | Undefined |
| State capacity reduced to 100 | 200 | 100 | 100 | 25 ms |
| State latency increased to 200 ms | 200 | 200 | 0 | 205 ms |

Each experiment changes only the named input from baseline. Restore state availability to demonstrate recovery. The model has no queue or retries and treats each admitted request as one abstract state operation. Completed means an issuance response or verification decision, not necessarily a successful proof. The fixed latency means mean and p95 are identical in this model; it does not model real queueing delays or CAPTCHA effectiveness. These results follow the supplied simulation specification rather than introducing new simulator controls.


---

## 16 — Design Challenge

### Challenge: Build a CAPTCHA service
Design challenge issuance, accessible completion and server-side verification. Start with one server and evolve to replicated services. Deliver requirements, architecture, API contracts, state model, capacity estimates, failure analysis, security and observability plan. Explain expiration, single-use state and accessibility.

### Learner deliverables and acceptance tests

1. Explain the visitor, website backend and service responsibilities.
2. Draw the initial architecture and the evolution to replicated services using the supplied diagrams as reference.
3. Define issuance and verification contracts, including invalid and unavailable outcomes.
4. Describe the authoritative state model, expiry and single-consumption guarantee.
5. Calculate baseline and peak capacity using explicit assumptions.
6. Demonstrate replica failure, state outage and recovery using the simulation.
7. Explain accessibility, privacy and administrative controls.
8. Record at least two architectural trade-offs and conditions for revisiting them.

The evaluator should check that a learner can explain why a completed interaction still requires backend verification, why state failure cannot produce a positive decision and why an accessible recovery path is required. The exercise assesses system design reasoning rather than the ability to implement or defeat a real CAPTCHA algorithm.


---

## 17 — AI Interview

### Interviewer question bank
| ID | Difficulty | Question | What a strong answer should cover |
|---|---|---|---|
| Q01 | Beginner | What does CAPTCHA do? | Verification layer, limitations |
| Q02 | Beginner | Why expire challenges? | Lifecycle and retention |
| Q03 | Intermediate | Why use atomic state? | Single consumption |
| Q04 | Intermediate | How do replicas share state? | Authoritative storage |
| Q05 | Advanced | How do regions coordinate? | Ownership and failure policy |
| Q06 | Intermediate | How do you support accessibility? | Alternatives and recovery |
### Follow-up evaluation dimensions
Assumptions, data flow, failure modes, privacy and trade-offs.

### Additional interview questions

| ID | Difficulty | Question | What a strong answer should cover |
|---|---|---|---|
| Q07 | Beginner | How does a challenge differ from a proof? | Interaction versus backend decision |
| Q08 | Intermediate | What if a verification response is lost? | Unknown outcome and safe recovery |
| Q09 | Intermediate | Why separate telemetry from verification? | Latency and failure isolation |
| Q10 | Intermediate | How do you estimate live state? | Issuance rate, lifetime and overhead |
| Q11 | Advanced | How should policy changes be rolled out? | Versioning, validation and revocation |
| Q12 | Advanced | How do you distinguish usability from reliability? | Cohort completion and service errors |

A strong interview answer states assumptions before selecting technology, separates business authorization from verification and identifies the limitations of the simplified simulation. The interviewer should ask for evidence or a worked example when a learner claims a design is scalable or highly available.


---

## 18 — Architecture Score

### Proposed evaluation rubric
| Dimension | Weight | Evidence |
|---|---|---|
| Requirements completeness | 10 | User journeys |
| Scalability | 15 | Capacity |
| Reliability | 15 | Recovery |
| Latency and performance | 10 | API latency |
| Data design and consistency | 15 | Lifecycle |
| Security | 10 | Verification controls |
| Cost efficiency | 10 | Cost model |
| Trade-off justification | 10 | Decisions |
| Observability and operations | 5 | Metrics |
| **Total** | 100 |  |
### Scoring guidance
Score each dimension 0–4 (missing to detailed). Weighted score = sum(score / 4 × weight). Require reviewer evidence.

### Evidence and review guidance

Use the same nine weighted dimensions throughout the architecture evolution. A score of zero indicates missing or incorrect reasoning; one indicates a mention without explanation; two indicates partial treatment; three indicates correct and justified reasoning; four indicates detailed, measurable reasoning with relevant edge cases. For example, a reliability score of three contributes 11.25 points out of its fifteen-point weight.

A reviewer should inspect the actual requirements, capacity calculations, state lifecycle, failure exercises and design decisions before assigning scores. A high total does not override a critical correctness or accessibility issue. Record the evidence, reviewer comments and required corrections alongside the score. This rubric is an educational assessment proposal, not an independently measured production quality rating.

