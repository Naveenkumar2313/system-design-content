# CS-006 — Design a Reverse Proxy

> **Content status:** Educational reference design. This document proposes a scalable, highly available HTTP reverse proxy; it does not claim to describe NGINX, HAProxy or any vendor's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 6 in Category A: Web & Internet Systems. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-006 |
| System name | Reverse Proxy |
| Real-world reference | NGINX / HAProxy (reference products) |
| Category | Web & Internet Systems |
| Category number | A |
| Case number | 6 |
| Difficulty | Beginner (with intermediate extension topics) |
| Short description | Receive client HTTP requests and forward them to configured upstream services, returning responses to clients. |
| Primary users | Website visitors, service operators, application developers |
| Key concepts | HTTP, TLS, routing, load balancing, health checks, caching, connection pooling, observability |
| Related component IDs | CMP-001 (Load Balancer); additional components TBD |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions
- HTTP reverse proxy for configured origins; not a general-purpose forward proxy.
- Single region initially; global deployment is an extension.
- TLS termination, upstream health checks and optional public-response caching.
- All figures are illustrative, not vendor measurements.

---
## 01 — Story
Clients need a stable public endpoint while applications run on multiple private backend instances. A reverse proxy accepts requests on behalf of those applications, chooses an upstream and relays its response.
### Actors
1. **Client:** Requests a website or API.
2. **Application operator:** Configures routes and upstream pools.
3. **Backend service:** Processes forwarded requests.
4. **Administrator:** Maintains certificates, health and policies.
### Core user journey
1. Client resolves `app.example.com` and connects using HTTPS.
2. Proxy terminates TLS and matches the configured host and path.
3. Proxy selects a healthy backend or serves an eligible cached response.
4. Backend processes the request; proxy relays the response.
### Problem boundaries
HTTP routing, upstream selection, TLS, caching and operational controls; not application business logic or arbitrary internet forwarding.

### Practical example

Consider an online bookstore with separate catalogue and order services. Customers visit one public domain without needing to know which internal machine stores the catalogue or processes orders. Requests for `/catalog/` reach the catalogue pool, while requests for `/orders/` reach the order pool. Operators can replace an unhealthy instance without changing the public URL. The proxy represents the servers, whereas a forward proxy represents clients accessing external destinations. A reverse proxy may also perform load balancing, but routing, TLS termination and HTTP response handling are distinct responsibilities. The application remains responsible for business rules and authorization.

---
## 02 — Requirements
### Functional requirements
| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Accept HTTP requests and return upstream responses | Must |
| FR-02 | Route configured hosts and paths | Must |
| FR-03 | Terminate TLS with valid certificates | Must |
| FR-04 | Select healthy upstreams | Must |
| FR-05 | Enforce request and upstream timeouts | Must |
| FR-06 | Support connection pooling and streaming | Should |
| FR-07 | Cache eligible public responses | Should |
| FR-08 | Apply rate and request-size limits | Should |
| FR-09 | Publish validated configuration updates | Should |
| FR-10 | Collect request metrics and logs | Should |
| FR-11 | Support WebSocket upgrades | Could |
### Non-functional requirements
| ID | Requirement | Initial target / policy |
|---|---|---|
| NFR-01 | Latency | Proxy-added p95 under 10 ms at baseline, excluding network and origin time |
| NFR-02 | Availability | Illustrative 99.9% monthly |
| NFR-03 | Durability | Persist last known good configuration |
| NFR-04 | Consistency | Versioned configuration; bounded rollout delay |
| NFR-05 | Scalability | Scale proxy and origin pools independently |
| NFR-06 | Security | TLS, strict routing and HTTP parsing, trusted forwarding metadata |
| NFR-07 | Observability | Request rates, latency, errors, health and saturation |
| NFR-08 | Maintainability | Separate configuration management from request serving |
### Out of scope for the initial version
- Arbitrary forward proxying, service mesh, global active-active configuration writes and full HTTP/3 support.

### Acceptance criteria

