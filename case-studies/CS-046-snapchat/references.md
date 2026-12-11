# CS-046 — Snapchat references

## Source alignment

- Codorythm 250 Case Studies catalogue, Category C, entry 46 (provided reference).
- Mentor CS-001 research.md (provided reference): structure and weighted evaluation rubric.

## Evidence register

External links below are suggested primary documentation for independent verification; they were not fetched in this preparation. No private Snap architecture or measured workload is inferred from them.

| ID | Source | Relevance / limitation |
|---|---|---|
| R01 | [Snapchat Support](https://help.snapchat.com/) | Product terminology and current deletion/retention policies; verify current policy separately from proposed teaching rules |
| R02 | [Snap Privacy Center](https://values.snap.com/privacy/privacy-center) | Privacy disclosures; not an infrastructure specification |
| R03 | [Amazon S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) | Scoped time-limited object access; not immediate revocation by itself |
| R04 | [AWS transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) | Atomic local state and event publication |
| R05 | [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) | Unique recipient keys and relational invariants |
| R06 | [Apache Kafka documentation](https://kafka.apache.org/documentation/) | Durable event transport and consumer processing concepts |
| R07 | [OWASP API Security](https://owasp.org/www-project-api-security/) | Object-level authorization and resource consumption risks |
| R08 | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) | HTTP semantics and range requests |
| R09 | [Amazon S3 lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) | Asynchronous object lifecycle management; not authorization |

All workload, prices, lease durations, SLOs, storage replication and topology are proposed assumptions. Validate links and current product behavior before publication. Do not interpret this document as proof of Snapchat's actual implementation.
