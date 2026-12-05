# CS-031 — Data Flow

## 1. Event ingestion and durable fan-out
```mermaid
sequenceDiagram
 participant P as Producer
 participant O as Source DB + outbox
 participant B as Broker
 participant W as Fan-out worker
 participant I as Inbox DB
 participant G as Live gateway
 participant C as Client
 P->>O: Commit action + event
 O-->>B: Relay committed event
 B->>W: Deliver event (at least once)
 W->>W: Resolve eligible recipients
 W->>I: Insert unique item + counter + change outbox
 I-->>W: Commit
 W-->>B: Acknowledge completed work
 I-->>G: Relay committed change
 G-->>C: Version hint
 C->>I: Fetch via authorized inbox API
```
The last arrow represents an API-mediated read, never direct client database access. Large audiences use durable paginated recipient jobs.

## 2. Read synchronization
```mermaid
sequenceDiagram
 participant A as Device A
 participant S as Inbox API
 participant D as Inbox DB
 participant G as Gateway
 participant B as Device B
 A->>S: PATCH item read
 S->>D: Conditional update + counter + change
 D-->>S: Commit version
 S-->>A: Updated unread count
 D-->>G: Committed change relay
 G-->>B: Version hint
 B->>S: Fetch changes after cursor
 S-->>B: Read state and count
```
Repeated read requests do not decrement twice. Read-all captures the current maximum sequence; later items remain unread.

## 3. Offline recovery
```mermaid
sequenceDiagram
 participant C as Client
 participant G as Gateway
 participant A as Inbox API
 C->>G: Reconnect and authenticate
 G-->>C: Session established
 C->>A: Fetch changes after last cursor
 A-->>C: Ordered changes + next cursor
 Note over C,A: If cursor expired, fetch snapshot and resume
 G-->>C: New version hint
 C->>A: Fetch subsequent changes
```
Subscribe before catch-up and coalesce hints while fetching to avoid a race. Deduplicate by item ID and version.

## 4. Data model
| Record | Key / fields |
|---|---|
| Event | tenant, event_id, type, actor, object, created_at |
| Inbox item | tenant, user, sequence, event_id, type, read_at, expires_at |
| Unique constraint | tenant, user, event_id, type |
| Counter | tenant, user, unread_count, version |
| Change log | tenant, user, change_sequence, item_id, operation |
| Preference | tenant, user, category, enabled |

## 5. Edge cases
Duplicate broker delivery: no new item or count. Worker crash: replay after lease expiry. Offline session: no hint required for durable storage. Permission revocation: deny content and invalidate item. Expiry: remove unread item and decrement atomically. Cursor too old: return resync-required and rebuild from authorized snapshot. Grouped display: retain individual read state.
