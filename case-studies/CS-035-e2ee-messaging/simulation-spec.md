# CS-035 — Simulation Specification

## Goal

Demonstrate public key publication, X3DH-like session establishment, Double Ratchet state, multi-device routing, group Sender Keys, ciphertext queue delivery, offline sync, key revocation, and attachment encryption.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| active_devices | Active devices | Slider | 600000000 | 1000 | 2000000000 |
| messages_per_second | Logical messages/s | Slider | 92593 | 1 | 1000000 |
| devices_per_recipient | Recipient devices | Slider | 3 | 1 | 20 |
| prekey_inventory | One-time prekeys/device | Slider | 100 | 0 | 10000 |
| queue_workers | Queue workers | Slider | 10000 | 1 | 100000 |
| offline_share | Offline recipient share | Slider | 0.20 | 0 | 1 |
| replay_probability | Replay probability | Slider | 0.01 | 0 | 1 |
| tamper_probability | Ciphertext tamper probability | Slider | 0.001 | 0 | 1 |
| attachment_share | Attachment share | Slider | 0.10 | 0 | 1 |
| random_seed | Deterministic seed | Integer | 35 | 0 | 2147483647 |

## Required scenarios

1. Publish and retrieve public key bundle.
2. Establish X3DH-like initial session.
3. Ratchet symmetric and DH steps.
4. Encrypt/decrypt out-of-order ciphertext.
5. Send separately to multi-device recipients.
6. Exhaust and replenish one-time prekeys.
7. Rotate/revoke a device.
8. Distribute group Sender Keys.
9. Offline ciphertext retrieval.
10. Replay/tampered ciphertext rejection.
11. Encrypted attachment upload/download.
12. Queue/database/key-directory failure.

## Acceptance checks

- Private keys are not sent to backend.
- Ciphertext is never presented as plaintext in server logs.
- Signed prekey and identity verification are represented.
- Ratchet state remains bounded and advances safely.
- Each recipient device receives a separate envelope.
- Revoked devices receive no future envelopes.
- Attachment file key stays in E2EE message, not server/CDN key storage.
- Simulation labels all crypto and throughput results as estimates.
