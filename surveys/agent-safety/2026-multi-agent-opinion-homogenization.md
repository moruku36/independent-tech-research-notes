**English** | [日本語](2026-multi-agent-opinion-homogenization.ja.md)

# When discussion reduces opinion diversity in LLM agent groups

## Overview

- The preprint compares multi-agent discussions about contested topics with solo runs of the same persona-prompted agents.
- In 98 of 108 runs, the final stance variance was lower in the discussion group than in its solo reference. The solo runs themselves lost 44% of their variance on average.
- The tested prompt interventions generally delayed convergence by about one round. The authors did not test oversight tasks with verifiable answers.

## Six practical points

- Treat the 25 agents as a discussion setup. The study covers three 7–8B open models, four topics, three network types and ten rounds.
- Use the matched solo reference to estimate the additional change associated with interaction.
- In 53 group runs, all agents expressing a position ended on the same side.
- Record initial judgments independently before releasing other agents’ answers.
- Measure stance diversity and correctness separately when the task permits checking the answer.
- Check whether a change preserves useful independent reasoning. The study did not measure argument quality, and the shared scorer and network density limit interpretation.

## Source and review scope

- Aya Fadel, Walid Fahs, Rodayna Hmede, Rida Khatoun, and Omran Berjawi. arXiv:2611.37216v1, 2026-11-27 UTC. Read the design, main results and limitations on 2026-12-02 JST. Results were not reproduced.
- [arXiv](https://arxiv.org/abs/2611.37216)
- [arXiv v1 PDF](https://arxiv.org/pdf/2611.37216v1)

## What the control isolates

The same persona-prompted agents revise their positions over time in both conditions. The solo condition removes exposure to peers. A separate scorer reads the expressed stances, and the authors also compare the result with agents’ self-declared positions.

## Related notes

[Agent swarms and coordination through a shared board](../coding-agents/2026-philipp-schmid-agent-swarms.md)

## A small proposed check

Choose a harmless task with objectively checkable answers. Capture each agent’s first answer before discussion, run a comparable solo condition, and compare accuracy and disagreement at equal round counts.
