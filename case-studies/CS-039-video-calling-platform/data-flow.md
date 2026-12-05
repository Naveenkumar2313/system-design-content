# CS-039 — Video Calling Platform Data Flows

## One-to-one meeting setup

```mermaid
sequenceDiagram
    participant A as User A
    participant S as Signaling
    participant B as User B
    participant ST as STUN
    participant T as TURN
    participant SF as SFU
    A->>S: Join meeting
    B->>S: Join meeting
    A->>A: Capture media + create offer
    A->>S: SDP offer
    S-->>B: SDP offer
    B->>A: SDP answer
    A->>ST: Discover candidate
    B->>ST: Discover candidate
    alt Direct candidate works
        A<<->>SF: RTP/SRTP media
        B<<->>SF: RTP/SRTP media
    else Direct/TURN fallback
        A->>T: Relay media
        B->>T: Relay media
    end
```

## Adaptive SFU flow

```mermaid
flowchart TD
    A[Participant sends track] --> B[Regional SFU]
    B --> C[RTCP/transport feedback]
    C --> D{Bandwidth/congestion}
    D -- Adequate --> E[Forward high/simulcast layer]
    D -- Limited --> F[Forward lower layer]
    D -- Severe --> G[Audio priority + pause video]
    E --> H[Other participants]
    F --> H
    G --> H
```

## Recording

```mermaid
flowchart TD
    A[Host starts recording] --> B[Recording worker/MCU/SFU]
    B --> C[Receive tracks/composite]
    C --> D[Write encrypted segments]
    D --> E[Object Storage]
    E --> F[Manifest/playback metadata]
    F --> G[Authorized playback/CDN]
```
