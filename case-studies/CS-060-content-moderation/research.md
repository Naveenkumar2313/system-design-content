# CS-060 — Design Social Media Content Moderation Platform

> **Content status:** Educational reference design. This case proposes a multimodal moderation platform and does not claim to describe a named product's private implementation or policy.
>
> **Source alignment:** The catalogue identifies this as Case 60 in Category C: Social Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-060 |
| System name | Social Media Content Moderation Platform |
| Real-world reference | Instagram/X/Reddit/YouTube-style trust-and-safety are product examples, not asserted architectures |
| Category | Social Media |
| Category number | C |
| Case number | 60 |
| Difficulty | Intermediate |
| Short description | A scalable human-in-the-loop platform that preprocesses text/image/video/audio, applies rules and ML, combines risk/confidence/policy, routes uncertain cases to humans, and supports reports, appeals, audit, and model/policy governance. |
| Primary users | Content creators, users/reporters, moderators, policy teams, ML/safety operators |
| Key concepts | Pre/post moderation, multimodal inference, rule/ML ensemble, risk/confidence, human review, appeal, policy/model version, audit |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-09 |

### Scope and assumptions

- Inputs include text, comments, captions/hashtags, profiles, images, video, audio, and user reports.
- Pre-moderation applies to clear/high-risk cases or policy-required flows. Post-moderation handles ordinary async work.
- Rules and models produce evidence, confidence, severity, and reason codes.
- Risk/policy engines decide `APPROVE`, `BLOCK`, `PENDING`, or `ESCALATE`.
- Humans can approve/remove/restrict/escalate and create durable appeals/reversal.
- All workload/latency figures are illustrative assumptions.

---

## 01 — Story

A user creates a post containing text and an image. The content service stores metadata and emits a moderation event. An orchestrator schedules text, OCR, image, policy, and optional video/audio jobs.

Rules and models provide independent signals. The policy engine combines evidence, confidence, severity, policy version, locale, and account context. Clearly safe content is approved, clearly prohibited content is blocked, and uncertain or high-impact content enters human review.

The reviewer sees policy instructions, raw evidence references, model reason codes, and audit fields. The decision updates content status and an immutable audit record. Reports and appeals can create a new review case or reverse a decision.

### Actors

1. **User/client:** Creates, reports, appeals, and views content status.
2. **Content service:** Stores content metadata and emits events.
3. **Moderation orchestrator:** Builds and executes modality/policy job graph.
4. **Text/image/video/audio services:** Produce model/rule evidence.
5. **Rule/policy/risk engine:** Combines evidence/confidence/severity.
6. **Human review:** Prioritized moderator queue and decision.
7. **Reporting/appeal:** User reports and reversals.
8. **Audit/analytics:** Provenance, fairness, drift, decisions.
9. **Storage/queue:** Durable content, evidence, jobs, state.
10. **Monitoring:** Latency, backlog, quality, cost.

### Core user journey

1. Content is created and metadata stored.
2. Moderation event is published.
3. Preprocessor extracts text/OCR/frames/transcript.
4. Text/image/video/audio/rule/model jobs run.
5. Risk/policy engine combines evidence.
6. `APPROVE`, `BLOCK`, `PENDING`, or `ESCALATE` is recorded.
7. Pending/escalated content enters human queue.
8. Moderator decides and records reason.
9. Content status and downstream publication propagate.
10. Report/appeal creates additional audit/review.

### Problem boundaries

The case covers intake, preprocessing, multimodal inference, policy/risk, human review, report/appeal/audit, and operations. It does not provide a specific harmful-content model, legal conclusion, or named provider private implementation.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Accept moderation jobs for text/media/profile/content | Must |
| FR-02 | Preprocess text/image/video/audio safely | Must |
| FR-03 | Apply rules and versioned ML models | Must |
| FR-04 | Produce risk/confidence/severity/reason evidence | Must |
| FR-05 | Approve/block/hold/escalate content | Must |
| FR-06 | Assign and prioritize human review | Must |
| FR-07 | Moderator approve/remove/restrict/escalate | Must |
| FR-08 | Accept reports and aggregate duplicate reports | Must |
| FR-09 | Appeal/review/reverse decisions | Must |
| FR-10 | Restrict/warn account under policy | Should |
| FR-11 | Model/policy versioning and rollback | Must |
| FR-12 | Audit provenance/model/policy/action | Must |
| FR-13 | Propagate status to content/feed/CDN | Must |
| FR-14 | Analytics/drift/fairness reporting | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Text moderation latency | Illustrative p95 < 500 ms for synchronous |
| NFR-02 | Async media | Queue and post-status SLA per media type |
| NFR-03 | Availability | 99.95% moderation API/rules |
| NFR-04 | Throughput | Independent modality and queue scale |
| NFR-05 | Accuracy/fairness | Calibrated segment/language monitoring |
| NFR-06 | Explainability | Evidence/reason code and policy version |
| NFR-07 | Reliability | Outbox/retry/DLQ/idempotency |
| NFR-08 | Security/privacy | Least privilege, encryption, redaction |
| NFR-09 | Human operations | SLA, workload, escalation, burnout controls |
| NFR-10 | Reproducibility | Immutable model/policy/input reference |

