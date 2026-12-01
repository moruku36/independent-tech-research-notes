**日本語** | [English](2026-aws-reinvent-idea-to-app-developers.md)

# AWS re:Invent 2026の開発者向け発表とWebアプリの配備

## 概要

- Eric JohnsonによるAWS公式記事。アカウント準備、ローカルテスト、Web配備、開発エージェントとの協働を扱う。
- 基調講演では、ホスティング・データベース・認証をまとめた新しいAWS Amplifyと、チーム共有のKiro Crewを発表した。
- AWS EmulatorとLambda Web Functionsが開発工程のどこを担うかも説明している。

## 実務向け6行

- アカウント準備から初回配備まで、工程ごとの担当者とレビュー箇所を決める。
- AWS Emulatorは対応するAPIのローカル確認に使い、リリース前にクラウドでの挙動も確かめる。
- Lambda Web Functionsは、ExpressやNext.jsなどで作ったWebサーバーを実行できる。
- 新しいAmplifyはプレビュー環境と本番環境を用意し、バックエンド構成時にはデータベースも分かれる。
- 共有Kiro Crewでは継続的な開発タスクを扱い、チームのフィードバックから作ったスキルを確認できる。
- 試験導入ではプレビューが動くまでの時間に加え、データ分離、リリース承認、ロールバックを確認する。

## 書誌・確認範囲

- Eric Johnson、AWS News Blog、公式英語版の表示日は2026-11-30。2026-12-02 JSTに同版を確認。配備とロールバックの実機確認は未実施。
- [AWS News Blog 日本語版の共有URL](https://aws.amazon.com/jp/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/)
- [AWS News Blog 公式英語版](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/)
- [Kiro Crew for Teamsの発表](https://kiro.dev/blog/crew-for-teams/)

## 配備とレビュー

AWSは公開まで1分未満の例と、以前のサイト配備に戻す機能を紹介する。実際にかかる時間は健康状態を確認できるプレビューまで測り、データベース移行と復旧は対象アプリで別に確かめる。

## 関連ノート

[AWS Emulatorによるローカルテスト](../cloud-resilience/2026-aws-emulator-local-testing.ja.md)

## 小規模な確認案

テスト用のデータでサンプルアプリをプレビューに配備する。チームで変更をレビューし、環境間のデータ分離とサイトのロールバックを確認する。
