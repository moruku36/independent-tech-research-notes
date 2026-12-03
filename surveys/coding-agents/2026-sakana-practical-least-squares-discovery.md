**English** | [日本語](2026-sakana-practical-least-squares-discovery.ja.md)

# Sakana AI’s search for workload-specific least-squares solvers

## Overview

- The researchers use ShinkaEvolve to search for least-squares solvers. They measure candidate runtime after checking whether each solver meets the target accuracy on the chosen workload.
- On held-out SUSY problems with one million rows and 2,000 columns, the discovered solvers were about 2.0 times as fast at medium accuracy and 1.5 times as fast at high accuracy as the fastest qualifying baseline.
- Speed gains transferred to some new matrix sizes and condition numbers. Tests requiring tighter accuracy or markedly different matrix structure included cases where the solver missed the target.

## Six practical points

- Set the allowable ratio of the residual norm to the optimum for the intended use.
- Separate search and final evaluation inputs, recording matrix size, conditioning, and structure.
- Alternate the candidate and starting solver on the same input and use the median of repeated timing ratios.
- Record warm-up, CPU affinity, and thread counts, and benchmark on the deployment hardware as well.
- On SUSY, the times were 20.7 vs. 41.4 seconds at medium accuracy and 48.3 vs. 73.7 seconds at high accuracy. Compare only qualifying baselines.
- Include the time and compute spent on discovery when estimating how many repeated solves are required to recover the search cost.

## Source and review scope

- Marco Pirazzini and Robert Tjarko Lange, arXiv:2611.40024v1, 2026-11-29 UTC. The Sakana AI write-up is dated December 2026. Reviewed the write-up and the paper’s methods, results, and limitations on 2026-12-04 JST. No runs were reproduced or independently timed.
- [Sakana AI research article](https://pub.sakana.ai/auto-disco-ls/)
- [arXiv record](https://arxiv.org/abs/2611.40024)
- [arXiv v1 full text](https://arxiv.org/html/2611.40024v1)

## Conditions behind the speedups

The SUSY case used ten 100,000-row blocks for search and three disjoint one-million-row blocks for evaluation. A solver’s residual norm could be at most 1 + ε times the reference residual norm. The medium and high settings used ε of 10⁻⁴ and 10⁻¹² and yielded different solvers. Each solve was timed on a single thread of an Intel Xeon Platinum 8481C. Search evaluated candidates in parallel.

## Related notes

[Program search with ShinkaEvolve](2025-sakana-shinkaevolve.md)

## A small proposed check

Choose a recurring matrix workload and set the residual target. Alternate the existing solver and the candidate on inputs held out from discovery. Record missed targets and timing outliers and estimate how long it would take to recover the search cost.
