# CS-070 — Research References and Evidence Register

## Supplied documents

1. Codorythm 250 Case Studies catalogue.
2. System Design Knowledge Library.

## Technical references

- HTTP range semantics: https://datatracker.ietf.org/doc/html/rfc9110
- S3 multipart-style concepts: https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html
- Azure block blob: https://learn.microsoft.com/azure/storage/blobs/storage-blobs-introduction
- Google resumable upload: https://cloud.google.com/storage/docs/resumable-uploads
- FFmpeg: https://ffmpeg.org/documentation.html
- HLS: https://developer.apple.com/streaming/
- DASH: https://dashif.org/
- Kafka: https://kafka.apache.org/documentation/
- Redis: https://redis.io/docs/latest/
- OAuth 2.0: https://datatracker.ietf.org/doc/html/rfc6749
- OpenID Connect: https://openid.net/specs/openid-connect-core-1_0.html

## Claims requiring verification

- Exact YouTube/Instagram/TikTok upload and processing infrastructure.
- Provider multipart API, checksum, storage, dedup, transcoder, moderation, and replay implementation.
- Provider-specific retention, cross-region replication, and rights behavior.

## Evidence boundaries

Architecture and capacities are educational estimates. Production implementation requires provider workload benchmarks, storage and egress pricing, multipart limits, media parser security review, transcoder capacity tests, legal/rights review, and regional compliance.
