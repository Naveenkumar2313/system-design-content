# CS-027 — Design Email System

> **Content status:** Educational reference design. This document proposes a scalable, highly available email communication system supporting email transmission, mailbox management, attachment storage, spam filtering, message synchronization and reliable delivery through standard email protocols; it does not claim to describe any vendor's private production architecture. Numerical workload and performance values are illustrative assumptions.
>
> **Source alignment:** The Codorythm case-study catalogue identifies this as Case Study 27 in Category B: Communication & Collaboration. The required structure follows the 18-section case-study template.
## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-027 |
| System name | Email System |
| Real-world reference | Internet email services |
| Category | COMMUNICATION & COLLABORATION |
| Category number | B |
| Case number | 27 |
| Difficulty | Advanced |
| Short description | Reliable asynchronous Internet messaging and mailbox access |
| Primary users | Individuals, organizations, administrators |
| Key concepts | SMTP, MX, MIME, IMAP, POP3, durable queues, SPF, DKIM, DMARC |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-10 |

### Scope and assumptions
Proposed provider architecture supporting local and external email, not a specific vendor topology. Web/mobile clients, authenticated submission, inbound SMTP, mailbox sync, attachments and search are included. Calendar, marketing campaigns and full end-to-end encryption are excluded. All capacity and SLO values are illustrative. The original draft and companion data-flow and simulation specifications define the baseline; expanded architectural explanations and additional recovery targets are proposed educational decisions. The protocol evidence register remains pending live verification and human review.

## 01 — Story

Alice writes an email with a PDF to Bob at another provider. Her client submits it; the service stores it durably and resolves the recipient domain's mail exchange (MX). The remote server temporarily refuses delivery, so the service retries later. Bob's provider accepts it, checks policy and stores it in his mailbox. His phone synchronizes the inbox when it reconnects. Acceptance by a remote server is not proof that Bob read the message.

### Actors and responsibilities

- Sender: composes a message, chooses recipients and submits it using an authenticated account.
- Recipient: reads, organizes and synchronizes mail across devices.
- Mail transfer agent (MTA): exchanges messages with other mail servers using SMTP.
- Administrator: manages domain configuration, quotas, abuse policies and retention.

### Core user journey and boundaries

A successful submission means the provider has accepted responsibility for processing the message, not that the destination has accepted it. The sender sees separate states for queued, remote accepted and permanently failed recipients. A message addressed to three people may have three different delivery outcomes. The sent folder represents the sender's copy, while the delivery queue represents outstanding work; neither is a read receipt.

SMTP transports mail between servers, whereas IMAP synchronizes mailbox state. POP3 offers simpler retrieval and does not provide the same rich folder synchronization. MIME describes encoded message bodies and attachments; it is not a transport protocol. The proposed service separates these responsibilities so that a slow external destination cannot prevent users from reading existing mail.

---

## 02 — Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR01 | Authenticate users and submit mail | Must |
| FR02 | Send and receive Internet mail through SMTP | Must |
| FR03 | Store inbox, sent mail, drafts and folders | Must |
| FR04 | Synchronize mailbox changes through IMAP or API; optional POP3 retrieval | Must |
| FR05 | MIME attachments and size limits | Must |
| FR06 | Temporary retries and permanent failure notifications | Must |
| FR07 | Spam filtering, authentication checks and quarantine | Must |
| FR08 | Permission-filtered search and notifications | Should |

Targets: 99.95% submission availability, regional p95 durable submission acknowledgment below 300 ms excluding upload, local delivery below 2 seconds under healthy conditions. External delivery time is not guaranteed. No acknowledged mail lost after one replica failure.

### Non-functional requirements

| ID | Requirement | Proposed target or invariant |
|---|---|---|
| NFR01 | Submission availability | 99.95% monthly; about 21.6 minutes of equivalent downtime in 30 days |
| NFR02 | Submission latency | p95 below 300 ms after upload, within home region |
| NFR03 | Local delivery | Below 2 seconds under healthy design load; measure percentile separately |
| NFR04 | Durability | Acknowledged content and delivery intent survive one replica failure |
| NFR05 | Consistency | Mailbox mutations and change records commit together |
| NFR06 | Isolation | Every mailbox and attachment operation checks current authorization |
| NFR07 | Recovery | Bounded retries, fair domain scheduling and explicit regional recovery policy |
| NFR08 | Privacy | Minimize content in telemetry; enforce retention and deletion |

