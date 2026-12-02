**English** | [日本語](2026-anthropic-claude-managed-agents-bedrock-preview.ja.md)

# Claude Managed Agents for Amazon Bedrock and its preview boundaries

## Overview

- Claude Managed Agents for Amazon Bedrock is in public preview, with AWS operating the agent loop and processing data.
- Prompts, outputs, session history, and memory stay within AWS. Tools and code execution environments stay in the customer's AWS account.
- AWS documents preview Regions and boundaries for project isolation, retention, and API compatibility.

## Six practical points

- Tokyo is among the preview Regions. Match the workload to a listed endpoint.
- AgentCore Runtime uses one container per session. AgentCore Gateway applies the customer-defined IAM roles to tool access.
- Preview projects have no per-user isolation within a project. Check session container isolation and data access separately.
- Session transcripts, events, and memory stores are retained until deleted. Define retention and deletion responsibilities.
- Check CloudTrail records and contractual audit rights. AWS states that customer audit rights do not apply during preview.
- There is no extra Managed Agents fee. Bedrock model usage and the AWS resources used by the agents are billed.

## Source and review scope

- Anthropic announcement dated 2026-12-02 and AWS availability announcement dated 2026-12-01. Reviewed the official English Anthropic article and AWS documentation on 2026-12-03 JST. No deployment was tested.
- [Japanese URL supplied](https://claude.com/ja/resources/articles/claude-managed-agents-for-amazon-bedrock)
- [Anthropic announcement reviewed](https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock)
- [AWS availability announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/)
- [AWS preview limitations](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html)

## Preview compatibility

AWS lists session budgets and the Files API among the Anthropic API features outside the preview. Review project roles and the visibility of mounted storage even when the tool environment is in the customer's account.

## Related notes

[Claude deployment options on AWS and AWS AI Factories](2026-anthropic-claude-aws-deployment-options.md)

## A small proposed check

Use a test project and non-sensitive data to check data visibility by role, recovery after an approval wait, CloudTrail events, and the state after session deletion.
