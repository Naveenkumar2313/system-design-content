# CS-056 — Design Trending Topics System

> **Content status:** Educational reference design. This case proposes a real-time trending detection platform and does not claim to describe a named product's private architecture or ranking formula.
>
> **Source alignment:** The catalogue identifies this as Case 56 in Category C: Social Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-056 |
| System name | Trending Topics System |
| Real-world reference | X-style hashtags, Instagram topics, Reddit discussions, Google Trends, and news trends are product examples |
| Category | Social Media |
| Category number | C |
| Case number | 56 |
| Difficulty | Intermediate |
| Short description | A near-real-time stream-processing system that extracts and normalizes topics, measures popularity and velocity across geographic/language/category windows, filters manipulation, ranks Top-K trends, and serves personalized or global lists. |
| Primary users | Platform users, editors/moderators, ranking/analytics teams, operators |
| Key concepts | Event time, tumbling/sliding windows, velocity/acceleration, normalization, Count-Min Sketch, Top-K, spam, geographic trends |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-09 |

### Scope and assumptions

- User posts, comments, hashtags, searches, shares, likes, and eligible interactions create topic events.
- A topic is normalized across capitalization, punctuation, hashtag/keyword aliases, language, and category.
- Popularity is absolute volume; velocity is volume growth over a baseline; acceleration is change in velocity.
- Trending windows include 5-minute, 15-minute, 1-hour, and 24-hour horizons.
- Geography/language/category and personalization are separate dimensions.
- Spam/manipulation, moderation, stale windows, and event-time lateness are explicitly considered.
- All figures are illustrative assumptions.

---

## 01 — Story

A large conversation suddenly mentions a new product launch. Individual posts enter a broker through the content event pipeline. Extraction identifies hashtags, entities, and keywords; normalization merges aliases and language variants.

Stream processors maintain independent tumbling/sliding windows for global, country, city, category, and language dimensions. A scoring engine compares current activity to historical and moving baselines, producing a trend score that rewards velocity and acceleration while constraining spam and low-quality burst patterns.

A ranking service computes bounded Top-K lists and writes them to Redis and historical storage. A query API returns global, regional, category, language, or personalized trends. Personalized trends remain a separate ranking layer and must not silently replace global moderation and policy decisions.

### Actors

1. **Clients:** Request trends and view/browse topic metadata.
2. **Content ingestion:** Validates post/search/interaction events.
3. **Topic extraction:** Hashtags, entities, keywords, language.
4. **Text normalization:** Case, punctuation, aliases, canonical topic.
5. **Spam/bot detector:** Coordinated manipulation and quality score.
6. **Message broker:** Durable event fan-out/replay.
7. **Stream processor:** Time windows and approximate/exact aggregations.
8. **Trend scoring:** Popularity, velocity, acceleration, trust, and decay.
9. **Ranking service:** Global/regional/category/language Top-K.
10. **Personalization:** Viewer-specific ranking.
11. **Redis/cache:** Low-latency current trends.
12. **Historical store:** Time-series, audit, and backtest.
13. **Trend moderation:** Sensitive topic and policy controls.

### Core journey

1. A post/search/share/reaction emits a topic event.
2. Ingestion validates event time and source.
3. Broker stores/replays event.
4. Extraction and normalization emit canonical topic events.
5. Spam/bot policy adjusts trust/weight.
6. Stream processors aggregate windows and dimensions.
7. Scoring compares current rate against baseline.
8. Ranking computes Top-K global/regional/category/language lists.
9. Trend query reads cache/historical data.
10. Moderation removes/quarantines policy-violating topics.
11. Historical pipeline snapshots trend state for analysis.

### Problem boundaries

