# CS-011 — Design a Static Website Hosting Platform

> **Content status:** Educational reference design. This case proposes a scalable static hosting platform and does not claim to describe Netlify, Vercel, GitHub Pages, or another named provider's private implementation. Workload, latency, and cost figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 11 in Category A: Web & Internet Systems. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-011 |
| System name | Static Website Hosting Platform |
| Real-world reference | Netlify, Vercel, GitHub Pages, Cloudflare Pages are product examples, not asserted architectures |
| Category | Web & Internet Systems |
| Category number | A |
| Case number | 11 |
| Difficulty | Beginner to Intermediate |
| Short description | A deployment and global delivery platform that builds static source into immutable artifacts, publishes preview/production versions atomically, manages domains/TLS, caches assets at the edge, and serves millions of requests. |
| Primary users | Developers, teams, project owners, operators, website visitors |
| Key concepts | Git integration, isolated builds, immutable deployments, CDN, custom domains, TLS, cache invalidation, redirects, preview/production |
| Related component IDs | CMP-001 (Load Balancer), CMP-? CDN, DNS, and object storage components TBD |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-09 |

### Scope and assumptions

- Supports Git and CLI/developer API deployments.
- Build output is immutable static files: HTML, CSS, JavaScript, fonts, images, and other permitted assets.
- Builds execute in isolated containers/VMs with quotas and network controls.
- Deployment publication is atomic at routing/CDN configuration level.
- Preview and production deployments use distinct immutable deployment IDs.
- Object storage is the durable artifact store; CDN caches serving artifacts.
- All workload and SLO figures are teaching assumptions.

---

## 01 — Story

A developer pushes a commit to a project repository. The hosting platform receives a webhook, validates the repository/project, creates a deployment record, and queues an isolated build.

The build container checks out source, installs dependencies in a sandbox, runs the configured build command, verifies the output directory, packages the artifacts, and uploads them to immutable object-storage keys. Only after validation succeeds does the deployment orchestrator atomically update the project/branch routing record.

The CDN receives the publish event and may proactively fill or lazily cache assets. Visitors request the project subdomain or custom domain, DNS routes to the CDN edge, and edge cache returns files or fetches them from immutable origin storage.

### Actors

1. **Developer:** Creates project, configures build/domain, pushes code or CLI deploy.
2. **Git provider:** Sends commit/PR webhook events.
3. **API/dashboard/CLI:** Calls control-plane APIs and reports deployment status.
4. **Deployment orchestrator:** Validates, queues, tracks, retries, promotes, and rolls back deployments.
5. **Build workers:** Execute source builds in isolated resource-bound environments.
6. **Artifact storage:** Stores immutable deployment files and manifests.
7. **Domain/certificate service:** Verifies domains and issues/renews TLS certificates.
8. **CDN/edge:** Caches and serves static assets globally.
9. **Analytics service:** Records traffic, errors, bandwidth, and availability.
10. **Operators:** Monitor build capacity, security, cost, and publish health.

### Core user journey

1. Developer creates project and connects Git provider.
2. Platform configures build command, framework preset, output directory, environment variables, and domain.
3. Commit webhook or manual/CLI request creates deployment.
4. Orchestrator writes `QUEUED` metadata and publishes a durable build job.
5. Worker checks out source, performs build, validates output, and writes artifacts.
6. Worker writes immutable manifest/checksums and registers artifact record.
7. Orchestrator atomically promotes preview or production route.
8. CDN invalidates or publishes route/config without replacing old immutable artifacts.
9. DNS/certificate state permits secure custom-domain access.
10. Visitors receive edge-cached static files and 404/error/redirect rules.
11. Rollback changes a routing pointer to an older immutable deployment.

### Problem boundaries

