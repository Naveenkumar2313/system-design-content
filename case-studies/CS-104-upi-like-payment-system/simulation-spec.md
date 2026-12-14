# CS-104 — Simulation Specification

Synthetic, offline educational simulation only. No real bank connectivity or credentials. Two panels: financial state machine and notification queue.

| Control | Default | Range/options |
|---|---|---|
| Daily notification events | 40000000 | 0–80000000 |
| Peak multiplier | 5 | 1–10 |
| Additional attempts fraction | 0.1 | 0–0.5 |
| Workers | 12 | 0–40 |
| Attempts per worker/sec | 250 | 1–1000 |
| Outage seconds | 30 | 0–120 |
| Initial payer balance (paise) | 100000 | 0–1000000 |
| Transfer amount (paise) | 25000 | 1–1000000 |
| Debit outcome | confirmed | confirmed/rejected/unknown |
| Credit outcome | confirmed | confirmed/rejected/unknown |
| Duplicate delivery | off | on/off |
| Valid ownership | true | true/false |

Unique demand U=ceil(events*peak/86400); attempts A=ceil(U*(1+fraction)); capacity C=workers*rate. Per second queue Qnext=max(0,Q+A-Ceffective). During outage Ceffective=0. Recovery from backlog B is ceil(B/(C-A)) if C>A, otherwise no finite drain. Default U=2315, A=2547, C=3000, spare=453, B=76410, recovery=169 seconds. Double event volume gives U=4630, A=5093, growth=2093/s.

State machine: DEBIT_PENDING -> DEBIT_CONFIRMED -> CREDIT_PENDING -> SUCCEEDED. Definitive debit rejection -> FAILED_NO_DEBIT. Definitive non-credit with confirmed debit -> REVERSAL_PENDING -> REVERSED only after confirmed reversal. Unknown response leaves current pending state. Reconciliation may resolve unknown outcomes using authoritative evidence. Simulated bank truth is separate from switch observations; unknown response may represent committed or not yet committed operation. Use a fixed test fixture for each unknown case. Debit, credit and reversal have distinct stable operation IDs. Reject invalid ownership before new dispatch. Duplicate messages reuse original operation IDs. Insufficient balance rejects debit atomically.

| Scenario | Expected result |
|---|---|
| Normal | Success; queue stable |
| Worker outage | 76410 backlog, 169s ideal drain |
| Double event volume | Queue grows 2093/s |
| Duplicate debit | One debit only |
| Lost debit response | Pending until query confirms |
| Lost credit response | Pending; no automatic reversal |
| Definitive credit rejection | Confirmed reversal restores payer balance |
| Insufficient balance | FAILED_NO_DEBIT |
| Invalid ownership | No new financial mutation |

Render state timeline, separate bank truth and observed state, queue chart, capacity utilization and journal table. Reset restores initial balances and empty operation history. Assert no duplicate posting, balanced journals per bank, success only with both confirmations, reversal only with definitive non-credit evidence, and queue conservation. The specification is not an implemented simulator.
