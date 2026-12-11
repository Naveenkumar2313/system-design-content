# CS-049 — Data Flow

## Publication and distribution
```mermaid
sequenceDiagram
 participant C as Client
 participant P as Post owner
 participant D as Canonical DB
 participant B as Broker
 participant W as Fan-out worker
 participant F as Feed store
 C->>P: POST /posts with idempotency key
 P->>D: Commit post + outbox
 D-->>P: ID and version
 P-->>C: Committed
 D->>B: Relay committed event
 B->>W: At-least-once delivery
 W->>F: Insert unique viewer/action key
 F-->>W: Durable result
 W-->>B: Acknowledge
```

## Feed read
```mermaid
sequenceDiagram
 participant C as Client
 participant F as Feed service
 participant I as Candidate indexes
 participant A as Policy authority
 participant P as Post store
 C->>F: GET /feed with cursor
 F->>I: Push/pull or discovery candidates
 I-->>F: Bounded IDs
 F->>A: Current visibility and blocks
 A-->>F: Eligible IDs
 F->>P: Hydrate current versions
 F-->>C: Authorized page and cursor
```

Revalidate policy against hydrated versions before response. If policy is uncertain, omit the candidate. Ranking timeout uses chronological order, not an authorization bypass.

## Thread and mutation flows

| Operation | Authority | Projection / recovery |
|---|---|---|
| Reply | Conversation owner checks reply policy version; post owner commits under the proposed owner-coordinated write boundary | Child index, root context; reject stale policy |
| Quote | New post with quote ID | Referenced text separately authorized |
| Repost | Distribution action owner | Unique viewer/action reference; undo removes action only |
| Like | Actor/post reaction state | Versioned counter projection; desired-state retry |
| Delete | Canonical post tombstone and version | Deny at read authority, asynchronously purge candidates |
| Follow/block | Graph authority | Recheck at read; stale candidate IDs harmless |
| Federation | Local eligible public activity | Independent remote queue; remote deletion best effort |

For strict reply-policy concurrency, route the conditional reply creation and policy update to the same conversation transaction boundary; other post storage can be a derived projection for that reply. Do not rely on a remote check followed by an unconditional write.

## Invariants

- Root ID is validated from parent; a root points to itself.
- One canonical reaction state per actor/post/kind; one feed reference per viewer/action.
- Outbox and canonical mutation commit together; broker acknowledgment follows durable consumer effects.
- Cursor binds viewer, mode and ordering; expiry requires restart.
- Local authorization is checked on every returned object, including quote context and media grants.
- Failover fences old ownership epoch before writes resume.