The case covers project/control plane, build isolation, artifact storage, deployment routing, custom domains/TLS, edge caching, rollback, analytics, and capacity. It does not implement a general serverless runtime, database hosting, build framework itself, or CDN private architecture.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Register/authenticate users and manage projects/team permissions | Must |
| FR-02 | Connect Git providers and receive commit/PR webhooks | Must |
| FR-03 | Upload prebuilt files or trigger Git builds | Must |
| FR-04 | Configure build command, output directory, framework, environment variables | Must |
| FR-05 | Execute isolated build jobs and expose logs/status | Must |
| FR-06 | Store immutable deployment artifacts and manifests | Must |
| FR-07 | Atomically promote preview/production deployments | Must |
| FR-08 | Roll back to a previous deployment | Must |
| FR-09 | Generate subdomains and manage custom domains | Must |
| FR-10 | Issue/renew TLS certificates and route HTTPS | Must |
| FR-11 | Support redirects, rewrites, headers, 404/error pages | Must |
| FR-12 | Configure caching/compression and edge invalidation | Must |
| FR-13 | Display deployment analytics, logs, bandwidth, and failures | Should |
| FR-14 | Apply retention and delete old deployments/artifacts safely | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Deployment availability | 99.95% control-plane monthly; publish atomicity is stronger than build availability |
| NFR-02 | Website availability | CDN-dependent target of 99.99% for served static content |
| NFR-03 | Low latency | Illustrative p95 edge TTFB < 100 ms for warm cache |
| NFR-04 | Global delivery | CDN PoPs and regional origin fallback |
| NFR-05 | Artifact durability | Object-store/replication policy per provider |
| NFR-06 | Deployment consistency | No partial file set at an immutable deployment route |
| NFR-07 | Build isolation | No cross-project filesystem/secret/network trust |
| NFR-08 | Security | Private source, secrets, scoped credentials, TLS, tenant isolation |
| NFR-09 | Cost efficiency | Immutable cache-friendly artifacts and retention |
| NFR-10 | Scalability | Independent control, build, artifact, DNS/TLS, and edge data planes |

### Out of scope

Application/server-side runtime, dynamic database hosting, framework internals, CDN private architecture, and exact provider quotas.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 10 million |
| Active developers | 1 million |
| Hosted projects | 20 million |
| Deployments/day | 5 million |
| Average files/deployment | 1,000 |
| Average deployment size | 250 MiB |
| Daily website requests | 50 billion |
| Average static asset | 100 KiB |
| Custom domains | 50 million |
| Concurrent build jobs | 50,000 |
| Build queue jobs/second | 58 average |

Calculations:

- 5 million deployments/day × 250 MiB ≈ 1.14 PiB/day of new immutable artifact bytes before replicas/deduplication/retention.
- 50 billion requests/day ÷ 86,400 ≈ 578,704 requests/second average.
- 100 KiB × 50 billion/day is about 46.6 TiB/day, or roughly 4.3 Gbit/s average payload before protocol/CDN effects.
- 5 million deployments/day ÷ 86,400 ≈ 58 deployments/second average.
- At 10× peak, approximately 580 deployments/second, 5.78 million website requests/second, and 43 Gbit/s average asset payload.
- 50 million custom domains require bulk certificate/domain state and efficient edge routing configuration.

Scale control-plane APIs separately from builds and CDN traffic. Build jobs need CPU/memory/network isolation; website requests need cache and edge capacity.

### Sizing questions

- Framework/build size distribution.
- Deployment retention and deduplication.
- Build concurrency and queue priority.
- Cache hit ratio and asset churn.
- Custom-domain/SAN/TLS count.
- Origin/edge egress and region density.

---

## 04 — Naive Architecture

### Simplest viable design

A project uploads static files to one server. The server stores files in a shared folder and serves them directly after publication.

**Components**
- Web/dashboard
- Application server
- Shared local/object filesystem
- Domain/DNS

**Flow**
1. Developer uploads files.
2. Server overwrites project output directory.
3. Requests are served from that directory.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

