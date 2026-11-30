**日本語** | [English](2026-anthropic-mythos-52-bedrock-govcloud-access.md)

# AWS GovCloudでのClaude Mythos 5.2の利用条件

## 概要

- Anthropicは、確認済みの米国公共部門の防御チーム向けに、AWS GovCloud（US）のAmazon Bedrockで利用できるモデルを案内した。
- Mythos 5.2にはCyber Verification Programでの承認と追加の利用要件がある。同制度はOpus 5.5とSonnet 5.5も対象とする。
- モデルへのアクセス資格とワークロードの承認は別に確認する。輸出管理対象のデータにはAWSが文書化した利用者側の責任がある。

## 実務向け6行

- 11月30日のAnthropicの記事は、AWS GovCloud（US）のAmazon Bedrock経由での提供を案内する。
- Mythos 5.2は組織の確認と追加要件を満たす場合に限り利用できる。
- AnthropicによるとOpus 5.5とSonnet 5.5は同環境ですでに一般提供され、確認プログラムの対象にもなる。
- AWSは11月9日に、条件を満たすGovCloud顧客への限定提供を発表していた。
- 防御業務では、人が結果を確認し、優先順位を決め、修正を承認する流れを説明している。
- 導入の確認では、利用資格、扱うデータの範囲、変更承認者、AWSの責任共有に基づく要件を記録できる。

## 書誌・確認範囲

- Anthropic、2026-11-30。AWSの提供発表は2026-11-09。2026-12-01に公式英語版、AWSの発表とガイダンスを確認。実際の利用資格や環境では試していない。
- [受領したClaude日本語URL](https://claude.com/ja/resources/articles/claude-mythos-5-2-in-aws-govcloud) · [Anthropic公式英語版](https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud) · [AWSの提供発表](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-claude-mythos-5-2-govcloud/) · [AWSのITARガイダンス](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/govcloud-itar.html)

## 提供範囲とアクセス管理

AWSはMythos 5.2を許可リストの対象組織に限定すると説明する。Anthropicは組織の確認と追加要件を挙げる。AWSの責任共有ガイダンスでは、利用者とアプリケーションへのアクセスを適切に制限する責任は顧客側にある。

## 関連ノート

[Claude FableとMythos 5.2](../articles/2026-anthropic-fable-mythos-5-2.ja.md)はモデルの全体発表を扱う。GovCloudの記事では確認済み組織のアクセス範囲と防御での利用を説明している。

## 小規模な確認案

架空の導入で、データの区分、承認者、各統制が適用されるサービスを整理する。公式要件と照らし、提供元への確認が必要な項目を記録する。活用状態は提案。
