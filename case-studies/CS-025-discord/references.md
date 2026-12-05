# CS-025 — Research References and Evidence Register

## Source documents
Public Discord developer documentation and Internet standards are the intended evidence basis. No private infrastructure documents are assumed.

## Evidence policy
Distinguish public API behavior, protocol standards and proposed architecture. Record source title, publisher, URL, publication/access date and supported claim. Do not present illustrative capacity figures as vendor facts.

## Technical references
- Discord Developer Documentation — Gateway: https://discord.com/developers/docs/events/gateway
- Discord Developer Documentation — Permissions: https://discord.com/developers/docs/topics/permissions
- Discord Developer Documentation — Voice Connections: https://discord.com/developers/docs/topics/voice-connections
- IETF RFC 6455 — The WebSocket Protocol (December 2011): https://www.rfc-editor.org/rfc/rfc6455
- IETF RFC 8445 — ICE (July 2018): https://www.rfc-editor.org/rfc/rfc8445
- IETF RFC 8656 — TURN (February 2020): https://www.rfc-editor.org/rfc/rfc8656
- W3C — WebRTC: https://www.w3.org/TR/webrtc/

## Claims requiring external verification
Actual Discord topology, storage engines, internal event routing, encryption coverage, traffic, latency, availability and regional failover. The design in this package is proposed, not a reconstruction of production infrastructure.

## Evidence log
| Claim / section | Source URL | Source type | Date | Confidence | Reviewer |
|---|---|---|---|---|---|
| Gateway sessions and event delivery | https://discord.com/developers/docs/events/gateway | Official developer docs | Live access not performed | Candidate | Pending |
| Roles and channel permission overrides | https://discord.com/developers/docs/topics/permissions | Official developer docs | Live access not performed | Candidate | Pending |
| Voice connection signaling | https://discord.com/developers/docs/topics/voice-connections | Official developer docs | Live access not performed | Candidate | Pending |
| WebSocket transport | https://www.rfc-editor.org/rfc/rfc6455 | Standard | 2011-12; access pending | High for protocol | Pending |
| ICE connectivity | https://www.rfc-editor.org/rfc/rfc8445 | Standard | 2018-07; access pending | High for protocol | Pending |
| TURN relay | https://www.rfc-editor.org/rfc/rfc8656 | Standard | 2020-02; access pending | High for protocol | Pending |
| Browser real-time media APIs | https://www.w3.org/TR/webrtc/ | Standard | Live access not performed | Candidate | Pending |
| Scale, SLOs and architecture score | research.md | Proposed model | 2026-12-05 | Illustrative only | Pending |
