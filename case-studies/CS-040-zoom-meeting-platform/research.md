# CS-040 — Design a Zoom-like Meeting Platform

> **Content status:** Educational reference design. This case proposes a large-scale video meeting platform and does not claim to describe Zoom's private implementation. Capacity, latency, and provider figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 40 in Category B: Communication & Collaboration. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-040 |
| System name | Zoom-like Meeting Platform |
| Real-world reference | Zoom, Microsoft Teams, Google Meet are product examples, not asserted architectures |
| Category | Communication & Collaboration |
| Category number | B |
| Case number | 40 |
| Difficulty | Intermediate |
| Short description | A global real-time meeting platform supporting scheduled/instant meetings, webinars, waiting rooms, breakout rooms, chat, screen sharing, recording, captions, and adaptive WebRTC-like media. |
| Primary users | Meeting hosts/co-hosts, participants, attendees, administrators, operators |
| Key concepts | Signaling, SDP/ICE/STUN/TURN, SFU/MCU, simulcast, active speaker, breakout rooms, recording, captions, regional media |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-05 |

### Scope and assumptions

- The platform supports browser, desktop, mobile, scheduled meetings, instant meetings, webinars, waiting rooms, breakout rooms, chat, recording, and captions.
- WebRTC or an equivalent RTC transport carries audio/video. RTP/SRTP are the media path; signaling carries control metadata.
- Group meetings use SFU forwarding. MCU is optional for recording, layout, legacy, or low-capability clients.
- STUN discovers candidates; TURN provides a fallback relay. ICE selects an appropriate media path.
- Meeting state may combine SQL metadata, Redis hot state, queue/signaling events, and regional media state.
- All workload values are illustrative assumptions.

---

## 01 — Story

A host creates a meeting, receives a unique ID and secure link, schedules it, and shares it by email/calendar. Participants join through the link. The control plane authenticates them, applies waiting-room/role/policy, and assigns a signaling gateway and media region.

Each client captures camera/microphone, creates an SDP offer, collects ICE candidates, and negotiates with the selected SFU. STUN discovers direct candidates; TURN relays when direct connectivity fails. RTP carries audio/video, while RTCP reports loss/jitter/rtt.

The SFU forwards participant tracks/layers to receivers. Host controls route waiting-room, mute, breakout, chat, and recording actions. Recording workers capture tracks/composite and write segments to object storage. Participants who reconnect rejoin the same logical meeting and recover ICE/media state.

### Actors

1. **Web/Desktop/Mobile client:** Captures media, negotiates RTC, renders streams, executes controls.
2. **API Gateway/load balancer:** Auth, REST, scheduling, rate, routing.
3. **Authentication/user:** Identity/device/session, subscriptions.
4. **Meeting/scheduling:** Meeting ID/link, recurrence, host/co-host, access.
5. **Signaling gateway:** SDP/ICE, participant/chat/control events.
6. **STUN/TURN:** Candidate discovery and media relay.
7. **SFU/MCU:** Forward/mix media and video layers.
8. **Media quality controller:** BWE, simulcast, packet feedback.
9. **Breakout room service:** Sub-meeting assignment and state.
10. **Recording/caption:** Capture, ASR, segments, manifest.
11. **Chat/notification:** In-meeting and calendar/chat notifications.
12. **Object storage/CDN:** Recordings, transcripts, thumbnails/playback.
13. **Monitoring:** Meeting, signaling, media, QoE, recording health.

### Core journey

1. Host creates/schedules meeting and receives secure link.
2. Participant joins and authenticates or waits.
3. Waiting room/role policy admits or denies participant.
4. Participant connects to signaling WebSocket.
5. Client creates SDP offer and ICE candidates.
6. Signaling assigns regional SFU and returns answer/candidates.
7. STUN/TURN establishes candidate pair.
8. DTLS-SRTP transports media; RTP carries packets.
9. SFU forwards tracks/layers; host controls act through signaling.
10. RTCP/BWE adapts layer/bitrate.
11. Breakouts record assignments and move participant media sessions.
12. Recording/captions produce durable segments; clients reconnect through meeting state.

### Problem boundaries