This design is easy to explain but couples builds/content, overwrites deployed versions, lacks isolation, durability, CDN, custom-domain scale, and atomic rollback.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Overwriting production files | Partial/uncertain deployment | Immutable deployment directory and route pointer |
| Build on app host | CPU/network compromise | Isolated build workers |
| Cross-project secret leak | Tenant compromise | Per-job credential isolation |
| Non-deterministic build | Preview/prod mismatch | Lock dependencies and environment |
| Shared mutable artifact | Rollback/delete corruption | Object keys immutable and manifest check |
| Custom-domain collision | Routing/security | Unique ownership/verification |
| DNS/TLS lag | Activation delay | Domain state, ACME automation, propagation |
| CDN stale cache | Old content stays visible | Immutable hash URLs and bounded purge |
| Cache stampede | Origin overload | Request coalescing/shields |
| 404 routing | SPA/redirect failure | Rules engine and fallback policy |
| Build queue overflow | Slow deployments | Priority, autoscaling, backpressure |
| Malicious build | Network/filesystem abuse | Restricted sandbox and egress |
| Artifact growth | Storage/cost | Retention/dedup/lifecycle |
| Partial publish | Mixed deployment files | Atomic route/config publication |
| Origin outage | CDN miss failure | Multi-region origin/CDN failover |

---

## 06 — Architecture Evolution

### V1 — Direct file upload

Developer uploads static files to one server and receives a subdomain. It is simple but lacks isolation and global delivery.

### V2 — Isolated build queue

Git/CLI job queues isolated build containers. Build output is uploaded to artifact storage.

### V3 — Immutable deployment artifacts

Each deployment receives a deployment ID and immutable object prefix. A manifest lists files, sizes, hashes, headers, redirects, and rewrites.

### V4 — Atomic publish routing

Production/preview routes point to one immutable deployment. Rollback changes the pointer without copying files.

### V5 — CDN/domain/TLS

Edge cache serves immutable files and custom domains. Domain service verifies ownership and ACME service issues/renews certificates.

### V6 — Multi-region/reliability/analytics

Control plane, build, artifact, DNS/TLS, and edge delivery scale independently with replication and recovery.

### Proposed evolved architecture

1. Developer/dashboard/CLI/ Git sends control request.
2. API/auth/project service creates deployment record.
3. Orchestrator writes durable job and queue event.
4. Build worker checkout source and executes configured build in isolated sandbox.
5. Worker validates output and uploads artifact files/manifests with content hashes.
6. Orchestrator verifies artifact manifest/checksums.
7. Publish service atomically updates preview/production route and headers/rules.
8. CDN receives route/config and caches immutable objects.
9. Visitor DNS resolves custom/subdomain to CDN edge.
10. Edge validates host/domain, executes routing/redirect/404 policy, and serves file.

### Deployment layout

```text
deployments/{deployment_id}/manifest.json
deployments/{deployment_id}/files/{hash}/{name-or-path}
routes/project/{project_id}/production
routes/project/{project_id}/preview/{preview_id}
domains/{hostname}/project-id/deployment-id
```

The route table, not a mutable file directory, determines which immutable deployment a hostname serves.

### Manifest example

```json
{
  "deployment_id": "dep_01J...",
  "project_id": "prj_01J...",
  "file_count": 1200,
  "files": [
    {"path":"/index.html","size":12042,"sha256":"base64orhex","content_type":"text/html","cache_control":"no-cache"},
    {"path":"/assets/app.abc123.js","size":480000,"sha256":"...","content_type":"application/javascript","cache_control":"public,max-age=31536000,immutable"}
  ],
  "redirects": [],
  "rewrites": {"spa":true,"fallback":"/index.html"},
  "headers": {}
}
```

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes API/control-plane/edge administration traffic |
| TBD | Developer API/CLI/Dashboard | Project/deployment/domain configuration |
| TBD | API Gateway/Auth | Authentication, rate limits, tenant routing |
| TBD | Project Service | Project/team/settings/permissions |
| TBD | Git Integration | Provider OAuth, webhook verification, source reference |
| TBD | Deployment Orchestrator | Job state, retry, promote, rollback |
| TBD | Build Queue | Durable build job delivery |
| TBD | Build Worker | Isolated source/build/output processing |
| TBD | Artifact Store | Immutable files/manifests/checksums |
| TBD | Route/Publish Service | Atomic production/preview route |
| TBD | Domain/TLS | Verification, certificate issuance/renewal |
| TBD | CDN/Edge | Cache, routing, redirects, headers, 404 |
| TBD | DNS | Hostname resolution and routing |
| TBD | Analytics | Request/bandwidth/build/availability telemetry |
| TBD | Monitoring/Audit | Logs, metrics, traces, security events |

