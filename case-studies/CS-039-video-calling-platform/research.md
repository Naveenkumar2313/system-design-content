# CS-039 — Design Video Calling Platform

> **Content status:** Educational reference design. This case proposes a WebRTC-based video calling platform and does not claim to describe Google's, Zoom's, or Microsoft Teams' private infrastructure. Capacity, latency, and provider figures are illustrative assumptions.
>
> **Source alignment:** The catalogue identifies this as Case 39 in Category B: Communication & Collaboration. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-039 |
| System name | Video Calling Platform |
| Real-world reference | Google Meet, Zoom, Microsoft Teams, FaceTime are product examples, not asserted architectures |
| Category | Communication & Collaboration |
| Category number | B |
| Case number | 39 |
| Difficulty | Intermediate |
| Short description | A real-time audio/video platform supporting one-to-one and group calls, WebRTC signaling/NAT traversal, SFU/MCU media forwarding, adaptive quality, screen sharing, chat, recording, and reconnection. |
| Primary users | Participants, hosts/co-hosts, meeting operators, recording/viewing users |
| Key concepts | WebRTC, SDP, ICE, STUN, TURN, RTP/RTCP, SFU, MCU, adaptive bitrate, simulcast, screen sharing, recording |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-05 |

### Scope and assumptions

- WebRTC is used for low-latency media on browsers/mobile applications.
- Signaling uses HTTPS/WebSocket for meeting/participant/session control, never as a bearer for RTP media.
- Media traffic is independent of signaling traffic and requires UDP/TCP/relay connectivity.
- SFU is the baseline group-media topology; MCU is optional for compatibility/transcoding/recording.
- STUN discovers external connectivity. TURN relays traffic when direct/SFU connectivity fails.
- Recording is optional and stored separately from live media.
- All bandwidth and scale figures are illustrative assumptions.

---

## 01 — Story

User A creates a meeting and shares a link with User B. A and B authenticate, join the same meeting, grant camera/microphone permission, open signaling/WebSocket channels, and negotiate WebRTC.

A creates an SDP offer and ICE candidates. B returns an SDP answer and candidates. STUN discovers a reachable network path. If direct or best-path connectivity fails, TURN relays encrypted media. Once connected, RTP carries audio/video and RTCP reports packet loss, jitter, RTT, and quality. A regional SFU forwards participant streams to others. Call control remains in signaling; media packets stay on a separate real-time path.

### Actors

1. **Web/mobile client:** Captures media, negotiates WebRTC, renders streams, handles controls.
2. **API gateway/load balancer:** REST auth, scheduling, meetings, participant APIs.
3. **Authentication/user/meeting service:** Identity, meeting policies, roles, invitations.
4. **Signaling/WebSocket gateway:** SDP/ICE, join/leave, mute, chat, role events.
5. **STUN server:** Discovers public/relay candidate connectivity.
6. **TURN relay:** Relays media when direct/SFU connectivity is blocked.
7. **SFU:** Receives participant streams and selectively forwards simulcast/layers.
8. **MCU:** Optional mixing/transcoding for legacy or recording workloads.
9. **Media quality controller:** Estimates bandwidth, congestion, and switches layers/codecs.
10. **Participant/recording/chat:** Meeting state and optional recording/playback/chat.
11. **Object storage/CDN:** Records, thumbnails, export, and playback.
12. **Monitoring:** Signaling, transport, RTP/RTCP, quality, capacity, and alerting.

### Complete user journey

1. A creates and schedules a meeting.
2. Service returns meeting ID/link/role/host policy.
3. B joins by link and waits for authorization/waiting room if configured.
4. Clients open signaling WebSocket and list participants.
5. Browser requests media permission and creates peer/connection state.
6. A creates offer/ICE; B creates answer/ICE.
7. STUN candidates discover reachable network paths.
8. TURN is selected when direct/SFU relay is necessary.
9. ICE selects the best candidate pair; DTLS establishes media keys; SRTP carries RTP.
10. SFU forwards tracks/layers to participants.
11. RTCP and congestion reports drive adaptive bitrate/simulcast.
12. Host applies mute/role/chat/recording; reconnect restores session state.

