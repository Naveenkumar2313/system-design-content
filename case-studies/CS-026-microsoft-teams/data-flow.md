# CS-026 — Data Flow

## 1. Authentication and channel message
```mermaid
sequenceDiagram
 participant C as Client
 participant I as Identity provider
 participant G as Gateway
 participant P as Policy service
 participant S as Chat service
 participant D as Message store and outbox
 participant B as Broker
 participant W as Delivery worker
 C->>I: Sign in
 I-->>C: Identity token
 C->>G: Send message with client ID
 G->>P: Validate tenant and membership
 P-->>G: Allow or deny
 alt Allowed
 G->>S: Authorized send
 S->>D: Commit message and outbox atomically
 D-->>S: Durable sequence
 S-->>C: Acknowledgment via gateway
 D->>B: Publish committed event via relay
 B->>W: Consume event
 W->>G: Deliver to authorized recipient sockets
 else Denied
 G-->>C: Access denied
 end
```

## 2. Offline synchronization
```mermaid
sequenceDiagram
 participant C as Reconnecting client
 participant G as Gateway
 participant P as Policy
 participant D as Message store
 C->>G: Resume with last sequence
 G->>P: Recheck current membership
 P-->>G: Allow
 G->>D: Read bounded history after cursor
 D-->>G: Ordered messages and next cursor
 G-->>C: Merge by message ID and sequence
```
Buffer live events during history catch-up and merge without duplicates. Revoked users receive no history.

## 3. Meeting scheduling and joining
```mermaid
sequenceDiagram
 participant C as Organizer or attendee
 participant M as Meeting control
 participant P as Policy
 participant A as Calendar adapter
 participant E as Calendar provider
 participant F as SFU
 C->>M: Create meeting with idempotency key
 M->>P: Check organizer rights
 M->>A: Persist scheduling request
 A->>E: Create or reconcile calendar event
 E-->>A: Provider event ID
 C->>M: Join meeting
 M->>P: Check guest and lobby policy
 alt Admission granted
 M-->>C: Short-lived media credentials
 C->>F: Negotiate media via ICE or TURN
 F-->>C: Forward subscribed streams
 else Lobby required
 M-->>C: Wait for organizer admission
 end
```
Screen sharing is another authorized media track; mute and removal are enforced by meeting control and media service.

## 4. Document collaboration
```mermaid
sequenceDiagram
 participant C as Client
 participant A as Document adapter
 participant P as Policy
 participant D as Document provider
 C->>A: Open shared file link
 A->>P: Check tenant and conversation access
 A->>D: Resolve current file permissions
 alt Authorized by both
 D-->>C: Provider editing session
 C->>D: Submit document edits
 D-->>C: Updated version and collaborator changes
 else Denied
 A-->>C: Access denied
 end
```
The provider owns edit conflict resolution and document versions. A chat link is not itself an access grant.

## 5. Search and notifications
Committed events feed index and notification workers. Search filters by tenant and checks current permissions before returning snippets. Notification workers respect preferences and membership; payloads avoid sensitive text by default.

## Edge cases
| Case | Expected behavior |
|---|---|
| Duplicate send | Return original durable message ID |
| Broker outage | Preserve outbox and replay after recovery |
| Calendar timeout | Reconcile by idempotency key before retry |
| Guest not admitted | No media credentials |
| File permission revoked | Deny new access even if link remains |
| SFU failure | Rejoin another media node; chat unaffected |
| Region failover | Fence previous writer; resume from durable cursor |
