# CS-024 — Research References and Evidence Register

## Source documents supplied for this task
No Slack-specific source documents were supplied. This is an independent educational design.

## Evidence policy for interns
Prefer official documentation and standards. Record publisher, title, URL, publication and access dates, supported claim and reviewer. Do not infer private infrastructure from public API behavior.

## Technical references to consult and verify during research
- Slack Developer Docs, Events API: https://docs.slack.dev/apis/events-api/
- Slack Developer Docs, Socket Mode: https://docs.slack.dev/apis/events-api/using-socket-mode/
- Slack Developer Docs, chat.postMessage: https://docs.slack.dev/reference/methods/chat.postMessage/
- Slack Developer Docs, conversations.history: https://docs.slack.dev/reference/methods/conversations.history/
- Slack Developer Docs, rate limits: https://docs.slack.dev/apis/web-api/rate-limits/
- IETF, WebSocket: https://www.rfc-editor.org/rfc/rfc6455
- IETF, HTTP Semantics: https://www.rfc-editor.org/rfc/rfc9110

## Claims requiring external verification before publication as vendor facts
Slack production topology, actual storage and broker technologies, connection counts, latency, retention, regional failover and encryption implementation. Public app Socket Mode is not evidence of internal client gateway topology.

## Evidence log
| Claim / section | Source URL | Source type | Date | Confidence | Reviewer |
|---|---|---|---|---|---|
| Public message posting API / Data Flow | https://docs.slack.dev/reference/methods/chat.postMessage/ | Official API documentation | Access pending | Expected relevant; not audited | Pending |
| Conversation history API / Data Flow | https://docs.slack.dev/reference/methods/conversations.history/ | Official API documentation | Access pending | Expected relevant; not audited | Pending |
| App event subscriptions / Components | https://docs.slack.dev/apis/events-api/ | Official developer documentation | Access pending | Expected relevant; not audited | Pending |
| App socket transport / Architecture | https://docs.slack.dev/apis/events-api/using-socket-mode/ | Official developer documentation | Access pending | Expected relevant; not audited | Pending |
| API rate limits / Scaling | https://docs.slack.dev/apis/web-api/rate-limits/ | Official developer documentation | Access pending | Expected relevant; not audited | Pending |
| Bidirectional transport / Architecture | https://www.rfc-editor.org/rfc/rfc6455 | IETF standard | 2011-12; access pending | High for standard scope | Pending |
| HTTP semantics / Data Flow | https://www.rfc-editor.org/rfc/rfc9110 | IETF standard | 2022-06; access pending | High for standard scope | Pending |

External pages were not fetched in this preparation. Links are research leads, not completed verification. No reviewer approval is asserted.