This case covers ingestion, extraction, normalization, windows, trend score, ranking, geographic/language/category personalization, spam/moderation, cache/history, replay, and observability. It does not implement NLP model training, search indexing, social graph, or private named-platform ranking formulas.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Extract hashtags/entities/keywords/topics from eligible content | Must |
| FR-02 | Normalize capitalization/punctuation/aliases | Must |
| FR-03 | Count post/search/share/reaction topic events | Must |
| FR-04 | Assign event-time topic windows | Must |
| FR-05 | Compute popularity/velocity/acceleration trend score | Must |
| FR-06 | Rank global and regional/category/language Top-K | Must |
| FR-07 | Expose 5m/15m/1h/24h trending windows | Must |
| FR-08 | Identify emerging topics | Should |
| FR-09 | Personalized ranking behind policy constraints | Should |
| FR-10 | Detect coordinated spam/bot manipulation | Must |
| FR-11 | Moderate/quarantine inappropriate topics | Must |
| FR-12 | Store historical trend snapshots | Must |
| FR-13 | Search and return topic metadata/discussions | Should |
| FR-14 | Replay/recompute after pipeline correction | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Near-real-time update | Illustrative p95 < 30 seconds for eligible global trends |
| NFR-02 | Availability | 99.95% trending query API |
| NFR-03 | Ingestion throughput | Horizontally scale event/stream processing |
| NFR-04 | Accuracy | Documented approximation/error where sketches/hashes used |
| NFR-05 | Determinism | Event-time and replay produce repeatable score result |
| NFR-06 | Fault tolerance | Broker replay/outbox/checkpoint and idempotent worker |
| NFR-07 | Moderation | Policy-violating topics never enter public rank |
| NFR-08 | Privacy | Personalized trends use permitted features only |
| NFR-09 | Storage | Cost-tier hot/warm/cold trend history |
| NFR-10 | Explainability | Store component scores/window/version for audit |

### Out of scope

A complete NLP model, social graph, content moderation engine, search index, private ranking formula, or named product architecture.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Daily active users | 300 million |
| Posts/day | 100 million |
| Average topics/post | 2 |
| Other interaction events/day | 10 billion |
| Topic-bearing eligible event ratio | 20% |
| Base topic events/day | 2.4 billion |
| Unique topics | 100 million |
| Trending query RPS | 50,000 |
| Trend update frequency | 5–60 seconds |
| Historical snapshot retention | 1–5 years |

Topic events:

- 100 million posts × 2 topics = 200 million post topic candidates/day.
- Eligible 20% of 10 billion interaction events = 2 billion additional? This illustrative model should avoid double counting.
- Use 2.4 billion/day as explicit combined teaching assumption.
- `2.4 billion / 86,400 ≈ 27,778` topic events/second average.
- A 10× peak gives ≈277,780 topic events/second.
- 100 million unique topics require dictionaries/hash maps, TTL, and approximate global Top-K strategies.

### Capacity implications

- Broker partitions by canonical topic hash/time dimension.
- Sliding-window state is largest for high-cardinality region/topic combinations.
- Count-Min Sketch reduces memory but introduces approximate counts.
- Exact counters may be used for Top-K after candidate filtering.
- Hot country/category/language partitions need isolation.
- Historical storage is based on snapshots/topic aggregates, not every raw event.

### Sizing questions

- Event type weights and bot/spam filtering.
- Window lengths and late-data tolerance.
- Regional/language/category cardinality.
- Personalized feature source.
- Historical resolution/retention.
- Approximation error and Top-K count.

---

## 04 — Naive Architecture

### Simplest viable design

Count all hashtags in SQL every minute and sort descending.

**Components**
- Content events
- SQL count table
- Cron/ranking job
- Query API

**Flow**
1. Increment a global topic count.
2. Sort by count.
3. Return highest totals.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

It identifies popular topics but cannot distinguish sustained popularity from a rapid emerging spike, region/language windows, lateness, spam, or low-latency updates.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| All-time totals dominate | Slow trends | Sliding time windows |
| New vs established topic | Established always wins | Baseline/velocity/acceleration |
| High-cardinality topics | Memory/broker cost | Sketch/candidate/TTL |
| Coordinated spam | False trend | Spam/bot/account/velocity policy |
| Late/out-of-order event | Incorrect window | Event-time watermarks/allowed lateness |
| Duplicate event | Inflated score | Event ID/dedup |
| Geographic mixing | Inaccurate local trends | Region partition |
| Language aliases | Split score | Canonical normalization |
| Cache stale | Old ranking | TTL/stream update |
| Topic moderation | Unsafe trend | Policy filter before public rank |
| Time-zone/window drift | Inconsistent | Explicit UTC/window boundaries |
| Top-K memory | Expensive exact list | Redis sorted sets/heap/candidate |
| Historical raw storage | Cost | Aggregate snapshot tier |
| Personalized leakage | Privacy/safety | Feature policy and cache isolation |

