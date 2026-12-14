# CS-079 — Design Digital Asset Management System

> **Content status:** Educational reference design. This case proposes a Digital Asset Management platform and does not claim to describe the private infrastructure of Bynder, Adobe, Cloudinary, Brandfolder, or another named provider.
>
> **Source alignment:** The catalogue identifies this as Case 79 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-079 |
| System name | Enterprise digital asset management platform |
| Real-world reference | Bynder, Adobe Experience Manager Assets, Cloudinary, Brandfolder are illustrative comparisons |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 79 |
| Difficulty | Intermediate |
| Short description | A multi-tenant DAM platform for large-file upload, object storage, metadata, search, transformation, versioning, rights/approval, collections, sharing, provenance, audit, CDN distribution, and lifecycle. |
| Primary users | Creators, designers, marketers, reviewers, administrators, external partners |
| Key concepts | Asset identity, object storage, metadata, search, derivatives, version, approval, rights, tenant isolation, CDN, provenance |
| Related component IDs | CMP-001 (Load Balancer); CMP-008 CDN |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Assets include image, video, audio, PDF, Office/design files, packages, and marketing derivatives.
- Object storage is authoritative for bytes; metadata/indexes are authoritative for discovery and policy.
- Asset, version, collection, rendition, and share are separate stable entities.
- Multi-tenant isolation applies to storage keys, metadata, search, audit, transformation, and delivery.
- All values are illustrative.

---

## 01 — Story

A designer uploads a campaign package containing source, images, video, fonts, and a PDF brief. The DAM creates an asset/upload record, issues scoped resumable object URLs, and stores chunks in tenant-isolated object storage. The client completes the upload and the platform verifies size/checksum.

Ingest workers detect type, scan malware, extract dimensions/audio/video metadata, generate previews, OCR/text, thumbnails, and a derivative manifest. Metadata services merge declared fields, extracted metadata, taxonomy, tags, collection, usage rights, owner, and provenance. Search indexes only authorized tenant assets.

Reviewers approve or reject a version. A version becomes current only after policy checks pass. Transform endpoints produce tenant-authorized derivative URLs/objects; public/partner sharing is short-lived or limited by role, expiry, watermark, download, and usage rights.

Marketers search, filter, compare, reuse, download, and distribute assets through CDN or campaign links. Expired/removed assets stop search and delivery under tenant policy. Audit and lifecycle jobs track every upload, edit, approval, share, download, transform, delete, restore, and purge.

### Actors

1. **Uploader/creator:** Draft/upload/metadata/submit.
2. **Reviewer/admin:** Approve/reject/rights/version/permissions.
3. **Marketing/client:** Search/collection/share/download.
4. **External partner:** Scoped preview/download/link.
5. **Upload service:** Session/chunk/checksum/lifecycle.
6. **Ingest pipeline:** Scan/probe/extract/transcode/preview.
7. **Metadata/catalog:** Asset, version, taxonomy, rights.
8. **Search/index:** Text/filter/facet/similarity.
9. **Transform/CDN:** Derivatives, watermark, delivery.
10. **Policy/audit:** Tenant, role, share, approval, provenance.
11. **Lifecycle:** Archive/delete/restore/purge/retention.

### Core journey

1. Tenant/user authenticates and creates asset draft.
2. Upload service creates resumable scoped object session.
3. Object storage receives source bytes/checksum.
4. Ingest validates and extracts metadata/previews/derivatives.
5. Asset metadata/search/rights/policy index.
6. Review/approval creates current or archived version.
7. Authorized search/download/share/transform.
8. CDN serves permitted derivative.
9. Usage/share/download/provenance emits audit events.
10. Lifecycle archive/delete/restore/purge.

### Problem boundaries

