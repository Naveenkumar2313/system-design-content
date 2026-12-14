# CS-076 — Design Music Recommendation System

> **Content status:** Educational reference design. This case proposes a music recommendation system and does not claim to describe the proprietary infrastructure or ranking models of Spotify, Apple Music, YouTube Music, or another named platform.
>
> **Source alignment:** The catalogue identifies this as Case 76 in Category D: Video, Audio & Media. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-076 |
| System name | Large-scale music recommendation system |
| Real-world reference | Spotify, Apple Music, YouTube Music are illustrative comparisons |
| Category | Video, Audio & Media |
| Category number | D |
| Case number | 76 |
| Difficulty | Intermediate |
| Short description | A session-aware music recommendation platform combining collaborative filtering, audio/content embeddings, real-time listening, skips/replays, playlists, artist discovery, sequence ranking, and regional licensing. |
| Primary users | Listeners, artists, labels, playlist curators, operators |
| Key concepts | Collaborative filtering, audio embeddings, listening sessions, skips/replays, playlist sequence, artist discovery, rights, cold start |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-12 |

### Scope and assumptions

- Recommendations cover songs, albums, artists, playlists, radio/autoplay, podcasts, and artist discovery.
- Listening sessions are short/continuous and change mood/context quickly.
- Audio features include acoustic, rhythm, energy, key, tempo, style, and learned embeddings.
- Collaborative behavior includes complete plays, replays, skips, saves, playlist adds, shares, follows, and searches.
- Regional/plan rights are mandatory.
- All values are illustrative.

---

## 01 — Story

A listener starts a playlist, selects a mood, or opens the home screen. Recommendation API loads account/profile, region, subscription, recent listening, active session, queue, skip/replay history, language, and artist preferences.

Candidate sources retrieve collaborative neighbors, content/audio neighbors, artist/album/genre sources, playlist co-occurrence, fresh releases, search intent, and trending/local tracks. Each source is bounded and merges with session-aware rules.

Feature services enrich tracks and sessions with artist popularity, release freshness, audio similarity, previous track, queue, playlist context, listening time, device, and rights. A light ranker filters candidates, and a sequence-aware ranker predicts play-through, replay, save, skip, artist expansion, diversity, and transition quality.

For playlists/radio/autoplay, the system adds continuity constraints: tempo/key/energy transitions, repetition caps, artist caps, novelty, and user feedback. A selected track updates session state; skip, replay, save, and completion update nearline features. Offline batch training updates collaborative/audio models and catalog embeddings.

### Actors

1. **Listener/profile:** Search/play/skip/save/replay/follow/playlist.
2. **Catalog/rights:** Track/album/artist/genre/region/plan.
3. **Listening/session:** Queue/context/recent track/device.
4. **Collaborative engine:** Co-listen/co-add/artist behavior.
5. **Audio/content engine:** Acoustic/style/embedding/genre.
6. **Candidate orchestrator:** Source merge/dedup/bounds.
7. **Feature store:** Track/user/session/context/artist.
8. **Sequence ranker:** Next-track/playlist/radio ranking.
9. **Playlist builder:** Cohesion/diversity/length/repetition.
10. **Event/training:** Streamed listening and offline model.
11. **Experiment/monitoring:** Variant/guardrail/drift.

### Core journey

1. Listener opens recommendation/session.
2. Load profile/region/rights/listening context.
3. Retrieve collaborative/content/audio/playlist/trending candidates.
4. Merge/dedup/filter rights/privacy/negative tracks.
5. Enrich track/session features.
6. Sequence-rank next/playlist items.
7. Apply repetition/artist/mood/energy constraints.
8. Return queue/playlist/page.
9. Listening events update session and feature state.
10. Batch/nearline training refreshes models.

### Problem boundaries

