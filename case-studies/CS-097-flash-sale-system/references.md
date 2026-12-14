# CS-097 — Research References and Evidence Register

## Supplied documents

1. Codorythm 250 Case Studies catalogue.
2. System Design Knowledge Library.

## Technical references

- Redis atomic counters: https://redis.io/docs/latest/develop/commands/
- DynamoDB transactions: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html
- Kafka: https://kafka.apache.org/documentation/
- SAGA pattern: https://microservices.io/patterns/data/saga.html
- Stripe idempotency: https://docs.stripe.com/api/idempotent_requests
- CDN caching: https://cloud.google.com/cdn/docs/caching
- Rate limiting: https://datatracker.ietf.org/doc/html/rfc6585
- Bot management: https://cloud.google.com/security/bot-management

## Claims requiring verification

- Proprietary retailer/marketplace flash-sale, queue, counter, inventory, payment, cache, bot, rollback, and region implementation.
- Exact stock split, lease, queue, campaign, and reconciliation behavior.

## Evidence boundaries

Architecture and capacities are educational estimates. Production use requires workload benchmarks, atomic counter tests, queue fairness, CDN/cache behavior, payment reconciliation, bot/fraud review, stock/region policy, and rollback drills.
