# CS-039 — Simulation Specification

## Goal

Demonstrate WebRTC signaling, ICE/STUN/TURN, P2P/SFU/MCU, RTP/RTCP loss, adaptive bitrate, screen sharing, reconnect, recording, and regional capacity.

## Controls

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

## Required scenarios

1. P2P one-to-one offer/answer/ICE.
2. TURN fallback.
3. SFU 6/50/500 participant meeting.
4. MCU composite.
5. Packet loss and adaptive bitrate.
6. Screen share.
7. Network switch/ICE restart.
8. SFU/region failure.
9. Recording segment failure.
10. TURN overload.
11. Signaling outage.
12. Audio-only degraded mode.

## Acceptance checks

- Signaling and media traffic are separate.
- TURN share affects relay capacity.
- SFU forwards; MCU mixes.
- Packet loss changes media quality, not control plane.
- Recording is durable and access-controlled.
- Outputs are estimates.
