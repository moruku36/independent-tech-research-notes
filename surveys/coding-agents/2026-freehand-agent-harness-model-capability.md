**English** | [日本語](2026-freehand-agent-harness-model-capability.ja.md)

# Freehand and model capability in agent harness comparisons

## Overview

- Freehand is an agent harness with a general shell interface, editable working history, and feedback on tokens, cost, and elapsed time.
- Across 11 frontier settings on five benchmarks, Freehand scored 5.1 percentage points higher on average than the first-party harnesses and had 49% lower mean per-task cost at common list prices.
- On Terminal-Bench 4, the first-party harnesses led Freehand by 5.1–6.7 points for the three lower-tier models tested.

## Six practical points

- Hold the model, reasoning setting, task, and grader fixed when comparing harnesses.
- Record per-task score, list-price cost, and wall-clock time. The paper normalizes its reported time for factors including API speed and host hardware.
- Keep the 11-setting aggregate separate from the 10 settings restricted to GPT-6 Astra and Claude Opus 5.5.
- Evaluate history management by task length. On two Astra benchmarks it affected costs with no statistically clear change in score.
- Re-evaluate the harness when changing model tiers. The lower-tier reversal was measured on one benchmark.
- Consider environment permissions and auditability alongside success and cost for deployment. The paper's main comparisons used isolated evaluation environments.

## Source and review scope

- Zezi Zeng and nine coauthors. arXiv:2612.02442v1, 2026-12-01 UTC. Reviewed the main comparisons, model-tier results, and evaluation conditions on 2026-12-03 JST. No experiments were reproduced.
- [arXiv record](https://arxiv.org/abs/2612.02442)
- [arXiv v1 full text](https://arxiv.org/html/2612.02442v1)

## What was included in the comparison

GPT-6 Astra and Claude Opus 5.5 were tested on five benchmarks each. Gemini 4 Carbon was tested on Terminal-Bench 4. The authors used official graders and pinned harness versions. The comparison measures score, cost, and runtime. It does not evaluate production safety.

## Related notes

[A discussion of moving inference work into the harness](2026-harness-distillation-commentary.md)

## A small proposed check

Repeat benign aggregation or document-formatting tasks with known answers in an isolated environment. Keep the model and grader fixed, then compare completion, cost, wall-clock time, and what each run recorded.
