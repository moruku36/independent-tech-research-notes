**日本語** | [English](2026-anthropic-claude-aws-deployment-options.md)

# AWS上でのClaudeの提供形態とAWS AI Factories

## 概要

- re:InventでAnthropicは、BedrockのClaude Managed AgentsとAWS AI FactoriesでのClaudeを発表した。
- AWS AI Factoriesでは、AWSが配備・運用する基盤を顧客のデータセンターに置き、Claudeを構内で推論する。
- 既存のClaude Platform on AWSでは、Anthropicがサービスを運用する。AWS上の調達経路が共通でも運用主体とデータ処理条件は提供形態で異なる。

## 実務向け6行

- モデルへのAPIアクセスと、長時間タスクを実行するエージェント基盤の要件を分ける。
- データフローでは入力・出力・推論の所在地とサービス運用者を確認する。
- AWS AI Factoriesは承認された地域で提供され、Fableの利用は地域ごとに異なる。
- オンプレミス構成では、AWSと取り決める運用者の要件や既存システムとの接続を確認する。
- Enterprise Frontier Safeguardsは対象顧客向けの公開ベータ。Bedrockでは顧客管理のS3を使い、発表時点でManaged Agentsのセッションは対象外。
- 調達時はモデル、提供地域、データ処理主体、ログの保管先を提供形態ごとに照合する。

## 書誌・確認範囲

- AnthropicとAmazonの発表は2026-12-02。2026-12-03 JSTにAnthropic公式英語版、オンプレミス向けの詳細、Amazon側の発表を確認。設備やデータ経路の実機確認は未実施。
- [共有された日本語版URL](https://claude.com/ja/resources/articles/new-ways-to-build-with-claude-on-aws)
- [Anthropic公式英語版](https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws)
- [AWS AI FactoriesでのClaudeの詳細](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories)
- [Amazon側の共同発表](https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents)

## オンプレミス提供の範囲

専用基盤では顧客の施設で推論が完結し、プロンプトと応答は既定で構内に残るとAnthropicは説明している。Opus、Sonnet、Haikuを挙げており、Fableは地理的条件が付く。Managed Agentsのプレビューは別の提供形態になる。

## 関連ノート

[Claude Managed Agents for Amazon Bedrockのプレビュー制約](2026-anthropic-claude-managed-agents-bedrock-preview.ja.md)

## 小規模な確認案

架空の業務文書に対し、利用者、推論場所、作業環境、ログ保存先を図にする。モデルや安全監視の対応範囲も確認し、実データを使う前に関係者で照合する。