### Acceptance criteria

A submission retry with the same account-scoped idempotency key returns the existing submission, rather than creating new recipient jobs. A key reused with different content is rejected. A successful inbound SMTP response is sent only after content and delivery intent are durable. Search may lag, but must never return an unauthorized or deleted mailbox item. External delivery latency is tracked separately from the local SLO because remote servers are outside the provider's control.

Out of scope: calendar, bulk marketing infrastructure, implementing a new end-to-end encryption protocol and guaranteeing delivery or reading at another provider.

---

## 03 — Scale

| Assumption | Value |
|---|---:|
| Daily active users | 2 million |
| Submitted messages/day | 20 million |
| Inbound external messages/day | 10 million |
| Average recipients/submission | 2 |
| Peak multiplier | 5 |
| Average encoded message size | 100 KB |
| Retention modeling window | 365 days |

Submission average = 20M/86400 = 231.5/s; peak = 1158/s rounded up. External inbound peak = 579/s. Assume all submitted recipients external for outbound capacity: 2316 recipient jobs/s peak. Unique submitted plus inbound content = 3 TB/day, 1.095 PB/year before replication; three copies = 3.285 PB. Mailbox references, indexes, retries and backups add overhead. Decimal units; actual attachment sizes vary widely.

### Capacity calculations and interpretation

| Quantity | Calculation | Result |
|---|---|---:|
| Daily recipient jobs | 20 million × 2 | 40 million |
| Average outbound jobs/s | 40 million / 86,400 | 462.96 |
| Peak outbound jobs/s | 1,158 × 2 | 2,316 |
| Peak submitted content ingress | 1,158 × 100 KB | 115.8 MB/s |
| Peak external inbound content | 579 × 100 KB | 57.9 MB/s |
| Combined peak content ingress | 115.8 + 57.9 | 173.7 MB/s |
| Peak outbound payload | 2,316 × 100 KB | 231.6 MB/s |
| Thirty-day new content | 3 TB × 30 | 90 TB |

All values use decimal units. The encoded size includes MIME overhead; do not add base64 expansion again unless starting with unencoded attachment bytes. The storage estimate assumes unique submitted and inbound content, one year of retention and no compression or deletion. Mailbox copies can reference content within an authorized storage boundary, but their flags, folders and retention obligations remain independent.

At the simulation's relay capacity of 3,000 attempts/s, healthy peak jobs leave 684 attempts/s of spare capacity. This is not a real server benchmark: actual throughput depends on connection reuse, remote response time, retry volume and message size. A worker pool sized for 2,316 jobs/s with a hypothetical mean attempt duration of two seconds needs roughly 4,632 concurrent attempts by Little's law, assuming stable flow. Measure actual durations and enforce domain limits before provisioning.

### Production sizing questions

Measure message size percentiles, attachment fraction, recipient distribution, mailbox reads per user, connection duration, retry amplification, destination concentration and retention by tenant. The mean message size hides large messages, and a daily average hides morning peaks. Separate bandwidth, object operations, metadata writes and index growth in capacity tests.

---

## 04 — Naive Architecture

One application handles web access, SMTP, delivery, search and a single database. It is easy to build but remote delays block requests and database failures affect every feature.

### Simplest viable design

The first version accepts authenticated client submissions, stores a message in a relational database and uses an SMTP client to contact a destination. An inbound SMTP listener writes received mail into the same database. A web client queries mailbox rows and performs basic text search. This establishes the protocol boundaries without distributed infrastructure.

Diagram: `architecture.png`.

The naive design may attempt delivery synchronously, but it must not claim durable acceptance before persistence. If a remote server takes thirty seconds to respond, a request worker remains occupied for that time. A crash after remote acceptance but before recording the result leaves an uncertain delivery outcome. Storing large MIME bodies alongside frequently updated mailbox flags also makes database maintenance expensive.

### Why begin here?

The learner can validate envelope parsing, mailbox ownership and basic SMTP response handling before introducing queues. The next version should improve availability without changing the meaning of an accepted submission. The baseline is a teaching stage, not a production recommendation.

---

## 05 — Problems

Remote SMTP timeouts consume workers; a crash between sending and recording status can cause duplicates; large attachments exhaust storage; noisy domains monopolize capacity; search competes with mailbox writes; abusive submissions damage reputation; one region creates a failure domain.

