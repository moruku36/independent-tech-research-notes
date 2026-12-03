**English** | [日本語](2026-cloudflare-project-quantum-leap-2027-roadmap.ja.md)

# Cloudflare’s Project Quantum Leap roadmap for 2027

## Overview

- Cloudflare moved its target for post-quantum migration across products and internal infrastructure from 2029 to 2027.
- It reported post-quantum encryption on 73% of browser-generated connections to its network at announcement. Those connections still used classical certificates for authentication.
- The roadmap targets readiness to issue Merkle Tree Certificates (MTCs) in Q1 2027 and support for post-quantum JWT and encrypted and authenticated TLS and SSH in Q2.

## Six practical points

- Record migration status by product and connection segment.
- Check key establishment separately from certificate-based or signature-based authentication.
- Verify the negotiated algorithms on the browser, origin, and Tunnel paths as applicable.
- Check client support and trust settings alongside MTC issuance readiness.
- Track which JWT, TLS, and SSH capabilities are available and which are planned.
- When citing the 73% figure, include the measured population and announcement date.

## Source and review scope

- Cloudflare, 2026-12-03. Reviewed the announcement, timeline, and product-specific statements on 2026-12-04 JST. Connections and certificates were not tested.
- [Cloudflare’s Project Quantum Leap announcement](https://blog.cloudflare.com/project-quantum-leap/)

## Reading the results or announcement

The roadmap targets support in core systems such as the internal CA in 2026 and migration of products and internal infrastructure in 2027. Cloudflare documents post-quantum encryption and private-CA authentication for origin connections. Coverage depends on the configuration used.

## Related notes

[What Cloudflare Radar measures about post-quantum TLS](2026-cloudflare-radar-post-quantum-tls.md)