### Problem boundaries

This case covers signaling, WebRTC, NAT traversal, media forwarding/mixing, quality adaptation, recording, chat, scale, and recovery. It does not implement codecs, browser internals, payment, scheduling UI, or proprietary private provider infrastructure.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Authenticate users and create/schedule meetings | Must |
| FR-02 | Generate invite/join links and waiting room | Must |
| FR-03 | Establish one-to-one and group calls | Must |
| FR-04 | Mute/unmute camera/microphone | Must |
| FR-05 | Screen share and participant controls | Must |
| FR-06 | Participant list/chat/raise hand | Should |
| FR-07 | Host/co-host mute/remove/role | Must |
| FR-08 | Reconnect SDP/ICE/participant session | Must |
| FR-09 | Record, store, and playback meetings | Should |
| FR-10 | Support audio-only and network recovery | Must |
| FR-11 | Select STUN/TURN/SFU region | Must |
| FR-12 | Adapt audio/video quality to bandwidth | Must |
| FR-13 | Notifications/reminders and scheduled meetings | Should |
| FR-14 | Audit join/leave/record/role events | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Glass-to-glass latency | Illustrative p95 < 300 ms for healthy regional 1:1/group legs |
| NFR-02 | Meeting availability | 99.95% meeting control and 99.99% regional media target where justified |
| NFR-03 | Audio quality | Prioritize audio under congestion; tolerate bounded jitter/packet loss |
| NFR-04 | Video quality | 720p/1080p adaptive where bandwidth supports it |
| NFR-05 | Scalability | Horizontal SFU region/meeting pools and signaling gateways |
| NFR-06 | Fault tolerance | Reconnect ICE/session and replace failed SFU/relay |
| NFR-07 | Security | TLS, DTLS/SRTP, auth, role, waiting room, recording authorization |
| NFR-08 | Global reach | STUN/TURN/region selection and multi-region media |
| NFR-09 | Packet loss | Jitter buffer, FEC/NACK, simulcast, codec adaptation |
| NFR-10 | Recording | Durable object storage and access-controlled playback |

### Out of scope

Codec implementation, proprietary private infrastructure, telecom PSTN, browser plugin internals, or DRM.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 500 million |
| Daily active users | 50 million |
| Concurrent participants | 10 million |
| Average participants/meeting | 6 |
| Active meetings | 1.67 million |
| Audio bitrate/participant | 80 Kbit/s up/down representative |
| Video bitrate/participant | 1 Mbit/s sent and received |
| Screen share | 1.5 Mbit/s per active sharer |

Signaling:

- 10 million participants × 1 message/participant/30 seconds ≈ `333,333` signaling heartbeats/second before control events.
- Join/leave/chat/role/participant events add burst traffic.

Media:

- `10 million × 1 Mbit/s outbound` is 10 Tbit/s aggregate sender input.
- Mesh topology multiplies outbound sender traffic by participant count and is unsuitable for most group meetings.
- SFU forwarding and simulcast vary upstream/downstream bandwidth; planning must distinguish stream bitrate, participant count, and copies.
- 1.67 million meetings × 6 participants × 80 Kbit/s audio both directions illustrates a 1.6 Tbit/s audio model if all legs are counted; this is a sample equation, not a benchmark.

Media bandwidth is not the same as signaling bandwidth. RTP/SRTP packets dominate network capacity, while signaling is control-plane JSON/WebSocket traffic.

### Recording

For 100,000 concurrently recording participants at 1.5 Mbit/s composite or upload, storage/egress scale must be modeled separately. 1.5 Mbit/s × 100,000 = 150 Gbit/s recording ingest before replication.

---

## 04 — Naive Architecture

### Simplest viable design

Two users connect via WebRTC peer-to-peer. Each client sends offer/answer/candidates and streams media directly.

**Components**
- Two clients
- Signaling server
- STUN server