### Bottleneck analysis

| Problem | Cause | User impact | Proposed improvement |
|---|---|---|---|
| Remote latency | Network calls on submission path | Slow send acknowledgment | Asynchronous recipient jobs |
| Commit/publish gap | Independent database and queue writes | Accepted mail may never be processed | Transactional outbox |
| Ambiguous acceptance | Lost final SMTP response | Possible duplicate delivery | Record uncertainty; bounded retry |
| Large payloads | Bodies stored with hot metadata | Slow mailbox queries | Separate immutable blob storage |
| Domain skew | One destination consumes workers | Unrelated mail delayed | Fair queues and concurrency limits |
| Search contention | Full text scans on primary store | Slow writes and reads | Independent index |
| Stale index | Delayed deletion or permission update | Incorrect or unauthorized results | Authoritative item checks |
| Regional outage | Shared failure domain | Submission and mailbox disruption | Replication and fenced recovery |

A queue is useful only if its growth is observable and bounded by storage policy. When arrival exceeds service capacity for an extended period, adding retries can make the situation worse. Admission control should protect existing accepted work before accepting additional obligations. Domain-level isolation is necessary because increasing global capacity alone does not resolve a destination that is temporarily unavailable.

---

## 06 — Architecture Evolution

### V1 — Single application and database

See `architecture.png`. One service owns submission, SMTP ingress, mailbox access and delivery. The database stores message content and mailbox state. The architecture is simple to operate but couples external network delays with interactive requests.

### V2 — Replicated protocol endpoints

See `architecture-v2.png`. HTTP APIs use an application-aware load balancer, while SMTP and IMAP listeners require protocol-compatible connection routing. Long-lived connections remain attached to a healthy instance until reconnect. Shared durable storage replaces local-only state. Replication removes an application instance as a single point of failure but does not by itself solve remote delivery delays.

### V3 — Durable asynchronous delivery

See `architecture-v3.png`. Persist the MIME blob, then atomically commit submission metadata and recipient intents. An outbox relay publishes jobs idempotently. Workers lease jobs, resolve destination MX records and update recipient-specific outcomes. Expired leases allow recovery after worker failure. A lease prevents simultaneous ordinary processing but cannot guarantee exactly-once remote delivery if a worker loses contact after acceptance.

### V4 — Independent mailbox and policy services

See `architecture-evolved.png`. Inbound SMTP stages accepted content and mailbox delivery intent. Mailbox workers create items idempotently and emit change events for search and synchronization. Separate storage for immutable content and mutable mailbox metadata allows each to scale according to its own workload. Policy services apply inbound checks and account quotas; indexing remains off the durable acceptance path.

### Global evolution

See `architecture-global.png`. Regional ingress pools route accepted work to authoritative mailbox or submission ownership. A region may acknowledge only after the required durable commit. Regional egress pools isolate failures and maintain domain-level fairness. Use a fenced writer epoch when promoting a standby so two regions cannot independently mutate the same mailbox or claim the same job ownership. Asynchronous replication introduces a regional loss window; a proposed RPO of 60 seconds and RTO of 15 minutes are planning goals, not guarantees. A zero regional RPO would require stronger cross-region durability and higher write latency.

---

## 07 — Components

| Component | Responsibility |
|---|---|
| Submission service | Authenticate, enforce quotas, validate envelope and persist content/job intent |
| SMTP ingress | Receive external mail, validate recipient, apply policy and acknowledge only durable acceptance |
| Outbox / queue | Persist per-recipient delivery state and schedule retry |
| SMTP workers | Resolve MX, negotiate transport, record recipient-specific responses |
| Policy service | SPF/DKIM/DMARC evaluation, spam scoring, attachment scanning |
| Mailbox service | Folder membership, flags, stable IDs and change cursor |
| Blob store | Immutable MIME content and attachment objects |
| Search index | Asynchronous authorized mailbox indexing |
| Sync service | IMAP/API changes and reconnect recovery |
| DNS resolver | Cached MX and authentication records |

Data model: Message(content_id, envelope, blob_key); Delivery(job_id, recipient, status, attempt, next_attempt); MailboxItem(mailbox_id, uid, content_id, flags, folder); Change(mailbox_id, sequence, operation). Envelope recipients differ from visible headers. Use tenant-scoped authorization on every mailbox lookup.

### Component catalogue mapping

