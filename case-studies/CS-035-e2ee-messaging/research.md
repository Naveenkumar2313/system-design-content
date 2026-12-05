# CS-035 — Design an End-to-End Encrypted Messaging System

> **Content status:** Educational reference design. This case explains established end-to-end encryption architecture and does not claim to describe a named product's private implementation. Cryptographic details should follow audited protocol specifications rather than custom designs.
>
> **Source alignment:** The catalogue identifies this as Case 35 in Category B: Communication & Collaboration. The required structure follows the repository's 18-section case-study template.

## A. Basic information

| Field | Value |
|---|---|
| Case Study ID | CS-035 |
| System name | End-to-End Encrypted Messaging System |
| Real-world reference | Signal Protocol concepts are used as a reference; named products are examples, not asserted implementations |
| Category | Communication & Collaboration |
| Category number | B |
| Case number | 35 |
| Difficulty | Intermediate |
| Short description | A messaging architecture where trusted client devices generate keys, encrypt plaintext, decrypt ciphertext, and verify identities while the backend transports ciphertext and metadata. |
| Primary users | Senders, recipient devices, group members, account operators, security teams |
| Key concepts | X3DH, Double Ratchet, X25519, Ed25519, HKDF, signed/one-time prekeys, forward secrecy, Sender Keys, multi-device, encrypted attachments |
| Related component IDs | CMP-001 (Load Balancer) |
| Research status | Draft reference content |
| Researcher | To be assigned |
| Reviewer | To be assigned |
| Last updated | 2026-12-05 |

### Scope and assumptions

- Client devices perform encryption, decryption, key agreement, ratcheting, and private-key storage.
- The backend authenticates requests, stores ciphertext, metadata, public key bundles, delivery state, and attachment ciphertext locations.
- The backend must not receive plaintext messages or private encryption keys in the normal design.
- TLS protects client/backend transport but is not end-to-end encryption.
- Encryption at rest protects storage from some failures and operators but is not a substitute for E2EE.
- Production cryptography uses maintained, audited implementations and exact protocol specifications, never invented algorithms.

---

## 01 — Story

Alice wants to send a private message to Bob. Alice requests Bob's public key bundle, verifies its signed prekey, derives a shared secret using X3DH-like key agreement, initializes a ratcheted session, and encrypts the message locally.

The messaging server receives authenticated ciphertext and routing metadata. It cannot derive Bob's private session state or decrypt the plaintext. The server persists and routes ciphertext to Bob's selected device, records delivery status, and lets Bob's client derive the message key, authenticate, and decrypt locally.

### Actors

1. **Sender device:** Generates keys, obtains recipient bundles, ratchets, encrypts, and verifies identity.
2. **Recipient device:** Receives ciphertext, derives/decrypts messages, stores ratchet/key state, and acknowledges delivery.
3. **Authentication service:** Establishes account/device identity and authorization.
4. **Public key directory:** Stores public identity/signed/one-time prekeys.
5. **Message gateway/router:** Validates metadata and routes ciphertext.
6. **Ciphertext storage/queue:** Persists and delivers encrypted envelopes.
7. **Device sync service:** Routes encrypted copies to authorized linked devices.
8. **Attachment storage/CDN:** Stores encrypted file blobs and not file plaintext keys.
9. **Push service:** Alerts devices without plaintext content.
10. **Monitoring/audit:** Measures delivery without logging plaintext/private keys.

### Core user journey

1. Device generates identity and prekey material.
2. Device authenticates and publishes public key bundles.
3. Sender retrieves recipient public bundle and verifies signed prekey.
4. Sender derives an initial shared secret and starts a ratchet.
5. Sender encrypts plaintext locally and creates protocol header/nonce metadata.
6. Backend stores/routes ciphertext and recipient/device metadata.
7. Recipient retrieves ciphertext.
8. Recipient derives corresponding message key and authenticates/decrypts locally.
9. Recipient sends an acknowledgment; backend updates delivery status.
10. Group clients use Sender Keys or another audited group protocol.

### Problem boundaries

