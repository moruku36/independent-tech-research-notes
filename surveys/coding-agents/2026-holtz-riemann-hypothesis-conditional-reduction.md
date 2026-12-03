**English** | [日本語](2026-holtz-riemann-hypothesis-conditional-reduction.ja.md)

# Holtz’s reduction to the Riemann Hypothesis and the remaining estimate

## Overview

- Olga Holtz derives the Riemann Hypothesis from a one-sided bound for a weighted prime sum sampled at fourth powers j⁴.
- The sampling preserves poles of the relevant Mellin transform to the right of real part 1/2. A quadratic large sieve supplies a twist to avoid cancellation of the pole from a hypothetical off-line zeta zero.
- The paper expresses the estimate needed for the iterated theta-lift construction in a basis-independent form. It leaves the signed finite-place estimate (A) unproved.

## Six practical points

- Record the implication established in the paper separately from the proof of its premise.
- For Theorem 1.1, check the exponent, eligible prime sets, and which variables the constant may depend on.
- Trace the different roles of the sampling error and the choice of twist.
- Follow Corollary 5.2 back to (A). The one-sided estimate permits cancellation across places and scales.
- For the earlier Lean proof, check statement equivalence to Mathlib and proof checking of the exported derivation separately.
- When reporting an outstanding estimate, cite the paper version and equation number to identify where it is left unproved.

## Source and review scope

- Olga Holtz, *The Riemann Hypothesis for humans*, arXiv:2612.03144v1, 2026-12-02 UTC. Reviewed Theorem 1.1, supporting lemmas, (A), Corollary 5.2, and the Lean FRO and Mathlib Initiative statement on 2026-12-04 JST. The mathematical derivation was not independently verified and Lean was not rerun.
- [arXiv record](https://arxiv.org/abs/2612.03144)
- [arXiv v1 full text](https://arxiv.org/html/2612.03144v1)
- [Lean FRO and Mathlib Initiative verification statement](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)

## This paper’s implication and the earlier formal proof

Theorem 1.1 makes a one-sided bound C_{d,ε}T^{2+ε} for Σ_{j≤T} 4j³R_d(j⁴) a sufficient condition for every ε > 0 and eligible prime d. It also allows sufficiently large subsets of eligible primes. Corollary 5.2 makes estimate (A) sufficient to get the requisite upper bound. For the earlier Alpöge–Claude Lean proof, the Lean FRO and Mathlib Initiative separately report statement matching against Mathlib and checking the exported proof with multiple checkers.

## Related notes

[ProofPatch and reviewing Lean statements](2026-proofpatch-lean-statement-review.md)

## A small proposed check

List the assumptions of Theorem 1.1 and Corollary 5.2. Map each assumption to a proved lemma or to the estimate the paper leaves open. If consulting the earlier formal proof, compare the target named in the validation statement with the implications in this manuscript.
