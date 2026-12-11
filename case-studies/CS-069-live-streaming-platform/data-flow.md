# CS-069 — Live Streaming Platform Data Flows

## Stream start and playback

```mermaid
sequenceDiagram
    participant S as Streamer
    participant I as Ingest
    participant T as Transcode
    participant O as Live Origin/CDN
    participant V as Viewer
    S->>I: RTMP/SRT/WebRTC source
    I->>T: Authenticated stream
    T->>O: Renditions/segments/manifest
    V->>O: Manifest/segments
    O-->>V: LL-HLS/DASH/WebRTC playback
```

## Chat

```mermaid
sequenceDiagram
    participant V as Viewer
    participant G as Chat Gateway
    participant B as Room Broker
    participant M as Moderation
    V->>G: WebSocket/SSE message
    G->>M: Filter/rate/authorize
    M-->>G: Visible/hold/remove
    G->>B: Room sequence
    B-->>V: Ordered room events
```

## VOD and clip

```mermaid
flowchart TD
    A[Live segment ledger] --> B[Object recording]
    B --> C[Stream end manifest]
    C --> D[VOD catalog/CDN]
    E[Clip time range] --> F[Segment extraction]
    F --> G[Clip packaging]
    G --> H[Rights/moderation]
    H --> D
```