The case includes cryptographic trust boundaries, key lifecycle, ratchets, group encryption, attachments, metadata, delivery, threats, and operations. It does not provide a cryptographic implementation, custom protocol, or vendor-specific private architecture.

---

## 02 — Requirements

### Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Register user/device and publish public key material | Must |
| FR-02 | Retrieve and verify recipient public key bundles | Must |
| FR-03 | Establish a session with forward/post-compromise security | Must |
| FR-04 | Encrypt/decrypt one-to-one messages on devices | Must |
| FR-05 | Support encrypted groups and Sender Keys/approved protocol | Must |
| FR-06 | Persist ciphertext and route it to device(s) while offline | Must |
| FR-07 | Synchronize linked devices securely | Must |
| FR-08 | Rotate signed/one-time prekeys and ratchet state | Must |
| FR-09 | Revoke/disable compromised devices | Must |
| FR-10 | Verify identities using safety numbers or equivalent | Should |
| FR-11 | Encrypt attachments locally and distribute file keys through E2EE | Must |
| FR-12 | Detect tampering, replay, duplicate, and out-of-order delivery | Must |
| FR-13 | Record delivery acknowledgments without plaintext | Must |
| FR-14 | Emit privacy-preserving operational metrics | Must |

### Non-functional requirements

| ID | Requirement | Initial target |
|---|---|---|
| NFR-01 | Confidentiality | Backend cannot decrypt normal message ciphertext |
| NFR-02 | Integrity | Authenticated encryption rejects modified ciphertext |
| NFR-03 | Forward secrecy | Current compromise does not reveal prior session keys |
| NFR-04 | Post-compromise security | Fresh DH exchange restores security after compromise |
| NFR-05 | Key security | Private keys are hardware/protected storage only on devices |
| NFR-06 | Delivery availability | Offline ciphertext survives broker/database failures per RPO |
| NFR-07 | Latency | Illustrative p95 < 1 second regional online delivery |
| NFR-08 | Replay | Message keys and protocol state prevent/reject replay safely |
| NFR-09 | Scalability | Horizontally scale ciphertext routing and key-directory reads |
| NFR-10 | Privacy | Minimize backend metadata and never log plaintext/private keys |

### Out of scope

Designing a new cryptographic protocol, implementing cryptographic primitives, recovering lost private keys, browser anti-malware guarantees, or private vendor architecture.

---

## 03 — Scale

### Illustrative assumptions

| Input | Assumption |
|---|---:|
| Registered users | 500 million |
| Daily active users | 200 million |
| Active devices | 600 million |
| Messages/day | 8 billion |
| Average ciphertext | 1–2 KiB |
| Average device fan-out | 2–4 device sessions |
| Prekey refresh | 100–1000 one-time prekeys/device |
| Attachment share | 10% |
| Peak/average factor | 5× |

Average logical message rate is about `92,600` messages/second. Multi-device ciphertext fan-out can make backend throughput several times the logical user rate. Encryption/decryption cost is primarily client CPU and key/session memory; backend cost is ciphertext storage, routing, queue, and metadata.

### Storage implications

- 8 billion ciphertext envelopes × 1.5 KiB ≈ 11 TiB/day before replicas/indexes and protocol headers.
- 600 million devices × key bundle metadata × replicas can create substantial key-directory and cache storage.
- One-time prekey replenishment is critical; queue/key service lag can cause session-establishment failures.
- Attachments require object storage and encrypted blobs; file encryption keys are not stored with ciphertext attachments.
- Message metadata may expose sender, recipient, timing, approximate size, and routing patterns.

### Questions for production sizing

- How many devices are active per account?
- Is group encryption Sender Keys or per-recipient/session encryption?
- What is prekey replenishment and replenishment threshold?
- What retention/RPO applies to ciphertext?
- Is cross-region delivery globally routed or pinned?
- How are key bundle change notifications and safety-number verification handled?

---

## 04 — Naive Architecture

### Simplest viable design

A client sends plaintext to an application server over HTTPS. The server stores plaintext and forwards it to recipients.

**Components**
- Client
- HTTPS application server
- Plaintext message database
- Recipient connection