**Flow**
1. Exchange offer/answer and ICE candidates.
2. Establish peer connection.
3. Send RTP audio/video directly.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

Peer-to-peer works for small calls but does not scale upload bandwidth, recording, moderation, relay control, or large group mixing. It also remains vulnerable to NAT/firewall failures.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| NAT/firewall | Direct path fails | ICE/STUN/TURN |
| Packet loss/jitter | Audio/video glitches | Jitter buffer, NACK/FEC, bitrate adaptation |
| Mesh fan-out | N×sender bandwidth | SFU or MCU |
| Bad uplink | Frozen/poor quality | Simulcast/SVC and BWE |
| Audio obscured | Hard-to-hear speakers | Audio prioritization and jitter |
| Signaling/identity failure | Users cannot join | Auth and signaling HA |
| SFU failure | Meeting streams fail | Regional failover/reconnect |
| TURN overload | Relay quality/cost | Capacity, geography, adaptive relay |
| Clock/audio drift | Sync issues | RTP timestamps/jitter, controlled buffer |
| Recording miss | Playback incomplete | Compositor/ingest and durable segments |
| Screen share bandwidth | Main video degradation | Separate track and layer allocation |
| Packet reordering | Media discontinuity | Sequence and jitter handling |
| Large meeting | CPU/memory fan-out | SFU/SVC/active speaker model |
| Metadata disclosure | Unauthorized join/record | Auth/role/ACL/TLS/DTLS |

---

## 06 — Architecture Evolution

### V1 — Peer-to-peer one-to-one

WebRTC direct media works for two peers. It lacks central recording/scale/NAT guarantee.

### V2 — Signaling and STUN

Signaling exchanges SDP/ICE. STUN discovers reachable candidates.

### V3 — TURN relay

TURN relays media when direct paths fail. TURN is an expensive but reliable fallback.

### V4 — SFU group media

Each participant sends upstream to an SFU. SFU forwards streams/layers to participants without mixing all media.

**Benefit:** low E2E processing and bandwidth adaptation.

**Trade-off:** more downstream copies and participant-layer state.

### V5 — MCU/recording

MCU optionally mixes video/audio for compatibility or low-capability clients. Recording consumes composed or raw tracks.

### V6 — Regional, scalable, adaptive

Regional SFU/relay pools, simulcast/SVC, participant routing, autoscaling, and recording are deployed independently.

### Proposed evolved architecture

1. Client calls REST meeting API and opens WebSocket signaling.
2. Signaling verifies meeting/role/waiting room.
3. Client creates SDP offer and ICE candidates.
4. Signaling forwards offer/answer/candidates.
5. ICE/STUN/TURN establishes media transport.
6. DTLS-SRTP secures media keys/data.
7. Participant sends RTP to regional SFU.
8. SFU forwards selected simulcast/SVC layers.
9. RTCP reports quality; controller adjusts bandwidth/layers.
10. Screen share and chat use separate tracks/control channels.
11. Recording/MCU consumes selected streams and writes segments.
12. Object storage/CDN stores playback assets.

### SFU vs MCU

| Dimension | SFU | MCU |
|---|---|---|
| Processing | Routes/selects tracks | Mixes/transcodes |
| Client bandwidth | One or multiple forwarded layers | Usually one composite |
| Latency | Lower | Encoding/mixing can add delay |
| CPU | Media switching/forwarding | High CPU/GPU |
| Flexibility | Participants choose layers/layout | Server fixed layout |
| Recording | Raw/composed/sidecar options | Easy mixed recording |
| Scaling | Region/pool-based | More expensive per meeting |

---

## 07 — Components