The case covers meeting control, signaling, media, scale, recording, chat, breakout, reconnection, security, and operations. It does not implement codecs, proprietary private infrastructure, billing integration, or browser internals.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Register/authenticate users and create/schedule meetings | Must |
| FR-02 | Generate secure unique meeting ID/link and invitations | Must |
| FR-03 | Join/leave meetings, waiting room, host/co-host roles | Must |
| FR-04 | Audio/video camera/microphone controls | Must |
| FR-05 | Screen/application/window sharing | Must |
| FR-06 | Participant list, active speaker, mute/remove | Must |
| FR-07 | In-meeting chat/reactions/raise hand | Should |
| FR-08 | Breakout rooms and assignments | Should |
| FR-09 | Recording, transcript/captions, playback | Should |
| FR-10 | Reconnect and recover media/session | Must |
| FR-11 | Virtual background/filter local processing | Should |
| FR-12 | Notifications/reminders and calendar integration | Should |
| FR-13 | Billing/subscription policy | Optional |
| FR-14 | Audit join/role/record/control/export events | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Media latency | Illustrative p95 < 300 ms healthy regional path |
| NFR-02 | Availability | 99.95% control; media target is region/SFU dependent |
| NFR-03 | Scalability | Millions of concurrent participants and meetings |
| NFR-04 | Reliability | Reconnect ICE/media and preserve participant state |
| NFR-05 | Security | TLS, DTLS-SRTP, auth/role, waiting room, recording ACL |
| NFR-06 | Bandwidth | Adaptive bitrate/simulcast/SVC and screen-share priority |
| NFR-07 | Packet loss | Jitter buffer/FEC/NACK/layer adaptation |
| NFR-08 | Recording | Durable segmented storage and access-controlled playback |
| NFR-09 | Consistency | Strong meeting ACL/role state; media state tolerant of reconnection |
| NFR-10 | Global reach | Regional signaling/SFU/TURN and DNS/traffic routing |

### Out of scope

Codec implementation, carrier/PSTN integration, proprietary private infrastructure, browser plugin internals.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 500 million |
| Daily active users | 100 million |
| Peak concurrent users | 20 million |
| Active meetings | 2 million |
| Average participants/meeting | 10 |
| Peak meeting participants | 100,000 webinar/hosted event |
| Audio bitrate/participant | 80 Kbit/s |
| Video bitrate/participant | 1 Mbit/s |
| Screen share | 1.5 Mbit/s |
| Signaling heartbeats | 1/participant/30 seconds |
| Recording share | 10% of meetings |

20 million concurrent participants × 1 Mbit/s sender side = 20 Tbit/s aggregate sender ingress. Receiver forwarding, SFU copies, TURN, and simulcast can multiply downstream bandwidth.

Signaling rate:

- `20 million / 30 ≈ 666,667` heartbeat events/second.
- Join/chat/role/control and ICE restart add burst signaling not included.

Recording:

- 200,000 meetings × average 500 Kbit/s composite × duration is an independent ingest/storage model.
- Storage is calculated by recording stream bytes × duration × retention × replicas, not participant count alone.

### Capacity questions

- 1:1/group/webinar split?
- P2P/SFU/MCU/recording ratio?
- TURN share and region?
- Screen share frequency?
- Recording duration and retention?
- 720p/1080p simulcast/layer demand?
- RPO/RTO for meeting control and recording?

---

## 04 — Naive Architecture

### Simplest viable design

A pair of users sends WebRTC offer/answer/ICE through a server and media directly peer-to-peer.

**Components**
- Web client
- Signaling server
- STUN server

**Flow**
1. Exchange offer/answer.
2. Exchange ICE.
3. Send RTP media directly.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

