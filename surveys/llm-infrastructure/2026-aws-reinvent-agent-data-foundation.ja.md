**日本語** | [English](2026-aws-reinvent-agent-data-foundation.md)

# AWS re:Invent 2026のエージェント向けデータ基盤

## 概要

- AWSはエージェント向けのデータ基盤として、Auroraの開発・運用機能、Athenaの分析クエリ、AWS Contextの業務知識グラフを発表した。
- Aurora PostgreSQLのブランチ、S3 Tablesへの連携、DuckDB版Athenaは発表時点でプレビューだった。
- AWS Contextは一般提供。業務用語、指標の計算方法、データの関係をグラフ化し、エージェントがMCP経由で参照できる。

## 実務向け6行

- AuroraのDBブランチでは、テスト中の変更が本番DBに反映されないことと、親クラスタのロールやマスキングの継承を確認する。
- AuroraからS3 Tablesへの連携はIceberg形式への継続複製。反映の遅れと更新・削除・スキーマ変更の取り扱いを確認する。
- DuckDB版Athenaは東京でもプレビュー。代表クエリでSQL互換性、結果の一致、費用、時間を比較する。
- Athenaエンジンv3比で最大2倍の速度と最大50%の費用削減は、大規模データでのAWS公称値として扱う。
- AWS Contextの一般提供リージョンは北米2か所とアイルランド。オントロジーとSnowflake・Databricks連携には個別のプレビュー条件がある。
- 業務用語と指標は定義元をたどれるようにし、グラフの更新を審査するルールと、利用者が参照できる範囲を別々に確認する。

## 書誌・確認範囲

- Matt Wood、AWS News Blog、2026-12-02。2026-12-03 JSTに公式英語版、機能別の提供告知、AWS Contextのアクセス制御文書を確認。実機検証や性能計測は未実施。
- [共有された日本語版URL](https://aws.amazon.com/jp/blogs/aws/aws-helps-agents-do-more-with-your-data/)
- [AWS News Blog 公式英語版](https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/)
- [Aurora PostgreSQLのブランチの提供告知](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/)
- [Aurora PostgreSQLとS3 Tablesの連携の提供告知](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/)
- [DuckDB版Athenaの提供告知](https://aws.amazon.com/jp/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/)
- [AWS Contextの一般提供告知](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)
- [AWS Contextのアクセス制御](https://docs.aws.amazon.com/context/latest/userguide/governing-access.html)

## 発表時点の提供条件

Aurora PostgreSQLのブランチはバージョン17以降で、オハイオ、フランクフルト、ムンバイが対象。S3 Tables連携は16.4、17.4、18.3以降の各対応系列で、両サービスを利用できる商用リージョンが対象。Aurora MySQLのDBクラスタグループはプレビューで、PostgreSQL版は今後の提供とされた。AWS Contextの一般提供はバージニア北部、オレゴン、アイルランド。

## 関連ノート

[AWS re:Invent 2026で発表されたエージェントの基盤と統制](2026-aws-reinvent-agent-infrastructure.ja.md)

## 小規模な確認案

テスト用の売上テーブルと指標定義を用意する。Auroraで変更を加えて分析側で反映時刻を確認し、Athenaで既知の集計結果と比較する。AWS Contextでは、参照権限の異なる役割で、回答に使われた定義と出典を確認する。
