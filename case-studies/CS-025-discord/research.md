# CS-025 — Design Discord

## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-025 |
| System name | Discord |
| Real-world reference | Discord |
| Category | COMMUNICATION & COLLABORATION |
| Category number | Not supplied |
| Case number | 25 |
| Difficulty | Advanced |
| Short description | Community text, voice and video collaboration |
| Primary users | Members, moderators, administrators, bot developers |
| Key concepts | WebSocket, guild routing, fan-out, SFU, WebRTC, permissions, sharding |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-05 |

### Scope and assumptions
Proposed educational architecture, not Discord's private infrastructure. Includes guilds, text channels, DMs, voice/video rooms, presence, attachments, search and moderation. Excludes billing and game streaming optimization. All capacity and latency targets are illustrative.

## 01 — Story
A gaming community creates a guild (a community space), organizes channels by topic, and grants roles to members. A member posts a message, joins a voice room and reconnects after losing internet. A moderator removes abusive content. Text history is durable; live media is transient. A selective forwarding unit (SFU) forwards media streams without requiring every participant to upload a separate stream to every other participant.

## 02 — Requirements
| ID | Requirement | Priority |
|---|---|---|
| FR01 | Guilds, channels, roles and membership | Must |
| FR02 | Text messages, edits, deletes, DMs and threads | Must |
| FR03 | Live delivery, reconnect and history sync | Must |
| FR04 | Voice/video join, leave and mute | Must |
| FR05 | Presence and typing indicators | Should |
| FR06 | Attachments and permission-filtered search | Should |
| FR07 | Moderation, reporting and audit records | Must |
| FR08 | Scoped bots and notifications | Should |

Targets: 99.95% monthly text send availability, p95 durable acknowledgment below 200 ms and online text delivery below 500 ms within a region; voice one-way latency target below 150 ms where network conditions permit. Per-channel message order, idempotent writes and no acknowledged loss under single-node failure. Media quality adapts to network conditions.

## 03 — Scale
| Assumption | Value |
|---|---:|
| Daily active users | 2 million |
| Messages/user/day | 50 |
| Messages/day | 100 million |
| Average sends/s | 1,157.4 |
| Peak sends/s (5×) | 5,787.0 |
| Mean online recipients/send | 20 |
| Peak delivery events/s | 115,741 |
| Concurrent gateway connections | 400,000 |
| Message record | 1 KB |
| Raw text storage/day | 100 GB |
| Raw text storage/year | 36.5 TB |
| Concurrent voice participants | 50,000 |

Three text replicas require 109.5 TB/year before indexes and backups. At 20,000 sockets/gateway, deploy 30 gateways for headroom (20 theoretical minimum). For 10-person voice rooms with 32 kbps audio per participant, aggregate SFU ingress is 1.6 Gbps and egress 14.4 Gbps before overhead, assuming every stream is forwarded to nine peers. Video is modeled separately because bitrate and subscriptions differ. At 1% attachments and 2 MB each, object storage grows by 2 TB/day.

## 04 — Naive Architecture
One app owns HTTP, WebSocket sessions, authorization and SQL history; a single media relay forwards voice. Simple deployment, but one outage affects all users and media competes with text workloads.

## 05 — Problems
| Problem | Impact | Improvement |
|---|---|---|
| Local socket registry | Cross-node delivery fails | Distributed routing |
| Commit/broadcast gap | Missing events | Transactional outbox |
| Hot guild/channel | Fan-out overload | Batch by gateway; isolate hot partitions |
| Media contention | Voice jitter and text latency | Separate regional SFUs |
| Stale roles | Unauthorized access | Versioned permissions and authoritative checks |
| Reconnect storm | Gateway saturation | Backoff, jitter, resume cursors |

## 06 — Architecture Evolution
V1 architecture.png: monolith, SQL and relay. V2 architecture-v2.png: load balancer, replicated gateways and shared session routing. V3 architecture-v3.png: durable message service, outbox, broker and fan-out workers. V4 architecture-evolved.png: dedicated guild authorization, search, presence, object storage and regional voice plane. V5 architecture-global.png: regional gateways/SFUs with home-region text ownership and fenced failover. Each stage preserves durable acknowledgment and permission checks; V1/V2 have weaker live-event recovery.

## 07 — Components
| Component | Responsibility |
|---|---|
| Load balancer | Route HTTP and WebSocket upgrades |
| Gateway | Authenticate sessions, heartbeat, resume and deliver events |
| Guild/permission service | Membership, roles, channel overrides and access versions |
| Message service | Validate, assign channel sequence, persist and deduplicate |
| Message store | Partition by channel and time bucket; replicated durable history |
| Outbox/broker | Publish committed events with retry |
| Fan-out workers | Resolve authorized recipients and batch by gateway |
| Presence store | Expiring online/typing state |
| Voice control | Authorize room joins and allocate regional SFU |
| SFU/TURN | Forward media; relay connectivity when required |
| Search index | Async indexing with access checks at query time |
| Object store/CDN | Private attachments with short-lived authorized access |