**Flow**
1. Sender sends plaintext.
2. Server stores plaintext.
3. Server forwards plaintext.
4. Recipient decrypts nothing.

### Naive architecture diagram

See `architecture.png`.

### Why begin here?

This design provides simple delivery but offers no privacy from the server or database compromise. It is not end-to-end encrypted.

---

## 05 — Problems

| Problem | Impact | Improvement |
|---|---|---|
| Server sees plaintext | Operator/database compromise | Client-side encryption and ciphertext routing |
| Private key in backend | Catastrophic key compromise | Device hardware/protected storage only |
| Stale public key | Session to wrong/changed identity | Signed prekeys, key-change notifications, verification |
| One-time prekey exhaustion | Initial session fails | Replenishment alerts and fallback behavior |
| Missing key bundle | Recipient unavailable | Retry and key inventory |
| Replay/tampering | Duplicate or changed message | Unique/nonces, authenticated encryption, protocol state |
| Key compromise | Historical/future exposure | Forward secrecy/post-compromise ratchet |
| Multi-device confusion | Device-specific decryption failure | Independent sessions and linked-device authorization |
| Group key misuse | Unauthorized group read/write | Membership, sender key rotation, ACL |
| Device removal | Revoked device still has key | Revoke and remove session/key distribution |
| Metadata exposure | Sender/recipient/time graph | Minimize labels, private routing, retention policy |
| Custom crypto | Algorithm/protocol flaws | Audited standards implementations |
| Attachment key exposure | File remains readable | Client-generated file key inside E2EE envelope |
| Push plaintext | Notification privacy risk | Privacy-safe opaque alert |

---

## 06 — Architecture Evolution

### Cryptographic foundations

### Symmetric encryption

Authenticated encryption such as AES-GCM or ChaCha20-Poly1305 combines confidentiality and integrity. It requires a unique nonce/IV under the selected protocol and authenticated additional data. Reusing a nonce with the wrong key/stream is a protocol failure.

### Asymmetric cryptography

- X25519 performs elliptic-curve Diffie-Hellman key agreement.
- Ed25519 creates identity/signature key material.
- Public keys are distributed; private keys remain on devices.
- Signatures prove key-holder intent but do not bind identity without an account-authentication and verification layer.

### Hash and KDF

SHA-256 is an example cryptographic hash primitive. HKDF derives separate keys from a shared secret under protocol-defined labels/context. Hashing is not encryption.

### Key agreement vs signature vs encryption

- Key agreement derives a shared secret.
- Signatures prove possession/identity of signing key.
- Symmetric authenticated encryption protects a message.
- Hashes digest inputs; they do not decrypt.

### Randomness

Keys, nonces, IDs, and protocol randomness use a cryptographically secure random number generator. Test or deterministic randomness is not used for real security material.

---

## 07 — Components

### Architecture evolution

### V1 — HTTPS/plaintext

Transport is encrypted but backend receives plaintext. It provides no E2EE.

### V2 — Public key directory

Clients publish public identity/signed/one-time prekeys. Private keys remain on devices.

### V3 — X3DH-style session establishment

Sender and recipient derive an initial shared secret using identity and prekey material.

### V4 — Double Ratchet

Each session derives sending/receiving chain/message keys and rotates DH state to provide forward secrecy/post-compromise security.

### V5 — Multi-device and group protocol

Linked devices receive independent session ciphertext. Group Sender Keys or an audited group protocol manages fan-out without per-recipient-per-message public-key operations.

### V6 — Offline, attachments, and HA

Ciphertext/queue/object storage and key bundles scale independently. Device restoration and key recovery remain privacy-sensitive.

### Proposed evolved architecture

1. Device generates identity keys and public prekey bundles.
2. Device registers account/session and uploads public keys.
3. Sender obtains recipient public key bundle.
4. Sender verifies signed prekey and establishes X3DH-like session.
5. Double Ratchet derives a unique message key.
6. Sender encrypts locally and sends ciphertext/protocol header.
7. Backend verifies authorization, assigns ID, stores ciphertext, and routes to recipient device(s).
8. Recipient derives key, authenticates/decrypts locally, and acknowledges.
9. New DH and symmetric ratchet steps update session state.
10. Revoked devices are removed and recipient routing is filtered.

