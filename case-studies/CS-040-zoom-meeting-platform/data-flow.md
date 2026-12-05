# CS-040 — Zoom-like Meeting Platform Data Flows

## Meeting creation and join

```mermaid
sequenceDiagram
    participant H as Host
    participant API as Meeting API
    participant DB as Meeting DB
    participant P as Participant
    participant S as Signaling/SFU
    H->>API: Authenticate + create meeting
    API->>DB: Store meeting/roles/link
    DB-->>H: Meeting ID and secure link
    P->>API: Join link
    API->>S: Authorization + region/SFU assignment
    S-->>P: SDP/ICE candidates
```

## WebRTC media setup

```mermaid
sequenceDiagram
    participant C as Client
    participant SG as Signaling
    participant ST as STUN
    participant T as TURN
    participant SF as SFU
    C->>SG: Offer + ICE candidates
    C->>ST: Discover candidates
    alt Direct path
        C<<->>SF: DTLS-SRTP/RTP
    else TURN required
        C<<->>T: Relay media
        T<<->>SF: Forward RTP/SRTP
    end
    SF-->>C: RTCP quality feedback
```

## Breakout migration

```mermaid
flowchart TD
    A[Host assigns breakout] --> B[Breakout Service updates participant state]
    B --> C[Signaling sends move event]
    C --> D[Participant ICE/SFU track migration]
    D --> E{Migration success?}
    E -- Yes --> F[Join subroom]
    E -- No --> G[Remain mainroom/retry]
```
