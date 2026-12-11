# CS-042 — Data Flow Specification

## Flow 1 — Publish
```mermaid
sequenceDiagram
 participant C as Client
 participant A as API
 participant P as Post Store
 participant B as Broker
 participant F as Fan-out Worker
 participant I as Feed Store
 C->>A: POST /v1/posts + idempotency key
 A->>A: Authenticate and validate media/audience
 A->>P: Atomic post + outbox commit
 P-->>A: Durable post ID
 A-->>C: 201 Created
 P->>B: Outbox relay publishes event
 B->>F: At-least-once event
 F->>F: Resolve paginated recipients or select pull path
 F->>I: Unique viewer/post insert for ordinary authors
 I-->>F: Commit
 F-->>B: Acknowledge
```

## Flow 2 — Read feed
```mermaid
sequenceDiagram
 participant C as Client
 participant F as Feed Service
 participant I as Feed Store
 participant P as Post Timeline
 participant A as Policy Service
 participant R as Ranker
 C->>F: GET /v1/feed?cursor=...
 F->>I: Materialized candidates
 F->>P: High-fan-out author candidates
 F->>F: Merge and deduplicate
 F->>A: Batch current authorization
 A-->>F: Allowed candidates only
 F->>R: Rank allowed candidates
 R-->>F: Ordered IDs or fallback
 F->>P: Hydrate authorized content
 F-->>C: Page and opaque cursor
```

## Flow 3 — Privacy change
```mermaid
sequenceDiagram
 participant C as Author
 participant P as Post Service
 participant S as Authoritative Store
 participant F as Feed Service
 C->>P: PATCH audience with expected version
 P->>S: Commit new policy version and outbox
 S-->>C: Success via service
 F->>S: Check current policy for cached candidate
 S-->>F: Denied
 F->>F: Omit content; cleanup asynchronously
```

## Flow 4 — Reaction and media
A reaction PUT sets the unique (post_id,user_id) record after current authorization. Commit the change and aggregate event together. A replay must not increment the aggregate twice. Media upload uses scoped authorization, validation and transformation before a post can reference a ready media ID. Protected media access is separately authorized; CDN cache keys must not expose private content.

## Invariants and edge cases
- Acknowledged posts have a committed outbox record. Broker outages delay fan-out, not durable acceptance.
- Friendship acceptance uses a canonical pair and conditional state transition.
- Feed candidate uniqueness is per viewer/post. A high-fan-out author is retrieved from its timeline.
- A stale cursor does not grant access; policy denial or uncertainty excludes content.
- Ranker failure uses chronological order after authorization.
- Regional writes require the current fenced ownership epoch; asynchronous replicas may lag.
