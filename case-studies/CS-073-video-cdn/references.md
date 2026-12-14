# CS-073 — Research References and Evidence Register

## Supplied documents

1. Codorythm 250 Case Studies catalogue.
2. System Design Knowledge Library.

## Technical references

- HLS: https://developer.apple.com/streaming/
- MPEG-DASH: https://dashif.org/
- HTTP caching/range: https://datatracker.ietf.org/doc/html/rfc9110
- HTTP cache directives: https://datatracker.ietf.org/doc/html/rfc9111
- DNS: https://datatracker.ietf.org/doc/html/rfc1035
- Anycast routing concepts: https://datatracker.ietf.org/doc/html/rfc4786
- Google Cloud CDN: https://cloud.google.com/cdn/docs/overview
- AWS CloudFront: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html
- Azure CDN: https://learn.microsoft.com/azure/cdn/
- Cloudflare cache: https://developers.cloudflare.com/cache/

## Claims requiring verification

- Exact YouTube/Netflix/Twitch CDN topology, edge sites, shields, origin, cache, routing, and purge internals.
- Exact live manifest, segment TTL, HTTP range, signed URL, and failover behavior.

## Evidence boundaries

Architecture and capacities are educational estimates. Production use requires CDN benchmark, edge/routing inventory, origin/shield sizing, cache hit testing, signed-token review, purge SLA, and regional compliance.