### Trust boundary

- **Trusted:** client OS, app, secure key storage, audited crypto library, user identity verification.
- **Backend-untrusted for plaintext:** gateway, queue, database, push, CDN, message operator.
- **Visible metadata:** sender, recipient/device, account, timestamps, approximate size, protocol header, network/routing patterns.
- TLS protects backend transport; E2EE protects content end-to-end.

---

## 08 — Data Flow

### Identity and device key management

### Key types

| Key | Purpose | Storage |
|---|---|---|
| Identity key pair | Stable user/device cryptographic identity | Device secure storage |
| Signed prekey | Signed medium-term session key | Private on device/public bundle |
| One-time prekey | Initial session uniqueness | Private on device/public bundle |
| Ratchet/session root/chain keys | Per-session message derivation | Device protected memory/storage |
| Group sender key | Group-sender message encryption | Device-specific distributed state |

### Key publication

The backend returns a public bundle:

```json
{
  "user_id": "usr_01J...",
  "device_id": "dev_b",
  "identity_key": "base64-public",
  "signed_prekey": {
    "key_id": 42,
    "public_key": "base64-public",
    "signature": "base64-signature"
  },
  "one_time_prekey": {
    "prekey_id": 9001,
    "public_key": "base64-public"
  }
}
```

The server may return but must not hold private key material.

Signed prekeys are signed by identity key. Safety numbers or independent verification help detect public key substitution. One-time prekeys support initial sessions and are replenished; consumed prekey private state remains on the device.

---

## 09 — Failure Scenarios

### Secure session establishment

Alice requests Bob's public key bundle. The server returns Bob's public identity key, signed prekey, and optionally a one-time prekey.

Alice verifies the signed prekey using a trusted/locally verified identity key and performs X3DH-like Diffie-Hellman operations combining her identity and ephemeral keys with Bob's identity/signed/one-time keys as specified by the protocol.

HKDF derives an initial shared root key. Alice initializes the Double Ratchet and encrypts the first message with protocol-defined header information. Bob retrieves the protocol prekey and performs corresponding agreement operations to derive the same initial secret, then decrypts.

This is not a substitute for implementation from a standards/audited protocol. The exact X3DH and ratchet formulas are protocol-specific.

---

## 10 — Scaling

### Double Ratchet

### State

- **Root key:** evolves during DH ratchet steps.
- **Sending/receiving chain keys:** derive message keys and advance.
- **Message keys:** unique per sending/receiving step and protected/cleared after use.
- **DH key pair:** rotates with protocol conditions.
- **Skipped-message state:** retains a bounded set of message keys for out-of-order ciphertext.

### Symmetric ratchet

A chain key is KDF-derived into a message key and next chain key. Once a message key is used, delete it according to protocol policy.

### Diffie-Hellman ratchet

When a recipient/sender receives a new ratchet public key, the client performs a new DH exchange, derives a new root key and chain, and advances state.

### Properties

- **Forward secrecy:** compromising current state should not reveal previously deleted message keys.
- **Post-compromise security:** a fresh DH exchange and uncompromised device key can restore confidentiality after temporary compromise.
- **Out-of-order:** bounded skipped keys permit delayed/decrypted earlier/next sequence ciphertext.

Forward secrecy and post-compromise security depend on exact protocol state management and secure key deletion.

---

## 11 — Trade-offs

### Message encryption and decryption

### Sender

1. Find active session by recipient device.
2. Derive a unique message key according to Double Ratchet.
3. Authenticate the plaintext, protocol header, and additional data.
4. Encrypt locally with an audited authenticated-encryption primitive.
5. Advance ratchet state.
6. Send ciphertext/protocol metadata.

### Backend

1. Authenticate sender/device.
2. Validate recipient/device authorization and protocol envelope structure.
3. Assign message ID and persist ciphertext.
4. Route or queue for recipient devices.
5. Update delivery status.
6. Never expose or attempt plaintext decryption.

