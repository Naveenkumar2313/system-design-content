# CS-035 — E2EE Messaging Data Flows

## Key bundle and X3DH-like session

```mermaid
sequenceDiagram
    participant A as Alice Device
    participant K as Public Key Directory
    participant B as Bob Device
    A->>K: Retrieve Bob key bundle
    K-->>A: Identity + signed prekey + one-time prekey
    A->>A: Verify signed prekey
    A->>A: X3DH-style agreement + HKDF
    A->>A: Initialize Double Ratchet
    A->>B: Encrypted first message
    B->>B: X3DH-style agreement + HKDF
    B->>B: Initialize matching ratchet
```

## Message encryption and delivery

```mermaid
sequenceDiagram
    participant S as Sender
    participant G as Backend Gateway
    participant Q as Queue
    participant R as Recipient Device
    S->>S: Encrypt plaintext locally
    S->>G: Ciphertext + protocol header
    G->>G: Authenticate + validate metadata
    G->>Q: Persist ciphertext + outbox
    Q-->>R: Encrypted envelope
    R->>R: Ratchet + AEAD decrypt
    R-->>G: Delivery acknowledgment
```

## Offline and multi-device

```mermaid
flowchart TD
    A[Sender encrypts separately for recipient devices] --> B[Backend stores ciphertext envelopes]
    B --> C[Recipient device reconnects]
    C --> D[Sync encrypted envelopes]
    D --> E[Device selects matching ratchet]
    E --> F[Authenticate and decrypt locally]
    F --> G[Send delivery acknowledgment]
```
