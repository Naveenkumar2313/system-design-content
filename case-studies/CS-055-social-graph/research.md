# CS-055 — Design Social Graph

> **Content status:** Educational reference design. This case proposes a distributed social graph architecture and does not claim to describe a named platform's private implementation. Capacity, latency, ranking, and privacy figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 55 in Category C: Social Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-055 |
| System name | Social Graph |
| Real-world reference | Instagram, Facebook, LinkedIn, X, and community networks are product examples, not asserted architectures |
| Category | Social Media |
| Category number | C |
| Case value | 55 |
| Difficulty | Intermediate |
| Short description | A distributed relationship system that stores heterogeneous users/entities and directed/undirected, weighted, and property edges; supports neighbors, mutual connections, friends-of-friends, paths, privacy, analytics, and recommendations. |
| Primary users | End users, relationship services, recommendation/search, moderation, operators |
| Key concepts | Directed/undirected/weighted/heterogeneous/property graph, adjacency, traversal, shortest path, centrality, partitions, cache, graph DB |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-09 |

### Scope and assumptions

- Nodes represent users, organizations, groups, pages, communities, or interests.
- Edges include follow, friend, block, membership, interaction, and professional relationship types.
- Public profile/relationship graph reads and private block/membership/friend relations are policy-filtered.
- Relationship state is authoritative in an edge store/graph service; recommendations and analytics are derived.
- Exact traversal latency/depth and graph database behavior vary by topology and implementation.
- All scale figures are illustrative assumptions.

---

## 01 — Story

User A asks for "people followed by both A and C", "friends of friends", or "shortest path to an organization". The Social Graph Service resolves user authorization/privacy, finds outgoing/incoming adjacency, and executes a bounded traversal.

For common direct-neighbor queries, a partitioned edge store/cache is often faster and simpler than a graph database. Multi-hop or mixed-type traversal uses a graph query engine, precomputed sets, or bounded distributed traversal. Blocks and privacy restrict the graph before a path or recommendation is returned.

### Actors

1. **Client:** Direct/mutual/path/recommendation request.
2. **API gateway/load balancer:** Auth, route, rate.
3. **Authentication/user:** Identity/profile.
4. **Social graph service:** Relationship and traversal API.
5. **Relationship management:** Create/delete/update edge.
6. **Privacy/blocking:** Visibility and restricted traversal.
7. **Traversal engine:** Neighborhood/path/common/set queries.
8. **Recommendation service:** Candidate generation/ranking.
9. **Graph storage:** Authoritative edge/node partition.
10. **Cache/read model:** Hot neighborhood/mutual/results.
11. **Analytics:** Centrality/components/embedding/events.
12. **Broker/monitoring:** Events and graph health.

### Core journey

1. Relationship event creates/removes a directed/undirected edge.
2. Graph service validates node/account/privacy/block.
3. Authoritative edge store and read model commit.
4. API queries direct neighbors or a bounded depth.
5. Privacy and block policy removes restricted nodes/edges.
6. Mutual/friends-of-friends uses intersection/traversal.
7. Shortest/path or group/interest query uses graph engine.
8. Recommendation service uses candidate graph features and ranking.
9. Cache/derived analytics consume graph events.

### Problem boundaries

