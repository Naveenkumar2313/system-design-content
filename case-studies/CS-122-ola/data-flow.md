# CS-122 — Data flow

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
 D->>I: Query fresh candidates by category and zone
 I-->>D: Candidate IDs
 D->>T: Persist expiring offer
 T-->>V: Offer via notification
 V->>T: Accept offer
 T->>T: Validate category, zone, offer and atomically commit assignment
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

## Category policy
A quote binds category and zone version. New requests validate the active policy; existing committed rides retain their evidence. A driver eligible for multiple categories still has one active assignment constraint.