- A configured host and path reach the intended pool; an unmatched route receives a controlled rejection rather than an arbitrary upstream.
- An unhealthy instance receives no new requests once removed from rotation. Existing connections are drained where possible.
- A configuration change is accepted only after validation; rejected changes leave the active version intact.
- A public cache hit returns a fresh representation without contacting the origin. Authenticated requests bypass caching by default.
- The latency objective is evaluated with representative payload sizes, TLS traffic and concurrency. Origin processing time is measured separately from proxy overhead.

Availability is measured using successful eligible requests divided by total eligible requests over the measurement window. Define exclusions, such as malformed client requests, before evaluating the objective.

---
## 03 — Scale
### Workload assumptions
| Metric | Illustrative value | Reasoning |
|---|---:|---|
| Requests/day | 10,000,000 | Teaching workload |
| Average RPS | ~116 | 10,000,000 / 86,400 |
| Peak RPS | 1,000 | ~8.6× average |
| Average response size | 20 KB | Simplified payload |
| Daily response traffic | 200 GB | Excludes headers and retries |
| Peak response bandwidth | 160 Mbps | 1,000 × 20 KB × 8 |
| Cache-eligible fraction | 50% | Illustrative public GET traffic |
| Hit ratio among eligible requests | 80% | 40% overall hit rate |
| Origin peak RPS | 600 | 1,000 × (1 − 0.4) |
| Availability target | 99.9% | Illustrative objective |
### Capacity notes
- Account for TLS handshakes, concurrent connections, streaming, network and buffers.
- Cache only eligible responses; origin capacity must tolerate cache misses.
### Questions for a production sizing exercise
- What are response sizes, connection durations, traffic bursts, cacheability and origin latency?

### Worked capacity estimates

Use decimal units for these calculations. At peak, 1,000 requests per second multiplied by 20 KB gives 20 MB/s of response payload, or 160 Mbps. Over a 30-day month the baseline transfers approximately 6 TB of response payload to clients. Headers, incoming bodies, upstream transfers and retransmissions are additional.

The overall cache hit fraction is 0.5 × 0.8 = 0.4. At peak this means 400 cache hits and 600 origin requests per second. With caching disabled, origin demand increases from 600 to 1,000 RPS, approximately 67% more. The origin must be sized for this possibility or protected by admission control.

Assume a measured sustainable proxy capacity of 500 RPS per instance for the teaching model. Three instances provide 1,500 RPS nominal capacity; losing one leaves 1,000 RPS, exactly the peak requirement and no spare margin. Four instances would leave 1,500 RPS after one failure. This is an illustrative sizing decision, not a benchmark for a particular proxy implementation.

Using Little's law, 600 origin requests per second with a mean origin residence time of 20 ms implies about 12 concurrent origin requests on average. At 200 ms, concurrency increases to about 120 even at the same arrival rate. Idle keep-alive connections and long-lived streams require separate capacity estimates. A 99.9% time-based availability objective corresponds to approximately 43.2 minutes of downtime in a 30-day month; a request-based objective instead uses failed requests.

---
## 04 — Naive Architecture
### Simplest viable design
**Components:** Client, single reverse proxy, single origin.
**Request flow:** Client connects to proxy; proxy validates route, forwards request and relays response.
### Naive architecture diagram
See `architecture.png`.
### Why begin here?
It isolates the basic forwarding behavior before adding redundancy and caching.

### Request processing in the prototype

1. The client establishes a connection to the public proxy endpoint.
2. The proxy checks the host and path against its static route configuration.
3. The proxy opens or reuses an upstream connection and forwards the request.
4. The origin executes application logic and returns an HTTP response.
5. The proxy relays the response and records the outcome.

A prototype can keep routes in a local configuration file and use one upstream connection pool. It does not require a database lookup for every request. This makes the request path understandable and gives learners a baseline against which later improvements can be measured. If the proxy process stops, however, the public endpoint becomes unavailable even if the application is healthy.

---
## 05 — Problems
| Problem | Why it occurs | User/system impact | Likely improvement |
|---|---|---|---|
| Proxy bottleneck | One process handles traffic | Saturation | Replicate proxies |
| Single point of failure | One proxy or origin | Outage | Redundant pools |
| Origin overload | Every request forwarded | High latency | Cache eligible responses |
| Unhealthy origin | No health detection | Failed requests | Health checks |
| Slow origin | Long-lived requests | Connection exhaustion | Timeouts and bounded concurrency |
| Stale cache | Response changes | Incorrect content | TTL and invalidation |
| Configuration error | Invalid route rollout | Misrouting | Validate and roll back |
| TLS expiry | Certificate not renewed | Connection failures | Automated renewal and alerts |

