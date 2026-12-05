# CS-029 — Research References and Evidence Register

## Source documents
Public push provider documentation and Internet standards. No private provider topology is assumed.

## Evidence policy
Prefer official sources; record title, publisher, URL, publication and access date and exact supported claim. The following are candidate evidence entries based on known documentation; live verification and human review remain pending.

## Technical references and evidence log
| Claim / section | Source URL | Source type / publisher | Date | Confidence | Reviewer |
|---|---|---|---|---|---|
| FCM supports sending messages to registration tokens | https://firebase.google.com/docs/cloud-messaging/send-message | Google Firebase documentation | Access pending | High | Pending |
| FCM token lifecycle requires management | https://firebase.google.com/docs/cloud-messaging/manage-tokens | Google Firebase documentation | Access pending | High | Pending |
| FCM errors include invalid tokens and quota failures | https://firebase.google.com/docs/cloud-messaging/error-codes | Google Firebase documentation | Access pending | High | Pending |
| FCM message lifetime is configurable | https://firebase.google.com/docs/cloud-messaging/customize-messages/setting-message-lifespan | Google Firebase documentation | Access pending | High | Pending |
| APNs accepts provider notification requests | https://developer.apple.com/documentation/usernotifications/sending-notification-requests-to-apns | Apple developer documentation | Access pending | High | Pending |
| Web Push defines delivery requests and TTL | https://www.rfc-editor.org/rfc/rfc8030 | IETF RFC 8030 | 2016-12; access pending | High | Pending |
| Web Push payload encryption | https://www.rfc-editor.org/rfc/rfc8291 | IETF RFC 8291 | 2017-11; access pending | High | Pending |
| HTTP 202 represents acceptance, not completed processing | https://www.rfc-editor.org/rfc/rfc9110 | IETF RFC 9110 | 2022-06; access pending | High | Pending |

## Claims requiring external verification
Provider-specific current quotas, payload limits, error semantics, retention limits and delivery guarantees must be checked before implementation. Internal provider architecture, actual traffic and latency are not asserted. All scale, cost and SLO figures are proposed assumptions.
