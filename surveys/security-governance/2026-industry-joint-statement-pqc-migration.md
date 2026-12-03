**English** | [日本語](2026-industry-joint-statement-pqc-migration.ja.md)

# The eight-company joint statement on post-quantum migration

## Overview

- Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle support US government guidance to accelerate migration to NIST post-quantum cryptography standards.
- The signatories say they are helping organizations and governments implement the transition. The statement gives no product-specific rollout dates or completion metrics.
- In a separate statement, the US ONCD, NSA, and CISA say recent advances in AI do not present an immediate and widespread threat to that cryptography in their current assessment.

## Six practical points

- Inventory public-key uses and dependencies across TLS, VPNs, certificates, code signing, and other systems.
- Plan key establishment and signatures separately. FIPS 203 specifies ML-KEM for key establishment. FIPS 204 and 205 specify the ML-DSA and SLH-DSA signature schemes.
- Prioritize data that must remain confidential for a long time and systems of high importance.
- Confirm supported products and versions with vendors and test interoperability with customers and partners.
- Start with a small deployment, check the negotiated algorithms and compatibility, and record owners and target dates for the rollout.
- Track theoretical findings, agency threat assessments, and compatibility evidence from your own environment separately.

## Source and review scope

- Joint statement from eight companies, published by OpenAI on 2026-12-02. Reviewed the statement, the separate US agency statement, the UK NCSC research assessment, and NIST guidance and standards notices on 2026-12-03 JST. No implementation was tested.
- [Joint statement from eight companies, published by OpenAI](https://openai.com/index/joint-statement-post-quantum-cryptography/)
- [Joint statement from the US ONCD, NSA, and CISA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/)
- [UK NCSC assessment of the recent research](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research?adhoc_referrer=4180900817587)
- [NIST IR 8547 transition guidance](https://www.nist.gov/publications/transition-post-quantum-cryptography-standards)
- [NIST announcement of the approved PQC standards](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved)

## Related assessments from public agencies

The US ONCD, NSA, and CISA call for faster government and industry coordination, without identifying the affected algorithms or technical findings in their statement. The UK NCSC evaluates Anthropic's public research specifically and concludes that it does not threaten standardized and deployed ML-KEM or ML-DSA. The statements address different scopes.

## Related notes

[Cloudflare's assessment of lattice research and practical post-quantum security](2026-cloudflare-pqc-lattice-research-practical-security.md)

## A small proposed check

Pick one test connection and record its current key-establishment method and supported versions at both ends. In the test environment, check the negotiated method, connection failures, and compatibility with existing clients before wider rollout.
