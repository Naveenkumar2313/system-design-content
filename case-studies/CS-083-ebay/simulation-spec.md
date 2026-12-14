# CS-083 — eBay-like Marketplace Simulation Specification

## Goal

Demonstrate fixed-price and auction listings, concurrent proxy bids, increment/winner, close, realtime, payment, shipping, reputation, protection, and region failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| active_listings | Active listings | Slider | 1000000000 | 10000 | 10000000000 |
| bids_per_second | Bids/s | Slider | 1000000 | 1 | 100000000 |
| auctions_closing_per_day | Auctions close/day | Slider | 50000000 | 100 | 1000000000 |
| watchers_per_auction | Watchers/auction | Slider | 1000 | 1 | 1000000 |
| concurrent_bidders | Concurrent bidders | Slider | 50000000 | 100 | 500000000 |
| realtime_events_per_second | Realtime events/s | Slider | 10000000 | 1 | 100000000 |
| search_rps | Search RPS | Slider | 5000000 | 1 | 50000000 |
| close_worker_failure_probability | Close failure | Slider | 0.001 | 0 | 1 |

## Required scenarios

1. Concurrent bids to same auction.
2. Duplicate/idempotent bid.
3. Proxy max tie/equal policy.
4. Bid after close deadline.
5. Reserve unmet unsold.
6. Buy-It-Now race.
7. Close worker loss/replay.
8. Realtime disconnect/snapshot.
9. Search stale auction state.
10. Payment timeout/winner reconcile.
11. Seller shipping/dispute.
12. Region failover.

## Output metrics

- Bid success/reject/sequence/latency.
- Current winner/proxy invariants.
- Close delay/CAS/outcome/order.
- Realtime connection/fanout/drop.
- Search freshness/listing stale.
- Payment/shipping/dispute.
- Reputation/fraud/protection.