### Recipient

1. Receive ciphertext/protocol header.
2. Select or establish the matching session.
3. Derive the message key, including skipped-key handling.
4. Authenticate/decrypt locally.
5. Display only on success.
6. Acknowledge delivery.

---

## 12 — Cost

### Encrypted message storage

The stored ciphertext envelope may contain:

- message ID
- sender ID/device
- recipient ID/device
- ciphertext
- encryption protocol header
- nonce/protocol metadata
- created/expiry/delivery state

Ciphertext and protocol state are separate from private keys. Database replicas and backups inherit ciphertext confidentiality but metadata remains visible. E2EE does not hide:

- Account identity
- Recipient/device relationship
- Timestamp
- Message approximate size
- Traffic patterns
- Attachment reference and size
- Delivery status

Encryption at rest protects some database failures and unauthorized storage access, but it does not replace client E2EE.

---

## 13 — Security

### Multi-device encryption

Each device has identity and session keys. When sender Alice sends to Bob, Alice encrypts a separate envelope for Bob's phone, desktop, and any authorized linked device. Alice may also encrypt copies to her own linked devices for synchronization.

### Device lifecycle

- Register: verify user authorization and create public identity/prekeys.
- Link: require user/session approval and optional safety-number verification.
- Sync: send encrypted device-specific copies or approved sync envelopes.
- Remove/revoke: stop routing to the device and remove public key availability.
- Compromise: revoke, rotate account/device state, and inform remaining participants as protocol policy requires.

Server routing must not allow a removed device to receive future ciphertext, while exact historical data behavior follows retention and user authorization policy.

---

## 14 — Observability

### Group end-to-end encryption

Audited group protocols may use Sender Keys. A sender:

1. Generates a group sender key.
2. Sends/encrypts sender-key distribution to each authorized member device.
3. Encrypts group messages under the sender key/ratchet state.
4. Recipient derives/decrypts locally.

This reduces cryptographic operations compared with encrypting every message independently to every recipient. Member addition/removal and key compromise require sender-key rotation or another explicit group protocol transition. Sender key state and member authorization must be device-specific.

Trade-offs:

- Per-recipient encryption: simpler key isolation but higher fan-out cost.
- Sender Keys: efficient group encryption but careful distribution/revocation.
- PCS and member removal require protocol-level rekeying and cannot rely on server ACL alone.

---

### Key rotation and device revocation

- Identity keys rotate carefully and require key-change warnings or explicit verification.
- Signed prekeys rotate regularly and remain signed.
- One-time prekeys replenish and are considered consumed.
- Ratchet state advances automatically with DH/symmetric steps.
- Group sender keys rotate on membership or compromise policy.
- Device revocation removes public bundle routing and invalidates linked sessions.
- Remaining clients stop encrypting to revoked devices and re-establish sessions as needed.

Existing ciphertext may remain undecryptable after key loss unless the design provides secure device backup and user recovery. Recovery and key escrow weaken privacy and require explicit policy.

---

### Message delivery and offline synchronization

The backend stores ciphertext until recipient retrieval/expiry. Offline recipient queues route by recipient device.

On reconnect:

1. Device authenticates and syncs cursor.
2. Backend returns ciphertext/protocol metadata.
3. Device derives/decrypts locally.
4. Duplicate/out-of-order messages are handled by ratchet skipped-key state and message IDs.
5. Delivery acknowledgment updates status.

The server can retry ciphertext because it does not need to decrypt. Corrupted ciphertext should fail client authentication/decryption and remain auditable without plaintext logging.

---

## 15 — Simulation

### Learning objective

Demonstrate key bundle publication, X3DH-like session establishment, Double Ratchet state, out-of-order delivery, multi-device ciphertext fan-out, prekey replenishment, device revocation, group Sender Keys, and encrypted attachment handling.

### Initial controls

