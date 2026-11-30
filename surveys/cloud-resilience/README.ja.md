**日本語** | [English](README.md)

# クラウドの耐障害性・SRE

障害注入、復旧判定、実験の安全・協調を扱う論文。

## 2026-12-01追加

- [通常のデプロイでフェイルオーバーを使う](2026-cane-failover-in-regular-operations.ja.md) — 実務記事。待機系の構成ずれ、切替後の容量、障害検知の試験。

## 2026-11-28追加

- [Amazon Cognito Plusの99.99% SLAとアプリ側の可用性計測](2026-aws-cognito-plus-availability-sla.ja.md) — AWS公式ブログとSLA。リージョン別の計測、過去実績の集計、アプリの可用性。

## 2026-11-22追加

- [HardwareDx：グラフによる障害診断とデータセンターの修理時間](2026-google-hardwaredx-datacenter-repair.ja.md) — 論文v1。本番の機器単位A/B、修理時間とQAの定義、転移学習の範囲を確認。

## 2026-11-20追加

- [OpenAI Performance Factoryの性能劣化調査と復旧確認](2026-openai-performance-factory-regression-workflow.ja.md) — 運用実践記事。性能劣化の調査、人による出荷判断、過去事例での評価。

## 2026-11-19追加

- [WSL2上のAWS Emulatorで確かめたS3とLambdaの挙動](2026-aws-emulator-wsl2-s3-lambda.ja.md) — 実践記事。S3とLambdaのローカル動作、IAMの再現範囲を確認。
- [AWS Well-Architected 2026のクラウド基盤とワークロード](2026-aws-well-architected-foundations-workloads.ja.md) — 公式ガイダンスの更新。共通統制、ワークロードの範囲、項目数を確認。

## 2026-11-17追加

- [RANの重要度を考慮した配置：依存関係と障害の影響](2026-criticality-aware-ran-placement.ja.md) — プレプリントv1。模擬障害での改善と、稼働拠点コストの記述不整合を記録。

## 2026-11-13追加

- [Greengrassによる予知保全のエッジ推論](2026-greengrass-edge-predictive-maintenance.ja.md) — プレプリントv1。測定範囲と数値の不一致を記録。
- [AWS Emulatorによるアプリケーションのローカル試験](2026-aws-emulator-local-testing.ja.md) — AWS発表記事。対応範囲と制約を確認。

## 2026-11-11追加

- [BEACONによる時差を考慮したクラウド異常検知](2026-beacon-cloud-anomaly-detection.ja.md) — プレプリントv1。手法と区間単位の評価を確認。

## 2026-11-09追加

- [Incident-Arena：復旧の持続性と安全性を測るSRE評価](2026-incident-arena-sre-reliability.ja.md) — ベンチマークプレプリントv1。復旧・持続性・安全性を部分確認／抄録と本文の数値差を記録／再現未実施。

## 2026-10-28追加

- [自宅サーバー25年の変化：仮想化からAIへ](2026-home-server-evolution.ja.md) — 個人の経験に基づく技術記事。一次HTML本文確認。技術史・価格・効果の個別検証と再現は未実施。
- [tfdrift：IaCドリフトの重要度分類と通知の削減](2026-tfdrift-severity-taxonomy.ja.md) — デモ論文（本文はIC2E 2026採択版と記載、会場情報は独立未確認）。一次HTML本文・Table Iを確認。コード未実行／再現未実施。検索索引の日付2026-08-20とHTMLヘッダの日付に差がある。

- [Cloud Computing & DevOps：2025–2026年の研究動向](2026-cloud-devops-research-insights.ja.md) — 研究動向報告・技術記事の読書ノート。部分確認／再現未実施。

- [SequenceFI：タイミングを指定するマイクロサービス障害注入](2026-sequencefi.ja.md) — 一次資料を部分確認／実務向け7行・比較・限界・未実施の確認案を収録。

- [Adaptive Ephemeral Chaos Infrastructure for Resilience Validation in AWS Multi-Account Environments](2026-adaptive-ephemeral-chaos-infrastructure.ja.md)（[出版社PDF](https://ijetcsit.org/index.php/ijetcsit/article/view/654/593)、2026）— AWS複数アカウントの障害実験と復旧検証。一次PDF本文確認済み／第8節は将来の評価方法で実測結果なし／コード・再現未検証。複数クラウドやLLM自律SREの実証ではない。

[サーベイ索引](../README.ja.md) | [リポジトリREADME](../../README.ja.md)

- [AI生成Terraformの失敗パターンと防御策](2026-ai-generated-terraform-guardrails.ja.md) — Ajay Kumar, 2026-10-20, technical article; 主要部分確認・再現未実施.


- [AWS製造業MLパイプライン](2026-manufacturing-ml-event-pipeline.ja.md) — 原文主要部分を確認、再現未実施。
