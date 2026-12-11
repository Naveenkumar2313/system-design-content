# CS-044 — Design LinkedIn

> **Content status:** Educational reference design. This document proposes a professional networking platform inspired by LinkedIn; it does not claim to describe LinkedIn's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 44 in Category C: Social Media. The required structure follows the 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-044 |
| System name | LinkedIn |
| Real-world reference | LinkedIn (reference product, not an asserted architecture source) |
| Category | Social Media |
| Category number | C |
| Case number | 44 |
| Difficulty | Advanced (proposed) |
| Short description | Professional networking, content discovery, job discovery and recruiting |
| Primary users | Professionals, job seekers, recruiters, employers, administrators |
| Key concepts | Social graph, search, hybrid fan-out, ranking, access control, durable events |
| Related component IDs | CMP-001 (Load Balancer); additional IDs TBD |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-10 |

### Scope and assumptions

Include professional profiles, mutual connections, asymmetric follows, company pages, posts, reactions, comments, feed, member and job search, connection suggestions, job applications and basic direct messaging. Exclude advertising auctions, payments, video conferencing and external applicant tracking integrations. The proposed application workflow is internal; an external application link does not imply that an application was submitted. All numerical targets are planning assumptions. The initial design is single-region and evolves toward regional ownership. Search, feed and recommendations are derived views; canonical records and current authorization govern disclosure.

## 01 — Story

An engineering student creates a profile with education, projects and skills. A former classmate sends a connection request. Acceptance creates one mutual relationship, while following a company creates a separate directional relationship. The student sees posts from connections and companies, searches for internships and saves a job. An application includes an explicitly selected résumé version, visible only to authorized hiring staff. A recruiter searches for eligible profiles and sends a message subject to recipient policy. When the student changes profile visibility, old search candidates and feed references must not expose newly restricted fields.

The system must support both interactive reads and asynchronous distribution. A post can be acknowledged after durable persistence even if followers have not received feed entries. A connection request can be accepted without waiting for recommendation recomputation. Job search may temporarily return an old candidate identifier, but the job detail and application endpoints must check whether the job is still open. These distinctions are the central lesson: a derived index accelerates discovery but does not own business truth.

## 02 — Requirements

| ID | Functional requirement | Priority |
|---|---|---|
| FR01 | Create and edit versioned professional profiles with field visibility | Must |
| FR02 | Request, accept, decline and remove connections; follow and unfollow | Must |
| FR03 | Publish posts, comments and reactions with audience restrictions | Must |
| FR04 | Retrieve ranked or chronological personalized feeds | Must |
| FR05 | Search members, companies and open jobs with filters | Must |
| FR06 | Create, close and save jobs; submit and track applications | Must |
| FR07 | Recommend connections and jobs with eligibility checks | Should |
| FR08 | Send and retrieve authorized direct messages | Should |
| FR09 | Block, report and moderate content and accounts | Must |
| FR10 | Manage company and recruiter roles with audit history | Must |

| ID | Non-functional requirement | Proposed target |
|---|---|---|
| NFR01 | Core read availability | 99.95% monthly |
| NFR02 | Feed first page latency | p95 under 300 ms in healthy region |
| NFR03 | Search latency | p95 under 400 ms for bounded queries |
| NFR04 | Durable post acknowledgment | p95 under 250 ms excluding media upload |
| NFR05 | Ordinary feed propagation | p95 under 5 s at healthy load |
| NFR06 | Search freshness | p95 under 60 s at healthy load |
| NFR07 | Durability | Survive one replica failure after acknowledged quorum write |
| NFR08 | Privacy | Deny restricted fields when current policy cannot be established |

Availability is measured using eligible requests, not counting invalid credentials as server failures. A 30-day month at 99.95% allows 21.6 minutes of unavailability. Each endpoint needs its own error budget; a healthy feed does not excuse an unavailable application endpoint. The targets exclude client network and media transfer where stated and are not measured results. Application submission, connection acceptance and block enforcement require stronger consistency than recommendation ordering.

## 03 — Scale