This case covers graph modeling, storage, updates, traversal, mutual/FoF, paths, recommendations, partitioning, privacy, and analytics. It does not implement a specific social feed, follow UI, recommendation ML model, or named provider internals.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Create/update/remove nodes and relationships | Must |
| FR-02 | Support directed/undirected/weighted/property edges | Must |
| FR-03 | Query direct outgoing/incoming neighbors | Must |
| FR-04 | Find mutual connections/common groups | Must |
| FR-05 | Find friends of friends at bounded depth | Must |
| FR-06 | Find shortest or constrained paths | Should |
| FR-07 | Recommend connections based on graph/features | Should |
| FR-08 | Apply block/privacy restrictions | Must |
| FR-09 | Support relationship strength/interaction weights | Should |
| FR-10 | Deliver cursor-paginated traversal results | Must |
| FR-11 | Update graph in real time/outbox | Must |
| FR-12 | Expose graph analytics for batch jobs | Should |
| FR-13 | Support deletion/tombstone/audit | Must |
| FR-14 | Validate graph consistency and idempotency | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Direct-neighbor latency | Illustrative p95 < 100 ms warm |
| NFR-02 | Mutual/FoF latency | Illustrative p95 < 300 ms bounded depth |
| NFR-03 | Availability | 99.95% graph API |
| NFR-04 | Traversal consistency | Eventual or snapshot for analytics; privacy/current edge strongly checked |
| NFR-05 | Scale | Billions of users/edges |
| NFR-06 | Fault tolerance | Partition/outbox/replica and bounded fallback |
| NFR-07 | Security/privacy | Block/visibility/tenant policy |
| NFR-08 | Traversal bounds | Depth/node/page/timeout limits |
| NFR-09 | Storage | Directed adjacency and property/weight efficient |
| NFR-10 | Maintainability | Relationship types/backward-compatible schema |

### Out of scope

A complete recommendation ML platform, exact named provider graph architecture, global graph lockstep, or arbitrary graph algorithms with unbounded cluster cost.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 1 billion |
| Daily active users | 300 million |
| Average outgoing edges | 500 |
| Total edges | 500 billion |
| Relationship writes/day | 5 billion |
| Peak edge writes/s | 300,000 |
| Neighbor/mutual queries/day | 10 billion |
| Peak query RPS | 1 million |
| Typical traversal depth | 2 |
| Average neighbors/returned set | 500–1000 |

Calculations:

- 1 billion × 500 outgoing edges = 500 billion directed edges.
- `5 billion / 86,400 ≈ 57,870` writes/second average.
- A 5× peak is ≈289,350 writes/second.
- `10 billion / 86,400 ≈ 115,741` graph reads/second average.
- A 10× peak is ≈1.16 million RPS before cache amplifiers.
- Storing 500 billion edges requires partition, replicas, indexes, compression, and retirement; exact bytes depend on node/edge encodings.

### Sizing questions

- Directed versus bidirectional storage.
- Average degree distribution and celebrity hot nodes.
- Traversal depth and result limits.
- Graph DB vs SQL/adjacency partition.
- Privacy/block recomputation.
- Recommendation freshness and exact/approximate policy.

---

## 04 — Naive Architecture

### Simplest viable design

Store a row per relationship in a SQL table and perform joins for each traversal.

**Components**
- User table
- Relationship table
- Graph API

**Flow**
1. Create edge.
2. Query outgoing or incoming edges.
3. Recursively join rows for mutual/FoF.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

It is easy to explain and can work for small graphs, but recursive joins, hot celebrity nodes, duplicate edge state, global count, and traversal fan-out become expensive.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Hot celebrity node | Partition/cache overload | Partition edge lists/cache/backpressure |
| Friend-of-friend fan-out | Million-node work | Depth/page/timeout/pruned set |
| Matrix storage | Sparse graph waste | Adjacency/edge list |
| Graph database hot traversal | Latency/CPU | Read replicas/cache/materialized sets |
| Block/privacy leak | Unauthorized exposure | Policy at node/edge before response |
| Stale cache | Wrong relationship | Version/invalidation bounded stale |
| Event duplicate | Edge duplicate | Unique edge and idempotency |
| Directed/undirected ambiguity | Wrong query | Explicit relationship/type semantics |
| Relationship race | Accept/remove conflict | CAS/transaction/event |
| Shortest path explosion | CPU/memory | Bi-directional/depth/limit |
| Distributed partition | Cross-partition cost | Co-partition/adjacency routing |
| Analytics full scan | Serving outage | Offline/batch pipeline |

---

## 06 — Architecture Evolution

### Graph fundamentals

**Directed edge:** `A -> B`.

**Undirected edge:** `{A,B}` in mutual/friend model.

**Weighted edge:** `strength=0.82`.

**Bipartite graph:** users vs groups/pages.

**Heterogeneous graph:** user-follows-user, user-membership-group, page-owned-by-user.

