# CS-057 — Design Hashtag Search

> **Content status:** Educational reference design. This case proposes a scalable hashtag discovery/search platform and does not claim to describe a named provider's private architecture or ranking formula.
>
> **Source alignment:** The catalogue identifies this as Case 57 in Category C: Social Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-057 |
| System name | Hashtag Search |
| Real-world reference | Instagram/X-style hashtag search and exploration are product examples, not asserted architectures |
| Category | Social Media |
| Category number | C |
| Case number | 57 |
| Difficulty | Intermediate |
| Short description | A real-time hashtag indexing and search platform that extracts/normalizes hashtags, maintains inverted indexes and posting lists, ranks recent/popular posts, supplies autocomplete, and handles deletion/privacy/index freshness. |
| Primary users | End users, creators, moderators, search/ranking teams, operators |
| Key concepts | Hashtag extraction, normalization, inverted index, posting lists, exact/prefix search, ranking, cache, index freshness |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-09 |

### Scope and assumptions

- Posts can contain multiple hashtags.
- Hashtag matching is exact after canonical normalization; prefix search uses a separate autocomplete/trie/index.
- Search results return permitted posts by relevance/popularity/recentness and region/language/privacy.
- Deleted/hidden posts are removed or filtered by authorization/index lifecycle.
- Search indexes are eventually consistent with post creation and deletion.
- Trend/popularity counters differ from hashtag search and are described as an adjacent signal.

---

## 01 — Story

A user types `#mach` and expects suggestions such as `#machinelearning`, `#machinevision`, and `#machineshop`. The search system normalizes the prefix and queries an autocomplete index or trie. When the user searches `#machinelearning`, the system resolves the canonical hashtag ID and opens posting lists containing eligible post IDs.

The ranking service merges recent/popular signals, privacy/filter policy, language/location, and user context to return a page. Post metadata service hydrates posts from cache/database.

For a newly created post, the post service stores the post and event/outbox; extraction identifies hashtags, normalization canonicalizes them, and a stream/indexer updates the inverted index and usage counters.

### Actors

1. **Client:** Search, autocomplete, hashtag pages, infinite scroll.
2. **API gateway/load balancer:** Auth/routing/rate.
3. **Post service:** Stores posts and privacy/status.
4. **Hashtag extractor/normalizer:** Finds/canonicalizes hashtags.
5. **Event broker:** Post/hashtag create/delete/update event.
6. **Stream/indexing service:** Updates search and popularity state.
7. **Search engine/index:** Inverted hashtag/post index.
8. **Autocomplete:** Prefix/trie/edge n-grams.
9. **Ranking service:** Recent/popular/relevance.
10. **Metadata/cache:** Hashtag usage, description, page, posts.
11. **Moderation/privacy:** Hide/remove/sensitive filtering.
12. **Monitoring:** Lag, query, freshness, cache, index health.

### Core journey

1. User creates post with hashtags.
2. Post service validates/stores post and publishes event/outbox.
3. Extractor/normalizer emits canonical hashtag references.
4. Stream/indexer updates hashtag metadata/posting lists and usage counters.
5. Search engine indexes post/hashtag privacy/ranking fields.
6. User searches hashtag/prefix.
7. Hashtag service resolves canonical ID/autocomplete.
8. Ranking/query merges posting lists by recency/popularity.
9. Post hydration applies privacy/delete/filter and cache.

### Problem boundaries

The case covers extraction, normalization, autocomplete, inverted indexes, posting lists, rankings, privacy/deletion, freshness, cache, and scale. It does not implement full natural-language search, social graph, trend ranking, or named provider internals.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Extract/deduplicate hashtags from post text | Must |
| FR-02 | Normalize/canonicalize case/punctuation/Unicode | Must |
| FR-03 | Search exact hashtags and return eligible posts | Must |
| FR-04 | Prefix autocomplete and related hashtags | Must |
| FR-05 | Recent/popular ranking modes | Must |
| FR-06 | Filter language/location/time/privacy where supported | Should |
| FR-07 | Paginate/infinite-scroll stable results | Must |
| FR-08 | Show usage count/popular metadata | Should |
| FR-09 | Remove deleted/hidden posts from search | Must |
| FR-10 | Support multiple hashtags/post | Must |
| FR-11 | Update hashtag index after post edit/delete | Must |
| FR-12 | Suggest trending/related hashtags | Should |
| FR-13 | Search history optionally for user | Should |
| FR-14 | Abuse/moderation/privacy controls | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Search latency | Illustrative p95 < 200 ms warm |
| NFR-02 | Autocomplete latency | Illustrative p95 < 100 ms |
| NFR-03 | Availability | 99.95% search API |
| NFR-04 | Index freshness | Illustrative p95 under 60 seconds for normal posts |
| NFR-05 | Scale | Millions of posts/day and billions of references |
| NFR-06 | Consistency | Eventual index freshness; deleted/hidden policy fail closed |
| NFR-07 | Privacy | Post visibility and block/restrict filters |
| NFR-08 | Unicode | Canonical NFC/lowercase/script rules |
| NFR-09 | Throughput | Ingest/index/read independently scale |
| NFR-10 | Cost | Cache hot hashtags and compact posting lists |