| Key | Default | Range |
|---|---:|---|
| active_devices | 600,000,000 | 1,000–2,000,000,000 |
| messages_per_second | 92,593 | 1–1,000,000 |
| devices_per_recipient | 3 | 1–20 |
| prekey_inventory | 100 | 0–10,000 |
| queue_workers | 10,000 | 1–100,000 |
| offline_share | 0.20 | 0–1 |
| replay_probability | 0.01 | 0–1 |
| tamper_probability | 0.001 | 0–1 |
| attachment_share | 0.10 | 0–1 |

### Required scenarios

1. Publish and retrieve a public key bundle.
2. Establish an X3DH-like initial session.
3. Advance symmetric and Diffie-Hellman ratchet steps.
4. Deliver and decrypt out-of-order ciphertext.
5. Encrypt separately for multiple recipient devices.
6. Exhaust, replenish, or consume one-time prekeys.
7. Rotate or revoke a device.
8. Distribute group Sender Keys.
9. Retrieve ciphertext while a device is offline.
10. Reject replayed or tampered ciphertext.
11. Upload and download an encrypted attachment.
12. Fail key directory, queue, database, or storage.

### Acceptance checks

- Private keys are never sent to the backend.
- Plaintext is never included in server/API logs.
- Signed prekeys and identity verification are represented.
- Ratchet state advances and out-of-order state remains bounded.
- Revoked devices receive no future envelopes.
- Attachment file keys stay inside E2EE message data, not in object storage/CDN access.
- Simulated rates and results are estimates.

### Encrypted attachments

1. Client generates a random content-encryption key and nonce/AEAD metadata.
2. Client encrypts the file locally.
3. Client requests a scoped upload URL for ciphertext.
4. Object storage receives ciphertext.
5. Client stores storage reference and encrypted file key/reference in the E2EE message.
6. Recipient decrypts the file key inside the message.
7. Recipient downloads ciphertext and verifies/decrypts locally.

Limit file size, MIME, scanning, object lifecycle, nonce reuse, and download authorization. CDN caches ciphertext only with policy; the CDN must not receive the file encryption key.

---

## 16 — Design Challenge

### Challenge: Build a secure multi-device E2EE messaging workflow

Design a messaging service for one-to-one and group encrypted communication across mobile and desktop devices. Keep private keys and plaintext operations on devices, while the backend transports and stores ciphertext plus minimal metadata.

**Requirements**
- Register and revoke devices.
- Publish public identity/signed/one-time prekeys.
- Establish X3DH-like sessions and Double Ratchet state.
- Encrypt/decrypt for each recipient device.
- Support offline retrieval and duplicate/out-of-order handling.
- Provide group Sender Keys or an equivalent audited protocol.
- Encrypt attachments and distribute file keys inside E2EE messages.
- Apply identity verification, replay/tamper protection, threat model, and disaster recovery.
- Monitor ciphertext delivery without logging plaintext or private keys.

**Learner deliverables**
1. Trust-boundary and evolved architecture diagrams.
2. Public key bundle and session establishment flow.
3. Ratchet and message encryption/decryption flow.
4. Multi-device and group key lifecycle.
5. Offline queue and attachment workflow.
6. Database, API, queue, and storage design.
7. Threat model and key revocation procedure.
8. Scalability, reliability, observability, and cost.
9. A measurable simulation with acceptance checks.

### API design

Examples contain ciphertext/public key material, never plaintext message content or private keys.

**Register device:** `POST /api/v1/devices/register`

```json
{"identity_public_key":"base64","device_name":"Alice Phone","device_attestation":"opaque"}
```

**Upload key bundle:** `POST /api/v1/keys/upload`

```json
{"identity_key":"base64","signed_prekey":{"key_id":42,"public_key":"base64","signature":"base64"},"one_time_prekeys":[{"key_id":9001,"public_key":"base64"}]}
```

**Retrieve recipient key bundle:** `GET /api/v1/keys/{userId}/devices`

**Send encrypted message:** `POST /api/v1/messages`

```json
{
  "message_id":"msg_01J...",
  "recipient_device_id":"dev_b",
  "ciphertext":"base64",
  "protocol_header":"base64",
  "nonce_or_metadata":"protocol-specific",
  "idempotency_key":"client-key"
}
```

