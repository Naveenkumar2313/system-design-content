# CS-028 — Data Flow

## 1. Incoming mail
```mermaid
sequenceDiagram
participant R as Remote SMTP
participant I as Ingress
participant S as Durable staging
participant C as Classifier
participant M as Mailbox
participant X as Index and sync
R->>I: SMTP message
I->>S: Persist content and job
S-->>I: Durable commit
I-->>R: 250 accepted
S->>C: Process staged job
C->>M: Commit message, labels and change event
M->>X: Publish durable event
X-->>M: Index checkpoint
```
Spam is placed in a spam view or held according to policy. Classification outage leaves mail staged. Duplicate job processing uses a stable staging ID.

## 2. Sending mail
```mermaid
sequenceDiagram
participant U as Client
participant A as Mail API
participant M as Mailbox and outbox
participant W as Relay
participant D as DNS
participant R as Remote MX
U->>A: Send with idempotency key
A->>M: Atomic sent copy and recipient jobs
M-->>A: Commit
A-->>U: Accepted for delivery
M->>W: Claim recipient job
W->>D: Resolve MX
W->>R: SMTP transfer
alt Temporary failure
R-->>W: 4xx
W->>M: Schedule retry
else Accepted
R-->>W: 250
W->>M: Mark remote accepted
else Permanent failure
R-->>W: 5xx
W->>M: Record failure
end
```
Remote acceptance is not a read receipt. Ambiguous acknowledgments can lead to duplicate delivery.

## 3. Search and labels
```mermaid
sequenceDiagram
participant U as Client
participant M as Mailbox API
participant X as Search index
U->>M: Apply label with version
M-->>U: Committed change cursor
M->>X: Asynchronous update
U->>M: Search query
M->>X: Account-scoped search
X-->>M: Candidate IDs
M->>M: Recheck current permissions and deletion
M-->>U: Authorized results
```
Labels reference messages rather than copying bodies. Search may temporarily omit recent messages.

## 4. Draft and device synchronization
```mermaid
sequenceDiagram
participant A as Laptop
participant M as Mailbox API
participant N as Notification service
participant B as Phone
A->>M: Update draft with expected version
M->>M: Commit draft and change event
M-->>A: New version
M->>N: Change hint
N-->>B: Wake up
B->>M: Fetch changes after cursor
M-->>B: Changes and next cursor
```
Version conflict returns current draft; expired cursor triggers full resync. Notifications may be lost or duplicated without losing authoritative changes.

## 5. Attachments and edge cases
Upload to authorized staging, enforce quota and scan, then bind immutable blob to message on commit. Expire abandoned uploads. Reject cross-account blob access. On region failover fence the previous writer; replay committed outbox and index events. On deletion propagate tombstones before reclaiming unreferenced blobs.
