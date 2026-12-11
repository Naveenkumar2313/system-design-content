# CS-047 — TikTok data flow

Educational proposed interfaces; not TikTok APIs.

## Publishing sequence
```mermaid
sequenceDiagram
 participant C as Creator
 participant A as Upload API
 participant O as Private object store
 participant D as Metadata DB/outbox
 participant B as Broker
 participant W as Transcode worker
 participant R as Review service
 participant P as Publication coordinator
 C->>A: Create upload session
 A-->>C: Scoped upload grant
 C->>O: Upload parts
 C->>A: Finalize with checksum
 A->>O: Verify object
 A->>D: Commit PROCESSING and outbox
 D->>B: Relay committed jobs
 B->>W: Rendition job
 W->>O: Write immutable rendition
 W->>D: Conditional ready marker
 R->>D: Versioned review decision
 P->>D: Guarded PUBLISHED and outbox commit
```

## Discovery and playback
```mermaid
sequenceDiagram
 participant C as Viewer
 participant F as Feed API
 participant I as Candidate index
 participant P as Policy
 participant R as Ranker
 participant G as Playback gateway
 participant E as CDN
 C->>F: Feed cursor
 F->>I: Bounded candidates
 F->>P: Filter eligibility
 F->>R: Rank eligible candidates
 F->>P: Recheck current policy
 F-->>C: IDs and next cursor
 C->>G: Request playback grant
 G->>P: Current authorization
 G-->>C: Scoped grant if allowed
 C->>E: Manifest and segments with grant
 E->>P: Revocation freshness check
 E-->>C: Authorized media
```

## API contracts
| Method and path | Semantics |
|---|---|
| POST /uploads | Idempotency key; owner-scoped session |
| POST /uploads/{id}/finalize | Check checksum, size and ownership; return processing status |
| GET /videos/{id}/status | Creator-authorized authoritative state |
| GET /feed?cursor=... | Viewer-bound opaque cursor; eligible IDs |
| POST /videos/{id}/playback | Current policy; scoped short-lived grant |
| PUT /videos/{id}/like | Desired boolean state; conditional update |
| POST /videos/{id}/comments | Stable client request ID; policy check |
| POST /events | Batch stable event IDs; consent and retention checks |
| DELETE /videos/{id} | Owner-authorized tombstone; idempotent |
| POST /videos/{id}/reports | Audited report; restricted reviewer access |

## State and consistency
UPLOADING → PROCESSING → PUBLISHED only when all three required rendition markers and approval match the current asset version. PROCESSING may become REJECTED; any nondeleted state may become DELETED. DELETED is terminal for that video ID. A new upload requires a new ID. Review and rendition markers are independent; neither alone publishes. A coordinator checks both in one transaction. Review reversal restricts access through current policy before asynchronous index removal. All state writes carry monotonic versions; consumers ignore stale versions. A broker acknowledgment is not proof of a database commit. Retry after commit uses the same job key. Like state is authoritative; count projections are eventually consistent. A cursor is not an access grant. Policy uncertainty denies new playback; existing buffered bytes cannot be recalled.

## Recovery tests
Interrupt upload and resume verified parts; replay finalize and verify one outbox record; deliver rendition completion twice and verify one marker; reject after all renditions ready and verify no publication; delete after feed snapshot and verify new playback denied; replay old publication after tombstone and verify no resurrection. Reconcile orphan objects with metadata and retention policy before cleanup.