This case covers DAM tenant isolation, large uploads, metadata/search, derivatives, version/approval/rights, sharing, provenance/audit, CDN delivery, lifecycle, and operations. It does not cover general CMS or a full creative editor.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Multi-tenant organization/users/groups/roles | Must |
| FR-02 | Resumable image/video/audio/document upload | Must |
| FR-03 | Asset/collection/folder/tag/taxonomy metadata | Must |
| FR-04 | Version/checksum/provenance/replace/restore | Must |
| FR-05 | Full-text/facet/filter/similarity search | Must |
| FR-06 | Preview/thumbnail/transcode/image transform | Must |
| FR-07 | Approval/workflow/comments/rejection | Must |
| FR-08 | Rights/license/expiry/usage restrictions | Must |
| FR-09 | Public/private partner share/expiry/watermark | Must |
| FR-10 | Download/derivative/CDN distribution | Must |
| FR-11 | Archive/delete/restore/purge retention | Must |
| FR-12 | Audit/usage/report/compliance/export | Must |
| FR-13 | Malware/format validation and quarantine | Must |
| FR-14 | Bulk import/edit/move/metadata/collections | Should |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Upload | 99.95% resumable control target |
| NFR-02 | Search | p95 below 300 ms warm |
| NFR-03 | Availability | 99.95% control; 99.99% delivery |
| NFR-04 | Durability | tenant source/approved versions |
| NFR-05 | Tenant isolation | storage/index/cache/search/transform |
| NFR-06 | Integrity | checksum/version/provenance |
| NFR-07 | Scale | millions assets/PiB storage |
| NFR-08 | Security | signed URL/RBAC/ABAC/watermark/audit |
| NFR-09 | Lifecycle | retention/legal hold/delete/purge |
| NFR-10 | Observability | upload/ingest/search/delivery/audit |

### Out of scope

Complete creative editing, named-provider proprietary infrastructure, social CMS, and PIM implementation.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Tenants | 100,000 |
| Registered users | 10 million |
| Assets/tenant | 1 million average |
| New assets/day | 10 million |
| Average source size | 20 MiB |
| Derivatives/asset | 5–20 |
| Search RPS | 500,000 |
| Download/transform RPS | 1 million |
| Storage | Exabytes |

### Back-of-envelope calculations

- 10 million assets/day ×20 MiB ≈186 TiB/day source bytes.
- 5–20 derivatives can multiply storage/compute 5–20×.
- 1 million download/transform RPS requires CDN/dedup/cache and async transform.
- 100 million? assets across tenants requires search shard and tenant partition.
- Audit and lifecycle events are append-heavy and retention bounded.

### Capacity implications

Object storage partitioned by tenant/asset. Search shard by tenant or tenant hash. Derivative cache/CDN avoids repeated transforms. Upload control is stateless. Ingest workers partition by type and priority.

---

## 04 — Naive Architecture

App server receives each file and stores in local/shared storage. Database stores metadata. Search reads database.

**Problems**

- App server proxies bytes.
- Shared file naming leaks tenants.
- Search table scan.
- No version/rights/approval.
- No transform/preview/CDN.
- Delete/audit/lifecycle is inconsistent.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| App upload proxy | bandwidth | direct signed multipart |
| Tenant key collision | isolation breach | tenant prefix/KMS |
| Duplicate source | storage/compute | hash/dedup |
| Search stale | missing asset | outbox/index |
| Version race | wrong current | immutable version/current pointer |
| Expired rights | unauthorized use | final policy gate/purge |
| Transform flood | compute/CDN | cache/demand transform/quota |
| Preview fail | unusable asset | worker retry/DLQ |
| Partner link leak | exfiltration | short signed/watermark |
| Delete wrong tenant | data loss | tenant scope/soft delete |
| Legal hold conflict | retention breach | hold gate/purge |
| Malware file | compromise | sandbox/quarantine |

---

## 06 — Architecture Evolution

### V1 — Upload/database/storage

App receives file and writes metadata.

### V2 — Resumable multipart and object storage

Direct upload, tenant isolation, checksum.

### V3 — Ingest/preview/search

Type detection, metadata extraction, derivative pipeline, index.

### V4 — Version/workflow/rights

Immutable versions, approval, license expiry, collections.

### V5 — Share/transform/CDN

Partner links, signed delivery, cached derivatives.

### V6 — Lifecycle/audit/compliance

Retention, legal hold, restore/purge, evidence and operations.

### Proposed architecture

