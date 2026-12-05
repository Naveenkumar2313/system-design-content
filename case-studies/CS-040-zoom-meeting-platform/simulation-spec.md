# CS-040 — Simulation Specification

## Goal

Demonstrate meeting scheduling, signaling, ICE/STUN/TURN, P2P/SFU/MCU, adaptive quality, breakout migration, recording, captions, reconnect, and regional scale.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| concurrent_participants | Concurrent participants | Slider | 20000000 | 100 | 100000000 |
| participants_per_meeting | Participants/meeting | Slider | 10 | 2 | 100000 |
| video_mbps | Video Mbps | Slider | 1 | 0.05 | 20 |
| audio_kbps | Audio Kbps | Slider | 80 | 20 | 300 |
| turn_share | TURN share | Slider | 0.15 | 0 | 1 |
| packet_loss_probability | Packet loss | Slider | 0.01 | 0 | 0.5 |
| jitter_ms | Jitter | Slider | 20 | 0 | 500 |
| topology | Topology | Select | SFU | P2P / SFU / MCU |
| recording_share | Recording share | Slider | 0.10 | 0 | 1 |
| region_count | Regions | Slider | 3 | 1 | 50 |

## Required scenarios

1. Scheduled meeting and waiting room.
2. P2P/SFU/MCU meeting.
3. TURN fallback and ICE restart.
4. Packet loss/adaptive bitrate.
5. Screen sharing.
6. Breakout open/close/migrate.
7. Recording/caption failure.
8. Region/SFU failure.
9. Host mute/remove/lock.
10. Network switch/reconnect.
11. 100k-person webinar.
12. Chat/control burst.

## Acceptance checks

- Signaling and media traffic are separate.
- Host controls are authorized.
- SFU/MCU topology changes capacity.
- TURN share changes relay bandwidth.
- Breakout migration preserves state.
- Recording/captions are access-controlled.