**Property graph:** node/edge labels and properties.

**Degree:** number of incident edges.

**In-degree/out-degree:** incoming/outgoing directed edges.

**Neighborhood:** nodes reachable by a direct edge.

**Path:** sequence of connected nodes.

**Shortest path:** minimum edge/path-cost route.

**Connected component:** nodes connected in undirected projection.

**Clustering coefficient:** triangle density/local community.

**Centrality:** degree/between/close/PageRank-like importance.

### V1 — Relational edge table

Use `(source_id, target_id, relationship_type, properties, state)`. Query outgoing/incoming with indexes.

### V2 — Adjacency read model

Cache outgoing/incoming neighborhoods and mutual/intersection sets.

### V3 — Graph partition and traversal

Partition by node/tenant/hash and route requests; batch cross-partition results.

### V4 — Graph database/projection

Use graph engine for measured multi-hop and mixed-type traversal.

### V5 — Recommendation/analytics

Generate candidates, embeddings, centrality/components, and event streams.

### V6 — Privacy and regional scale

Apply block/privacy policy at each traversal step and replicate derived state with bounded freshness.

### Proposed evolved architecture

1. Relationship event writes authoritative edge store.
2. Graph service normalizes directed/undirected/type/property.
3. Privacy/block service authorizes visible traversal.
4. Direct-neighbor cache/read model answers simple queries.
5. Graph traversal engine handles bounded depth/path.
6. Mutual service intersects cached sets.
7. Recommendation service generates candidate IDs/features.
8. Analytics pipeline computes offline components/centrality/embeddings.
9. Broker propagates graph events to cache/recommendation.
10. Monitoring tracks partition, hop, timeout, and cache metrics.

### Modeling approaches

**Adjacency list**
- Good for outgoing/incoming neighbor retrieval.
- Works with a partitioned key per node.

**Adjacency matrix**
- Easy set algorithms.
- Sparse graphs waste storage and are rarely practical.

**Edge list**
- Simple storage/ingestion.
- Neighbor lookups need indexes/partitioning.

**Property graph**
- Node/edge labels/properties and relationship types.
- Good for heterogeneous social data.

**Relational hybrid**
- SQL/edge table authoritative.
- Cache/graph projection for traversal/recommendation.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes graph API/query traffic |
| TBD | Client | Relationship/profile/traversal UI |
| TBD | API Gateway | Auth/routing/rate |
| TBD | Authentication/Profile | Identity/profile |
| TBD | Social Graph Service | Edge and traversal API |
| TBD | Relationship Manager | Create/update/delete edges |
| TBD | Privacy/Blocking | Visibility, block, restricted edge |
| TBD | Traversal Engine | Neighbor/mutual/path/FoF |
| TBD | Mutual/Set Service | Intersections/precomputed sets |
| TBD | Recommendation | Candidate/feature/rank |
| TBD | Graph Store | Partitioned nodes/edges |
| TBD | SQL/Edge Store | Authoritative relationship state |
| TBD | Graph Database | Optional multi-hop/projection |
| TBD | Redis/Cache | Neighbor/mutual/candidate |
| TBD | Broker | Graph events |
| TBD | Analytics | Components/centrality/embedding |
| TBD | Monitoring/Audit | Health/privacy/latency |

### Interactions

- Relationship manager → edge store/outbox.
- Graph API → privacy → traversal/cache/graph DB.
- Mutual/recommendation → set/graph/event pipeline.
- Analytics → batch graph snapshots.
- Cache/broker → freshness/invalidation.

---

## 08 — Data Flow

### Flow A: Create/remove edge

1. API validates identity/relationship/block/privacy.
2. Relationship manager writes edge with unique `(source,target,type)`.
3. It writes event/outbox atomically.
4. Cache/graph projection updates neighbor/mutual sets.
5. Recommendation/analytics consume event.

### Flow B: Direct neighbors

1. Query asks incoming or outgoing neighbors.
2. Privacy/filter policy is applied.
3. Cache or edge partition returns bounded cursor.
4. Response includes direction/type/next cursor.

