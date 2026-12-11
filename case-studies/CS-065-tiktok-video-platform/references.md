# CS-065 — Research References and Evidence Register

## Supplied documents

1. Codorythm 250 Case Studies catalogue.
2. System Design Knowledge Library.

## Technical references

- HTTP range and resumable upload concepts: https://datatracker.ietf.org/doc/html/rfc9110
- HTTP signed URL-style design is provider-specific and should follow the provider security model.
- HLS: https://developer.apple.com/streaming/
- DASH: https://dashif.org/
- MPEG-DASH overview: https://www.w3.org/TR/mse-byte-stream-format-mpeg/
- FFmpeg media processing: https://ffmpeg.org/documentation.html
- OpenID Connect: https://openid.net/specs/openid-connect-core-1_0.html
- OAuth 2.0: https://datatracker.ietf.org/doc/html/rfc6749
- Kafka event streaming: https://kafka.apache.org/documentation/
- Redis caching: https://redis.io/docs/latest/
- Elasticsearch/OpenSearch search indexes: https://opensearch.org/docs/latest/
- CDN origin shielding: provider-specific; use the chosen CDN official architecture guidance.
- Live ingest/LL-HLS/DASH are protocol/application-specific.

## Claims requiring verification

- Exact TikTok/ByteDance infrastructure, ranking, candidate sources, scale, cache topology, and moderation implementation.
- Exact source retention, transcode ladder, codec/container, CDN, and rights implementation.
- Platform-specific live protocol, product behavior, or regulatory implementation.

## Evidence boundaries

The figures and architectures in this case are intentionally illustrative. Real systems require workload benchmarks, measured CDN/QoE, candidate-store sizing, ranking experimentation, moderation review, legal review, and region-specific privacy/rights validation.
