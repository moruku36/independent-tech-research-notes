**English** | [日本語](2026-aws-iam-agent-workload-identity-preview.ja.md)

# The AWS IAM preview for agent and workload identity

## Overview

- AWS IAM launched a preview that gives agents and workloads verifiable identities.
- AWS STS checks attested workload attributes against a template and attaches the identity to the existing IAM role session. The role defines permissions and the identity identifies the caller.
- The launch covers EKS, Bedrock AgentCore Runtime, and AgentCore Gateway in commercial AWS Regions. Supported services outside AWS can use short-lived SPIFFE credentials.

## Six practical points

- Check the facts attested by the runtime and how the identity template applies.
- Grant the IAM role only the permissions the workload needs.
- Match both issuer and subject when using identity-based conditions to distinguish workloads sharing a role.
- Verify that CloudTrail records the role and the workload identity.
- For external services, check trust support for short-lived JWT-SVID or mutual TLS with X.509-SVID.
- Use test workloads with the same role and different identities to check authorization decisions and logs.

## Source and review scope

- Brendan Paul, Fei Yuan, Swara Gandhi, and Meg Peddada, AWS Security Blog, 2026-12-04. The launch notice is dated 2026-12-01. Reviewed the official English article and IAM documentation on 2026-12-05 JST. No preview deployment was tested.
- [Japanese URL supplied](https://aws.amazon.com/jp/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/)
- [AWS Security Blog article reviewed](https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/)
- [AWS preview availability announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/)
- [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/agent-workload-identity.html)

## Reading the sources

IAM policy governs access. AWS recommends matching issuer and subject together because two providers can issue the same subject string. Workload identity can distinguish authorization and audit records. External services require their own trust configuration.

## Related notes

[AWS re:Invent 2026 on infrastructure and controls for agents](../llm-infrastructure/2026-aws-reinvent-agent-infrastructure.md)