---

## 06 — Architecture Evolution

### V1 — Global exact counts

Count hashtags in SQL over a fixed period. Simple but stale and globally biased.

### V2 — Windowed stream aggregation

Kafka/Flink/Streams calculate tumbling/sliding window counts with event-time.

### V3 — Velocity and acceleration

Compare current window to historical baseline and measure growth/acceleration.

### V4 — Top-K and dimensions

Maintain global/regional/language/category Top-K; split cache and state by dimension.

### V5 — Spam/moderation/privacy

Apply trust, coordinated-activity, bot, content, and language moderation before rank.

### V6 — Personalized and historical

Personalize safe topic candidates while keeping global baselines and historical snapshots.

### Proposed evolved architecture

1. Content/search/interaction emits eligible event.
2. Collection validates event/source/time/id.
3. Broker partitions event by topic/dimension.
4. Extraction/normalization produces canonical topics.
5. Spam detector assigns trust/weight.
6. Stream processor maintains watermarked windows.
7. Score engine calculates popularity/velocity/acceleration.
8. Ranker computes Top-K per dimension.
9. Redis/cache publishes lists.
10. Historical store snapshots aggregated trends.
11. Moderation removes/quarantines policy topic.
12. Query API returns global/regional/category/language/personalized results.

### Trend scoring

A practical normalized score is:

`trend_score = w1 × normalized_popularity + w2 × normalized_velocity + w3 × normalized_acceleration + w4 × trust - w5 × spam/moderation_risk`

Example dimensions:

- `popularity = current_mentions`
- `velocity = (current_mentions - baseline_mentions) / baseline_mentions`
- `acceleration = current_velocity - previous_velocity`

Weights and formulas are implementation-specific and must be backtested. Avoid a public exact formula that claims private product accuracy.

### Window model

**Tumbling**
- Fixed non-overlapping windows.
- Simple and efficient.
- Boundary spikes may move into one window.

**Sliding**
- Overlapping continuous windows.
- Smoother trend updates.
- More state and late-data complexity.

**Event time**
- Uses producer event timestamp.
- Correct for late and out-of-order events.
- Requires watermarks and allowed lateness.

**Processing time**
- Uses arrival time.
- Easier but affected by pipeline delay.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes trend query/control traffic |
| TBD | Content Ingestion | Validate eligible event |
| TBD | Event Broker | Durable partitioned topic events |
| TBD | Topic Extraction | Hashtag/entity/keyword detection |
| TBD | Normalization | Alias/case/punctuation/canonical |
| TBD | Language Detection | Language classification |
| TBD | Topic Classification | Category/topic taxonomy |
| TBD | Spam/Bot | Trust, coordinated activity, manipulation |
| TBD | Stream Processor | Event-time/window/aggregate |
| TBD | Scoring Engine | Popularity/velocity/acceleration |
| TBD | Ranking/Top-K | Dimension-specific ranking |
| TBD | Geographic Service | Country/city dimensions |
| TBD | Personalization | Safe viewer-specific rank |
| TBD | Redis/Cache | Current trend lists |
| TBD | Historical Store | Time series/aggregates/snapshots |
| TBD | Moderation | Hide/quarantine/banned topics |
| TBD | Monitoring | Ingestion/window/drift/spam/lag |

---

## 08 — Data Flow

### Ingestion

1. Post/search/share/interaction event enters collection.
2. Collector validates event ID/time/source and privacy.
3. Broker publishes raw topic-bearing event.
4. Extractor emits candidate topics.
5. Normalizer canonicalizes aliases.
6. Language/category/privacy/spam stages classify/trust.
7. Valid event is forwarded to window processor.

### Window aggregation

1. Window processor keys `(topic, dimension, window)`.
2. Event-time partition applies sliding/tumbling.
3. Count, unique, weighted, and source signals aggregate.
4. Watermark closes window after allowed lateness.
5. Window result is committed once/duplicate-safe.