### Interactions

- Developer/git provider → API/webhook/project/deployment.
- Deployment orchestrator → build queue → isolated worker.
- Worker → source control/artifact store → manifest.
- Orchestrator → route publish/CDN.
- Domain/DNS/TLS → edge/CDN.
- Visitor → DNS/CDN/edge → immutable artifact origin.
- All services → analytics/audit/monitoring.

---

## 08 — Data Flow

### Flow A: Git deployment

1. Git provider sends verified webhook.
2. Git service resolves project/branch/secret and creates deployment.
3. Deployment state is `QUEUED`.
4. Job includes source commit, build command, output directory, env-secret references, and limits.
5. Worker checks out source and installs/builds inside sandbox.
6. Worker validates output and uploads files/manifests.
7. Orchestrator marks `VALIDATED`.
8. Publish service atomically updates production/preview route.
9. Worker/build logs and analytics are stored.

### Flow B: Prebuilt upload/CLI

1. Dashboard/CLI requests deployment.
2. Platform creates deployment ID and scoped upload session.
3. Client uploads files/checksums.
4. Service validates manifest and file count/size.
5. Preview/production route is atomically updated if authorized.

### Flow C: Static website request

1. Visitor DNS resolves hostname to edge/CDN.
2. Edge checks route/domain/TLS.
3. Edge applies redirects/rewrites/custom headers.
4. Edge looks up path in deployment cache.
5. Cache hit serves immutable object.
6. Cache miss fetches exact deployment object from origin.
7. Edge returns 404/error or SPA fallback according manifest.

### Flow D: Rollback

1. Administrator selects previous immutable deployment.
2. Publish service verifies deployment/tenant.
3. Route pointer changes to old deployment ID.
4. CDN receives route update and no file copying occurs.
5. Audit and analytics retain source/target deployment.

### Flow E: Domain and certificate

1. User adds hostname and receives DNS verification record.
2. Domain service verifies ownership.
3. ACME/client service issues scoped certificate.
4. Certificate is provisioned to edge.
5. Renewal jobs monitor expiry and provision replacement.
6. Old certificate remains until controlled transition completes.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Build worker crash | Job heartbeat/timeout | Retry new isolated worker; preserve partial state |
| Build dependency failure | Exit/log status | Mark failed; do not publish |
| Artifact upload failure | Checksum/object status | Retry/abort/clean incomplete object |
| Manifest mismatch | Hash/count/size mismatch | Fail validation; never publish |
| Publish partial failure | Route publish health | Reconcile/rollback route transaction |
| CDN outage | Edge health/latency | Region/failover/origin policy |
| Origin outage | CDN 5xx/timeouts | Multi-region origin/CDN stale policy |
| DNS outage | Resolver health | Provider failover/health-tested config |
| Certificate issue/expiry | ACME/expiry monitor | Retry/renew/alert before expiry |
| Queue outage | Publish/lag/consume errors | Durable queue/outbox retry |
| Retention worker deletes active | Deployment reference check | Refuse delete active/recent deployment |
| Custom-domain hijack | Ownership verification/routing anomaly | Reverify/domain detach/audit |
| Malicious build | Sandbox/network/secret anomaly | Kill job, isolate, revoke, review |

