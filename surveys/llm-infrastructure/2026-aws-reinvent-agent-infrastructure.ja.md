**日本語** | [English](2026-aws-reinvent-agent-infrastructure.md)

# AWS re:Invent 2026で発表されたエージェントの基盤と統制

## 概要

- AWSは、複数のモデルや計算資源を使い、外部操作を行うエージェント向けの基盤を発表した。
- Amazon Ergo、Bedrock Gateway、AWS Greenlightに加え、エージェントの識別、評価、監査証跡を扱う。
- モデル応答とビルドやテストなどの作業を含め、タスク全体の完了時間・費用を考える。

## 実務向け6行

- 発表時点でAmazon ErgoはBedrockで一般提供、Turboモードは限定プレビュー。
- Bedrock Gatewayは限定プレビュー。モデルへのアクセスや予算をIDにひも付ける。
- AWS Greenlightはプレビュー。顧客が承認したルールでエージェント外から操作を判定する。
- AWSはエージェント向けIAM、CloudWatch Omniの実験機能、AWS Assuranceの証拠収集も紹介した。
- Graviton5や推論用アクセラレータを評価する際は、ツールの待ち時間、CPU処理、再試行を含めて計測する。
- 試験導入では、許可操作と実行時の判定を記録し、完了したタスクごとの時間と費用を集計できる。

## 書誌・確認範囲

- Matt Wood、AWS News Blog、2026-12-01。2026-12-02 JSTに公式英語版を確認。提供状況は発表時点。導入と性能の実測は未実施。
- [AWS News Blog 日本語版の共有URL](https://aws.amazon.com/jp/blogs/aws/aws-builds-for-more-ambitious-agents/)
- [AWS News Blog 公式英語版](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)

## モデル利用と操作の統制

Bedrock Gatewayはモデルアクセスと支出を管理する。Greenlightは承認されたルールを操作に適用する。エージェントごとのIDで実行主体を追跡し、実験と監査証跡でリリースをまたぐ挙動を確認できる。

## 関連ノート

[Amazon Ergoのモデル発表と評価](../articles/2026-amazon-ergo-model-release.ja.md)

## 小規模な確認案

予算と許可操作を定めたテスト用タスクで、許可外の操作が遮断され、操作主体を追跡できるかを見る。受け入れ条件を満たしたタスクの時間と費用も記録する。
