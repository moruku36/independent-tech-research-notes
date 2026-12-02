**English** | [日本語](2026-anthropic-claude-aws-deployment-options.ja.md)

# Claude deployment options on AWS and AWS AI Factories

## Overview

- At re:Invent, Anthropic announced Claude Managed Agents for Amazon Bedrock and Claude via AWS AI Factories.
- With AWS AI Factories, AWS deploys and operates infrastructure in the customer's data center, where Claude inference runs.
- Anthropic operates the existing Claude Platform on AWS. The service operator and data-processing conditions depend on the deployment option.

## Six practical points

- Distinguish requirements for model API access from requirements for an agent runtime that handles long-running tasks.
- Map where prompts, outputs, and inference stay, and identify the service operator.
- Claude via AWS AI Factories is available in approved geographies, with Fable access varying by geography.
- For an on-premises project, check operator requirements agreed with AWS and connections to existing systems.
- Enterprise Frontier Safeguards was in public beta for eligible customers. Its Bedrock offering uses customer-controlled S3 and did not cover Managed Agents sessions at announcement.
- Compare model choice, service geography, data processor, and log storage for each purchasing option.

## Source and review scope

- Anthropic and Amazon announcements dated 2026-12-02. Reviewed the official English Anthropic article, on-premises product details, and Amazon's announcement on 2026-12-03 JST. Infrastructure and data flows were not tested.
- [Japanese URL supplied](https://claude.com/ja/resources/articles/new-ways-to-build-with-claude-on-aws)
- [Anthropic announcement reviewed](https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws)
- [Anthropic's AWS AI Factories details](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories)
- [Amazon announcement](https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents)

## Scope of the on-premises offering

Anthropic says inference runs within the customer's facility and prompts and outputs stay there by default. Opus, Sonnet, and Haiku are listed, with Fable subject to geography. The Bedrock Managed Agents preview is a separate offering.

## Related notes

[Claude Managed Agents for Amazon Bedrock preview boundaries](2026-anthropic-claude-managed-agents-bedrock-preview.md)

## A small proposed check

For a fictional document workflow, draw a data-flow diagram covering users, inference, the work environment, and log storage. Confirm model and safeguard coverage before using real data.
