# CS-098 — References

## Internal alignment
- Codorythm_250_Case_Studies.docx.pdf — Category E: E-Commerce, cases 81–100, entry 98 Design Black Friday Sale System. Catalogue inspected.
- Mentor CS-001 research.md — 18-section structure and nine-dimension rubric. Inspected for structure, not copied as architecture evidence.

## Public technical reading
The following are suggested primary documentation links; their current contents and availability have not been independently fetched in this session. They support further study, not claims about a retailer's internal implementation.

| Source | URL | Relevance |
|---|---|---|
| PostgreSQL transaction isolation | https://www.postgresql.org/docs/current/transaction-iso.html | Concurrent inventory updates |
| PostgreSQL explicit locking | https://www.postgresql.org/docs/current/explicit-locking.html | Row locks and deadlocks |
| AWS transactional outbox pattern | https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html | Atomic state and event persistence |
| AWS saga pattern | https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga.html | Cross-service compensation |
| Stripe idempotent requests | https://docs.stripe.com/api/idempotent_requests | Provider operation retries; verify provider-specific retention |
| Stripe webhooks | https://docs.stripe.com/webhooks | Asynchronous payment events |
| Google SRE: handling overload | https://sre.google/sre-book/handling-overload/ | Admission and load shedding |
| OWASP API Security | https://owasp.org/API-Security/ | Authorization and abuse controls |
| PCI Security Standards Council | https://www.pcisecuritystandards.org/ | Payment data handling requirements |

All workload, price, SLO and architecture figures in research.md are original educational assumptions. No production benchmark or retailer-specific architecture is asserted. Component CMP-001 follows the established project mapping; other IDs are intentionally unassigned.
