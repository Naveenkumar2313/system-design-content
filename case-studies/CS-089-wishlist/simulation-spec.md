# CS-089 — Wishlist Simulation Specification

## Goal

Demonstrate multiple lists, guest/auth merge, save/remove, sharing/privacy, price/stock watches, notifications, pagination, and failover.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| users | Wishlist users | Slider | 1000000000 | 10000 | 5000000000 |
| average_items_per_user | Items/user | Slider | 50 | 1 | 1000 |
| save_remove_rps | Save/remove RPS | Slider | 2000000 | 1 | 50000000 |
| wishlist_read_rps | Wishlist read RPS | Slider | 5000000 | 1 | 50000000 |
| watches | Active watches | Slider | 20000000000 | 1000 | 100000000000 |
| guest_user_ratio | Guest ratio | Slider | 0.2 | 0 | 1 |
| shared_list_ratio | Shared list ratio | Slider | 0.05 | 0 | 1 |
| region_count | Regions | Slider | 20 | 1 | 100 |

## Required scenarios

1. Create named list/save/remove.
2. Duplicate add/remove race.
3. Guest save/account merge.
4. Duplicate merge replay.
5. Cross-device sync.
6. Public/private/link revoke.
7. Collaborative edit.
8. Price drop/stock watch.
9. Notification dedup/opt-out.
10. Large page cursor.
11. Catalog removal/stale.
12. Region/privacy failover.

## Output metrics

- Membership add/remove/duplicate/tombstone.
- Guest/account merge/dedup/conflict.
- List read/page/cache.
- Share view/edit/revoke.
- Watch trigger/dedup/lag.
- Notification send/delivery/opt-out.
- Region/privacy/catalog stale.