| Assumption | Value |
|---|---:|
| Daily active accounts | 20 million |
| Feed requests/day | 200 million |
| Search requests/day | 40 million |
| Posts/day | 4 million |
| Connection requests/day | 2 million |
| Job applications/day | 1 million |
| Messages/day | 10 million |
| Ordinary post fraction | 90% |
| Eligible recipients per ordinary post | 100 |
| Peak multiplier | 5 |
| Feed reference size | 64 bytes |
| Media fraction and average size | 20%; 500 KB |

Use 86,400 seconds/day and decimal storage units. Average feed requests = 200,000,000 / 86,400 = 2,314.81/s; peak rounded up = 11,575/s. Search peak = ceil(40,000,000 / 86,400 × 5) = 2,315/s. Post peak = ceil(4,000,000 / 86,400 × 5) = 232/s. Connection request peak = 116/s; application peak = 58/s; message peak = 579/s. These rates are independent planning estimates, not a promise that peaks coincide.

Materialized feed references = 4M × 0.9 × 100 = 360M/day. Average fan-out = 4,166.67/s; aggregate peak = 20,833.33/s. The simulation uses the rounded post input of 232/s, giving 20,880 unique references/s. At 10% duplicate attempts, 2,088 additional attempts/s produce 22,968 total attempts/s. Duplicate attempts consume processing capacity but must not create extra feed entries.

Raw feed storage = 360M × 64 = 23.04 GB/day; seven days = 161.28 GB; three copies = 483.84 GB. This is reference storage, not full post storage. Media = 4M × 0.2 × 500 KB = 400 GB/day; 365 days = 146 TB raw; three copies = 438 TB. Indexes, thumbnails, backups, profiles, messages and database overhead are additional. A feed page of 20 items with 100 candidates inspected requires 1,157,500 logical inspections/s at peak; with a 90% candidate cache hit assumption, 115,750 misses/s remain. These are not necessarily individual database requests because hydration can be batched.

The graph needs separate sizing. For an illustrative 100M registered accounts with 100 mutual connections each, there are 10B adjacency entries or 5B undirected edges. At 32 bytes per adjacency entry, raw adjacency storage is 320 GB before indexes and replication. The registered population is an additional assumption, not derived from daily active users. Degree distribution matters more than the mean: a large company page can have millions of followers, making synchronous distribution impractical.

## 04 — Naive Architecture

![V1 — Single application](architecture.png)

A web application handles profiles, graph mutations, posts, jobs, messages and search against one relational database. A feed request joins the viewer's connections and follows with recent posts, sorts by timestamp and returns a page. Media lives in the same storage environment. A connection acceptance updates relationship rows in a transaction. A job application checks the job state and inserts a record. This design is appropriate for a small pilot because transactions and debugging are straightforward.

The first bottleneck is not necessarily CPU. Feed joins become expensive as graph degree and post history increase. Search using substring scans competes with transactional writes. Large media uploads consume bandwidth needed for interactive requests. A database outage affects every feature. Before adding distributed components, measure query plans, add appropriate indexes, bound page sizes and separate media storage. A single database with good indexes may outperform an unnecessarily distributed prototype at small scale.

## 05 — Problems

| Problem | Cause | User impact |
|---|---|---|
| Feed latency | Large graph joins and ranking on every read | Slow scrolling |
| Hot authors | Millions of followers | Fan-out backlog |
| Stale search | Asynchronous index updates | Closed jobs or outdated profiles appear as candidates |
| Duplicate events | Broker redelivery | Duplicate feed references or notifications |
| Graph races | Concurrent requests, acceptance and blocking | Incorrect relationship state |
| Application races | Job closes during submission | Invalid application accepted |
| Privacy leaks | Stale caches or index snippets | Restricted data disclosed |
| Noisy recruiter | Expensive queries or excessive outreach | Other users experience degraded service |
| Regional failure | Single writer unavailable | Writes stop or conflicting writers emerge |