### Out of scope

Specific legal decisions, proprietary classifiers, human clinical judgment, universal policy interpretation, and private production infrastructure.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Daily active users | 300 million |
| Posts/day | 100 million |
| Comments/day | 1 billion |
| Images/day | 140 million |
| Videos/day | 20 million |
| Moderation items/day | 1.26 billion |
| Peak moderation RPS | 500,000 |
| Human review cases/day | 5 million |
| Reports/day | 50 million |
| Average text | 1 KiB |
| Average image | 3 MiB |
| Average video | 50 MiB |

Estimates:

- `1.26 billion / 86,400 ≈ 14,583` moderation items/second average.
- A 5× peak ≈72,915 items/second for combined modalities.
- 50 million reports/day ≈579 reports/second average.
- 5 million human reviews/day ≈58/s average plus burst.
- Text is high RPS/low payload; video/image is lower RPS/high bandwidth/GPU.

### Sizing questions

- Pre- vs post-moderation share.
- Text/image/video/audio modality distribution.
- Human team size/SLA and language coverage.
- Retention of raw/evidence/audit.
- Model throughput/cost and GPU batching.
- Policy and model version count.

---

## 04 — Naive Architecture

### Simplest viable design

One API calls one text classifier and stores an APPROVE/BLOCK boolean.

**Components**
- Content API
- Single model
- Result database

**Flow**
1. Submit text.
2. Classify.
3. Store result.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

It demonstrates a moderation decision but lacks multimodal processing, rules, policy/context, model version, human review, appeals, audit, false-positive handling, queue, and replay.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Single model | Low policy coverage | Rules/ensemble/multimodal |
| False positive | Safe content blocked | Confidence/human/appeal |
| False negative | Harmful content visible | Defense in depth/reports |
| Media sync in API | Timeout/bandwidth | Async job/queue |
| Queue backlog | Late decisions | Priority/autoscale/DLQ |
| Policy ambiguity | Inconsistent human action | Versioned policy/work instructions |
| Report duplicates | Review spam | Aggregate/dedup |
| No provenance | Non-reproducible decision | Model/policy/evidence audit |
| Model drift | Accuracy declines | Drift/calibration/retrain |
| Raw content in logs | Privacy leak | Redact/reference/encryption |
| Appeal lost | No reversal | Durable case/workflow |
| Cross-locale bias | Unequal outcomes | Segment/fairness/human |

---

## 06 — Architecture Evolution

### V1 — Single classifier

Text classifier decision. Fast but insufficient.

### V2 — Rules and modality models

Deterministic rules and independent text/image/video/audio signals.

### V3 — Risk/policy engine

Combines evidence/confidence/severity/policy/context.

### V4 — Human review

Uncertain/high-impact cases enter prioritized queues.

### V5 — Reports/appeals/audit

User reports, duplicate aggregation, appeals, reversal, immutable audit.

### V6 — Governance/scale

Policy/model version, fairness/drift, regional/sharded queues, replay.

### Proposed evolved architecture

1. Content service stores metadata/reference and publishes event.
2. Orchestrator creates a moderation case and modality jobs.
3. Preprocessors extract text/OCR/frames/transcript.
4. Text/image/video/audio/rule models produce signals.
5. Risk/policy engine combines evidence and confidence.
6. Decision is approve/block/hold/escalate.
7. Human review handles hold/escalation.
8. Reports/appeals can reopen a case.
9. Policy/content status propagates to feed/CDN.
10. Audit/analytics store provenance/outcome/drift.

### Decision state

`PENDING → APPROVED / BLOCKED / ESCALATED`

`ESCALATED → APPROVED / BLOCKED / APPEAL_PENDING`

`APPEAL_PENDING → CONFIRMED / REVERSED`

