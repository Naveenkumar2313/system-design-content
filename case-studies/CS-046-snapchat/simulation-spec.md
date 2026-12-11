# CS-046 — Snapchat simulation specification

Deterministic educational simulation, not production benchmark. One tick = one second. Separate aggregate queue model and sample entitlement state machine; the sample does not represent every queued job.

## Controls

| Control | Default | Range / meaning |
|---|---:|---|
| publication_rate | 1158 | 0–5000 direct Snaps/s |
| recipients | 3 | 1–20 recipients/Snap |
| duplicate_fraction | 0.10 | 0–0.50 |
| workers | 10 | 0–100 |
| worker_capacity | 500 | 1–2000 attempts/s |
| broker_up | true | Boolean |
| policy_up | true | Boolean |
| blocked | false | Boolean for sample recipient |
| deletion_up | true | Boolean |
| lease_seconds | 10 | 1–60 seconds |
| sample_expiry | 60 | 1–86400 seconds; accelerated teaching clock |
| story_expiry | 120 | 1–86400 seconds; accelerated teaching clock |

## State and equations

Start tick=0, outbox=0, queue=0, sample=UNOPENED, asset_present=true. Sample has one reference and no holds. Story sample uses a separate asset. Aggregate queue units are attempts, including duplicates; no claim about exact unique completions from aggregate totals.

```text
unique = publication_rate * recipients
duplicates = floor(unique * duplicate_fraction)
arrivals = unique + duplicates
outbox += arrivals
if broker_up:
    queue += outbox
    outbox = 0
capacity = workers * worker_capacity
processed = min(queue, capacity)
queue -= processed
```

Broker outage prevents new transfers, not processing already queued attempts. On restoration the simplified model transfers the entire outbox; real relays have finite throughput. Show unique and duplicate input separately. For sample events, use a set of (snap_id, recipient_id) keys; replay does not create a second row. Sample open succeeds only if policy_up, not blocked, now < sample_expiry and state UNOPENED. Store request ID, device and lease_until=min(now+lease_seconds,sample_expiry). Retry same ID/device returns original lease if still valid; all other opens denied. At every playback request check current policy, block, lease and deadline. Story sample permits repeated authorized playback before story_expiry. On expiry, consumption or revocation, release sample reference when no active valid lease remains. If no references and deletion_up, set asset_present=false on next tick; otherwise show deletion pending. Physical presence never determines authorization. Reset restores all defaults and state.

## Scenarios and acceptance tests

| Scenario | Expected result |
|---|---|
| Normal | 3474 unique + 347 duplicate = 3821 attempts/s; capacity 5000; queue zero |
| Worker outage 60 ticks | workers=0; backlog 229260; restore 10 workers, drain in 195 ticks |
| Broker outage 60 ticks | outbox 229260; restore broker, queue drains in 195 ticks including restoration tick |
| Double traffic 120 ticks | publication_rate=2316; backlog 317040; restore default, drain in 269 ticks |
| Duplicate recipient replay | one durable sample entitlement |
| Concurrent opens | one lease, other device denied; same request retry does not extend lease |
| Policy outage or block | no new playback even if asset cached |
| Deletion outage | after expiry playback denied while asset remains; restore deletion and confirm removal |
| Story repeated views | allowed before deadline, denied at deadline |

## UI and learning sequence

Show a media lane (upload, processing, private origin, edge) and metadata lane (publication, outbox, broker, fan-out, inbox). Display queue and outbox counts, input rates, worker capacity, clock, sample entitlement, lease deadline and deletion status. Provide explicit open actions for device A and B, retry, Story playback and reset. Highlight the distinction between an expired entitlement and an object awaiting deletion. Use synthetic media placeholders only. Do not simulate actual media transfer or promise screenshot prevention. Test boundary now=deadline, zero workers, zero arrivals, duplicate replay and reset determinism. This specification is not a running implementation.