### Diagnosing the bottleneck

High proxy CPU with normal origin latency suggests work at the proxy tier, such as encryption or HTTP processing. Rising upstream latency with low proxy CPU instead suggests origin saturation or a slow dependency. A growing number of active connections may indicate slow clients or slow origins rather than a higher request rate. Inspect these signals together before adding capacity. Increasing proxy instances alone can make an overloaded origin worse by admitting more requests. Each architectural change should address a measured constraint and be tested against the same baseline workload.

---
## 06 — Architecture Evolution
### V1 — Single proxy and origin
One proxy forwards requests to one origin. See `architecture.png`.
### V2 — Replicated proxies and load balancing
CMP-001 distributes connections to healthy proxies; each selects healthy origins. See `architecture-v2.png`.
### V3 — Cache-optimized reverse proxy
Add per-proxy HTTP cache; eligible hits bypass origins. Honor cache directives and Vary. See `architecture-v3.png`.
### V4 — Separate control and data planes
Versioned configuration service distributes validated routes and certificates; proxies retain last known good state. Add asynchronous telemetry. See `architecture-evolved.png`.
### Global evolution
Regional proxy pools, geographic DNS or anycast entry, regional origins and controlled configuration rollout. See `architecture-global.png`.

### Design rationale and new constraints

- **V1:** Static routes and a single process minimize operational complexity. Establish correct forwarding and timeout behaviour before introducing distributed state.
- **V2:** The public load balancer distributes connections across proxy replicas. Each proxy maintains upstream health information and connection pools. Proxies should not depend on local session state for ordinary requests. Connection draining is needed during deployments; long-lived connections may make distribution uneven.
- **V3:** A local cache reduces repeated origin work without adding a remote cache dependency. Cache contents are disposable, and replicas may have different hit ratios. Expiration and cache policy must remain correct even when replicas restart or scale out.
- **V4:** The configuration service becomes the authoritative source for routes and policies. Proxies consume validated snapshots and continue serving from the last known good version if distribution fails. Rollouts are staged and monitored before wider activation. Telemetry export should not block request serving.
- **Global:** Regional entry points reduce network distance and isolate failures. Failover requires spare capacity and reachable application data in the destination region. DNS caching can delay traffic movement; routing alone does not guarantee application recovery.

These stages are proposed teaching designs rather than a history of any vendor product.

---
## 07 — Components
| Component ID | Component | Responsibility | Required? |
|---|---|---|---|
| CMP-001 | Load Balancer | Distributes connections across healthy proxies | V2 onward |
| TBD | Client | Sends HTTP requests | Yes |
| TBD | DNS | Resolves public hostname | Yes |
| TBD | Reverse Proxy | TLS, routing and response relay | Yes |
| TBD | Origin Pool | Processes application requests | Yes |
| TBD | Health Checker | Tracks upstream readiness | V2 |
| TBD | HTTP Cache | Stores eligible public responses | V3 |
| TBD | Configuration Service | Validates and distributes versions | V4 |
| TBD | Certificate Manager | Manages certificate lifecycle | Recommended |
| TBD | Monitoring / Observability | Collects telemetry | Recommended |

**Component ID policy:** Only CMP-001 is confirmed; other IDs remain TBD.
### Component interactions
Client → DNS lookup → public entry → proxy → origin; cache hits return locally. Control plane publishes configuration separately from traffic.

### State ownership and component boundaries

The configuration service owns durable route definitions and version history. Each proxy keeps an immutable active snapshot, transient connection state and optional local cached responses. The origin owns application data. Health information is a time-sensitive observation rather than durable business state. The certificate manager handles renewal and secure distribution of key material; the proxy uses the currently active certificate during TLS negotiation. Monitoring receives bounded asynchronous telemetry. Keeping these responsibilities separate allows a control-plane outage to delay updates without necessarily interrupting ordinary HTTP traffic.