---

## 10 — Scaling

- Scale API/project/deployment services by RPS and control-plane latency.
- Scale build workers by queued jobs, CPU, memory, build concurrency, and priority.
- Scale artifact store/object storage independently by bytes and operations.
- Scale route/publish service by deployment count and edge fan-out.
- Scale CDN/edge by request/egress/PoP density.
- Scale domain/certificate service by domain count and ACME renewal rate.
- Partition deployments/projects by tenant/hash and build queue by priority.
- Use multiple regions for build and origin; edge distribution remains CDN-provider-specific.
- Use immutable hashed assets to improve caching and deduplication.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| Mutable project directory | Simple | Partial overwrite and no rollback |
| Immutable deployment | Safe atomic publish/rollback | Storage and route metadata |
| Centralized build | Simple queue/control | Regional capacity/egress |
| Regional build | Latency/residency | Replication/complexity |
| Static HTML/CDN | Low cost/high scale | No dynamic server logic |
| Server-side function | Dynamic capability | Runtime/security/latency |
| Private origin | Prevent direct/unauthorized | CDN identity/config |
| Public origin | Simple | Exposure/bypass |
| Long asset cache | CDN efficiency | Purge/versioning need |

### Required decision record format

Document context, alternatives, selected design, security/operational consequence, revisit trigger.

---

## 12 — Cost

### Cost categories

Control API compute, build CPU/memory, source checkout/egress, artifact storage, object operations, CDN bandwidth, DNS, certificates, edge/config, analytics/logs, replication, and retention.

### Estimation worksheet

Let:

- `D` = deployments/day
- `S` = average immutable deployment bytes
- `R` = retention replicas/lifetime factor
- `Q` = website requests/day
- `A` = average asset bytes
- `H` = CDN hit ratio

Daily new artifact storage ≈ `D × S × R`.

Daily payload egress ≈ `Q × A × (1 − H)` for origin, while CDN billing applies to edge delivery and cache policy.

Build cost ≈ `D × average_build_minutes × CPU/memory tier`.

Custom-domain and certificate cost depends on provider pricing and renewal/SAN behavior.

---

## 13 — Security

- Authenticate control APIs and Git providers.
- Least-privilege project/team permissions.
- Isolate build source, secrets, filesystem, process, network, and resources.
- Never persist build secrets in artifact output/logs.
- Hash and validate artifact manifest.
- Verify custom-domain ownership and prevent domain takeover.
- Issue/renew TLS certificates only for verified domains.
- Private origin/CDN identity and no public artifact bypass.
- Content security headers, CORS, redirect allowlists, upload limits.
- Audit deploy/promote/rollback/domain/secret/team actions.
- Retention/deletion protects current and rollback deployments.

---

## 14 — Observability

### Metrics

Build queued/running/failed, build duration, deployments/day, preview/prod publish, rollback, artifact bytes/files, route activation, CDN hit/miss, request RPS, TTFB/status, bandwidth, TLS expiry, domain verify failures, origin 5xx, and build worker utilization.

### Logs and traces

Trace project/deployment/build/domain/request IDs. Redact Git tokens, environment secrets, source, and private headers. Log build phase/status/artifact hash/routing version.

### Alerts

- Queue age/build capacity.
- Publish/route failure.
- Certificate expiry/ACME failure.
- CDN/origin error and cache hit collapse.
- Domain verification/hijack anomaly.
- Artifact hash/manifest mismatch.
- Retention deleting active deployment.

---

## 15 — Simulation

### Learning objective

