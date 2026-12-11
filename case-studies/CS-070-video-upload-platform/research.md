# CS-070 — Design Video Upload Platform

> **Content status:** Educational reference design. This case proposes upload and media-ingestion infrastructure used by video platforms and does not claim to describe the private architecture of YouTube, Instagram, TikTok, or another named provider.
>
> **Source alignment:** The catalogue identifies this as Case 70 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-070 |
| System name | Global video upload and ingestion platform |
| Real-world reference | YouTube, Instagram, TikTok, and other UGC video systems are illustrative |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 70 |
| Difficulty | Intermediate |
| Short description | A scalable ingestion platform providing resumable multipart upload, malware/format validation, content deduplication, metadata, transcoding orchestration, moderation, publish state, replay, and regional durability. |
| Primary users | Creators, mobile/web clients, moderation, operators, downstream catalog/CDN |
| Key concepts | Resumable upload, multipart, object storage, checksum, validation, deduplication, transcode, moderation, publish outbox, replay |
| Related component IDs | CMP-001 (Load Balancer); CMP-009 File Upload |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

- Upload clients include mobile, web, desktop, and scheduled content tools.
- Files are uploaded directly to private object storage using signed multipart sessions.
- Processing is asynchronous: validate, quarantine, transcode, package, thumbnail, caption, moderation, catalog publish.
- This case focuses on ingest correctness and processing reliability, while playback/CDN is an explicit downstream boundary.
- All scale and latency figures are illustrative.

---

## 01 — Story

A creator creates a new video draft and requests an upload session. API gateway authenticates the account and validates quota, title/metadata size, privacy, and allowed format hints. Upload service creates a stable upload ID and one or more signed multipart object URLs. The client uploads chunks over unreliable mobile networks and retries individual parts.

Object storage records multipart parts and accepts idempotent completion. Upload service verifies final size/checksum and atomically transitions the upload to `source_uploaded`. A durable event starts validation and processing.

Inspection workers verify container/codec/duration/resolution/audio, run malware/hash checks, generate media fingerprints, and detect duplicate source content. Transcode orchestration schedules a rendition ladder, subtitles, thumbnails, sprites, preview clips, and packaging jobs. Moderation and copyright/rights checks evaluate text, audio, and media in parallel.

Only eligible outputs enter the publish phase. Catalog service receives source/variant metadata and marks state `processing`, `held`, `published`, or `removed`. CDN/origin priming starts after publish. On failure, the system retries bounded work, checkpoints stages, sends malformed or repeated failures to a dead-letter/review queue, and does not publish unverified assets.

### Actors

1. **Creator/client:** Draft, metadata, chunk upload, retry, status, cancel/delete.
2. **API gateway/load balancer:** Auth, routing, quota, rate limiting.
3. **Upload service:** Session, multipart policy, lifecycle, status, idempotency.
4. **Object storage:** Durable source/chunk/variant storage.
5. **Validation worker:** Format/codec/size/checksum/malware.
6. **Transcode orchestrator:** DAG, stage leases, priorities, retries, checkpoints.
7. **Media workers:** Rendition/thumbnail/caption/sprite/packaging.
8. **Dedup/rights:** Source hash/fingerprint/duplicate/claims.
9. **Moderation:** Safety/age/text/audio/video review/quarantine.
10. **Catalog publish:** Metadata/outbox/downstream publish.
11. **Replay/operations:** Job replay, DLQ, audit, alerts.

### Core journey

1. Authenticate and create draft/upload ID.
2. Validate metadata/quota/allowed storage policy.
3. Create signed multipart session.
4. Upload chunks with retry and checksum.
5. Complete multipart and verify source.
6. Queue validation/dedup/moderation/transcode.
7. Checkpoint completed stages and detect duplicate assets.
8. Publish only approved, complete media to catalog.
9. Prime CDN/downstream indexes.
10. Notify creator and expose replay/recovery controls.

### Problem boundaries

