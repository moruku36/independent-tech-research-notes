**日本語** | [English](2026-aws-iam-agent-workload-identity-preview.md)

# AWS IAMのエージェント・ワークロードIDプレビュー

## 概要

- AWS IAMは、各エージェントやワークロードに検証可能なIDを付ける機能をプレビュー提供した。
- AWS STSが実行基盤の証明情報をテンプレートと照合し、既存IAMロールのセッションにIDを持たせる。ロールが権限を定め、IDで実行主体を識別する。
- 初期の対象は商用AWSリージョンのEKS、Bedrock AgentCore Runtime、AgentCore Gateway。AWS外の対応サービス向けには短期のSPIFFE資格情報を使える。

## 実務向け6行

- 実行基盤が発行する証明情報と、テンプレートの適用範囲を確認する。
- ワークロードの役割に必要な権限だけをIAMロールに与える。
- 同じロールを使うワークロードを区別する場合は、認可条件でIDの発行者と主体を組み合わせる。
- CloudTrailで、ロールとワークロードIDの両方を追跡できるか確認する。
- AWS外との連携では、相手側で短期JWT-SVIDを検証できるか、またはX.509-SVIDを使うmTLSに対応するか確認する。
- 同じロールで異なるIDを持つテスト用ワークロードを使い、許可・拒否とログを照合する。

## 書誌・確認範囲

- Brendan Paul、Fei Yuan、Swara Gandhi、Meg Peddada。AWS Security Blog公式英語版、2026-12-04。提供告知は2026-12-01。2026-12-05 JSTに英語記事とIAM文書を確認。プレビューの実機検証は未実施。
- [共有された日本語版URL](https://aws.amazon.com/jp/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/)
- [AWS Security Blogの公式英語版](https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/)
- [AWSのプレビュー告知](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/)
- [IAMユーザーガイド](https://docs.aws.amazon.com/IAM/latest/UserGuide/agent-workload-identity.html)

## 資料の読み方

アクセス制御はIAMポリシーで行う。AWSは、同じ文字列の主体IDを別のプロバイダーが発行しうるため、主体と発行者を一緒に照合するよう案内する。ワークロードIDは認可と監査の区別に使え、外部サービスへの連携には相手側の信頼設定が必要。

## 関連ノート

[AWS re:Invent 2026で発表されたエージェントの基盤と統制](../llm-infrastructure/2026-aws-reinvent-agent-infrastructure.ja.md)