### Out of scope

General NLP search, full social graph, private provider architecture, account search, and exact trend formula.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Daily active users | 300 million |
| Posts/day | 100 million |
| Average hashtags/post | 2 |
| Hashtag references/day | 200 million |
| Search requests/day | 1 billion |
| Peak search RPS | 500,000 |
| Average posting list size | 100,000 |
| Unique hashtags | 100 million |
| Event update lag target | 60 seconds p95 |

Calculations:

- `100 million × 2 = 200 million` hashtag references/day.
- `200 million / 86,400 ≈ 2315` reference events/second average.
- `1 billion / 86,400 ≈ 11,574` search RPS average.
- A 50× burst assumption yields ~578,704 search RPS peak.
- Posting lists at 100,000 post IDs × 8 bytes = 800 KiB/hashtag before metadata/replica/compression.
- 100 million hashtags × 100 KB ≈ 9.31 TiB plain posting-list state before indexes/replicas/recency structures.

### Sizing questions

- Exact/alias normalization.
- List size by hashtag popularity.
- Recent/popular index structures.
- Regional/language/visibility filters.
- Search cache hit.
- Index retention/deletion.

---

## 04 — Naive Architecture

### Simplest viable design

Store posts in SQL with `text`; search for `%#tag%` using a LIKE query.

**Components**
- Post API/database
- Search API

**Flow**
1. Client searches text.
2. SQL scans posts and matches substring.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

The design is understandable but cannot scale due to table scans, case/Unicode normalization, indexing, ranking, hot hashtags, deletion, popularity, and autocomplete.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| LIKE scan | Slow/CPU | Inverted index/posting list |
| Case/Unicode | Split/incorrect match | Canonical normalize |
| Duplicate hashtag | Duplicate references | Unique hashtag/post mapping |
| Viral posting list | Memory/list latency | Partition/shard/rank index |
| Deleted post | Stale result | Tombstone/filter/refresh |
| Private post | Unauthorized result | Permission filter/index/authoritative check |
| Hot hashtag cache | Redis/hot key | Sharding/TTL/replica |
| Autocomplete stale | Poor suggestions | Prefix trie/edge n-grams |
| Recent vs popular | Wrong result mode | Separate indexes/rank |
| Event ordering | Missing/duplicate refs | Event ID/outbox/checkpoint |
| Index lag | Missing post | Visibility lag and retry |
| Trending spam | Unsafe suggestions | Moderation/spam/rank filter |

---

## 06 — Architecture Evolution

### V1 — SQL text search

PostgreSQL text/LIKE. Simple but not hashtag scale.

### V2 — Hashtag table and posting list

Canonical hashtag ID maps to post IDs.

### V3 — Inverted search index

Search engine indexes hashtag/post/time/popularity/privacy fields.

### V4 — Recent/popular ranking

Separate recency and engagement indexes or scores.

### V5 — Prefix autocomplete

Trie/prefix or search-suggestion index.

### V6 — Sharding/cache/moderation

Partition by hashtag, cache hot pages, filter deleted/private/spam.

### Proposed evolved architecture

1. Post service stores post and publishes outbox event.
2. Extraction service identifies hashtag spans.
3. Normalizer canonicalizes case/Unicode/punctuation.
4. Hashtag metadata service creates/updates canonical hashtag ID.
5. Indexer writes hashtag-to-post posting list/search document.
6. Usage/popularity counters update.
7. Search service resolves exact/prefix.
8. Ranking merges recency/popularity and filters privacy/delete/moderation.
9. Cache stores hot hashtag metadata/post pages/autocomplete.
10. Search index/read model is replayable after lag/failure.

### Hashtag normalization

Example:

```text
"#MachineLearning" -> "machinelearning"
"#machine_learning" -> "machinelearning" or documented alias
"＃MachineLearning" -> normalized hash + NFC/lowercase
```

Normalization must be product-specific and not split unrelated scripts. Emoji/multilingual punctuation may remain in the canonical model. Invalid hashtags are rejected or normalized according to policy.

### Inverted index

```text
machinelearning -> [post_10, post_12, post_19, ...]
travel -> [post_12, post_50, ...]
```