This case covers upload protocol, source integrity, processing DAG, deduplication, moderation/rights, publish state, regional durability, and operational recovery. It does not cover live ingest or every playback/CDN product behavior.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Create/cancel/resume multipart upload | Must |
| FR-02 | Scoped signed upload URLs | Must |
| FR-03 | Metadata/draft/privacy/title validation | Must |
| FR-04 | Chunk checksums/final checksum/size validation | Must |
| FR-05 | Detect duplicate source by hash/fingerprint | Must |
| FR-06 | Validate codec/container/duration/resolution/audio | Must |
| FR-07 | Scan malware/untrusted media | Must |
| FR-08 | Transcode/thumbnail/caption/sprite/packaging | Must |
| FR-09 | Moderation/rights/copyright hold | Must |
| FR-10 | Catalog publish and downstream outbox | Must |
| FR-11 | Retry/replay/checkpoint/DLQ | Must |
| FR-12 | Status/webhook/push notifications | Must |
| FR-13 | Region/retention/lifecycle management | Must |
| FR-14 | Upload quota/rate/abuse controls | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Upload success | 99.95% resumable-control target |
| NFR-02 | Resume | Individual chunk recovery; no full restart |
| NFR-03 | Durability | Replicated source and completed variants |
| NFR-04 | Integrity | checksum and object/version consistency |
| NFR-05 | Processing | retries with bounded backoff and checkpoint |
| NFR-06 | Publish safety | no partial/unreviewed assets |
| NFR-07 | Scale | millions uploads/day; PiB ingestion |
| NFR-08 | Isolation | tenant/region/quota and abusive upload limits |
| NFR-09 | Security | signed URLs, encryption, least privilege |
| NFR-10 | Observability | session/part/job/queue/publish traces |

### Out of scope

Complete CDN delivery, proprietary transcoder details, live ingest, and exact named-provider scale.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| New uploads/day | 100 million |
| Average source size | 50 MiB |
| Peak concurrent uploads | 10 million |
| Upload chunk size | 8 MiB |
| Average upload RPS | 1 million |
| Peak upload RPS | 10 million |
| Processing jobs/upload | 10–30 |
| Variant factor | 3–8 |
| Regions | 20 |

### Back-of-envelope calculations

- Daily source volume = `100 million × 50 MiB ≈ 4.66 PiB/day`.
- Peak chunks = `10 million × upload_parts/s` require object-storage and ingest network capacity.
- 8 MiB chunks imply approximately `6.25 million average chunks` per 50 MiB source.
- 100 million uploads × 10–30 jobs = 1–3 billion queued media jobs/day.
- Peak processing needs priority queues, autoscaling workers, preemption, and throttles.
- Cross-region replication must be selective and versioned to control cost.

### Capacity implications

Object storage is the primary byte plane. Upload control plane stores sessions and leases. Job DAG broker partitions by region/type. Worker pools separate validation, heavy transcode, caption, moderation, and packaging. Catalog publish uses a durable outbox.

---

## 04 — Naive Architecture

Client uploads a single HTTP request to application servers. App server stores the file, transcodes synchronously, writes database metadata, and returns success.

**Problems**

- Request timeout and memory/bandwidth bottleneck.
- Full retry restarts transfer.
- No staged checkpoint or processing recovery.
- App server also proxies every media byte.
- Malware/format/policy errors block publication.
- Duplicate and aborted uploads consume storage.

### Naive architecture diagram

See `architecture.png`.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Mobile interruption | full re-upload | multipart/resume |
| Signed URL abuse | unauthorized write | scope/quota/expiry/IP/policy |
| Missing chunk | incomplete source | manifest/checksum/finalize |
| Wrong final size | corrupt media | upload record verification |
| Duplicate source | storage/compute waste | hash/fingerprint/dedup |
| Codec exploit | malware/service abuse | isolate/sandbox/scan |
| Transcoder crash | stuck processing | lease/retry/checkpoint |
| Partial publish | broken player/catalog | stage/outbox/atomic publish |
| Moderation delay | unsafe exposure | hold/quarantine |
| Queue hot spot | backlog | priority/partition/autoscale |
| Region failure | lost session/output | region replica/failover |
| Lifecycle leak | cost/storage | TTL/aborted upload cleanup |

---

## 06 — Architecture Evolution

### V1 — Direct proxy upload

Application server receives file and stores locally/object storage.

### V2 — Resumable multipart

Signed URLs, stable upload ID, chunks, checksum, session cleanup.

### V3 — Validation and dedup

Format/size/malware/hash/fingerprint and duplicate canonical source.

### V4 — DAG processing

Transcode/checkpoint/thumbnail/caption/packaging/rights/moderation jobs.

### V5 — Atomic publication

Catalog publish, CDN priming, outbox, webhook/status, creator notification.

### V6 — Regional and replayable operations

Regional object/queues/catalog replicas, replay/DLQ, retention, audit.

### Proposed architecture

1. Client creates upload session through API/load balancer.
2. Upload service issues signed chunk URLs and persists state.
3. Object storage receives chunks directly.
4. Completion verifies size/checksum and emits durable event.
5. Validation/dedup/moderation/transcode jobs execute independently.
6. Job ledger checkpoints stage/output and retries failures.
7. Catalog publish uses outbox after all required stages pass.
8. CDN/downstream indexes receive publish event.
9. Status and notification expose progress/failure/replay.

