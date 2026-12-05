# CS-022 — Research References and Evidence Register
## Source documents supplied for this task
No vendor-internal architecture documents supplied. This case study is a standalone proposed design.
## Evidence policy for interns
Prefer official documentation and standards. Record exact supported claims, publication and access dates, and reviewer approval. Distinguish public product behavior from implementation assumptions.
## Technical references to consult and verify during research
- Telegram FAQ: https://telegram.org/faq
- Telegram API updates: https://core.telegram.org/api/updates
- Telegram API files: https://core.telegram.org/api/files
- Telegram end-to-end encryption: https://core.telegram.org/api/end-to-end
- WebSocket protocol (RFC 6455): https://www.rfc-editor.org/rfc/rfc6455
## Claims requiring external verification before publication as vendor facts
Actual Telegram storage engines, broker, connection topology, regional routing, traffic, latency, availability and cost. WebSocket is a proposed transport here, not an assertion about Telegram's transport.
## Evidence log
| Claim / section | Source URL | Source type | Date | Confidence | Reviewer |
|---|---|---|---|---|---|
| Cloud and secret chat distinction | https://telegram.org/faq | Official product documentation | Access not verified | Candidate | Pending |
| Update synchronization concepts | https://core.telegram.org/api/updates | Official API documentation | Access not verified | Candidate | Pending |
| File transfer API | https://core.telegram.org/api/files | Official API documentation | Access not verified | Candidate | Pending |
| Secret chat encryption | https://core.telegram.org/api/end-to-end | Official API documentation | Access not verified | Candidate | Pending |
| Proposed persistent WebSocket transport | https://www.rfc-editor.org/rfc/rfc6455 | Standards RFC | December 2011; access not verified | Candidate | Pending |
