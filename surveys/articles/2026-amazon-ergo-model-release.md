**English** | [日本語](2026-amazon-ergo-model-release.ja.md)

# Amazon Ergo on Bedrock and as an open-weight model

## Overview

- Amazon Ergo 1.0 is a mixture-of-experts model for software engineering, with 1.1 trillion total parameters, 55 billion active per token, and a one-million-token context window.
- Amazon reports over 400 output tokens per second in standard Bedrock serving. Its faster Turbo mode was in limited preview.
- The announcement distinguishes public coding benchmarks from Amazon’s internal held-out FMR-Bench. The model card, availability notice, and weight license add deployment conditions.

## Six practical points

- Amazon reports 74.2% pass@1 on DeepSWE and a score of 31.5 on FrontierSWE v2. Record the metric and comparison set for each.
- Treat FMR-Bench as Amazon’s internal held-out suite and use workspace tasks to test how well results transfer.
- Standard Bedrock launch rates were $1 per million input tokens and $3 per million output tokens. Track successful task cost across retries.
- Amazon reports 2,200 output tokens per second for limited-preview Turbo and deferred its pricing.
- Compare US and Global Bedrock inference profiles when deciding where requests can be processed.
- Self-hosting shifts deployment safeguards and data protection to the operator. Check the acceptable-use terms and model-as-a-service clause before redistribution or service delivery.

## Source and review scope

- Amazon Frontier Model Research, 2026-12-01. Reviewed the launch post, Bedrock launch notice, model card, and license on 2026-12-02 JST. No independent benchmark or inference test was run.
- [Amazon Frontier Model Research announcement](https://www.aboutamazon.com/amazon-ergo)
- [Bedrock model card](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- [Bedrock launch and regional availability](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)
- [Amazon Ergo Open-Weights License](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html)

## Benchmark and deployment conditions

The release table marks third-party leaderboard entries and identifies Amazon’s own runs. Its DeepSWE comparison includes a higher-ranked open-weight model outside the US. The weights use Amazon’s custom license, which requires a separate agreement for covered model-as-a-service providers above its revenue threshold.

## Related notes

[AWS re:Invent 2026 agent infrastructure roundup](../llm-infrastructure/2026-aws-reinvent-agent-infrastructure.md)

## A small proposed check

On ordinary development tasks with verified outcomes, keep the agent and budget fixed. Log task success, wall-clock time, model charges, and retries on the serving option under consideration.
