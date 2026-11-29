**English** | [日本語](2026-deepbinary-benchmark-evidence-and-scoring.ja.md)

# DeepBinary and the evaluation of AI-generated vulnerability reports

## Overview

- DeepBinary is a preprint about evaluating AI-generated vulnerability reports for closed-source Windows kernel software.
- On 12 binaries, the main comparison counted 248 findings after deduplication within each model. A separate analysis counted 146 distinct defects the authors classified as previously unknown.
- The two counts use different scopes, and the estimated bounty is a benchmark score. Target coverage and repeated-run evidence are limited.

## Six practical takeaways

- DeepBinary studies whether candidate reports can be assessed consistently when there is no complete list of defects in advance.
- The benchmark combines execution-based evidence with model-assisted judgments about validity, duplication, and impact.
- The main comparison counted 248 findings from 334 submitted reports. Two models finding the same defect could each receive credit.
- Across two experiments, the authors separately deduplicated findings they classified as previously unknown and reported 146 distinct defects.
- The aggregate US$661,000 estimate applies to the main comparison and uses assigned impact classes. It represents simulated scoring rather than award records.
- For defensive triage, count submissions, validated reports, distinct defects, and severity separately. The main model comparison used one run per model and target.

## Source and verification scope

- Jongseong Kim, Hwiwon Lee, Dongjun Kim, and Lingming Zhang. *Benchmarking Open-Ended Vulnerability Discovery in Windows Kernel Binaries*. arXiv:2611.33486v1, 2026-11-24 UTC.
- Primary source checked on 2026-11-30. Reviewed the aggregate results, the definitions behind the counts, and the limitations. Individual reports and vendor adjudication were not independently verified.
- [arXiv record](https://arxiv.org/abs/2611.33486)

## How the counts differ

Table IV sums unique findings inside each model’s campaigns for the main comparison. Section IV-E uses a different pool and deduplicates previously unknown findings across two experiments. The counts cannot be added. The reported 74% is the share of submissions counted as unique findings in the main comparison. The full set of underlying defects is unknown, so recall remains unmeasured.

## Evidence limits

Model-assisted adjudication contributes to the counts and the impact class used for the monetary score. The primary model comparison ran once per model-target combination on the selected binaries. The reported numbers characterize the benchmark’s configurations.

## Related note

[ROGUE-AI and matched controls for auditing agent incidents](2026-rogue-ai-incident-audit-controls.md) also illustrates why reported results need a clear denominator and separate evidence assessment.

## Proposed small check

Create a fictional triage queue with duplicate descriptions of ordinary software defects and incomplete reports. Compare submission totals, independently adjudicated totals, and root-cause counts. Record where reviewers disagree. Status is proposed.