Each posting entry contains post ID, created time, engagement score, language/location/privacy fields, and visibility tombstone/version.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes search/API traffic |
| TBD | Client | Search/autocomplete/results |
| TBD | API Gateway | Auth/rate/routing |
| TBD | Post Service | Create/delete/edit source post |
| TBD | Hashtag Extraction | Detect hashtag spans |
| TBD | Normalization | Canonical hashtag |
| TBD | Event Ingestion/Broker | Durable post/hashtag events |
| TBD | Stream/Indexer | Update index/posting |
| TBD | Search Engine | Exact/prefix/rank/filter |
| TBD | Hashtag Metadata | Usage/name/description/privacy |
| TBD | Ranking | Recent/popular/relevance |
| TBD | Autocomplete | Prefix/trie/suggestion |
| TBD | Cache | Hot result/metadata |
| TBD | Primary DB | Post/hashtag metadata |
| TBD | Search Storage | Posting/inverted index |
| TBD | Moderation | Hide/spam/blocked topics |
| TBD | Monitoring | Lag/query/index/health |

### Interactions

- Post service/outbox → broker → extraction/normalization/indexer.
- Search API → autocomplete/search engine/ranking/cache.
- Search engine → primary/visibility/moderation metadata.
- Indexer → search storage/metadata/cache invalidation.

---

## 08 — Data Flow

### Post creation

1. Post is validated/stored.
2. Extraction identifies raw hashtag spans.
3. Normalizer creates canonical IDs.
4. Post outbox publishes add/post/hashtags event.
5. Stream deduplicates and indexes posting entries.
6. Metadata counter increases.
7. Cache invalidates hashtag recent/popular pages.

### Search query

1. User submits normalized hashtag query.
2. Autocomplete resolves prefix if needed.
3. Hashtag ID and query mode are selected.
4. Search engine opens recent/popular posting lists.
5. Privacy/moderation/delete filters apply.
6. Ranking returns post IDs/cursors.
7. Post hydration/cache returns rendered posts.

### Delete/edit

1. Post delete/edit event reaches indexer.
2. Removed hashtags are deleted from old posting lists.
3. Added hashtags are inserted.
4. Tombstones prevent stale ranking.
5. Hot cache invalidates affected hashtag pages.

### Example index

```text
hashtag_id: machinelearning
  recent_posting_list: [post_900, post_120, post_77]
  popular_posting_list: [post_77(score=982), post_120(score=810)]
```

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Broker outage | Publish/lag/error | Outbox/retry/replay |
| Extractor failure | Job/parse health | Retry/dlq |
| Index lag | Freshness metric | Expose stale indicator/replay |
| Search engine outage | Query error/health | Cache/replica/fallback |
| Duplicate hashtag | Unique/merge conflict | Canonical ID/dedup |
| Deleted post stale | Delete event lag | Tombstone filter |
| Private post leak | Authorization mismatch | Fail closed/hide |
| Hot hashtag list | QPS/latency | Partition/cache/replicas |
| Cache stale | Version mismatch | Invalidate/refresh |
| Unicode normalization drift | Index mismatch | Reprocess canonicalization |
| Spam hashtag | Abuse/moderation | Quarantine/demote |

---

## 10 — Scaling

- Partition posting lists by hashtag and time/popularity.
- Cache hot hashtag metadata/post pages/autocomplete.
- Separate exact and prefix/autocomplete indexes.
- Separate recent/popular indexes.
- Shard search engine by hashtag/post partition.
- Scale indexing stream independent of search.
- Replicate read nodes and use cursor pagination.
- Replay from broker/checkpoint for index rebuild.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| SQL text LIKE | Simple | No scale |
| Inverted index | Fast exact search | Index freshness/storage |
| Trie | Fast prefix | Memory |
| Edge n-gram | Flexible prefix | Index size |
| Recent list | Fresh | Less engagement ranking |
| Popular list | Quality | Scoring/update cost |
| Offset | Simple | Drift/deep cost |
| Cursor | Stable | Key set complexity |
| Sync indexing | Fresh | Write latency |
| Async indexing | Fast post write | Temporary lag |

### Required decision record

Document context, alternatives, selected design, privacy/freshness/cost consequences, revisit trigger.

---

## 12 — Cost

### Cost categories

API/search/index compute, posting-list storage, cache, broker, indexing/stream, primary DB, moderation, monitoring, analytics, and region replication.

### Estimation worksheet

Let:

- `P` = posts/day
- `H` = hashtags/post
- `S` = search RPS
- `BytesPosting` = average posting-entry bytes

`references/day = P × H`

`index_bytes/day ≈ references/day × BytesPosting × retention_factor`

`monthly_search_cost = query_compute + index_storage + cache + indexing/broker + replicas`

---

## 13 — Security

- Authenticate search/create/index API as policy requires.
- Apply private/blocked/deleted post visibility.
- Normalize and validate malicious/oversized hashtags.
- Prevent Unicode/case tricks from bypassing canonicalization/moderation.
- Secure broker/index/admin API.
- Rate-limit search/autocomplete/index writes.
- Redact private post metadata.
- Audit moderator/hashtag removal and index rebuild.