A useful diagnosis separates canonical state from derived views. Duplicate feed references are a projection problem; duplicate job applications are a business invariant violation. The former can be repaired by replay, while the latter must be prevented by a unique constraint and transactional validation. A search index outage should not prevent editing a profile. Conversely, a profile authorization outage must not be bypassed simply to keep search available. Treat privacy and hiring data integrity as correctness constraints rather than optional performance features.

## 06 — Architecture Evolution

### V1 — Single application

Use the architecture in section 04. Keep the business invariants in transactions and establish baseline metrics before splitting services.

### V2 — Replicated APIs and caching

![V2 — Replicated APIs](architecture-v2.png)

Introduce a load balancer, stateless API replicas, read replicas and a cache for public or appropriately scoped profile summaries. Move media to object storage and use a CDN for eligible public assets. Search remains simple at this stage. Replicas improve read capacity but may lag; read-after-write requests use the primary or a version-aware route. Do not use a shared public cache for private résumé data.

### V3 — Durable asynchronous distribution

![V3 — Asynchronous fan-out](architecture-v3.png)

Persist post and outbox event atomically. A relay publishes committed events to a broker. Fan-out workers resolve eligible recipients in pages and insert unique feed references. A separate indexing consumer updates search projections. Retries are safe because consumers use stable event IDs and version checks. A broker outage delays projections but does not erase accepted posts. Bound the outbox backlog and reject new writes if durable storage capacity is threatened.

### V4 — Professional discovery and hybrid feed

![V4 — Evolved architecture](architecture-evolved.png)

Separate profile/graph, content, job/application and messaging services by ownership. Ordinary authors use write-time fan-out; high-audience authors use read-time merge. A feed service retrieves candidate references, merges recent high-audience posts, deduplicates, checks current policy and ranks the remaining candidates. Search indexes support members and jobs with separate schemas. Recommendation workers produce candidate IDs from graph and declared skills, but online eligibility checks remove blocked or restricted accounts. The application service owns job-open checks and submission uniqueness. Messaging uses a durable conversation log and best-effort live hints.

### V5 — Regional ownership

![V5 — Regional architecture](architecture-global.png)

Regional gateways route mutations to the owning region for the relevant entity. Graph edges use a canonical pair owner; applications use the job owner. Replicated projections serve local reads when permitted. Failover requires a fenced ownership epoch and a replica meeting the chosen recovery policy. Acknowledged asynchronous cross-region replication can have nonzero data loss during a disaster; do not claim zero regional RPO without synchronous cross-region durability. Current authorization is required before returning sensitive content even during failover.

## 07 — Components

| Component | Responsibility | Component ID |
|---|---|---|
| Load balancer | Route healthy API replicas | CMP-001 |
| API gateway | Identity, quotas, routing | TBD |
| Profile service | Versioned fields and visibility | TBD |
| Graph service | Canonical connection state and follows | TBD |
| Content service | Posts, reactions, comments, audience | TBD |
| Job/application service | Job lifecycle and application transaction | TBD |
| Outbox/broker | Durable event propagation | TBD |
| Fan-out workers | Idempotent recipient projections | TBD |
| Feed service/ranker | Candidate merge and ordering | TBD |
| Search service | Member and job inverted indexes | TBD |
| Recommendation service | Eligible graph and skill candidates | TBD |
| Messaging service | Conversation log and access checks | TBD |
| Policy service | Current visibility and block decisions | TBD |
| Object store/CDN | Media and authorized attachments | TBD |

### Data model and invariants

| Record | Key and important fields |
|---|---|
| Profile | member_id; version, field_visibility, skills |
| Connection | sorted member pair; state, requester, version |
| Follow | follower_id, target_id; state |
| Post | post_id; author_id, audience, version, media_ref |
| Reaction | post_id, member_id; reaction_type |
| FeedRef | viewer_id, post_id; sort_key, source_version |
| Job | job_id; company_id, status, version |
| Application | job_id, applicant_id; résumé_version, status |
| ConversationMember | conversation_id, member_id; membership_state |
| Message | conversation_id, sequence; sender_id, body_ref |
| Outbox | event_id; entity_id, version, type |