P2P is simple for one-to-one but does not scale to mesh bandwidth, recording, breakout, moderation, TURN, or regional failure.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| NAT/firewall | Candidate failure | ICE/STUN/TURN |
| Mesh fan-out | Quadratic bandwidth | SFU |
| TURN overload | Relay cost/loss | Region/pool/autoscale |
| Packet loss/jitter | Frozen/glitchy media | Jitter/FEC/NACK/layer |
| Bad uplink | Quality degraded | Simulcast/BWE/audio priority |
| Signaling outage | Join/control blocked | HA signaling and reconnect |
| SFU failure | Meeting media loss | Regional failover/rejoin |
| WebSocket hot meeting | Control backlog | Meeting partition/fan-out |
| Breakout migration | Participant reconnect | Explicit assignment/state move |
| Recording failure | Missing playback | Segment/manifest retry |
| Screen-share bandwidth | Main video degradation | Separate track/layer |
| Waiting room abuse | Admission load | Auth/rate/host control |
| Captions lag | Low accessibility | ASR buffer/language model |

---

## 06 — Architecture Evolution

### V1 — P2P one-to-one

Direct WebRTC for two clients. Simple but NAT and scale limited.

### V2 — STUN and TURN

Candidate discovery and relay fallback provide reachability.

### V3 — Signaling and SFU

Signaling assigns meetings/SFU; SFU forwards tracks/layers instead of mesh.

### V4 — Active-speaker/simulcast

Receiver-specific layers and active speaker reduce downstream bandwidth and UI complexity.

### V5 — Breakout/record/caption/chat

Meeting-control services extend lifecycle and create independent recording/transcript jobs.

### V6 — Multi-region and recovery

Regional STUN/TURN/SFU/control pools, replay, migration, and recording failover.

### Proposed evolved architecture

1. Client obtains meeting/auth/session.
2. Signaling assigns region/SFU/TURN policy.
3. Client exchanges SDP/ICE and DTLS-SRTP.
4. STUN discovers candidates; TURN remains fallback.
5. SFU receives/forwards tracks/layers.
6. RTCP/BWE selects quality/layers.
7. Participant control/chat/breakout use signaling/state.
8. Recording/caption workers consume tracks or composites.
9. Segments/manifests go to object storage/CDN.
10. WebSocket reconnect and ICE restart restore session.

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes API/signaling/control traffic |
| TBD | Web/Desktop/Mobile Client | Capture, WebRTC, UI, capture, render |
| TBD | CDN | Static/web/record playback |
| TBD | API Gateway | Auth, REST, rate, routing |
| TBD | User/Auth | Identity/session/subscription |
| TBD | Meeting/Schedule | Meeting ID/link/recurrence |
| TBD | Signaling Gateway | SDP/ICE/control/chat |
| TBD | STUN/TURN | Candidate and relay |
| TBD | SFU/MCU | Track forwarding/mixing |
| TBD | Media Quality | RTCP/BWE/simulcast |
| TBD | Participant | Roster/role/waiting room |
| TBD | Breakout | Subroom assignment/migration |
| TBD | Recording | Segments/composite/manifest |
| TBD | Captions/ASR | Live transcription |
| TBD | Chat/Notification | In-meeting/calendar |
| TBD | Redis | Hot meeting/presence/state |
| TBD | Meeting DB | Meeting/role/record metadata |
| TBD | Broker | Signaling/control jobs |
| TBD | Object Storage/CDN | Recording/transcript/playback |
| TBD | Monitoring | RTP/signaling/QoE |

---

## 08 — Data Flow

### Meeting creation

1. Host authenticates.
2. Meeting service validates subscription/role.
3. Service creates meeting ID/link, recurrence, waiting room.
4. Scheduler stores start/end/calendar.
5. Notifications send invitations.

### Join

1. Participant authenticates and joins link.
2. Waiting room/role policy admits or holds.
3. Signaling assigns region/SFU and participant state.
4. Client/SDP/ICE negotiates DTLS-SRTP.
5. Media starts on selected candidate pair.

### Media

1. Client sends RTP tracks to SFU.
2. SFU receives, forwards/layer-selects tracks.
3. RTCP reports loss/jitter/rtt.
4. Quality controller reduces layer/bitrate.
5. Audio stays priority under congestion.

### Breakout

1. Host creates assignments.
2. Participant state moves to subroom.
3. Signaling migrates media sessions/SFU tracks.
4. Main-room chat/state remains according to policy.
5. Host closes/returns users to main room.

### Recording/captions

