# CS-047 — TikTok simulation specification

Deterministic teaching model, not a production benchmark. One tick = one second. Aggregate attempt queue and sample video state are independent.

## Controls
| Control | Default | Range / meaning |
|---|---:|---|
| upload_rate | 58 | 0–500 uploads/s |
| renditions | 3 | 1–6 aggregate jobs/upload |
| duplicate_fraction | 0.10 | 0–0.50 |
| workers | 24 | 0–100 |
| worker_capacity | 10 | 1–100 normalized attempts/s |
| broker_up | true | Boolean |
| policy_up | true | Boolean |
| ranker_up | true | Boolean |
| sample_approval | pending | pending / approved / rejected |
| sample_deleted | false | Boolean; terminal until reset |
| byte_cache_hit | 0.95 | 0–1 |
| playback_rate | 23149 | 0–100000 starts/s |

## Equations
```text
unique = upload_rate * renditions
duplicates = floor(unique * duplicate_fraction)
arrivals = unique + duplicates
outbox += arrivals
if broker_up:
    queue += outbox
    outbox = 0
capacity = workers * worker_capacity
processed = min(queue, capacity)
queue -= processed
spare = capacity - arrivals
viewer_MB_per_s = playback_rate * 4
origin_MB_per_s = viewer_MB_per_s * (1 - byte_cache_hit)
```
Initialize queue and outbox to zero. Use integer attempts; decimal MB. Do not infer unique completions from aggregate processed attempts. Reset restores defaults. Ideal drain time = ceiling(backlog/spare) when spare > 0 and broker available; otherwise show not draining. Sample has three fixed rendition markers independent of aggregate rendition control. Manual completion action sets one marker by stable profile key; repeat is a no-op. Publish action succeeds only when all three markers exist, approval is approved and sample is not deleted. Rejection prevents publication and revokes eligibility; deletion is terminal. Pending review after approval also denies eligibility until current approval returns. Policy outage denies sample playback and uncertain candidates. Sample controls are not a real moderation system.

## Feed panel
Use three synthetic candidates A (eligible, relevance .8, freshness .4), B (eligible, relevance .4, freshness .9), C (ineligible, relevance 1, freshness 1). Score = .6 × relevance + .4 × freshness. A=.64, B=.60; normal order A,B. Chronological fallback B,A (freshness proxy). C never appears. Policy outage returns empty list. No real user data or engagement optimization.

## Scenarios and acceptance tests
| Scenario | Expected result |
|---|---|
| Default 60 ticks | 191 attempts/s; capacity 240; queue zero |
| Workers zero for 60 ticks | Queue 11460; restored drain 234 ticks |
| Broker down for 60 ticks | Outbox 11460; queue zero from clean start; transfer on recovery |
| Double uploads | 382 arrivals; queue grows 142/tick |
| Duplicate sample completion | Ready marker count unchanged |
| Pending/rejected review | Publish denied even with all markers |
| Ranker down | B,A; C excluded |
| Policy down | Empty feed and no new playback grant |
| Delete after publish | No new grant; delayed completion cannot restore |

## UI requirements
Show creator upload → processing → review → publication, outbox and queue counters, worker capacity, feed candidate filtering and ranking, CDN versus origin bandwidth. Provide pause, step, reset and scenario presets. Label normalized attempts and decimal units. Show explicit policy denial and terminal deletion rather than implying content disappears from devices. Use keyboard-accessible controls and text status alongside color. Acceptance requires deterministic replay of scenarios; implementation is not included.