A sorted connection pair prevents two independent records when both members send requests simultaneously. Acceptance is allowed only for the intended recipient of a pending request; a block overrides connection and follow eligibility. Adjacency lists are projections of canonical edges and may lag. A unique application key models one application per job and applicant; a future reapplication feature would require an explicit attempt identifier and policy. Job closure and application creation serialize at the job owner. Résumé versions are immutable snapshots selected by the applicant, not links to whatever résumé happens to be current later.

## 08 — Data Flow

See `data-flow.md` for sequence diagrams. The main API contracts are illustrative, not LinkedIn API endpoints.

| Endpoint | Contract |
|---|---|
| PATCH /profiles/me | Conditional version update |
| POST /connections | Idempotent request for canonical pair |
| POST /connections/{id}/accept | Authorized conditional transition |
| POST /posts | Durable post and outbox commit |
| GET /feed?cursor=... | Bounded authorized ranked page |
| GET /search?type=job&q=... | Filtered candidates with current checks |
| POST /jobs/{id}/applications | Idempotent open-job transaction |
| POST /conversations/{id}/messages | Membership check and durable append |

Post creation returns an ID after commit; the client may display its own post immediately from canonical storage. Fan-out is asynchronous. Feed retrieval merges materialized references and recent high-audience posts, removes duplicates, hydrates current content and checks policy before serialization. A cursor carries an opaque snapshot or ranking-session identifier and stable tie-breaker. If ranking changes between pages, duplicates or omissions are possible without snapshot semantics; use bounded session snapshots or explicitly document best-effort pagination.

For member search, retrieve candidate IDs from the index, batch-load current visibility and render only permitted fields. Do not expose raw index snippets before policy checks. For jobs, verify current open state at display and again during application commit. Search freshness cannot replace transactional validation. For messaging, append a unique client message ID under the conversation owner, assign sequence and publish a live hint; disconnected clients recover using the durable sequence. A successful send acknowledgment is not a read receipt.

## 09 — Failure Scenarios

| Failure | Recovery and invariant |
|---|---|
| API timeout after commit | Retry same scoped idempotency key; return existing result |
| Broker unavailable | Keep durable outbox; monitor oldest age |
| Worker crashes after insert | Replay hits unique feed key |
| Search index unavailable | Direct profile/job access remains available; search degraded |
| Ranker unavailable | Chronological ordering of authorized candidates |
| Policy unavailable | Fail closed for uncertain content |
| Job closes concurrently | Serialize closure and application; reject if closure wins |
| Graph projection lag | Canonical block and relationship checks override projection |
| Media processing fails | Keep upload pending or rejected; do not publish unsafe media |
| Region outage | Fence old writer; promote eligible replica; reconcile events |

An idempotency key must be scoped to actor and operation, and reuse with a different payload must be rejected. Keep keys for a documented retry window. An outbox relay can publish twice if it crashes after publication but before recording progress. This is expected under at-least-once transport. Version-aware consumers must not allow an older profile update to resurrect a deleted field. Tombstones must survive long enough to cover replay and backup restoration windows.

## 10 — Scaling

Partition profile data by member ID, graph canonical edges by pair hash, feed references by viewer, content by post ID, jobs and applications by job ID, and messages by conversation ID. Maintain secondary indexes for access patterns rather than requiring cross-shard scans. High-degree adjacency lists need bucketed pagination; avoid a single unbounded row. A popular job may require admission control and partitioned application storage, but the open/closed decision must remain serialized with application admission. A scalable implementation can issue admission epochs under the job owner and validate them at commit; this is more complex than a single-owner transaction and requires explicit correctness testing.

At 22,968 simulated attempts/s and 1,000 attempts/s per worker, minimum workers = 23. Propose 30 workers for 30,000 attempts/s, leaving 7,032/s spare. A 30-second total worker outage accumulates 689,040 attempts. With arrivals continuing, ideal recovery takes ceil(689,040 / 7,032) = 98 seconds. This excludes expiry, skew, database saturation and startup delay. Autoscaling should consider oldest queue age and downstream write capacity, not CPU alone.