### Flow C: Mutual/friends-of-friends

1. Load/intersect each user's neighbor set.
2. Filter privacy/block/type.
3. Return bounded common nodes.
4. For FoF, traverse one more bounded hop and rank/dedup.

### Flow D: Shortest path

1. Validate source/target/allowed edge types/depth.
2. Run bidirectional or bounded Dijkstra/BFS depending weight.
3. Apply privacy at edge expansion.
4. Return path or no accessible path.

### Flow E: Recommendation

1. Get candidate source (mutual/FoF/interest/group).
2. Filter blocked/private/seen/relationship exists.
3. Rank candidate by feature/centrality/interaction.
4. Cache/version limited result.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Edge write failure | Transaction error | No success/outbox retry |
| Duplicate edge | Unique constraint | Idempotent state |
| Privacy cache stale | Version mismatch | Recheck authoritative policy |
| Hot celebrity | Partition/latency | Cache/paginate/partition |
| Traversal timeout | Hop/query limit | Partial or bounded response |
| Graph DB outage | Health/latency | SQL/adjacency/cache fallback |
| Partition split | Cross-partition metrics | Retry/coordinator/route |
| Block race | Edge/policy conflict | Current policy wins; invalidate |
| Event lag | Broker lag | Replay/refresh projection |
| Counter drift | Reconcile mismatch | Rebuild derived count |
| Recommendation stale | Feature freshness | Cache TTL/freshness/degraded |

---

## 10 — Scaling

- Partition adjacency by source node and maintain reverse index for incoming.
- Cache hot neighborhood/mutual sets.
- Bound depth, node expansion, result size, timeout.
- Use graph DB/projection for multi-hop, SQL/edge store for authority.
- Use batch analytics snapshots for centrality/components.
- Partition message broker and graph updates by node/tenant.
- Apply per-user and per-query traversal quotas.
- Shard graph cache and precompute exact/common set for hot profiles.

---

## 11 — Trade-Offs

| Choice | Benefit | Limitation |
|---|---|---|
| Adjacency list | Direct neighbor fast | Reverse index/partition |
| Matrix | Simple intersection | Sparse waste |
| Edge list | Flexible | Index/scan cost |
| SQL | Authoritative/transaction | Multi-hop |
| Graph DB | Multi-hop traversal | Operational/consistency |
| Exact traversal | Current | Expensive |
| Approximate | Fast | Accuracy/coverage |
| Precomputed mutual | Fast | Storage/invalidation |
| On-demand mutual | Fresh | Latency/cost |

### Required decision record

Document context, alternatives, selected model, privacy/traversal/cost, and revisit trigger.

---

## 12 — Cost

### Cost categories

Edge/node storage, indexes/replicas, graph DB/compute, cache, traversal API, broker, analytics, recommendation, monitoring.

### Estimation worksheet

Let:

- `U` = users
- `D` = average outgoing degree
- `E` = edges
- `Q` = traversal RPS
- `BytesPerEdge` = edge encoding/indexed bytes

`E = U × D`.

`storage ≈ E × BytesPerEdge × replica_factor`.

`traversal_load = Q × average_expanded_nodes × privacy_filter_cost`.

Graph DB/cache/analytics cost is capacity-specific and not a single global benchmark.

---

## 13 — Security

- Authenticate all graph operations.
- Apply block/privacy/tenant policy before and during traversal.
- Prevent node enumeration and relationship leakage.
- Authorize edge creation/deletion.
- Protect high-degree traversal with depth/node/query limits.
- Redact private relationships in logs and caches.
- Audit relationship/blocks/recommendation actions.
- Isolate tenant and graph partition.

---

## 14 — Observability

### Metrics

Neighbor query latency, traversal depth/node expansion, mutual/FoF latency, graph writes, edge partition hotness, cache hit, privacy denials, graph DB CPU, broker lag, recommendation latency, path timeout, and stale projection.

### Logs/traces

Propagate request/user/source/target/query/trace IDs. Redact private graph edges. Trace relationship, traversal, privacy, cache, graph DB, and recommendation.

### Alerts