---
## 08 — Data Flow
### Flow A: Forward a request
1. Accept TLS connection and validate HTTP request.
2. Match configured host/path and select healthy origin.
3. Forward with trusted request metadata and bounded timeouts.
4. Relay status, headers and body; record telemetry asynchronously.
### Flow B: Serve an eligible cached response
1. Check request eligibility and cache key including configured Vary dimensions.
2. Return fresh hit; otherwise forward to origin.
3. Store response only when allowed by HTTP cache policy; relay response.
### Flow C: Configuration update
1. Operator submits authenticated change.
2. Validate routes and certificates; persist version.
3. Distribute to proxies; activate atomically per instance and report status.
### Example route record
```json
{"host":"app.example.com","path_prefix":"/api/","upstream_pool":"api","version":12,"cache_enabled":false}
```
### Example request event
```json
{"request_id":"req_001","route":"api","status":200,"duration_ms":35,"cache_status":"bypass"}
```

### Routing and response policy

Match the configured hostname first, then use a deterministic path precedence rule, such as longest matching prefix. Reject ambiguous route definitions during validation. Preserve the intended request method and body, and define whether a route rewrites its path. Forward only trusted metadata and remove connection-specific headers as required by the HTTP version. Reuse upstream connections where appropriate, but enforce connection, response and overall request deadlines.

A fresh cache hit returns the stored representation with appropriate freshness metadata. On a miss, the proxy checks the origin response directives before storing it. Respect `Cache-Control`, `Vary` and authorization-related restrictions. A stale response may be revalidated using validators such as ETag; serving stale content during failure is permitted only under an explicit policy. Do not treat all successful GET responses as automatically cacheable.

### Configuration consistency

A proposed update contains a version, route definitions, upstream pool references and policy settings. Validate referenced pools, certificate availability and route precedence before publishing. A proxy activates a complete snapshot atomically rather than mixing fields from different versions. During a staged rollout, different replicas may briefly serve different valid versions. Report active versions and retain the previous snapshot for rollback. Security-critical changes require a defined maximum propagation delay and an escalation procedure when replicas cannot acknowledge them.

---
## 09 — Failure Scenarios
| Failure | Detection | Immediate effect | Mitigation / recovery |
|---|---|---|---|
| Proxy crash | Health probe | Connections fail | Remove target; clients reconnect |
| Origin crash | Health checks | Some requests fail | Remove origin; bounded safe retries |
| All origins down | Pool health | Cache misses fail | Return controlled 503 |
| Origin timeout | Deadline | Request fails | Return 504 before headers sent; close incomplete streams |
| Cache unavailable | Cache metrics | Origin load rises | Bypass with load protection |
| Bad configuration | Validation / errors | Route failures | Reject or roll back |
| Control plane unavailable | Update failures | Updates delayed | Serve last known good configuration |
| Region outage | Regional probes | Regional service loss | Route to healthy region with capacity |

### Recovery walkthrough

Suppose one of three proxies fails at the baseline peak. The public load balancer stops sending new connections to that instance after health detection. Requests already in flight may fail; the remaining two proxies can handle the nominal 1,000 RPS but have no spare capacity. Monitor rejection rates and restore a replacement instance before declaring recovery.

For an origin failure, remove the unhealthy target and redistribute requests only within the remaining capacity. Retry only when request semantics and transmission state permit it, within the original deadline and a bounded retry budget. A timeout after an order submission does not prove that the order was never processed. Automatically repeating such a request can duplicate application effects. If response headers have already been sent, a proxy cannot replace the response with a new HTTP error status; it must terminate the incomplete stream appropriately.

For each exercise record the trigger, detection delay, user-visible outcome, recovery action and metrics demonstrating recovery.

---
## 10 — Scaling
### 10× traffic
Add proxy and origin instances, tune pools and measure network saturation.
### 100× traffic
Partition by service or tenant, expand cache capacity and isolate noisy workloads.
### 1,000× traffic
Deploy regional pools, global traffic routing, regional capacity and disaster recovery.
### Scaling decision checklist
Measure CPU, bandwidth, concurrent connections, cache hit rate, origin latency, error rate and cost.

### Quantitative scaling checkpoints