---

## 14 — Observability

### Metrics

Search RPS/latency, autocomplete latency, index lag, posting-list size, cache hit, exact/prefix miss, deleted/hidden filter, indexing failure, broker lag, hashtag usage, and popularity updates.

### Logs/traces

Trace query/hashtag/post/index/event IDs. Redact private post text/user IDs. Log canonical hashtag, sort mode, page, and policy filter.

### Alerts

- Index lag.
- Search p95/error.
- Hot hashtag partition.
- Broker/index failure.
- Privacy-filter mismatch.
- Autocomplete stale.
- Cache hit collapse.

---

## 15 — Simulation

### Learning objective

Demonstrate extraction/normalization, exact/prefix search, inverted indexes, posting ranking, cursor pagination, deletion/privacy, cache, hot hashtags, and index lag.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| posts_per_day | Posts/day | Slider | 100000000 | 1 | 1000000000 |
| hashtags_per_post | Hashtags/post | Slider | 2 | 0 | 100 |
| search_requests_per_second | Search RPS | Slider | 11574 | 1 | 10000000 |
| unique_hashtags | Unique hashtags | Slider | 100000000 | 1000 | 1000000000 |
| index_lag_seconds | Index lag | Slider | 60 | 0 | 3600 |
| cache_hit_ratio | Cache hit | Slider | 0.90 | 0 | 1 |
| hot_hashtag_share | Hot hashtag share | Slider | 0.01 | 0 | 1 |
| delete_event_probability | Delete event probability | Slider | 0.01 | 0 | 1 |

### Required scenarios

1. Exact hashtag and prefix autocomplete.
2. Multiple hashtags/post.
3. Unicode/case normalization.
4. Recent/popular ranking.
5. Deleted/private post filtering.
6. Hot hashtag posting list.
7. Index lag.
8. Search cache stale.
9. Pagination stability.
10. Duplicate hashtag extraction.
11. Broker retry.
12. Reindex rebuild.

### Acceptance checks

- Canonical hashtag resolves exact matches.
- Prefix autocomplete does not leak moderated hashtags.
- Deleted/private posts absent.
- Duplicate post-hashtag relation no duplicate.
- Cursor stable under insertion.
- Index lag visible and bounded.

---

## 16 — Design Challenge

Build a hashtag search platform for 300 million DAU, 100 million posts/day, 200 million hashtag references/day, and 1 billion search requests/day.

**Requirements**
- Extraction/normalization.
- Exact/prefix search.
- Recent/popular ranking.
- Inverted posting/index.
- Cache/privacy/delete.
- Index lag/rebuild.
- Autocomplete/multilingual.

**Learner deliverables**
1. Requirements/capacity.
2. Architecture/data flow.
3. Hashtag extraction/index.
4. Search/ranking/pagination.
5. Autocomplete.
6. Delete/privacy.
7. Cache/index/failure.
8. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | What is a hashtag posting list? | Hashtag maps to post IDs |
| Q02 | Beginner | Exact vs prefix? | Canonical exact vs autocomplete prefix |
| Q03 | Intermediate | How are Unicode hashtags normalized? | NFC/case/punctuation/alias policy |
| Q04 | Intermediate | How is stale deletion handled? | Tombstone/filter/reindex |
| Q05 | Intermediate | How is recent/popular ranking? | Separate score/list or combined rank |
| Q06 | Intermediate | Why cursor pagination? | Stable under insert |
| Q07 | Advanced | How are hot hashtags sharded? | Time/hash/partition/read replica |
| Q08 | Advanced | How are index updates replayed? | Outbox/broker/checkpoint |
| Q09 | Advanced | How is duplicate hashtag prevented? | Canonical ID/unique mapping |
| Q10 | Advanced | How is private post filtered? | Index policy/authoritative visibility |
| Q11 | Advanced | Trie vs n-gram? | Memory vs flexible prefix |
| Q12 | Advanced | How is index lag exposed? | Search freshness/version |
| Q13 | Advanced | How are related hashtags found? | Co-occurrence graph/vector |
| Q14 | Advanced | How are moderators applied? | Canonical/topic hide/quarantine |
| Q15 | Advanced | How is trending different? | Hashtag search finds association, trending detects growth |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Posts, references, queries |
| Extraction/normalization | 15 | Unicode, duplicate, canonical |
| Index/search | 20 | Posting list, exact/prefix, rank |
| Freshness/privacy/delete | 15 | Outbox, tombstone, visibility |
| Scaling/cache | 15 | Hot hashtag, partition, replicas |
| Moderation/observability | 15 | Spam, policy, metrics |
| Cost/trade-offs | 10 | Storage, cache, index |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