Use separate search pools for member and job queries, limit expensive filters, and cache only policy-safe results. Recommendation generation can run periodically or on graph events, with bounded two-hop traversal and candidate caps. A two-hop search with degree 100 can inspect up to 10,000 paths before deduplication; high-degree accounts require sampling or capped expansion. Recommendations must not reveal hidden connections through explanations. Recruiter workloads need tenant-level fairness and role checks independent of query performance.

## 11 — Trade-offs

| Decision | Benefit | Cost / mitigation |
|---|---|---|
| Hybrid feed vs pure write | Avoid massive author fan-out | More read-time merge work |
| Canonical graph vs adjacency only | Clear mutual relationship invariant | Projection lag and extra storage |
| Async search vs synchronous indexing | Isolate writes from search outages | Stale candidates; recheck current state |
| Strong application transaction | Prevent invalid or duplicate submission | Hot job contention |
| Session feed snapshot | Stable pagination | Memory and expiry overhead |
| Field-level privacy | Fine-grained control | More policy evaluation |
| Home-region ownership | Avoid conflicting writers | Remote write latency |

Use simple chronological feeds first, then add ranking when there is evidence that it improves relevance. Ranking should not be treated as an authorization mechanism. A job recommendation is not a hiring decision; avoid inferring sensitive characteristics or using protected traits to rank candidates. Provide user controls and evaluate relevance, coverage and fairness with appropriate review. Search results can be eventually consistent, but access decisions must be current enough to enforce revocation. Prefer explicit failure over silently disclosing private data.

## 12 — Cost

| Item | Illustrative calculation | Monthly cost |
|---|---|---:|
| Media storage at year-end | 438,000 GB × $0.02 | $8,760.00 |
| Feed references | 483.84 GB × $0.10 | $48.38 |
| Fan-out workers | 30 × $0.08/hour × 730 | $1,752.00 |
| API replicas | 40 × $0.10/hour × 730 | $2,920.00 |
| Search nodes | 12 × $0.25/hour × 730 | $2,190.00 |
| Media egress | 100,000 GB × $0.05 | $5,000.00 |
| **Partial subtotal** | | **$20,670.38** |

Rates are hypothetical, not vendor quotes. Media storage is a year-end run rate under a 365-day retention model, not the first month's bill. API and search node counts and egress are independent illustrative budgets, not benchmark-derived sizing. Exclude graph and transactional databases, backups, messaging storage, index storage, moderation, cross-region traffic, support and taxes. Cost per thousand feed requests can be computed only after allocating shared expenses; dividing the entire subtotal by feed requests would misrepresent the cost of other features. Reduce cost through bounded feed retention, media lifecycle policies, batching and cache hit improvements, without weakening authorization or durability.

## 13 — Security

Authenticate users and service identities, enforce tenant/company roles, use TLS and encryption at rest, and rotate credentials. Apply object-level authorization to every profile field, job application, conversation and media request. Recruiter access must be scoped to authorized jobs and organizations; company membership alone does not grant access to every application. Audit hiring-data access and role changes. Use short-lived authorized attachment URLs and prevent public CDN caching of private résumés. A signed URL remains usable until expiry unless an additional revocation mechanism is used; choose short lifetimes and an authorization proxy where immediate revocation is required.

Protect against spam, impersonation, scraping and abusive outreach with quotas, reporting and moderation. Do not log résumé text, message bodies, credentials or full search queries containing personal information. Support deletion and visibility changes through canonical tombstones and projection cleanup. Restrict recommendation explanations to information the viewer may see. Sanitize rich text and validate upload type and size. Use synthetic data in learning simulations; no real member data or scraping is required. Privacy review and applicable employment/data-protection compliance require separate expert assessment.

## 14 — Observability

| Signal | Interpretation |
|---|---|
| Feed p95 and error rate | Interactive experience |
| Oldest outbox and fan-out age | Distribution freshness |
| Duplicate suppression rate | Replay behavior |
| Search index version lag | Discovery freshness |
| Policy denials and errors | Access enforcement health |
| Application conflict rate | Job lifecycle contention |
| Graph projection lag | Relationship freshness |
| Message append latency | Conversation durability |
| Replica lag and owner epoch | Failover readiness |
| Media processing failures | Upload pipeline health |