1. Host starts recording/caption.
2. Recording worker receives raw/composite tracks.
3. Segments/manifest/upload are checkpointed.
4. ASR produces caption segments.
5. Object storage/CDN serves authorized playback.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Signaling outage | WebSocket/REST health | Region reconnect, control replay |
| ICE failure | Candidate timeout | TURN fallback/ICE restart |
| STUN/TURN failure | Relay/candidate health | Alternate TURN, host candidate |
| SFU failure | Media/participant health | Rejoin/migrate region |
| Packet loss | RTCP/NACK/FEC | Jitter/lower layer/audio priority |
| Network switch | Selected pair/NAT change | ICE restart |
| Recording failure | Segment/manifest error | Retry segment/backfill alert |
| Meeting DB outage | REST/role health | Regional hot state/failover |
| Redis outage | State health | Rebuild from meeting DB; deny unsafe controls |
| Broker failure | Chat/control lag | Reconnect/retry durable events |
| Breakout migration failure | Participant ack | Keep in existing room/retry |
| Storage outage | Upload/manifest | Buffer/alert/retry |

---

## 10 — Scaling

- Scale REST/signaling independent of RTP media.
- Deploy SFU/TURN pools regionally.
- Partition meetings and participant state by meeting/region.
- Use Redis for hot meeting/participant state.
- Use broker for control/chat/recording events.
- Scale recording/caption/export jobs independently.
- Use simulcast/SVC and active-speaker policies.
- Autoscale by CPU, bandwidth, active participants, packet loss, and room count.
- Use regional failover and explicit meeting migration.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| P2P | Simple/low infra | Quadratic/bad firewall |
| SFU | Lower latency/flexible | Downstream copies |
| MCU | One composite stream | CPU/latency |
| TURN | Reachability | Relay cost/bandwidth |
| Simulcast | Receiver adaptation | Encoding overhead |
| SVC | One layered stream | Complexity/browser support |
| WebSocket control | Low-latency bidirectional | Stateful gateway |
| SQL meeting state | Strong controls | DB hot partition risk |
| Redis meeting state | Fast presence/control | TTL/consistency |

---

## 12 — Cost

### Cost categories

Signaling compute, SFU/MCU CPU/bandwidth, TURN relay, STUN, DB/Redis/broker, recording storage/CDN, transcription/AI, monitoring, and regional capacity.

### Estimation worksheet

Let `P` = concurrent participants, `V` = video Mbps, `A` = audio Mbps, `T` = TURN share, `R` = recording composite Mbps.

`media_ingress_gbps = P × (V+A) / 1000`

`downstream_gbps = P × average_receiver_bitrates / 1000`

`relay_gbps = P × T × (V+A+screen) / 1000`

`recording_storage/day = R × 1000²×3600×24×recording_share × retention`

Cost is an estimate and must include replication and provider pricing.

---

## 13 — Security

- Authenticated join/role/waiting room.
- TLS for control; DTLS-SRTP for media.
- TURN credentials scoped and expiring.
- Encrypted recording and authorized playback.
- Meeting link secret/expiring access policy.
- Chat/role/record/audit authorization.
- Rate-limit join/chat/control/record.
- Redact ICE passwords/TURN secrets and media payload.
- Isolate meeting rooms/SFU tenants.
- Audit host/control/record/export/breakout.

---

## 14 — Observability

### Metrics

Join success, signaling latency, WebSocket connections, ICE success/TURN share, packet loss/jitter/RTT, audio/video bitrate, freeze/drop, SFU CPU/bandwidth, TURN usage, reconnect, breakout, recording segment/manifest, caption lag, chat/control, and meeting QoE.

### Logs/traces

Propagate meeting/participant/session/connection IDs. Redact SDP secrets, ICE passwords, TURN creds, chat/privacy payload. Record media quality aggregates.

### Alerts

- Join/ICE/TURN failure.
- SFU/region bandwidth or CPU saturation.
- Packet loss/jitter spike.
- Signaling lag/disconnect.
- Recording segment/manifest failure.
- Storage/CDN outage.
- Reconnect/breakout migration failure.

---

## 15 — Simulation

### Learning objective

