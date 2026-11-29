**English** | [日本語](2026-okf-procedure-memory-hiring-assistants.ja.md)

# OKF episode retrieval and Procedure Memory across assistant sessions

## Overview

- A preprint using simulated hiring conversations to study whether an assistant can recover evolving recruiter preferences across sessions.
- The authors connect episodes with an Open Knowledge Format (OKF) index and add reusable procedures learned from prior decisions.
- The results measure simulated preference inference and a general personalization benchmark. Real hiring outcomes and fairness were outside the evaluation.

## Six practical takeaways

- The OKF index connects earlier episodes through event lineage, helping retrieval follow the sequence of decisions and subsequent changes.
- Procedure Memory distills recurring patterns through prompted reflection or reinforcement learning.
- In medium and high project overlap, OKF retrieval reached low-priority preference F1 of 0.927 and 0.945. Average retrieved context was about 69% smaller than with full history.
- Procedure Memory reduced conversational turns by up to 39% versus no memory. The long-horizon reinforcement-learning variant achieved 60% on both correct abstention and exact-field identification.
- On PersonaMem-v2, the combined method scored 50.2% accuracy versus 48.6% for full history, with 90.5% fewer reader input tokens.
- A low-stakes evaluation can track evidence retrieval and justified abstention alongside efficiency, using synthetic cross-session preference changes.

## Source and verification scope

- Praveen Kumar Bodigutla, Yizhi Zhang, Sai Vivek Kanaparthy, and Arup De. *Procedure Inference as Memory: Learning Recruiter Decision Procedures from OKF-Structured Episodes in Multi-Session Hiring Assistants*. arXiv:2611.34576v1, 2026-11-25 UTC.
- Primary source checked on 2026-11-30. Reviewed the simulation, evaluation criteria, results, and appendix on the external benchmark. No independent rerun.
- [arXiv record](https://arxiv.org/abs/2611.34576) · [v1 full text](https://arxiv.org/html/2611.34576v1)

## Comparison and interpretation

Baselines include no memory, full history, and conversation search. On the long-horizon test, adding RL-based Procedure Memory to OKF retrieval increased correct abstention from 30% to 60% while exact-field identification stayed at 60%. The separate denominators cover cases with insufficient and sufficient evidence, respectively. The external benchmark addresses personalization. The 1.6-point difference against full history is reported as a point estimate.

## Limits and related note

Preference agreement and shorter dialogues measure fidelity and efficiency in the simulated task. Evaluation of consequential outcomes, equal treatment, and actual recruiter workflows would require other evidence. [Agent memory components](../llm-infrastructure/2026-anthropic-agent-memory-components.md) discusses how retained context can be organized.

## Proposed small check

Use fictional preferences for formatting or documentation. Write episodes with confirmed revisions and ambiguous cases. Compare retrieval with full history and record evidence precision, correct abstention, turns, and input tokens. Status is proposed.
