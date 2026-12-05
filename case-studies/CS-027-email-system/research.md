# CS-027 — Design Email System

## A. Basic information
| Field | Value |
|---|---|
| Case Study ID | CS-027 |
| System name | Email System |
| Real-world reference | Internet email services |
| Category | COMMUNICATION & COLLABORATION |
| Category number | Not supplied |
| Case number | 27 |
| Difficulty | Advanced |
| Short description | Reliable asynchronous Internet messaging and mailbox access |
| Primary users | Individuals, organizations, administrators |
| Key concepts | SMTP, MX, MIME, IMAP, POP3, durable queues, SPF, DKIM, DMARC |
| Related component IDs | CMP-001 (Load Balancer); others TBD |
| Research status | Educational draft |
| Researcher | Unassigned |
| Reviewer | Unassigned |
| Last updated | 2026-12-05 |

### Scope and assumptions
Proposed provider architecture supporting local and external email, not a specific vendor topology. Web/mobile clients, authenticated submission, inbound SMTP, mailbox sync, attachments and search are included. Calendar, marketing campaigns and full end-to-end encryption are excluded. All capacity and SLO values are illustrative.

## 01 — Story
Alice writes an email with a PDF to Bob at another provider. Her client submits it; the service stores it durably and resolves the recipient domain's mail exchange (MX). The remote server temporarily refuses delivery, so the service retries later. Bob's provider accepts it, checks policy and stores it in his mailbox. His phone synchronizes the inbox when it reconnects. Acceptance by a remote server is not proof that Bob read the message.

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

## 04 — Naive Architecture
One application handles web access, SMTP, delivery, search and a single database. It is easy to build but remote delays block requests and database failures affect every feature.

## 05 — Problems
Remote SMTP timeouts consume workers; a crash between sending and recording status can cause duplicates; large attachments exhaust storage; noisy domains monopolize capacity; search competes with mailbox writes; abusive submissions damage reputation; one region creates a failure domain.

## 06 — Architecture Evolution
V1 single mail server and database. V2 replicated API and SMTP ingress behind protocol-appropriate load balancers. V3 durable submission/outbox and per-recipient delivery jobs, asynchronous SMTP workers, MX resolution and retries. V4 separates inbound policy, mailbox metadata, blob storage, search and sync. V5 assigns mailbox home regions with replicated data and fenced failover; regional ingress and egress pools isolate failures.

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

## 08 — Data Flow
Submission uploads content, commits metadata and outbox atomically, then acknowledges. Relay workers consume jobs, resolve MX, and classify SMTP responses per recipient. Inbound ingress checks policy, durably stages accepted mail and creates mailbox items asynchronously. Sync returns changes after a cursor; search results are filtered by current permissions. See data-flow.md for sequence diagrams.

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

## 10 — Scaling
Shard mailbox metadata by mailbox ID; partition delivery jobs by destination domain with fair scheduling and bounded concurrency. Separate attachment traffic from metadata; cache DNS respecting TTL. Scale inbound, outbound and sync independently. Use backpressure and per-account quotas. Keep mailbox ordering local, not globally ordered.

## 11 — Trade-offs
SMTP interoperability versus exactly-once delivery (not guaranteed); synchronous policy checks versus acceptance latency; async indexing versus immediate search; content deduplication versus privacy and deletion complexity; home-region writes versus cross-region latency. Prefer tenant-scoped deduplication and explicit retention policies.

## 12 — Cost
Illustrative storage at $0.02/GB-month: 3.285M GB × $0.02 = $65,700/month at modeled year-end replicated footprint. This is a hypothetical unit rate, not a vendor quote. Outbound traffic if all 40M daily recipient jobs carry 100 KB = 4 TB/day; at $0.05/GB, 30 days costs $6,000. Add compute, indexes, scanning, backups, requests and cross-region replication separately.

## 13 — Security
Require authenticated submission, TLS for client connections, transport policy for server-to-server delivery, encryption at rest, least privilege and mailbox isolation. Evaluate SPF, DKIM and DMARC with alignment; these do not prove content is safe. Protect against open relay, abusive sending, phishing and malicious attachments. Never expose Bcc recipients in delivered headers. Use safe rendering, restricted attachment access, audit logs and retention controls. Transport encryption is not end-to-end encryption.

## 14 — Observability
Track submission latency, durable acceptance rate, oldest queue age, retry rate by domain, SMTP response classes, local delivery latency, quarantine rate, mailbox sync lag, index freshness, storage growth and replication lag. Alert on sustained queue age and errors; avoid logging message bodies or credentials.

## 15 — Simulation
Learners send synthetic messages, observe queue buildup, trigger temporary/permanent remote failures and recover delivery. Compare durable and naive designs. Use the deterministic model in simulation-spec.md; it does not emulate a real SMTP server.

## 16 — Design Challenge
Handle a fivefold traffic spike while one destination domain temporarily rejects mail. Preserve accepted jobs, isolate healthy domains and show why retries cannot guarantee exactly-once delivery. Explain mailbox and search behavior during an index outage.

## 17 — AI Interview
1. Why acknowledge only after durable persistence? Expected: ownership transfers after acceptance.
2. What is the difference between SMTP and IMAP? Expected: transport versus mailbox access.
3. How do you handle mixed recipient responses? Expected: independent job states.
4. Why can retries duplicate mail? Expected: uncertain remote acceptance.
5. What do SPF, DKIM and DMARC establish? Expected: domain authorization, signatures and alignment policy, not content safety.
6. How do you prevent a slow domain from blocking others? Expected: fair queues and domain concurrency limits.

## 18 — Architecture Score
| Dimension | Proposed score / 5 | Rationale |
|---|---:|---|
| Scalability | 4 | Independent worker and mailbox partitions |
| Reliability | 4 | Durable jobs and retries; remote uncertainty remains |
| Security | 4 | Layered policy and isolation; no universal E2EE |
| Cost efficiency | 3 | Large replicated storage and scanning cost |
| Maintainability | 3 | Multiple asynchronous services |
| Observability | 4 | Queue and delivery metrics |

Total: 22/30, illustrative rubric, not a measured production score.
