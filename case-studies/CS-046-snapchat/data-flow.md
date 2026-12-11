# CS-046 — Snapchat data flow

Educational design; policies are proposed, not vendor internals. See research.md for scope and workload.

## Upload and publication

```mermaid
sequenceDiagram
 participant C as Client
 participant U as Upload API
 participant O as Private object store
 participant M as Media processor
 participant P as Publication API
 participant D as Metadata DB
 participant B as Broker
 participant F as Fan-out worker
 C->>U: Create bounded upload session
 U-->>C: Scoped staging credentials
 C->>O: Upload bytes
 C->>U: Complete upload
 U->>M: Durable processing job
 M->>O: Validate and write variants
 M->>D: Mark asset READY
 C->>P: Publish with idempotency key
 P->>D: Reserve asset reference
 P->>D: Commit publication and outbox
 P-->>C: Publication ID
 D->>B: Outbox relay publishes
 B->>F: Recipient job
 F->>D: Check policy and insert unique entitlement
 F-->>B: Acknowledge after commit
```

A reservation and publication can reside on different shards; the two operations above are not a single distributed transaction. Reconcile abandoned reservations. Reject mismatched idempotency payloads. Fan-out skips expired publications and rechecks policy. A publication response confirms durable acceptance, not delivery to every recipient.

## Open and playback

```mermaid
sequenceDiagram
 participant C as Recipient device
 participant A as Playback authorization
 participant D as Entitlement owner
 participant E as Authorized edge
 participant O as Private origin
 C->>A: Open with request ID and device
 A->>D: Current policy and atomic lease transition
 D-->>A: Lease or denial
 A-->>C: Device-bound lease
 C->>E: Request media with lease
 E->>A: Validate current policy and deadline
 A-->>E: Allow or deny
 E->>O: Fetch on authorized cache miss
 O-->>E: Bytes
 E-->>C: Authorized bytes
```

| State | Event | Next state |
|---|---|---|
| UNOPENED | Authorized open before deadline | OPENED with lease |
| UNOPENED | Deadline or revocation | EXPIRED or REVOKED |
| OPENED | Same device/request retry before lease deadline | OPENED, same lease |
| OPENED | Other device or new request | Deny, unchanged |
| OPENED | Lease deadline | CONSUMED |
| OPENED | Revocation | REVOKED |
| CONSUMED/EXPIRED/REVOKED | Open | Deny |

Lease deadline = min(open time + 10 seconds, publication deadline). The authoritative clock controls deadlines. State labels can be derived at read time before background updates. Serialize policy version and grant decision; no new request after revocation. Bytes already delivered cannot be recalled.

## Stories and offline synchronization

Story publication uses the same READY asset and outbox mechanism. Index by author and publication time. Merge candidate Stories from authorized friends, then check policy and expiry on playback. Multiple authorized views are allowed before the 24-hour deadline. Cursor includes sort timestamp and ID, is signed and viewer-bound. Gateway hints contain IDs and versions only; reconnect reads durable inbox changes. If the change cursor is too old, return a full resync instruction. Receipts are monotonic versioned events; a stale device cannot reopen consumed content.

## Lifecycle

```mermaid
flowchart LR
 A[Deadline or revocation] --> B[Deny new grants]
 B --> C[Release reference when lease ends]
 C --> D{No references or holds?}
 D -->|No| E[Wait and reconcile]
 D -->|Yes| F[Mark deleting with generation]
 F --> G[Delete variants and invalidate cache]
 G --> H{Confirmed?}
 H -->|No| I[Retry and alert]
 I --> G
 H -->|Yes| J[Record tombstone]
```

Reference release must be idempotent. Once DELETING, no new references are accepted. Backup restore must replay tombstones before serving. Holds are restricted and audited, never ordinary playback grants. Deletion ledger records outcomes without media content.

## Consistency and failure tests

| Test | Expected result |
|---|---|
| Duplicate publish request | Same publication ID |
| Duplicate recipient job | One entitlement |
| Two simultaneous opens | One lease only |
| Lost open response | Same request/device recovers original lease |
| Block after candidate cached | New playback denied |
| Expired Story cached | Playback denied |
| Shared asset with active recipient | Not deleted |
| Object deletion failure | Access remains denied; retry |
| Stale regional writer | Fencing rejects mutation |
