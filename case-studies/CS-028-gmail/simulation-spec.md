# CS-028 — Simulation Specification

## Goal
Teach how Gmail-like inbox delivery, classification, search and outbound delivery remain independent under load. Use synthetic mail and deterministic one-second ticks.

## Controls
| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| inbound | Incoming mail/sec | Integer | 2894 | 0 | 20000 |
| stagingCap | Staging writes/sec | Integer | 4000 | 0 | 30000 |
| classifierCap | Classification/sec | Integer | 3500 | 0 | 30000 |
| spamShare | Spam fraction | Number | 0.1 | 0 | 1 |
| mailboxCap | Mailbox commits/sec | Integer | 4000 | 0 | 30000 |
| indexCap | Index updates/sec | Integer | 3500 | 0 | 30000 |
| sends | Outgoing submissions/sec | Integer | 1158 | 0 | 10000 |
| sendCap | Durable submissions/sec | Integer | 1500 | 0 | 20000 |
| recipients | External recipients/send | Integer | 2 | 1 | 20 |
| relayCap | Recipient attempts/sec | Integer | 3000 | 0 | 50000 |
| slowShare | Slow domain fraction | Number | 0.25 | 0 | 1 |
| slowDown | Slow domain outage | Boolean | false | — | — |
| retryDelay | Retry delay ticks | Integer | 10 | 1 | 120 |
| maxAttempts | Maximum attempts | Integer | 5 | 1 | 10 |
| indexDown | Search outage | Boolean | false | — | — |
| classifierDown | Classifier outage | Boolean | false | — | — |
| storeDown | Durable store outage | Boolean | false | — | — |

## Derived equations and tick order
Initialize all queues and counters to zero. Inbound accepted = storeDown ? 0 : min(inbound, stagingCap); rejected = inbound - accepted (temporary refusal). Append accepted to staging FIFO. Classified = storeDown or classifierDown ? 0 : min(staging backlog, classifierCap). Remove classified and assign floor(classified × spamShare) to spam, remainder inbox; append to mailbox FIFO preserving classification. Committed = storeDown ? 0 : min(mailbox backlog, mailboxCap); remove committed, append one index event per commit. Indexed = indexDown or storeDown ? 0 : min(index backlog, indexCap); remove indexed. Index lag is queue length, not seconds. Track inbox and spam commits separately.

Outgoing accepted = storeDown ? 0 : min(sends, sendCap). Create accepted × recipients jobs; floor(jobs × slowShare) go to slow domain, rest healthy. Release due delayed jobs at start of relay stage. Alternate nonempty domain FIFOs until relayCap reached, unless storeDown. Each job attempted at most once per tick. Healthy attempts succeed; slow attempts fail temporarily only when slowDown. Failed jobs schedule tick + retryDelay unless attempt count reaches maxAttempts, then expire. Outbound model excludes sent-copy indexing and local recipients to isolate inbound pipeline. No ambiguous SMTP outcomes modeled.

## Outputs
Animate inbound SMTP, staging, classifier, inbox/spam, index, outbound queue, DNS and relay. Display accepted/refused, classification backlog, inbox/spam commits, index backlog, search freshness, outgoing accepted, remote accepted, delayed retries and expired jobs. Show notification hints as non-authoritative events. Use distinct colors for queued, committed and indexed states with text labels.

## Scenarios
| Scenario | Setup | Expected outcome |
|---|---|---|
| Healthy | Defaults | 2894 inbound commits, 2894 indexed, 2316 remote accepted per tick; zero backlog |
| Search outage | indexDown=true | Inbox commits continue; index backlog +2894/tick |
| Classifier outage | classifierDown=true | Staging backlog +2894/tick; no new mailbox commits from empty initial state |
| Traffic burst | inbound=6000 | 4000 accepted, 2000 refused; staging backlog +500/tick |
| Slow domain | slowDown=true | Healthy jobs continue; slow jobs retry or expire |
| Store outage | storeDown=true | No new acceptance; durable queues retained |
| Recovery | Restore capacity after outage | Backlogs drain when service capacity exceeds arrivals |

## Acceptance checks
- All queues nonnegative; stage throughput never exceeds capacity.
- Cumulative inbound accepted = staging backlog + mailbox backlog + cumulative commits.
- Cumulative commits = indexed total + index backlog; inbox + spam commits = total commits.
- Created recipient jobs = remote accepted + expired + ready + delayed jobs.
- No unclassified message reaches mailbox; search outage does not block mailbox commits.
- Reset reproduces identical outputs for identical control sequences.
- Explain that simulation is not measured Gmail performance.