Every transition includes policy/model/version, reason, evidence reference, actor, time, and audit ID.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Moderation/reviewer control traffic |
| TBD | Content Service | Content metadata/reference/event |
| TBD | Moderation API | Case/create/status/review |
| TBD | Orchestrator | Modality/policy job graph |
| TBD | Preprocessor | Text/OCR/frame/transcript |
| TBD | Text Model | Text/rule/language signals |
| TBD | Image Model | Image visual/OCR |
| TBD | Video Model | Frame/transcript/time segments |
| TBD | Audio Model | Transcript/audio classifier |
| TBD | Rule Engine | Deterministic policy |
| TBD | Risk/Policy Engine | Evidence/confidence/severity |
| TBD | Broker/Queue | Durable modality/review jobs |
| TBD | Human Review | Assignment/moderator decision |
| TBD | Reporting/Appeal | Report, appeal, reversal |
| TBD | Audit/Analytics | Provenance/fairness/drift |
| TBD | Media Storage | Raw/derived evidence |
| TBD | Monitoring | Queue/latency/model/quality |

---

## 08 — Data Flow

### Flow A: Pre/post moderation

1. Content service stores content and emits event.
2. Orchestrator creates case/job graph.
3. Preprocessor extracts modality evidence.
4. Rules/models emit signals.
5. Policy engine calculates risk/confidence.
6. Decision is approved/blocked/held/escalated.
7. Content status/CDN/feed propagates.

### Flow B: Human review

1. Queue prioritizes case.
2. Assignment applies policy/language/qualification.
3. Moderator sees evidence/policy/model reason.
4. Moderator decides and records reason/code.
5. Case and downstream status update.
6. Appeal creates a new case/reversal.

### Flow C: Reporting

1. User submits report.
2. Report service validates/dedups/links case.
3. Existing case/escalation is updated.
4. Notification/audit is recorded.

### Example case

```json
{
  "case_id":"mod_01J...",
  "content_id":"post_01J...",
  "policy_version":"policy-2026-12",
  "model_versions":["text-v42","image-v18"],
  "risk_score":0.91,
  "confidence":0.84,
  "decision":"BLOCK",
  "reason_codes":["violent-threat","explicit-harm"]
}
```

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Model timeout | Latency/health | Bounded fallback/human/hold |
| Model drift | Offline/onlive metrics | Retrain/calibrate/rollback |
| Queue backlog | Lag/oldest age | Scale/priority/DLQ |
| Preprocessor failure | Job error | Retry/DLQ/human |
| Policy conflict | Version/config validation | Hold/escalate/fail closed |
| Human outage | SLA/assignment | Reassign/backup |
| False positive/negative | Report/appeal/metrics | Reversal/calibration |
| DB outage | Transaction/health | Durable hold/failover |
| Missing evidence/audit | Provenance check | No final without required evidence |
| Content deleted | Status/event | Cancel stale job |

---

## 10 — Scaling

- Separate text/image/video/audio worker pools.
- Scale queue/model according to oldest age/throughput.
- Batch image/text inference where allowed.
- Cache policy/model manifests.
- Shard moderation cases by content/tenant/time.
- Partition human review by language/policy/risk.
- Scale media preprocessing independent of text.
- Replay by model/policy version.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| Pre vs post | Faster harm reduction vs availability | False positives/latency |
| Rules | Deterministic/explainable | Coverage/brittleness |
| ML | Broad coverage | Drift/bias/calibration |
| One vs ensemble | Simple vs robust | Cost/latency |
| Human review | Judgment | Cost/SLA/burnout |
| Auto block | Fast | Appeal/false positive |
| Async media | Scalable | Publication window |

### Required decision record

Record context, policy/model, evidence/confidence, human, false-positive/negative impact, rollback trigger.

---

## 12 — Cost

### Cost categories

API/queue, text/image/video/audio GPU/CPU, raw/derived media storage, human review, moderation DB/audit, cache, analytics, monitoring.

### Estimation worksheet

Let `C` = moderation items/day and modality shares `T,I,V,A`.

`daily_cost = C × (text_cost_share + image_cost_share + video_cost_share + audio_cost_share) + human_cost + storage/audit + queue`

Add replication, network, GPU model latency, and human operations separately.

---

## 13 — Security

- Authenticate content/moderator/admin/report/appeal.
- Least-privilege raw media/evidence access.
- Encrypt content/evidence at rest/transit.
- Isolate worker, model, and content buckets.
- Redact sensitive text/media in logs.
- Audit decisions/model/policy/action.
- Fairness/locale and moderator abuse controls.
- Access/retention for reporters/appeals.

