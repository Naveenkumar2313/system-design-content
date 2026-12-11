# CS-047 — References and evidence register

The following are reference resources for product concepts and proposed building blocks. URLs are suggested official documentation entry points; live availability and exact page content have not been independently checked. No source is asserted to prove TikTok's private architecture or the numerical assumptions.

| ID | Resource | Relevance |
|---|---|---|
| R01 | [TikTok Help Center](https://support.tiktok.com/) | Product concepts, feeds, privacy and reporting |
| R02 | [TikTok Community Guidelines](https://www.tiktok.com/community-guidelines/) | Public policy context, not implementation |
| R03 | [RFC 8216 — HTTP Live Streaming](https://www.rfc-editor.org/rfc/rfc8216) | Manifest and segment delivery |
| R04 | [AWS S3 multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html) | Resumable multipart upload pattern |
| R05 | [Apache Kafka documentation](https://kafka.apache.org/documentation/) | Durable event streams and consumer concepts |
| R06 | [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html) | Transaction and concurrency concepts |
| R07 | [OWASP API Security](https://owasp.org/www-project-api-security/) | Authorization and API threat modeling |
| R08 | [OpenTelemetry documentation](https://opentelemetry.io/docs/) | Traces, metrics and logs |
| R09 | [FFmpeg documentation](https://ffmpeg.org/documentation.html) | Media processing concepts |
| R10 | Codorythm 250 Case Studies catalogue, case 47 | Official title and category |
| R11 | Mentor CS-001 research.md | Section structure and weighted rubric |

## Evidence boundaries
R01–R02 are product/policy references; R03–R09 describe general technical mechanisms. The proposed state machine, ranking formula, worker counts, workload, retention, cost and SLOs are original educational assumptions. R10–R11 establish catalogue and template alignment only. Verify current documentation before implementation; do not attribute the proposed architecture to TikTok.