1. Tenant/user creates upload session.
2. Object storage receives signed tenant-scoped source.
3. Ingest validates/scans/extracts/previews.
4. Metadata/index stores tenant-owned asset.
5. Version/workflow rights create approval/current state.
6. Search returns only authorized results.
7. Transform/CDN creates/caches derivatives.
8. Share/delivery verifies policy.
9. Audit/provenance records every action.
10. Lifecycle archive/restore/purge.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | API/upload/control routing |
| CMP-008 | CDN | Derivative/public/partner delivery |
| TBD | Tenant/Identity | Tenant/org/user/group/role |
| TBD | Upload Control | Session/chunk/checksum/lifecycle |
| TBD | Object Storage | Tenant source/original/derivative |
| TBD | Ingest Workers | Scan/probe/extract/preview |
| TBD | Metadata/Catalog | Asset/version/collection/taxonomy |
| TBD | Search/Index | Text/facet/tag/similarity |
| TBD | Workflow | Review/comment/approval/version |
| TBD | Rights/Policy | License/expiry/usage/download |
| TBD | Transform | Image/video/audio/document derivatives |
| TBD | Share Service | Partner link/token/watermark |
| TBD | Audit/Provenance | Action/lineage/export |
| TBD | Lifecycle | Archive/retention/hold/purge |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/tenants/{id}/assets/uploads` | Create asset upload |
| PUT | `/v1/assets/uploads/{id}/parts/{n}` | Upload chunk |
| POST | `/v1/assets/uploads/{id}/complete` | Finalize |
| GET | `/v1/assets/{id}` | Asset metadata |
| POST | `/v1/assets/{id}/versions` | Create version |
| GET | `/v1/assets/search?q=&facet=` | Authorized search |
| POST | `/v1/assets/{id}/review` | Approve/reject |
| POST | `/v1/assets/{id}/shares` | Create partner share |
| GET | `/v1/assets/{id}/derivatives/{preset}` | Transform/download |
| POST | `/v1/assets/{id}/delete` | Soft delete |
| POST | `/v1/assets/{id}/restore` | Restore |
| POST | `/v1/admin/purge` | Retention/purge |

### Illustrative data model

**assets**

| Field | Type | Purpose |
|---|---|---|
| tenant_id | ID | Isolation |
| asset_id | UUID/ULID | Stable asset |
| title/type/status | fields | Catalog |
| owner/collection | IDs | Ownership/group |
| current_version_id | ID | Current |
| deleted/archived | fields | Lifecycle |
| rights state | enum | Usage |

**asset_versions**

| Field | Type | Purpose |
|---|---|---|
| tenant_id | ID | Isolation |
| version_id | UUID | Immutable version |
| asset_id | ID | Parent |
| object_key/checksum | fields | Source |
| size/mime/duration | fields | Format |
| metadata/extracted | JSON | Search |
| approval_state | enum | Review |

**shares**

| Field | Type | Purpose |
|---|---|---|
| share_id | UUID | Share |
| tenant/asset/version | IDs | Scope |
| principal/role | IDs/enum | Recipient |
| expires_at | timestamp | Expiry |
| download/watermark | booleans | Policy |
| audit/signed_url | fields | Delivery |

**audit_events**

| Field | Type | Purpose |
|---|---|---|
| event_id | UUID | Audit |
| tenant/user/asset | IDs | Actor/object |
| action | enum | Upload/edit/share/delete |
| version/share derivative | IDs | Provenance |
| timestamp/ip/reason | fields | Evidence |

---

## 08 — Data Flow

### Upload and ingest

1. Client creates tenant asset/upload session.
2. Upload control verifies tenant/quota/format/metadata.
3. Object storage receives signed multipart chunks.
4. Completion verifies checksum/size.
5. Ingest scans/probes/extracts.
6. Preview/thumbnail/derivative jobs run.
7. Metadata/index receives authorized tenant record.

### Version and approval

1. New version creates immutable object/version ID.
2. Workflow assigns review/approval.
3. Reviewers comment, approve, reject, or return.
4. Approved version becomes current via version pointer.
5. Previous version remains archived/traceable.

### Search and delivery

1. Search request includes tenant/role/filter.
2. Query/rbac/abac scope occurs before/at index.
3. Search returns authorized asset/collection.
4. Preview/derivative requests verify rights.
5. CDN serves cached transformed object.

### Share and provenance

1. Authorized user creates share/presence.
2. Share service binds asset/version/role/expiry.
3. Recipient receives signed/partner URL.
4. Every view/download/transform emits audit.
5. Expiry/revoke invalidates new delivery.

### Lifecycle

1. Delete creates soft-delete/tombstone.
2. Legal hold blocks purge.
3. Retention/archive moves objects lifecycle tier.
4. Purge deletes object/index/derivative under policy.
5. Restore creates current/archived state without overwrite.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Upload interrupt | missing chunk/checksum | resume multipart |
| Tenant key collision | key/policy | tenant prefix/KMS |
| Malware detection | scan fail | quarantine |
| Ingest crash | lease/queue | retry/DLQ |
| Derivative fail | artifact check | retry/rebuild |
| Search stale | index lag | catalog fallback/reindex |
| Version race | pointer mismatch | CAS/current version |
| Rights stale | license mismatch | deny/recheck/purge |
| Share revoked | token state | invalidate/short TTL |
| CDN origin loss | 5xx/latency | alternate origin/cache |
| Purge incorrect tenant | scope/audit | soft-delete/hold/stop |
| Legal hold conflict | hold state | deny purge |

---

## 10 — Scaling

### Storage and upload

Object keys include tenant/asset/version. Multipart direct upload removes app proxy. Lifecycle tiers move old/source/derivatives.

### Metadata and search

Search shards partition tenants or tenant ranges. Tenant and role filters are enforced at search and retrieval. Metadata database partitions by tenant/asset.

### Derivatives

Cache by tenant/asset/version/preset/watermark. CDN/cache prewarm popular assets. Heavy transform uses demand queue and per-tenant quotas.

### Audit and lifecycle

Audit append partitions by tenant/time and retention. Lifecycle jobs partition source/tenant and check legal hold before purge.

### Multi-region

Tenant residency drives storage/index/transform region. Cross-region replication follows residency/tenant policy.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Direct upload | scale/resume | signed URL policy |
| Immutable versions | provenance | storage/metadata |
| Soft delete | restore | storage/hold cost |
| Indexed search | discovery | lag/tenant filter |
| Demand transform | cost | cold latency |
| Pretransform | low latency | storage explosion |
| Public share | collaboration | revoke/expiry risk |
| Strong rights | compliance | deny/latency |
| Shared search | cost | tenant isolation complexity |
| Isolated tenant index | security | scale/ops cost |

---

## 12 — Cost

### Cost drivers

- Source/derivative/object storage and replicas.
- CDN egress and transform.
- Upload bytes/cross-region transfer.
- Ingest/preview/OCR/video/audio.
- Search index and metadata.
- Audit/lifecycle/legal hold.
- Malware/rights/admin.

### Estimation worksheet

Let `A` = assets/day, `S` = source MiB, `D` = derivative factor, `R` = replicas, `Q` = search/transform RPS.

- Source storage/day ≈ `A × S × R`.
- Derivative storage/day ≈ `A × S × D × R`.
- CDN egress = downloads × delivered bytes × miss/cache.
- Ingest cost = asset × type/job cost.
- Audit cost = events × retention.

Use provider storage/search/CDN/transform pricing.

---

## 13 — Security

- Tenant-scoped identities, storage, search, cache, and audit.
- RBAC/ABAC role/asset/collection/version/field permissions.
- Signed upload/share/derivative URLs with expiry and scope.
- Malware scan and sandbox parsers.
- Encrypt source/derivative/metadata and use tenant keys.
- Enforce rights/license/expiry/watermark/download.
- Legal hold prevents purge.
- Audit access/edit/share/download/delete/approval/admin.
- Prevent cross-tenant object/search/cache poisoning.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Upload | session/part/resume/checksum |
| Ingest | queue/format/scan/preview/lag |
| Search | RPS/latency/index lag/zero result |
| Workflow | review/approval/rejection/age |
| Derivative | transform/cache/latency/error |
| Share | create/view/download/revoke/expiry |
| Audit | event rate/loss/tenant/retention |
| Lifecycle | archive/hold/delete/purge |

Trace tenant/asset/version/upload/share/transform IDs. Redact PII and signed URLs. Alert on checksum mismatch, ingest backlog, malware/quarantine, search tenant leak, rights expiry, share revoke lag, CDN miss, purge hold conflict, audit loss.

---

## 15 — Simulation

### Learning objective

Demonstrate large-file upload, ingest/preview, metadata/search, version/workflow/rights, sharing/CDN, tenant isolation, audit, and lifecycle.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| tenants | Tenants | Slider | 100000 | 1 | 1000000 |
| assets_per_tenant | Assets/tenant | Slider | 1000000 | 10 | 100000000 |
| assets_per_day | Assets/day | Slider | 10000000 | 100 | 1000000000 |
| average_source_mib | Source MiB | Slider | 20 | 1 | 100000 |
| derivative_factor | Derivatives/asset | Slider | 10 | 1 | 100 |
| search_rps | Search RPS | Slider | 500000 | 1 | 50000000 |
| delivery_rps | Delivery/transform RPS | Slider | 1000000 | 1 | 50000000 |
| region_count | Regions | Slider | 20 | 1 | 100 |

### Required scenarios

1. Resumable tenant upload.
2. Chunk checksum mismatch.
3. Malware/quarantine.
4. Metadata/extract/preview.
5. Version approval/race.
6. Tenant/role search.
7. Rights expiry/denial.
8. Partner share/revoke/watermark.
9. CDN cache/transform miss.
10. Cross-tenant access test.
11. Archive/restore/legal hold.
12. Purge index/object/derivative.

### Acceptance checks

- Object key/search/cache are tenant scoped.
- Version pointer/approval is atomic.
- Expired rights cannot share/download.
- Partner revoke takes effect.
- Legal hold blocks purge.
- Search excludes deleted/quarantined.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design DAM for 100,000 tenants, 1 million assets/tenant, 10 million assets/day, 20 MiB source, 10 derivatives, 500,000 search RPS, and 1 million delivery/transform RPS.

**Learner deliverables**

1. Requirements/capacity.
2. Tenant/storage/upload.
3. Metadata/index/search.
4. Ingest/derivative.
5. Version/workflow/rights.
6. Share/CDN.
7. Audit/provenance.
8. Lifecycle/compliance.
9. Security/failover/cost.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Asset vs version? | Stable asset with immutable versions |
| Q02 | Beginner | Why direct upload? | Remove app proxy and support resume |
| Q03 | Intermediate | How is tenant isolation enforced? | Keys, db/index/cache/query/policy |
| Q04 | Intermediate | How are derivatives generated? | Profile pipeline/cache/CDN |
| Q05 | Intermediate | How is search freshness maintained? | Metadata/outbox/index pipeline |
| Q06 | Intermediate | How are approvals made atomic? | Version state/CAS/current pointer |
| Q07 | Advanced | How are rights enforced? | Asset/version/recipient/action/expiry |
| Q08 | Advanced | How are shares revoked? | Short TTL/token/version/policy edge |
| Q09 | Advanced | How is provenance preserved? | Actor/action/source/version/lineage |
| Q10 | Advanced | How is duplicate source managed? | Tenant hash and canonical object |
| Q11 | Advanced | How is legal hold handled? | Hold state gates lifecycle purge |
| Q12 | Advanced | How is a tenant deleted? | Policy job objects/index/cache/derivative |
| Q13 | Advanced | How is malware isolated? | Sandbox/scan/quarantine/no publish |
| Q14 | Advanced | How is CDN stale prevented? | Versioned key/purge/rights edge |
| Q15 | Advanced | Which consistency differs? | Rights/current strong; search/audit eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Tenants/assets/upload/storage |
| Architecture/data flow | 15 | Upload/ingest/search/delivery |
| Tenant/security/rights | 20 | Isolation/RBAC/share/provenance |
| Version/workflow/lifecycle | 20 | CAS/approval/hold/purge |
| Derivative/search/CDN | 20 | Preview/transcode/index/cache |
| Audit/cost/observability | 15 | Event/retention/metrics |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
