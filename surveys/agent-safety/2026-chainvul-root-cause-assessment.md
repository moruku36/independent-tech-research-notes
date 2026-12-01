**English** | [日本語](2026-chainvul-root-cause-assessment.ja.md)

# ChainVul and root-cause evidence in vulnerability report assessment

## Overview

- ChainVul is a 1,000-sample benchmark for defensive assessment of vulnerability reports by language models and agents.
- The authors use structured root-cause annotations both to define relevant code context and to judge whether reports match the reference finding.
- The annotation audit, the grader comparison, and the detection experiments measure three different outcomes.

## Six practical points

- Separate evidence available to the reviewer from the rules used to score the review.
- In a 100-sample manual audit, the authors report 87.8% coverage of key statements and 98% accuracy on reference conditions.
- Nearly 60% of the benchmark samples needed context beyond the patch-based representation, according to the paper.
- Table I reports gains of 10–38 percentage points in matching accuracy against human labels across the four report-generating models.
- Most detection experiments use 300 samples. Read detection F1 and paired accuracy separately from matching accuracy.
- For defensive triage, sample reports for human adjudication and track disagreement about the evidence and the resulting decision.

## Source and review scope

- Tiantian Sun, Yuyang Xie, Jinlong He, Shixin Zhang, Jiwei Yan, Jun Yan, and Jian Zhang. arXiv:2611.37035v1, 2026-11-27 UTC. Read the annotation, results and limitations sections on 2026-12-02 JST. Results were not reproduced.
- [arXiv](https://arxiv.org/abs/2611.37035)
- [arXiv v1 full text](https://arxiv.org/html/2611.37035v1)

## Interpreting the grader comparison

Table I holds the candidate reports fixed and compares two automated judgments against labels supplied by human reviewers. The gains measure agreement with those labels. The detection experiments vary the evidence shown to the system and report separate metrics.

## Related notes

[DeepBinary and vulnerability report adjudication](2026-deepbinary-benchmark-evidence-and-scoring.md)

## A small proposed check

Use fictional reports about ordinary software defects. Ask two reviewers to grade the same reports independently and record agreement before and after providing a shared reference description. Record ambiguous cases for revision.