| Component ID | Component | Role |
|---|---|---|
| CMP-001 | Load Balancer | Healthy endpoint selection and connection admission |
| TBD | Submission, SMTP ingress | Authenticated and federated acceptance |
| TBD | Durable queue, relay workers | Recipient delivery and retry scheduling |
| TBD | Mailbox, blob and search stores | Content, metadata and retrieval |
| TBD | DNS, policy and sync services | Routing, trust checks and client changes |

Only CMP-001 is confirmed in the supplied component mapping. Other identifiers remain TBD rather than inventing catalogue entries.

### Data design and consistency

| Entity | Key / invariant |
|---|---|
| Submission | Account ID plus client idempotency key is unique |
| Content | Opaque content ID; immutable blob with checksum and size |
| Delivery | Unique submission and envelope recipient intent; state and lease version |
| Mailbox item | Mailbox-scoped stable internal ID; folder-specific IMAP UID |
| Mailbox change | Monotonic sequence within mailbox; mutation committed with change |
| Outbox event | Stable event ID; consumers tolerate duplicate publication |

The visible Message-ID header is not a reliable unique submission key. It may be reused or supplied by external senders. IMAP UIDs are scoped to a mailbox folder and UIDVALIDITY epoch; moving a message can assign a new destination UID. Internal stable IDs may remain unchanged. The content object is deleted only when no retained references or legal holds require it. Orphan uploads are reclaimed after a grace period and a reference check.

---

## 08 — Data Flow

Submission uploads content, commits metadata and outbox atomically, then acknowledges. Relay workers consume jobs, resolve MX, and classify SMTP responses per recipient. Inbound ingress checks policy, durably stages accepted mail and creates mailbox items asynchronously. Sync returns changes after a cursor; search results are filtered by current permissions. See data-flow.md for sequence diagrams.

### Flow A — Authenticated submission and external delivery

1. Authenticate the account, validate envelope recipients, enforce size and quota limits, and accept the encoded MIME body.
2. Persist the content object with checksum and required replication. Commit submission metadata, recipient intents and outbox records in one transaction.
3. Return accepted status to the client. The sent item can be created idempotently from the committed submission.
4. Publish recipient jobs; a worker leases a ready job and resolves the destination domain's MX records. Cache DNS responses according to TTL and distinguish temporary resolution failures from permanent ones.
5. Exchange SMTP commands and classify recipient responses. A final successful DATA response transfers responsibility to the remote server for recipients accepted in that transaction. A final rejection applies to that accepted recipient set.
6. Persist the result or schedule a retry. Notify the authenticated sender of permanent failure or expiry, without exposing other recipients' private information.

### Flow B — Inbound mail

The remote MTA connects to SMTP ingress. The service validates recipients and applies policy before acceptance where possible. A temporary resource failure returns a temporary response; a permanent policy or recipient rejection returns a permanent response. If accepted, durable staging contains content and delivery intent before the final 250 response. A mailbox worker creates the authorized mailbox item once and publishes an index change. Quarantined mail follows a separate authorized review path and does not appear in ordinary search.

### Flow C — Offline synchronization and search

A client authenticates and requests changes after its mailbox cursor. The service returns additions, flag updates and deletions with a new cursor. The client persists the cursor after applying the batch. If the cursor is expired, obtain an authorized snapshot and resume from a consistent watermark. For IMAP, UIDVALIDITY changes require reconciliation. Search first retrieves tenant-scoped candidates and then rechecks current mailbox item state and access before returning subjects, snippets or attachments.

### Example delivery record

```json
{
  "job_id": "job_101",
  "submission_id": "sub_42",
  "recipient": "recipient@example.net",
  "status": "retry_wait",
  "attempt": 1,
  "next_attempt_at": "2026-12-10T10:10:00Z",
  "last_response_class": "4xx"
}
```

This is a proposed internal record, not an SMTP wire format. States are queued, leased, retry_wait, remote_accepted, permanent_failed and expired. A timeout after DATA is recorded as uncertain; retry policy may cause a duplicate at the destination. Remote accepted is never displayed as read. Bcc recipients are carried in the envelope without exposing the full recipient list in delivered headers.

---

## 09 — Failure Scenarios

