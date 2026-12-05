# CS-029 — Simulation Specification

## Goal
Teach asynchronous fan-out, provider quotas, priority isolation, retries and expiry with synthetic notifications and deterministic one-second ticks.

## Controls
| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| requests | User notifications/sec | Integer | 3473 | 0 | 20000 |
| devices | Devices/user | Number | 1.5 | 1 | 5 |
| consent | Eligible fraction | Number | 1 | 0 | 1 |
| fanoutCap | Fan-out jobs/sec | Integer | 7000 | 0 | 50000 |
| quota | Provider attempts/sec | Integer | 6000 | 0 | 50000 |
| urgentShare | Transactional fraction | Number | 0.2 | 0 | 1 |
| reserve | Reserved urgent capacity fraction | Number | 0.25 | 0 | 1 |
| retryShare | Transient failure fraction | Number | 0.05 | 0 | 1 |
| retryDelay | Retry delay ticks | Integer | 5 | 1 | 120 |
| maxAttempts | Maximum attempts | Integer | 3 | 1 | 10 |
| ttl | Job lifetime ticks | Integer | 60 | 1 | 600 |
| providerDown | Provider outage | Boolean | false | — | — |
| storeDown | Durable store outage | Boolean | false | — | — |
| receiptShare | Simulated receipt fraction | Number | 0.8 | 0 | 1 |

## Derived equations and tick order
Initialize queues and counters to zero. At each tick, if storeDown, refuse new requests and freeze processing; wall-clock time still advances. Otherwise accept requests, generate floor(requests × devices × consent) eligible jobs, with floor(jobs × urgentShare) urgent and remainder bulk. Stamp each job with creation tick and expiry = creation + ttl. Append to fan-out FIFO; release at most fanoutCap jobs into priority queues. Expire jobs in all queues when tick >= expiry, including delayed retries. Release due retries before dispatch. Reserve floor(quota × reserve) attempts for urgent jobs, then use remaining capacity for bulk, then any unused capacity for urgent. FIFO within each lane; each job attempted at most once per tick. If providerDown all attempts fail temporarily; otherwise mark floor(attempts × retryShare) attempts transient using deterministic order (rotate starting index each tick). Other attempts become provider accepted. Failed attempts schedule tick + retryDelay unless maxAttempts reached, in which case mark terminal failure. Optional receipt count = floor(accepted × receiptShare), simulated only; absence of receipt does not imply failure. Retry and expiry state must survive simulated outages.

## Outputs
Animate API, fan-out, urgent/bulk lanes, provider, retry loop and device. Display accepted requests, eligible jobs, queue depths, oldest age, attempts, provider accepted, optional receipts, terminal failures and expired jobs. Use distinct labels for acceptance and receipt. Show quota utilization and per-priority backlog.

## Scenarios
| Scenario | Setup | Expected outcome |
|---|---|---|
| Healthy baseline | Defaults, retryShare=0 | 5209 jobs and provider acceptances/tick; 4167 simulated receipts |
| Quota bottleneck | quota=2000, retryShare=0 | Backlog grows by 3209/tick until expiry |
| Provider outage | providerDown=true | No provider acceptances; bounded retries and terminal failures |
| Consent change | consent=0 | No new eligible jobs |
| Storage outage | storeDown=true | New requests refused; existing durable state retained |
| Priority isolation | quota=2000, reserve=0.5 | At least 1000 urgent attempts if urgent queue has enough jobs |
| Recovery | Restore quota above arrivals | Backlog drains if retry demand fits spare capacity |

## Acceptance checks
- Eligible jobs equal queued + delayed + accepted + terminal failures + expired, including fan-out backlog.
- Attempts never exceed quota per tick; no job attempted after expiry.
- Retry attempts never exceed maxAttempts; no duplicate terminal accounting.
- Receipts never exceed provider acceptances.
- Reset restores all queues, counters and tick to zero.
- UI explains that real providers have separate quotas, retry hints and uncertain device delivery; this simulation uses one aggregate provider and fixed retry delay for clarity.
