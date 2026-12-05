# CS-034 — Simulation Specification

## Goal

Demonstrate group fan-out, sequencing, offline sync, read/receipt state, media, large groups, queue failures, reconnect, and database/Redis behavior.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| messages_per_second | Messages/s | Slider | 30000 | 1 | 1000000 |
| average_group_size | Group members | Slider | 20 | 2 | 100000 |
| online_member_ratio | Online member ratio | Slider | 0.70 | 0 | 1 |
| fanout_mode | Fan-out mode | Select | hybrid | write / read / hybrid |
| retry_attempts | Retry attempts | Stepper | 5 | 0 | 20 |
| queue_workers | Queue workers | Slider | 5000 | 1 | 100000 |
| media_share | Media share | Slider | 0.10 | 0 | 1 |
| reconnect_share | Reconnect share | Slider | 0.05 | 0 | 1 |
| offline_backlog | Offline backlog | Slider | 100 | 0 | 100000 |

## Required scenarios

1. Send and deliver in a 20-member group.
2. Concurrent senders and sequence gaps.
3. Compare write/read/hybrid fan-out.
4. Offline cursor sync.
5. Duplicate ack and last-read sequence.
6. Removed member permission test.
7. Worker crash and retry.
8. Queue/DLQ outage.
9. Media upload and download.
10. 1-million-member group.
11. Reconnect storm.
12. Redis/DB failure.

## Acceptance checks

- Per-group sequence is unique and monotonic.
- Duplicate message ID returns original logical message.
- Offline sync has no duplicates.
- Removed member cannot read future messages.
- Large groups do not require per-member-per-message receipt rows.
- Push is independent of persistence.
