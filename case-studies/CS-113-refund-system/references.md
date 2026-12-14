# CS-113 — References

Catalogue and CS-001 template: supplied Codorythm materials, inspected for ID and structure. The architecture and numerical assumptions are original educational proposals.

Suggested public reading (URLs not independently fetched in this preparation):

- Stripe refund concepts: https://docs.stripe.com/refunds — lifecycle terminology, not private architecture.
- Stripe idempotency: https://docs.stripe.com/api/idempotent_requests — request replay concepts.
- PostgreSQL explicit locking: https://www.postgresql.org/docs/current/explicit-locking.html — row locking.
- PostgreSQL isolation: https://www.postgresql.org/docs/current/transaction-iso.html — transaction semantics.
- Transactional outbox: https://microservices.io/patterns/data/transactional-outbox.html — durable event intent.
- Raft: https://raft.github.io/ — consensus background.
- OWASP API Security: https://owasp.org/API-Security/ — authorization and API risks.

Provider contracts differ; no universal refund completion time or production implementation is asserted.
