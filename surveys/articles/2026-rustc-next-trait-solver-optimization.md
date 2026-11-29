**English** | [日本語](2026-rustc-next-trait-solver-optimization.ja.md)

# Rustc’s next trait solver and when a cached answer can be reused

## Overview

- Jana Dönszelmann’s technical write-up explains why Rust’s next-generation trait solver needed performance work before stabilization.
- The solver canonicalizes trait goals and tracks contextual dependencies. An opaque-type cache change improved the reported `wg-grammar` hit rate and compile time.
- The headline timing covers one compiler benchmark. Rust 1.102 is described as the intended stabilization target.

## Six practical takeaways

- The trait solver checks whether bounds hold, including obligations that produce further obligations.
- Canonicalization lets goals with different variable names share a cache representation. Relevant parameter bounds still affect the answer.
- Some simple goals are cheap enough to answer directly and avoid cache lookup overhead.
- The redesigned cache tracks when an answer depends on opaque types and reevaluates it when those conditions can change the answer.
- For `wg-grammar`, the author reports a hit rate change from 73% to 79% and compile time from 28 seconds to 14 seconds.
- For another crate, compare wall time, cache behavior, and diagnostic correctness on pinned inputs before interpreting either improvement.

## Source and verification scope

- Jana Dönszelmann, 2026-11-25, a write-up of a EuroRust talk given 2026-10-15. Checked 2026-11-30. The benchmarks were not independently rerun.
- [Author’s write-up](https://donsz.nl/blog/optimizing-rustcs-next-trait-solver) · [Rust project’s nightly announcement](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/) · [Rust Compiler Development Guide](https://rustc-dev-guide.rust-lang.org/solve/trait-solving.html)

## Where the cost came from

The write-up describes a lifetime rollback case that copied many variables repeatedly, giving quadratic work in that example. A separate `wg-grammar` optimization records opaque-type dependence with cache answers. It avoids splitting entries when that state is irrelevant and retries when the dependency matters.

## How to read the benchmark

The reported hit rate increased by six percentage points. The author also shows a longer performance history in CPU cycles reflecting multiple changes. Treat that series and the 28-to-14-second example as different measurements. The planned stabilization version is recorded as the article’s expectation.

## Related note

[Cache engineering for agents](../llm-infrastructure/2026-cache-engineering-for-agents.md) concerns a different layer of the stack, with a shared practical question about when reusing cached work pays for its overhead.

## Proposed small check

On a pinned toolchain and crate, repeat the same build with controlled cache settings and record elapsed time and output diagnostics. For a solver change, include contexts where the same-looking goal has different assumptions. Status is proposed.