| Failure | Response |
|---|---|
| Remote 4xx / DNS temporary failure | Backoff with jitter, domain limits, bounded retry lifetime |
| Remote 5xx | Permanent failure for affected recipient; notify authenticated sender |
| Timeout after DATA | Outcome uncertain; retry may duplicate remote delivery |
| Queue unavailable | Durable outbox accumulates; reject new submissions if durable storage unavailable |
| Blob unavailable | Do not acknowledge content that cannot be durably stored |
| Index lag | Mailbox remains authoritative; expose search freshness |
| Region outage | Fence old writer, promote eligible replica; disclose replication RPO |

### Additional recovery cases

| Failure | Detection | Recovery and invariant |
|---|---|---|
| Client loses acknowledgment | Repeated idempotency key | Return original submission; no new jobs |
| Worker crashes while leased | Lease expiry | Recover job; preserve attempt history |
| Mailbox worker crashes after commit | Replayed event | Unique delivery intent prevents duplicate local item |
| Attachment upload orphaned | Unreferenced object scan | Reclaim only after grace period |
| Cursor expires | Cursor validation | Authorized snapshot and new watermark |
| Permission revoked | Policy or item version change | Deny subsequent reads and search snippets |

### Recovery example

If the relay is unavailable for 60 seconds at peak, the outbox accumulates 2,316 × 60 = 138,960 recipient jobs, assuming durable submission continues and no attempts occur. After restoration at 3,000 attempts/s with healthy destinations and continuing peak arrivals, net drain is 684 jobs/s. The ideal drain time is 138,960 / 684 = 203.16 seconds, or 204 whole seconds. This excludes retries and remote latency. Operators should monitor oldest job age as well as queue length, because a small queue can still contain a severely delayed destination.

A single-node durability claim requires content and metadata to be replicated before acknowledgment. A regional disaster is a separate failure class. Do not promote a stale standby without fencing and an explicit decision about potential loss; do not silently label uncertain remote delivery as failed or successful.

---

## 10 — Scaling

Shard mailbox metadata by mailbox ID; partition delivery jobs by destination domain with fair scheduling and bounded concurrency. Separate attachment traffic from metadata; cache DNS respecting TTL. Scale inbound, outbound and sync independently. Use backpressure and per-account quotas. Keep mailbox ordering local, not globally ordered.

### 10× traffic

At ten times the baseline, peak submission becomes 11,580/s and outbound jobs 23,160/s before retries. Split API and SMTP ingress capacity, shard mailbox metadata and scale relay workers independently. With the same hypothetical 3,000 attempts/s per relay pool, eight pools provide only 24,000 attempts/s, leaving little spare capacity. Provision additional headroom based on measured retry rates and destination limits.

### 100× traffic

Distribute mailboxes across cells, each containing its own storage, queue and index capacity. Use domain-aware scheduling across workers, while preserving fair access for small destinations. Avoid placing all jobs for a large destination on one physical partition; partition further by job ID while coordinating destination concurrency. Separate hot metadata from large payload transfer and apply per-tenant quotas.

### 1,000× traffic

Introduce regional cells with independent failure domains and automated placement. Route mailbox operations to the authoritative region, use controlled migration and maintain writer epochs. Scale storage and egress budgets separately from CPU. A large destination's acceptance rate remains an external limit even when internal capacity increases.

### Scaling decision checklist

Measure connection count, bytes/s, queue age, retry amplification, per-domain saturation, mailbox mutation latency, storage operations and index lag. Scale the constrained resource rather than every service together. Test bursts, outages and recovery under realistic size distributions; avoid extrapolating deterministic simulation throughput into a production SLO.

---

## 11 — Trade-offs

SMTP interoperability versus exactly-once delivery (not guaranteed); synchronous policy checks versus acceptance latency; async indexing versus immediate search; content deduplication versus privacy and deletion complexity; home-region writes versus cross-region latency. Prefer tenant-scoped deduplication and explicit retention policies.

### Architecture decision records

| Decision | Selected option | Benefit | Sacrifice / revisit trigger |
|---|---|---|---|
| Submission | Durable async acceptance | Remote delay off client path | Queue operations; revisit on queue age growth |
| Delivery semantics | Retryable SMTP | Interoperability and recovery | Remote duplicates possible |
| Content storage | Blob plus metadata | Independent scaling | Orphan cleanup and reference management |
| Search | Async index | Lower write contention | Eventual freshness; recheck access |
| Region | Home-region ownership | Simpler mailbox consistency | Remote latency and disaster recovery trade-off |
| Deduplication | Authorized scope only | Reduced storage without cross-tenant lookup | Less savings than global deduplication |

