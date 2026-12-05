# CS-027 — Data Flow

## 1. Authenticated submission and external delivery
```mermaid
sequenceDiagram
 participant C as Client
 participant S as Submission
 participant B as Blob store
 participant D as Metadata and outbox
 participant Q as Delivery queue
 participant W as SMTP worker
 participant R as DNS resolver
 participant M as Remote MX
 C->>S: Authenticated envelope and MIME
 S->>B: Persist content
 S->>D: Commit submission and recipient intents
 S-->>C: Accepted (not delivered)
 D->>Q: Publish jobs idempotently
 Q->>W: Lease recipient job
 W->>R: Resolve MX
 W->>M: SMTP transaction
 alt 2xx final acceptance
 M-->>W: Accepted
 W->>D: Record remote acceptance
 else Temporary failure
 M-->>W: 4xx or timeout
 W->>D: Schedule retry
 else Permanent failure
 M-->>W: 5xx
 W->>D: Mark failed and notify sender
 end
```
## 2. Incoming mail
```mermaid
sequenceDiagram
 participant R as Remote MTA
 participant I as SMTP ingress
 participant P as Policy service
 participant D as Durable staging
 participant M as Mailbox service
 participant X as Search index
 R->>I: Envelope and message
 I->>P: Recipient and policy checks
 alt Accept
 I->>D: Persist content and delivery intent
 I-->>R: 250 acceptance
 D->>M: Create mailbox item idempotently
 M->>X: Publish index change
 else Reject or defer
 I-->>R: Appropriate 5xx or 4xx
 end
```
## 3. Offline synchronization and search
```mermaid
sequenceDiagram
 participant C as Client
 participant A as Sync API
 participant M as Mailbox store
 participant X as Search
 C->>A: Authenticate and request changes after cursor
 A->>M: Authorized mailbox changes
 M-->>A: Items, flags, deletions, next cursor
 A-->>C: Apply changes
 C->>A: Search query
 A->>X: Tenant-scoped query
 A->>M: Recheck access and current item state
 A-->>C: Authorized results
```
## Edge cases and invariants
- Submission retry uses a client idempotency key scoped to the authenticated account; identical Message-ID alone is not a safe deduplication key.
- Mixed SMTP recipient replies update each job independently. A final DATA rejection applies to recipients accepted for that transaction.
- Remote acceptance followed by a lost response is ambiguous; retry may duplicate delivery.
- If a cursor expires, perform a full authorized mailbox resync. IMAP UID validity changes require client reconciliation.
- Quarantined content is not exposed through ordinary inbox or search. Avoid backscatter from rejected inbound spam.
- Blob uploads without committed metadata are reclaimed after a safe grace period. Never delete content referenced by retained mailbox items.
