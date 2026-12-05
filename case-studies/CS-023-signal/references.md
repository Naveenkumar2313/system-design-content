# CS-023 — Research References and Evidence Register

## Source documents supplied for this task

No Signal-specific source documents were supplied. The following public technical specifications and product documentation are relevant to the proposed design; they do not establish private production topology.

## Evidence policy for interns

Prefer official specifications and engineering documentation. Record title, publisher, URL, publication date, access date and exact supported claim. Label secondary evidence. Do not infer production infrastructure from protocol descriptions.

## Technical references to consult and verify during research

- Signal protocol specifications: https://signal.org/docs/
- Signal PQXDH specification: https://signal.org/docs/specifications/pqxdh/
- Signal Double Ratchet specification: https://signal.org/docs/specifications/doubleratchet/
- Signal Sesame specification: https://signal.org/docs/specifications/sesame/
- Signal support documentation: https://support.signal.org/
- WebSocket protocol (RFC 6455): https://www.rfc-editor.org/rfc/rfc6455
- HTTP Semantics (RFC 9110): https://www.rfc-editor.org/rfc/rfc9110

## Claims requiring external verification before publication as vendor facts

Actual Signal server topology, database engines, broker technology, traffic, latency, retention policies, group implementation and deployed protocol versions. The design's numerical assumptions and architecture stages are educational proposals.

## Evidence log

| Claim / section | Source URL | Source type | Date | Confidence | Reviewer |
|---|---|---|---|---|---|
| Asynchronous authenticated key agreement / Security | https://signal.org/docs/specifications/pqxdh/ | Official protocol specification | Access pending | High for specification scope; deployment unverified | Pending |
| Ratcheting message keys / Security | https://signal.org/docs/specifications/doubleratchet/ | Official protocol specification | Access pending | High for specification scope | Pending |
| Asynchronous multi-device session management / Components | https://signal.org/docs/specifications/sesame/ | Official protocol specification | Access pending | High for specification scope | Pending |
| Persistent bidirectional transport option / Architecture | https://www.rfc-editor.org/rfc/rfc6455 | IETF standard | 2011-12; access pending | High for standard, not vendor use | Pending |
| HTTP response semantics / Data flow | https://www.rfc-editor.org/rfc/rfc9110 | IETF standard | 2022-06; access pending | High for standard | Pending |

External pages were not fetched during preparation. Entries identify relevant evidence to verify, not completed source audits. No reviewer approval is asserted.
