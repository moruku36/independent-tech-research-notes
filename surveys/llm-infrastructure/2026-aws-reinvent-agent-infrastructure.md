**English** | [日本語](2026-aws-reinvent-agent-infrastructure.ja.md)

# AWS re:Invent 2026 on infrastructure and controls for agents

## Overview

- AWS describes the infrastructure for running agents across models, compute, and external actions.
- The roundup covers Amazon Ergo, Bedrock Gateway, AWS Greenlight, agent identity, and evaluation and audit services.
- AWS frames performance in terms of task completion, where model calls share time and cost with actions such as builds and tests.

## Six practical points

- Amazon Ergo is generally available on Bedrock at announcement. Turbo mode was in limited preview.
- Bedrock Gateway was in limited preview, with identity-linked model permissions, budgets, and cost breakdowns.
- AWS Greenlight was in preview. It checks proposed actions against customer-approved rules outside the agent.
- AWS also describes IAM identities for agents, CloudWatch Omni agent experiments and AWS Assurance evidence collection.
- Measure an entire task, including tool waits, CPU work, and retries, when evaluating Graviton5 and accelerator changes.
- For a pilot, record permitted actions, policy decisions, task duration, and cost for each completed task.

## Source and review scope

- Matt Wood, AWS News Blog, 2026-12-01. Reviewed the official English article 2026-12-02 JST. Availability is as stated at announcement. No deployment or performance measurements were run.
- [AWS News Blog (Japanese link supplied)](https://aws.amazon.com/jp/blogs/aws/aws-builds-for-more-ambitious-agents/)
- [AWS News Blog (English source reviewed)](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)

## Controls around the agent

The article describes distinct locations for controls. Bedrock Gateway addresses model access and spending. Greenlight applies approved rules to actions. Agent identity supports attribution, while experiments and audit evidence help review behavior across releases.

## Related notes

[Amazon Ergo model release and evaluation](../articles/2026-amazon-ergo-model-release.md)

## A small proposed check

Use a test task with predefined actions and a fixed budget. Check whether a disallowed action is blocked and attributed, then record elapsed time and cost for tasks that pass the acceptance checks.
