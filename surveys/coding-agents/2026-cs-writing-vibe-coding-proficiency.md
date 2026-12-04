**English** | [日本語](2026-cs-writing-vibe-coding-proficiency.ja.md)

# Computer science achievement and writing in vibe coding tasks

## Overview

- A preregistered cross-sectional study assessed 100 tertiary students. They prompted an LLM and iterated from rendered GUI behavior with source code hidden.
- Average performance across three tasks correlated positively with the CS achievement test (r = .386) and the writing assessment (r = .290). Both correlations were statistically significant.
- After controlling for ICAR16 general reasoning scores, CS remained significant (partial r = .281, p = .005). Writing did not reach statistical significance at the 5% level (partial r = .186, p = .066).

## Six practical points

- The tasks were GUI development with source hidden. Test transfer to workflows involving code review or editing separately.
- The three 15-minute tasks covered replication, feature addition, and development without a reference app. Record task type and time limits.
- Record how CS achievement, writing, and general reasoning are measured, and distinguish bivariate from adjusted associations.
- The model with CS and writing alone had R² = .208. Adding CS to writing increased R² by .125. Adding writing to CS increased it by .059.
- Prompt quality was a candidate link between writing and task scores. The mediation analysis used cross-sectional data, so testing causality needs a different design.
- For instruction, assess precise requirements and CS fundamentals as separate skills using comparable tasks with common acceptance criteria.

## Source and review scope

- Sverrir Thorgeirsson, Theo B. Weidmann, and Zhendong Su. CHI 2026, arXiv:2603.14133v1 (2026-03-14 UTC). Reviewed the methods, Table 3, regression and mediation analyses, and limitations on 2026-12-04 JST. No reanalysis or replication was run.
- [arXiv record](https://arxiv.org/abs/2603.14133)
- [arXiv v1 full text](https://arxiv.org/html/2603.14133v1)
- [Preregistration](https://aspredicted.org/wg3h-dx9m.pdf)

## Assessment conditions and statistical models

Students recruited in the Zurich area had taken introductory CS, had used LLMs for programming, and met a C1 English requirement. The custom tool used Claude Sonnet 4. One author graded the GUI outputs against a predefined rubric, and the writing measure was developed for this study. The two-predictor regression omits ICAR16. The partial-correlations analysis controls for it.

## Related notes

[Evidence on the impact of CLI coding-agent adoption](2026-cli-coding-agents-adoption-impact.md)

## A small proposed check

Use comparable GUI tasks to evaluate writing clear requirements and reasoning about state and control flow. Hold task time and scoring fixed, and specify comparison conditions before evaluating instructional effects.