This case covers music-specific collaborative/audio/sequence recommendation, playlists/radio/autoplay, listening sessions, skip/replay/save, artist discovery, rights, cold start, experiments, and monitoring. It does not claim named-provider internals or a complete audio playback/catalog system.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | User/profile/region/plan/preferences | Must |
| FR-02 | Collaborative filtering by co-listens/co-saves | Must |
| FR-03 | Audio/content embeddings and metadata | Must |
| FR-04 | Personalized songs/albums/artists/playlists | Must |
| FR-05 | Session-aware next-track/radio/autoplay | Must |
| FR-06 | Skips/replays/complete/save/follow events | Must |
| FR-07 | Playlist generation and reorder/diversity | Must |
| FR-08 | Artist discovery and cold-start expansion | Must |
| FR-09 | Search and seed-based recommendations | Must |
| FR-10 | Regional/plan/offline rights filtering | Must |
| FR-11 | Moods/activity/language/context | Should |
| FR-12 | Negative feedback/hidden track/artist | Must |
| FR-13 | Experiment/model rollout | Must |
| FR-14 | Listening history/privacy/creator analytics | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Recommendation latency | p95 below 200 ms warm |
| NFR-02 | Availability | 99.95% candidate/rank API |
| NFR-03 | Session freshness | nearline seconds/minutes |
| NFR-04 | Scale | hundreds millions listeners; 100 million tracks |
| NFR-05 | Consistency | eventual features/playlist; strong rights |
| NFR-06 | Cold start | user/track/artist fallback |
| NFR-07 | Diversity | artist/genre/repetition controls |
| NFR-08 | Privacy | listening data/profile minimization |
| NFR-09 | Cost | candidate/rank/feature bounded |
| NFR-10 | Observability | completion/skip/replay/save/discovery |

### Out of scope

Exact named-provider models, audio codec, music licensing contracts, complete ad/platform billing.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| DAU | 500 million |
| Catalog tracks | 100 million |
| Peak recommendation RPS | 10 million |
| Candidates/request | 1,000–5,000 |
| Listening events/s | 10 million |
| Active sessions | 200 million |
| Average queue length | 50 |
| Regional catalogs | 50 |

### Back-of-envelope calculations

- 10 million RPS × 1,000 candidates = 10 billion candidate retrieval records/s across distributed sources; stage and cache are essential.
- 200 million active sessions × recent-track state require bounded session stores and regional partition.
- 10 million events/s require streaming partition, deduplication, and aggregated features.
- 100 million tracks × audio/behavioral embeddings require ANN sharding and tiered metadata.

### Capacity implications

Catalog/rights and audio embeddings are regional. Session state is key-value partitioned by listener. Candidate sources run concurrently. Ranker batches or caches low-cost features. Event pipelines update nearline aggregates.

---

## 04 — Naive Architecture

One database stores listening history and a formula sorts tracks by popularity.

**Problems**

- Catalog scan.
- No mood/context/session transition.
- New artist/track invisible.
- Rights and plan checked inconsistently.
- Skips/replays cannot update immediately.
- Popular tracks dominate.

### Naive architecture diagram

See [architecture.png](./architecture.png).

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Catalog scan | latency | ANN/index/candidate |
| Skip/stale session | poor next | nearline session |
| Cold listener | weak profile | context/popular/fresh |
| Cold track | low discovery | audio/content/new source |
| Artist saturation | repetitive | artist caps |
| Same genre bubble | low diversity | exploration/transition |
| Rights stale | blocked track | authoritative plan/region |
| Replay label noise | poor label | action/position context |
| Playlist transition | poor flow | sequence/audio features |
| Hot track key | overload | shard/cache |
| Cross-profile leak | privacy | profile key/isolation |
| Model drift | decay | rolling/experiment |

---

## 06 — Architecture Evolution

### V1 — Popularity and catalog

Popular/charts/genre browse.

### V2 — Collaborative/content

Co-listen and audio/metadata similarity.

### V3 — Session/sequence

Recent track/queue/skip/replay and transition ranker.

### V4 — Playlist/radio

Seed/continuity/artist/genre/mood constraints.

### V5 — Rights/privacy/diversity

Region/plan/offline/age/artist/repetition policy.

### V6 — Nearline/batch training

Streaming session features, offline embeddings, experiments, drift.

### Proposed architecture

1. Listener request loads profile/session/region/rights.
2. Candidate sources retrieve collaborative/audio/content/playlist/fresh/trending.
3. Merge/dedup/mandatory rights filter.
4. Feature store enriches user/track/artist/session.
5. Sequence ranker predicts next-track score.
6. Playlist builder applies continuity/artist/diversity.
7. Rights policy final gate.
8. Queue/playlist/page returns.
9. Listening events update session/feature.
10. Training/experiments refresh models.