| Component ID | Component | Responsibility |
|---|---|---|
| CMP-001 | Load Balancer | Distributes REST/signaling traffic |
| TBD | Web/Mobile Client | Media capture, WebRTC, UI, RTP/RTCP |
| TBD | API Gateway | REST auth/routing/rate |
| TBD | Authentication/User | Identity/device/role |
| TBD | Meeting Service | Meeting ID, policy, lifecycle |
| TBD | Meeting Scheduler | Scheduled rooms/calendar/reminders |
| TBD | Signaling Gateway | SDP/ICE/control events |
| TBD | STUN | Candidate discovery |
| TBD | TURN | Media relay |
| TBD | SFU | Receives/forwards streams/layers |
| TBD | MCU | Optional composition/transcode |
| TBD | Media Quality Controller | BWE, simulcast, packet reports |
| TBD | Participant Service | Roster/roles/waiting room |
| TBD | Chat Service | Meeting chat/control |
| TBD | Recording | Capture/compose/segments |
| TBD | Object Storage/CDN | Recordings/playback |
| TBD | Redis | Meeting/presence/session cache |
| TBD | Meeting DB | Meeting/role/recording metadata |
| TBD | Monitoring | RTP, signaling, SFU, TURN, QoE |

### Interactions

- Client → API/auth/meeting for control.
- Client ↔ signaling for SDP/ICE and participant/chat events.
- Client ↔ STUN for candidate discovery.
- Client ↔ TURN for relayed media.
- Client ↔ SFU for RTP/SRTCP media.
- SFU/MCU/recording consume RTP and write segments.
- Storage/CDN serve playback.

---

## 08 — Data Flow

### Flow A: One-to-one call setup

1. A creates meeting; service returns link.
2. B joins and is authorized.
3. Both open signaling WebSocket and exchange ICE/SDP.
4. STUN candidates discover paths.
5. TURN is selected if needed.
6. DTLS-SRTP establishes encrypted media.
7. A/B exchange RTP; RTCP reports quality.
8. Mute/leave/chat events use signaling.

### Flow B: Group call

1. Client joins and sends media tracks to regional SFU.
2. SFU forwards selected tracks/layers to each participant.
3. Simulcast/SVC sends adaptive video layers.
4. Congestion controller allocates sender and forwarded bandwidth.
5. Active speaker/layout state updates through signaling.

### Flow C: Screen sharing

1. Client requests screen track.
2. Screen track is negotiated as a separate RTP track.
3. SFU forwards a higher priority/lower bitrate stream.
4. Participant layout replaces or pins shared content.

### Flow D: Recording

1. Host starts recording.
2. Recording worker receives/consumes tracks or SFU composite.
3. Segments are encrypted and uploaded to object storage.
4. Manifest/playback metadata is stored durably.
5. Authorized playback requests a signed/controlled URL/CDN policy.

### Flow E: Adaptive bitrate

1. RTCP and transport feedback report loss/jitter/RTT.
2. Controller estimates bandwidth and layer fit.
3. SFU switches/removes/allocates video/simulcast layer.
4. Client encoder changes bitrate/frame resolution.
5. Audio remains priority and is protected under congestion.

### SDP example

```text
v=0
o=- 123456 2 IN IP4 192.0.2.1
m=audio 49170 RTP/SAVPF 111
m=video 49172 RTP/SAVPF 96
a=ice-ufrag:sample
a=ice-pwd:sample
a=fingerprint:sha-256 ...
```

Production negotiation includes exact codec, ICE, DTLS, media direction, and transport parameters from the WebRTC implementation.

---

## 09 — Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| Signaling outage | WebSocket/REST health | Reconnect/region failover |
| ICE failure | Candidate/selected-pair timeout | Trickle candidates, TURN |
| STUN unavailable | STUN timeout | Use known relay/TURN/host candidates |
| TURN overload | Relay loss/latency | Regional capacity, alternate relay |
| Packet loss | RTCP/NACK/FEC | Jitter, FEC, lower bitrate/layer |
| SFU failure | Media health/participant loss | Rejoin/region/session migration |
| MCU failure | Compose/record health | Raw track recording/skip composition |
| Network switch | ICE restart/NAT change | Renegotiate selected pair |
| Recording failure | Segment/manifest health | Retry segment, bounded gap, alert |
| Auth/role failure | Signaling policy | Deny join/control, revoke |
| Storage outage | Upload/manifest health | Retry segment, local buffer |
| Region outage | Regional health/latency | Route new joins/attempt migration |

