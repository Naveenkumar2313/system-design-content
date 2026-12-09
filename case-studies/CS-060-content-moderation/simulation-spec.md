# CS-060 — Content Moderation Simulation Specification

## Goal

Demonstrate multimodal moderation, rule/ML/policy, human review, reports/appeals, audit, drift, queue, and rollback.

## Controls

| Key | Label | Type | Default | Min | Max |
|---|---|---|---:|---:|---:|
| moderation_requests_per_second | Requests/s | Slider | 14583 | 1 | 1000000 |
| text_share | Text share | Slider | 0.60 | 0 | 1 |
| image_share | Image share | Slider | 0.25 | 0 | 1 |
| video_share | Video share | Slider | 0.10 | 0 | 1 |
| human_review_share | Human share | Slider | 0.05 | 0 | 1 |
| false_positive_probability | False positive | Slider | 0.02 | 0 | 1 |
| false_negative_probability | False negative | Slider | 0.01 | 0 | 1 |
| queue_capacity | Queue capacity | Slider | 1000000 | 100 | 100000000 |
| random_seed | Seed | Integer | 60 | 0 | 2147483647 |

## Required scenarios

1. Safe text approve.
2. Clearly prohibited text block.
3. Uncertain text human review.
4. Image OCR/multimodal.
5. Video frame/audio.
6. Report dedup/escalation.
7. Appeal/reversal.
8. Model/policy rollback.
9. Queue backlog.
10. Moderator outage.
11. Missing audit/evidence.
12. Fairness false positive/negative.

## Acceptance checks

- Decision includes model/policy/evidence.
- Human hold has assignment/SLA.
- Appeal creates reversal/audit.
- Raw evidence is access-controlled.
- Reversal updates downstream state.
