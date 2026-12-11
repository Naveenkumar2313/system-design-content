# CS-064 — Twitch-like Live Streaming Data Flows

## Stream ingest and playback

```mermaid
sequenceDiagram
    participant S as Streamer
    participant I as Ingest
    participant T as Transcode
    participant O as Origin/CDN
    participant V as Viewer
    S->>I: RTMP/SRT/WebRTC stream
    I->>T: Source stream
    T->>O: Renditions/segments/manifest
    V->>O: Manifest/segments
    O-->>V: ABR live playback
```

## Chat

```mermaid
flowchart TD
    A[Viewer message] --> B[WebSocket gateway]
    B --> C[Auth/moderation]
    C --> D[Channel room partition]
    D --> E[Broker fan-out]
    E --> F[Connected viewers]
```