At 10× peak traffic, incoming demand is 10,000 RPS and origin demand is 6,000 RPS if the overall hit fraction remains 40%. At the illustrative 500 RPS per proxy, 20 instances are the theoretical minimum before redundancy or headroom. Peak response bandwidth rises to 1.6 Gbps. At 100×, the corresponding values are 100,000 incoming RPS, 60,000 origin RPS and 16 Gbps. At 1,000×, the workload reaches one million incoming RPS and 160 Gbps of response payload. These linear projections are starting points, not evidence that real systems scale linearly.

Scale using multiple signals: sustained CPU, active connections, network throughput, queue delay and rejection rate. Isolate traffic classes with different latency or connection-duration requirements. Use bounded queues and gradual scale-in with connection draining. Recalculate cache effectiveness after scaling because a larger replica fleet may reduce locality. Regional failover exercises must verify both proxy and origin capacity.

---
## 11 — Trade-offs
| Decision | Option A | Option B | Considerations |
|---|---|---|---|
| Routing | Round Robin | Least Connections | Simplicity vs variable request duration |
| TLS | Termination | Passthrough | HTTP inspection vs end-to-end TLS; re-encrypt upstream if required |
| Cache | Local | Shared | Low latency vs coordination and shared dependency |
| Retry | None | Bounded safe retry | Reliability vs amplification and duplicate effects |
| Configuration | Static | Dynamic | Simplicity vs rollout complexity |
| Deployment | Single region | Multi-region | Cost vs resilience |
### Required decision record format
Context, options, chosen option, rationale, gains, sacrifices and revisit conditions.

### Example decision record: local cache

- Context: repeated public catalogue requests consume origin capacity.
- Options: no cache, local cache on each proxy, or a shared remote cache.
- Chosen option: local cache for V3, because it removes a network dependency from the hit path and is straightforward to demonstrate.
- Gains: lower origin demand and faster eligible responses.
- Sacrifices: duplicate storage, uneven cache warmth and more complicated invalidation across replicas.
- Revisit when measurements show poor locality, excessive duplicate storage or a need for coordinated invalidation.

For routing, start with round robin when upstream capacity and request durations are similar. Consider least connections or weighted routing when measurements demonstrate uneven work. No algorithm eliminates the need for health checks and overload protection.

---
## 12 — Cost
### Cost categories
| Cost item | Main cost driver | Measurement needed |
|---|---|---|
| Load balancer | Connections and bytes | RPS, bandwidth |
| Proxy compute | CPU and memory | TLS rate, concurrency |
| Cache | Memory/disk | Working set |
| Network | Egress | Response bytes |
| Control plane | Compute and storage | Config updates |
| Observability | Ingestion and retention | Log volume |
### Estimation worksheet
Monthly compute = instances × hourly price × hours; add load balancer, cache, network, control plane and telemetry charges. Record provider, region, currency, date and pricing source. No fabricated price estimate.

### Worked cost inputs

Three continuously running proxies consume 2,160 instance-hours in a 30-day month; four consume 2,880. The additional 720 instance-hours buy redundancy and headroom under the illustrative capacity model. At 10 million requests per day, a 300-byte access-log record generates about 3 GB per day or 90 GB per month before compression, indexing or replication. Logging every request may therefore be a meaningful cost even when individual records are small.

The baseline client response volume is approximately 6 TB per month. With a 40% request hit fraction and equal response sizes, origin response traffic is approximately 3.6 TB. Actual transfer charges depend on network topology and provider billing boundaries. Caching reduces origin traffic but does not eliminate client-facing response bytes. Compare cost per million successful requests alongside latency and availability; do not choose the cheapest topology if it fails the service objectives.

---
## 13 — Security
### Threats and controls
| Threat | Mitigation |
|---|---|
| Unauthorized route changes | Authentication, RBAC, audit logs |
| Untrusted forwarding headers | Replace or validate at trusted boundary |
| HTTP parsing ambiguity | Strict consistent parsing and supported protocol handling |
| Private response leakage | Do not cache private or authenticated responses by default |
| Excessive traffic | Rate limits, bounded concurrency and request sizes |
| Certificate compromise | Protected keys, rotation and renewal |
### Validation rules
Allow configured hosts and upstreams only; validate configuration, enforce HTTP limits and TLS verification for HTTPS origins. Avoid logging credentials or sensitive payloads.

