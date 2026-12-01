**English** | [日本語](2026-cloudflare-pqc-lattice-research-practical-security.ja.md)

# Cloudflare’s assessment of lattice research and deployed post-quantum cryptography

## Overview

- Cloudflare comments on four papers and a Lean formalization that Anthropic published about lattice problems.
- Cloudflare argues that the theoretical progress does not provide a practical break of deployed ML-KEM or ML-DSA parameter sets, given the estimated resource and runtime requirements.
- This is a dated assessment of the reported research. It does not establish unconditional security or test a particular implementation.

## Six practical takeaways

- Anthropic released four lattice papers and a Lean formalization. Cloudflare evaluates their implications for practical cryptographic deployments.
- ML-KEM is the NIST key-encapsulation standard. ML-DSA is the separate digital signature standard.
- A better asymptotic bound can coexist with an infeasible cost at deployed parameter sizes.
- Cloudflare points to very large quantum-memory requirements and estimates that the proposed approach would be slower at deployed sizes than known classical approaches.
- Cloudflare says its migration continues and reports post-quantum encryption for 73% of human traffic to Cloudflare on the article date.
- The adoption statistic covers Cloudflare’s human-traffic measurement. Individual implementations, certificate signatures, and exact security margins require separate evidence.

## Source and verification scope

- JP Aumasson, Mari Galicer, Christopher Patton, and Bas Westerbaan, Cloudflare Blog, 2026-12-01. On 2026-12-02, checked the article, the Anthropic repository’s description of its artifacts, and the NIST standard abstracts. No independent resource estimate, Lean proof check, or implementation test was performed.
- [Cloudflare article](https://blog.cloudflare.com/pq-is-still-safe) · [ML-KEM, FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) · [ML-DSA, FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)

## What the assessment covers

A mathematical result about scaling should be read together with assumptions and concrete parameter estimates. Cloudflare’s position is that the new research changes the theoretical picture without supplying an economically or physically plausible means to compromise the deployed parameter sets. Its statement is about this research as reviewed at publication.

## Related note

[Cloudflare Radar’s post-quantum TLS metrics](2026-cloudflare-radar-post-quantum-tls.md) records the denominator and the distinction between key exchange at Cloudflare’s edge and scan-based readiness of origins.

## Proposed document check

For a fictional software inventory, separate schemes by their purpose and note the standard and parameter set used. When reading a research claim, record which concrete setting and resource assumptions its conclusion covers. Status is proposed.