Demonstrate P2P/SFU/MCU, SDP/ICE/STUN/TURN, adaptive bitrate, breakout, recording, captions, reconnect, and regional scale.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_participants | Participants | Slider | 20 million | 100 | 100 million |
| participants_per_meeting | Participants/meeting | Slider | 10 | 2 | 100000 |
| video_mbps | Video Mbps | Slider | 1 | 0.05 | 20 |
| audio_kbps | Audio Kbps | Slider | 80 | 20 | 300 |
| turn_share | TURN share | Slider | 0.15 | 0 | 1 |
| packet_loss_probability | Packet loss | Slider | 0.01 | 0 | 0.5 |
| jitter_ms | Jitter | Slider | 20 | 0 | 500 |
| topology | Topology | Select | SFU | P2P / SFU / MCU |
| recording_share | Recording share | Slider | 0.10 | 0 | 1 |
| region_count | Regions | Slider | 3 | 1 | 50 |

### Required scenarios

1. Scheduled meeting and waiting room.
2. P2P, SFU, MCU meeting.
3. TURN fallback and ICE restart.
4. Packet loss/adaptive bitrate.
5. Screen share.
6. Breakout open/close/migrate.
7. Recording/caption failure.
8. Region/SFU failure.
9. Host mute/remove/lock.
10. Network switch/reconnect.
11. Webinar 100k attendees.
12. Chat/control burst.

### Acceptance checks

- Signaling and media are separate.
- Host role controls are authorized.
- SFU/MCU topology affects bandwidth.
- TURN share changes relay capacity.
- Breakout migration preserves participant state.
- Recording/caption is access-controlled.
- Values are estimates.

---

## 16 — Design Challenge

Design a Zoom-like platform for 20 million concurrent participants, 2 million active meetings, breakout rooms, recording, captions, waiting rooms, and regional multi-media infrastructure.

**Requirements**
- Meeting control and scheduling.
- WebRTC SDP/ICE/STUN/TURN.
- SFU/MCU, simulcast, adaptive quality.
- Chat, breakouts, host controls.
- Recording/captions/storage.
- Multi-region/reconnect/failure.
- Security/observability/cost.

**Learner deliverables**
1. Architecture/workflows.
2. Signaling/media separation.
3. SFU/MCU/relay design.
4. Breakout/record/caption.
5. Failure/reconnect.
6. Security/observability.
7. Capacity/cost.
8. Simulation.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Signaling vs media? | Signaling controls, RTP/SRTP carries |
| Q02 | Beginner | What is TURN? | Media relay fallback |
| Q03 | Intermediate | SDP offer/answer/ICE? | Codec/transport candidates and negotiation |
| Q04 | Intermediate | P2P vs SFU/MCU? | Mesh vs forwarding/mixing |
| Q05 | Intermediate | How does adaptive bitrate work? | RTCP/BWE/layer/encoding |
| Q06 | Intermediate | How do breakout rooms move users? | State assignment plus ICE/media migration |
| Q07 | Advanced | How is screen sharing isolated? | Separate track/layer/priority |
| Q08 | Advanced | How does recording scale? | Raw/composite tracks, segments, object storage |
| Q09 | Advanced | How do captions remain searchable? | Segment ASR plus manifest/transcript |
| Q10 | Advanced | How is TURN capacity sized? | Region, share, b/w, duration |
| Q11 | Advanced | How does network switch reconnect? | ICE restart/candidate renegotiation |
| Q12 | Advanced | How are host controls authorized? | Meeting role and event validation |
| Q13 | Advanced | How are regions selected? | Latency/residency/capacity |
| Q14 | Advanced | How do SFU failures recover? | Rejoin/migrate/record continuity |
| Q15 | Advanced | What is strongly consistent? | Identity/role/meeting controls |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Meetings, users, bandwidth, recording |
| Signaling/WebRTC | 20 | SDP, ICE, STUN, TURN, DTLS-SRTP |
| Media/SFU/quality | 20 | RTP/RTCP, simulcast, screen share |
| Breakout/record/chat | 15 | Meeting control, state, storage |
| Scaling/regions | 15 | Pools, regions, partition |
| Reliability/security | 15 | Reconnect, auth, encryption, audit |
| Observability/cost | 5 | QoE, metrics, cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