Record context, alternatives, chosen option, rationale, gains, sacrifices and revisit conditions. For example, synchronous search indexing could improve freshness but makes search outages affect submission. The selected asynchronous approach preserves core mailbox access and exposes index lag. Revisit only if measured freshness fails the product requirement and an alternative can preserve availability and authorization.

---

## 12 — Cost

Illustrative storage at $0.02/GB-month: 3.285M GB × $0.02 = $65,700/month at modeled year-end replicated footprint. This is a hypothetical unit rate, not a vendor quote. Outbound traffic if all 40M daily recipient jobs carry 100 KB = 4 TB/day; at $0.05/GB, 30 days costs $6,000. Add compute, indexes, scanning, backups, requests and cross-region replication separately.

### Cost categories and estimation worksheet

| Category | Quantity to measure | Cost expression |
|---|---|---|
| Content storage | Retained replicated GB-month | GB-month × storage rate |
| Metadata | Provisioned capacity and operations | Node hours + operation charges |
| Relay and ingress | Worker hours, connections | Hours × compute rate |
| Network | Outbound bytes and replication | GB × applicable transfer rate |
| Search | Index bytes, replicas, query load | Capacity + operations |
| Policy | Scanned bytes and messages | Compute or service charges |
| Backup and recovery | Retained snapshots and restore tests | Storage + transfer + operations |

The year-end storage estimate of $65,700/month is a steady footprint estimate, not the first month's bill. Under the same assumptions, 30 days of new content is 90 TB raw or 270 TB with three copies. At the hypothetical $0.02/GB-month, that end-of-month footprint costs $5,400/month if held for a full month. Actual accrued charges depend on daily growth and billing method. The outbound example is 120 TB/month, or 120,000 GB × $0.05 = $6,000, before retry and protocol overhead.

Do not multiply by three again if a managed storage price already includes replication. Model deletion, retention, legal holds, attachment size and retry amplification separately. These are illustrative unit rates from the original draft, not current provider prices. A full budget requires selected region, service tier, pricing date and measured usage.

---

## 13 — Security

Require authenticated submission, TLS for client connections, transport policy for server-to-server delivery, encryption at rest, least privilege and mailbox isolation. Evaluate SPF, DKIM and DMARC with alignment; these do not prove content is safe. Protect against open relay, abusive sending, phishing and malicious attachments. Never expose Bcc recipients in delivered headers. Use safe rendering, restricted attachment access, audit logs and retention controls. Transport encryption is not end-to-end encryption.

### Threats and controls

| Risk | Proposed defensive control |
|---|---|
| Unauthorized mailbox access | Account-scoped authorization on every item and blob request |
| Abusive submissions | Authenticated submission, quotas, rate limits and abuse review |
| Open relay | Permit relay only for authorized accounts or accepted local recipients |
| Spoofed sender domains | SPF, DKIM and DMARC evaluation with alignment |
| Harmful attachments | Size limits, scanning, quarantine and safe rendering |
| Transport interception | TLS and applicable server-to-server transport policy |
| Privacy leakage | Redacted logs, Bcc handling and restricted content access |
| Stale search authorization | Recheck current item access before returning any content |

SPF checks whether a sending host is authorized for the relevant envelope identity. DKIM verifies a domain signature over selected message fields and body content. DMARC evaluates alignment of the visible From domain with a passing SPF or DKIM identity and applies the published policy. These mechanisms do not establish that a message is harmless or that a particular person wrote it. MTA-STS can express transport security requirements for supporting sending systems; it is not end-to-end encryption.

### Validation rules

Treat all incoming headers, filenames and HTML as untrusted. Restrict attachment downloads to authorized mailbox references. Reject or defer inbound mail during SMTP where appropriate instead of generating unsolicited failure messages to potentially forged senders. Apply retention and legal hold policy consistently to content, metadata, search and backups. The existing `references.md` lists RFC 5321, 5322, 2045, 6409, 9051, 1939, 7208, 6376, 7489 and 8461 as candidate protocol evidence; updates and errata still require review.

---

## 14 — Observability

Track submission latency, durable acceptance rate, oldest queue age, retry rate by domain, SMTP response classes, local delivery latency, quarantine rate, mailbox sync lag, index freshness, storage growth and replication lag. Alert on sustained queue age and errors; avoid logging message bodies or credentials.

