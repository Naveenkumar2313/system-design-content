# CS-053 — Simulation Specification

## Goal

Demonstrate comment creation, nesting, duplicate prevention, cursor pagination, counters, moderation, realtime, notifications, hot threads, and outbox recovery.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| comments_per_second | Comments/s | Slider | 5787 | 1 | 100000 |
| read_per_write_ratio | Read/write ratio | Slider | 100 | 1 | 10000 |
| nested_depth_limit | Nest depth limit | Slider | 5 | 1 | 50 |
| thread_hot_share | Hot thread share | Slider | 0.01 | 0 | 1 |
| duplicate_probability | Duplicate probability | Slider | 0.05 | 0 | 1 |
| moderation_hold_probability | Moderation hold | Slider | 0.01 | 0 | 1 |
| realtime_viewers_per_thread | Realtime viewers | Slider | 1000 | 1 | 1000000 |
| cursor_page_size | Cursor page size | Slider | 20 | 5 | 100 |

## Required scenarios

1. Top-level/reply comment.
2. Duplicate retry.
3. Spam/moderation reject/pending.
4. Parent delete/tombstone.
5. Cursor pagination.
6. Hot thread/cache.
7. Comment like/counter drift.
8. Mention/reply notification.
9. Realtime broker outage.
10. Deep nesting flatten.
11. Edit/delete visibility.
12. Outbox publish failure.

## Acceptance checks

- One idempotent submission creates one comment.
- Reply parent belongs to same target.
- Deleted parent remains tombstone.
- Cursor page stable and no duplicates.
- Moderation/status controls visibility.
