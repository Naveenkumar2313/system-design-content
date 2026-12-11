# CS-051 — Data Flow

## Online ranking
```mermaid
sequenceDiagram
 participant U as Client
 participant A as Ranking API
 participant C as Candidate retrieval
 participant P as Policy
 participant F as Feature store
 participant L as Lightweight ranker
 participant M as Main ranker
 participant R as Re-ranker
 participant S as Snapshot store
 U->>A: Rank request (authenticated)
 A->>C: Retrieve up to 500
 C-->>A: Candidate IDs
 A->>P: Initial eligibility
 A->>F: Batch eligible features
 A->>L: Select up to 100
 A->>M: Main predictions
 A->>R: Utility and diversity
 A->>P: Final eligibility
 A->>S: Store ordered IDs with TTL
 A-->>U: Authorized page and cursor
```

## Feedback and deployment
```mermaid
sequenceDiagram
 participant U as Client
 participant E as Collector
 participant B as Durable broker
 participant W as Stream workers
 participant F as Feature store
 participant H as Historical store
 participant T as Training
 participant G as Registry
 participant M as Ranker
 U->>E: Actual impression or feedback with event ID
 E->>B: Durable append
 B-->>E: Acknowledgement
 E-->>U: Accepted IDs
 B->>W: At-least-once delivery
 W->>F: Idempotent aggregate
 B->>H: Historical event
 H->>T: Point-in-time examples
 T->>G: Evaluated immutable manifest
 G->>M: Approved canary then promotion
```

## Invariants
Viewer identity is authenticated. Candidate IDs are deduplicated. Policy uncertainty excludes items. Snapshot cursor is viewer-bound, signed and expiring; continuation rechecks policy. Feedback retries reuse event IDs. Feature timestamps and model versions are recorded. Training uses event-time features and delayed label windows. Model rollback restores compatible manifest. Chronological fallback preserves policy and explicit preferences.