### Metrics and alerts

| Metric | Type | Purpose |
|---|---|---|
| submission_latency_ms | Histogram | Durable acceptance performance |
| submission_accepted_total | Counter | Accepted obligations |
| recipient_attempt_total | Counter | Relay work and retry amplification |
| oldest_ready_job_seconds | Gauge | Delivery backlog age |
| delayed_retry_jobs | Gauge | Outstanding retry work |
| smtp_outcome_total | Counter | Temporary, permanent and accepted outcomes |
| local_delivery_latency_ms | Histogram | Inbound staging to mailbox |
| index_backlog_items | Gauge | Search freshness |
| replication_lag_seconds | Gauge | Recovery exposure |

Use opaque submission, job and event identifiers to trace stages. Do not log message bodies, authentication credentials or full recipient lists by default. Avoid unbounded per-recipient metric labels; aggregate by response class and controlled domain groups.

Proposed alerts include submission p95 above 300 ms for five minutes, oldest ready job above 60 seconds for five minutes, and sustained index backlog growth. These thresholds are illustrative and should be tuned using measured baselines. Separate internal acceptance errors from remote rejection rates so an external domain outage does not masquerade as an internal availability failure.

---

## 15 — Simulation

Learners send synthetic messages, observe queue buildup, trigger temporary/permanent remote failures and recover delivery. Compare durable and naive designs. Use the deterministic model in simulation-spec.md; it does not emulate a real SMTP server.

### Initial simulation controls (from simulation-spec.md)

| Control | Default | Meaning |
|---|---:|---|
| sends | 1158 | Offered submissions/s |
| recipients | 2 | External recipients per submission |
| writeCapacity | 1500 | Durable submissions/s |
| relayCapacity | 3000 | Recipient attempts/s |
| slowShare | 0.25 | Fraction assigned to slow domain |
| slowDown | false | Slow domain outage |
| retryDelay | 10 | Retry delay in seconds |
| maxAttempts | 5 | Maximum attempts |
| permanentRate | 0 | Permanent rejection fraction |
| inbound | 579 | Inbound messages/s |
| mailboxCapacity | 1000 | Local deliveries/s |
| indexCapacity | 1000 | Index updates/s |
| indexDown | false | Index outage |
| durableDown | false | Durable store outage |

### Deterministic model

Each tick is one second. Accepted = 0 when durableDown, otherwise min(sends, writeCapacity). Rejected = sends − accepted. New jobs = accepted × recipients. Assign floor(new jobs × slowShare) to the slow domain, and the remainder to the healthy domain. Release due retries, append new jobs, then alternate between nonempty domain FIFO queues up to relayCapacity. No job is attempted twice in one tick. During durableDown, pause relay attempts. Slow-domain outage schedules a retry at tick + retryDelay unless maxAttempts is reached; then expire. Other attempts use the specification's per-domain deterministic fractional accumulator for permanentRate; remaining attempts succeed.

Inbound accepted = 0 during durableDown, otherwise inbound. Local available = prior local queue + inbound accepted. Local delivered = 0 during durableDown, otherwise min(local available, mailboxCapacity). Next local queue = local available − local delivered. Index available = prior index queue + local delivered. Indexed = 0 during indexDown, otherwise min(index available, indexCapacity). Next index queue = index available − indexed.

### Experiments and expected outputs

| Experiment | Expected result |
|---|---|
| Healthy defaults | 1,158 accepted; 2,316 remote accepted; 579 local deliveries/tick |
| Relay capacity 1,000 | Ready backlog grows by 1,316/tick with healthy domains |
| Slow domain outage | Healthy domain continues; slow jobs retry or expire |
| Durable store outage | No new acceptance; existing jobs retained |
| Index outage | Inbox continues; index backlog grows by 579/tick |
| Permanent rate 1 | All attempted jobs fail permanently without retry |

After a 60-tick index outage, backlog is 34,740 items. Restoring index capacity to 1,000 with arrivals of 579 gives net drain 421/tick, requiring 83 ticks. Verify cumulative created jobs = remote accepted + permanent failures + expired + ready + delayed jobs. Verify inbound accepted = local delivered + local backlog, and local delivered = indexed + index backlog, using cumulative delivery counters. Reset clears queues and accumulators.

### Model warning