Retry signaling and control operations with bounded backoff. Media path repair uses ICE/RTCP and should not depend on HTTP request replay.

---

## 10 — Scaling

- Scale signaling/WebSocket independently from media.
- Deploy SFU/TURN pools per region and capacity.
- Route meetings to media regions by latency, consent, and residency.
- Use simulcast/SVC to serve receiver-specific video quality.
- Use active-speaker/layout state to reduce forwarding/renderer load.
- Partition meetings and participant state.
- Scale recording/export jobs independently.
- Autoscale TURN/SFU by bandwidth, CPU, memory, packet loss, and active rooms.
- Use regional CDN/object storage for playback.
- Avoid treating one meeting as a global hot shard.

---

## 11 — Trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| Mesh P2P | Simple, low infra | Quadratic bandwidth |
| SFU | Low latency, flexible layers | Forwarding/downstream state |
| MCU | One composite stream | CPU, mixing latency |
| TURN | Connectivity fallback | Cost/bandwidth |
| SVC/simulcast | Receiver adaptation | Encoding/capability overhead |
| UDP-first | Low latency | Firewall/NAT/TCP fallback |
| Recording raw tracks | Flexible post-processing | Storage/processing |
| MCU recording | Easy playback | Live composition dependency |
| Central recording | Consistency | Region/storage failure coupling |

---

## 12 — Cost

### Cost categories

SFU/MCU CPU and bandwidth, TURN relay, STUN, signaling, meeting DB/cache, recording storage/CDN, export compute, monitoring, and region capacity.

### Estimation worksheet

Let `P` = concurrent participants, `Vp` = video egress/participant, `Ap` = audio egress/participant, `T` = TURN share, `R` = recording rate.

`media_ingress ≈ P × sender_bitrate`

`downstream_media ≈ P × average_receiver_bitrates`

`relay_cost ≈ P × T × (video+audio+screen) × duration`

`recording_storage/day ≈ R × recording_seconds × bytes_per_second`

Count signaling separately. These are estimates, not vendor benchmarks.

---

## 13 — Security

- Authenticated meeting join and role authorization.
- Waiting room and host controls.
- TLS for signaling/API; DTLS-SRTP for media.
- TURN credential time limits and scoped realm/auth.
- Use ICE/STUN only for candidate discovery and prevent open relay abuse.
- Signaling permission validation for mute/remove/chat/record.
- Encrypted recording at rest and authorized playback URLs.
- Rate-limit join/signaling/chat and participant events.
- Redact meeting credentials/ICE/TURN secrets from logs.
- Audit meeting/role/recording/export actions.
- SFU isolation and tenant/room ACL.

---

## 14 — Observability

### Metrics

Signaling RPS/latency, WebSocket connections, join success, ICE success/TURN share, RTP/RTCP loss/jitter/RTT, audio/video bitrate, packet loss, freeze/blindness, SFU CPU/bandwidth, MCU/recording health, storage, reconnect, and QoE score.

### Logs/traces

Trace meeting/session/participant/room/connection IDs. Redact SDP secrets/ICE passwords/TURN credentials/media payload. Aggregate packet-level metrics while retaining bounded event diagnostics.

### Alerts

- ICE success drops.
- TURN use/saturation spikes.
- SFU CPU/bandwidth/packet loss.
- Signaling lag/disconnection.
- Reconnect/region failover.
- Recording segment/manifest failure.
- Storage or CDN outage.

---

## 15 — Simulation

### Learning objective

Demonstrate P2P/SFU/MCU, SDP/ICE/STUN/TURN, RTP/RTCP loss, adaptive bitrate, screen share, reconnect, recording, and regional scale.

### Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| participants | Participants/meeting | Slider | 6 | 2 | 1000 |
| meetings | Concurrent meetings | Slider | 10000 | 1 | 100000 |
| video_mbps | Video Mbps/participant | Slider | 1 | 0.05 | 20 |
| audio_kbps | Audio Kbps/participant | Slider | 80 | 20 | 300 |
| turn_share | TURN share | Slider | 0.15 | 0 | 1 |
| packet_loss_probability | Packet loss | Slider | 0.01 | 0 | 0.5 |
| jitter_ms | Jitter | Slider | 20 | 0 | 500 |
| sfu_mode | Media topology | Select | SFU | P2P / SFU / MCU |
| recording_share | Recording share | Slider | 0.05 | 0 | 1 |
| region_count | Media regions | Slider | 3 | 1 | 50 |

### Required scenarios

1. P2P one-to-one offer/answer/ICE.
2. TURN fallback.
3. SFU 6/50/500 participant meeting.
4. MCU composited meeting.
5. Packet loss and adaptive bitrate.
6. Screen sharing.
7. Network switch/ICE restart.
8. SFU/region failure.
9. Recording segment failure.
10. TURN overload.
11. Signaling outage.
12. Audio-only degraded mode.

### Acceptance checks

- Signaling and media traffic are modeled separately.
- TURN share affects egress/relay capacity.
- SFU forwards selected layers; MCU mixes/transcodes.
- Packet loss changes quality, not meeting control.
- Recording remains durable and access-controlled.
- Simulation values are estimates.

---

## 16 — Design Challenge

Design a global video platform for one-to-one calls, 500-person meetings, screen sharing, recording, waiting rooms, and 10 million concurrent participants.

**Requirements**
- REST/signaling architecture.
- WebRTC SDP/ICE/STUN/TURN.
- SFU baseline and optional MCU.
- RTP/RTCP/adaptive bitrate.
- Regional media and TURN.
- Participant/chat/role/recording.
- Recording storage/playback.
- Failure and reconnection plan.
- Security, observability, and cost.

**Learner deliverables**
1. Architecture and call workflow.
2. SDP/ICE/SRTP negotiation.
3. SFU/MCU trade-offs.
4. Adaptive bitrate/jitter/loss.
5. Recording and storage.
6. Capacity and cost.
7. Failure/recovery plan.
8. Simulation acceptance checks.

---

## 17 — AI Interview

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | Signaling vs media? | Signaling controls session; RTP carries media |
| Q02 | Beginner | What do STUN/TURN do? | STUN discovery, TURN relay fallback |
| Q03 | Intermediate | What is ICE selecting? | Candidate pair through network topology |
| Q04 | Intermediate | How does SDP establish media? | Offer/answer codecs/tracks/transport |
| Q05 | Intermediate | SFU vs MCU? | Forward/select versus mix/transcode |
| Q06 | Intermediate | How does packet loss affect quality? | Jitter/NACK/FEC/lower bitrate/layer |
| Q07 | Advanced | How does simulcast work? | Multiple encoding layers, SFU selects |
| Q08 | Advanced | How does screen sharing differ? | Separate track, priority, bandwidth |
| Q09 | Advanced | How does TURN scale? | Region/relay pools, bandwidth, credentials |
| Q10 | Advanced | How is reconnect handled? | ICE restart/participant session/media restore |
| Q11 | Advanced | What is DTLS-SRTP? | Encrypted media/session key establishment |
| Q12 | Advanced | How does recording avoid missing segments? | Durable ingest/manifest/checkpoint |
| Q13 | Advanced | How does audio survive congestion? | Priority and audio-first bandwidth policy |
| Q14 | Advanced | How are regions selected? | Latency/residency/capacity/meeting affinity |
| Q15 | Advanced | How is signaling failure isolated? | Media remains until ICE/session renegotiates |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements/capacity | 10 | Participants, calls, bandwidth, recording |
| Signaling/WebRTC | 20 | SDP, ICE, STUN, TURN, DTLS-SRTP |
| Media/SFU/quality | 20 | RTP/RTCP, SFU/MCU, adaptation |
| Scaling/regions | 15 | Regional pools, TURN, meeting partition |
| Recording/chat/participants | 10 | Controls, storage, access |
| Reliability/security | 15 | Reconnect, auth, relay, audit |
| Observability/cost | 10 | QoE, metrics, bandwidth/cost |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
