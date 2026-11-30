**English** | [日本語](2026-cloudflare-radar-post-quantum-tls.ja.md)

# What Cloudflare Radar measures about post-quantum TLS

## Overview

- Cloudflare Radar displays adoption of post-quantum key exchange in observed HTTPS traffic and support among scanned customer origins.
- The browser-to-Cloudflare series counts requests. The origin series counts scanned TLS 1.3-compatible origins that support X25519MLKEM768.
- The page shows a rolling four-week view of two different populations. It measures key agreement, with certificate signature migration outside this measure.

## Six practical takeaways

- Adoption is the share of HTTPS requests to Cloudflare whose connections negotiated post-quantum key exchange.
- Origin readiness is the share of scanned Cloudflare customer origins that support X25519MLKEM768. Daily scans are limited to TLS 1.3-compatible origins.
- The origin check measures support for a hybrid of X25519 and ML-KEM-768. Configured preference and routine use require separate observations.
- The two series have different denominators, one for requests and one for scanned servers.
- The supplied four-week view rolls over time. Comparing snapshots requires dates, geography, and the traffic filter.
- For a TLS migration inventory, track client-facing and origin connections distinctly and document certificate signature algorithms separately.

## Source and verification scope

- Cloudflare Radar, worldwide view, `dateRange=28d`. Dashboard and official measurement notes checked 2026-12-01. This note records definitions and scope. Graph values and individual host checks were not recorded.
- [Radar four-week view](https://radar.cloudflare.com/post-quantum?dateRange=28d) · [Radar glossary](https://developers.cloudflare.com/radar/glossary/#post-quantum-encryption-adoption) · [Origin scanning methodology](https://developers.cloudflare.com/changelog/post/2026-02-27-radar-pq-key-transparency/)

## Two parts of the connection

The edge view describes observed requests reaching Cloudflare. The origin view comes from daily compatibility scans of a set of customer servers. An origin can accept a hybrid group even when a particular connection negotiates something else. Neither instrument measures a site’s full cryptographic inventory.

## Related note

[QERS and PQC for IoT](2026-qers-pqc-iot.md) considers controlled PQC experiments in resource-constrained settings. Radar provides aggregate web deployment observations at a different scale.

## Proposed small check

Choose a fixed observation date. Record the dashboard’s time window, geographic scope, filters, and the denominator of each series. For an owned test service, record the negotiated key exchange for the edge and origin separately. Status is proposed.
