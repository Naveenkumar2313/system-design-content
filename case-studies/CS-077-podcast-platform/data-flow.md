# CS-077 — Podcast Platform Data Flows

## Native publish

```mermaid
sequenceDiagram
    participant C as Creator
    participant U as Native Upload
    participant S as Object Storage
    participant P as Audio Processing
    participant CAT as Catalog/Search
    C->>U: Create show/episode draft
    U->>S: Signed resumable source
    C->>S: Upload/checksum
    S->>P: Source-uploaded event
    P->>S: Transcoded audio/chapters/transcript
    P->>CAT: Publish/hold state
    CAT-->>C: Published episode
```

## RSS ingestion

```mermaid
flowchart TD
    A[RSS scheduler] --> B[Fetch feed]
    B --> C[Parse XML/namespaces]
    C --> D[GUID/enclosure normalize]
    D --> E{Episode exists}
    E -->|No| F[Create/queue processing]
    E -->|Yes| G[Compare source/version]
    G --> H[Update revision or ignore]
    F --> I[Catalog publish]
    H --> I
```

## Playback and progress

```mermaid
sequenceDiagram
    participant L as Listener
    participant API as Playback API
    participant E as Entitlement
    participant CDN as CDN/Storage
    participant PR as Progress
    L->>API: Episode/playback request
    API->>E: Region/plan/private check
    E-->>L: Scoped audio URL
    L->>CDN: Range/audio request
    CDN-->>L: Audio
    L->>PR: Position/sequence update
    PR-->>L: Reconciled continue state
```