See [architecture-evolved.png](./architecture-evolved.png).

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Recommendation/playlist/rank traffic |
| TBD | Recommendation API | Listener/session/page/seed |
| TBD | Catalog/Rights | Track/album/artist/region/plan |
| TBD | Collaborative Engine | Co-listen/co-save/artist behavior |
| TBD | Audio/Content Engine | Acoustic/style/genre embedding |
| TBD | Candidate Orchestrator | Source merge/dedup/cap |
| TBD | Session Store | Recent/queue/skip/replay |
| TBD | Feature Store | Listener/track/artist/context |
| TBD | Sequence Ranker | Next-track/transition/playlist |
| TBD | Playlist Builder | Cohesion/diversity/length |
| TBD | Event Pipeline | Listen/skip/replay/save/follow |
| TBD | Training Platform | Embedding/ranking dataset/model |
| TBD | Experiment Service | Variant/guardrail/rollback |
| TBD | Monitoring | Completion/skip/discovery/drift |

### Candidate stages

| Stage | Candidate count | Purpose |
|---|---:|---|
| Collaborative | 500–2,000 | Behavioral similarity |
| Audio/content | 500–2,000 | Acoustic/metadata |
| Playlist/co-occurrence | 500–1,500 | Sequence context |
| Fresh/trending/local | 100–1,000 | Discovery/popularity |
| Artist/search/seed | 100–1,000 | Intent/expansion |
| Merged/policy | 500–3,000 | Dedup/rights/filter |
| Ranked/page/queue | 25–100 | Final sequence |

### Illustrative API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/recommendations/next` | Next-track ranking |
| POST | `/v1/playlists/recommendations` | Seed/playlist build |
| GET | `/v1/recommendations/mixes` | Personalized mixes |
| GET | `/v1/artists/{id}/similar` | Artist discovery |
| POST | `/v1/listening/events` | Play/skip/replay/save |
| POST | `/v1/recommendations/feedback` | Hide/ban/not interested |
| GET | `/v1/search/recommendations?q=` | Search-aware candidates |

### Illustrative data model

**listener_sessions**

| Field | Type | Purpose |
|---|---|---|
| session_id | UUID | Listening session |
| listener/profile_id | ID | Scope |
| recent_tracks | bounded list | Sequence |
| queue | bounded list | Pending |
| skip/replay | counters/events | Feedback |
| context | enum/JSON | Mood/activity/device |
| updated_at | timestamp | Freshness |

**tracks**

| Field | Type | Purpose |
|---|---|---|
| track_id | ID | Catalog |
| artist/album/genre | IDs | Metadata |
| audio_embedding | vector | Acoustic/content |
| tempo/key/energy | fields | Sequence |
| language/year | fields | Context |
| rights region/plan | fields | Availability |

**listening_events**

| Field | Type | Purpose |
|---|---|---|
| event_id | UUID | Idempotency |
| session/request/track | IDs | Attribution |
| action | enum | Play/skip/replay/save/complete |
| played_ms/ratio | fields | Listening label |
| position/context | fields | Sequence |
| occurred_at | timestamp | Event |

---

## 08 — Data Flow

### Session recommendation

1. Listener request loads profile/session/queue/context.
2. Candidate sources retrieve collaborative/audio/playlist/fresh/artist.
3. Rights/hidden/repeat filters remove invalid candidates.
4. Feature store supplies track/artist/session/audio features.
5. Sequence ranker predicts play-through/replay/save/transition.
6. Playlist builder applies artist/genre/tempo/repetition constraints.
7. Final rights gate and queue return.

### Listening feedback

1. Play/skip/replay/save event includes session/request/action IDs.
2. Event pipeline validates listener/profile/track.
3. Nearline session store updates recent/skip/replay/queue.
4. Batch pipeline updates collaborative/audio/artist features.
5. Negative feedback removes artist/track constraints.

### Playlist generation