### Scoring/ranking

1. Scoring reads current and baseline windows.
2. Computes popularity/velocity/acceleration/trust.
3. Moderation removes/quarantines topic.
4. Ranker merges dimension Top-K.
5. Redis publishes global/regional/category/language list.

### Personalization

1. Retrieve global Top-K and safe candidate topics.
2. Apply user interests/location/language/privacy.
3. Re-rank/deduplicate.
4. Cache viewer-segment result with TTL.

### Query

1. Client requests dimension/window.
2. API selects cache/historical fallback.
3. Moderation filter is applied.
4. Return topic metadata and explanation components.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Broker outage | Publish/lag/error | Outbox/retry/replay |
| Late event storm | Watermark/late counter | Allowed lateness/update window |
| Duplicate event | Event ID/dedup | Idempotent aggregation |
| Processor crash | Checkpoint/partition lag | Restore state/checkpoint |
| Window drift | Recomputed expected | Replay snapshot |
| Topic extraction failure | Parser/NLP health | Aliased fallback/queue |
| Spam coordinated | Source/velocity anomaly | Trust penalty/quarantine |
| Redis stale | Cache/stream lag | TTL refresh/historical fallback |
| Moderation outage | Policy health | Fail closed for public rank |
| Geographic partition | Region lag | Region fallback/regional list |
| Historical storage failure | Write/restore health | Keep hot snapshot/retry |

---

## 10 — Scaling

- Partition broker and stream state by topic hash/dimension.
- Use sliding state, sketch, Top-K heap/Redis sorted set.
- Scale extractors/NLP/spam independently.
- Preaggregate expensive personalized features.
- Use candidate exact counters after approximate scan.
- Cache per dimension/window.
- Partition historical snapshots by time/dimension/topic.
- Repartition hot country/category/topic partitions.
- Replay from broker/checkpoint for rebuild.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| Exact counter | Simple/accurate | Memory/hot key |
| Count-Min Sketch | Compact/high throughput | Approximation |
| Tumbling window | Efficient/simple | Boundary artifact |
| Sliding window | Smooth | State/memory |
| Event time | Correct for delay | Watermark/late |
| Processing time | Simple | Pipeline delay bias |
| Global trend | Broad discovery | Locale bias |
| Personalized | Relevant | Cache/privacy/filter |
| Kafka Streams | State/checkpoint | Operational complexity |
| Flink | Event-time/late/rich SQL | Cluster complexity |

### Trend formula

Document formula, weights, baseline, minimum count, spam penalty, window, and moderation separately. A minimum-volume threshold prevents low-volume topic noise. A percentile baseline limits established-topic domination.

---

## 12 — Cost

### Cost categories

Broker, event storage, stream compute/state, topic NLP/spam, Redis, historical database/object storage, analytics, moderation, personalized ranking, monitoring.

### Estimation worksheet

Let:

- `E` = topic-bearing events/day
- `Eps` = event RPS
- `T` = unique topics
- `W` = active window states
- `S` = snapshots/day

`daily_event_ingest = E`

`peak_rps ≈ average_rps × peak_factor`

`active_state = T × dimension_count × window_count × state_size`

`historical_cost = snapshots × T × dimension_size × retention_days`

Cost exact provider only after state, broker, window, NLP/spam, Redis, and retention choices.

---

## 13 — Security

- Authenticate trend query and personalized access.
- Prevent cross-region/private personalized leakage.
- Detect coordinated bot/spam/astroturfing.
- Moderate and quarantine unsafe topics.
- Validate event source/ID/time and prevent replay inflation.
- Protect topic metadata and analytics.
- Rate limit query/ingestion.
- Audit ranking formula/policy changes.

---

## 14 — Observability

### Metrics

Events ingested/s, extraction success, normalized topics, spam reject, window lag, watermark, backlog, trend update lag, Top-K size, cache hit, query RPS/latency, moderation removes, replay lag, historical write failure.

### Logs/traces

Trace event/topic/dimension/window/score IDs. Redact private personalized features, content text, and user IDs. Store explainable aggregate score components.

