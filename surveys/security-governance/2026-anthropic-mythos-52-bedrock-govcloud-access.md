**English** | [日本語](2026-anthropic-mythos-52-bedrock-govcloud-access.ja.md)

# Claude Mythos 5.2 access for verified defenders in AWS GovCloud

## Overview

- Anthropic describes model access through Amazon Bedrock in AWS GovCloud (US) for verified U.S. public-sector defense teams.
- Mythos 5.2 access requires Cyber Verification Program approval and additional eligibility. The announcement also discusses the program’s coverage of Opus 5.5 and Sonnet 5.5.
- Model access and workload approval have separate criteria. AWS documents customer responsibilities for workloads subject to export controls.

## Six practical takeaways

- The Nov. 30 Anthropic article describes availability through Amazon Bedrock in AWS GovCloud (US).
- Mythos 5.2 is restricted to verified organizations that meet additional eligibility requirements.
- Opus 5.5 and Sonnet 5.5 are already generally available in GovCloud according to Anthropic. The verification program also covers those models.
- AWS had announced limited availability for eligible GovCloud customers on Nov. 9.
- The article describes people validating results, setting priorities, and approving fixes as part of defensive review.
- A deployment review can record the eligibility decision, the data boundary, the person authorized to approve changes, and applicable AWS shared-responsibility requirements.

## Source and verification scope

- Anthropic, 2026-11-30, and AWS, 2026-11-09. Checked the official English article and AWS announcements and guidance on 2026-12-01. Access and workload configuration were not independently tested.
- [Submitted Claude Japanese URL](https://claude.com/ja/resources/articles/claude-mythos-5-2-in-aws-govcloud) · [Anthropic’s English article](https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud) · [AWS availability notice](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-claude-mythos-5-2-govcloud/) · [AWS GovCloud ITAR guidance](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/govcloud-itar.html)

## Availability and authorization

AWS describes allow-listed access to Mythos 5.2. Anthropic describes verified organizations and further eligibility requirements. AWS’s shared responsibility guidance places applicable user and application access controls with the customer.

## Related note

[Claude Fable and Mythos 5.2](../articles/2026-anthropic-fable-mythos-5-2.md) covers the broader model announcement. The GovCloud article focuses on the scope of access and defensive use for verified organizations.

## Proposed document check

With a fictional deployment, list data classes, approval roles, and which service each control applies to. Compare the checklist with official requirements and record any item that needs confirmation from the provider. Status is proposed.