### Trust boundaries

Treat all incoming HTTP metadata as untrusted until validated. Only accept configured routes and upstream destinations, and ensure administrative configuration endpoints are not exposed as ordinary public routes. Use separate credentials and least-privilege access for operators, certificate management and telemetry. Encrypt upstream connections when required by the deployment trust model and verify upstream identities. Keep private keys out of logs and ordinary configuration exports.

Apply bounded request sizes, connection limits and deadlines to prevent one workload from exhausting shared resources. Separate cache namespaces where tenants or routes have different access policies. Test that personalized responses cannot be returned to another user. The proxy does not replace application-level authorization: the origin must still enforce access to protected resources.

---
## 14 — Observability
### Metrics
| Metric | Type | Why it matters |
|---|---|---|
| proxy_requests_total | Counter | Traffic |
| proxy_latency_ms | Histogram | End-to-end proxy request time |
| upstream_latency_ms | Histogram | Origin latency |
| proxy_errors_total | Counter | Failure rate |
| active_connections | Gauge | Saturation |
| cache_hit_ratio | Gauge / derived | Cache effectiveness |
| healthy_upstreams | Gauge | Origin health |
| config_version | Gauge | Rollout state |
### Logs and traces
Use request IDs, route labels, status and timing; redact secrets and avoid unbounded labels.
### Example alerts
High 5xx rate, p95 latency, low healthy targets, certificate expiry, configuration divergence.

### Operational diagnosis example

If p95 latency rises while cache hit ratio falls and upstream request rate increases, investigate cache eligibility, expiry patterns and origin saturation together. If only proxy overhead rises, examine CPU, TLS handshake rate, connection pools and network utilization. Record request duration and upstream duration separately so these cases can be distinguished. Use bounded route identifiers rather than raw URLs as metric labels. Sample traces according to an explicit policy and ensure exporter failure does not stall the data plane.

Define alert thresholds against measured baselines and service objectives. An alert should identify the affected region or pool, link to relevant dashboards and describe the first diagnostic checks. Recovery is demonstrated by sustained normal latency, error rate and healthy capacity, not merely by restarting a process.

---
## 15 — Simulation
### Learning objective
Observe proxy capacity, cache eligibility, origin pressure and failures.
### Initial simulation controls
| Control | Default | Suggested range |
|---|---:|---:|
| Incoming RPS | 1000 | 10–100000 |
| Proxy instances | 3 | 1–20 |
| Per-instance capacity | 500 | 100–5000 |
| Cache enabled | Yes | On / Off |
| Eligible fraction | 50% | 0–100% |
| Eligible hit ratio | 80% | 0–100% |
| Origin capacity | 2000 | 100–20000 |
| Origin latency | 20 ms | 1–1000 ms |
| Routing algorithm | Round Robin | Supported algorithms |
| Failed proxy instances | 0 | 0–N |
| Origin available | Yes | On / Off |
### Expected outputs
Incoming and successful RPS, rejected RPS, per-instance distribution, cache hits/misses, origin demand, latency and health.
### Experiments
Baseline, cache disabled, 10× traffic, proxy failure, overload, origin latency spike, origin outage, routing comparison.
### Simulation model warning
Simplified teaching model; not production benchmarks. See `simulation-spec.md`.

### Worked experiments and expected observations

| Experiment | Expected observation under simplified assumptions |
|---|---|
| Baseline | Three proxies provide 1,500 RPS nominal capacity; 400 RPS cache hits and 600 RPS origin demand |
| Disable cache | Origin demand rises to 1,000 RPS |
| Fail one proxy | Remaining nominal proxy capacity is 1,000 RPS; no spare margin |
| Fail two proxies | Remaining capacity is 500 RPS; excess traffic must queue within bounds or be rejected |
| Increase traffic to 10× | Both proxy and origin capacity become insufficient with default settings |
| Origin latency spike | In-flight origin requests increase; timeout and queue behaviour become important |
| Origin unavailable | Fresh eligible cache hits may succeed; uncached requests receive controlled failures |

