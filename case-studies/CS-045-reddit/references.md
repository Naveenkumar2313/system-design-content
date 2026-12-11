# CS-045 — References and Evidence Register

## Source alignment
- Codorythm_250_Case_Studies.docx.pdf, Category C, case 45: Design Reddit. Local catalogue inspected.
- Mentor CS-001 research.md: local reference for the 18-section structure and weighted rubric, inspected.

## Public technical references
The following are suggested primary documentation sources for implementation review. URLs were not independently fetched during preparation; no claim of verified Reddit internals is made.

| Source | URL | Relevance |
|---|---|---|
| Reddit Help | https://support.reddithelp.com/ | Product concepts, communities, voting and moderation |
| Reddit API documentation | https://www.reddit.com/dev/api/ | Public API concepts and entities |
| PostgreSQL constraints | https://www.postgresql.org/docs/current/ddl-constraints.html | Unique vote identity and referential integrity |
| PostgreSQL transaction isolation | https://www.postgresql.org/docs/current/transaction-iso.html | Concurrent mutations |
| AWS transactional outbox guidance | https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html | Durable event publication |
| Apache Kafka documentation | https://kafka.apache.org/documentation/ | Partitioned event transport and replay |
| OWASP API Security | https://owasp.org/API-Security/ | Object authorization and API abuse prevention |
| RFC 9110 | https://www.rfc-editor.org/rfc/rfc9110 | HTTP semantics |

## Evidence boundaries
Community-centric discussion and voting are reference-product concepts. Schema, ranking formula, worker sizing, SLOs, regional ownership, cost and simulation equations are proposed educational design choices. The hot-score formula is not Reddit's formula. No production metrics, vendor prices or private topology are asserted. Verify public documentation before external publication. Component IDs other than CMP-001 remain TBD pending the component catalogue.
