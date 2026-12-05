# CS-025 — Data Flow

## 1. Durable text send
```mermaid
sequenceDiagram
 participant C as Client
 participant G as Gateway
 participant P as Permission service
 participant M as Message service
 participant D as Message store + outbox
 participant B as Broker
 participant F as Fan-out
 C->>G: Send(channel, clientMessageId, body)
 G->>M: Authenticated request
 M->>P: Check send permission
 P-->>M: Allow + access version
 M->>D: Atomic message and outbox commit
 D-->>M: Durable sequence
 M-->>C: Ack via gateway
 D->>B: Outbox relay publishes event
 B->>F: Committed event
 F->>P: Check recipient access
 F->>G: Batched authorized deliveries
 G-->>C: Live event
```
Retry with same clientMessageId returns original result. Denied requests never write. A broker outage delays delivery, not durable history.

## 2. Reconnect and presence
```mermaid
sequenceDiagram
 participant C as Client
 participant G as Gateway
 participant S as Session service
 participant H as History service
 C->>G: Reconnect with resume cursor
 G->>S: Validate session and cursor
 alt Replay available
 S-->>G: Authorized missed events
 G-->>C: Replay and resume
 else Cursor expired
 G->>H: Fetch authorized history after channel sequence
 H-->>C: Paginated history via gateway
 end
 C->>G: Heartbeat
 G->>S: Refresh presence TTL
```
Presence expires after missed heartbeats. Typing events may be dropped under load.

## 3. Voice/video join
```mermaid
sequenceDiagram
 participant C as Client
 participant V as Voice control
 participant P as Permission service
 participant S as Regional SFU
 participant R as Other participant
 C->>V: Join voice channel
 V->>P: Check connect/speak permissions
 P-->>V: Allow
 V-->>C: SFU endpoint and short-lived credential
 C->>S: Negotiate secure media session
 S-->>C: Session ready
 C->>S: Audio/video packets
 S->>R: Authorized subscribed streams
```
Use TURN when required by connectivity. SFU failure triggers reallocation and renegotiation. Voice packets are not durable text events.

## 4. Search and attachments
```mermaid
sequenceDiagram
 participant C as Client
 participant A as API
 participant P as Permission service
 participant I as Search index
 participant O as Private object store
 C->>A: Search query
 A->>I: Tenant/channel-scoped query
 I-->>A: Candidate results
 A->>P: Recheck result access
 A-->>C: Authorized results
 C->>A: Request attachment
 A->>P: Check current access
 A->>O: Issue short-lived download authorization
 A-->>C: Authorized URL
```
Search indexes consume committed events asynchronously, including edits and deletes. Uploads use size limits and quarantine until scanning completes. Revoked access prevents new URLs; already issued URLs expire or require revocable proxy authorization.

## 5. Edge cases
| Event | Expected behavior |
|---|---|
| Duplicate send | Return same message ID and sequence |
| Out-of-order live event | Detect gap and fetch missing history |
| Role revoked | Deny subsequent reads and deliveries; invalidate session permissions |
| Broker down | Durable outbox accumulates; replay after recovery |
| SFU down | Text remains available; voice reconnects |
| Region partition | Fence writers; reject unsafe writes |
| Deleted message | Remove from history and index according to retention policy |
