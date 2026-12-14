# CS-100 — Data Flow

## Review creation and approval
```mermaid
sequenceDiagram
 participant U as Author
 participant A as Review authority
 participant P as Purchase verifier
 participant D as Authoritative DB
 participant M as Moderation
 U->>A: Create with idempotency key
 A->>P: Verify purchase evidence
 P-->>A: Verified or pending
 A->>D: Commit unique pending revision
 A-->>U: Review ID and status
 M->>A: Approve expected revision
 A->>D: Commit public version and outbox atomically
```
## Rating projection
```mermaid
sequenceDiagram
 participant D as Outbox
 participant B as Broker
 participant W as Projector
 participant H as Contribution and histogram DB
 participant C as Summary merger/cache
 D->>B: Publish committed snapshot
 B->>W: Deliver possibly repeated event
 W->>H: Transaction: compare version, subtract old, add new
 H-->>W: Commit or stale no-op
 W->>B: Acknowledge
 H->>C: Merge shard snapshots
```
Snapshot fields: event_id, review_id, product_id, public_version, stars_or_null. Product ID is immutable. Version gate and histogram mutation share a transaction. A hide records null even if no previous contribution exists.

## Public list
```mermaid
sequenceDiagram
 participant U as Reader
 participant L as List service
 participant I as Search index
 participant A as Visibility authority
 U->>L: Product, filter, cursor
 L->>I: Retrieve candidate IDs
 L->>A: Batch check visibility and hydrate
 A-->>L: Currently published revisions only
 L-->>U: Bounded page and cursor
```
## Helpful vote
```mermaid
sequenceDiagram
 participant U as Reader
 participant V as Vote authority
 participant D as Vote DB
 U->>V: Set active true or false
 V->>D: Upsert unique voter/review desired state
 D-->>V: Commit
 V-->>U: Current vote state
```
Vote projection is separate from rating projection. A hidden review is not returned even if its index entry remains. During authority failure omit uncertain items or return an error. Reconciliation uses a consistent source watermark, shadow rebuild, replay and validated pointer switch.
