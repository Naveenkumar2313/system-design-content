# CS-123 — Data flow

## Ride assignment
```mermaid
sequenceDiagram
 participant R as Rider
 participant T as Trip authority
 participant D as Dispatch
 participant I as Spatial index
 participant V as Driver
 R->>T: Create ride (idempotency key)
 T->>T: Commit ride and outbox
 T-->>R: Searching
 T-->>D: Ride event via broker
 D->>I: Query fresh candidates for pickup district
 I-->>D: Candidate IDs
 D->>T: Persist expiring offer
 T-->>V: Offer via notification
 V->>T: Accept offer
 T->>T: Validate and atomically commit assignment
 T-->>V: Committed assignment or conflict
 T-->>R: Versioned status event
```

## Location pipeline
```mermaid
sequenceDiagram
 participant V as Driver
 participant L as Location intake
 participant B as Location broker
 participant I as Spatial index
 V->>L: Session and sequence
 L->>B: Validated observation
 B->>I: Ordered driver observation
 I->>I: Ignore stale sequence; update cell
```

Trip state and assignment are authoritative; spatial observations are advisory. On a missing lifecycle version, recover from the authoritative snapshot or replay. On a lost acceptance response, retrieve the original operation result. No live location or booking integration is included.

## Marketplace search deadline
```mermaid
sequenceDiagram
 participant Q as District queue
 participant D as Dispatch
 participant T as Trip authority
 Q->>D: Searching ride ID and version
 D->>T: Validate current state and deadline
 alt Search still eligible
 T-->>D: Continue bounded candidate search
 else Expired or terminal
 T-->>D: Stop obsolete work
 end
```
The authority closes expired searches using server time. Queue scheduling is advisory and cannot extend the deadline. ETA evidence includes routing version and timestamp.