---

## 14 — Observability

### Metrics

Moderation RPS/latency, queue lag, model p95, confidence/risk distributions, approve/block/hold/escalate, human backlog/SLA, false positive/negative, report/appeal reversal, drift, GPU/worker, audit completeness.

### Logs/traces

Trace case/content/model/policy/moderator IDs. Redact raw content/private reporter. Store evidence references and reason codes.

### Alerts

- Queue/SLA backlog.
- Model drift/timeout.
- Audit missing.
- Human outage.
- Policy mismatch.
- False positive/negative anomaly.

---

## 15 — Simulation

### Learning objective

Demonstrate pre/post multimodal moderation, rule/ML/policy, human, reports/appeal, drift, queue, audit, and rollback.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| moderation_requests_per_second | Requests/s | Slider | 14583 | 1 | 1000000 |
| text_share | Text share | Slider | 0.60 | 0 | 1 |
| image_share | Image share | Slider | 0.25 | 0 | 1 |
| video_share | Video share | Slider | 0.10 | 0 | 1 |
| human_review_share | Human share | Slider | 0.05 | 0 | 1 |
| false_positive_probability | False positive | Slider | 0.02 | 0 | 1 |
| false_negative_probability | False negative | Slider | 0.01 | 0 | 1 |
| queue_capacity | Queue capacity | Slider | 1000000 | 100 | 100000000 |
| random_seed | Seed | Integer | 60 | 0 | 2147483647 |

### Required scenarios

1. Safe text approve.
2. Clearly prohibited text block.
3. Uncertain text human review.
4. Image OCR/multimodal.
5. Video frame/audio.
6. Report dedup/escalation.
7. Appeal/reversal.
8. Model/policy rollback.
9. Queue backlog.
10. Moderator outage.
11. Missing audit/evidence.
12. Fairness false-positive/negative.

### Acceptance checks

- Decision includes model/policy/evidence.
- Human hold has assignment/SLA.
- Appeal creates reversal/audit.
- Raw evidence is access-controlled.
- Reversal updates downstream state.
- Estimates are labeled.

---

## 16 — Design Challenge

Build a global social moderation platform for text/image/video/audio, policy/risk, human review, reports/appeals, audit, scale, fairness.

**Requirements**
- Pre/post moderation.
- Rules/ML/risk/policy.
- Human review.
- Reports/appeal/reversal.
- Queue/model/policy version.
- Audit/privacy/fairness.
- Observability/cost.

**Learner deliverables**
1. Architecture/data flow.
2. State machine.
3. Rules/ML/risk.
4. Human review.
5. Report/appeal.
6. Database/queue.
7. Model/policy governance.
8. Observability/cost/simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Pre vs post moderation? | Delay/publish vs review window |
| Q02 | Beginner | False positive vs negative? | Safe blocked vs harmful allowed |
| Q03 | Intermediate | Why multiple models? | Modalities/policies/coverage |
| Q04 | Intermediate | How does risk combine? | Evidence/confidence/severity/policy |
| Q05 | Intermediate | How are uncertain cases handled? | Human review/escalation |
| Q06 | Intermediate | How are appeals handled? | Reopen/review/reversal/audit |
| Q07 | Advanced | How is provenance stored? | Input/model/policy/evidence/action |
| Q08 | Advanced | How is drift detected? | Segment/calibration/report metrics |
| Q09 | Advanced | How are queues scaled? | Modality/oldest age priority |
| Q10 | Advanced | How is fairness measured? | Segment FPR/FNR/outcome |
| Q11 | Advanced | How are DMs moderated? | Authorization/legal/minimized evidence |
| Q12 | Advanced | How is media preprocessed? | OCR/frame/audio staged |
| Q13 | Advanced | How is evidence privacy protected? | Least privilege/encryption/redact |
| Q14 | Advanced | How are policies rolled back? | Version/config snapshot/replay |
| Q15 | Advanced | How is duplicate reporting deduped? | Case/report/source/time key |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Modalities, RPS, human |
| Architecture/data flow | 15 | Intake, preprocess, policy |
| ML/risk/policy | 20 | Rules, models, confidence |
| Human/reports/appeal | 15 | Queue, reversal, audit |
| Privacy/security | 15 | Evidence, least privilege |
| Reliability/scaling | 15 | Queue, retry, fallback |
| Cost/observability | 10 | GPU, backlog, metrics |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