- High traversal timeout/hop.
- Hot partition.
- Graph DB/edge store failure.
- Privacy policy mismatch.
- Cache stale.
- Broker lag.
- Recommendation stale/candidate leak.

---

## 15 — Simulation

### Learning objective

Demonstrate directed/undirected/weighted graph, mutual/FoF/path, block/privacy, cache, partition, graph event, and recommendation.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| users | Users | Slider | 1000000000 | 1000 | 10000000000 |
| average_out_degree | Out degree | Slider | 500 | 0 | 100000 |
| traversal_depth | Traversal depth | Slider | 2 | 1 | 10 |
| graph_query_rps | Graph query RPS | Slider | 1000000 | 1 | 100000000 |
| edge_writes_per_second | Edge writes/s | Slider | 300000 | 1 | 5000000 |
| cache_hit_ratio | Cache hit | Slider | 0.90 | 0 | 1 |
| privacy_filter_ratio | Privacy-filter ratio | Slider | 0.05 | 0 | 1 |
| graph_partition_count | Partitions | Slider | 1024 | 1 | 100000 |

### Required scenarios

1. Directed follow edge.
2. Undirected friendship.
3. Weighted interaction.
4. Mutual/FoF.
5. Shortest path.
6. Block/privacy.
7. Hot celebrity.
8. Partition split.
9. Cache stale.
10. Graph event replay.
11. Recommendation candidate set.
12. Traversal timeout.

### Acceptance checks

- Block/privacy removes restricted nodes/edges.
- Traversal depth and node limits hold.
- Cache stale cannot bypass authorization.
- Mutual set has no duplicate nodes.
- Event replay converges projections.
- Simulation values are estimates.

---

## 16 — Design Challenge

Build a billion-node social graph with direct/mutual/second-degree traversal, privacy/block, and bounded recommendations.

**Requirements**
- Node/edge/property model.
- SQL/adjacency/graph projection.
- Partition/cache/traversal.
- Mutual/FoF/path.
- Privacy/block/analytics.
- Event/recommendation.
- Failure/cost/observability.

**Learner deliverables**
1. Requirements/capacity.
2. Graph model/diagrams.
3. Architecture/data flow.
4. Storage/partition/cache.
5. Traversal/mutual/path.
6. Privacy/recommendation.
7. Failure/cost/observability.
8. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Node vs edge? | Node entity, edge relationship |
| Q02 | Beginner | Directed vs undirected? | One-way vs symmetric relation |
| Q03 | Intermediate | Adjacency vs matrix? | Sparse practical vs dense waste |
| Q04 | Intermediate | How are mutuals found? | Neighbor set intersection |
| Q05 | Intermediate | How are blocks applied? | Filter node/edge before/between expansion |
| Q06 | Intermediate | Why cache graphs? | Direct hot adjacency/mutual |
| Q07 | Advanced | How are shortest paths bounded? | Depth/timeout/partition/BFS |
| Q08 | Advanced | SQL vs graph DB? | Initial SQL, graph for traversal |
| Q09 | Advanced | How are hot nodes partitioned? | Read/cache/partition or dedicated index |
| Q10 | Advanced | How are graph updates consistent? | Edge unique/transaction/outbox/projection |
| Q11 | Advanced | How is privacy checked in traversal? | Policy before expansion and result |
| Q12 | Advanced | How are recommendations generated? | Candidate graph/features/ranking |
| Q13 | Advanced | How is a graph event replayed? | Idempotent projection |
| Q14 | Advanced | What is centrality used for? | Importance/influence approximation |
| Q15 | Advanced | How is eventual consistency bounded? | TTL/feature version/snapshot |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Users, edges, queries |
| Graph fundamentals | 15 | Directed/weighted/property/traversal |
| Storage/partition | 20 | SQL, adjacency, graph, cache |
| Traversal/mutual/path | 20 | FoF, shortest, bounded |
| Privacy/recommendation | 15 | Block, visibility, candidate/rank |
| Reliability/events | 10 | Outbox, replay, failover |
| Observability/cost | 10 | Metrics, cost, alerts |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