Demonstrate build isolation, queue, artifact durability, atomic publish, CDN, custom domain/TLS, rollback, cache invalidation, and request scale.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| deployments_per_day | Deployments/day | Slider | 5000000 | 1 | 100000000 |
| average_deployment_mib | Deployment MiB | Slider | 250 | 1 | 100000 |
| website_requests_per_second | Website requests/s | Slider | 578704 | 1 | 100000000 |
| asset_size_kib | Asset size KiB | Slider | 100 | 1 | 100000 |
| cdn_hit_ratio | CDN hit ratio | Slider | 0.95 | 0 | 1 |
| concurrent_builds | Concurrent builds | Slider | 50000 | 1 | 1000000 |
| custom_domains | Custom domains | Slider | 50000000 | 1 | 1000000000 |
| retention_deployments | Retained deployments | Slider | 20 | 1 | 1000 |

### Required scenarios

1. Git commit triggers build and preview.
2. Promote preview atomically to production.
3. Roll back to immutable prior deployment.
4. Build worker crash and retry.
5. Artifact hash mismatch.
6. Custom-domain ownership verification.
7. ACME certificate issue/renewal.
8. CDN origin miss and cache fill.
9. Origin/CDN/DNS failure.
10. Build queue saturation.
11. SPA 404/rewrites/redirect.
12. Retention delete and active deployment protection.

### Acceptance checks

- Production never mixes files from two deployment IDs.
- Rollback changes route only.
- Untrusted build cannot access secrets/source outside job.
- Manifest hash/count/size is verified.
- CDN serves immutable asset URLs correctly.
- Custom domain is verified before routing/TLS.
- Simulated throughput/cost is estimated.

---

## 16 — Design Challenge

Build a static website hosting platform supporting Git/CLI deployment, preview/prod publishing, custom domains/HTTPS, immutable artifacts, CDN caching, rollback, and secure build isolation.

**Requirements**
- Control/build/data plane separation.
- Durable deployment manifest and artifact storage.
- Isolated build queue/workers.
- Atomic route publication/rollback.
- Custom-domain verification/TLS.
- CDN edge, cache, rewrites/headers/404.
- Retention and cost.
- Failure/recovery/observability.

**Learner deliverables**
1. Requirements/capacity.
2. Architecture/data flows.
3. Build isolation and artifact layout.
4. Domain/TLS/CDN design.
5. Deployment/rollback state machine.
6. Database/route/API design.
7. Failure/monitoring/cost.
8. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | What is static website hosting? | Build static files and serve from edge |
| Q02 | Beginner | How do preview and production differ? | Distinct routes/deployment IDs |
| Q03 | Intermediate | Why immutable artifacts? | Atomic publish/rollback/cache safety |
| Q04 | Intermediate | How are builds isolated? | Sandbox, quotas, credential/network controls |
| Q05 | Intermediate | How does rollback work? | Change route pointer |
| Q06 | Intermediate | How are custom domains verified? | DNS/HTTP ownership challenge |
| Q07 | Advanced | How does TLS renew safely? | Monitor ACME expiry and rotate edge config |
| Q08 | Advanced | How is origin private? | CDN service identity and no public bypass |
| Q09 | Advanced | How do redirects/SPA rewrites scale? | Edge rules/deployment manifest |
| Q10 | Advanced | How does cache invalidation work? | Content hashes and bounded purge |
| Q11 | Advanced | How are secrets kept out of output? | Secret injection, output scan, scoped logs |
| Q12 | Advanced | How does a partial publish recover? | Transaction/pointer reconciliation |
| Q13 | Advanced | How are builds queued fairly? | Priority and tenant quotas |
| Q14 | Advanced | How does retention protect rollback? | Reference count/active deployment check |
| Q15 | Advanced | How is deployment consistency measured? | Manifest hash/route/edge verification |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Projects, builds, requests, storage |
| Architecture/data flow | 15 | Control/build/artifact/edge |
| Build isolation | 15 | Sandbox, secrets, quotas |
| Deployment immutability | 20 | Manifest, publish, rollback |
| Domain/TLS/CDN | 15 | DNS, verification, ACME, cache |
| Security/privacy | 10 | Origin, team, upload, audit |
| Scaling/observability/cost | 15 | Queues, regions, metrics |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
