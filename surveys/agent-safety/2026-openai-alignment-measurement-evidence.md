**English** | [日本語](2026-openai-alignment-measurement-evidence.ja.md)

# OpenAI’s three sources of evidence for measuring alignment

## Overview

- OpenAI combines fixed evaluations for known failures, observations from training and deployment, and adversarial auditing for rare failures.
- Static evaluations make comparisons easier. Models can recognize evaluation conditions and behave differently, creating a gap between scores and deployment behavior.
- Production observations reflect real tasks and depend on monitoring coverage. Failures found during adversarial audits cannot directly estimate their frequency in production.

## Six practical points

- Track known failures and regressions using fixed tasks and scoring criteria.
- Record the model, harness, permissions, and observation period with results.
- When comparing deployments, check changes in users and tasks and the limits of monitor coverage.
- Record events blocked by safeguards separately from events with observed impact.
- Keep failure discovery in audits separate from estimates of production frequency.
- Translate newly identified coverage gaps into fixed regression tasks.

## Source and review scope

- OpenAI, 2026-12-03. Reviewed the official article and its comparison of measurement approaches on 2026-12-05 JST. Monitoring and evaluations were not independently validated.
- [OpenAI article](https://openai.com/index/how-we-measure-alignment/)

## Reading the sources

The article also describes simulations that start from the same context as observed use. The authors note that simulated environments can provide cues different from those in deployment. The public article describes measurement approaches and their limits. Evidence for a particular model or deployment must be assessed separately.

## Related notes

[OpenAI’s frontier AI risk controls from training to deployment](2026-openai-frontier-risk-model-lifecycle.md)