**Sync:** `GET /api/v1/messages/sync?cursor=...`

**Acknowledge:** `POST /api/v1/messages/{messageId}/ack`

**Revoke:** `DELETE /api/v1/devices/{deviceId}`

**Attachment upload:** `POST /api/v1/attachments/upload-url`

Status codes include `200/201/202/400/401/403/404/409/429/503`. The server must redact key material and ciphertext from routine logs.

---

### Queue and distributed delivery

Kafka partitions recipient/tenant routes for durable event streams. RabbitMQ supports acknowledgement/routing/DLQ patterns. SQS provides managed queue visibility and redelivery but requires explicit provider semantics.

Design:
- Producer stores ciphertext and durable outbox/job.
- Recipient/device partition preserves routing and bounded per-device backlog.
- Consumers acknowledge after durable acceptance or device ACK.
- Retries are bounded and jittered.
- DLQ retains ciphertext delivery metadata and bounded diagnostics.
- Poison/corrupted ciphertext goes to a technical DLQ, not successful decryption.

The queue need not access plaintext.

---

### Threat model

| Threat | Scenario | Control | Remaining limit |
|---|---|---|---|
| Malicious server | Substitute ciphertext/key or inspect metadata | Signed/verified keys, encrypted payload | Metadata and availability attacks remain |
| Database breach | Copy ciphertext/message metadata | E2EE and ciphertext at rest | Sender/recipient/time metadata visible |
| MITM | Alter handshake or public bundle | TLS, signatures, safety number | Initial verification trust |
| Compromised device | Read current/private state | Hardware storage, revocation, PCS | Current messages/local screen can be exposed |
| Stolen identity key | Impersonate account | Key revocation, signing, recovery | Historical compromise depends protocol |
| Replay | Re-submit ciphertext | Protocol state, ID/nonce, ack | Network duplicate handling |
| Tampering | Alter ciphertext/header | Authenticated encryption/signature | Denial and availability attacks |
| Public-key substitution | Send to attacker key | Safety numbers and key verification | Social/UX verification failures |
| Malicious group member | Forward/screenshot content | ACL, rekey, moderation, UI | Out-of-band disclosure |
| Unauthorized device | Link or receive ciphertext | Attestation/authorization, revoke | Compromised account credentials |
| Metadata analysis | Infer communication graph | Data minimization, retention, private routing | Not all metadata can be hidden |

---

### Database design

| Table | Key fields |
|---|---|
| users | user_id, account_status, created_at |
| devices | device_id, user_id, identity_public_key, status, revoked_at |
| signed_prekeys | prekey_id, device_id, public_key, signature, expires_at |
| one_time_prekeys | prekey_id, device_id, public_key, consumed_at |
| messages | message_id, sender/device, recipient/device, ciphertext, protocol_header, created_at, status |
| group_membership | group_id, user/device, membership_status, joined/removed |

Indexes:

- Device by `(user_id, status)`.
- Prekey consumption by `(device_id, consumed_at)`.
- Message sync by `(recipient_device_id, created_at/message_id)`.
- Unique message ID/idempotency key.

Private keys never belong in backend database rows. Public keys are normal public-directory data. Database encryption protects at rest but does not grant backend plaintext content access.

---

### Scaling

- Load balance key/API/WebSocket traffic.
- Cache public key bundles safely with invalidation/key-change notifications.
- Partition message delivery by recipient device/tenant.
- Shard database by recipient/device or conversation.
- Use async queue and bounded batch processing.
- Replicate ciphertext regions according RPO.
- Keep cryptographic operations on clients; backend does not run payload encryption/decryption.
- Optimize key bundle retrieval and one-time prekey replenishment.
- Scale attachment storage/CDN independent of message metadata.

The client may perform multiple DH/AEAD operations per recipient; optimize caching and protocol state rather than weakening key handling.

---

### Reliability and failure handling