A simple throughput model can calculate admitted RPS as the minimum of incoming demand and healthy proxy capacity, then derive cache hits from admitted demand multiplied by eligibility and eligible hit ratio. Origin demand is admitted demand minus hits. Successful origin throughput is bounded by available origin capacity. These equations omit transient queues, retries and response-size variation; latency should not be inferred from throughput alone. Compare results against the existing simulation specification before implementing any additional controls.

---
## 16 — Design Challenge
### Challenge: Build a reverse proxy
**Requirements:** HTTP forwarding, configured routing, TLS, health checks, caching and observability.
**Constraints for the exercise:** Start with one proxy and origin; add three proxies, cache, failure and 10× traffic.
**Learner deliverables:** Requirements, diagrams, route schema, request flows, capacity estimates, failure analysis, trade-offs, security and observability plan.
**Evaluation prompts:** How are origins selected? What happens on timeout? How is private content protected? How are configuration updates rolled back?

### Learner evaluation checkpoints

Begin with a diagram of the single-proxy request path and explain why the public endpoint is independent of backend addresses. Then show how replica health, route configuration and cache policy change the design. Calculate baseline and 10× demand, including the effect of disabling cache. Demonstrate a proxy failure and an origin failure separately, identifying which requests can still succeed. Submit a decision record explaining the routing algorithm and cache placement. Finally, explain how a configuration rollback is verified and which metrics distinguish origin saturation from proxy saturation. Assess the reasoning rather than the number of technologies included.

---
## 17 — AI Interview
### Interviewer question bank
| ID | Difficulty | Question | What a strong answer should cover |
|---|---|---|---|
| Q01 | Beginner | What is a reverse proxy? | Client-facing intermediary |
| Q02 | Beginner | How does it differ from a forward proxy? | Represents servers vs clients |
| Q03 | Beginner | How does routing work? | Host/path and origin pools |
| Q04 | Intermediate | How are unhealthy origins handled? | Health checks and failover |
| Q05 | Intermediate | What can be cached? | HTTP directives and privacy |
| Q06 | Intermediate | How do timeouts work? | Bounded deadlines |
| Q07 | Intermediate | How does TLS termination work? | Certificates and upstream TLS |
| Q08 | Intermediate | How do proxies scale? | Replication and connection capacity |
| Q09 | Advanced | How are updates rolled out? | Versioning and rollback |
| Q10 | Advanced | How does global failover work? | Routing and regional capacity |
| Q11 | Advanced | How is tenant isolation maintained? | Route and cache boundaries |
| Q12 | Advanced | How is cost estimated? | Compute, network, cache, telemetry |
### Follow-up evaluation dimensions
Assumptions, requirements, flows, bottlenecks, trade-offs and evidence quality.

### Follow-up interview prompts

- If three proxies each support 500 RPS, why is one failure at 1,000 RPS a concern even though nominal capacity remains sufficient?
- If a cache hit ratio is 80% among eligible requests but only half of requests are eligible, what fraction of all requests reaches the origin?
- Why might an HTTP timeout not justify automatically repeating a request?
- How can a proxy continue serving when the configuration service is unavailable?

A strong answer states assumptions, distinguishes connection and request capacity, explains the relevant failure boundary and identifies evidence needed to validate the proposed design.

---
## 18 — Architecture Score
### Proposed evaluation rubric
| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | User journeys |
| Scalability | 15 | Capacity plan |
| Reliability | 15 | Failure recovery |
| Latency and performance | 10 | Proxy and origin latency |
| Data design and consistency | 15 | Route versions and cache policy |
| Security | 10 | TLS and access controls |
| Cost efficiency | 10 | Cost model |
| Trade-off justification | 10 | Decision records |
| Observability and operations | 5 | Metrics and alerts |
| **Total** | **100** | |
### Scoring guidance
0 missing; 1 mentioned; 2 partial; 3 correct and justified; 4 detailed and measurable. Weighted score = sum(score / 4 × weight). Include reviewer evidence and comments.

### Evidence-based review example

A learner who identifies proxy replication but does not calculate surviving capacity has only partially justified scalability. A learner who calculates capacity after a failure, states the workload assumptions and proposes a validation experiment provides stronger evidence. Similarly, security scoring should consider route authorization, cache isolation and certificate lifecycle rather than merely mentioning TLS. Record the reviewer comments alongside each dimension score. Do not assign a production-readiness score without testing the actual implementation.

