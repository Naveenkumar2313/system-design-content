# CS-060 — Content Moderation Data Flows

## Submission and decision

```mermaid
sequenceDiagram
    participant C as Content Service
    participant O as Orchestrator
    participant P as Preprocessor
    participant R as Rules/ML
    participant PE as Policy Engine
    participant H as Human Review
    C->>O: Content created event
    O->>P: Extract text/OCR/frame/audio
    P-->>R: Modality evidence
    R-->>PE: Rule/model signals
    PE->>PE: Risk + confidence + policy
    alt High confidence
        PE-->>C: Approve or block
    else Uncertain
        PE-->>H: Prioritized review case
        H-->>C: Moderator decision
    end
```

## Report and appeal

```mermaid
flowchart TD
    A[User report] --> B[Deduplicate/aggregate]
    B --> C[Link existing or create case]
    C --> D[Human/escalation review]
    D --> E[Approve/remove/restrict]
    E --> F{Appeal?}
    F -- Yes --> G[Appeal review]
    G --> H[Confirm or reverse]
    F -- No --> I[Audit final outcome]
```