See `architecture-evolved.png`.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Upload/API control routing |
| CMP-009 | File Upload | Session/chunk/completion/TTL |
| TBD | Creator Client | Draft/metadata/resume/checksum/status |
| TBD | API Gateway | Auth/quota/rate/routing |
| TBD | Upload Control | Session/state/lease/idempotency |
| TBD | Object Storage | Source/part/variant storage |
| TBD | Validation Worker | Format/codec/checksum/malware |
| TBD | Dedup/Fingerprint | Hash/perceptual/media duplicate |
| TBD | Media DAG Orchestrator | Stages/leases/checkpoints/retry |
| TBD | Transcode Workers | Rendition/codec/audio/segment |
| TBD | Artifact Workers | Thumbnail/caption/sprite/packaging |
| TBD | Moderation/Rights | Safety/age/copyright/hold |
| TBD | Catalog Publish | Metadata/outbox/downstream state |
| TBD | Job Ledger/DLQ | Stage status/replay/dead letter |
| TBD | CDN Priming | Warm origin/edge after publish |

### Interactions

- Client → gateway/load balancer → upload session control.
- Client → object storage for data-plane chunks.
- Completion → validation/dedup queue.
- Orchestrator → transcode/artifact/moderation jobs.
- Job ledger → catalog publish/outbox/CDN/status.

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/uploads` | Create upload session/draft |
| GET | `/v1/uploads/{id}` | Resume/status/checkpoints |
| PUT | `/v1/uploads/{id}/parts/{n}` | Chunk with signed URL |
| POST | `/v1/uploads/{id}/complete` | Complete/verify multipart |
| DELETE | `/v1/uploads/{id}` | Abort/delete |
| POST | `/v1/uploads/{id}/cancel` | Stop processing |
| GET | `/v1/uploads/{id}/retry` | Eligible stage replay |
| POST | `/v1/uploads/{id}/publish` | Explicit publish after hold |

### Illustrative database schema

**upload_sessions**

| Field | Type | Purpose |
|---|---|---|
| upload_id | UUID/ULID | Stable ID |
| account_id | ID | Owner |
| draft_id | ID | Metadata |
| object_key | opaque | Source |
| state | enum | Created/parts/completed/processing/published/aborted |
| expected_size | integer | Final validation |
| checksum | hex/null | Integrity |
| region | ISO/region | Data residency |
| expires_at | timestamp | Cleanup |

**multipart_parts**

| Field | Type | Purpose |
|---|---|---|
| upload_id | ID | Session |
| part_number | integer | Order |
| object_etag | opaque | Storage ETag |
| size | integer | Part size |
| checksum | hex | Part integrity |
| received_at | timestamp | Completion |

**job_ledger**

| Field | Type | Purpose |
|---|---|---|
| upload_id | ID | Source |
| job_id | UUID | Stage job |
| stage | enum | Validate/dedup/transcode/moderate/package |
| state | enum | Queued/running/succeeded/failed/DLQ |
| worker_id | opaque | Lease |
| attempt | integer | Retry count |
| output_key | opaque/null | Artifact |
| checkpoint | JSON | Stage metadata |

**publish_records**

| Field | Type | Purpose |
|---|---|---|
| upload_id | ID | Source |
| catalog_id | ID/null | Published asset |
| policy_state | enum | Approved/held/rejected |
| published_at | timestamp/null | Publish time |
| outbox_id | UUID | Downstream event |

---

## 08 — Data Flow

### Resumable upload

1. Client requests upload session and metadata.
2. Upload control persists session and object key.
3. Storage issues signed multipart URLs.
4. Client sends chunks and records ETags/checksums.
5. Client asks to resume; control returns missing/complete parts.
6. Complete request validates part manifest/final checksum/size.
7. Source event enters processing.

### Validation and processing

1. Validation worker reads private source.
2. Format/container/codec/duration/size/malware checks run.
3. Fingerprint/dedup worker creates media hash.
4. Orchestrator creates stage DAG.
5. Media workers write variants to private artifact area.
6. Moderation/rights can run parallel and emit policy state.
7. Ledger records checkpoint after each stage.

### Publish

1. Required stages and policy complete.
2. Publish service builds catalog record and immutable artifact manifest.
3. Transaction/outbox atomically marks asset publishable.
4. Catalog/CDN/search consume publish event.
5. Status becomes published and creator is notified.

### Failure and replay

1. Worker lease expires or stage fails.
2. Orchestrator retries with bounded exponential backoff.
3. Permanent or repeated failure enters DLQ/review.
4. Operator fixes input or worker and replays stage.
5. Replay reuses completed checkpoints and artifacts.
6. Catalog remains unpublished until replay succeeds.

See `data-flow.md`.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Upload interrupt | missing chunk/session | resume signed multipart |
| Chunk mismatch | ETag/checksum | reject/reupload part |
| Final checksum fail | object mismatch | quarantine/fail source |
| Storage loss | checksum/replica | restore/abort |
| Validation crash | lease timeout | retry stage |
| Malware false result | review evidence | hold/quarantine/appeal |
| Transcoder failure | heartbeat/job lag | retry alternate/DLQ |
| Artifact missing | checkpoint/output check | rebuild stage |
| Moderation outage | queue/timeout | hold publishing/fail closed |
| Catalog publish fail | outbox/ack | transaction retry/outbox |
| CDN prime failure | cache/health | retry non-blocking |
| Region outage | region health | regional failover/replay |
| Duplicate race | fingerprint key | canonical source/artifact |
| Aborted upload leak | TTL/cleaner | lifecycle delete |

---

## 10 — Scaling

### Upload data plane

Signed multipart sessions move bytes from client directly to object storage. Control-plane servers remain nearly stateless. Chunk size balances mobile retransmit with object transaction count. Object lifecycle cleans aborted/expired parts.

### Processing plane

Queues partition by media type, region, priority, codec, and source duration. Worker pools separate cheap validation from expensive GPU/CPU transcode. Adaptive autoscaling uses queue age and worker utilization.

### DAG and retries

A job ledger stores stage state/checkpoints. Stage artifacts use immutable keys. Lease timeouts allow failover; idempotency prevents duplicate publish. DLQ isolates permanent failures for operators.

### Deduplication

Fast exact hash identifies identical source. Perceptual/fingerprint systems detect near duplicates. Canonical source can reuse safe artifacts only after rights and owner policy permit reuse.

### Regional scaling

Upload region follows client and residency. Source artifacts replicate selectively to required processing regions. Catalog publish events fan out regionally.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Direct object upload | removes app bandwidth | signed URL and storage policy |
| Large chunks | fewer requests | larger retransmits |
| Small chunks | resume granularity | request overhead |
| Exact dedup | safe reuse | misses altered content |
| Perceptual fingerprint | altered duplicate detection | false positive/compute |
| Fast transcoding | publish speed | cost/quality |
| Strict validation | safety | rejects unusual codec |
| Async publish | throughput | delayed availability |
| Strong publish transaction | consistency | catalog/outbox complexity |
| Regional replication | resilience | cost/data residency |

---

## 12 — Cost

### Cost drivers

- Object storage for chunks, source, variants, replicas.
- Upload bytes and cross-region transfer.
- Validation, malware, fingerprint, moderation.
- CPU/GPU transcode and packaging.
- Job queues, databases, ledger, replay.
- Catalog/index/CDN prime.
- Cleanup/retention and audit storage.

### Estimation worksheet

Let `U` = uploads/day, `S` = source MiB, `F` = variant factor, `R` = replicas, `P` = processing minutes.

- Daily source = `U × S`.
- Variant storage = `U × S × F × R`.
- Storage cost = source + variants × retention.
- Transcode cost = `U × P × worker/rate`.
- Transfer cost = ingest + replication + CDN prime.
- Job cost = stages × U × queue/worker/lease cost.

Use provider storage/egress/transcode pricing.

---

## 13 — Security

- Authenticate and authorize account/draft/upload ownership.
- Issue short-lived signed URLs scoped to bucket/key/part/type/size.
- Verify final size/checksum and reject unexpected object writes.
- Encrypt chunks/source/artifacts at rest and transfer with TLS.
- Run media in isolated workers to reduce codec/parser exploits.
- Quarantine malware/moderation/rights failures.
- Rate-limit session creation, chunk requests, finalization, and replay.
- Audit upload/metadata/delete/moderation/publish/replay actions.
- Prevent cross-account object/key guessing and signed URL leakage.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Upload | session, chunk success, resume, completion |
| Integrity | size/checksum/ETag mismatch |
| Storage | object, lifecycle, regional, egress |
| Validation | duration, format, malware, quarantine |
| DAG | stage queue, lease, retry, checkpoint |
| Transcode | duration, worker, failure, rendition |
| Moderation | hold, backlog, false/true enforcement |
| Publish | outbox, catalog, CDN, notification |
| Replay/DLQ | permanent failures/operator resolution |

Propagate upload/draft/account/job/artifact IDs. Redact source metadata and private captions. Alert on chunk failure, checksum mismatch, upload backlog, queue age, worker crash, moderation backlog, outbox lag, publish failure, and storage lifecycle leaks.

---

## 15 — Simulation

### Learning objective

Demonstrate resumable upload, integrity, validation/dedup, DAG processing, moderation, publication, replay, and region failure.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| uploads_per_day | Uploads/day | Slider | 100000000 | 1000 | 1000000000 |
| concurrent_uploads | Concurrent uploads | Slider | 10000000 | 100 | 100000000 |
| average_source_mib | Source MiB | Slider | 50 | 1 | 100000 |
| chunk_mib | Chunk MiB | Slider | 8 | 1 | 64 |
| processing_jobs_per_upload | Jobs/upload | Slider | 20 | 1 | 100 |
| duplicate_ratio | Duplicate ratio | Slider | 0.1 | 0 | 1 |
| moderation_hold_ratio | Moderation hold ratio | Slider | 0.01 | 0 | 1 |
| transcode_failure_probability | Transcode failure | Slider | 0.001 | 0 | 1 |

### Required scenarios

1. Create/resume/complete multipart upload.
2. Reupload missing/corrupt chunk.
3. Reject wrong size/checksum.
4. Detect exact and perceptual duplicate.
5. Validate corrupted/unsupported media.
6. Fail transcode at stage and replay.
7. Publish complete approved output.
8. Hold/reject moderation rights.
9. CDN prime/catalog publish failure.
10. Aborted upload lifecycle cleanup.
11. Region failure/replay.
12. Queue hot spot/throttle.

### Acceptance checks

- Full source not re-uploaded after chunk interruption.
- No publish before required stages/rights pass.
- Duplicate race produces one canonical source.
- Replay reuses completed immutable artifacts.
- Signed URL cannot be used after expiry/account change.
- Values are labeled estimates.

See `simulation-spec.md`.

---

## 16 — Design Challenge

Design a video upload platform for 100 million uploads/day, 10 million concurrent uploads, 4.66 PiB/day source volume, and 20 media jobs per upload.

**Learner deliverables**

1. Requirements/capacity.
2. Multipart/resume protocol.
3. Integrity/dedup validation.
4. Processing DAG/checkpoint/retry.
5. Moderation/rights/publish.
6. Region/lifecycle/security.
7. Failure/replay/DLQ.
8. Cost/observability.
9. Catalog/outbox/downstream.
10. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Why use multipart upload? | Resume, integrity, mobile reliability |
| Q02 | Beginner | Why direct-to-object storage? | Remove app-server byte proxy |
| Q03 | Intermediate | How do you resume? | Persist parts/checksums and signed part URLs |
| Q04 | Intermediate | How is final integrity verified? | Size/ETag/checksum/final composition |
| Q05 | Intermediate | How is duplicate detected? | Exact hash plus optional fingerprint |
| Q06 | Intermediate | How are processing retries safe? | Immutable artifacts, leases, idempotency |
| Q07 | Advanced | How is partial publish prevented? | Required stages, atomic catalog/outbox |
| Q08 | Advanced | How are codecs isolated? | Quarantine/sandbox/scanner and worker limits |
| Q09 | Advanced | How does replay avoid rework? | Job ledger/checkpoints/artifact reuse |
| Q10 | Advanced | How is moderation coupled? | Async policy state with hold/fail closed |
| Q11 | Advanced | How does queue scale? | Partition/priority/autoscale/separate pools |
| Q12 | Advanced | How are aborted uploads cleaned? | TTL/lifecycle/part manifest |
| Q13 | Advanced | How are signed URLs scoped? | Account/key/action/type/size/expiry |
| Q14 | Advanced | How is regional failure handled? | Region replica, replay, residency |
| Q15 | Advanced | Which consistency differs? | Upload ledger strong; catalog/DLQ/analytics eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Upload/throughput/storage/jobs |
| Architecture/data flow | 15 | Control/data/processing/publish |
| Multipart integrity | 20 | Resume/checksum/ETag/finalize |
| Processing/reliability | 20 | DAG/checkpoint/retry/replay/DLQ |
| Safety/security | 15 | Signed URLs/scan/moderation/rights |
| Catalog/regional/cost | 10 | Outbox/replicas/lifecycle/pricing |
| Observability | 10 | Metrics/traces/alerts |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