Data model: Guild(id), Membership(guild_id,user_id,roles,version), Channel(id,guild_id), Message(channel_id,sequence,id,author_id,body), Outbox(event_id,payload), Session(user_id,gateway_id,cursor), VoiceSession(room_id,user_id,sfu_id,expiry). DM membership uses a separate conversation ACL. Unique sender/client message ID prevents duplicate writes.

## 08 — Data Flow
Text: gateway authenticates, message service checks channel access, atomically writes message and outbox, returns acknowledgment, broker distributes event, fan-out delivers to authorized sessions. Reconnect replays bounded events or fetches authorized history. Voice: control service validates join permission and issues short-lived room credentials; client negotiates secure media transport with SFU. Media packets do not traverse the durable message broker. See data-flow.md.

## 09 — Failure Scenarios
| Failure | Recovery |
|---|---|
| Gateway crash | Reconnect with jitter; resume or history sync |
| Broker unavailable | Keep durable outbox; retry and expose delivery lag |
| Duplicate event | Deduplicate by event/message ID |
| Store quorum unavailable | Reject writes; never falsely acknowledge |
| SFU failure | Reallocate room and renegotiate; brief audio interruption |
| Search lag | Show delayed results; recheck permissions |
| Region failure | Fence old writer; promote only sufficiently replicated state |
| Role revoked | Invalidate caches and sessions; deny subsequent delivery/download |

## 10 — Scaling
Shard text by channel with time buckets for history. Preserve a single logical sequencer per channel; hot channels may need dedicated capacity. Route events by guild/channel and batch recipient delivery per gateway. Keep presence ephemeral with TTL. Place SFUs near participants; limit room size, adapt bitrate and use selective subscriptions for video. Autoscale on sockets, broker lag, packet rate and egress, not CPU alone.

## 11 — Trade-offs
Durable outbox adds latency and storage but avoids losing committed events. Fan-out on write improves live delivery but amplifies hot-channel traffic; history reads avoid per-user message copies. Home-region ownership simplifies ordering but adds remote write latency. SFUs reduce client uplink compared with mesh but increase server egress. Server-side text search requires authorized server processing; do not imply end-to-end encryption for this proposed text design.

## 12 — Cost
Illustrative monthly raw text growth is 3 TB (30 days), or 9 TB with three replicas. Media grows 60 TB/month before lifecycle policies. At 14.4 Gbps sustained voice egress for 24 hours, transfer would be 155.52 TB/day; actual usage depends on concurrency and speaking activity. Cost = compute hours × unit price + storage GB-month × price + egress GB × price + managed service charges. No vendor pricing assumed. Track media bandwidth, index replicas and cross-region replication separately.

## 13 — Security
TLS for APIs and gateways; secure media transport and short-lived room credentials. Enforce guild/channel/DM authorization on every read/write, search and media join. Apply rate limits, scoped bot tokens, attachment scanning, private object access, audit trails and retention/deletion controls. Include user reporting, blocking and age-appropriate community safety controls. Avoid logging message content or credentials unnecessarily. Voice transport encryption alone does not establish end-to-end encryption; any E2EE feature requires a separately specified protocol and threat model.

## 14 — Observability
Track p95 send acknowledgment and live delivery, active sockets, reconnect rate, broker lag, outbox age, duplicate rate, authorization denials, search freshness, SFU packet loss/jitter/RTT and egress. Use correlation IDs without message bodies. Alert on sustained SLO violations and queue growth; test recovery with synthetic clients.

## 15 — Simulation
Learners adjust traffic, recipients, gateway count, broker capacity, voice room size and bitrate. Compare text throughput and media bandwidth independently; inject gateway, broker and SFU failures. Show durable versus delivered messages, queue growth, permission denial and reconnect recovery. See simulation-spec.md.

## 16 — Design Challenge
A large community event increases text fan-out and voice participation simultaneously. Keep acknowledged messages durable, prevent unauthorized delivery and maintain voice quality. Explain partitioning, gateway batching, media allocation and graceful degradation. Validate with the simulation.

## 17 — AI Interview
1. Why separate text and media planes? Expected: durability versus latency and bandwidth.
2. How do you prevent duplicate messages? Expected: idempotency key and event deduplication.
3. What happens when a role changes? Expected: authoritative checks, invalidation and session updates.
4. Why use an SFU? Expected: reduced client upload with server egress trade-off.
5. How do you recover from a region outage? Expected: replication, fencing, explicit RPO and reconnect.

## 18 — Architecture Score
| Dimension | Weight | Illustrative score / 5 |
|---|---:|---:|
| Scalability | 25% | 4 |
| Reliability | 25% | 4 |
| Security | 20% | 4 |
| Latency | 20% | 4 |
| Cost efficiency | 10% | 3 |
Weighted score: 3.9/5. Educational assessment only; requires load testing, threat modeling and human review.
