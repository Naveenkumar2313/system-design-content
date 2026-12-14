# CS-120 — Design Financial Notification System

## Event intake and planning
```mermaid
sequenceDiagram
 participant S as Financial source
 participant I as Intake
 participant D as Job authority
 participant P as Planner
 participant B as Broker
 S->>I: Committed event (stable ID)
 I->>D: Insert unique inbox row
 D-->>I: Committed or duplicate
 I-->>S: Acknowledge
 P->>D: Resolve policy and create jobs + outbox
 D->>B: Relay committed outbox
```

## Dispatch and evidence
```mermaid
sequenceDiagram
 participant B as Broker
 participant W as Worker
 participant D as Job authority
 participant V as Synthetic provider
 participant R as Reconciler
 B->>W: Job ID
 W->>D: Check eligibility and persist attempt
 W->>V: Submit synthetic message
 alt Accepted
 V-->>W: Acceptance evidence
 W->>D: Record ACCEPTED
 else Timeout
 W->>D: Record UNKNOWN
 R->>V: Resolve evidence
 R->>D: Conditional state update
 end
 V->>D: Authenticated callback via intake
```

## State model
QUEUED → SUBMITTING → ACCEPTED → DELIVERED; SUBMITTING → UNKNOWN → ACCEPTED or definitive FAILED; QUEUED → SUPPRESSED. A definitive retryable failure may create a new attempt under reviewed policy. Duplicate evidence has no additional effect. Delivery evidence does not prove reading.

## Invariants
One logical notification per event-recipient-purpose; one job per notification-channel; stable attempt identity; no new submission after a known revocation; no unsafe mutation without quorum. External delivery is not guaranteed exactly once.
