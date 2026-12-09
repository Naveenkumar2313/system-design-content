# CS-058 — Social Notification Simulation Specification

## Goal

Demonstrate event ingestion, fan-out, preference, aggregation, dedup, push/email/SMS, retries/DLQ, realtime, and unread state.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| interactions_per_second | Interactions/s | Slider | 347000 | 1 | 10000000 |
| notification_eligible_share | Eligible share | Slider | 0.30 | 0 | 1 |
| push_share | Push share | Slider | 0.70 | 0 | 1 |
| email_share | Email share | Slider | 0.05 | 0 | 1 |
| sms_share | SMS share | Slider | 0.001 | 0 | 1 |
| duplicate_event_probability | Duplicate event | Slider | 0.01 | 0 | 1 |
| provider_failure_probability | Provider failure | Slider | 0.01 | 0 | 1 |
| aggregation_window_ms | Aggregation window | Slider | 60000 | 100 | 3600000 |
| recipient_fanout | Recipient fanout | Slider | 1 | 1 | 100000 |

## Required scenarios

1. Like → in-app/push.
2. Duplicate event.
3. Comment/mention/reply.
4. Follow/accept/friend.
5. Muted/blocked/preferences.
6. Invalid push token.
7. Email/SMS outage.
8. WebSocket disconnect.
9. Hot recipient fan-out.
10. Aggregation storm.
11. Worker crash/retry/DLQ.
12. Unread count reconcile.

## Acceptance checks

- Duplicate event no duplicate notification.
- Block/mute/preference honored.
- At-least-once channel may repeat but delivery ID dedupes.
- Aggregation stable.
- Provider failure bounded/DLQ.
- Realtime disconnect falls back to sync/feed.