1. Seed track/artist/genre/mood creates candidate pool.
2. Audio/artist/metadata constraints define cohesion.
3. Sequence ranker optimizes adjacent tracks.
4. Repetition/explicit/rights/diversity pass completes.
5. Playlist is persisted and served as queue.

### Artist discovery

1. Track/artist/embedding interactions form taste profile.
2. Collaborative/genre/audio sources retrieve related artists.
3. Familiarity and exposure caps control discovery.
4. Final ranker promotes new/related/relevant artists.

See [data-flow.md](./data-flow.md).

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Catalog/rights outage | timeout/mismatch | fail closed |
| Candidate source outage | timeout/health | source omit/cache |
| Session store stale | freshness/miss | default/recent cache |
| Audio/ANN stale | recall metric | fallback metadata |
| Ranker timeout | p95/error | lightweight/cache |
| Event pipeline lag | lag metric | replay/reconcile |
| Queue transition poor | session metric | relax/correct constraints |
| Cold listener | sparse profile | popular/mood/fresh |
| Cold track/artist | low feedback | audio/content seed |
| Cross-profile leak | audit/test | profile key/isolation |
| Hot track key | latency | shard/cache |
| Model drift | quality guardrail | fallback/rollback |

---

## 10 — Scaling

### Candidate and ANN

Collaborative/audio/playlist/artist indexes are sharded and regionally replicated. Candidate sources run concurrently and return bounded lists. ANN retrieval uses audio/track/artist embeddings.

### Session and feature

Session store holds bounded recent/queue/skip/replay. Feature store splits batch user/track/artist features and nearline session features.

### Sequence ranking

Ranker scores a few hundred candidates with previous-track/session context. Playlist builder uses low-complexity transition/diversity constraints.

### Event processing

Listening events partition by user/session/track. Play-through labels account for shuffle, skip, queue position, and device. Training examples are sampled and deduplicated.

### Catalog and rights

Region/plan/offline eligibility is indexed and authoritative. Caches carry eligibility version and expire on rights changes.

---

## 11 — Trade-Offs

| Decision | Benefit | Limitation |
|---|---|---|
| Audio embedding | cold/new track | no behavior/label |
| Collaborative | taste discovery | sparsity/pops |
| Session rank | real-time flow | short feedback loops |
| Offline batch | stable | freshness delay |
| Nearline | freshness | complexity |
| Artist cap | diversity | short-term relevance |
| Seed playlist | clear intent | limited exploration |
| Deep sequence | quality | latency/cost |
| Popular fallback | reliability | low personalization |
| Strong rights | compliance | cache/version complexity |

---

## 12 — Cost

### Cost drivers

- Candidate/ANN/feature/ranker serving.
- Session key-value and event streams.
- Audio embedding extraction/storage.
- Training data/model compute.
- Catalog/rights regional replicas.
- Playlist experiments/monitoring.

### Estimation worksheet

Let `R` = recommendation RPS, `C` = candidates/request, `S` = active sessions, `E` = listening events/s.

- Candidate work ≈ `R × C`.
- Session feature cost ≈ `R × bounded recent/queue`.
- Event cost ≈ `E × retention × partition`.
- ANN/embedding cost = catalog × vector/index replicas.
- Training cost = session/event feature volume × model compute.

Use provider ANN/feature/model/storage pricing.

---

## 13 — Security

- Profile/key isolation and account authorization.
- Encrypt listening/session/feature/PII data.
- Enforce region/plan/offline rights before and after rank.
- Rate-limit search/listening/playlist APIs.
- Detect bot plays/fake saves/listening abuse.
- Audit catalog/rights/model/experiment changes.
- Support listener history/privacy deletion/export.
- Never cache rights-private playlist under public key.

---

## 14 — Observability

| Area | Metrics |
|---|---|
| Serving | RPS, latency, timeout, fallback |
| Candidate | source count/dedup/filter |
| Session | hit/miss/freshness/queue |
| Ranker | stage/model/sequence/latency |
| Listening | play-through/skip/replay/save |
| Playlist | cohesion/diversity/artist repetition |
| Rights | region/plan/offline rejection |
| Event | lag/duplicate/replay |
| Training | label quality/model drift |

Propagate listener/session/request/track/model/experiment IDs. Redact listening PII. Alert on rights mismatch, session stale, rank fallback, skip/replay regression, catalog miss, event lag, model drift, and cross-profile cache.