- Key directory outage fails session establishment safely; retry key retrieval.
- Queue/database outages preserve outbox/durable ciphertext.
- Duplicate submissions use idempotency and stable message ID.
- Out-of-order ciphertext uses protocol skipped-key bounds and cursor.
- Missing prekeys triggers key replenishment/retry.
- Invalid signatures/ciphertext are marked technical failure and not treated as decrypted.
- Device revoke removes future routing.
- Reconnect restores sync cursor and pending ciphertext.
- Corrupted ciphertext is not silently modified or replaced.
- Backups restore ciphertext/key recovery only according to explicit user policy.

---

### Observability

Metrics:
- Encrypted messages sent/delivered.
- Queue depth/lag.
- Delivery latency/failure/retries.
- Active devices.
- Prekey availability and session failures.
- Ciphertext decryption failure reported by devices.
- Attachment upload/download failures.
- Device revocation/key-change events.
- RPO/replication lag.

Logs/traces:
- Message/device/tenant IDs and delivery status.
- No plaintext, private key, public key bundle in routine logs unless operationally necessary and protected.
- Privacy-preserving aggregate decryption-failure telemetry.
- Security audit for key bundle/device changes.

---

### High availability and disaster recovery

- Replicate key directory and ciphertext database across zones.
- Use durable queue/outbox and multi-zone broker.
- Back up public key/device metadata and ciphertext according to RPO.
- Retain private keys only on devices or explicitly user-controlled secure backup.
- Use multi-region attachment storage/CDN and restore inventory.
- Document RPO/RTO separately for account/device, key directory, queue, and ciphertext.
- Test key directory failover, outbox replay, recipient re-routing, and regional outage.
- Recovery must not downgrade encryption or expose plaintext/private keys.

---

### Technology stack

| Area | Recommendation |
|---|---|
| Client | Native/audited framework with OS secure storage |
| Crypto | Maintained implementation of Signal/X3DH/Double Ratchet or selected audited protocol |
| Backend | Go/Java/Node; stateless routing services |
| Real-time | WebSockets |
| Queue | Kafka/RabbitMQ/SQS |
| Database | PostgreSQL or distributed database for selected state |
| Cache | Redis |
| Attachments | S3-compatible object storage/CDN |
| Deployment | Docker/Kubernetes |
| Monitoring | Prometheus/Grafana |

Do not implement custom cryptographic primitives or invent a protocol.

---

## 17 — AI Interview

This section is retained in the repository template as the AI interview for the final 18-section structure.

| ID | Difficulty | Question | Strong answer |
|---|---|---|---|
| Q01 | Beginner | HTTPS vs E2EE? | HTTPS protects transport; E2EE protects content from backend |
| Q02 | Beginner | Where are private keys? | On trusted device, protected storage |
| Q03 | Intermediate | What does X3DH establish? | Initial shared secret from public identity/prekeys |
| Q04 | Intermediate | What does Double Ratchet provide? | Forward secrecy, PCS, unique message keys |
| Q05 | Intermediate | How does server retry ciphertext? | Store/routing queue is ciphertext-aware only |
| Q06 | Advanced | How is public-key substitution detected? | Signed prekeys plus out-of-band/safety verification |
| Q07 | Advanced | How is group encryption efficient? | Sender Keys or audited group protocol |
| Q08 | Advanced | How do out-of-order messages work? | Protocol skipped-key state with bounded storage |
| Q09 | Advanced | How are multiple devices handled? | Independent device sessions and authorized sync |
| Q10 | Advanced | What metadata remains visible? | Sender/recipient/time/size/routing patterns |

---

## 18 — Architecture Score

| Dimension | Weight | Evidence |
|---|---:|---|
| Cryptographic design | 20 | X3DH, Double Ratchet, key rotation, E2EE trust |
| Architecture/trust boundary | 15 | Client crypto, backend ciphertext, metadata |
| Device/group handling | 15 | Multi-device, sender keys, revoke |
| Delivery/reliability | 15 | Queue, offline, out-of-order, retry |
| Attachments | 10 | Client encryption and ciphertext storage |
| Security/threat model | 15 | Server compromise, MITM, replay, tampering |
| Scaling/observability | 10 | Queue, database, metrics, privacy |
| **Total** | **100** | |

Weighted score = sum of (dimension score / 4 × dimension weight).
