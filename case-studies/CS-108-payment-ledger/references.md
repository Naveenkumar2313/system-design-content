# CS-108 — References

The catalogue and CS-001 mentor template establish the case identity and structure. The following public documentation is suggested for further verification; URLs were not fetched during preparation. The architecture, examples and sizing are proposed, not vendor claims.

| Reference | Relevance |
|---|---|
| [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html) | Atomic posting and serialization retries |
| [PostgreSQL explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html) | Deterministic account locking |
| [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) | Unique economic keys and row constraints |
| [Kafka documentation](https://kafka.apache.org/documentation/) | Durable event log and delivery semantics |
| [Raft paper](https://raft.github.io/raft.pdf) | Consensus and leader safety |
| [Stripe balance transactions](https://docs.stripe.com/api/balance_transactions) | Public example of payment balance transaction records, not internal architecture |
| [OWASP API Security](https://owasp.org/API-Security/) | API authorization and validation |

All numerical assumptions are defined in research.md. Accounting examples are simplified educational policies requiring professional review before real-world use.