---

## 15 — Simulation

### Learning objective

Demonstrate collaborative/audio candidates, session/sequence ranking, playlist/radio, skips/replays, artist discovery, rights, cold start, training, and drift.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| dau | DAU | Slider | 500000000 | 10000 | 2000000000 |
| recommendation_rps | Recommendation RPS | Slider | 10000000 | 1 | 50000000 |
| catalog_tracks | Catalog tracks | Slider | 100000000 | 10000 | 1000000000 |
| candidates_per_request | Candidates/request | Slider | 3000 | 100 | 100000 |
| listening_events_per_second | Listening events/s | Slider | 10000000 | 1 | 100000000 |
| active_sessions | Active sessions | Slider | 200000000 | 100 | 1000000000 |
| region_count | Regions | Slider | 50 | 1 | 100 |
| artist_cap_weight | Artist cap weight | Slider | 0.2 | 0 | 1 |

### Required scenarios

1. Cold listener seed-based fallback.
2. Cold track/audio candidate.
3. Skip/replay session update.
4. Region/plan/offline rights deny.
5. Playlist continuity and artist cap.
6. Collaborative and audio merge.
7. Cross-profile isolation.
8. Hot track/queue overload.
9. Artist discovery.
10. Session/ranker/feature failure.
11. Event pipeline lag/replay.
12. Model drift/experiment rollback.

### Acceptance checks

- Rights are enforced before and after ranking.
- Skip/replay updates the next track.
- Artist/repetition constraints are measurable.
- Cross-profile/session cache isolation is safe.
- Cold listener and cold track remain useful.
- Values are estimates.

See [simulation-spec.md](./simulation-spec.md).

---

## 16 — Design Challenge

Design a music recommendation system for 500 million DAU, 100 million tracks, 10 million recommendation RPS, 200 million active sessions, and 50 regions.

**Learner deliverables**

1. Requirements/capacity.
2. Collaborative/audio/candidate.
3. Session/sequence ranking.
4. Playlist/radio continuity.
5. Rights/privacy/profile.
6. Cold track/listener.
7. Event/nearline/training.
8. Experiment/drift.
9. Cost/failover.
10. Observable simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Collaborative vs content-based? | Co-listen behavior vs track audio/metadata |
| Q02 | Beginner | Why session state matters? | Recent queue/skip changes next track |
| Q03 | Intermediate | How is audio cold start handled? | Analyze embeddings/metadata/genre |
| Q04 | Intermediate | How are skips labeled? | Position/context/play ratio, not absolute dislike |
| Q05 | Intermediate | How is playlist continuity achieved? | Sequence/audio/artist/genre transition model |
| Q06 | Intermediate | How are rights enforced? | Region/plan/offline before and after ranking |
| Q07 | Advanced | How does replay differ from completion? | Strong repeated taste plus session context |
| Q08 | Advanced | How are repeated tracks avoided? | Recent/artist/album/playlist de-dup and caps |
| Q09 | Advanced | How is artist discovery promoted? | Novel artist source, familiarity/quality cap |
| Q10 | Advanced | How are collaborative/audio sources merged? | Candidate source weighting and rank features |
| Q11 | Advanced | How is session feedback updated? | Nearline bounded event/store |
| Q12 | Advanced | How is model drift detected? | Skip/completion/replay guardrails |
| Q13 | Advanced | How is cross-profile isolation maintained? | Profile key/auth/cache/store boundary |
| Q14 | Advanced | How is search intent combined? | Query/seed source plus session rank |
| Q15 | Advanced | Which consistency differs? | Rights strong; session/rank/model/metrics eventual |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | DAU/tracks/RPS/sessions |
| Architecture/data flow | 15 | Session/candidate/rank/events |
| Collaborative/audio/content | 20 | CF/embeddings/metadata |
| Session/playlist/sequence | 20 | Queue/skip/replay/diversity |
| Rights/privacy/cold start | 15 | Region/plan/profile/new track |
| Training/experiments/reliability | 10 | Nearline/batch/guardrails |
| Cost/observability | 10 | Latency/cost/metrics |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