### Alerts

- Broker lag.
- Watermark lag.
- Extraction/spam failure.
- Top-K stale.
- Redis/historical outage.
- Coordinated manipulation spike.
- Public trend moderation failure.

---

## 15 — Simulation

### Learning objective

Demonstrate popularity vs velocity, windows, spam, late events, ranking, region/language/category, personalization, cache, replay, and moderation.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| topic_events_per_second | Topic events/s | Slider | 27778 | 1 | 10000000 |
| unique_topics | Unique topics | Slider | 100000000 | 1000 | 1000000000 |
| window_seconds | Window seconds | Slider | 3600 | 60 | 86400 |
| duplicate_event_probability | Duplicate event | Slider | 0.01 | 0 | 1 |
| late_event_probability | Late event | Slider | 0.02 | 0 | 1 |
| spam_share | Spam share | Slider | 0.05 | 0 | 1 |
| region_count | Region count | Slider | 100 | 1 | 1000 |
| top_k | Top-K size | Slider | 50 | 10 | 1000 |

### Required scenarios

1. Consistently popular vs emerging topic.
2. Sliding/tumbling window differences.
3. Event-time replay and lateness.
4. Duplicate event.
5. Coordinated spam/bot spike.
6. Country/city/language/category.
7. Personalized trend ranking.
8. Redis stale.
9. Processor checkpoint recovery.
10. Moderation removal.
11. Count-Min approximation.
12. Hot topic partition.

### Acceptance checks

- Popularity alone does not rank a newly emerging topic.
- Late events are handled in event-time window.
- Duplicate event is not counted twice.
- Spam/unsafe topic fails public rank.
- Region/language/category isolation holds.
- Personalized output stays policy-compatible.
- Values are estimates.

---

## 16 — Design Challenge

Build a trending topics platform for 300 million DAU and 2.4 billion topic-bearing events/day.

**Requirements**
- Extraction/normalization/dedup.
- Event-time window/velocity/acceleration.
- Global/regional/category/language/personalized.
- Spam/moderation.
- Redis Top-K/history/replay.
- Fault tolerance/observability.
- Transparent formula/assumptions.

**Learner deliverables**
1. Architecture/data flow.
2. Topic extraction/normalization.
3. Window/trend formula.
4. Approximate/exact counter.
5. Top-K/ranking.
6. Geographic/personalized.
7. Spam/moderation.
8. Replay/failure/cost.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Popular vs trending? | Total volume vs relative growth |
| Q02 | Beginner | Topic vs hashtag? | Canonical subject/alias/entity |
| Q03 | Intermediate | Tumbling vs sliding? | Fixed vs overlapping windows |
| Q04 | Intermediate | Event vs processing time? | Producer timestamp vs arrival |
| Q05 | Intermediate | Velocity vs acceleration? | Growth rate vs growth-rate change |
| Q06 | Intermediate | How are duplicates prevented? | Event ID/dedup |
| Q07 | Advanced | How is high-cardinality handled? | Sketch/candidate/partition/TTL |
| Q08 | Advanced | How are late events handled? | Watermark/allowed lateness/update |
| Q09 | Advanced | Count-Min vs exact? | Memory/approximation vs exact |
| Q10 | Advanced | How is spam removed? | Trust/bot/coordinated/moderation |
| Q11 | Advanced | How are regions separated? | Key/dimension/partition |
| Q12 | Advanced | How is personalized trend safe? | Global candidate/policy/filter/privacy |
| Q13 | Advanced | How is Top-K updated? | Sorted set/heap/stream merge |
| Q14 | Advanced | How is replay performed? | Broker/checkpoint/window recompute |
| Q15 | Advanced | How is moderation fail-safe? | Fail closed/public rank |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Events/topics/windows |
| Extraction/normalization | 15 | Hashtags/entity/language |
| Stream/windows/scoring | 20 | Time, velocity, acceleration |
| Ranking/Top-K | 15 | Dimension, cache, exact/approx |
| Spam/moderation/privacy | 15 | Trust, policy, filter |
| Scaling/failure/history | 15 | Replay, partition, snapshot |
| Observability/cost | 10 | Metrics, formula, cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
