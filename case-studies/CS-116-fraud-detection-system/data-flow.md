# CS-116 — Data Flow

## Online assessment
```mermaid
sequenceDiagram
 participant P as Payment service (mock)
 participant A as Assessment API
 participant I as Input service
 participant M as Model serving
 participant D as Decision authority
 P->>A: Synthetic request ID and revision
 A->>D: Check committed identity
 alt Existing matching request
 D-->>A: Stored recommendation
 else New request
 A->>I: Request versioned snapshot
 I-->>A: Snapshot and completeness
 A->>M: Approved version and snapshot
 M-->>A: Abstract recommendation or unavailable
 A->>D: Commit decision and outbox atomically
 D-->>A: Durable result
 end
 A-->>P: Recommendation or explicit unavailable
```

## Feedback and review
```mermaid
flowchart LR
 D[Decision authority] --> O[Outbox relay] --> B[Broker] --> R[Review service]
 B --> S[Stream workers] --> F[Versioned input store]
 R --> L[Verified outcome store] --> E[Offline evaluation]
 E --> G[Approval and registry] --> M[Model serving]
```

Duplicate events are deduplicated in the same transaction as local effects. Review actions append evidence and use expected case versions. Model promotion changes future assessments only. The payment authority is external; no money moves in this simulation.