Trace requests using opaque IDs and propagate event IDs across consumers. Use histograms rather than averages for latency; separate dependency errors from client validation errors. Alert on sustained SLO burn, growing queue age and replication lag. Test synthetic profile visibility changes and job closure races in staging. A dashboard should distinguish accepted posts from distributed references and search-indexed versions. Monitor per-tenant resource consumption without placing personal identifiers in high-cardinality metric labels. Incident runbooks should name the canonical owner, replay procedure, rollback criteria and privacy escalation path.

## 15 — Simulation

See `simulation-spec.md` for the deterministic one-second model. Learners adjust post rate, ordinary-author fraction, recipients, worker capacity, duplicate rate, cache hit rate and dependency availability. The default model generates 20,880 unique references and 2,088 duplicate attempts per tick, with 30,000 attempts/s capacity. The queue is empty at baseline. Feed inspection counts are logical work estimates, not measured latency. A policy outage produces zero allowed candidates; ranker outage changes ordering mode only. The simulation does not model real graph topology, hiring decisions, search relevance or actual network behavior.

## 16 — Design Challenge

A company with one million followers publishes a job announcement while ordinary posts arrive at baseline. Pure write fan-out adds one million references. At 7,032 spare attempts/s, ideal additional drain time is ceil(1,000,000 / 7,032) = 143 seconds before duplicates. Explain how read-time merge avoids this burst, and how the feed still checks whether the job is open. Then simulate a 30-second worker outage and calculate recovery. Finally, describe how a concurrent job closure and application are serialized, and how a privacy change invalidates cached profile snippets. A strong answer identifies authoritative records, quantifies capacity, states failure behavior and avoids promising exactly-once transport.

## 17 — AI Interview

1. **Why use a canonical connection pair?** Prevent duplicate mutual edges and serialize state transitions.
2. **How do follows differ from connections?** Follows are directional; connections require mutual acceptance.
3. **Why hybrid fan-out?** Bound write amplification for high-degree authors while preserving fast ordinary reads.
4. **What happens when a post is deleted?** Canonical tombstone blocks display immediately when checked; projections clean up asynchronously.
5. **How do you avoid duplicate feed references?** Unique viewer/post key and idempotent consumer.
6. **How do you prevent applications to closed jobs?** Serialize open-state validation and application commit with closure.
7. **Why not trust search snippets?** Indexes can lag visibility changes; hydrate authorized fields.
8. **How do you recommend connections?** Bounded graph candidates, deduplication and current eligibility checks.
9. **How do you paginate a ranked feed?** Opaque cursor, stable tie-breaker and bounded snapshot or documented best effort.
10. **What does a message acknowledgment mean?** Durable append, not recipient reading.
11. **How do you recover a region?** Fence old owner, verify replica position and replay idempotently.
12. **How do you evaluate ranking?** Relevance and coverage metrics plus privacy and fairness review; no unsupported hiring inference.

## 18 — Architecture Score

### Proposed evaluation rubric

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | Required user journeys and constraints |
| Scalability | 15 | Traffic estimates, bottleneck analysis, scaling plan |
| Reliability | 15 | Failure handling, redundancy, recovery |
| Latency and performance | 10 | Feed and search paths, cache strategy, measured assumptions |
| Data design and consistency | 15 | Graph, application invariants, projection consistency |
| Security | 10 | Validation, abuse prevention, access control |
| Cost efficiency | 10 | Transparent cost model and assumptions |
| Trade-off justification | 10 | Alternatives and decision records |
| Observability and operations | 5 | Metrics, logs, traces, alerts |
| **Total** | **100** | |

### Scoring guidance

- 0: Missing or technically incorrect.
- 1: Mentioned without explanation.
- 2: Partially explained.
- 3: Correct and reasonably justified.
- 4: Detailed, measurable, and handles edge cases.

Weighted score = sum of (dimension score / 4 × dimension weight).

The score should be accompanied by evidence and reviewer comments; it should not be treated as an objective measure of architecture quality without human review.
