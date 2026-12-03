**English** | [日本語](2026-nsa-nss-cnsa2-immediate-pqc-transition.ja.md)

# NSA’s post-quantum migration advisory for National Security Systems

## Overview

- NSA urges owners, operators, and vendors of US National Security Systems (NSS) to accelerate the transition to post-quantum cryptography immediately.
- The release prioritizes CNSA 2.0, cryptographic inventories, firmware signatures, and hardware roots of trust.
- NSA’s FAQ sets January 1, 2027 for CNSA 2.0 in new NSS acquisitions and the end of 2030 for phasing out unsupported equipment and services, subject to exceptions.

## Six practical points

- Check which acquisitions fall within NSS requirements.
- Inventory public-key algorithms, signatures, and firmware validation by product.
- Start with signatures and roots of trust that are difficult to update after purchase.
- Specify CNSA 2.0 in acquisitions and confirm relevant product validation.
- Record updates, replacements, exceptions, and deadlines for fielded equipment.
- Check compute and memory for future algorithm changes and the reporting process for remaining systems.

## Source and review scope

- NSA, 2026-12-02. Reviewed the press release and October 2026 CNSA 2.0 FAQ on 2026-12-04 JST. The linked advisory PDF was unavailable for text review. No implementation was tested.
- [NSA press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [Advisory PDF linked by the release](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
- [NSA CNSA 2.0 FAQ, October 2026](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/1/CSI_CNSA_2.0_FAQ_.PDF#page=18)

## Reading the results or announcement

The dates come from the FAQ’s description of CNSSP 15 for NSS. The FAQ also describes protection profiles and authorized exceptions. The related note covers the separate industry statement supporting migration.

## Related notes

[The eight-company joint statement on post-quantum migration](2026-industry-joint-statement-pqc-migration.md)