The simulation assumes immediate unambiguous remote responses, separate inbound staging capacity and external recipients only. It does not emulate SMTP, estimate real spam accuracy or infer latency from utilization. The naive comparison is conceptual unless separately implemented. The equations and controls above reproduce the supplied companion specification rather than inventing new simulation features.

---

## 16 — Design Challenge

Handle a fivefold traffic spike while one destination domain temporarily rejects mail. Preserve accepted jobs, isolate healthy domains and show why retries cannot guarantee exactly-once delivery. Explain mailbox and search behavior during an index outage.

### Learner deliverables and acceptance tests

Design the fivefold spike using the original peak of 1,158 submissions/s as the baseline: 5,790 offered submissions/s and 11,580 potential recipient jobs/s. At default write capacity only 1,500 submissions/s are accepted, producing 3,000 jobs/s. Explain why the remaining 4,290 submissions/s must not be reported as accepted. Choose revised write and relay capacity, quantify spare capacity, and explain the impact of temporary failures.

Submit a component diagram, submission and inbound sequences, data model, capacity worksheet, failure timeline, security controls and decision records. Demonstrate that a slow destination does not block healthy destinations, a lost client acknowledgment does not create new jobs, and an index outage does not prevent inbox delivery. Explain the remaining remote duplicate risk and distinguish local durability from regional disaster recovery. Use the simulation counters as evidence, not as a production benchmark.

---

## 17 — AI Interview

1. Why acknowledge only after durable persistence? Expected: ownership transfers after acceptance.
2. What is the difference between SMTP and IMAP? Expected: transport versus mailbox access.
3. How do you handle mixed recipient responses? Expected: independent job states.
4. Why can retries duplicate mail? Expected: uncertain remote acceptance.
5. What do SPF, DKIM and DMARC establish? Expected: domain authorization, signatures and alignment policy, not content safety.
6. How do you prevent a slow domain from blocking others? Expected: fair queues and domain concurrency limits.

### Additional interviewer question bank

| ID | Difficulty | Question | Strong answer should cover |
|---|---|---|---|
| Q07 | Intermediate | Why separate blobs and mailbox metadata? | Independent scaling, reference lifecycle |
| Q08 | Intermediate | How does a disconnected client synchronize? | Cursor, changes, snapshot, UIDVALIDITY |
| Q09 | Advanced | What if the queue publish fails after commit? | Transactional outbox and idempotent relay |
| Q10 | Advanced | How is regional failover made safe? | Writer fencing, replication lag, RPO/RTO |
| Q11 | Intermediate | Why recheck search results? | Current authorization and deletion state |
| Q12 | Advanced | How would you estimate recovery time? | Backlog divided by net drain rate, assumptions |

### Follow-up evaluation dimensions

Ask the learner to distinguish a successful RCPT response from final message acceptance, explain mixed recipient outcomes, and calculate queue growth with reduced capacity. Evaluate whether the learner identifies the boundary of provider responsibility and avoids claiming exactly-once SMTP delivery. Strong answers justify consistency, privacy, operational cost and recovery choices with evidence rather than product-name lists.

---

## 18 — Architecture Score

### Proposed evaluation rubric

| Dimension | Weight | Evidence |
|---|---:|---|
| Requirements completeness | 10 | User journeys, protocol boundaries and constraints |
| Scalability | 15 | Workload calculations, partitioning and domain fairness |
| Reliability | 15 | Durable acceptance, retry and recovery invariants |
| Latency and performance | 10 | Submission path, queue age and capacity measurements |
| Data design and consistency | 15 | Content references, idempotency, mailbox changes |
| Security | 10 | Authorization, transport policy and abuse prevention |
| Cost efficiency | 10 | Transparent storage, compute and network estimates |
| Trade-off justification | 10 | Alternatives and documented decisions |
| Observability and operations | 5 | Metrics, logs, traces and alerts |
| **Total** | **100** | |

### Scoring guidance

- 0: Missing or technically incorrect.
- 1: Mentioned without explanation.
- 2: Partially explained.
- 3: Correct and reasonably justified.
- 4: Detailed, measurable and handles edge cases.

Weighted score = sum of (dimension score / 4 × dimension weight). Require reviewer evidence and comments. Do not assign a measured score before validation. A false durable acknowledgment, cross-tenant disclosure or unsupported exactly-once claim requires remediation regardless of score. The previous illustrative 22/30 score is replaced by this mentor-aligned rubric, not converted into an unsupported new rating.
